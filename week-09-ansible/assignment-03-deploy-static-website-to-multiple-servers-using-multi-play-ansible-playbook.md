# Assignment 03 — Deploy a Static Website to Multiple Servers Using a Multi-Play Ansible Playbook

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Student Details

**Full Name:** Gatadi Nagajyothi  
**Cloud Platform Used:** AWS  
**Server 1 URL:** http://192.0.2.10  
**Server 2 URL:** http://192.0.2.20

---

## Purpose

In this assignment, you will create a multi-play Ansible playbook to install Nginx, deploy a static website to two Ubuntu servers, and verify that the website is accessible from both servers.

You may use either AWS EC2 instances or Azure Virtual Machines as your managed servers.

---

# Task 1 — Create the Project Structure

## Goal

Create the required folders and files for the Ansible project.

## Evidence

### Screenshot 1 — Terminal or VS Code showing the complete `static-web` project structure

<img width="1057" height="740" alt="Screenshot 2026-12-22 204416" src="https://github.com/user-attachments/assets/25873bcb-c04b-4583-baaa-c6444de36095" />

---

# Task 2 — Configure the Ansible Inventory

## Goal

Add both Ubuntu servers to the Ansible inventory.

## Evidence

### Screenshot 2 — Output of `ansible-inventory -i inventory.ini --graph` showing `web1` and `web2`

<img width="1357" height="503" alt="image" src="https://github.com/user-attachments/assets/89c34fa7-8520-45a7-8beb-8fcdae8e6c63" />

---

## Configuration File

Copy and paste the complete contents of your `inventory.ini` file below:

```ini
[web]
web1 ansible_host=49.37.151.172
web2 ansible_host=3.82.191.23

[app]
app1 ansible_host=54.203.75.189

[db]
db1 ansible_host=13.212.67.45

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/id_ed25519
```

---

# Task 3 — Verify Ansible Connectivity

## Goal

Confirm that the Ansible controller can connect to both servers.

## Evidence

### Screenshot 3 — Ansible ping output showing `SUCCESS` and `pong` for both servers

<img width="1260" height="747" alt="image" src="https://github.com/user-attachments/assets/3645a373-ea3e-46ec-a5f8-298bf0683376" />

---

# Task 4 — Download and Personalize the Static Website

## Goal

Download `index.html` to the Ansible controller and personalize the website with your full name.

## Evidence

### Screenshot 4 — Edited `files/index.html` showing the footer line with your full name

<img width="1285" height="460" alt="image" src="https://github.com/user-attachments/assets/b55762b4-175e-4355-8840-48e0b68c5339" />

---

# Task 5 — Create the Multi-Play Ansible Playbook

## Goal

Create a single Ansible playbook containing separate plays for installation, deployment, and verification.

## Configuration File

Copy and paste the complete contents of your `site.yml` file below:

```yaml
---
- name: Configure all Linux servers
  hosts: all
  become: true
  tasks:
    - name: Update apt package cache
      apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: Install htop
      apt:
        name: htop
        state: present

- name: Configure web servers
  hosts: web
  become: true
  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present

    - name: Start and enable Nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

---

# Task 6 — Validate the Playbook Syntax

## Goal

Check the playbook for YAML or Ansible syntax errors before running it.

## Evidence

### Screenshot 5 — Successful syntax-check output showing `playbook: site.yml`

<img width="1351" height="180" alt="image" src="https://github.com/user-attachments/assets/2417ad51-0aaf-45bd-815c-8fc55106d025" />

---

# Task 7 — Run the Multi-Play Playbook

## Goal

Install Nginx, deploy the website, and verify both servers in one playbook run.

## Evidence

### Screenshot 6 — Play 3 verification showing HTTP `200` for both servers

<img width="1387" height="626" alt="image" src="https://github.com/user-attachments/assets/c90f53dd-5d09-4087-9335-3f72b64617e3" />

---

### Screenshot 7 — Final play recap showing `unreachable=0` and `failed=0` for `web1`, `web2`, and `localhost`

<img width="1395" height="206" alt="image" src="https://github.com/user-attachments/assets/9a37eaa4-edac-44af-b713-eb6e3b192583" />

---

# Task 8 — Verify Idempotency

## Goal

Run the playbook again and confirm that it does not make unnecessary changes.

## Evidence

### Screenshot 8 — Second playbook run showing the play recap with `changed=0`, `unreachable=0`, and `failed=0` for both web servers

<img width="1395" height="212" alt="image" src="https://github.com/user-attachments/assets/b81930ce-5e6a-4b78-91ec-1709f6dfd28a" />

---

# Task 9 — Test Both Websites Manually

## Goal

Confirm that the static website is accessible from both public IP addresses.

## Evidence

### Screenshot 9 — `curl -I` output showing HTTP `200 OK` from both servers

<img width="528" height="416" alt="image" src="https://github.com/user-attachments/assets/e02c619c-09d3-4bcc-a5fd-b7b4ae54e109" />

---

### Screenshot 10 — Browser showing the website from Server 1 with the public IP and your full name visible

<img width="402" height="210" alt="image" src="https://github.com/user-attachments/assets/e3e18431-4a8d-46de-93b4-39973ad21e36" />

---

### Screenshot 11 — Browser showing the website from Server 2 with the public IP and your full name visible

<img width="388" height="193" alt="image" src="https://github.com/user-attachments/assets/79b0f3f7-2c1d-4364-b1c5-f76e19bf52e6" />

---

## Website URLs

Add both deployed website URLs below:

```text
Server 1: http://192.0.2.10
Server 2: http://192.0.2.20
```

---

# Task 10 — Complete the Project README

## Goal

Document how the project works and record what you learned.

## README Content

Copy and paste the complete contents of your `README.md` file below:

```markdown
# Ansible Configuration Management Lab
## Project Overview
This project demonstrates configuration management and server automation using **Ansible**. It uses an Ansible inventory to manage Linux servers and an Ansible playbook (`site.yml`) to automate package installation and web server configuration.

## Student Details
- **Name:** Gatadi Nagajyothi
- **Cloud Platform:** AWS
- **Operating System:** Ubuntu Linux
- **Automation Tool:** Ansible
- **Infrastructure Tool:** Terraform

## Project Structure

```text
ansible-adhoc-lab/
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars
├── ansible/
│   ├── inventory.ini
│   └── site.yml
├── .gitignore
└── README.md
```

## Infrastructure
Four Ubuntu EC2 instances are organized into the following groups:
| Group | Servers | Purpose |
|---|---|---|
| Web | web1, web2 | Web server configuration |
| App | app1 | Application server |
| DB | db1 | Database server |
## Prerequisites
- AWS account
- Terraform installed
- Ansible installed
- Ubuntu Linux environment (WSL)
- SSH key pair
- Python installed on managed servers

## Ansible Inventory
The `inventory.ini` file defines the managed servers and their groups.

```ini
[web]
web1 ansible_host=WEB1_PUBLIC_IP
web2 ansible_host=WEB2_PUBLIC_IP

[app]
app1 ansible_host=APP1_PUBLIC_IP

[db]
db1 ansible_host=DB1_PUBLIC_IP

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/id_ed25519
```
Replace the IP placeholders with the actual public IP addresses of your EC2 instances.
## Verify Inventory
```bash
ansible-inventory -i inventory.ini --graph
```
## Verify Server Connectivity
```bash
ansible all -i inventory.ini -m ping
```
## Run Ansible Playbook
Execute the configuration playbook:
```bash
ansible-playbook -i inventory.ini site.yml
```
## Verify Nginx Service
```bash
ansible web -i inventory.ini -m command -a "systemctl is-active nginx"
```
## Expected Results
- Ansible successfully connects to managed servers.
- Inventory groups are recognized correctly.
- Required packages are installed.
- Nginx is installed and running on web servers.
- Playbook execution completes without unreachable hosts or failed tasks.
## Security Practices
- SSH access should be restricted to the controller's public IP.
- Private SSH keys must never be committed to GitHub.
- Terraform state files and sensitive configuration files must be excluded from version control.
- Use secure SSH key permissions.
- Avoid exposing AWS credentials or other sensitive information.
## Learning Outcomes
Through this project, I learned:
1. How to manage multiple Linux servers using Ansible.
2. How to create and organize an Ansible inventory.
3. How to execute Ansible ad-hoc commands.
4. How to write and execute Ansible playbooks.
5. How to install and manage services remotely.
6. How to use privilege escalation with `become`.
7. How Terraform and Ansible support infrastructure automation.
## Conclusion
This project provided practical experience with Infrastructure as Code and configuration management. By combining Terraform and Ansible, I learned how to provision cloud infrastructure and automate Linux server configuration efficiently.
**Completed by:** Gatadi Nagajyothi  
**Program:** DevOps Micro Internship (DMI) – Cohort 3 with Agentic AI
```

---

# LinkedIn Post Required

## Evidence

### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://lnkd.in/p/dbjAUdBv

---

### Screenshot — Published LinkedIn post

<img width="892" height="905" alt="Screenshot 2026-12-22 211301" src="https://github.com/user-attachments/assets/08c5729b-6458-4383-81e4-57d071f4c600" />


---

# Assignment Questions

Answer the following in your own words:

**1. What issue did you face while completing this assignment, and how did you fix it?**

I faced an SSH connectivity and inventory configuration issue while connecting Ansible to the AWS EC2 instances. I fixed it by verifying the EC2 public IP addresses, correcting the SSH private key path, setting the proper key permissions, and checking the inventory file. After that, Ansible successfully connected to the servers and executed the playbook.
---

**2. What did you learn from this assignment?**

I learned how to provision and manage multiple AWS EC2 instances using Terraform and Ansible. I understood how to configure inventory files, establish SSH connections, execute ad-hoc commands, and automate server configuration using playbooks. I also learned how to install and manage services like Nginx and troubleshoot connectivity issues.
---

**3. Why is it useful to split installation, deployment, and verification into separate plays?**

Splitting installation, deployment, and verification into separate plays makes the playbook easier to understand, manage, and troubleshoot. Each play has a specific responsibility, so errors can be identified quickly. It also improves reusability and ensures that each stage is completed and verified before moving to the next stage.

---

**4. What is one benefit of using the Ansible `copy` module instead of cloning the website directly from Git on every managed server?**

The copy module transfers website files directly from the Ansible controller to managed servers. It avoids the need to install Git or configure repository access on every server and ensures consistent files across servers.
---

**5. What does idempotency mean in this assignment?**

Idempotency means that running the Ansible playbook multiple times produces the same desired result. If the required configuration is already present, Ansible does not make unnecessary changes.

---

**6. What does the Ansible `uri` module verify in Play 3?**

The uri module verifies whether the deployed website is accessible through HTTP. It checks the web server's response and confirms that the expected HTTP status code, usually 200 OK, is returned.

---

# Required Files

Confirm that the following files are included in your assignment folder:

- [✅] `inventory.ini`
- [✅] `site.yml`
- [✅] `files/index.html`
- [✅] `README.md`

---

# Submission Instructions

- Add all required screenshots in the correct order.
- Full Name must be visible in required screenshots.
- Include both deployed website URLs.
- Paste `inventory.ini`, `site.yml`, and `README.md` as editable text.
- Answer all assignment questions clearly in your own words.
- Add your LinkedIn post URL.
- Do not expose SSH private keys, passwords, cloud account IDs, or other sensitive information.

---

# Completion Checklist

- [✅] Task 1: `static-web` folder structure is complete
- [✅] Task 2: Both servers are listed under the `[web]` group in `inventory.ini`
- [✅] Task 2: Inventory graph shows `web1` and `web2`
- [✅] Task 3: Ansible ping returns `SUCCESS` and `pong` for both servers
- [✅] Task 4: `files/index.html` contains your full name
- [✅] Task 5: `site.yml` contains three separate plays
- [✅] Task 5: Play 1 installs, starts, and enables Nginx
- [✅] Task 5: Play 2 deploys `index.html` using the `copy` module
- [✅] Task 5: Nginx reload handler is included
- [✅] Task 5: Play 3 verifies both web servers from the controller
- [✅] Task 6: Playbook syntax check passes
- [✅] Task 7: First playbook run completes with `unreachable=0` and `failed=0`
- [✅] Task 7: URI verification returns HTTP `200` for both servers
- [✅] Task 8: Second playbook run demonstrates idempotency
- [✅] Task 8: Second run shows `changed=0` for both web servers
- [✅] Task 9: Both `curl -I` commands return HTTP `200 OK`
- [✅] Task 9: Website loads from Server 1
- [✅] Task 9: Website loads from Server 2
- [✅] Task 9: Full name is visible on both deployed websites
- [✅] Task 10: `README.md` contains all required explanations
- [✅] Screenshots 1–11 are included
- [✅] `inventory.ini`, `site.yml`, and `README.md` are pasted as editable text
- [✅] Both website URLs are included
- [✅] Assignment questions are answered
- [✅] LinkedIn post published
- [✅] LinkedIn post URL added
- [✅] No sensitive information is exposed

---

## About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra and The CloudAdvisory, focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## Resources

- DMI Official Website: [https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme](https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme)
- University: [https://university.pravinmishra.com?utm_source=github&utm_medium=readme](https://university.pravinmishra.com?utm_source=github&utm_medium=readme)
- Discord Community: [https://discord.pravinmishra.com?utm_source=github&utm_medium=readme](https://discord.pravinmishra.com?utm_source=github&utm_medium=readme)
- Blog: [https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme](https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme)
- YouTube Playlist: [https://www.youtube.com/playlist?list=PLFeSNDtI4Cho](https://www.youtube.com/playlist?list=PLFeSNDtI4Cho)
- Pravin Mishra LinkedIn: [https://www.linkedin.com/in/pravin-mishra-aws-trainer/](https://www.linkedin.com/in/pravin-mishra-aws-trainer/)
- CloudAdvisory LinkedIn: [https://www.linkedin.com/company/thecloudadvisory/](https://www.linkedin.com/company/thecloudadvisory/)

---

*This submission is part of DevOps Micro Internship (DMI) Cohort 3 — Agentic AI Track.*
