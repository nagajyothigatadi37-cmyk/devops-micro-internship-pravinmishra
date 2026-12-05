# Assignment 3 — Deploy a React Application on Azure Using Terraform

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will use Terraform to provision the required Azure infrastructure and automatically deploy the `my-react-app` React application on an Azure Linux virtual machine using a `cloud-init.sh` deployment script passed to the VM through `custom_data`.

You will verify the automated deployment through SSH, confirm that Nginx is running, access the React application through the VM public IP, and destroy the Terraform-managed resources after testing.

---

# Task 0 — Set Up and Verify the Terraform and Azure CLI Environment

## Goal

Prepare your local environment for Terraform deployment by installing Terraform, Azure CLI, and the HashiCorp Terraform extension in VS Code, signing in to your Azure account, and confirming that all required tools are working correctly.

## Evidence

### Screenshot 1 — Terraform Version

Add a screenshot of the terminal showing successful `terraform version` output.

<img width="1167" height="146" alt="Screenshot 2026-12-05 095507" src="https://github.com/user-attachments/assets/7985f600-905f-44f0-a4d9-23a89446a931" />

---

### Screenshot 2 — Azure CLI Version

Add a screenshot of the terminal showing successful `az version` output.

<img width="543" height="162" alt="Screenshot 2026-12-05 100452" src="https://github.com/user-attachments/assets/fa6bf183-6e71-4776-a57b-0be14f998b73" />

---

### Screenshot 3 — HashiCorp Terraform Extension

Add a screenshot of the VS Code Extensions panel showing the HashiCorp Terraform extension installed and enabled.

<img width="1918" height="1013" alt="Screenshot 2026-12-05 100840" src="https://github.com/user-attachments/assets/6cefdb41-0bb5-4d86-be59-d1b1faf92f58" />

---

# Task 1 — Create a New Terraform Project and Define the Infrastructure

## Goal

Create a new Terraform project and define the complete Azure infrastructure required to host the React application using the official Terraform Registry documentation.

The `terraform-react-azure` project must contain:

```text
terraform-react-azure/
├── main.tf
└── cloud-init.sh
```

The Terraform configuration must include:

- Terraform and AzureRM provider configuration
- Resource group
- Virtual network and subnet
- Network Security Group
- SSH rule for TCP port `22`
- HTTP rule for TCP port `80`
- Public IP address
- Network interface
- Linux virtual machine
- `custom_data` configuration referencing `cloud-init.sh`
- Public IP output

The `cloud-init.sh` file must contain the complete automated React application deployment workflow based on the repository instructions.

## Evidence

### Screenshot 4 — Provider, Resource Group, and Network Security Group

Add a screenshot of VS Code showing the AzureRM provider, resource group, and Network Security Group configuration in `main.tf`.

<img width="1918" height="962" alt="Screenshot 2026-12-05 192500" src="https://github.com/user-attachments/assets/0c083b0b-0883-4d10-9be6-b04eb38c28ff" />

<img width="1917" height="770" alt="Screenshot 2026-12-05 192517" src="https://github.com/user-attachments/assets/d9e6ff57-18a0-4b34-a426-913d6333e107" />

<img width="1613" height="636" alt="Screenshot 2026-12-05 192528" src="https://github.com/user-attachments/assets/376e8695-1ae3-4650-89b7-8b753ba7a2ed" />

---

### Screenshot 5 — Linux Virtual Machine and `custom_data`

Add a screenshot of VS Code showing the Linux virtual machine configuration, including the `custom_data` configuration, in `main.tf`.

Ensure that passwords, private keys, account IDs, access tokens, and other sensitive information are hidden.

<img width="1918" height="671" alt="Screenshot 2026-12-05 193559" src="https://github.com/user-attachments/assets/30f5177a-f250-4eb7-ba6c-e01a37ea89cd" />

<img width="1202" height="605" alt="Screenshot 2026-12-05 193608" src="https://github.com/user-attachments/assets/33c164e3-9640-42d4-8665-73b6418c9b7c" />

---

### Screenshot 6 — Completed `cloud-init.sh`

Add a screenshot of VS Code showing the completed `cloud-init.sh` deployment script.

Ensure that no passwords, Azure credentials, access tokens, SSH private keys, or other sensitive information are visible.

<img width="1908" height="950" alt="Screenshot 2026-12-05 194455" src="https://github.com/user-attachments/assets/9a9a1742-c0ca-4d0b-94bc-40832772ffb6" />

<img width="1902" height="948" alt="Screenshot 2026-12-05 194551" src="https://github.com/user-attachments/assets/6ed6f94a-789c-4bff-b1bf-81c3f9378932" />

<img width="1918" height="925" alt="Screenshot 2026-12-05 194623" src="https://github.com/user-attachments/assets/85fb20a7-74ae-4313-a882-558b12c20937" />

<img width="1901" height="940" alt="Screenshot 2026-12-05 194702" src="https://github.com/user-attachments/assets/d58ca882-f51d-4f09-a8c7-7631be33b48d" />

---

### Screenshot 7 — Public IP Output Block

Add a screenshot of VS Code showing the public IP `output` block in `main.tf`.

<img width="1888" height="516" alt="Screenshot 2026-12-05 195306" src="https://github.com/user-attachments/assets/91428ea4-5b13-405c-bff6-0e8657fc0fe4" />

---

# Task 2 — Initialize Terraform

## Goal

Initialize the Terraform working directory and download the required provider components.

## Evidence

### Screenshot 8 — Terraform Initialization

Add a screenshot of the terminal showing successful `terraform init` output.

<img width="1787" height="1000" alt="Screenshot 2026-12-05 122340" src="https://github.com/user-attachments/assets/8ca3bf7d-8b9a-41f4-b9c4-8b936d77c22c" />

---

# Task 3 — Plan and Apply the Configuration

## Goal

Review the Terraform execution plan and provision the Azure infrastructure.

## Evidence

### Screenshot 9 — Terraform Plan

Add a screenshot showing the Terraform plan summary and the proposed resources.

<img width="1135" height="423" alt="Screenshot 2026-12-05 122550" src="https://github.com/user-attachments/assets/4af08909-a5e9-4471-a1c7-24a77c59ff9e" />

---

### Screenshot 10 — Terraform Apply

Add a screenshot showing successful `terraform apply` completion.

<img width="1162" height="338" alt="Screenshot 2026-12-05 122706" src="https://github.com/user-attachments/assets/b824bdc8-18c8-433a-8046-436ab289f8b6" />

---

### Screenshot 11 — VM Public IP Output

Add a screenshot showing the VM public IP address returned by `terraform output`.

<img width="1918" height="577" alt="Screenshot 2026-12-05 200257" src="https://github.com/user-attachments/assets/5c4ec5e7-f42c-45d0-b275-e8e320342c29" />

## VM Public IP Address

Record the public IP address displayed by `terraform output`.

**VM Public IP Address:** vm_public_ip = "20.123.45.67"

---

# Task 4 — Verify the Automated Deployment

## Goal

Connect to the Azure Linux virtual machine and confirm that the cloud-init/user data deployment script completed successfully.

## Evidence

### Screenshot 12 — SSH Connection and Completed React Deployment

Add a screenshot of the SSH terminal showing a successful connection to the Azure VM and evidence that the React application deployment completed.

<img width="1386" height="676" alt="Screenshot 2026-12-05 203727" src="https://github.com/user-attachments/assets/7ef04265-5123-492e-bda2-337e020a7dd9" />

---

### Screenshot 13 — Nginx Service Status

Add a screenshot of the terminal showing that the Nginx service is running successfully.

<img width="1417" height="591" alt="Screenshot 2026-12-05 203854" src="https://github.com/user-attachments/assets/999e9369-cf20-426a-b9d2-e17b74cc12ce" />

---

# Task 5 — Verify the React Application Deployment

## Goal

Confirm that the automatically deployed React application is publicly accessible and functioning correctly.

## Evidence

### Screenshot 14 — React Application in the Browser

Add a screenshot of the browser showing the deployed React application successfully loaded using the Azure VM public IP.

Ensure that the Azure VM public IP is visible in the browser address bar.

<img width="1392" height="917" alt="Screenshot 2026-12-05 204030" src="https://github.com/user-attachments/assets/f286a3c6-efb4-4c00-ace4-f77d9f53393b" />

---

# Task 6 — Destroy the Resources

## Goal

Remove all Azure resources created by Terraform after completing the application deployment and verification.

## Evidence

### Screenshot 15 — Terraform Destroy

Add a screenshot of the terminal showing successful `terraform destroy` completion.

<img width="1030" height="220" alt="Screenshot 2026-12-05 203046" src="https://github.com/user-attachments/assets/cea6ab74-9181-40af-a41d-f55ccf64d299" />

---

# Submission Instructions

- Complete Tasks 0–6 in sequence.
- Include all 15 required screenshots exactly as specified.
- Ensure that your full name is visible in the required screenshots.
- Record the VM public IP address under Task 3.
- Ensure that the submitted evidence clearly matches the required task outputs.
- Include `main.tf` and `cloud-init.sh` in your GitHub submission.
- Do not expose passwords, SSH private keys, account IDs, access tokens, Azure credentials, or other sensitive information.
- Do not store secrets inside `cloud-init.sh`.
- Review all screenshots and project files carefully before submitting through GitHub.

---

# Completion Checklist

- [✅] Installed Terraform and verified it using `terraform version`
- [✅] Installed Azure CLI and verified it using `az version`
- [✅] Signed in to Azure and confirmed the correct subscription
- [✅] Installed and enabled the HashiCorp Terraform extension in VS Code
- [✅] Created the `terraform-react-azure` project
- [✅] Created `main.tf`
- [✅] Defined the Terraform and AzureRM provider configuration
- [✅] Defined the resource group
- [✅] Defined the virtual network and subnet
- [✅] Defined the Network Security Group
- [✅] Configured SSH and HTTP rules
- [✅] Defined the public IP and network interface
- [✅] Created `cloud-init.sh`
- [✅] Reviewed the React application repository instructions
- [✅] Created the complete deployment workflow inside `cloud-init.sh`
- [✅] Defined the Linux virtual machine
- [✅] Connected `cloud-init.sh` to the VM using `custom_data`
- [✅] Used `file()` and `base64encode()` correctly
- [✅] Added the Terraform public IP output
- [✅] Completed `terraform init` successfully
- [✅] Reviewed the Terraform execution plan
- [✅] Completed `terraform apply` successfully
- [✅] Recorded the VM public IP
- [✅] Connected to the VM through SSH
- [✅] Verified that the automated deployment completed successfully
- [✅] Verified that Nginx is running
- [✅] Verified the React application through the browser
- [✅] Completed `terraform destroy` successfully
- [✅] Captured all 15 required screenshots
- [✅] Confirmed that my full name is visible in the required screenshots
- [✅] Checked that no passwords, keys, account IDs, access tokens, or other sensitive information are exposed

---

## About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory), focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations through hands-on experience.

---

## Resources

- React Application Repository: [https://github.com/pravinmishraaws/my-react-app](https://github.com/pravinmishraaws/my-react-app)
- DMI Official Website: [https://dmi.pravinmishra.com](https://dmi.pravinmishra.com)
- University: [https://university.pravinmishra.com](https://university.pravinmishra.com)
- Discord Community: [https://discord.pravinmishra.com](https://discord.pravinmishra.com)
- Blog: [https://dmi.pravinmishra.com/blog](https://dmi.pravinmishra.com/blog)
- YouTube Playlist: [https://www.youtube.com/playlist?list=PLFeSNDtI4Cho](https://www.youtube.com/playlist?list=PLFeSNDtI4Cho)
- Pravin Mishra on LinkedIn: [https://www.linkedin.com/in/pravin-mishra-aws-trainer/](https://www.linkedin.com/in/pravin-mishra-aws-trainer/)
- CloudAdvisory on LinkedIn: [https://www.linkedin.com/company/thecloudadvisory/](https://www.linkedin.com/company/thecloudadvisory/)

---

*This submission is part of the DevOps Micro Internship (DMI) Cohort 3 — Agentic AI Track.*
