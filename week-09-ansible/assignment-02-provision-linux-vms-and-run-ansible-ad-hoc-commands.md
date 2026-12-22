# Assignment 02 — Provision Linux VMs with Terraform and Run Ansible Ad-Hoc Commands

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will use Terraform to provision three or four Ubuntu Linux Virtual Machines on either Microsoft Azure or Amazon Web Services.

You will configure SSH key-based authentication, organize the servers using a custom Ansible inventory, and run Ansible ad-hoc commands across individual hosts and inventory groups.

---

# Task 1 — Create the Multi-Host Lab Structure

## Goal

Create a separate project directory for the multi-host lab and prepare the Terraform, Ansible, and documentation files.

This project will use the Git repository and Ansible controller prepared in Assignment 01.

### Evidence

#### Screenshot 1 — Terminal showing the complete `ansible-adhoc-lab` project structure

<img width="677" height="258" alt="Screenshot 2026-12-21 212721" src="https://github.com/user-attachments/assets/c94ab2d9-7580-44e4-b6a9-c701a969ecff" />

---

#### Screenshot 2 — Terminal showing `git status --short` with the new project files and updated `.gitignore`

<img width="701" height="248" alt="Screenshot 2026-12-21 212733" src="https://github.com/user-attachments/assets/a23ac8be-c938-40ee-83d1-dc34aee995cd" />

---

### Notes

Task Notes:
- ✓ Activated the existing Python virtual environment.
- ✓ Created the ansible-adhoc-lab project directory.
- ✓ Created separate Terraform and Ansible directories.
- ✓ Created all required Terraform files and Ansible inventory file.
- ✓ Updated .gitignore with Terraform security rules.
- ✓ Preserved the existing Git repository.
- ✓ Verified the project structure and Git status.
- ✓ Ensured Terraform state files and sensitive credentials are excluded from Git.

---

# Task 2 — Create the Terraform Configuration

## Goal

Create the Terraform configuration required to provision three or four Ubuntu Linux VMs on your selected cloud platform.

Complete only one option:

- Option A — Microsoft Azure
- Option B — Amazon Web Services

Do not configure both providers for this assignment.

### Evidence

#### Screenshot 3 — Terraform configuration showing the three or four server roles and the `for_each` or `count` implementation

<img width="1576" height="395" alt="Screenshot 2026-12-22 195610" src="https://github.com/user-attachments/assets/7ee39e55-676c-462c-aa9f-4f66728dd990" />

<img width="1541" height="976" alt="Screenshot 2026-12-22 195740" src="https://github.com/user-attachments/assets/6d69ed43-c94a-42f5-8964-1fa12d28040a" />

---

#### Screenshot 4 — Terraform configuration showing SSH restricted to the controller IP and HTTP allowed only for web hosts

<img width="1556" height="426" alt="Screenshot 2026-12-22 195948" src="https://github.com/user-attachments/assets/0c962022-2fa9-4fa8-b3f9-15810051b25c" />

<img width="1566" height="412" alt="Screenshot 2026-12-22 200012" src="https://github.com/user-attachments/assets/fc0f5ec5-c340-4055-ab0c-78a55b440e3c" />

<img width="1541" height="858" alt="Screenshot 2026-12-22 200102" src="https://github.com/user-attachments/assets/76253c6f-c712-4380-b18c-fecbe5240a9e" />

---

#### Screenshot 5 — Terraform output configuration showing how public IP addresses are associated with the server roles

<img width="1558" height="547" alt="Screenshot 2026-12-22 200246" src="https://github.com/user-attachments/assets/5919b534-1b95-4a8c-9ff8-bdd9f1052b34" />

---

### Notes

Created the Terraform configuration using AWS as the selected cloud provider.
Defined four Ubuntu server roles: web1, web2, app1, and db1.
Used for_each to create multiple EC2 instances without repeating resource blocks.
Configured VPC, public subnet, Internet Gateway, route table, and security groups.
Restricted SSH access to the Ansible controller's public IP using /32.
Allowed HTTP access only to the web servers.
Configured SSH public-key authentication using the existing public key.
Created a role-based public_ips output to identify each server's public IP address.
Executed terraform fmt to format the configuration files.

Did not run terraform apply, as instructed.
---

# Task 3 — Provision the Infrastructure with Terraform

## Goal

Initialize and validate the Terraform configuration, review the execution plan, provision the selected three or four VMs, and retrieve their public IP addresses.

### Evidence

#### Screenshot 6 — Final `terraform apply` output showing `Apply complete`

<img width="888" height="367" alt="Screenshot 2026-12-22 201249" src="https://github.com/user-attachments/assets/982ec4e3-cb1f-48de-981b-4d05761864ef" />

---

#### Screenshot 7 — `terraform output public_ips` showing the role-to-IP mapping for all three or four VMs

<img width="702" height="182" alt="Screenshot 2026-12-22 201257" src="https://github.com/user-attachments/assets/60f734e9-25bc-4dd1-9bf0-5e6c85da4fb1" />

---

#### Screenshot 8 — Azure Portal or AWS Management Console showing all three or four VMs in the `Running` state, with their role-based names visible

<img width="1350" height="642" alt="Screenshot 2026-12-22 200910" src="https://github.com/user-attachments/assets/969ee7f0-3106-4b57-a863-0c55b7f40e03" />

---

### Notes

Initialized Terraform and downloaded the required AWS provider.
Validated the Terraform configuration successfully.
Reviewed the execution plan before provisioning.
Provisioned four Ubuntu EC2 instances using Terraform.
Configured AWS networking, Internet Gateway, public subnet and security groups.
Applied SSH restrictions using the controller's public IP.
Retrieved the public IP addresses using terraform output public_ips.
Verified the EC2 instances in the AWS Management Console.

---

# Task 4 — Verify SSH Key-Based Access

## Goal

Verify that each managed VM can be accessed from the Ansible controller using SSH key-based authentication.

### Evidence

#### Screenshot 9 — Terminal showing successful SSH hostname output from all VMs

<img width="686" height="566" alt="image" src="https://github.com/user-attachments/assets/0e3e54fd-cbc5-4f44-8a81-dafaa1e4552a" />

---

### Notes

Verified the SSH private key on the Ansible controller.
Configured the required SSH key permissions.
Connected to the Ubuntu EC2 instances using SSH key-based authentication.
Successfully tested remote access to web1, web2, app1 and db1.
Executed the hostname command on each VM to verify remote command execution.
Confirmed that password-based SSH authentication was not required.

---

# Task 5 — Create the Custom Ansible Inventory

## Goal

Create an Ansible inventory file that groups the managed VMs by role.

The inventory allows Ansible to run commands against all servers, or only specific groups such as `web`, `app`, or `db`.

### Evidence

#### Screenshot 10 — `inventory.ini` showing the `web`, `app`, and `db` groups

<img width="932" height="496" alt="image" src="https://github.com/user-attachments/assets/79ef573d-e055-4e32-9110-a58434c2e9df" />

---

#### Screenshot 11 — Output of `ansible-inventory -i inventory.ini --graph`

<img width="367" height="265" alt="image" src="https://github.com/user-attachments/assets/718c13b9-d0cb-4182-8326-6f5074ef3938" />

---

### Notes

Created a custom Ansible inventory file named inventory.ini.
Organized the managed Ubuntu VMs into three groups: web, app and db.
Added web1 and web2 to the web group.
Added app1 to the app group.
Added db1 to the db group.
Configured the Ubuntu SSH username and private-key path.
Verified the inventory structure using the ansible-inventory --graph command.

---

# Task 6 — Run Ansible Ad-Hoc Commands

## Goal

Run Ansible ad-hoc commands from the controller to verify connectivity, check server information, and manage packages and services across inventory groups.

This task proves that the inventory is working and that Ansible can control multiple managed VMs without writing a playbook.

### Evidence

#### Screenshot 12 — Output of `ansible all -i inventory.ini -m ping`

<img width="912" height="776" alt="image" src="https://github.com/user-attachments/assets/cc96c055-2f88-49c5-b0c6-b5289c217c8f" />

---

#### Screenshot 13 — Output of `ansible all -i inventory.ini -m command -a "uptime"`

<img width="1341" height="396" alt="image" src="https://github.com/user-attachments/assets/062a26bd-56de-48b4-a31f-9e75a149a062" />

---

#### Screenshot 14 — Output of `ansible web -i inventory.ini -m apt -a "name=nginx state=present update_cache=yes" --become`

<img width="1202" height="486" alt="image" src="https://github.com/user-attachments/assets/145f3ae3-0b0b-427d-9add-1d96b26c3d39" />

---

#### Screenshot 15 — Output of `ansible web -i inventory.ini -m service -a "name=nginx state=started enabled=yes" --become`

<img width="1383" height="380" alt="image" src="https://github.com/user-attachments/assets/bba45824-1899-4260-9792-74be556bc632" />

---

#### Screenshot 16 — Output of `ansible all -i inventory.ini -m apt -a "name=htop state=present update_cache=yes" --become`

<img width="1377" height="662" alt="image" src="https://github.com/user-attachments/assets/49a60a6c-50c1-41bd-9137-be4b633fb454" />

---

#### Screenshot 17 — Output of `ansible web -i inventory.ini -m command -a "systemctl is-active nginx"`

<img width="1387" height="177" alt="image" src="https://github.com/user-attachments/assets/61785cd9-729d-4146-8fc3-37ca785aee1e" />

---

### Notes

Created a custom Ansible inventory file named inventory.ini.
Organized four Ubuntu servers into web, app, and db groups.
Configured SSH key-based authentication for all managed servers.
Verified the inventory structure using the Ansible inventory graph command.
Used Ansible ad-hoc commands to check server connectivity and execute remote tasks.
Verified communication between the Ansible controller and managed nodes.
Learned to use privilege escalation (--become) for administrative operations.

---

# LinkedIn Post Required

## Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://lnkd.in/p/dyajXxbk

---

#### Screenshot — Published LinkedIn post

<img width="878" height="821" alt="image" src="https://github.com/user-attachments/assets/cac443ab-354d-4639-a616-60eb1a5d6a1c" />

<img width="888" height="690" alt="Screenshot 2026-12-22 204152" src="https://github.com/user-attachments/assets/2066e818-6bf3-4401-a2bf-a939d3ec5b9d" />

---

# Assignment Questions

Answer the following in your own words:

**1. What is the purpose of an Ansible inventory file?**

An Ansible inventory file identifies and organizes managed servers. It stores their IP addresses, connection details, and group information so Ansible can manage them efficiently.
---

**2. What is the difference between the `web`, `app`, and `db` groups in your inventory?**

- web: Contains web servers (web1, web2) that handle web requests.
- app: Contains the application server (app1) that runs application logic.
- db: Contains the database server (db1) that stores application data.
---

**3. What does the Ansible `ping` module verify?**

The Ansible ping module verifies whether Ansible can connect to managed hosts through SSH and execute Python-based tasks successfully. It returns pong when successful.
---

**4. Why do package installation commands require `--become`?**

Package installation requires administrator privileges. The --become option allows Ansible to execute commands with elevated privileges, usually using sudo, to install or manage system packages.
---

**5. When would you use an ad-hoc command instead of a playbook?**

I would use an Ansible ad-hoc command for quick, one-time tasks such as checking server connectivity, verifying system status, or restarting a service. For complex and repetitive tasks, I would use a playbook.
---

**6. What is one challenge you faced while setting up SSH or inventory, and how did you fix it?**

I faced difficulties configuring SSH access and organizing server IP addresses in the inventory file. I fixed them by verifying the SSH key path, setting the correct key permissions, and updating the inventory with the correct public IP addresses and server groups.
---

# Required Files

Confirm that the following files are included in your assignment workspace:

- [✅] `ansible-adhoc-lab/README.md`
- [✅] `ansible-adhoc-lab/terraform/providers.tf`
- [✅] `ansible-adhoc-lab/terraform/main.tf`
- [✅] `ansible-adhoc-lab/terraform/variables.tf`
- [✅] `ansible-adhoc-lab/terraform/outputs.tf`
- [✅] `ansible-adhoc-lab/ansible/inventory.ini`
- [✅] Updated `.gitignore`

---

# Submission Instructions

- Add all required screenshots from the tasks.
- Full Name must be visible in required screenshots.
- Mention whether you used Azure or AWS.
- Mention whether you used the three-VM option or four-VM option.
- Add the public IP addresses of the VMs, redacted if preferred.
- Add your `inventory.ini` proof.
- Add a short explanation of what you learned.
- Answer all assignment questions clearly in your own words.
- Add your LinkedIn post URL.
- Do not expose SSH private keys, Terraform state files, cloud credentials, passwords, access keys, secret keys, account IDs, or subscription IDs.
- Submit only one Google Doc link.

---

# Completion Checklist

- [✅] Task 1: `ansible-adhoc-lab` project structure created
- [✅] Task 1: `.gitignore` updated for Terraform files
- [✅] Task 2: Terraform configuration created
- [✅] Task 2: Server roles defined for either three or four VMs
- [✅] Task 2: `count` or `for_each` used
- [✅] Task 2: SSH restricted to the controller public IP
- [✅] Task 2: HTTP allowed only for web hosts
- [✅] Task 2: Terraform output maps roles to public IPs
- [✅] Task 3: Terraform initialized successfully
- [✅] Task 3: Terraform configuration validated
- [✅] Task 3: Terraform apply completed successfully
- [✅] Task 3: All selected VMs are running
- [✅] Task 4: SSH key-based access works for every VM
- [✅] Task 5: `inventory.ini` contains `web`, `app`, and `db` groups
- [✅] Task 5: `ansible-inventory -i inventory.ini --graph` shows the correct groups
- [✅] Task 6: `ansible all -i inventory.ini -m ping` returns `SUCCESS`
- [✅] Task 6: Ad-hoc commands run successfully
- [✅] Task 6: `--become` was used for package and service tasks
- [✅] Task 6: Nginx is active on the `web` group
- [✅] Screenshots 1–17 are included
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
