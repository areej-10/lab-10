# lab-10
Lab 10: GH CLI Codespaces + AWS + Terraform Automation
📖 Overview
This lab demonstrates how to use the GitHub CLI to manage development environments (Codespaces) and use Terraform to provision a modularized AWS infrastructure. The project emphasizes CLI-driven workflows, infrastructure as code (IaC) best practices, and automated VPC/Subnet creation.

🎯 Objectives
Install and authenticate GitHub CLI in a local environment.

Manage GitHub Codespaces via the command line.

Provision a modular AWS infrastructure including VPCs, Subnets, and EC2 instances.

Utilize Terraform modules for networking and security.

Verify deployment through SSH and Nginx configuration.

🛠 Task List & Documentation
Task 1: GitHub CLI & Codespace Setup
Installed the GitHub CLI on a local machine, authenticated with GitHub, and initialized a Codespace environment for development.

Deliverables: task1_gh_install.png, task1_codespace_list.png, task1_codespace_ssh_connected.png.

Task 2: Provider & Variable Configuration
Configured the Terraform AWS provider and defined variables for region, CIDR blocks, and instance types to ensure a flexible deployment.

Deliverables: task2_provider_config.png, task2_variables_tf.png.

Task 3: Modular Infrastructure Creation
Developed Terraform modules to separate concerns:

Networking Module: Handles VPC, Public/Private Subnets, and Internet Gateways.

Security Module: Manages Security Groups for Web and Backend servers.

Deliverables: task3_networking_module.png, task3_security_module.png, task3_terraform_init.png.

Task 4: Infrastructure Deployment
Executed the Terraform plan to build the environment in the AWS us-east-1 (or specified) region.

Commands: terraform plan, terraform apply -auto-approve.

Deliverables: task4_terraform_plan_output.png, task4_terraform_apply_success.png.

Task 5: Verification & Post-Deployment
Verified the infrastructure by retrieving public IP addresses and performing an SSH handshake with the Nginx web server.

Deliverables: task5_terraform_apply_recreated.png, task5_aws_console_instances.png.

🚀 Key Outputs
Upon successful completion, Terraform provides the following outputs for administrative use:

Public IP: The entry point for the Nginx Load Balancer.

Instance IDs: Unique identifiers for the provisioned EC2 instances.

Private IPs: Internal addresses for backend communication.

🧹 Cleanup
To prevent ongoing AWS costs, all resources were destroyed using:

Bash

terraform destroy -auto-approve
Verification: Confirmed that all 15 resources were successfully destroyed.

📝 Student Information
Name: Areej Fatima

Reg No: BSE-2023-010

Semester: VA
