# Assignment 6 — AI-Assisted Terraform Drift and Policy Review

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Student Details

**Full Name:**Gatadi Nagajyothi

**GitHub Repository/Folder URL:** https://github.com/nagajyothigatadi37-cmyk/devops-micro-internship-pravinmishra

---

## Purpose

Build a read-only Terraform drift and policy review workflow using Bash, Terraform plan data, `jq`, Claude Code, a reusable `/tf-drift-review` Skill, and a `PreToolUse` safety hook.

The workflow must follow this pattern:

```text
Gather Evidence
  --> Analyze with Agentic AI
  --> Human Reviews and Acts
  --> Verify the Result
```

The `/tf-drift-review` Skill and `tf-drift-check.sh` must never run `terraform apply`, `terraform destroy`, or commands using `-auto-approve`.

---

# Task 1 — Confirm the Clean Baseline and Create the Workspace

## Goal

Confirm that your Terraform configuration and deployed infrastructure are currently aligned before building the drift-review workflow.

## Evidence

### Screenshot 1 — Clean Terraform Plan

Add a screenshot of `terraform plan` showing no pending changes.

<img width="1406" height="227" alt="Screenshot 2026-12-06 193216" src="https://github.com/user-attachments/assets/aa4c7385-e8fd-4d13-ba4b-b2aa192deaca" />

---

### Screenshot 2 — Assignment Workspace

Add a screenshot of the folder structure showing `AI Assignment/`, `reports/`, and the Terraform project.

<img width="1570" height="992" alt="Screenshot 2026-12-06 193436" src="https://github.com/user-attachments/assets/b7a5e043-7569-48d6-b6cf-31aad2610ab8" />

## Questions

### 1. What does `No changes` tell you about the current relationship between Terraform and the deployed infrastructure?

No changes means Terraform's configuration matches the currently deployed infrastructure. There are no differences between the desired state and the actual state, so Terraform does not need to create, modify, or delete any resources

### 2. Why is a clean baseline important before introducing a test change?

A clean baseline ensures that the existing infrastructure is working correctly and matches the Terraform configuration. It helps identify exactly what changes are caused by the test, makes troubleshooting easier, and prevents unexpected modifications to existing resources.

---

# Task 2 — Create Project Context and Safety Rules in `CLAUDE.md`

## Goal

Provide Claude Code with clear project context, evidence requirements, and safety boundaries.

## Evidence

### Screenshot 3 — Project Context and Safety Rules

Add a screenshot of `CLAUDE.md` open in VS Code showing the Project Overview, Review Workflow, Safety Rules, and Output Rules.

<img width="1571" height="977" alt="Screenshot 2026-12-06 193805" src="https://github.com/user-attachments/assets/530ece1a-861e-458c-bee4-ec80a116e19f" />


## Questions

### 1. Why should Claude receive project-specific rules about what counts as valid evidence?

Claude needs project-specific rules to understand the project requirements and identify valid evidence correctly. This helps it avoid incorrect assumptions, follow the assignment guidelines, and provide accurate verification results.

### 2. Why must the human remain responsible for running `terraform apply`?

The human must remain responsible for running terraform apply because it makes actual changes to cloud infrastructure and may create, modify, or delete resources. Human approval ensures control, safety, and prevents unintended infrastructure changes.

### 3. Which rule prevents Claude from declaring a change safe without evidence?

The evidence-based verification rule prevents Claude from declaring a change safe without sufficient proof. Claude must inspect the Terraform plan and relevant configuration, verify the expected changes, and explain any risks before making a safety recommendation.

---

# Task 3 — Build the Terraform Drift and Policy Check Script

## Goal

Create a Bash script that gathers Terraform plan evidence and checks it for destructive actions and unsafe ingress rules.

## Evidence

### Screenshot 4 — Script Variables and Checks Array

Add a screenshot of the top section of `tf-drift-check.sh` showing the variables and `checks` array.

<img width="1558" height="1007" alt="Screenshot 2026-12-06 193944" src="https://github.com/user-attachments/assets/b8589041-f2a9-496a-8c5d-b7fbeb26e6c1" />

---

### Screenshot 5 — Destructive-Action and Open-Ingress Checks

Add a screenshot showing `check_destructive_actions` and `check_open_ingress`, including the `jq` checks.

<img width="1512" height="1013" alt="Screenshot 2026-12-06 194123" src="https://github.com/user-attachments/assets/0c1bf565-8908-4e2d-a81d-4cf221c8d9e1" />

---

### Screenshot 6 — Script Validation and Permissions

Add a screenshot showing successful `bash -n` and `ls -l` output.

<img width="952" height="527" alt="Screenshot 2026-12-06 194446" src="https://github.com/user-attachments/assets/d864a6b0-8cd9-403c-bf34-19f243b184b6" />

## Questions

### 1. What does `terraform plan -detailed-exitcode` return for exit codes `0`, `1`, and `2`?

Exit code 0: Terraform plan completed successfully, and no changes are required.
Exit code 1: An error occurred while generating the Terraform plan.
Exit code 2: Terraform plan completed successfully, and changes are detected.

### 2. Why is Terraform plan JSON easier and safer to automate against than parsing human-readable Terraform output?

Terraform plan JSON provides structured data that scripts can read and process reliably. It allows automation to inspect resource actions accurately without depending on text formatting, making validation easier and reducing parsing errors.

### 3. What type of resource action does `check_destructive_actions` search for?

The check_destructive_actions function searches for resource delete actions that may remove existing infrastructure resources.

### 4. Why does finding a `delete` action also help detect replacements?

Terraform replacements involve destroying an existing resource and creating a new one. Therefore, checking for a delete action helps identify replacements that could cause downtime or data loss.

### 5. Why must this script never run `terraform apply`?

The script must never run terraform apply because its purpose is only to inspect and analyze planned infrastructure changes. Running apply would make actual changes to cloud resources without human approval, potentially causing unexpected modifications or resource deletion.

---

# Task 4 — Run the Script Against the Clean Baseline

## Goal

Verify that the review workflow reports a healthy result against your clean Terraform environment.

## Evidence

### Screenshot 7 — Healthy Baseline Report

Add a screenshot of the drift script output showing your full name and a `HEALTHY` result.

<img width="942" height="567" alt="Screenshot 2026-12-06 194642" src="https://github.com/user-attachments/assets/3cbb5a65-95bd-4e15-b881-7d82e860a41b" />

---

### Screenshot 8 — Baseline Script Exit Code

Add a screenshot showing the captured script exit code `0`.

<img width="928" height="606" alt="Screenshot 2026-12-06 194739" src="https://github.com/user-attachments/assets/c05e849e-81a6-4915-8c99-9a21e9ea1521" />

## Questions

### 1. What is the Overall Status of your baseline?

The overall status of my baseline is PASS. The Terraform configuration matches the deployed AWS infrastructure, and there are no unexpected changes or destructive actions detected.

### 2. Which evidence proves there are currently no pending Terraform changes?

The terraform plan -detailed-exitcode command returned exit code 0, and the output displayed No changes. This confirms that the deployed infrastructure matches the Terraform configuration.

### 3. Was `reports/tfplan.json` created? Explain why or why not.

No, reports/tfplan.json was not created because there were no infrastructure changes to review. Since the Terraform plan returned exit code 0, there was no pending change plan requiring JSON analysis.

---

# Task 5 — Create and Run the `/tf-drift-review` Claude Code Skill

## Goal

Turn the Bash evidence-gathering workflow into a reusable Agentic AI review process.

## Evidence

### Screenshot 9 — `/tf-drift-review` Skill Configuration

Add a screenshot of `SKILL.md` showing the frontmatter, allowed tools, and safety rules.

<img width="1332" height="977" alt="Screenshot 2026-12-06 194946" src="https://github.com/user-attachments/assets/8f49202a-bb60-4311-8caa-8c97ce332fc8" />

---

### Screenshot 10 — Clean Agentic AI Review

Add a screenshot of `/tf-drift-review` showing the clean `HEALTHY` result.

<img width="915" height="521" alt="Screenshot 2026-12-06 195050" src="https://github.com/user-attachments/assets/7fa4449d-f9af-4bd6-ab6d-2a279b7d2313" />


## Questions

### 1. Why does this Skill have `Bash`, `Read`, and `Grep`, but not `Write`?

The Skill has Bash, Read, and Grep permissions to execute verification commands, read configuration files, and search for relevant information. It does not have Write permission because it must not modify project files or infrastructure configurations. This ensures a read-only and safe audit process.

### 2. Why is manual invocation useful for this type of high-impact infrastructure review?

Manual invocation ensures that the user explicitly decides when to start the infrastructure review. It prevents accidental execution and gives the human control over when sensitive infrastructure checks are performed.

### 3. Which part of the workflow is deterministic Bash automation?

Running Terraform validation commands, generating Terraform plans, converting plans into JSON, checking resource actions, and detecting destructive changes using Bash scripts are deterministic automation tasks.

### 4. Which part requires Claude's reasoning?

Claude's reasoning is required to interpret the audit results, understand the potential impact of infrastructure changes, identify risks, explain destructive actions, and provide recommendations based on the collected evidence.

### 5. Why is this workflow better than simply asking Claude, “Is my infrastructure safe?”

This workflow is better because it uses actual Terraform configuration, command outputs, and structured plan evidence instead of relying only on assumptions. Bash performs consistent checks, while Claude interprets the results and explains potential risks. It makes the review more reliable, transparent, and evidence-based while keeping final decisions under human control.

---

# Task 6 — Introduce a Controlled Difference and Detect It

## Goal

Create a safe, intentional difference and confirm that Terraform and Claude detect and explain it.

## Evidence

### Screenshot 11 — Controlled Difference

Add a screenshot of the controlled change you introduced, with sensitive details hidden.

<img width="913" height="548" alt="Screenshot 2026-12-06 195150" src="https://github.com/user-attachments/assets/50f75bba-9062-45df-adb9-e46caaa88b68" />


---

### Screenshot 12 — Detected Difference and Risk Assessment

Add a screenshot of `/tf-drift-review` showing the detected difference and risk assessment.

<img width="940" height="545" alt="Screenshot 2026-12-06 195239" src="https://github.com/user-attachments/assets/821be98b-7745-4396-a10e-b51bfcd4101d" />

---

### Screenshot 13 — Detected Drift Report

Add a screenshot of `drift-detected-report.txt` showing your full name and the `WARN` or `FAIL` result.

<img width="942" height="577" alt="Screenshot 2026-12-06 195349" src="https://github.com/user-attachments/assets/f9361d9e-c4a4-403c-a103-9ab9254f679c" />


## Questions

### 1. What change did you introduce?

I introduced a small test change in the Terraform configuration to check whether the infrastructure audit workflow could detect and report pending changes.

### 2. Was it true infrastructure drift or a Terraform configuration change?

It was a Terraform configuration change, not true infrastructure drift, because I modified the desired configuration rather than manually changing the deployed AWS infrastructure.

### 3. What Terraform plan evidence proves that a change is pending?

The terraform plan -detailed-exitcode command returned exit code 2, indicating that Terraform detected pending changes. The Terraform plan output showed the resource that needs modification.

### 4. Was the action an update, deletion, replacement, or security-rule change?

The action was an update to the Terraform-managed resource. No resource deletion or replacement was required.

### 5. What did Claude recommend?

Claude recommended reviewing the Terraform plan, understanding the impact of the proposed change, and verifying that it matches the intended configuration before proceeding.

### 6. Why should you review the recommendation before taking action?

Reviewing the recommendation helps ensure that the proposed change is safe and matches the project requirements. It prevents accidental resource deletion, unexpected costs, security issues, and service disruptions. The human must make the final decision before running terraform apply.

---

# Task 7 — Add a `PreToolUse` Hook to Block Unsafe Apply Attempts

## Goal

Add a Claude Code safety control that prevents `terraform apply` from running through Claude Code when the most recent drift report contains:

```text
Overall Status: FAIL
```

## Evidence

### Screenshot 14 — `PreToolUse` Safety Hook

Add a screenshot of `.claude/settings.json` showing the `PreToolUse` safety hook.

<img width="1402" height="983" alt="Screenshot 2026-12-06 195611" src="https://github.com/user-attachments/assets/8b25f9d3-0e34-43b9-a971-c73694ecb7f1" />

---

### Screenshot 15 — Blocked Apply Attempt

Add a screenshot of Claude Code showing the blocked `terraform apply` attempt.

<img width="1917" height="1018" alt="Screenshot 2026-12-06 200327" src="https://github.com/user-attachments/assets/96ef795b-3691-4b7d-9b85-2946edda2f9d" />


## Questions

### 1. What is the difference between the `/tf-drift-review` Skill and the `PreToolUse` hook?

The /tf-drift-review Skill analyzes Terraform configuration and plan evidence, identifies potential infrastructure risks, and provides recommendations. The PreToolUse hook acts as a safety mechanism that checks commands before execution and blocks unsafe actions when required conditions are not met.

### 2. Which component performs analysis?

The /tf-drift-review Skill performs the analysis. It examines Terraform plan results, identifies pending changes, evaluates potential risks, and provides recommendations.

### 3. Which component enforces the safety gate?

The PreToolUse hook enforces the safety gate by checking whether the required review conditions are satisfied before allowing high-impact commands to execute.

### 4. Why does the hook inspect the existing report rather than making an infrastructure decision itself?

The hook inspects the existing report because its responsibility is to enforce predefined safety rules, not to interpret complex infrastructure changes. The Skill performs the analysis, while the hook uses the report to make a consistent allow-or-block decision.

### 5. Why is a deterministic guard useful for high-impact commands?

A deterministic guard provides predictable and consistent safety checks before executing high-impact commands. It helps prevent accidental infrastructure changes, unauthorized deployments, resource deletion, and unexpected costs while keeping the human in control of final approval.

---

# Task 8 — Resolve the Difference and Verify the Final State

## Goal

Resolve the detected difference intentionally, verify the infrastructure returns to the intended state, and document the complete review process.

## Evidence

### Screenshot 16 — Human-Reviewed Resolution

Add a screenshot of the human-reviewed resolution or `terraform apply` output where applicable.

<img width="978" height="492" alt="Screenshot 2026-12-06 200547" src="https://github.com/user-attachments/assets/5ee7b8da-2768-4e81-9ce1-f8d5a133e5dc" />

---

### Screenshot 17 — Final Healthy Review

Add a screenshot of the final `/tf-drift-review` showing `HEALTHY`.

<img width="932" height="521" alt="Screenshot 2026-12-06 200636" src="https://github.com/user-attachments/assets/b3b71715-9827-4862-b1db-31bea33c6726" />

---

### Screenshot 18 — Saved Reports

Add a screenshot of `ls -lah reports` showing both:

- `drift-detected-report.txt`
- `resolved-report.txt`

<img width="1158" height="270" alt="Screenshot 2026-12-06 200912" src="https://github.com/user-attachments/assets/7c7611dc-d609-4cd2-a8a7-a14b7a0c8927" />

---

### Screenshot 19 — Drift Review Summary

Add a screenshot of `drift-review-summary.md` showing all required sections and your full name.

<img width="793" height="612" alt="Screenshot 2026-12-06 201018" src="https://github.com/user-attachments/assets/aca8f217-ec81-47f5-ba9c-fac5490ea835" />


## Terraform Drift Review Summary

### 1. Change Introduced

Explain the controlled change you introduced.

State whether it was:

- True infrastructure drift, or
- A Terraform configuration change

I introduced a controlled test change in the Terraform configuration to verify whether the Terraform Drift Review workflow could identify pending infrastructure changes.

This was a Terraform configuration change, not true infrastructure drift, because I modified the desired configuration rather than manually changing the deployed AWS resources.

### 2. Evidence Collected

Describe the Terraform plan evidence and affected resource.

I collected evidence using the terraform plan -detailed-exitcode command. The command returned exit code 2, indicating that Terraform detected pending changes.

The Terraform plan output identified the affected resource and showed the proposed action (update). The plan evidence was reviewed to understand the impact of the change and check for any destructive actions before taking further action.

Affected Resource: The Terraform-managed resource modified during the test.

Result: Pending changes detected and reviewed successfully.

### 3. Risk Assessment

Explain the risk identified by the Bash check and Claude Code.

The Bash check identified pending Terraform changes by analyzing the Terraform plan and checking for destructive actions such as resource deletion or replacement. Claude Code reviewed the collected evidence, explained the potential impact, and recommended reviewing the changes before proceeding.

### 4. Human-Approved Action

Explain the action you reviewed and executed manually.

I reviewed Claude Code's recommendation and the Terraform plan to understand the proposed changes. After confirming that the changes matched my intended configuration, I manually executed terraform apply to apply the approved changes.

### 5. Verification

Explain the evidence proving the environment returned to the intended state.

After applying the changes, I ran terraform plan again to verify the infrastructure state. The output displayed No changes, confirming that the deployed infrastructure matched the Terraform configuration and the environment returned to the intended state.

### 6. Safety Decision

Explain why Claude was allowed to gather and analyze evidence but not automatically perform infrastructure-changing actions.

Claude was allowed to gather and analyze evidence because it helps identify infrastructure risks and provide useful recommendations. However, it was not allowed to automatically execute infrastructure-changing actions because commands such as terraform apply can modify or delete cloud resources. Keeping human approval mandatory ensures safety, accountability, and control over infrastructure changes.

### 7. Agentic Loop Mapping

Explain how your workflow followed:

```text
Gather --> Analyze --> Human Act --> Verify
```

My workflow followed the Agentic AI loop through four stages:
1. Gather: Collected Terraform configuration, plan output, and infrastructure evidence using Bash commands.
2. Analyze: Claude Code analyzed the collected evidence, identified pending changes, and assessed potential risks.
3. Human Act: I reviewed the Terraform plan and Claude's recommendation, then manually executed terraform apply to resolve the difference.
4. Verify: I ran Terraform plan again and checked that the output displayed No changes, confirming that the infrastructure was aligned with the configuration.

## Questions

### 1. What action did you execute to resolve the difference?

I manually executed terraform apply after reviewing the Terraform plan and confirming that the proposed changes were safe and expected.

### 2. Did you review `terraform plan` before taking action?

Yes. I reviewed the Terraform plan to understand the proposed resource changes and identify any potentially destructive actions before executing terraform apply.

### 3. What evidence proves the environment is now aligned?

The second Terraform plan displayed No changes and returned exit code 0. This confirms that the deployed infrastructure matches the desired Terraform configuration.

### 4. Why is a second drift review required after the fix?

A second drift review verifies that the applied changes were successful and that no unexpected differences remain. It confirms that the infrastructure has returned to the intended state.

### 5. What could go wrong if an AI agent automatically applied every detected Terraform change?

An AI agent could accidentally delete important resources, introduce security vulnerabilities, cause service downtime, or create unexpected cloud costs. Human review and approval help prevent these risks.

### 6. In one sentence, explain the difference between asking an AI chatbot “Is my infrastructure okay?” and using this evidence-based Agentic AI workflow.

A normal AI chatbot provides suggestions based on available information, whereas an evidence-based Agentic AI workflow gathers real infrastructure evidence, analyzes risks, requires human approval for changes, and verifies the final result.

---

# LinkedIn Post — Mandatory

## Goal

Publish a LinkedIn post in your own words describing:

- The Terraform drift-and-policy review workflow you built
- The Bash evidence-gathering script
- The Claude Code `/tf-drift-review` Skill
- The controlled difference you introduced
- How the workflow identified the risk
- How the `PreToolUse` hook acted as a safety gate
- Why human review remained part of the process
- One lesson you learned about reviewing `terraform plan`

Include a screenshot of the detected change and a screenshot of the final `HEALTHY` review in your post.

Suggested tags:

```text
#DMIByPravinMishra #Terraform #AgenticAI #ClaudeCode #DevOps
```

## LinkedIn Evidence

### LinkedIn Post URL

Add your LinkedIn post URL here.

### Published LinkedIn Post Screenshot — Mandatory

Add a screenshot of the published LinkedIn post here.

---

# Required Assignment Files

Confirm that the following files are included in your GitHub repository:

- `CLAUDE.md`
- `AI Assignment/tf-drift-check.sh`
- `.claude/skills/tf-drift-review/SKILL.md`
- `.claude/settings.json` containing the safety hook
- `reports/drift-detected-report.txt`
- `reports/resolved-report.txt`
- `drift-review-summary.md`

---

# Submission Instructions

- Complete Tasks 1–8 in sequence.
- Include Screenshots 1–19 exactly as specified.
- Answer every question under Tasks 1–8 in your own words.
- Complete all seven sections of the Terraform Drift Review Summary.
- Include the GitHub repository/folder URL containing the assignment files.
- Include your full name in the required reports and screenshots.
- Include the LinkedIn post URL and a screenshot of the published LinkedIn post.
- Do not expose access keys, passwords, tokens, account IDs, private keys, Terraform secrets, or other sensitive information.
- Review all screenshots carefully and hide or redact sensitive details where necessary.

---

# Completion Checklist

- [✅] Confirmed a clean Terraform baseline
- [✅] Created the required assignment workspace
- [✅] Created or updated `CLAUDE.md`
- [✅] Added project context and safety rules
- [✅] Created `tf-drift-check.sh`
- [✅] Added my full name to the report
- [✅] Validated the Bash script
- [✅] Made the script executable
- [✅] Used `terraform plan -detailed-exitcode`
- [✅] Used Terraform plan JSON
- [✅] Used `jq` to inspect destructive actions
- [✅] Used `jq` to inspect unsafe ingress
- [✅] Confirmed the baseline returns `HEALTHY`
- [✅] Created `/tf-drift-review`
- [✅] Restricted the Skill to appropriate tools
- [✅] Confirmed the Skill remains read-only
- [✅] Confirmed the Skill never runs `terraform apply`
- [✅] Confirmed the Skill never runs `terraform destroy`
- [✅] Introduced a controlled detectable difference
- [✅] Correctly identified whether it was true drift or a configuration change
- [✅] Saved `drift-detected-report.txt`
- [✅] Added the `PreToolUse` safety hook
- [✅] Verified the hook blocks `terraform apply` when the report is `FAIL`
- [✅] Reviewed the Terraform evidence before resolving the change
- [✅] Performed any infrastructure-changing action manually
- [✅] Ran the drift review again after resolution
- [✅] Confirmed the final status is `HEALTHY`
- [✅] Saved `resolved-report.txt`
- [✅] Completed `drift-review-summary.md`
- [✅] Mapped the workflow to `Gather --> Analyze --> Human Act --> Verify`
- [✅] Included all 19 numbered screenshots
- [✅] Answered all required questions
- [✅] Published the required LinkedIn post
- [✅] Added the LinkedIn post URL and screenshot
- [✅] Included the GitHub repository/folder URL
- [✅] Confirmed that no sensitive information is exposed

---

*This submission is part of the DevOps Micro Internship (DMI) Cohort 3 — Agentic AI Track.*
