# Assignment 4 — Capstone: Automate the EpicBook Application with Dual Pipelines

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this capstone assignment, you will design a complete DevOps automation workflow for EpicBook across two repositories and two Azure DevOps pipelines: an Infra Pipeline (`infra-epicbook`, Terraform) that provisions the network, frontend/backend VMs, and MySQL database, and an App Pipeline (`theepicbook`, Ansible) that consumes the Terraform outputs, configures the servers, and deploys EpicBook end to end.

---

# Task 1 — Prepare Repositories

## Goal

Prepare `infra-epicbook` (Terraform for network, frontend/backend VMs, MySQL, with `app_public_ip` and `mysql_fqdn` outputs) and `theepicbook` (application code, Ansible roles/playbooks, inventory template, MySQL variable files), keeping infrastructure and application responsibilities separated.

### Evidence

#### Screenshot 1 — Both repositories showing their required files and separation of responsibilities

<img width="1835" height="955" alt="image" src="https://github.com/user-attachments/assets/fd77ffc2-1c20-4ab1-a259-f5b6bf31d6a5" />

---

# Task 2 — Create Azure Service Connection

## Goal

Create and validate an Azure Resource Manager SPN service connection (Tenant ID, Subscription ID, Client ID, Client Secret) for the Infra Pipeline.

### Evidence

#### Screenshot 2 — Azure Resource Manager service connection showing successful configuration with secrets hidden

<img width="1833" height="932" alt="image" src="https://github.com/user-attachments/assets/5b781ab3-b235-48c9-8114-e7359b03d2f4" />

---

# Task 3 — Create Infra Pipeline

## Goal

Create a YAML pipeline for `infra-epicbook` that authenticates via the SPN connection and runs `terraform init`/`plan`/`apply`, producing `app_public_ip` and `mysql_fqdn`.

### Evidence

#### Screenshot 3 — Infra Pipeline run showing `terraform apply` completion and the `app_public_ip` and `mysql_fqdn` outputs

<img width="1823" height="705" alt="image" src="https://github.com/user-attachments/assets/e333ff1b-b4eb-4f14-9d57-22cd5709e0ad" />

---

#### Screenshot 4 — Azure Portal confirming the provisioned resources

<img width="1827" height="941" alt="image" src="https://github.com/user-attachments/assets/d249ce75-e705-48a1-9275-a77cd184ddee" />

---

# Task 4 — Create App Pipeline

## Goal

Upload the SSH private key to Azure DevOps Secure Files, create a YAML pipeline for `theepicbook` that installs Ansible, downloads the key, manually incorporates the Infra Pipeline's `app_public_ip`/`mysql_fqdn` outputs into the inventory/variables, and runs the playbook to configure the frontend/backend and deploy EpicBook behind Nginx.

### Evidence

#### Screenshot 5 — App Pipeline run summary showing successful completion

<img width="1827" height="717" alt="image" src="https://github.com/user-attachments/assets/02380bd5-b8cd-40e2-b761-7f2b33c81ea6" />

---

#### Screenshot 6 — Ansible playbook output showing successful configuration with `failed=0`

<img width="1828" height="697" alt="image" src="https://github.com/user-attachments/assets/db252788-204d-49c0-93e3-dedf871eafa3" />

---

# Task 5 — Verify End-to-End Workflow

## Goal

Confirm both pipelines succeeded, the EpicBook application loads through the frontend public IP via Nginx, and a backend feature confirms successful MySQL connectivity.

### Evidence

#### Screenshot 7 — Browser displaying the running EpicBook application with the frontend public IP visible

<img width="1687" height="878" alt="image" src="https://github.com/user-attachments/assets/3aa997e7-7b78-4bcc-9204-18b7d2ae0af5" />

---

### Notes

Record the frontend public application URL and a short issue-and-resolution note, if applicable.

Frontend Public Application URL: http://20.124.87.47
Issue and Resolution Note:
Initially, the EpicBook frontend was not connecting to the backend and MySQL database after deployment. This was resolved by updating the backend environment variables with the correct mysql_fqdn (epicbook-mysql.mysql.database.azure.com), allowing the frontend VM public IP in the MySQL firewall rules, and opening the required ports in the Network Security Group. After re-running the App Pipeline, Ansible completed with failed=0 and the application loaded successfully in the browser.

---

# LinkedIn Post (Required)

## Goal

Publish a LinkedIn post about the completed capstone project, mentioning the two-repository/dual-pipeline model, Terraform + Ansible responsibilities, and one end-to-end verification result, with public/"Anyone" visibility and at least one link or image.

## Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://lnkd.in/p/d5N8cjyA

---

#### Screenshot — Published LinkedIn post showing the text and at least one link or image

![Uploading Screenshot 2026-12-28 185726.png…]()

---

# Submission Instructions

- Add all required screenshots in your submission
- Do not commit or expose the Client Secret, SSH private key, database password, or other credentials

---

# Completion Checklist

- [✅] Task 1: `infra-epicbook` and `theepicbook` repositories prepared with clean separation (Screenshot 1)
- [✅] Task 2: Azure Resource Manager SPN service connection created and validated (Screenshot 2)
- [✅] Task 3: Infra Pipeline provisioned resources and produced outputs (Screenshots 3–4)
- [✅] Task 4: App Pipeline configured servers and deployed EpicBook (Screenshots 5–6)
- [✅] Task 5: End-to-end workflow verified, including MySQL connectivity (Screenshot 7)
- [✅] Frontend URL and issue notes written (Notes)
- [✅] LinkedIn post published and URL submitted
- [✅] No secrets exposed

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
