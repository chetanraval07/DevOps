# Terraform Practical: Deploy Security Group, HEREDOC in UserData, and Block Explanations

## 1. Prerequisites

-   Linux machine

-   Terraform installed\
    Check version:

    ``` bash
    terraform -v
    ```

-   AWS CLI installed and configured

    ``` bash
    aws configure
    ```

-   IAM user with programmatic access

-   Internet connectivity

## 2. Folder Structure

Create a project directory:

``` bash
mkdir tf-securitygroup
cd tf-securitygroup
```

Files to create:

    provider.tf
    variables.tf
    main.tf
    outputs.tf

## 3. Terraform Configuration

### 3.1 Provider (provider.tf)

``` hcl
provider "aws" {
  region = var.aws_region
}
```

### 3.2 Variables (variables.tf)

``` hcl
variable "aws_region" {
  default = "ap-south-1"
}

variable "instance_type" {
  default = "t2.micro"
}
```

### 3.3 Security Group + EC2 with HEREDOC (main.tf)

``` hcl
resource "aws_security_group" "web_sg" {
  name        = "web-sg"
  description = "Allow SSH and HTTP"

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "web" {
  ami           = "ami-0f58b397bc5c1f2e8"
  instance_type = var.instance_type
  security_groups = [aws_security_group.web_sg.name]

  user_data = <<-EOF
    #!/bin/bash
    apt update -y
    apt install nginx -y
    systemctl start nginx
    echo "Welcome to Terraform Lab" > /var/www/html/index.html
  EOF
}
```

### 3.4 Outputs (outputs.tf)

``` hcl
output "public_ip" {
  value = aws_instance.web.public_ip
}
```

## 4. HEREDOC Explained

HEREDOC allows writing multi-line content without quotes.

Syntax:

    <<-EOF
    content...
    EOF

## 5. Terraform Commands

``` bash
terraform init
terraform validate
terraform plan
terraform apply -auto-approve
terraform output public_ip
terraform destroy -auto-approve
```

## 6. Expected Outputs

-   terraform init downloads provider plugins.
-   terraform apply creates Security Group and EC2 instance.
-   terraform output returns public IP.
-   Browser output shows "Welcome to Terraform Lab".

## 7. Terraform Block Explanations

-   Provider: Defines cloud provider and region.
-   Resource: Represents AWS resources.
-   Variable: Declares input values.
-   Data: Fetches read-only data.
-   Output: Displays values after apply.

## 8. Common Errors and Fixes

  Error            Reason                   Fix
  ---------------- ------------------------ ---------------------
  Invalid AMI      Wrong region             Use correct AMI
  No credentials   AWS CLI not configured   Run aws configure
  UserData fails   HEREDOC formatting       Check EOF alignment

## 9. Assignment Task

Create Terraform config that: - Creates SG with ports 22 and 443. -
Launches EC2 with Apache using HEREDOC. - Outputs Public IP and SG ID. -
Write explanation of UserData and HEREDOC.
