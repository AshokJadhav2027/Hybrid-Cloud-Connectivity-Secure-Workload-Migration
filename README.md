# Hybrid Cloud Connectivity and Secure Exposure Architecture

[![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=fff)](https://www.terraform.io/)
[![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white)](https://www.ansible.com/)
[![AWS](https://custom-icon-badges.demolab.com/badge/AWS-%23FF9900.svg?logo=aws&logoColor=white)](https://aws.amazon.com/)
[![WireGuard](https://img.shields.io/badge/WireGuard-88171A)](https://www.wireguard.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)

**[Leggi la versione italiana](README_IT.md)**

## ✨ Overview

This project builds an **automated, low-cost hybrid cloud setup** that securely connects a local network to AWS. It follows **Infrastructure as Code (IaC)** and **security hardening** practices, and is designed with **AWS Free Tier** limits in mind.

### The Problem
Services running on a local Raspberry Pi need to be reachable from the internet, without port forwarding on the home router or exposing the local network to public threats.

### The Solution
An automated pipeline creates an **AWS EC2 instance (t3.micro)** that acts as a **secure gateway**. A **site-to-site WireGuard tunnel** connects the Raspberry Pi to this instance, and an **Nginx reverse proxy** forwards incoming traffic through the tunnel.

### Key Features
* **Infrastructure as Code:** All AWS resources are created with **Terraform**.
* **Configuration management:** **Ansible** playbooks configure both ends and are safe to run repeatedly.
* **Restricted access:** Security Groups allow SSH and WireGuard traffic only from one whitelisted IP address.
* **Automated deployment:** Goes from an empty environment to a working VPN tunnel with two steps.
* **Cost control:** Uses a t3.micro instance and gp3 storage, with no Elastic IP.

---

## 🏗️ Architecture

### 1. Why WireGuard instead of OpenVPN or IPsec?
* **Performance:** WireGuard offers high throughput and low latency, which matters on small devices such as the Raspberry Pi. It runs in the Linux kernel, avoiding the context-switching overhead of userspace VPNs like OpenVPN.
* **Security:** Its small codebase (about 4,000 lines) is easier to audit and reduces the attack surface. It uses modern cryptography, including ChaCha20-Poly1305.

### 2. Infrastructure as Code
* **Terraform** creates and manages the VPC, subnets, Security Groups and EC2 instance, so the environment can be reproduced consistently.
* **Ansible** installs and configures software on the EC2 instance and the Raspberry Pi, including the WireGuard key exchange.

### 3. Cost and Dynamic IP Handling
* **No Elastic IP:** The instance uses an automatically assigned public IP. Note that AWS charges for public IPv4 addresses beyond any free allowance, so check your plan.
* **Dynamic inventory:** Because the public IP can change, Terraform writes it to an Ansible inventory file, and Ansible updates the Raspberry Pi's WireGuard endpoint on each deployment.

---

## 🛠️ Tech Stack

| Component | Technology | Role |
|-----------|------------|------|
| **Provisioning** | **Terraform** | VPC, subnets, EC2, Security Groups, IAM |
| **Configuration** | **Ansible** | Package installation, WireGuard and Nginx setup |
| **Secure tunnel** | **WireGuard** | UDP-based VPN |
| **Edge proxy** | **Nginx** | Reverse proxy and traffic routing (SSL termination planned) |
| **OS** | **Ubuntu 24.04 LTS** | Server operating system |

---

## 🚀 Deployment

### Prerequisites

#### 1. Install the required tools

Install these on your control node (Linux or macOS):

- **Terraform:** [Download page](https://developer.hashicorp.com/terraform/downloads)
- **Ansible:** `pip install ansible` or your package manager
- **AWS CLI:** [Installation guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- **Git:** your package manager

Verify the installations:
```bash
terraform --version
ansible --version
aws --version
```

#### 2. Configure AWS credentials

Choose one of these options.

**Option A: AWS CLI (recommended)**
```bash
aws configure
```
Enter the following when prompted:
- **AWS Access Key ID:** your IAM access key
- **AWS Secret Access Key:** your IAM secret key
- **Default region:** `eu-central-1` (or your preferred region)
- **Default output format:** `json`

**Option B: Environment variables**
```bash
export AWS_ACCESS_KEY_ID="your-access-key-id"
export AWS_SECRET_ACCESS_KEY="your-secret-access-key"
export AWS_DEFAULT_REGION="eu-central-1"
```

> The IAM user needs permissions for `EC2`, `VPC` and `Budgets`. `AdministratorAccess` works for testing. For production, create a least-privilege policy.

#### 3. Prepare the Raspberry Pi (or local server)

Ansible needs SSH access from your control node to the Raspberry Pi.

**Generate an SSH key pair (if you don't have one)**
```bash
# Check for an existing key
ls -la ~/.ssh/id_rsa.pub

# If none exists, generate one (replace the email)
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

**Copy the public key to the Raspberry Pi**
```bash
# Replace 'ubuntu' with your username and the IP with your Pi's IP
ssh-copy-id ubuntu@192.168.0.99
```
This adds your key to `~/.ssh/authorized_keys` on the Pi, so you can log in without a password.

**Test the connection**
```bash
ssh ubuntu@192.168.0.99
```

> Ansible will not work until this succeeds. Common causes of failure:
> - Wrong username (run `whoami` on the Pi)
> - SSH service not running (`sudo systemctl start ssh`)
> - Firewall blocking port 22

#### 4. Clone and configure the repository

```bash
git clone https://github.com/ashokjadhav2027/aws-hybrid-cloud-connectivity.git
cd aws-hybrid-cloud-connectivity
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` with your values:
```hcl
my_home_ip         = "YOUR_PUBLIC_IP/32"
notification_email = "your@email.com"
rpi_ip             = "192.168.0.99"
```

### Provisioning

**1. Create the infrastructure (Terraform)**
```bash
terraform init
terraform apply
```
This creates the VPC, Security Groups and EC2 instance, generates SSH keys, and writes the Ansible inventory.

**2. Configure the servers (Ansible)**
```bash
cd ansible
ansible-playbook site.yml
```
This installs WireGuard, generates keys, configures the tunnel and sets up the Nginx reverse proxy.

> `ansible.cfg` sets `inventory.ini` as the default inventory.

---

## 🔒 Security

* **Network isolation:** Uses a custom VPC instead of the default one.
* **Least-privilege access:** SSH (port 22) and WireGuard (port 51820) are allowed only from the administrator's IP.
* **Key management:** Terraform generates SSH keys for each deployment. Ansible generates WireGuard keys at run time, and they are never stored in the repository.

---

**Author:** Ashok Jadhav
