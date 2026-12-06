# Assignment 4 — Deploy EpicBook Web App on AWS Using Terraform Modules and Amazon RDS for MySQL

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will use reusable Terraform modules to provision the AWS infrastructure required by EpicBook. You will create a custom VPC, one public subnet, two private database subnets across different Availability Zones, an Internet Gateway, a public route table, Security Groups, an EC2 Linux instance, and a private Amazon RDS for MySQL database.

You will use EC2 `user_data` to install the required software, initialize the EpicBook database, connect the application to Amazon RDS, configure Nginx, validate the complete browser-to-database workflow, destroy the resources after testing, and publish the required LinkedIn post.

---

# Task 0 — Set Up and Verify the Terraform and AWS CLI Environment

## Goal

Prepare your local environment by installing Terraform, AWS CLI, and the HashiCorp Terraform extension in VS Code, configuring AWS CLI, and confirming that all required tools are working correctly.

## Evidence

### Screenshot 1 — Terraform Version

Add a screenshot of the terminal showing successful `terraform version` output.

<img width="1167" height="146" alt="Screenshot 2026-12-05 095507" src="https://github.com/user-attachments/assets/648276fd-bb23-4b1d-9f2a-9481ea737af2" />

---

### Screenshot 2 — AWS CLI Version

Add a screenshot of the terminal showing successful `aws --version` output.

<img width="988" height="82" alt="Screenshot 2026-12-05 120803" src="https://github.com/user-attachments/assets/facb508d-ffba-4eaa-a027-e843f79ece3b" />

---

### Screenshot 3 — HashiCorp Terraform Extension

Add a screenshot of VS Code showing the HashiCorp Terraform extension installed and enabled.

<img width="1918" height="1013" alt="Screenshot 2026-12-05 100840" src="https://github.com/user-attachments/assets/d8b93019-2f7b-4eb4-821e-3d5d1e4d903e" />

---

# Task 1 — Create the Modular Terraform Project

## Goal

Create the Terraform project and organize the AWS infrastructure into separate Network, EC2, and RDS modules.

The completed project structure must include the root Terraform files, all three module directories, and `user_data.sh`:

```text
terraform-aws-epicbook/
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
└── modules/
    ├── network/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    ├── ec2/
    │   ├── main.tf
    │   ├── variables.tf
    │   ├── outputs.tf
    │   └── user_data.sh
    └── rds/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

## Evidence

### Screenshot 4 — Modular Project Structure

Add a screenshot of the VS Code Explorer showing the complete root project and the `network`, `ec2`, and `rds` module directory structure.

<img width="1581" height="1018" alt="Screenshot 2026-12-06 115007" src="https://github.com/user-attachments/assets/90bbcdf4-294e-4f90-a144-323f9daaf4b0" />

---

# Task 2 — Build the Network Module

## Goal

Create a reusable Terraform network module containing the VPC, subnets, Internet Gateway, routing, and Security Groups required by EpicBook.

The network module must include:

- VPC: `10.0.0.0/16`
- Public subnet: `10.0.1.0/24`
- Private database subnet A: `10.0.2.0/24`
- Private database subnet B: `10.0.3.0/24`
- Private database subnets in different Availability Zones
- Internet Gateway
- Public route table and public-subnet association
- EC2 Security Group allowing SSH and HTTP
- RDS Security Group allowing MySQL port `3306` only from the EC2 Security Group
- Network module variables and outputs

## Evidence

### Screenshot 5 — VPC and Subnets

Add a screenshot of VS Code showing the VPC, public subnet, and two private database subnet configurations.

<img width="1918" height="377" alt="Screenshot 2026-12-06 120737" src="https://github.com/user-attachments/assets/b2bacd98-c2eb-4c88-9b14-304c36ddb6aa" />

<img width="996" height="592" alt="Screenshot 2026-12-06 120759" src="https://github.com/user-attachments/assets/074b54eb-725c-4352-abf9-ebed29cd3b3e" />

---

### Screenshot 6 — Internet Gateway and Public Routing

Add a screenshot of VS Code showing the Internet Gateway, public route table, and route table association.

<img width="1025" height="301" alt="Screenshot 2026-12-06 120946" src="https://github.com/user-attachments/assets/6ac516a8-76d7-4619-9c6f-b61848bd28e7" />

<img width="857" height="562" alt="Screenshot 2026-12-06 121011" src="https://github.com/user-attachments/assets/4516d8f1-b11a-4b68-9f4a-785c894001fd" />

---

### Screenshot 7 — EC2 and RDS Security Groups

Add a screenshot of VS Code showing the EC2 and RDS Security Groups, including MySQL access from the EC2 Security Group only.

<img width="1286" height="971" alt="Screenshot 2026-12-06 121102" src="https://github.com/user-attachments/assets/f6937ad1-3edd-4836-9e91-0eb2e52efaca" />

<img width="1227" height="792" alt="Screenshot 2026-12-06 121113" src="https://github.com/user-attachments/assets/0b1b3d27-688a-4448-8c3b-fa90f4705cd4" />

---

### Screenshot 8 — Network Module Outputs

Add a screenshot of VS Code showing the network module outputs.

<img width="1408" height="775" alt="Screenshot 2026-12-06 121415" src="https://github.com/user-attachments/assets/7ab4d1d3-ebf4-4ef7-b56d-af24ff7fd567" />

---

# Task 3 — Build the EC2 Module and User Data Installation Script

## Goal

Create an EC2 module that launches the EpicBook application server inside the public subnet and automatically installs the required server software using EC2 user data.

The EC2 module must:

- Deploy the instance inside the public subnet
- Use the EC2 Security Group from the Network module
- Use a supported Ubuntu LTS AMI
- Assign a public IPv4 address
- Use an EC2 key pair for SSH authentication
- Connect `user_data.sh` through the EC2 `user_data` argument
- Expose the EC2 instance ID and public IP

The `user_data.sh` script must install the required software without storing database credentials or other secrets.

## Evidence

### Screenshot 9 — EC2 Resource and `user_data`

Add a screenshot of VS Code showing the EC2 resource and `user_data` configuration.

<img width="1296" height="748" alt="Screenshot 2026-12-06 122259" src="https://github.com/user-attachments/assets/4f0f6650-9b4e-4ad8-be12-864de68fca1e" />

---

### Screenshot 10 — `user_data.sh`

Add a screenshot of VS Code showing `user_data.sh`.

Ensure that no credentials, passwords, private keys, access tokens, or application secrets are visible.

<img width="1555" height="811" alt="Screenshot 2026-12-06 122343" src="https://github.com/user-attachments/assets/f9b90635-643f-4b4c-b8a5-e7dbf0df2609" />

---

### Screenshot 11 — EC2 Module Variables and Outputs

Add a screenshot of VS Code showing the EC2 module variables and outputs.

<img width="1312" height="837" alt="Screenshot 2026-12-06 122412" src="https://github.com/user-attachments/assets/d5064c47-d4b8-4a24-8d3a-4065aa6734a4" />

<img width="1271" height="706" alt="Screenshot 2026-12-06 122420" src="https://github.com/user-attachments/assets/4706e502-c451-433b-a791-ea20a4dbc874" />

---

# Task 4 — Build the Amazon RDS Module

## Goal

Create an RDS module that provisions Amazon RDS for MySQL inside private database subnets.

The RDS module must include:

- A DB subnet group using both private database subnets
- Amazon RDS for MySQL
- RDS Security Group reference
- `publicly_accessible = false`
- Sensitive variables for database credentials
- RDS endpoint output
- No password output

## Evidence

### Screenshot 12 — DB Subnet Group and RDS MySQL

Add a screenshot of VS Code showing the DB subnet group and RDS MySQL configuration.

<img width="1245" height="838" alt="Screenshot 2026-12-06 122755" src="https://github.com/user-attachments/assets/548368a2-efa6-46ce-9568-f77e0946f7a3" />

---

### Screenshot 13 — Private RDS and Sensitive Variables

Add a screenshot of VS Code showing `publicly_accessible = false`, the RDS Security Group configuration or reference, and the sensitive database variable configuration.

Ensure that the database password and other sensitive values are hidden.

<img width="652" height="536" alt="Screenshot 2026-12-06 123110" src="https://github.com/user-attachments/assets/e0f76d2b-d015-4148-97d0-0a18c9de44b7" />

<img width="1438" height="1012" alt="Screenshot 2026-12-06 123121" src="https://github.com/user-attachments/assets/440c7099-781f-4e19-8377-f29467bc28d2" />

---

### Screenshot 14 — RDS Endpoint Output

Add a screenshot of VS Code showing the RDS endpoint output.

<img width="1230" height="812" alt="Screenshot 2026-12-06 123219" src="https://github.com/user-attachments/assets/ce750863-27ae-4385-977c-37a7c49d6c1b" />

---

# Task 5 — Connect the Terraform Modules from the Root Module

## Goal

Use the root Terraform configuration to call the Network, EC2, and RDS modules and pass values between them.

## Evidence

### Screenshot 15 — Root Module Blocks

Add a screenshot of VS Code showing the root `main.tf` with the Network, EC2, and RDS module blocks.

<img width="1247" height="1013" alt="Screenshot 2026-12-06 123538" src="https://github.com/user-attachments/assets/15554ffd-0c0c-4f4d-b576-a2ff4eb74019" />

---

### Screenshot 16 — Values Passed Between Modules

Add a screenshot of VS Code showing values passed from the Network module to the EC2 and RDS modules.

<img width="1918" height="1017" alt="Screenshot 2026-12-06 124137" src="https://github.com/user-attachments/assets/1b7028b6-8f8e-4751-9c88-b372f9a2fb15" />

---

### Screenshot 17 — Root Outputs

Add a screenshot of VS Code showing the root EC2 public IP and RDS endpoint outputs.

<img width="1558" height="737" alt="Screenshot 2026-12-06 123808" src="https://github.com/user-attachments/assets/2b38ed86-e932-4192-8a5c-65ac8b49e062" />

---

# Task 6 — Initialize, Validate, Plan, and Apply the Terraform Configuration

## Goal

Initialize the modular Terraform project, validate the configuration, review the execution plan, and provision the AWS infrastructure.

## Evidence

### Screenshot 18 — Terraform Initialization

Add a screenshot of the terminal showing successful `terraform init` output.

<img width="763" height="215" alt="Screenshot 2026-12-06 124559" src="https://github.com/user-attachments/assets/6040ec2f-e990-4900-9fa3-9d6a286c942e" />

---

### Screenshot 19 — Terraform Validation

Add a screenshot of the terminal showing successful `terraform validate` output.

<img width="980" height="93" alt="Screenshot 2026-12-06 125222" src="https://github.com/user-attachments/assets/471bca59-0718-413f-86c4-e5b5532cdb68" />

---

### Screenshot 20 — Terraform Plan

Add a screenshot showing the Terraform plan summary and proposed resources.

<img width="1146" height="391" alt="Screenshot 2026-12-05 111426" src="https://github.com/user-attachments/assets/c1e4e332-b936-445a-bd53-e219a0490c02" />

---

### Screenshot 21 — Terraform Apply

Add a screenshot showing successful `terraform apply` completion.

<img width="975" height="240" alt="Screenshot 2026-12-06 125243" src="https://github.com/user-attachments/assets/2b85477b-f8a0-45a5-9866-8e76f30f5d27" />

---

### Screenshot 22 — Terraform Outputs

Add a screenshot showing the EC2 public IP and RDS endpoint returned by `terraform output`.

<img width="963" height="97" alt="Screenshot 2026-12-06 125255" src="https://github.com/user-attachments/assets/4dcf6a65-9b5a-4412-8e5c-ef8e501669a2" />

---

# Task 7 — Verify EC2, User Data, and Amazon RDS

## Goal

Verify that the EC2 and RDS resources were successfully provisioned and confirm that the EC2 user data script installed the required software.

## Evidence

### Screenshot 23 — EC2 Running

Add a screenshot of AWS CLI showing the EC2 instance running.

<img width="1537" height="641" alt="Screenshot 2026-12-06 174859" src="https://github.com/user-attachments/assets/0aa3356f-cc7b-48d5-9e48-01aa06d4670f" />

---

### Screenshot 24 — Private RDS Available

Add a screenshot of AWS CLI showing that RDS is available and not publicly accessible.

<img width="1540" height="648" alt="Screenshot 2026-12-06 175049" src="https://github.com/user-attachments/assets/777fec31-a52b-479e-b3f1-9a92fef699b6" />

---

### Screenshot 25 — Installed Software and Nginx

Add a screenshot of the EC2 terminal showing the required software version checks and the active Nginx service.

<img width="1138" height="557" alt="Screenshot 2026-12-06 175229" src="https://github.com/user-attachments/assets/f9cd6aab-62a8-409d-a06a-80edd76442a5" />

---

# Task 8 — Prepare the EpicBook Database

## Goal

Connect from EC2 to Amazon RDS, create the EpicBook database, import the schema and seed data, and verify the database contents.

## Evidence

### Screenshot 26 — EC2-to-RDS Connection

Add a screenshot of the terminal showing a successful connection from EC2 to Amazon RDS.

Ensure that the database password is not visible.

<img width="1052" height="627" alt="Screenshot 2026-12-06 175354" src="https://github.com/user-attachments/assets/3c0942d1-4f11-4ef4-b755-9f86d4224dd5" />

---

### Screenshot 27 — EpicBook Tables and Imported Data

Add a screenshot of the terminal showing the EpicBook tables and imported data.

<img width="1087" height="647" alt="Screenshot 2026-12-06 175844" src="https://github.com/user-attachments/assets/ca457698-ffa3-448b-a8dc-bd2cae0d8131" />

---

# Task 9 — Deploy and Configure the EpicBook Application

## Goal

Install EpicBook dependencies, configure the application to use Amazon RDS, configure Nginx as a reverse proxy, and start the application.

## Evidence

### Screenshot 28 — Dependencies and `node_modules`

Add a screenshot of the terminal showing successful dependency installation and the `node_modules` directory.

<img width="815" height="447" alt="Screenshot 2026-12-06 180132" src="https://github.com/user-attachments/assets/3b17a1d4-e52e-4795-b3b8-aa9d6403ff70" />

---

### Screenshot 29 — Nginx Configuration and Service

Add a screenshot of the terminal showing a successful Nginx configuration test and active service status.

<img width="958" height="645" alt="Screenshot 2026-12-06 180324" src="https://github.com/user-attachments/assets/9f132a05-e0f4-40f9-a8e3-3a617b1726b2" />

---

### Screenshot 30 — EpicBook on Port `8080`

Add a screenshot of the terminal showing EpicBook running or listening on port `8080`.

<img width="995" height="630" alt="Screenshot 2026-12-06 180438" src="https://github.com/user-attachments/assets/8f549768-9d52-41fc-a46f-6d5a327f426c" />

---

# Task 10 — Test End-to-End Functionality

## Goal

Verify that EpicBook, EC2, Nginx, and Amazon RDS work together successfully.

## EC2 Public IP URL

**EC2 Public IP URL:** http://54.123.45.67:8080/

## Evidence

### Screenshot 31 — EpicBook Through the EC2 Public IP

Add a screenshot of the browser showing EpicBook using the EC2 public IP.

<img width="972" height="576" alt="Screenshot 2026-12-06 180648" src="https://github.com/user-attachments/assets/db3dfe21-70f2-4f6f-8602-5a069f6d6f69" />

---

### Screenshot 32 — Cart or Checkout Action

Add a screenshot of the browser showing a successful cart or checkout action.

<img width="856" height="623" alt="Screenshot 2026-12-06 180745" src="https://github.com/user-attachments/assets/31b8dec9-9838-48d0-8e60-efa06060ce3f" />

---

### Screenshot 33 — Corresponding RDS Record

Add a screenshot of the terminal showing the corresponding RDS database record created by the application action.

Ensure that database credentials and other sensitive values are not visible.

<img width="953" height="588" alt="Screenshot 2026-12-06 180852" src="https://github.com/user-attachments/assets/bcd5b2c8-b2c6-4184-9082-49586b4a570a" />

---

# Task 11 — Destroy the Terraform Infrastructure

## Goal

Remove all AWS resources created by the modular Terraform configuration.

## Evidence

### Screenshot 34 — Terraform Destroy

Add a screenshot of the terminal showing successful `terraform destroy` completion.

<img width="702" height="347" alt="Screenshot 2026-12-06 181002" src="https://github.com/user-attachments/assets/b73e12ca-3f2c-4fc2-9ae8-9c584e59ec3c" />

---

# Task 12 — LinkedIn Post (Mandatory)

## Goal

Share what you built and learned from the modular AWS Terraform deployment.

Write the post in your own words and include at least one deployment screenshot or other proof. Ensure that the post can be viewed by the submission reviewer.

## Evidence

### Screenshot 35 — Published LinkedIn Post

Add a screenshot of the published LinkedIn post showing the post and at least one deployment image or other proof.

<img width="1896" height="962" alt="Screenshot 2026-12-06 181555" src="https://github.com/user-attachments/assets/08d19f6f-b228-43bf-949d-3d33a4375ee0" />

## LinkedIn Post URL

**LinkedIn Post URL:** https://lnkd.in/p/dQ4u6P7q

---

# Submission Instructions

- Complete Tasks 0–12 in sequence.
- Include all Screenshots 1–35 exactly as specified.
- Ensure that your full name is visible in the required screenshots.
- Include the working EpicBook EC2 public IP URL.
- Include the published LinkedIn post URL.
- Include proof of frontend, backend, and database integration.
- Ensure that the required Terraform root files, module files, and `user_data.sh` are included in the GitHub submission.
- Do not upload Terraform state files, `.pem` files, or a `terraform.tfvars` file containing passwords or other sensitive values.
- Do not expose AWS credentials, account IDs, private SSH keys, RDS passwords, access tokens, Terraform sensitive values, or other confidential information.
- Review all screenshots and files carefully before submitting through GitHub.

---

# Completion Checklist

- [✅] Installed and verified Terraform
- [✅] Installed and verified AWS CLI
- [✅] Configured AWS CLI
- [✅] Confirmed the AWS Region
- [✅] Installed the HashiCorp Terraform extension
- [✅] Created the modular Terraform project
- [✅] Created the root `main.tf`, `variables.tf`, and `outputs.tf`
- [✅] Created the Network module
- [✅] Created the EC2 module
- [✅] Created the RDS module
- [✅] Created the EC2 `user_data.sh`
- [✅] Created VPC `10.0.0.0/16`
- [✅] Created public subnet `10.0.1.0/24`
- [✅] Created private DB subnet A `10.0.2.0/24`
- [✅] Created private DB subnet B `10.0.3.0/24`
- [✅] Used different Availability Zones for the database subnets
- [✅] Created and attached the Internet Gateway
- [✅] Created the public route table
- [✅] Associated the public subnet with the public route table
- [✅] Created the EC2 Security Group
- [✅] Allowed HTTP port `80`
- [✅] Restricted SSH port `22`
- [✅] Created the RDS Security Group
- [✅] Allowed MySQL port `3306` from the EC2 Security Group only
- [✅] Exposed the required Network module outputs
- [✅] Defined the EC2 instance
- [✅] Connected `user_data.sh` using the EC2 `user_data` argument
- [✅] Configured EC2 with a public IP
- [✅] Installed the required software using user data
- [✅] Created the RDS DB subnet group
- [✅] Created Amazon RDS for MySQL
- [✅] Confirmed RDS is not publicly accessible
- [✅] Configured sensitive database variables
- [✅] Exposed the RDS endpoint-
- [✅] Connected all modules through the root module
- [✅] Passed Network module outputs to EC2 and RDS
- [✅] Added root EC2 public IP and RDS endpoint outputs
- [✅] Completed `terraform init`
- [✅] Completed `terraform validate`
- [✅] Reviewed `terraform plan`
- [✅] Completed `terraform apply`
- [✅] Verified EC2 is running
- [✅] Verified RDS is available
- [✅] Verified user data installation
- [✅] Connected to EC2 using SSH
- [✅] Cloned EpicBook
- [✅] Created the `bookstore` database
- [✅] Imported the database schema
- [✅] Imported author seed data
- [✅] Imported book seed data
- [✅] Verified database records
- [✅] Installed EpicBook dependencies
- [✅] Configured EpicBook to use RDS
- [✅] Configured Nginx
- [✅] Started EpicBook
- [✅] Verified port `8080`
- [✅] Loaded EpicBook through the EC2 public IP
- [✅] Verified product viewing
- [✅] Verified Add to Cart
- [✅] Verified the checkout or order workflow
- [✅] Confirmed application actions in Amazon RDS
- [✅] Completed `terraform destroy`
- [✅] Published the required LinkedIn post
- [✅] Added the LinkedIn post URL
- [✅] Captured all 35 required screenshots
- [✅] Confirmed that my full name is visible in the required screenshots
- [✅] Checked that no sensitive information is exposed

---

## About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory), focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations through hands-on experience.

---

## Resources

- EpicBook Repository: [https://github.com/pravinmishraaws/theepicbook](https://github.com/pravinmishraaws/theepicbook)
- EpicBook Installation, Configuration & Troubleshooting Guide: [Installation & Configuration Guide](https://github.com/pravinmishraaws/theepicbook/blob/main/Installation%20%26%20Configuration%20Guide.md)
- DMI Official Website: [https://dmi.pravinmishra.com](https://dmi.pravinmishra.com)
- University: [https://university.pravinmishra.com](https://university.pravinmishra.com)
- Discord Community: [https://discord.pravinmishra.com](https://discord.pravinmishra.com)
- Blog: [https://dmi.pravinmishra.com/blog](https://dmi.pravinmishra.com/blog)
- YouTube Playlist: [https://www.youtube.com/playlist?list=PLFeSNDtI4Cho](https://www.youtube.com/playlist?list=PLFeSNDtI4Cho)
- Pravin Mishra on LinkedIn: [https://www.linkedin.com/in/pravin-mishra-aws-trainer/](https://www.linkedin.com/in/pravin-mishra-aws-trainer/)
- CloudAdvisory on LinkedIn: [https://www.linkedin.com/company/thecloudadvisory/](https://www.linkedin.com/company/thecloudadvisory/)

---

*This submission is part of the DevOps Micro Internship (DMI) Cohort 3 — Agentic AI Track.*
