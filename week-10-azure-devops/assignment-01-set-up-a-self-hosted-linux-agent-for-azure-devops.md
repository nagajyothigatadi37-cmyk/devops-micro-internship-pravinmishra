# Assignment 1 — Set Up a Self-Hosted Linux Agent for Azure DevOps (Ubuntu + PAT)

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will set up a self-hosted Azure DevOps build agent on an Ubuntu VM (AWS or Azure), registering it with a Personal Access Token in a dedicated agent pool, running it as a system service, and verifying it by running a test pipeline.

---

# Task 1 — Create a Personal Access Token (PAT)

## Goal

Create a PAT with Agent Pools (Read & Manage) and Build (Read & Execute) scopes, and store it securely.

> No PAT value screenshot required. If you capture the token settings page, ensure the secret value is not visible.

---

# Task 2 — Create an Agent Pool

## Goal

Create a self-hosted agent pool (e.g. `SelfHostedPool`) in Azure DevOps Organization Settings.

### Evidence

#### Screenshot 1 — Azure DevOps Agent Pools page showing the newly created pool

<img width="1152" height="586" alt="Screenshot 2026-12-28 175218" src="https://github.com/user-attachments/assets/85c035ae-eea7-499f-a8fe-e8a7b9ebe324" />

---

# Task 3 — Provision the Ubuntu VM

## Goal

Create an Ubuntu 22.04 (or latest) VM in AWS or Azure with SSH access, and confirm connectivity.

### Evidence

#### Screenshot 2 — Cloud console showing the running Ubuntu VM and its public IP or DNS name

<img width="1147" height="592" alt="image" src="https://github.com/user-attachments/assets/fae3aab4-98a6-4587-a4fc-c4a5762b6a9f" />

---

#### Screenshot 3 — Terminal showing a successful SSH login and Ubuntu version details

<img width="906" height="555" alt="image" src="https://github.com/user-attachments/assets/5ac25d77-4c36-4c5d-a284-4484d6024a4b" />

---

# Task 4 — Install and Configure the Agent

## Goal

Download the Linux agent package, register it with your organization/pool/PAT via `config.sh`, and install/start it as a system service.

### Evidence

#### Screenshot 4 — Terminal showing successful agent configuration without exposing the PAT

<img width="1065" height="747" alt="image" src="https://github.com/user-attachments/assets/7927d2ae-84ab-40ef-b368-7099d0d7f7c8" />

---

#### Screenshot 5 — Terminal showing the agent service running successfully

<img width="1212" height="705" alt="image" src="https://github.com/user-attachments/assets/d3298199-bd1f-4d18-b609-11f848a8403e" />


---

# Task 5 — Verify the Setup

## Goal

Confirm the agent service is running and the agent shows as Online in the Azure DevOps agent pool.

### Evidence

#### Screenshot 6 — Agent Pool listing showing the registered agent online

<img width="1832" height="936" alt="image" src="https://github.com/user-attachments/assets/53c1e097-7c6c-42b0-8ae8-39b51416194c" />

---

# Task 6 — Run a Test Pipeline

## Goal

Create and run a YAML pipeline targeting the self-hosted pool, running `uname -a`, `whoami`, and `df -h` on the VM.

### Evidence

#### Screenshot 7 — Successful test pipeline run output in Azure DevOps showing the Linux commands

<img width="1826" height="947" alt="image" src="https://github.com/user-attachments/assets/dff6ec72-9f82-4a58-9cf4-84afa294fe23" />

---

### Notes

Note the cloud platform used, your Azure DevOps organization/project name, and the agent pool name. Describe any issue you faced and how you resolved it.

Cloud Platform: Microsoft Azure
Azure DevOps Organization: nagajyothigatadi37-cmyk
Azure DevOps Project: [Enter your actual project name]
Agent Pool Name: DMI-Ubuntu-Pool

Issues Faced and Resolution:
Initially, I faced difficulty understanding the difference between the Azure Portal and Azure DevOps. I learned that Azure Portal is used to manage cloud resources, while Azure DevOps is used to manage projects, pipelines, and self-hosted agents.
I also understood the importance of creating a Personal Access Token (PAT) with the correct permissions, including Agent Pools (Read & Manage) and Build (Read & Execute). I made sure to keep the PAT secure and avoid exposing it in screenshots or configuration files.

Learning Outcome:
I learned how Azure DevOps agent pools work, why self-hosted Linux agents are useful, and how Ubuntu VMs can be connected to Azure DevOps for pipeline execution.

---

# Submission Instructions

- Add all required screenshots in your submission
- Do not display the PAT, SSH private key, or other secrets in screenshots or logs

---

# Completion Checklist

- [✅] Task 1: PAT created with required scopes and stored securely
- [✅] Task 2: Self-hosted agent pool created (Screenshot 1)
- [✅] Task 3: Ubuntu VM provisioned and SSH verified (Screenshots 2–3)
- [✅] Task 4: Agent installed, registered, and running as a service (Screenshots 4–5)
- [✅] Task 5: Agent verified Online (Screenshot 6)
- [✅] Task 6: Test pipeline run successfully (Screenshot 7)
- [✅] Platform/org/pool details and issue notes written (Notes)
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
