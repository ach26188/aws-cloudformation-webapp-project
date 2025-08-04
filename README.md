# AWS CloudFormation Midterm Project

## Author: Alexander Ho  
Course: IT 451

---

## 📚 Overview
This project demonstrates the use of **AWS CloudFormation** to provision and manage cloud infrastructure using Infrastructure-as-Code (IaC). The focus is on deploying a PHP web application hosted on EC2 instances, managing resources such as S3 buckets, and implementing scaling and load balancing.

---

## ✅ Tasks Completed

### **Task 1: Create an S3 Bucket via CloudFormation**
- Created a CloudFormation stack using `lab1.yaml`.
- Provisioned an Amazon S3 bucket with public access.
- Verified the stack creation and resource in the AWS S3 console.

### **Task 2: Delete the Stack and Verify Deletion**
- Deleted the `Lab-1` stack.
- Confirmed that the associated S3 bucket was also deleted.

### **Task 3: Retain S3 Bucket on Deletion**
- Used `lab2.yaml` template with `DeletionPolicy: Retain`.
- Created a new S3 bucket using CloudFormation.
- Deleted the stack and verified that the bucket persisted.

### **Task 4: Deploy a PHP Web App with EC2**
- Launched a stack using `lab3.yaml`.
- Created an IAM Role and EC2 instance.
- Installed Apache and PHP via CloudFormation helper scripts (`cfn-init`, `cfn-hup`).
- Verified deployment by accessing a public IP showing the sample PHP app.

### **Task 5: Modify Stack to Scale Resources**
- Updated the stack parameter `ENV` from `dev` to `prod`.
- This changed the instance type from `t2.micro` to `t2.small`.
- Verified update via CloudFormation and EC2 dashboard.

---

## 🔨 Tools & Services Used
- AWS CloudFormation (YAML)
- EC2, S3, IAM
- Elastic IP
- Amazon Linux AMI
- Apache Web Server + PHP
- CloudFormation helper scripts (`cfn-init`, `cfn-hup`)

---

## 🧠 Key Learnings
- Infrastructure-as-Code (IaC) allows repeatable, version-controlled provisioning.
- `DeletionPolicy: Retain` is critical when you want to preserve stateful resources.
- `cfn-init` and `cfn-hup` help manage software configuration inside EC2s.
- CloudFormation Parameters, Mappings, and Outputs allow for customizable and reusable templates.

---

## 📸 Screenshot Directory
All step-by-step screenshots are organized and included in the `screenshots/` directory as required by the project instructions.

---

## 🚀 Next Steps
- Refactor templates using modular nested stacks.
- Add a WAF or ACM certificate for HTTPS access.
- Expand EC2 into an Auto Scaling Group with a Load Balancer.
- Add CloudWatch Alarms and Metrics.

---

## 📁 Repo Structure (Suggested)
```
aws-cloudformation-webapp-project/
├── templates/
│   ├── lab1.yaml
│   ├── lab2.yaml
│   └── lab3.yaml
├── screenshots/
│   ├── task1_create_stack.png
│   ├── ...
├── README.md
```

---

## 📝 Attribution
This project was completed as part of IT 451 coursework and includes screenshots and steps following structured lab instructions.
