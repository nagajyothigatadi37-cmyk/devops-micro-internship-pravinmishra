# Assignment 2 — Deploy a React App on an Azure VM (Ubuntu + Nginx)

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will provision a secure Ubuntu virtual machine in Microsoft Azure, build the `my-react-app` React application, and serve the production static build through Nginx. You will validate the deployment from the VM's public IP.

---

# Task 1 — Create a Resource Group

## Goal

Create the Azure Resource Group `react-app-rg` in a region close to you.

### Evidence

#### Screenshot 1 — Resource Group overview showing the name and region

<img width="1906" height="921" alt="Screenshot 2026-12-02 140105" src="https://github.com/user-attachments/assets/565ba2aa-40e9-4f10-aef8-633e111f0764" />

---

# Task 2 — Provision Ubuntu VM (20.04) with Correct Networking

## Goal

Create an Ubuntu 20.04 LTS VM (size B1s) with a Network Security Group allowing SSH (22, restricted to your IP where possible) and HTTP (80).

### Evidence

#### Screenshot 2 — Azure VM overview page showing the VM name, Resource Group, and region

<img width="1153" height="478" alt="Screenshot 2026-12-02 142419" src="https://github.com/user-attachments/assets/59c5a251-c59a-4fab-9214-b644d076fd01" />

<img width="563" height="282" alt="Screenshot 2026-12-02 142502" src="https://github.com/user-attachments/assets/3405c3f2-7237-4434-8ed6-fb49040cf1c8" />

---

#### Screenshot 3 — Network Security Group inbound rules showing ports 22 and 80 allowed

<img width="559" height="286" alt="Screenshot 2026-12-02 142550" src="https://github.com/user-attachments/assets/cc571cd2-1845-4db1-80ea-cc4929cdd85b" />


---

# Task 3 — SSH into the Azure VM

## Goal

Connect to the VM over SSH and confirm the Linux prompt is visible.

### Evidence

#### Screenshot 4 — Terminal showing a successful SSH login with the prompt visible

<img width="1202" height="865" alt="Screenshot 2026-12-02 143202" src="https://github.com/user-attachments/assets/0895d268-9c1b-4662-b093-4fff24ab6f33" />


---

# Task 4 — Update OS and Install Prerequisites (Git, Node.js, npm)

## Goal

Update Ubuntu and install Git, Node.js, and npm.

### Evidence

#### Screenshot 5 — Terminal output showing `node -v` and `npm -v`

<img width="1244" height="805" alt="Screenshot 2026-12-02 143439" src="https://github.com/user-attachments/assets/7939060a-be7e-40bb-8531-5d629ada1a9a" />

---

# Task 5 — Clone and Build the React App

## Goal

Clone `my-react-app`, install dependencies, and run `npm run build` to produce the `build/` directory.

### Evidence

#### Screenshot 6 — Terminal showing successful `npm run build` completion and `ls -la build` output

<img width="1257" height="833" alt="Screenshot 2026-12-02 143641" src="https://github.com/user-attachments/assets/15ea4865-b198-4aee-bdde-5df86c01a82f" />

---

# Task 6 — Install and Configure Nginx to Serve the React Build

## Goal

Install Nginx and configure it to serve the `build/` directory with `try_files $uri /index.html;` for SPA routing support.

### Evidence

#### Screenshot 7 — Successful `sudo nginx -t` output

<img width="1137" height="225" alt="Screenshot 2026-12-02 143914" src="https://github.com/user-attachments/assets/96a4bb2b-3d0a-4a89-8d46-13e2bd03b37c" />


---

#### Screenshot 8 — Nginx configuration snippet showing the build root and `try_files` directive

<img width="1080" height="609" alt="Screenshot 2026-12-02 144026" src="https://github.com/user-attachments/assets/56cf0c5b-6d5e-40f7-b325-d21742754d12" />


---

# Task 7 — Test the Deployment (Public IP)

## Goal

Confirm the React app loads through the VM's public IP, navigation works, and a nested route still works after a page refresh.

### Evidence

#### Screenshot 9 — Browser showing the React app with the public IP visible in the address bar

<img width="1727" height="854" alt="Screenshot 2026-12-02 175429" src="https://github.com/user-attachments/assets/f9e01ec3-1f8a-49c7-bd0e-f3fe71883427" />

---

# Task 8 — Basic Hardening (Recommended)

## Goal

Restrict the SSH Network Security Group rule to your IP if not already restricted, and confirm the firewall does not block port 80.

### Evidence

#### Screenshot 10 (optional) — Network Security Group rule showing SSH restricted to your IP

<img width="1915" height="910" alt="Screenshot 2026-12-02 175835" src="https://github.com/user-attachments/assets/c321fd52-1496-4e7b-b5e7-fde6da1e4add" />

---

# Submission Instructions

- Add all required screenshots in your submission
- Do not expose SSH private keys, passwords, or Azure account information

---

# Completion Checklist

- [✅] Task 1: Resource Group created (Screenshot 1)
- [✅] Task 2: Ubuntu VM provisioned with correct NSG rules (Screenshots 2 & 3)
- [✅] Task 3: SSH access verified (Screenshot 4)
- [✅] Task 4: Git, Node.js, and npm installed (Screenshot 5)
- [✅] Task 5: React app built successfully (Screenshot 6)
- [✅] Task 6: Nginx configured with SPA routing support (Screenshots 7 & 8)
- [✅] Task 7: App verified via the VM public IP, including route refresh (Screenshot 9)
- [✅] Task 8: SSH hardening applied (Screenshot 10, optional)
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
