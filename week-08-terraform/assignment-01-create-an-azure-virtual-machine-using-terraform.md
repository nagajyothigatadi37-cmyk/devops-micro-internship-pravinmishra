# Assignment 1 — Create an Azure Virtual Machine using Terraform

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will use Terraform to provision a complete Azure Virtual Machine environment, including a resource group, virtual network, subnet, public IP, network interface, and a Linux-based virtual machine. You will set up and verify the required local tools, define the infrastructure in Terraform, initialize the project, review and apply the plan, verify the running VM through Azure CLI, capture the public IP output, and destroy the resources after testing.

---

# Task 0 — Set Up and Verify the Terraform and Azure CLI Environment

## Goal

Prepare your local environment for Terraform deployment by installing Terraform, Azure CLI, and the HashiCorp Terraform extension in VS Code, signing in to your Azure account, and confirming that all required tools are working correctly.

### Evidence

#### Screenshot 1 — Terminal showing successful `terraform version` output

<img width="1167" height="146" alt="Screenshot 2026-12-05 095507" src="https://github.com/user-attachments/assets/7723a2fe-6ddf-4a45-b86d-39f477894b9b" />

---

#### Screenshot 2 — Terminal showing successful `az version` output

<img width="543" height="162" alt="Screenshot 2026-12-05 100452" src="https://github.com/user-attachments/assets/fac5299d-828c-45b9-bb1a-3e2b50a5c9d6" />

---

#### Screenshot 3 — VS Code Extensions panel showing the HashiCorp Terraform extension installed and enabled

<img width="1918" height="1013" alt="Screenshot 2026-12-05 100840" src="https://github.com/user-attachments/assets/ac2e39ed-1a1c-4ffd-b7d9-74405ca594c0" />

---

# Task 1 — Create a New Terraform Project and Define the Infrastructure

## Goal

Create a new Terraform project and define the complete Azure Virtual Machine environment in `main.tf` by using the official Terraform Registry documentation.

### Evidence

#### Screenshot 4 — VS Code showing the AzureRM provider configuration and resource group configuration in `main.tf`

<img width="947" height="627" alt="Screenshot 2026-12-05 101847" src="https://github.com/user-attachments/assets/bcca78db-4eb6-4be9-8fd9-7e4eee76de65" />

---

#### Screenshot 5 — VS Code showing the Linux virtual machine configuration and public IP `output` block in `main.tf`. Ensure that the VM password is hidden or redacted

<img width="1918" height="707" alt="Screenshot 2026-12-05 105554" src="https://github.com/user-attachments/assets/a2ba1bd7-e46c-4116-b968-84706eab33e2" />

---

# Task 2 — Initialize Terraform

## Goal

Initialize the Terraform working directory and download the required provider components.

### Evidence

#### Screenshot 6 — Terminal showing the successful `terraform init` output

<img width="1897" height="1007" alt="Screenshot 2026-12-05 111030" src="https://github.com/user-attachments/assets/50838efc-b064-4ff8-a7ce-b55acc81bd3b" />

---

# Task 3 — Plan and Apply the Configuration

## Goal

Review the Terraform execution plan and provision the Azure resources.

### Evidence

#### Screenshot 7 — Terraform plan summary showing the proposed resources

<img width="1146" height="391" alt="Screenshot 2026-12-05 111426" src="https://github.com/user-attachments/assets/3c23b533-a640-49e6-91dc-b84e995be3e6" />
 
---

#### Screenshot 8 — Terraform apply output showing successful completion

<img width="1122" height="342" alt="Screenshot 2026-12-05 111446" src="https://github.com/user-attachments/assets/212cc804-e23f-4e07-bb19-ae94ae83ff6a" />

---

#### Screenshot 9 — Terraform output showing the public IP address of the VM

<img width="1095" height="650" alt="Screenshot 2026-12-05 111628" src="https://github.com/user-attachments/assets/d0c3e1ef-e853-43a9-bd0a-a54e8bda28c7" />

### Question

VM Public IP Address: "20.197.62.45"
---

# Task 4 — Verify the Deployment

## Goal

Confirm through Azure CLI that the virtual machine was created successfully and is currently running.

### Evidence

#### Screenshot 10 — Azure CLI output showing the deployed VM name and `VM running` status

<img width="1145" height="455" alt="Screenshot 2026-12-05 114258" src="https://github.com/user-attachments/assets/0c982ce9-4f24-41a9-b8f9-8c701829ca8d" />

---

# Task 5 — Destroy the Resources

## Goal

Remove all Azure resources created by Terraform after completing the deployment and verification.

### Evidence

#### Screenshot 11 — Terminal showing successful `terraform destroy` completion

<img width="1150" height="600" alt="Screenshot 2026-12-05 114343" src="https://github.com/user-attachments/assets/8f20173c-be11-4031-a7d9-fd52e77ef83a" />

---

# Submission Instructions

- Complete all tasks in sequence and include all required screenshots specified in Tasks 0–5.
- Do not expose passwords, keys, account IDs, or other sensitive information in screenshots.

---

# Completion Checklist

[✅] Installed Terraform and verified it using `terraform version`
[✅] Installed Azure CLI and verified it using `az version`
[✅] Signed in to Azure using `az login`
[✅] Confirmed the correct Azure subscription
[✅] Installed and enabled the HashiCorp Terraform extension in VS Code
[✅] Created the `terraform-azure-vm` project directory and `main.tf`
[✅] Added the Terraform and AzureRM provider configuration
[✅] Defined the resource group, virtual network, subnet, public IP, and network interface
[✅] Defined the Linux virtual machine with username and password-based authentication
[✅] Added the Terraform output for the VM public IP address
[✅] Completed `terraform init` successfully
[✅] Reviewed the Terraform execution plan using `terraform plan`
[✅] Completed `terraform apply` successfully
[✅] Captured and recorded the VM public IP using `terraform output`
[✅] Verified that the VM is running using Azure CLI
[✅] Completed `terraform destroy` successfully
[✅]Captured all required screenshots
[✅] Checked that no passwords, keys, account IDs, or other sensitive information are visible in the screenshots

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) Cohort 3 — Agentic AI Track.*
