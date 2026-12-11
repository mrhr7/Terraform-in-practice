# Terraform in Practice

**Terraform from Zero to Certified** — Companion code and hands-on exercises for the [DevOps in Practice](https://www.youtube.com/@devops_in_practice_pro) Terraform video series.

This repository contains 28 self-contained, hands-on episodes. Episodes 01–23 take you from total beginner to passing the **HashiCorp Certified: Terraform Associate (004)** exam while learning production-grade infrastructure as code practices. Episodes 24–28 are a **troubleshooting block**: real errors from highly voted Stack Overflow questions and GitHub issues, reproduced and fixed step by step.

Every demo is completely credential-free, utilizing official standard providers (`local`, `random`, `null`, `time`, `tls`). You can clone this repository and follow along on any machine (Linux, macOS, Windows) without setting up or paying for cloud accounts.

---

## 📚 Episodes Index

| # | Episode Title | Code Directory | Video |
|---|---------------|----------------|-------|
| 01 | [What Is Terraform? Infrastructure as Code Explained](./ep01_what_is_terraform/) | [`ep01_what_is_terraform`](./ep01_what_is_terraform/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 02 | [Install Terraform and Master the Core Workflow](./ep02_install_and_workflow/) | [`ep02_install_and_workflow`](./ep02_install_and_workflow/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 03 | [Terraform Providers Explained: Registry, Versions and the Lock File](./ep03_providers/) | [`ep03_providers`](./ep03_providers/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 04 | [Terraform Resources, References and the Dependency Graph](./ep04_resources_and_dependencies/) | [`ep04_resources_and_dependencies`](./ep04_resources_and_dependencies/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 05 | [Terraform Input Variables and Types Explained](./ep05_input_variables/) | [`ep05_input_variables`](./ep05_input_variables/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 06 | [Terraform Outputs and Locals Explained](./ep06_outputs_and_locals/) | [`ep06_outputs_and_locals`](./ep06_outputs_and_locals/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 07 | [Terraform State Deep Dive: Inspect, Drift and Refresh-Only](./ep07_state/) | [`ep07_state`](./ep07_state/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 08 | [Terraform Data Sources Explained](./ep08_data_sources/) | [`ep08_data_sources`](./ep08_data_sources/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 09 | [Terraform Expressions and Functions with terraform console](./ep09_expressions_and_functions/) | [`ep09_expressions_and_functions`](./ep09_expressions_and_functions/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 10 | [Terraform count vs for_each: Create Many Resources from One Block](./ep10_count_and_for_each/) | [`ep10_count_and_for_each`](./ep10_count_and_for_each/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 11 | [Terraform depends_on and lifecycle: Control Order and Replacement](./ep11_depends_on_and_lifecycle/) | [`ep11_depends_on_and_lifecycle`](./ep11_depends_on_and_lifecycle/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 12 | [Terraform Custom Conditions: Validation, Preconditions, Postconditions and Checks](./ep12_custom_conditions/) | [`ep12_custom_conditions`](./ep12_custom_conditions/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 13 | [Terraform Sensitive Data: sensitive, State Secrets, Ephemeral Values and Vault](./ep13_sensitive_data/) | [`ep13_sensitive_data`](./ep13_sensitive_data/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 14 | [Using Terraform Modules: Sources, Versions and Outputs](./ep14_using_modules/) | [`ep14_using_modules`](./ep14_using_modules/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 15 | [Writing Your Own Terraform Module: Structure and Variable Scope](./ep15_writing_modules/) | [`ep15_writing_modules`](./ep15_writing_modules/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 16 | [Terraform Backends, State Locking and Remote State](./ep16_backends_and_remote_state/) | [`ep16_backends_and_remote_state`](./ep16_backends_and_remote_state/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 17 | [Terraform CLI Workspaces: One Configuration, Many States](./ep17_workspaces/) | [`ep17_workspaces`](./ep17_workspaces/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 18 | [Importing Existing Infrastructure into Terraform](./ep18_import/) | [`ep18_import`](./ep18_import/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 19 | [Refactoring Terraform Safely: moved, removed and -replace](./ep19_refactoring/) | [`ep19_refactoring`](./ep19_refactoring/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 20 | [Terraform Test and TF_LOG: Testing and Troubleshooting Your Code](./ep20_testing_and_troubleshooting/) | [`ep20_testing_and_troubleshooting`](./ep20_testing_and_troubleshooting/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 21 | [HCP Terraform Explained: Remote Runs, terraform login and the cloud Block](./ep21_hcp_terraform_workflow/) | [`ep21_hcp_terraform_workflow`](./ep21_hcp_terraform_workflow/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 22 | [HCP Terraform for Teams: Projects, Variable Sets, Run Triggers and Policy](./ep22_hcp_terraform_governance/) | [`ep22_hcp_terraform_governance`](./ep22_hcp_terraform_governance/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 23 | [Terraform Associate 004 Exam Recap: Every Objective in One Episode](./ep23_exam_recap/) | [`ep23_exam_recap`](./ep23_exam_recap/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |

### 🔧 Troubleshooting Block

The configurations in these episodes fail **on purpose**. Each episode README shows how to reproduce the error and apply the fix.

| # | Episode Title | Code Directory | Video |
|---|---------------|----------------|-------|
| 24 | [Troubleshooting Terraform: Read the Error, Then Search Like a Pro](./ep24_troubleshooting_method/) | [`ep24_troubleshooting_method`](./ep24_troubleshooting_method/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 25 | [Unlock a Locked Terraform State: Error Acquiring the State Lock](./ep25_unlock_state/) | [`ep25_unlock_state`](./ep25_unlock_state/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 26 | [Fix terraform init Errors: Provider Not Found, Lock File and Backend Config](./ep26_init_errors/) | [`ep26_init_errors`](./ep26_init_errors/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 27 | [Fix Terraform Plan Errors: Invalid for_each, Missing Instance Key and Cycles](./ep27_plan_errors/) | [`ep27_plan_errors`](./ep27_plan_errors/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |
| 28 | [Recover from Terraform State Disasters: Deleted State, Already Exists and Safe State Surgery](./ep28_state_recovery/) | [`ep28_state_recovery`](./ep28_state_recovery/) | [Watch Video](https://www.youtube.com/@devops_in_practice_pro) |

---

## 🎯 Exam Objective Coverage (004)

| Objective Area | Covered in Episodes |
|----------------|---------------------|
| **1. Understand IaC concepts & multi-cloud** (1a, 1b, 1c) | [Ep 01](./ep01_what_is_terraform/) |
| **2. Understand Terraform's purpose & providers** (2a, 2b, 2c, 2d) | [Ep 01](./ep01_what_is_terraform/), [Ep 02](./ep02_install_and_workflow/), [Ep 03](./ep03_providers/), [Ep 07](./ep07_state/) |
| **3. Understand Terraform basics & core workflow** (3a–3g) | [Ep 02](./ep02_install_and_workflow/) |
| **4. Use Terraform CLI & HCL features** (4a–4h) | [Ep 04](./ep04_resources_and_dependencies/), [Ep 05](./ep05_input_variables/), [Ep 06](./ep06_outputs_and_locals/), [Ep 08](./ep08_data_sources/), [Ep 09](./ep09_expressions_and_functions/), [Ep 10](./ep10_count_and_for_each/), [Ep 11](./ep11_depends_on_and_lifecycle/), [Ep 12](./ep12_custom_conditions/), [Ep 13](./ep13_sensitive_data/) |
| **5. Interact with Terraform modules** (5a–5d) | [Ep 14](./ep14_using_modules/), [Ep 15](./ep15_writing_modules/) |
| **6. Manage state, locking, and backends** (6a–6d) | [Ep 07](./ep07_state/), [Ep 16](./ep16_backends_and_remote_state/), [Ep 19](./ep19_refactoring/) |
| **7. Inspect and troubleshoot** (7a, 7b, 7c) | [Ep 07](./ep07_state/), [Ep 18](./ep18_import/), [Ep 20](./ep20_testing_and_troubleshooting/) |
| **8. HCP Terraform (Cloud) capabilities** (8a–8d) | [Ep 17](./ep17_workspaces/), [Ep 21](./ep21_hcp_terraform_workflow/), [Ep 22](./ep22_hcp_terraform_governance/) |
| **Complete Comprehensive Recap** | [Ep 23](./ep23_exam_recap/) |

---

## 📝 Practice Exams

Two full Terraform Associate (004) practice exams, 57 questions and 60 minutes each, weighted across all eight exam areas. Every answer is explained and links to the episode that teaches it.

- [Practice Exam 1](./practice-exams/practice-exam-1.md)
- [Practice Exam 2](./practice-exams/practice-exam-2.md)

---

## 🚀 Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/mrhr7/terraform-in-practice.git
   cd terraform-in-practice
   ```

2. **Navigate into any episode:**
   ```bash
   cd ep01_what_is_terraform
   ```

3. **Initialize and run:**
   ```bash
   terraform init
   terraform plan -out=tfplan
   terraform apply tfplan
   ```

4. **Clean up when finished:**
   ```bash
   terraform destroy -auto-approve
   ```

---

## 🛠️ Recommended Tools

In addition to standard Terraform, this series explores industry-standard tools:
- [tfenv](https://github.com/tfutils/tfenv) — Terraform version management
- [tflint](https://github.com/terraform-linters/tflint) — Terraform linter for best practices & error prevention
- [Trivy](https://github.com/aquasecurity/trivy) / [checkov](https://github.com/bridgecrewio/checkov) — Infrastructure as Code security scanning
- [Infracost](https://github.com/infracost/infracost) — Cloud cost estimates directly in pull requests
- [terraform-docs](https://github.com/terraform-docs/terraform-docs) — Automated documentation generation for modules
- [pre-commit](https://pre-commit.com/) + [pre-commit-terraform](https://github.com/antonbabenko/pre-commit-terraform) — Run fmt, validate and tflint before every commit

---

## 📺 Channel & Community

Follow the complete video series on YouTube:  
👉 **[DevOps in Practice on YouTube](https://www.youtube.com/@devops_in_practice_pro)**
