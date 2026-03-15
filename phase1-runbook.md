# Phase 1 Runbook --- AWS Infrastructure & Jenkins Setup

## Objective

The goal of Phase‑1 is to set up the foundational infrastructure
required for the DevOps pipeline. This includes creating a custom VPC,
configuring networking, launching an EC2 instance for Jenkins, and
installing the necessary tools required for CI/CD and Kubernetes
deployment.

------------------------------------------------------------------------

# 1. Create Custom VPC

Navigate to:

AWS Console → VPC → Create VPC

Configuration:

  Parameter        Value
  ---------------- -------------
  Name             devops-vpc
  CIDR Block       10.0.0.0/16
  DNS Hostnames    Enabled
  DNS Resolution   Enabled

This VPC isolates the DevOps infrastructure from AWS default networking.

------------------------------------------------------------------------

# 2. Create Subnets

Navigate to:

VPC → Subnets → Create Subnet

Create the following subnets:

  Subnet Name        Type      Example CIDR
  ------------------ --------- --------------
  public-subnet-1    Public    10.0.1.0/24
  public-subnet-2    Public    10.0.2.0/24
  private-subnet-1   Private   10.0.3.0/24
  private-subnet-2   Private   10.0.4.0/24

Public subnets host internet‑facing resources such as Jenkins, while
private subnets will host EKS worker nodes and databases.

------------------------------------------------------------------------

# 3. Create Internet Gateway

Navigate to:

VPC → Internet Gateways → Create

Configuration:

Name: devops-igw

Attach to the VPC:

Actions → Attach to VPC → devops-vpc

------------------------------------------------------------------------

# 4. Create NAT Gateway

Navigate to:

VPC → NAT Gateways → Create NAT Gateway

Configuration:

Subnet: public-subnet-1\
Elastic IP: Allocate new

This allows private subnets to access the internet securely.

------------------------------------------------------------------------

# 5. Configure Route Tables

Navigate to:

VPC → Route Tables

## Public Route Table

Route:

0.0.0.0/0 → Internet Gateway

Associated subnets:

-   public-subnet-1
-   public-subnet-2

## Private Route Table

Route:

0.0.0.0/0 → NAT Gateway

Associated subnets:

-   private-subnet-1
-   private-subnet-2

------------------------------------------------------------------------

# 6. Create Security Group for Jenkins

Navigate to:

EC2 → Security Groups → Create

Configuration:

Name: jenkins-sg\
VPC: devops-vpc

Inbound rules:

  Port   Source   Purpose
  ------ -------- ------------
  22     My IP    SSH
  8080   My IP    Jenkins UI

This ensures Jenkins is not publicly exposed.

------------------------------------------------------------------------

# 7. Create IAM Role for Jenkins

Navigate to:

IAM → Roles → Create Role

Trusted entity:

EC2

Attach policies such as:

-   AmazonEC2ContainerRegistryFullAccess
-   AmazonEKSClusterPolicy
-   AmazonEKSWorkerNodePolicy

Role name:

jenkins-ec2-role

------------------------------------------------------------------------

# 8. Launch Jenkins EC2 Instance

Navigate to:

EC2 → Launch Instance

Configuration:

  Parameter               Value
  ----------------------- ------------------
  Name                    jenkins-server
  AMI                     Ubuntu 22.04
  Instance Type           t3.medium
  Subnet                  public-subnet-1
  Auto Assign Public IP   Enabled
  IAM Role                jenkins-ec2-role
  Storage                 20GB gp3

Security Group:

jenkins-sg

Key Pair:

devops-key.pem

------------------------------------------------------------------------

# 9. Connect to the Server

From your local machine:

ssh -i devops-key.pem ubuntu@`<EC2_PUBLIC_IP>`{=html}

Expected prompt:

ubuntu@ip-10-0-x-x:\~\$

------------------------------------------------------------------------

# 10. Update the System

sudo apt update && sudo apt upgrade -y

------------------------------------------------------------------------

# 11. Install Java

sudo apt install openjdk-17-jdk -y

Verify:

java -version

------------------------------------------------------------------------

# 12. Install Docker

sudo apt install docker.io -y

Enable Docker:

sudo systemctl enable docker\
sudo systemctl start docker

Verify:

docker --version

------------------------------------------------------------------------

# 13. Install AWS CLI

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o
"awscliv2.zip"\
unzip awscliv2.zip\
sudo ./aws/install

Verify:

aws --version

------------------------------------------------------------------------

# 14. Install kubectl

curl -LO https://dl.k8s.io/release/v1.28.0/bin/linux/amd64/kubectl\
chmod +x kubectl\
sudo mv kubectl /usr/local/bin/

Verify:

kubectl version --client

------------------------------------------------------------------------

# 15. Install Git

sudo apt install git -y

Verify:

git --version

------------------------------------------------------------------------

# 16. Install Jenkins

Start Jenkins:

sudo systemctl start jenkins\
sudo systemctl enable jenkins

Verify:

sudo systemctl status jenkins

Expected output:

active (running)

------------------------------------------------------------------------

# 17. Access Jenkins

Open in browser:

http://`<EC2_PUBLIC_IP>`{=html}:8080

Unlock Jenkins:

sudo cat /var/lib/jenkins/secrets/initialAdminPassword

------------------------------------------------------------------------

# 18. Install Required Plugins

Install the following plugins:

-   Git
-   Pipeline
-   Docker Pipeline
-   AWS Credentials
-   Kubernetes CLI

------------------------------------------------------------------------

# 19. Configure Docker Permissions

sudo usermod -aG docker ubuntu\
sudo usermod -aG docker jenkins

Reconnect to apply changes.

Verify:

docker ps

And:

sudo su - jenkins\
docker ps

------------------------------------------------------------------------

# 20. Verification

Run the following commands:

java -version\
docker --version\
aws --version\
kubectl version --client\
git --version\
docker ps

If all commands work successfully, Phase‑1 setup is complete.

------------------------------------------------------------------------

# Phase 1 Completed

Infrastructure is ready for:

Phase 2 --- Amazon EKS Cluster Setup
