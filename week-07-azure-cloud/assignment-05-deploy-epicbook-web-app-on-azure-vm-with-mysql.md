# Assignment 5 — Deploy EpicBook Web App on Azure VM with Azure Database for MySQL

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will deploy the EpicBook web application on Azure using an Ubuntu Virtual Machine to host the frontend and backend, and Azure Database for MySQL Flexible Server (private access) to store user and product data. You will build the network, provision the resources, deploy the application, and prove that the complete user flow works through the VM's public IP.

---

# Task 1 — Create Network Infrastructure

## Goal

Create a VNet (10.0.0.0/16) with a public subnet (10.0.1.0/24) for the VM and a private subnet (10.0.2.0/24) for MySQL, with NSGs allowing HTTP (80)/SSH (22) publicly and MySQL (3306) only from the VM subnet, plus a Public IP and Network Interface for the VM.

### Evidence

#### Screenshot 1 — Virtual Network overview showing the 10.0.0.0/16 address space and both subnets

<img width="1298" height="926" alt="Screenshot 2026-12-02 183053" src="https://github.com/user-attachments/assets/b11759ff-0446-4ca3-83dd-5e2467baf9e8" />


---

#### Screenshot 2 — Public and private NSG inbound rules showing ports 80, 22, and restricted 3306 access

<img width="1321" height="905" alt="Screenshot 2026-12-02 183158" src="https://github.com/user-attachments/assets/b21206fc-6704-4a65-9282-89c6be026f94" />

---

#### Screenshot 3 — Public IP and Network Interface association for the Virtual Machine

<img width="1336" height="907" alt="Screenshot 2026-12-02 183233" src="https://github.com/user-attachments/assets/da6ae0d4-4ff2-4e76-bb04-67f23af9386d" />

---

# Task 2 — Provision Azure Virtual Machine

## Goal

Launch an Ubuntu 22.04 LTS VM (Standard B1s or equivalent) in the public subnet, and install Node.js, npm, Nginx, Git, and MySQL Client.

### Evidence

#### Screenshot 4 — Virtual Machine overview showing Ubuntu, size, public IP, and subnet

<img width="1322" height="881" alt="Screenshot 2026-12-02 183348" src="https://github.com/user-attachments/assets/de162736-e041-49f7-9fde-33518c86c47a" />

---

#### Screenshot 5 — Terminal showing successful software installation or installed-version checks

<img width="1292" height="747" alt="Screenshot 2026-12-02 183619" src="https://github.com/user-attachments/assets/0042beb8-3b3b-4a83-962e-2bf86a43bc2d" />

---

# Task 3 — Deploy the EpicBook Application

## Goal

Clone the EpicBook repository, install dependencies, build the frontend, configure Nginx to serve it, and configure the Node.js/Express.js backend to connect to MySQL using environment variables.

### Evidence

#### Screenshot 6 — Terminal showing the EpicBook repository cloned and dependencies installed

<img width="1220" height="557" alt="Screenshot 2026-12-02 183732" src="https://github.com/user-attachments/assets/bb6dfee1-0692-4e4f-9033-7436cfca1489" />

---

#### Screenshot 7 — Nginx configuration or service status proving the frontend is configured to be served

<img width="1268" height="716" alt="Screenshot 2026-12-02 183805" src="https://github.com/user-attachments/assets/94ceada6-e4bc-427e-b952-13f0da2b9bf6" />

---

#### Screenshot 8 — Backend process or listening-port evidence (without exposing environment-variable secrets)

<img width="1182" height="521" alt="Screenshot 2026-12-02 183837" src="https://github.com/user-attachments/assets/f7179da6-5280-4548-8eaa-647f906f2df5" />

---

# Task 4 — Setup Azure Database for MySQL

## Goal

Create a private Azure Database for MySQL Flexible Server (VNet Integration) in the private subnet, create the database user and schema, import the SQL dump, and restrict access to the VM subnet only.

### Evidence

#### Screenshot 9 — MySQL Flexible Server overview showing Private access (VNet Integration)

<img width="1328" height="923" alt="Screenshot 2026-12-02 183948" src="https://github.com/user-attachments/assets/ee88da2c-57d6-41c0-93c0-f3a181ce5ed5" />

---

#### Screenshot 10 — Networking configuration showing the private subnet and restricted access

<img width="1296" height="928" alt="Screenshot 2026-12-02 184027" src="https://github.com/user-attachments/assets/43aba98b-e841-45e0-9e9f-0c943c78e033" />

---

#### Screenshot 11 — MySQL Client output showing the EpicBook database or imported tables (no password visible)

<img width="1246" height="781" alt="Screenshot 2026-12-02 184054" src="https://github.com/user-attachments/assets/6160935a-859c-4247-a85c-35d7e71ae192" />

---

# Task 5 — Test End-to-End Functionality

## Goal

Confirm the EpicBook application loads through the VM's public IP and that viewing products, adding items to the cart, and placing orders all work.

### Evidence

#### Screenshot 12 — Browser showing the EpicBook application with the Virtual Machine public IP visible

<img width="1257" height="793" alt="Screenshot 2026-12-02 184205" src="https://github.com/user-attachments/assets/3ea54ed5-1e08-4c6e-a5bc-4c5778d12135" />

---

#### Screenshot 13 — Proof of a successful database-backed action (viewing products, adding to cart, or placing an order)

<img width="1299" height="847" alt="Screenshot 2026-12-02 184301" src="https://github.com/user-attachments/assets/7f88d9d6-bbc5-4d40-b7a9-71cb5f0b6c98" />

---

#### Public IP URL

Paste the public IP URL of your Virtual Machine here:

http://20.219.145.87/

---

# Submission Instructions

- Add all required screenshots in your submission
- Include the Virtual Machine public IP URL
- Do not expose database passwords, connection strings, or subscription IDs

---

# Completion Checklist

- [✅] Task 1: Network foundation created with public/private subnets and NSGs (Screenshots 1–3)
- [✅] Task 2: VM provisioned and required software installed (Screenshots 4–5)
- [✅] Task 3: EpicBook frontend and backend deployed (Screenshots 6–8)
- [✅] Task 4: Private Azure Database for MySQL created and data imported (Screenshots 9–11)
- [✅] Task 5: End-to-end functionality validated (Screenshots 12–13, Public IP URL)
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
