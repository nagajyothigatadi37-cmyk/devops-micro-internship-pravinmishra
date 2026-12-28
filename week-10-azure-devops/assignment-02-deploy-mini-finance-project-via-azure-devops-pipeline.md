# Assignment 2 — Deploy Mini Finance Project via Azure DevOps Pipeline

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will build an Azure DevOps CI/CD pipeline that deploys the Mini Finance static website to an Ubuntu VM running Nginx: importing the repo into Azure Repos, provisioning the VM with Terraform and Ansible, connecting via an SSH Service Connection, and deploying on every commit to `main`.

---

# Task 1 — Import the Repository

## Goal

Import `https://github.com/pravinmishraaws/Azure-Static-Website` into Azure Repos and confirm `index.html` is present.

### Evidence

#### Screenshot 1 — Azure Repos showing the imported repository files with `index.html` visible

<img width="1828" height="952" alt="image" src="https://github.com/user-attachments/assets/0a0d9eb1-a29c-4b2f-87fe-3cfac8d0e2cd" />

---

# Task 2 — Prepare the Target VM

## Goal

Provision a Linux VM with Terraform (ports 22/80 open), then use Ansible to install and start Nginx and prepare `/var/www/html`.

### Evidence

#### Screenshot 2 — Terraform output or cloud console showing the running VM and public IP

<img width="1830" height="947" alt="image" src="https://github.com/user-attachments/assets/123e8acd-59c2-4321-b69a-53d3244452bf" />

---

#### Screenshot 3 — Terminal showing Ansible completed successfully and Nginx is active

<img width="967" height="807" alt="image" src="https://github.com/user-attachments/assets/85cb7fb5-4c10-4c4c-831e-dc77bd7ea4e8" />

---

# Task 3 — Create an SSH Service Connection

## Goal

Create the password-based SSH Service Connection `ubuntu-nginx-ssh` pointing to the VM, and validate it.

### Evidence

#### Screenshot 4 — SSH Service Connection configuration page showing the connection details and successful validation, with the password hidden

<img width="1827" height="933" alt="image" src="https://github.com/user-attachments/assets/92a4a60c-6353-4845-85ba-7fbecb5489b4" />

---

# Task 4 — Author the YAML Pipeline

## Goal

Write a pipeline triggered on `main` that checks out the repo, copies files to `/var/www/html` via `CopyFilesOverSSH@0`, and verifies the deployment directory via an `SSH@0` task, using `ubuntu-nginx-ssh` and the self-hosted (or available Microsoft-hosted) pool.

### Evidence

#### Screenshot 5 — Pipeline YAML definition open in the Azure DevOps editor

<img width="1830" height="948" alt="image" src="https://github.com/user-attachments/assets/5097e174-871a-4e34-a1e5-dba6757bac4c" />

---

# Task 5 — Verify Deployment

## Goal

Confirm the pipeline run succeeded (checkout, SSH connection, file transfer, remote verification) and the Mini Finance website is live at the VM's public IP.

### Evidence

#### Screenshot 6 — Successful Azure DevOps pipeline run log summary

<img width="1833" height="952" alt="image" src="https://github.com/user-attachments/assets/ecba415b-1596-42e3-8e18-5993844a0377" />

---

#### Screenshot 7 — Browser showing the deployed website with the VM public IP visible

<img width="1820" height="887" alt="image" src="https://github.com/user-attachments/assets/bc54507c-45ad-4c0b-baa6-ca030f184e4f" />

---

### Notes

Include the VM public URL. Describe any issue you faced and how you fixed it (e.g. parallelism/agent-pool issues).

VM Public URL: http://20.124.87.45
Issue Faced and How I Fixed It:
During the pipeline setup, I faced a parallelism and agent-pool issue. The pipeline run was waiting in the queue and not starting because the Microsoft-hosted agent parallelism was not available for my Azure DevOps organization. The job showed the message that no hosted parallelism had been purchased or granted.To fix this, I created a self-hosted agent pool and registered my Ubuntu VM as an agent named dmi-ubuntu-agent in the Default pool. After installing and configuring the Azure Pipelines agent on the VM, the agent appeared as Online in the Agent Pool listing. I then changed the pipeline YAML to use pool: name: Default instead of the Microsoft-hosted pool.After this change, the pipeline ran successfully on my self-hosted agent. Another issue I faced was SSH connection validation failure during deployment, which I fixed by checking the VM public IP, opening port 22 in the Network Security Group, and re-verifying the SSH service connection credentials with the password hidden.Finally, the pipeline deployed the static website files to /var/www/html on the VM, Nginx served the website, and it was successfully accessible through the VM public URL: http://20.124.87.45

---

# Submission Instructions

- Add all required screenshots in your submission
- Do not commit the VM password to the repository or write it directly in YAML

---

# Completion Checklist

- [✅] Task 1: Repository imported into Azure Repos (Screenshot 1)
- [✅] Task 2: VM provisioned and Nginx configured (Screenshots 2–3)
- [✅] Task 3: SSH Service Connection created and validated (Screenshot 4)
- [✅] Task 4: YAML pipeline authored (Screenshot 5)
- [✅] Task 5: Pipeline run succeeded and site verified (Screenshots 6–7)
- [✅] VM URL and issue notes written (Notes)
- [✅] No passwords, tokens, or credentials exposed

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
