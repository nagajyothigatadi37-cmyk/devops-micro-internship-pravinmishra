# Assignment 01 — Set Up a Team-Ready Ansible Development Workstation

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will prepare an isolated and reusable Ansible development workstation.

You will install Ansible and supporting tools inside a Python virtual environment, configure VS Code, prepare SSH access, configure Git and pre-commit hooks, and document the complete setup.

This workstation will be used as the Ansible controller in upcoming assignments.

---

# Task 1 — Create and Initialize the Ansible Workspace

## Goal

Create the assignment workspace, initialize a Git repository, prepare the required directories, and add Git ignore rules for local and sensitive files.

### Evidence

#### Screenshot 1 — Terminal showing the `ansible-onboarding` path, `ls -la` output, and `git status` confirming the Git repository is on the `main` branch

<img width="807" height="707" alt="Screenshot 2026-12-13 201033" src="https://github.com/user-attachments/assets/a22900fd-c01f-4470-a032-b4e808411ae4" />

---

# Task 2 — Create the Virtual Environment and Install Ansible Tools

## Goal

Create an isolated Python virtual environment and install Ansible and the required validation tools without modifying the system Python environment.

### Evidence

#### Screenshot 2 — Terminal showing the active `(.venv)` environment, `which ansible`, `ansible --version`, `ansible-lint --version`, `yamllint --version`, and `pre-commit --version`

<img width="927" height="56" alt="Screenshot 2026-12-20 183840" src="https://github.com/user-attachments/assets/8c7393a6-ba78-40e2-b287-219c2475b03f" />

<img width="823" height="46" alt="Screenshot 2026-12-20 183905" src="https://github.com/user-attachments/assets/23f13ef4-1b0c-4719-8323-1b8ab8a77eab" />

<img width="1667" height="292" alt="Screenshot 2026-12-20 183933" src="https://github.com/user-attachments/assets/f0713e59-d5ac-475e-8bfb-bdfb68c27c86" />

<img width="963" height="53" alt="Screenshot 2026-12-20 183952" src="https://github.com/user-attachments/assets/a6fa051f-39a8-4f91-a073-aa1d4e921e97" />

<img width="853" height="50" alt="Screenshot 2026-12-20 184005" src="https://github.com/user-attachments/assets/9de67d1a-2cff-4d7e-85e4-3a70fa37cd1a" />

<img width="907" height="47" alt="Screenshot 2026-12-20 184012" src="https://github.com/user-attachments/assets/d2cf1f17-576a-4146-a027-9c6be43fea91" />

---

# Task 3 — Configure VS Code for Ansible Development

## Goal

Configure Visual Studio Code to use the project’s Python virtual environment and provide validation support for Python, YAML, and Ansible files.

### Evidence

#### Screenshot 3 — VS Code Extensions panel showing the Ansible, YAML, and Python extensions installed

<img width="1797" height="1010" alt="Screenshot 2026-12-20 185521" src="https://github.com/user-attachments/assets/7d864547-5443-4e82-a474-0ea708cc2d8b" />

---

#### Screenshot 4 — VS Code showing `.vscode/settings.json` and `.editorconfig` open side by side, with the required settings clearly visible

<img width="1780" height="755" alt="Screenshot 2026-12-20 185601" src="https://github.com/user-attachments/assets/bee680e4-8b40-4b3c-a9f5-d1cff9dd3d59" />

---

# Task 4 — Create the Baseline Ansible Configuration

## Goal

Create a reusable `ansible.cfg` file containing the default settings that will be used in this workspace and upcoming Ansible assignments.

### Evidence

#### Screenshot 5 — `ansible.cfg` open in VS Code or another editor, showing the complete configuration

<img width="1797" height="997" alt="Screenshot 2026-12-21 203244" src="https://github.com/user-attachments/assets/3b335543-50e4-4ee6-be79-8551eb73a7e9" />

---

#### Screenshot 6 — Terminal showing `ansible --version` with the `ansible.cfg` path and the output of `ansible-config dump --only-changed`

<img width="1712" height="866" alt="Screenshot 2026-12-21 203221" src="https://github.com/user-attachments/assets/c91572f8-21f8-4c3d-a5e9-a05fa2ade2d8" />

---

# Task 5 — Configure SSH Readiness

## Goal

Prepare SSH key authentication, load the key into the SSH agent, configure reusable SSH client settings, and understand how trusted host fingerprints are stored.

### Evidence

#### Screenshot 7 — Terminal showing `ssh-add -l` with the ED25519 key loaded and the SSH configuration verification output

<img width="1181" height="537" alt="Screenshot 2026-12-21 204736" src="https://github.com/user-attachments/assets/248c10bc-17eb-4d8f-a784-5c02cc3f9bb6" />

---

# Task 6 — Configure Git Identity and Pre-commit Hooks

## Goal

Configure your Git identity and install pre-commit hooks that validate YAML and Ansible files before commits are created.

### Evidence

#### Screenshot 8 — Terminal showing your Git full name, Git email, default branch, successful `pre-commit install` output, and `.git/hooks/pre-commit`

<img width="801" height="538" alt="Screenshot 2026-12-21 205156" src="https://github.com/user-attachments/assets/69034122-b913-4818-bf4a-7281c5095b2f" />

---

# Task 7 — Test the Complete Workstation Setup

## Goal

Verify that Ansible, the linting tools, Git hooks, SSH agent, and Git ignore rules are working correctly.

### Evidence

#### Screenshot 9 — Terminal showing `pre-commit run --all-files` completing successfully

<img width="1131" height="270" alt="Screenshot 2026-12-21 205741" src="https://github.com/user-attachments/assets/2dc23ef9-5ee5-4c68-8408-06d7c5852167" />

---

#### Screenshot 10 — Terminal showing `ansible --version` with the project configuration path and `ssh-add -l` with the ED25519 key loaded

<img width="1595" height="363" alt="Screenshot 2026-12-21 210736" src="https://github.com/user-attachments/assets/f71ea84c-4a7d-4aae-b831-759fde0d079f" />

<img width="1181" height="537" alt="Screenshot 2026-12-21 204736" src="https://github.com/user-attachments/assets/538b3630-b6b8-47ef-855c-aace0adf7da3" />

---

# Task 8 — Create the README and Onboarding Checklist

## Goal

Document the completed Ansible workstation setup and create a reusable checklist for preparing another workstation in the future.

### Evidence

#### Screenshot 11 — Terminal showing the final `ansible-onboarding` project structure

<img width="1581" height="473" alt="Screenshot 2026-12-21 211726" src="https://github.com/user-attachments/assets/3482bfba-97dc-41c1-a439-1131ffa2b078" />

---

#### Screenshot 12 — VS Code Markdown preview showing your full name, project summary, and part of the “New Machine? Do This” checklist

<img width="1787" height="982" alt="Screenshot 2026-12-21 211808" src="https://github.com/user-attachments/assets/19646581-3ef5-4d50-99d1-03b5bc2d3287" />

---

# Assignment Questions

Answer the following in your own words:

**1. What is one feature that makes your workstation setup team-friendly?**

Using shared configuration files such as ansible.cfg, requirements.txt, and .pre-commit-config.yaml helps every team member maintain a consistent environment and follow the same standards.

---

**2. What is one pitfall you avoided while completing the setup?**

I avoided accidentally committing SSH private keys and .venv/ to GitHub by configuring .gitignore and checking Git staging before committing.

---

**3. Why should Ansible be installed inside a Python virtual environment?**

A Python virtual environment isolates Ansible and its dependencies from system-wide Python packages. It prevents dependency conflicts and makes the project easier to maintain and reproduce.

---

**4. Why must SSH private keys and `.venv/` remain outside version control?**

SSH private keys must remain private to prevent unauthorized access to servers. The .venv/ directory contains machine-specific dependencies and unnecessary files, so excluding it keeps the repository secure, lightweight, and portable.

---

# Required Files

Confirm that the following files are included in your assignment workspace:

- [✅] `README.md`
- [✅] `requirements.txt`
- [✅] `.gitignore`
- [✅] `.editorconfig`
- [✅] `.vscode/settings.json`
- [✅] `ansible.cfg`
- [✅] `.pre-commit-config.yaml`
- [✅] `inventories/`
- [✅] `roles/`

---

# Submission Instructions

- Add all required screenshots in your submission.
- Full Name must be visible in required screenshots.
- All screenshots must be readable.
- Answer all assignment questions clearly in your own words.
- Do not expose SSH private-key contents, passwords, access tokens, API keys, credentials, private certificates, or other sensitive information.
- Submit only your Google Doc link.
- Ensure that anyone with the link can view the document.

---

# Completion Checklist

- [✅] Task 1: `ansible-onboarding` workspace created
- [✅] Task 1: Git initialized on the `main` branch
- [✅] Task 1: `.gitignore` created
- [✅] Task 2: Python virtual environment created
- [✅] Task 2: Virtual environment activated
- [✅] Task 2: Ansible installed inside `.venv`
- [✅] Task 2: `ansible-lint`, `yamllint`, and `pre-commit` installed
- [✅] Task 2: `requirements.txt` created
- [✅] Task 3: Required VS Code extensions installed
- [✅] Task 3: VS Code uses the Python interpreter from `.venv`
- [✅] Task 3: `.vscode/settings.json` created
- [✅] Task 3: `.editorconfig` created
- [✅] Task 4: `ansible.cfg` created
- [✅] Task 4: Ansible loads `ansible.cfg` from the project directory
- [✅] Task 5: ED25519 SSH key exists
- [✅] Task 5: SSH private key has not been exposed
- [✅] Task 5: SSH key loaded into the SSH agent
- [✅] Task 5: `~/.ssh/config` contains the required settings
- [✅] Task 5: `~/.ssh/known_hosts` exists
- [✅] Task 6: Git identity configured correctly
- [✅] Task 6: Pre-commit hooks installed
- [✅] Task 7: `pre-commit run --all-files` completes successfully
- [✅] Task 8: `README.md` contains your full name and workstation details
- [✅] Task 8: “New Machine? Do This” checklist contains 10–12 items
- [✅] All 12 required screenshots are included
- [✅] Assignment questions are answered
- [✅] No sensitive information is exposed
- [✅] Google Doc is accessible
- [✅] Google Doc link tested in an incognito or private browser window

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
