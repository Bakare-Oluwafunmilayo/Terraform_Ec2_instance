#  Terraform AWS EC2 Instance
This project uses **Terraform** to provision an **Amazon EC2 instance** on AWS. This Terraform script provisions a single Amazon EC2 instance in a specified AWS region. It uses an AWS key pair (for SSH access) and a security group that allows SSH traffic.It’s a foundational example of Infrastructure as Code (IaC) ... you define your server setup in code, and Terraform handles provisioning automatically.

##  What It Does
- Creates a security group allowing SSH (port 22)
- Launches a `t2.micro` EC2 instance using an Amazon Linux 2 AMI
- Outputs the instance’s public IP

##  How to Use
```bash
terraform init
terraform plan
terraform apply

🪶 Requirements
1. AWS account and credentials configured
2. Terraform installed (terraform -v)
3. Existing AWS key pair (update key_name in main.tf)
