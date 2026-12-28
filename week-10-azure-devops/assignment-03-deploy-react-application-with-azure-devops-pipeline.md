# Assignment 3 — Deploy React Application with Azure DevOps Pipeline

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will build and deploy the `my-react-app` React application to an Ubuntu VM using a multi-stage Azure Pipeline (Build → Test → Publish → Deploy) over SSH, with automatic triggering on commits to `main`.

---

# Task 1 — Import the React App

## Goal

Import `https://github.com/pravinmishraaws/my-react-app` into Azure Repos and confirm `package.json` and `src/` are visible.

### Evidence

#### Screenshot 1 — Azure Repos showing the imported React project with `package.json` and `src/` visible

<img width="1827" height="952" alt="image" src="https://github.com/user-attachments/assets/59f8de6b-826b-4d02-af04-faabff72b3d3" />

---

# Task 2 — Prepare the Target VM

## Goal

Provision a new Ubuntu VM with Terraform (ports 22/80 open) and prepare Nginx/`/var/www/html` with Ansible.

### Evidence

#### Screenshot 2 — Terraform output or cloud console showing the new VM and public IP

<img width="1827" height="926" alt="image" src="https://github.com/user-attachments/assets/c23f11e1-cd8f-4493-b9f9-5200604968a7" />

---

#### Screenshot 3 — Terminal showing Ansible completed successfully and Nginx is active

<img width="532" height="452" alt="image" src="https://github.com/user-attachments/assets/571fd70f-c5a0-4ce3-8cf8-c303a0dc8f46" />

---

# Task 3 — Create or Update the SSH Service Connection

## Goal

Point the `ubuntu-nginx-ssh` Service Connection to the new VM and validate it.

### Evidence

#### Screenshot 4 — SSH Service Connection page showing the new VM connection and successful validation, with the password hidden

<img width="1827" height="940" alt="image" src="https://github.com/user-attachments/assets/57cac768-8271-47a9-a18e-08f55848d309" />

---

# Task 4 — Author a Multi-Stage Pipeline (YAML)

## Goal

Create the Build (npm install/build), Test (`npm test -- --watchAll=false`, blocking on failure), Publish (publish `build/` as `react_build`), and Deploy (copy artifact to `/var/www/html`, restart Nginx via SSH) stages, triggered on `main`.

### Evidence

#### Screenshot 5 — Azure Pipeline YAML definition with the Build, Test, Publish, and Deploy sections visible

<img width="1831" height="957" alt="image" src="https://github.com/user-attachments/assets/0561ab8c-1a4f-4b3b-aa17-fe8b579c4889" />

---

# Task 5 — Run and Verify

## Goal

Confirm a commit to `main` triggers the pipeline, all four stages succeed, the build artifact is on the VM, and the React app is live.

### Evidence

#### Screenshot 6 — Pipeline run summary showing Build, Test, Publish, and Deploy succeeded

<img width="1827" height="945" alt="image" src="https://github.com/user-attachments/assets/416cb292-98b5-4029-a2e6-83a9a8c65a6c" />

---

#### Screenshot 7 — Terminal or pipeline output showing `/var/www/html` after deployment

<img width="692" height="426" alt="image" src="https://github.com/user-attachments/assets/e7266e67-d161-42c4-bf36-5fb595768fbd" />

---

#### Screenshot 8 — Browser showing the running React application with the public IP visible

<img width="1813" height="926" alt="image" src="https://github.com/user-attachments/assets/defeb6a6-dc3a-494f-b3d3-9eae0f487efb" />

---

# LinkedIn Post (Required)

## Goal

Publish a LinkedIn post about the completed assignment, mentioning the Build/Test/Publish/Deploy flow and that commits to `main` trigger automatic deployment, with public/"Anyone" visibility and at least one link or image.

## Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://lnkd.in/p/d4gDvvpT

---

#### Screenshot — Published LinkedIn post showing the text and at least one link or image

<img width="1247" height="727" alt="Screenshot 2026-12-28 184236" src="https://github.com/user-attachments/assets/61575a76-43e2-40cd-a38c-0c3f68244f56" />

---

# Submission Instructions

- Add all required screenshots in your submission
- Do not reveal VM passwords, tokens, private keys, or service-connection secrets

---

# Completion Checklist

- [✅] Task 1: React app imported into Azure Repos (Screenshot 1)
- [✅] Task 2: New VM provisioned and Nginx configured (Screenshots 2–3)
- [✅] Task 3: SSH Service Connection updated and validated (Screenshot 4)
- [✅] Task 4: Multi-stage YAML pipeline authored (Screenshot 5)
- [✅] Task 5: All four stages succeeded and app verified (Screenshots 6–8)
- [✅] LinkedIn post published and URL submitted
- [✅] No sensitive data exposed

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
