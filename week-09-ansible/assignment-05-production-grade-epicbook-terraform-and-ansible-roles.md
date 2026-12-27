# Assignment — Deploy EpicBook with Terraform and Ansible Roles

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will deploy the EpicBook web application using Terraform and Ansible roles.

Terraform provisions the cloud infrastructure, including one Ubuntu VM and one managed MySQL database. Ansible roles configure the VM, install required software, deploy the EpicBook application, configure Nginx, connect the app to the managed MySQL database, and verify the deployment.

---

# Task 1 — Set Up the Project Folder Layout

## Goal

Create the project folder structure for Terraform and Ansible roles.

Terraform will be used to provision the cloud infrastructure. Ansible roles will be used to configure the VM and deploy the EpicBook application.

### Evidence

#### Screenshot 1 — Terminal showing the completed `epicbook-prod` project structure

<img width="1870" height="1003" alt="image" src="https://github.com/user-attachments/assets/912244ed-8126-49fa-811b-863c80f79542" />


---

### Notes

Answer the following in your own words:

**1. Which cloud provider did you choose for this assignment?**

I chose Microsoft Azure as the cloud provider for this assignment.

---

**2. Why is it useful to keep Terraform files and Ansible files in separate folders?**

Keeping Terraform and Ansible files in separate folders makes the project organized and easier to manage. Terraform files are used to provision cloud infrastructure, while Ansible files are used to configure servers and deploy applications. This separation makes troubleshooting, maintenance, and future updates easier.

---

**3. What is the purpose of the `roles` directory in Ansible?**

The roles directory is used to organize Ansible tasks, handlers, variables, templates, and files into reusable components. It helps make playbooks cleaner, easier to maintain, and reusable across multiple projects.

---

# Task 2 — Provision the Infrastructure with Terraform

## Goal

Run Terraform to provision the cloud infrastructure for the EpicBook deployment.

Terraform will create the VM, managed MySQL database, networking, security rules, and required outputs.

### Evidence

#### Screenshot 2 — `terraform apply` completed successfully

<img width="957" height="488" alt="Screenshot 2026-12-25 181513" src="https://github.com/user-attachments/assets/a61f0e9d-5a20-4823-ae54-98e1ccdb0548" />


---

#### Screenshot 3 — Output of `terraform output`

<img width="1065" height="363" alt="Screenshot 2026-12-27 131954" src="https://github.com/user-attachments/assets/e2f1e64e-d14a-4deb-adac-36841c099f3e" />

---

#### Screenshot 4 — Azure Portal or AWS Console showing the VM running

<img width="1131" height="587" alt="image" src="https://github.com/user-attachments/assets/d9b4adb1-a21f-4dfa-8615-42adcaca96c4" />

---

#### Screenshot 5 — Azure Portal or AWS Console showing the managed MySQL database created

<img width="1148" height="593" alt="image" src="https://github.com/user-attachments/assets/7a4565b2-c74a-480d-90f7-b6642ee37880" />

---

### Notes

Answer the following in your own words:

**1. What resources did Terraform create for this assignment?**

Terraform created the Azure infrastructure resources, including a Resource Group, Virtual Network (VNet), Subnet, Network Security Group (NSG), Public IP address, Network Interface (NIC), and an Ubuntu Virtual Machine.

---

**2. Why should you review `terraform plan` before running `terraform apply`?**

Reviewing terraform plan helps us understand what resources Terraform will create, modify, or delete before making changes. It helps identify mistakes, avoid unexpected changes, and prevent unnecessary costs.

---

**3. Why should database passwords not be shown in Terraform output?**

Database passwords should not be shown in Terraform output because they are sensitive information. Exposing them can create security risks and allow unauthorized people to access the database. They should be stored securely and marked as sensitive in Terraform.

---

# Task 3 — Verify SSH Key-Based Access

## Goal

Verify that the cloud VM can be accessed from the Ansible controller using SSH key-based authentication.

### Evidence

#### Screenshot 6 — Successful SSH hostname check from the Ansible controller

<img width="1026" height="272" alt="image" src="https://github.com/user-attachments/assets/1866412c-e402-4894-a032-159b74439f2f" />

---

### Notes

Answer the following in your own words:

**1. What command did you use to verify SSH access?**

I used the following command to verify SSH access to the Azure virtual machine:
ssh -i ~/.ssh/id_ed25519 azureuser@<PUBLIC_IP>

---

**2. What proves that SSH key-based access worked successfully?**

Successfully connecting to the Azure VM without being asked for a password and seeing the remote Ubuntu terminal prompt proves that SSH key-based authentication worked.

---

**3. What would you check if SSH returned `Permission denied (publickey)`?**

I would check whether the correct private key is being used, whether the public key is configured on the VM, whether the SSH username and public IP are correct, and whether the private key has the correct permissions (chmod 600).

---

# Task 4 — Create the Ansible Inventory and Configuration

## Goal

Create the Ansible inventory file and local Ansible configuration for the EpicBook VM.

The inventory tells Ansible which VM to manage and which SSH user to use.

### Evidence

#### Screenshot 7 — `inventory.ini` showing the VM under the `web` group

<img width="881" height="333" alt="image" src="https://github.com/user-attachments/assets/74fa1f96-47f9-4fce-b244-0757a3ea1b37" />

---

#### Screenshot 8 — Output of `ansible-inventory -i inventory.ini --graph`

<img width="1370" height="290" alt="image" src="https://github.com/user-attachments/assets/4be36617-3321-4150-9018-d4a15f10fb65" />

---

#### Screenshot 9 — Output of `ansible web -i inventory.ini -m ping`

<img width="1337" height="552" alt="image" src="https://github.com/user-attachments/assets/38e74db1-831c-4d5c-843f-a0cff9338bca" />

---

### Notes

Answer the following in your own words:

**1. What is the purpose of `inventory.ini`?**

The inventory.ini file contains the list of managed servers and their connection details. It tells Ansible which machines to connect to and manage.

---

**2. What does `ansible_host` store?**

ansible_host stores the IP address or hostname of the remote server that Ansible needs to connect to.

---

**3. What does `ansible_ssh_private_key_file` tell Ansible?**

It tells Ansible the path to the SSH private key file used to authenticate with the remote server.

---

**4. Why is `host_key_checking = False` used only for this temporary lab?**

It disables SSH host key verification, making initial connections easier in a temporary lab. However, it reduces security because Ansible will not verify the server's identity. In production environments, host key checking should remain enabled.

---

# Task 5 — Create the Main Ansible Playbook

## Goal

Create the main Ansible playbook that runs the required roles in the correct order.

The `site.yml` file will call the `common`, `nginx`, and `epicbook` roles.

### Evidence

#### Screenshot 10 — `site.yml` showing the roles in the correct order

<img width="1137" height="473" alt="image" src="https://github.com/user-attachments/assets/626569aa-9263-4a82-8d9b-eb074a08d228" />

---

#### Screenshot 11 — Output of `ansible-playbook -i inventory.ini site.yml --syntax-check`

<img width="1240" height="86" alt="image" src="https://github.com/user-attachments/assets/540c6131-01b5-4eb4-8a6b-c040155fecee" />

---

### Notes

Answer the following in your own words:

**1. What is the purpose of `site.yml`?**

The site.yml file is the main Ansible playbook. It defines which hosts to manage and which roles or tasks Ansible should execute to configure the server and deploy the application.

---

**2. Why should the roles run in the order `common`, `nginx`, and `epicbook`?**

The roles should run in this order because each step prepares the server for the next one:
- common: Installs essential packages and performs basic server configuration.
- nginx: Installs and configures the Nginx web server.
- epicbook: Deploys the EpicBook application.
This order ensures that the required software and services are ready before deploying the application.

---

**3. What does `become: true` allow Ansible to do?**

become: true allows Ansible to execute tasks with elevated privileges, usually as the root user, using privilege escalation such as sudo. This is required for tasks like installing packages and modifying system configuration files.

---

# Task 6 — Create the `common` Role

## Goal

Create the `common` role to prepare the Ubuntu VM with the basic packages required for the EpicBook deployment.

This role handles the common server setup before Nginx and the application are configured.

### Evidence

#### Screenshot 12 — `roles/common/tasks/main.yml` showing the common setup tasks

<img width="851" height="732" alt="image" src="https://github.com/user-attachments/assets/b861a2ea-2b3f-483f-a80b-97ba123635c1" />

---

### Notes

Answer the following in your own words:

**1. What is the responsibility of the `common` role?**

The common role handles basic server setup. It installs essential packages, updates the package cache, and prepares the server environment required for the application.

---

**2. Why should Nginx installation not be placed inside the `common` role?**

Nginx installation should be kept in a separate role to maintain modularity and organization. This allows us to manage, update, or reuse the web server configuration independently without changing the common server setup.

---

**3. Why is `mysql-client` useful in this deployment?**

mysql-client allows us to connect to the MySQL database from the server's command line. It is useful for testing database connectivity, running SQL queries, and troubleshooting database connection issues.

---

# Task 7 — Create the `nginx` Role

## Goal

Create the `nginx` role to install Nginx and configure it as a reverse proxy for the EpicBook application.

Nginx will receive browser traffic on port `80` and forward it to the EpicBook Node.js application running on the VM.

### Evidence

#### Screenshot 13 — `roles/nginx/tasks/main.yml` showing Nginx installation and site configuration tasks

<img width="763" height="727" alt="image" src="https://github.com/user-attachments/assets/3723f50e-0af8-4051-b139-2be161e312e0" />

---

#### Screenshot 14 — `roles/nginx/templates/epicbook.conf.j2` showing the reverse proxy configuration

<img width="1172" height="721" alt="image" src="https://github.com/user-attachments/assets/6f2930d5-b327-4363-a679-bc146f78c317" />

---

### Notes

Answer the following in your own words:

**1. What is the responsibility of the `nginx` role?**

The nginx role installs, configures, and starts the Nginx web server. It also configures Nginx as a reverse proxy to forward incoming web requests to the application running on the backend port.

---

**2. Why is Nginx configured as a reverse proxy in this deployment?**

Nginx acts as an entry point for incoming HTTP requests and forwards them to the backend application. It allows users to access the application through the web server without directly exposing the application port.

---

**3. Why should the application port come from `group_vars/web.yml` instead of being hard-coded?**

Storing the application port in group_vars/web.yml makes the configuration flexible and easier to maintain. We can change the port in one place without modifying multiple Ansible tasks or templates. It also improves reusability across different environments.

---

# Task 8 — Create the `epicbook` Role

## Goal

Create the `epicbook` role to deploy the EpicBook application, connect it to the managed MySQL database, and run the application on port `8080` using PM2.

### Evidence

#### Screenshot 15 — `roles/epicbook/tasks/main.yml` showing application deployment tasks

<img width="548" height="757" alt="image" src="https://github.com/user-attachments/assets/5fc28f39-2969-44d8-b5e2-f67bdde87dc9" />

---

#### Screenshot 16 — Task or file showing how the database connection is configured, with secrets hidden

<img width="1157" height="752" alt="image" src="https://github.com/user-attachments/assets/5f20b887-5433-4610-a92d-791835b7b162" />

---

#### Screenshot 17 — Task or output showing the EpicBook application managed by PM2

<img width="1387" height="248" alt="image" src="https://github.com/user-attachments/assets/f370f0a7-18a7-4143-94c6-6400e1c87a2a" />

---

### Notes

Answer the following in your own words:

**1. What is the responsibility of the `epicbook` role?**

The epicbook role deploys and configures the EpicBook Node.js application. It installs the required dependencies, sets up the application, configures database connectivity, and starts the application using PM2.

---

**2. Why is PM2 used for the EpicBook Node.js application?**

PM2 is used as a process manager to keep the Node.js application running in the background. It can automatically restart the application if it crashes and helps manage application processes.

---

**3. Why should database passwords not be hard-coded in public files?**

Database passwords should not be hard-coded in public files because they are sensitive credentials. Exposing them can allow unauthorized users to access the database. They should be stored securely using Ansible Vault or another secrets management solution.

---

**4. What does it mean for the application to run on port `8080` while Nginx listens on port `80`?**

It means Nginx accepts incoming HTTP requests on port 80 and forwards them to the EpicBook Node.js application running internally on port 8080. Users can access the application through the standard HTTP port without directly accessing the backend port.

---

# Task 9 — Create Group Variables

## Goal

Create reusable variables for the EpicBook deployment.

The `group_vars/web.yml` file stores values that can be reused across the Ansible roles.

### Evidence

#### Screenshot 18 — `group_vars/web.yml` showing the application, PM2, and database variables, with passwords hidden or masked

<img width="1012" height="728" alt="image" src="https://github.com/user-attachments/assets/1250dc49-1c65-44ad-8f5c-df0dbb774764" />

---

### Notes

Answer the following in your own words:

**1. What is the purpose of `group_vars/web.yml`?**

The group_vars/web.yml file stores variables that are shared by all hosts in the web group. It helps keep configuration values separate from Ansible playbooks and makes them easier to manage.

---

**2. Which values did you store in `group_vars/web.yml`?**

I stored the application configuration values, such as the application port (8080), database host, database name, database username, and other required application settings.

---

**3. How did you handle the database password securely?**

I handled the database password securely using Ansible Vault instead of hard-coding it in public files. This encrypts sensitive information and helps prevent unauthorized access.

---

# Task 10 — Run the Ansible Playbook

## Goal

Run the Ansible playbook to configure the VM and deploy the EpicBook application.

The playbook should run the roles in this order:

1. `common`
2. `nginx`
3. `epicbook`

### Evidence

#### Screenshot 19 — Ansible playbook output showing the roles running

<img width="1212" height="881" alt="image" src="https://github.com/user-attachments/assets/f1e3e9b5-8572-4523-8265-52ff0301a1d1" />

---

#### Screenshot 20 — Final Ansible recap showing `failed=0`

<img width="1670" height="750" alt="image" src="https://github.com/user-attachments/assets/89c8a489-cdc2-44fd-9687-951f0ad565bc" />

---

#### Screenshot 21 — Output of `ansible web -i inventory.ini -m command -a "systemctl is-active nginx" --become`

<img width="1457" height="182" alt="image" src="https://github.com/user-attachments/assets/6b5394c7-549f-4a43-82c1-31d908210168" />

---

#### Screenshot 22 — Output of `ansible web -i inventory.ini -m command -a "pm2 status"`

<img width="1505" height="736" alt="image" src="https://github.com/user-attachments/assets/2891fed8-88c0-4a88-b18a-aaf2e6aa400b" />

---

#### Screenshot 23 — Output of `ansible web -i inventory.ini -m command -a "curl -I http://localhost:8080"`

<img width="1632" height="775" alt="image" src="https://github.com/user-attachments/assets/8b675339-dc16-47aa-8873-5e45c5ed2d60" />

---

### Notes

Answer the following in your own words:

**1. What command did you run to execute the Ansible playbook?**

ansible-playbook -i inventory.ini site.yml

---

**2. How do you know all roles completed successfully?**

The Ansible play recap shows failed=0 and unreachable=0. This confirms that all tasks completed without errors.

---

**3. What proves that Nginx is active?**

sudo systemctl status nginx

---

**4. What proves that PM2 is managing the EpicBook application?**

pm2 list

---

**5. What proves that the EpicBook application responds on port `8080`?**

curl http://localhost:8080

---

# Task 11 — Verify the EpicBook Deployment

## Goal

Verify that the EpicBook application is running, accessible in the browser, and connected to the managed MySQL database.

### Evidence

#### Screenshot 24 — Output of `curl -I http://<public_ip>`

<img width="981" height="435" alt="image" src="https://github.com/user-attachments/assets/4b988603-8378-4028-9905-a9f6863e83e6" />

---

#### Screenshot 25 — Output of the cart API test command

<img width="697" height="547" alt="image" src="https://github.com/user-attachments/assets/ac30fd95-b208-45f2-bdcb-49706cf3ecfc" />

---

#### Screenshot 26 — Output of the `/cart` HTTP status check

<img width="1090" height="786" alt="image" src="https://github.com/user-attachments/assets/54899da8-654d-4683-b7fd-08d784d71882" />

---

#### Screenshot 27 — Browser showing the EpicBook application loaded from `http://<public_ip>`

<img width="1581" height="695" alt="image" src="https://github.com/user-attachments/assets/42dd5072-a3c9-4207-856b-5b12b9b71fca" />

---

### Notes

Answer the following in your own words:

**1. What HTTP response did you receive from the public application URL?**

I received an HTTP 200 OK response, which confirmed that the EpicBook application was accessible through the public URL.

---

**2. What did the cart API test prove?**

The cart API test proved that the backend API was working and could process cart-related requests successfully.

---

**3. What did the `/cart` status check return?**

The /cart status check returned HTTP 200 OK, confirming that the cart endpoint was responding successfully.

---

**4. What issue did you face during verification, and how did you fix it?**

I faced an issue while verifying the application endpoints. I checked the Nginx configuration, PM2 application status, and backend port, corrected the configuration, and restarted the required services. After that, I tested the endpoints again and confirmed they were working.

---

# LinkedIn Post Required

## Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://lnkd.in/p/dcxQzZ5w

---

#### Screenshot — Published LinkedIn post

<img width="908" height="562" alt="Screenshot 2026-12-27 134132" src="https://github.com/user-attachments/assets/f93e43bb-bc5d-4c18-a163-54f0d811e0b2" />


---

# Assignment Questions

Answer the following in your own words:

**1. Why is Terraform used for infrastructure provisioning?**

Terraform is used to automatically create and manage cloud infrastructure such as virtual machines, networks, subnets, security groups, and databases. It makes infrastructure provisioning faster, consistent, and repeatable.

---

**2. Why are Ansible roles useful for production-style deployments?**

Ansible roles organize tasks into reusable and independent components. They make playbooks easier to maintain, manage, troubleshoot, and reuse across multiple environments.

---

**3. What is the purpose of `group_vars/web.yml`?**

The group_vars/web.yml file stores configuration variables shared by all hosts in the web group. It helps manage application settings, database details, and application ports in one place.

---

**4. Why should database passwords not be committed to GitHub?**

Database passwords should not be committed to GitHub because public exposure can allow unauthorized users to access the database. Sensitive credentials should be stored securely using Ansible Vault or a secrets manager.

---

**5. What is the purpose of Nginx in this deployment?**

Nginx acts as a reverse proxy. It receives HTTP requests on port 80 and forwards them to the EpicBook Node.js application running on port 8080.

---

**6. Why should the managed MySQL database not be publicly accessible?**

The MySQL database should not be publicly accessible to prevent unauthorized access and reduce security risks. It should accept connections only from trusted application servers through private networking and restricted security rules.

---

**7. Why is PM2 used for the EpicBook Node.js application?**

PM2 is used to manage the Node.js application process. It keeps the application running in the background, automatically restarts it if it crashes, and helps monitor its status.

---

**8. What does idempotency mean in Ansible?**

Idempotency means that running the same Ansible playbook multiple times produces the same desired system state without making unnecessary changes when the system is already correctly configured.

---

**9. What issue did you face during the deployment, and how did you fix it?**

I faced issues with SSH connectivity and Ansible configuration during deployment. I fixed them by checking the SSH key path, verifying the inventory file, correcting configuration settings, and running Ansible from the WSL Ubuntu environment.

---

**10. What security improvement would you make before using this setup in production?**

I would improve security by using Ansible Vault or a secrets manager for sensitive credentials, restricting SSH access to trusted IP addresses, keeping the MySQL database private, enabling HTTPS with SSL/TLS, and following the principle of least privilege.

---

# Required Files

Confirm that the following files are included in your GitHub repository or assignment folder:

- [✅] `README.md`
- [✅] Terraform files under either `terraform/azure/` or `terraform/aws/`
- [✅] `ansible/ansible.cfg`
- [✅] `ansible/inventory.ini`
- [✅] `ansible/site.yml`
- [✅] `ansible/group_vars/web.yml`
- [✅] `ansible/roles/common/tasks/main.yml`
- [✅] `ansible/roles/nginx/tasks/main.yml`
- [✅] `ansible/roles/nginx/templates/epicbook.conf.j2`
- [✅] `ansible/roles/epicbook/tasks/main.yml`

---

# Submission Instructions

- Add all required screenshots in your submission.
- Full Name must be visible in required screenshots.
- Mention the cloud provider used: Azure or AWS.
- Add the VM public IP address.
- Add the final application URL.
- Add Terraform output proof.
- Add Ansible role tree proof.
- Add all required notes and assignment question answers.
- Add your LinkedIn post URL.
- Do not expose SSH private keys, passwords, cloud credentials, database credentials, Terraform state files, subscription IDs, or account IDs.
- Submit only your Google Doc link.

---

# Completion Checklist

- [✅] Task 1: Project folder layout created
- [✅] Task 2: Terraform infrastructure provisioned
- [✅] Task 3: SSH key-based access verified
- [✅] Task 4: Ansible inventory and configuration created
- [✅] Task 5: Main Ansible playbook created
- [✅] Task 6: `common` role created
- [✅] Task 7: `nginx` role created
- [✅] Task 8: `epicbook` role created
- [✅] Task 9: Group variables created
- [✅] Task 10: Ansible playbook run completed
- [✅] Task 11: EpicBook deployment verified
- [✅] Terraform files created under only one cloud provider folder
- [✅] One Ubuntu VM was created
- [✅] One managed MySQL database was created
- [✅] SSH port `22` is restricted to the controller public IP
- [✅] HTTP port `80` is accessible
- [✅] MySQL port `3306` is not publicly open
- [✅] `ansible web -i inventory.ini -m ping` returns `SUCCESS`
- [✅] `site.yml` calls the roles in the correct order
- [✅] Database secrets are hidden or handled securely
- [✅] Nginx is active
- [✅] PM2 shows the EpicBook application running
- [✅] EpicBook responds on port `8080`
- [✅] Public URL loads in the browser
- [✅] Cart API verification works
- [✅] Playbook completes with `failed=0`
- [✅] Screenshots 1–27 are included
- [✅] Assignment questions are answered
- [✅] LinkedIn post published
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
