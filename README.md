# NVIDIA GPU AMI for AWS (Ubuntu 24.04)

A ready-to-launch Amazon Machine Image (AMI) for GPU work on Amazon EC2. The NVIDIA driver is already installed and tested, so when you launch a GPU instance from it, the GPU is ready to use. You skip the usual hour of installing drivers by hand.

This repo is **documentation only**. It explains how the image was built (including everything that went wrong along the way), how to launch it, how to check the GPU, how to fix common problems, and how to get support. The build files themselves are not published.

---

## Contents

- [What's in the AMI](#whats-in-the-ami)
- [How I built it, step by step](#how-i-built-it-step-by-step)
- [Problems I hit and how I fixed them](#problems-i-hit-and-how-i-fixed-them)
- [Prerequisites](#prerequisites)
- [Supported instance types](#supported-instance-types)
- [Launch the AMI](#launch-the-ami)
- [Connect to the instance](#connect-to-the-instance)
- [Verify the GPU](#verify-the-gpu)
- [Use the AMI in another region or GovCloud](#use-the-ami-in-another-region-or-govcloud)
- [Troubleshooting](#troubleshooting)
- [Cost and cleanup](#cost-and-cleanup)
- [Support and contact](#support-and-contact)

---

## What's in the AMI

| Item | Details |
|---|---|
| Base OS | Official Ubuntu Server 24.04 LTS (Noble) from Canonical, x86_64 |
| NVIDIA driver | `cuda-drivers` from NVIDIA's own repository (620 branch, open kernel modules), built with DKMS so it can rebuild itself when the kernel updates |
| CUDA | CUDA 13.x driver support, as reported by `nvidia-smi`. Frameworks like PyTorch bring their own CUDA libraries, so the driver is all they need |
| Instance metadata | IMDSv2 required (a token is needed to read instance metadata) |
| Root disk | 30 GB gp3 |
| Region | Built in `us-east-1` (you can copy it to other regions) |
| Tested on | `g6.xlarge` with an NVIDIA L4 (24 GB) |

**AMI name:** `cch-nvidia-gpu-ubuntu-24.04-x86_64-<timestamp>`

**AMI ID (us-east-1):** `<AMI_ID>`

What's deliberately **not** in it: no Docker, no CUDA toolkit (compiler), no security hardening packages. It's a clean Ubuntu image with a working NVIDIA driver, and you add your own software on top.

---

## How I built it, step by step

This is the path I actually took, in plain language. I used **HashiCorp Packer**, a tool that builds machine images automatically. The idea is simple: Packer starts a temporary GPU server, installs the NVIDIA driver on it, takes a snapshot of its disk, and then deletes the server. That snapshot becomes the AMI.

### Step 1: Set up my Mac

- Installed **Homebrew** (the Mac package manager), then used it to install **Packer**, **Terraform** and the **AWS CLI**.
- Ran `aws configure` so the tools could use my AWS account.
- Used **VS Code** to edit files, and its built-in terminal to run commands.

### Step 2: Get a network ready

- Packer needs a VPC and a subnet to start its temporary server in. I first tried to create a dedicated network with Terraform, but hit `VpcLimitExceeded` because the account already had the maximum number of VPCs.
- In the end I used the account's **default VPC** and one of its public subnets. The subnet needs to give out a public IP, because the build server has to download the driver from the internet.

### Step 3: Raise the GPU quota

- A new AWS account can launch **0** GPU vCPUs. The first GPU launch fails until you ask for more.
- In **Service Quotas**, I requested an increase for **Running On-Demand G and VT instances** and was granted **8 vCPUs**. That's enough for two `g6.xlarge` instances (4 vCPUs each).

### Step 4: Start from a hardened image, then strip it down

- My first version was a fully hardened Ubuntu image (CIS/STIG style: audit logging, file integrity checks, firewall, compliance scans).
- It kept failing on hardening steps that had nothing to do with the GPU. For example, one hardening setting made a folder that the next step couldn't read, which killed the build after 13 minutes.
- I decided this image should do **one job: be a working NVIDIA GPU image**. I removed every package that wasn't needed for that.

### Step 5: Write the build template

The template tells Packer five things, in this order:

1. **Which base image** to start from: the newest official Ubuntu 24.04, filtered by Canonical's own AWS account so a fake copy can't be picked.
2. **Which server** to build on: a `g6.xlarge`, because the driver install is tested on a real GPU.
3. **Prepare the system:** wait for Ubuntu to finish its first boot, update the package list, and install the tools the driver needs to compile itself (compiler, DKMS and kernel headers).
4. **Install the driver:** add NVIDIA's signing key so Ubuntu trusts NVIDIA's packages, **refresh the package list again**, and install `cuda-drivers`.
5. **Reboot and prove it works:** the driver only loads after a restart. After the reboot, the build runs `nvidia-smi`. If the GPU doesn't show up, the build fails on purpose, so a broken image is never saved.

I also gave the image a clear name, a one-line description, and tags (organization, owner, OS, GPU type, purpose) so it's easy to find in the console.

### Step 6: Check the template, then build

I ran three checks before every build: format the file, download the AWS plugin, and validate the template. Then I ran the build and watched the output.

### Step 7: Success

The final build finished in about **20 minutes**. The log showed the `nvidia-smi` table with the **NVIDIA L4** detected, followed by the line `AMIs were created` and the new AMI ID.

### Step 8: Test-launch the AMI

Launch a `g6.xlarge` from the new AMI and run `nvidia-smi`. If the L4 shows up with no setup, the image works. The steps are in [Launch the AMI](#launch-the-ami) and [Verify the GPU](#verify-the-gpu).

---

## Problems I hit and how I fixed them

Every one of these happened during the real build. They're listed in the order I ran into them.

| # | What happened | Why | How I fixed it |
|---|---|---|---|
| 1 | Terraform failed with `VpcLimitExceeded` | The account already had the maximum of 5 VPCs in the region | Used the default VPC instead (you can also delete unused VPCs or request a higher limit) |
| 2 | GPU launch refused, vCPU limit 0 | New accounts start with no GPU quota | Requested 8 vCPUs for "Running On-Demand G and VT instances" in Service Quotas |
| 3 | Hardened build died with `Permission denied` on a folder | A hardening setting (stricter default file permissions) also applied to the build's own commands | Removed the hardening steps, since this image only needs to be a GPU image |
| 4 | Build gave up at "Waiting for SSH" | I had lowered the SSH timeout to 30 seconds, but a GPU instance takes 1 to 2 minutes to boot | Set the timeout back to 20 minutes. It's a maximum wait, not a delay, so a long one costs nothing |
| 5 | `Unable to locate package cuda-drivers` | After adding NVIDIA's key, the package list wasn't refreshed, so Ubuntu didn't know NVIDIA's packages existed | Run a package list update between adding the key and installing the driver |
| 6 | `nvidia-smi` failed right after install | The driver isn't loaded until the server restarts | Reboot first, wait about 45 seconds, then run `nvidia-smi` |
| 7 | The AMI was created, but Packer reported `exceeded max wait time for ImageAvailable waiter` | Encrypting the disk made the snapshot slow to finish, and Packer stopped waiting before AWS was done | Told Packer to wait longer (up to 60 minutes) and turned off disk encryption for this image |
| 8 | `Duplicate source block` when building | Two template files were in the same folder, and Packer loads every file in a folder | Build one file by name, or move the old file to an archive folder |
| 9 | `InsufficientInstanceCapacity` in `us-east-1a` | AWS had temporarily run out of `g6.xlarge` in that one Availability Zone | Switched to a subnet in `us-east-1b`, `1c`, `1d` or `1f`. The error message itself lists the zones that have capacity. Avoid `us-east-1e`, which doesn't offer G6 |
| 10 | `no such host` error when connecting to AWS | I had typed the region as `us-east-1a`, which is an Availability Zone, not a region | Set the region to `us-east-1`. The zone is chosen by the subnet |
| 11 | A leftover security group couldn't be deleted (`DependencyViolation`) | I pressed Ctrl+C while Packer was waiting for the server to stop, so it never finished cleaning up | Waited for the server to finish terminating, then deleted the security group by hand. Lesson: let a build fail on its own instead of cancelling it |
| 12 | Lost track of which version of the template had worked | I edited the file while a build was running | Put the template under version control (privately) so every build matches a saved version |

Things that **looked** like errors but weren't:
- `debconf: unable to initialize frontend` / `dpkg-preconfigure: unable to re-open stdin` warnings. These are harmless. They just mean no one is at the keyboard to answer setup questions.
- The build output sitting still for several minutes during the driver install. The driver is compiling, so let it run.

**Total cost of the build:** well under $1 per attempt. The finished AMI costs a small amount per month for its snapshot. Old AMIs and their snapshots keep costing money until you delete both.

---

## Prerequisites

Before you launch, make sure you have:

1. **An AWS account** with permission to launch EC2 instances (`ec2:RunInstances`, `ec2:DescribeImages`, `ec2:CreateSecurityGroup`, `ec2:AuthorizeSecurityGroupIngress`, `ec2:CreateKeyPair`).
2. **Access to the AMI.** If the AMI is shared privately, the AMI owner must add your AWS account ID to its launch permissions. You will then find it in the EC2 console under **AMIs → Private images**.
3. **GPU vCPU quota above 0.** New accounts usually start with a quota of **0** for GPU instances, and the launch fails until it is raised.
   - Quota name: **Running On-Demand G and VT instances** (quota code `L-DB2E81BA`), set per region.
   - Check it: **Service Quotas → AWS services → Amazon Elastic Compute Cloud (Amazon EC2)**, then search for "G and VT".
   - Or with the CLI:
     ```bash
     aws service-quotas get-service-quota \
       --service-code ec2 --quota-code L-DB2E81BA --region us-east-1
     ```
   - Request at least **4 vCPUs** for one `g6.xlarge`, or **8** to leave room for a second instance or a larger size:
     ```bash
     aws service-quotas request-service-quota-increase \
       --service-code ec2 --quota-code L-DB2E81BA --desired-value 8 --region us-east-1
     ```
   - Spot instances use a separate quota: **All G and VT Spot Instance Requests** (`L-3819A6DF`).
4. **A way to connect**, one of:
   - an **EC2 key pair** in the same region, plus an inbound SSH (port 22) rule from your IP, or
   - **AWS Systems Manager Session Manager**: an IAM instance profile with the `AmazonSSMManagedInstanceCore` policy, and outbound internet (or VPC endpoints) for the SSM agent. No open ports needed.
5. **AWS CLI v2** (only if you use the CLI path), configured with `aws configure` or SSO.

---

## Supported instance types

The AMI is x86_64 and uses NVIDIA's open kernel modules, which support Turing and newer GPUs.

| Family | GPU | Smallest size | vCPUs | Notes |
|---|---|---|---|---|
| **G6** | NVIDIA L4 | `g6.xlarge` | 4 | Recommended, verified |
| G6e | NVIDIA L40S | `g6e.xlarge` | 4 | |
| G5 | NVIDIA A10G | `g5.xlarge` | 4 | |
| G4dn | NVIDIA T4 | `g4dn.xlarge` | 4 | Lowest cost |
| P4d / P5 | A100 / H100 | `p4d.24xlarge` / `p5.48xlarge` | 96 / 192 | Need a much larger quota (P instance quota) |

**Not supported:** G4ad (AMD GPU), G5g (Arm/Graviton), and older GPUs such as K80 (P2) and M60 (G3).

---

## Launch the AMI

### Option A: AWS console

1. Open the **EC2 console** and select the region where the AMI is available (top right), for example **US East (N. Virginia)**.
2. Go to **AMIs**, choose **Private images** (or **Public images** if it is public), and search for `<AMI_ID>`.
3. Select the AMI and choose **Launch instance from AMI**.
4. **Name:** for example `gpu-test`.
5. **Instance type:** `g6.xlarge` (or any type from the table above).
6. **Key pair:** choose an existing key pair or create one. Skip it if you will use Session Manager.
7. **Network settings → Edit:**
   - Pick a **VPC** and a **subnet**. The subnet decides the Availability Zone. If you get a capacity error, come back here and pick a subnet in a different AZ.
   - **Auto-assign public IP:** Enable, if you will SSH from the internet.
   - **Security group:** allow **SSH (22)** from **My IP** only. Do not open 22 to `0.0.0.0/0`.
8. **Storage:** the AMI comes with 30 GB. Increase it here if you need more room for datasets or model weights, for example 100 GB.
9. **Advanced details:**
   - **IAM instance profile:** a role with `AmazonSSMManagedInstanceCore` if you want Session Manager.
   - **Metadata version:** V2 only (token required).
10. Choose **Launch instance**, then wait until **Instance state** is *Running* and **Status check** shows *2/2 checks passed*.

### Option B: AWS CLI

Set your values once:

```bash
export AWS_REGION=us-east-1
export AMI_ID=<AMI_ID>
export INSTANCE_TYPE=g6.xlarge
export KEY_NAME=<your-key-pair-name>
export SUBNET_ID=<subnet-in-the-AZ-you-want>
export SG_ID=<security-group-allowing-ssh-from-your-ip>
```

Optional: create a security group that only allows SSH from your current IP:

```bash
VPC_ID=$(aws ec2 describe-subnets --subnet-ids "$SUBNET_ID" \
  --query 'Subnets[0].VpcId' --output text)

SG_ID=$(aws ec2 create-security-group \
  --group-name gpu-ami-ssh --description "SSH for GPU AMI" \
  --vpc-id "$VPC_ID" --query GroupId --output text)

MY_IP=$(curl -s https://checkip.amazonaws.com)
aws ec2 authorize-security-group-ingress --group-id "$SG_ID" \
  --protocol tcp --port 22 --cidr "${MY_IP}/32"
```

Launch:

```bash
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id "$AMI_ID" \
  --instance-type "$INSTANCE_TYPE" \
  --key-name "$KEY_NAME" \
  --subnet-id "$SUBNET_ID" \
  --security-group-ids "$SG_ID" \
  --associate-public-ip-address \
  --metadata-options "HttpTokens=required,HttpEndpoint=enabled" \
  --block-device-mappings '[{"DeviceName":"/dev/sda1","Ebs":{"VolumeSize":100,"VolumeType":"gp3"}}]' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=gpu-test}]' \
  --query 'Instances[0].InstanceId' --output text)

echo "Launched $INSTANCE_ID"

aws ec2 wait instance-status-ok --instance-ids "$INSTANCE_ID"

aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].[PublicIpAddress,Placement.AvailabilityZone]' \
  --output text
```

To use Session Manager instead of SSH, add `--iam-instance-profile Name=<profile-with-AmazonSSMManagedInstanceCore>` and you can drop `--key-name` and the SSH rule.

---

## Connect to the instance

The default user is **`ubuntu`**.

**SSH:**

```bash
chmod 400 ~/.ssh/<your-key>.pem
ssh -i ~/.ssh/<your-key>.pem ubuntu@<public-ip>
```

**Session Manager** (needs the [Session Manager plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html) for the CLI):

```bash
aws ssm start-session --target "$INSTANCE_ID"
```

Or from the console: select the instance, then **Connect → Session Manager → Connect**.

---

## Verify the GPU

Run these on the instance after it boots.

**1. Driver and GPU are visible**

```bash
nvidia-smi
```

Expected: a table showing the GPU model (for example `NVIDIA L4`), the driver version and the CUDA version, with no error.

**2. Kernel module is loaded**

```bash
lsmod | grep nvidia
```

Expected: lines for `nvidia`, `nvidia_uvm` and `nvidia_modeset`.

**3. Driver details**

```bash
nvidia-smi --query-gpu=name,driver_version,memory.total --format=csv
```

Expected: one line with the GPU name, driver version and memory, for example `NVIDIA L4, 620.xx.xx, 23034 MiB`.

If any step fails, see [Troubleshooting](#troubleshooting).

---

## Use the AMI in another region or GovCloud

AMIs are regional. To launch in another region, copy the AMI there first.

**Copy to another commercial region** (run as the AMI owner, or as an account the AMI is shared with):

```bash
aws ec2 copy-image \
  --source-region us-east-1 \
  --source-image-id <AMI_ID> \
  --region us-west-2 \
  --name "cch-nvidia-gpu-ubuntu-24.04-x86_64" \
  --copy-image-tags
```

Notes:
- The copy gets a **new AMI ID** in the destination region.
- Request the **G and VT vCPU quota in the destination region** too. Quotas are per region.
- Check that your chosen instance type is offered in the destination region:
  ```bash
  aws ec2 describe-instance-type-offerings --location-type availability-zone \
    --filters Name=instance-type,Values=g6.xlarge --region us-west-2
  ```

**AWS GovCloud (US)**

GovCloud is a separate AWS partition, so `copy-image` cannot move an AMI from a commercial region into GovCloud, and the commercial AMI ID cannot be shared there. Options:
- Ask for a GovCloud build (see [Support and contact](#support-and-contact)), or
- Move it yourself with the S3 store and restore flow: `aws ec2 create-store-image-task` in the commercial account, transfer the object to an S3 bucket in your GovCloud account following your organization's data transfer rules, then `aws ec2 create-restore-image-task` in GovCloud.
- GPU instance availability in `us-gov-west-1` and `us-gov-east-1` is narrower than in commercial regions. Check with `describe-instance-type-offerings` first.

---

## Troubleshooting

### `InsufficientInstanceCapacity` / "We currently do not have sufficient capacity in the Availability Zone you requested"

AWS has run out of that GPU type in that one Availability Zone right now. This is common for G and P instances and is **not** a problem with the AMI or your account.

- Launch into a **subnet in a different AZ** (for example `us-east-1b`, `1c`, `1d` or `1f` instead of `1a`). The AZ comes from the subnet you choose.
- Find which AZs offer the type:
  ```bash
  aws ec2 describe-instance-type-offerings --location-type availability-zone \
    --filters Name=instance-type,Values=g6.xlarge --region us-east-1 \
    --query 'InstanceTypeOfferings[].Location' --output text
  ```
- Try a different instance size or family (for example `g5.xlarge` or `g4dn.xlarge`).
- Wait a few minutes and retry. Capacity changes often.
- For guaranteed capacity, use an [On-Demand Capacity Reservation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-capacity-reservations.html).

### `VcpuLimitExceeded` / "You have requested more vCPU capacity than your current vCPU limit of 0"

Your **Running On-Demand G and VT instances** quota (`L-DB2E81BA`) is 0 or too low in this region. Request an increase as shown in [Prerequisites](#prerequisites). Small increases are often approved within hours, sometimes faster. Remember the quota counts **vCPUs**, not instances: one `g6.xlarge` needs 4.

### `Unsupported` / "The requested configuration is currently not supported"

The instance type is not offered in that AZ or region. Pick another subnet or region, using the `describe-instance-type-offerings` command above.

### AMI not found, or "You do not have permission to access this AMI"

- Check you are in the **same region** as the AMI (`us-east-1` unless you copied it).
- Private AMIs are listed under **Private images**, not Public.
- If shared with you, confirm the owner added **your account ID** to the AMI launch permissions.

### `nvidia-smi` says "NVIDIA-SMI has failed because it couldn't communicate with the NVIDIA driver"

1. Confirm you are on a **GPU instance type** from the supported list. `nvidia-smi` always fails on CPU-only types such as `t3` or `m5`.
2. Check the module:
   ```bash
   lsmod | grep nvidia
   sudo dmesg | grep -i nvidia
   dkms status
   ```
3. If the kernel was upgraded (for example by `apt upgrade` or unattended upgrades) the driver may need to be rebuilt for the new kernel:
   ```bash
   sudo apt-get install -y linux-headers-$(uname -r)
   sudo dkms autoinstall
   sudo reboot
   ```
4. If you see `Secure Boot` or "Key was rejected by service" in `dmesg`, launch without UEFI Secure Boot. The default launch does not enable it.

### SSH times out

- The instance needs a **public IP** (or you need a VPN, bastion, or Session Manager).
- The **security group** must allow TCP 22 from **your current IP**. Home and mobile IPs change, so update the rule if it worked before.
- The subnet's **route table** must have a route `0.0.0.0/0` to an **internet gateway**.
- A **network ACL** on the subnet may be blocking port 22 or the return traffic on ports 1024-65535.

### SSH says `Permission denied (publickey)`

- Use the user **`ubuntu`**, not `ec2-user` or `root`.
- Use the `.pem` file for the key pair selected at launch, with `chmod 400`.

### Session Manager shows the instance as not connected

- Attach an instance profile with `AmazonSSMManagedInstanceCore`, then wait a few minutes or reboot.
- The instance needs outbound HTTPS to the SSM endpoints, either through a NAT or internet gateway or through VPC endpoints for `ssm`, `ssmmessages` and `ec2messages`.

### Instance metadata calls return 401

IMDSv2 is required. Request a token first:

```bash
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id
```

---

## Cost and cleanup

GPU instances bill per second while **running**, and EBS volumes bill while they exist, even when the instance is stopped.

- **Stop** the instance when idle to stop compute charges:
  ```bash
  aws ec2 stop-instances --instance-ids "$INSTANCE_ID"
  ```
- **Terminate** it when done, which also deletes the root volume by default:
  ```bash
  aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
  ```
- Delete any security group, key pair or copied AMIs (and their snapshots) you created for testing.

---

## Support and contact

- **Bugs and questions:** open a [GitHub issue](../../issues). Please include the AMI ID, region, instance type, the exact error message, and the output of `nvidia-smi` if it runs.
- **Access requests** (sharing the AMI with your AWS account, or a GovCloud build): email [kunandyy@gmail.com](mailto:kunandyy@gmail.com)
- **Maintainer:** Cloud Commercial Holdings
- **LinkedIn:** [linkedin.com/in/kunandy-ouattara-438098344](https://www.linkedin.com/in/kunandy-ouattara-438098344)

Response is best effort. Please do not post AWS account IDs, access keys or other secrets in public issues.

---

## Disclaimer

This AMI is provided as is, without warranty. You are responsible for the AWS charges in your account and for reviewing the image against your own security and compliance requirements before production use. NVIDIA, CUDA and Ubuntu are trademarks of their respective owners. Use of the NVIDIA driver is subject to NVIDIA's license terms.
