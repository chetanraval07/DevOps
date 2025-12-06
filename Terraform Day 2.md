# Terraform Day-1 Practical Guide (Linux + AWS)

## 📘 Topics Covered
- Install Terraform on Linux
- Write first Terraform script (`main.tf`) to deploy an EC2 instance
- Terraform Lifecycle Explained
- Files Created During Terraform Lifecycle

---

# 1️⃣ Install Terraform on Linux

## Step 1: Update Packages
```bash
sudo apt update -y
sudo apt upgrade -y
```

## Step 2: Install Required Dependencies
```bash
sudo apt install -y gnupg software-properties-common curl
```

## Step 3: Add HashiCorp GPG Key
```bash
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp.gpg
```

## Step 4: Add Official Terraform Repository
```bash
echo "deb [signed-by=/usr/share/keyrings/hashicorp.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
```

## Step 5: Install Terraform
```bash
sudo apt update
sudo apt install -y terraform
```

## Step 6: Verify Installation
```bash
terraform -v
```

---

# 2️⃣ Write First Terraform Script to Launch an EC2 Instance

## Configure AWS CLI
```bash
aws configure
```

---

# 📁 Create Terraform Project
```bash
mkdir terraform-ec2
cd terraform-ec2
```

# 📝 Create `main.tf`
```hcl
provider "aws" {
  region = "ap-south-1"
}

resource "aws_instance" "myec2" {
  ami           = "ami-0ded8326293d3201b"
  instance_type = "t2.micro"

  tags = {
    Name = "Terraform-EC2"
  }
}
```

---

# 🚀 Deploy EC2 using Terraform

## Step 1: Initialize
```bash
terraform init
```

## Step 2: Validate
```bash
terraform validate
```

## Step 3: Plan
```bash
terraform plan
```

## Step 4: Apply
```bash
terraform apply -auto-approve
```

## Step 5: Destroy
```bash
terraform destroy -auto-approve
```

---

# 3️⃣ Terraform Lifecycle

- **init** → initialize directory  
- **validate** → check configuration  
- **plan** → preview changes  
- **apply** → create/update/delete infra  
- **destroy** → remove infra  

---

# 4️⃣ Files Created in Terraform

- **main.tf** → terraform configuration  
- **.terraform/** → provider plugins  
- **terraform.tfstate** → actual state of infra  
- **terraform.tfstate.backup** → backup state  
- **.terraform.lock.hcl** → provider version lock  
