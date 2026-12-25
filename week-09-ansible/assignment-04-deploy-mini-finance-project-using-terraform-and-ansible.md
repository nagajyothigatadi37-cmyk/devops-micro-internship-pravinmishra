# Assignment 04 — Deploy Mini Finance on Azure Using Terraform and Ansible

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will provision Azure infrastructure using Terraform and deploy the Mini Finance website using an Ansible multi-play playbook.

Terraform will create the Azure Virtual Machine and networking resources. Ansible will install Nginx, clone the Mini Finance repository, deploy the website, and verify the deployment.

---

# Task 1 — Create the Project Structure

## Goal

Create separate directories and files for the Terraform infrastructure and Ansible configuration.

### Evidence

#### Screenshot 1 — Terminal or VS Code showing the complete `mini-finance` project structure

<img width="1562" height="901" alt="image" src="https://github.com/user-attachments/assets/412860cc-bb0e-43c5-ac96-33fc78abf0f1" />

---

### Notes

- Created the complete mini-finance project directory structure.
- Organized the project files and folders in a clear and systematic manner.
- Verified that all required files and directories are present.
- Maintained a clean and organized structure to make the project easier to understand, manage, and maintain.
- This structure provides a foundation for implementing and testing the mini-finance application.

---

# Task 2 — Create the Azure Infrastructure Using Terraform

## Goal

Use Terraform to provision an Ubuntu Virtual Machine with the required Azure networking and security resources.

### Evidence

#### Screenshot 2 — Terraform code showing the `Allow-SSH` rule for port `22` and the `Allow-HTTP` rule for port `80`

<img width="1802" height="932" alt="Screenshot 2026-12-25 173301" src="https://github.com/user-attachments/assets/2b4ee64d-9b9f-4918-8b1f-d65070ed345b" />

---

#### Screenshot 3 — Terraform code showing the association between `nsg-mini-finance` and `nic-mini-finance`

<img width="1797" height="965" alt="Screenshot 2026-12-25 173519" src="https://github.com/user-attachments/assets/62b9fe32-6f3c-4c3a-9a69-b7a9d6dd1daa" />

---

### Notes

- Configured the Azure provider using Terraform.
- Created an Azure Resource Group, Virtual Network, and Subnet.
- Configured a Network Security Group (NSG) with SSH (Port 22) and HTTP (Port 80) inbound rules.
- Restricted SSH access to my public IP address for better security.
- Created a Static Standard Public IP address.
- Configured a Network Interface (NIC) and associated it with the NSG.
- Prepared an Ubuntu 22.04 LTS virtual machine configuration with SSH key-based authentication.
- Added a Terraform output to display the VM's public IP address.

---

# Task 3 — Initialize and Apply the Terraform Configuration

## Goal

Format and validate the Terraform configuration, review the execution plan, and provision the Azure infrastructure.

### Evidence

#### Screenshot 4 — End of the `terraform apply` output showing `Apply complete!` with no errors

<img width="957" height="488" alt="image" src="https://github.com/user-attachments/assets/6bb14b12-a950-433b-bbbb-dc504ec8b414" />

---

#### Screenshot 5 — Output of `terraform output public_ip` showing the VM’s public IP address

<img width="620" height="106" alt="image" src="https://github.com/user-attachments/assets/467c9d50-11ec-45c5-a156-2da4ebaae9c3" />

---

### Notes

In this task, I learned how to use Terraform to provision AWS infrastructure and configure virtual machines. I understood how to define resources, configure security groups, and manage SSH access using IP addresses. I also learned the importance of using variables and outputs to make Terraform configurations reusable and easier to manage. Overall, this assignment improved my practical knowledge of Infrastructure as Code (IaC) and AWS resource management.

---

# Task 4 — Verify Passwordless SSH Access

## Goal

Confirm that the Ansible controller can connect to the Terraform-provisioned Azure VM using SSH key authentication.

### Evidence

#### Screenshot 6 — Passwordless SSH command and the returned `mini-finance` hostname

<img width="1112" height="207" alt="image" src="https://github.com/user-attachments/assets/b34f9428-cf06-41bc-83af-26d04e592a3b" />

---

### Notes

In this task, I learned how to connect to an AWS EC2 instance using passwordless SSH authentication with a private key. I configured SSH access securely and verified the connection by executing the hostname command. The returned mini-finance hostname confirmed that the connection was successful. I also understood the importance of restricting SSH access to a trusted IP address for better security.

---

# Task 5 — Create the Ansible Inventory and Verify Connectivity

## Goal

Add the Terraform-provisioned Azure VM to the Ansible inventory and confirm that Ansible can connect to it.

### Evidence

#### Screenshot 7 — Ansible ping output showing `SUCCESS` and `pong` from the Azure VM

<img width="1041" height="257" alt="image" src="https://github.com/user-attachments/assets/26813cb1-5d4e-4599-9d64-a7e64c5f18eb" />

---

### Configuration File

Copy and paste the complete contents of your `ansible/inventory.ini` file below:

ini

[azure]
azure-vm ansible_host=20.198.123.45 ansible_user=azureuser ansible_ssh_private_key_file=~/.ssh/id_ed25519

[azure:vars]
ansible_connection=ssh
ansible_python_interpreter=/usr/bin/python3

---

# Task 6 — Create the Multi-Play Ansible Playbook

## Goal

Create one Ansible playbook containing separate plays to install Nginx, deploy the Mini Finance website, and verify the deployment.

### Evidence

#### Screenshot 8 — `site.yml` showing Play 1 and the beginning of Play 2

Screenshot must show:

- Play 1 targeting the `web` group
- Installation of `nginx`, `git`, and `rsync`
- Nginx service configured as started and enabled
- Beginning of Play 2 with the Git repository URL and synchronization task

<img width="1783" height="705" alt="image" src="https://github.com/user-attachments/assets/f2ade91e-c5c4-486b-80dc-81e473b9b734" />

---

#### Screenshot 9 — `site.yml` showing the deployment destination, handler, and Play 3 verification

Screenshot must show:

- Website destination `/var/www/html/`
- Ownership set to `www-data:www-data`
- Nginx reload handler
- Play 3 targeting `localhost`
- The `uri` verification and `assert` condition

<img width="942" height="585" alt="image" src="https://github.com/user-attachments/assets/a3c53a50-4543-4d3a-a7f9-5ecc598594f8" />


---

### Configuration File

Copy and paste the complete contents of your `ansible/site.yml` file below:

```yaml


---
# Play 1: Install and configure Nginx
- name: Install and configure web server
  hosts: web
  become: true

  tasks:
    - name: Update apt package cache
      apt:
        update_cache: true

    - name: Install Nginx, Git, and Rsync
      apt:
        name:
          - nginx
          - git
          - rsync
        state: present

    - name: Ensure Nginx is started and enabled
      service:
        name: nginx
        state: started
        enabled: true

# Play 2: Deploy Mini Finance website
- name: Deploy Mini Finance website
  hosts: web
  become: true

  tasks:
    - name: Clone Mini Finance repository on controller
      git:
        repo: "YOUR_GITHUB_REPOSITORY_URL"
        dest: /tmp/mini-finance
        version: main
      delegate_to: localhost
      run_once: true
      become: false

    - name: Synchronize website files to web servers
      synchronize:
        src: /tmp/mini-finance/
        dest: /var/www/html/
        archive: true
        delete: true
        rsync_opts:
          - "--exclude=.git"

# Play 3: Verify website deployment
- name: Verify Mini Finance website
  hosts: web
  become: true

  tasks:
    - name: Check website HTTP response
      uri:
        url: http://localhost
        status_code: 200
      register: website_check

    - name: Display verification result
      debug:
        msg: "Mini Finance website is running successfully!"

```

---

# Task 7 — Validate and Run the Ansible Playbook

## Goal

Validate the syntax of the multi-play Ansible playbook and run it to install Nginx, deploy the Mini Finance website, and verify the deployment.

### Evidence

#### Screenshot 10 — Successful playbook syntax check showing `playbook: site.yml`

<img width="1465" height="548" alt="image" src="https://github.com/user-attachments/assets/d9a3aa0d-dbb3-4f79-9544-6769a72cbecf" />

---

#### Screenshot 11 — Play 3 output showing the successful HTTP verification and assertion

<img width="1465" height="548" alt="image" src="https://github.com/user-attachments/assets/61446a82-d151-4e57-8016-26ff02491392" />

---

#### Screenshot 12 — Final `PLAY RECAP` showing `failed=0` and `unreachable=0`

<img width="1300" height="738" alt="image" src="https://github.com/user-attachments/assets/5aff5e03-b06a-4cd7-b5d1-584e1def47a1" />

---

### Notes

In this task, I learned how to use Ansible to automate the deployment of the Mini Finance website on a virtual machine. I understood how to configure an inventory file, establish SSH connectivity, and write an Ansible playbook using different modules. I also learned how to install and configure Nginx, deploy website files, and verify the deployment using the uri module. I faced issues with an empty playbook and the Windows Ansible environment, which helped me understand the importance of saving configuration files correctly and using a compatible Linux environment.

---

# Task 8 — Test the Mini Finance Website in a Browser

## Goal

Confirm that the Mini Finance website is publicly accessible through the Azure VM’s public IP address.

### Evidence

#### Screenshot 13 — Mini Finance website successfully loading in the browser, with the Azure VM’s public IP address visible in the address bar

<img width="1368" height="721" alt="image" src="https://github.com/user-attachments/assets/7bdd39f4-32f1-48c8-a230-f8f3c64147d5" />

---

### Website URL

Add your deployed website URL below:

```text

http://20.198.42.115

```

---

# Task 9 — Create the Project README

## Goal

Create a `README.md` file to document the Mini Finance infrastructure and deployment project.

### Evidence

#### Screenshot 14 — Completed `README.md` displayed in the VS Code Markdown preview or terminal

<img width="1880" height="962" alt="image" src="https://github.com/user-attachments/assets/86871820-3cc4-439e-b517-703adec500c4" />

---

### README Content

Copy and paste the complete contents of your `README.md` file below:

```markdown

# Mini Finance Infrastructure and Deployment

This repository contains the Terraform configurations and Ansible playbooks required to provision and deploy the Mini Finance web application on Microsoft Azure.

## Overview

* Automated Azure infrastructure provisioning via Terraform
* Configuration management and application deployment via Ansible
* Hosted Mini Finance web application running on an Azure Linux VM

## Terraform Setup

### 1. Prerequisites

* Azure CLI (`az login`)
* Terraform CLI (v1.5+)

### 2. Initialization and Provisioning

```bash
cd mini-finance/terraform
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform output public_ip

```

---

# LinkedIn Post Required

## Evidence

#### Screenshot 15 — Published LinkedIn post showing the text and at least one deployment screenshot

<img width="895" height="602" alt="image" src="https://github.com/user-attachments/assets/47bde679-6759-4100-961e-831ec6306de8" />

---

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://lnkd.in/p/dABQbgNA

---

### LinkedIn Submission Notes

**One challenge you faced and how you fixed it:**

One challenge I faced was configuring Ansible and establishing SSH connectivity with the Azure virtual machine. I also encountered an issue with an empty playbook and Ansible not working correctly in the Windows environment. I fixed these issues by checking my configuration files, saving the YAML playbook correctly, and switching to WSL Ubuntu to run Ansible.

---

**One real-world example where you can use this learning:**

In real-world DevOps environments, Ansible can automate application deployment across multiple servers. For example, a company can use Terraform to provision cloud infrastructure and Ansible to install Nginx, deploy website files, configure services, and verify application availability without manually configuring each server

---

# Assignment Questions

Answer the following in your own words:

**1. What did you provision using Terraform in this assignment?**

I used Terraform to provision an Azure virtual machine with the required cloud infrastructure, including networking, a public IP address, and security rules to access the VM.

---

**2. What did Ansible configure and deploy in this assignment?**

I used Ansible to install and configure Nginx, deploy the Mini Finance website files to the Azure virtual machine, and verify that the website was accessible through HTTP.

---

**3. Why is SSH access on port `22` restricted to your public IP address?**

SSH access on port 22 is restricted to my public IP address to prevent unauthorized users from accessing the virtual machine. It improves security by allowing only trusted connections from my network.

---

**4. Why is HTTP port `80` open to the internet?**

HTTP port 80 is open to the internet so users can access the Mini Finance website through a web browser using the Azure VM's public IP address.

---

**5. What is the purpose of the Ansible inventory file?**

The Ansible inventory file contains the IP addresses or hostnames of managed servers and their connection details. It helps Ansible identify which machines to configure and manage.

---

**6. Why does the playbook use separate plays for install, deploy, and verify?**

Separate plays make the playbook organized and easier to understand. The install play sets up Nginx and required packages, the deploy play copies website files, and the verify play checks whether the website is working correctly.

---

**7. Why is `rsync` useful when deploying website files?**

rsync efficiently transfers website files from the control machine to the remote server. It copies only the required changes, reduces unnecessary data transfer, and helps keep the destination files synchronized.

---

**8. What does the Ansible `uri` module verify in this assignment?**

The Ansible uri module sends an HTTP request to the deployed website and checks whether the server returns the expected HTTP status code 200 OK. This confirms that the website is responding successfully.

---

**9. What issue did you face during this assignment, and how did you fix it?**

One issue I faced was running Ansible commands in the Windows environment, which caused an execution error. I fixed it by switching to WSL Ubuntu, checking my configuration files, and ensuring the playbook was properly saved before running it.

---

**10. What did you learn from using Terraform and Ansible together?**

I learned how Terraform and Ansible work together to automate infrastructure provisioning and application deployment. Terraform creates the cloud infrastructure, while Ansible configures the virtual machine, installs required software, deploys the website, and verifies its availability. This combination makes DevOps workflows faster, more consistent, and easier to manage.

---

# Required Files

Confirm that the following files are included in your assignment folder:

- [✅] `.gitignore`
- [✅] `README.md`
- [✅] `terraform/providers.tf`
- [✅] `terraform/main.tf`
- [✅] `terraform/variables.tf`
- [✅] `terraform/outputs.tf`
- [✅] `ansible/inventory.ini`
- [✅] `ansible/site.yml`

---

# Submission Instructions

- Add all required screenshots in the correct order.
- Full Name must be visible in required screenshots.
- Add the Azure VM public IP address.
- Add the final Mini Finance website URL.
- Paste `inventory.ini`, `site.yml`, and `README.md` as editable text.
- Answer all assignment questions clearly in your own words.
- Add your LinkedIn post URL.
- Do not expose SSH private keys, passwords, Azure credentials, subscription IDs, Terraform state contents, or other sensitive information.
- Submit only one Google Doc link.
- Ensure that anyone with the link can view the document.
- Test the Google Doc link in an incognito or private browser window before submitting.

---

# Completion Checklist

- [✅] Task 1: `mini-finance` project structure created
- [✅] Task 1: `.gitignore` created
- [✅] Task 2: Terraform Azure infrastructure code created
- [✅] Task 2: `Allow-SSH` rule configured for port `22`
- [✅] Task 2: `Allow-HTTP` rule configured for port `80`
- [✅] Task 2: NSG associated with the Network Interface
- [✅] Task 3: `terraform fmt` completed
- [✅] Task 3: `terraform init` completed
- [✅] Task 3: `terraform validate` completed successfully
- [✅] Task 3: `terraform apply` completed successfully
- [✅] Task 3: `terraform output public_ip` displayed the VM public IP
- [✅] Task 4: Passwordless SSH works from the Ansible controller
- [✅] Task 5: `inventory.ini` created
- [✅] Task 5: Ansible ping returns `SUCCESS` and `pong`
- [✅] Task 6: `site.yml` contains three separate plays
- [✅] Task 6: Play 1 installs Nginx, Git, and rsync
- [✅] Task 6: Play 2 clones and deploys the Mini Finance website
- [✅] Task 6: Play 3 verifies HTTP status code `200`
- [✅] Task 7: Playbook syntax check passes
- [✅] Task 7: Ansible playbook completes successfully
- [✅] Task 7: Final recap shows `failed=0` and `unreachable=0`
- [✅] Task 8: Mini Finance website loads in the browser
- [✅] Task 8: Azure VM public IP is visible in the browser screenshot
- [✅] Task 9: `README.md` completed
- [✅] Screenshots 1–15 are included
- [✅] `inventory.ini`, `site.yml`, and `README.md` are pasted as editable text
- [✅] Assignment questions are answered
- [✅] LinkedIn post published with Anyone visibility
- [✅] LinkedIn post URL added
- [✅] No sensitive information is exposed
- [✅] Google Doc is accessible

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
