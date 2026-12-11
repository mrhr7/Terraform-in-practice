# Terraform Associate (004) Practice Exam 2

Practice for the **HashiCorp Certified: Terraform Associate (004)** exam, written to match the
[Terraform from Zero](../README.md) course. 57 questions, weighted across the eight exam areas like the real exam.

## How to use it

1. Set a timer for **60 minutes**, the length of the real exam.
2. Answer every question before you open any answer. Note your choice for each one.
3. Check your answers with the [answer key](#answer-key) at the end, then read the explanations under the questions you missed.
4. Every explanation links to the episode that teaches the topic. Rewatch it, and run its demo from this repository.

Questions are single answer unless they say **(Choose two.)**, in which case both answers must be right to score.
The exam tests Terraform 1.12, so nothing here depends on a newer version.
When you're done, try [Practice Exam 1](practice-exam-1.md).

---

## Part 1: Infrastructure as Code (IaC) with Terraform

### Question 1

Which is an example of infrastructure as code?

- **A.** A Terraform configuration stored in a Git repository
- **B.** A screenshot of a load balancer's settings
- **C.** A runbook describing which console buttons to click
- **D.** A spreadsheet listing every server

<details>
<summary>Show answer</summary>

**Answer: A**

Only the Terraform configuration is machine-readable code that tools can apply. The others document infrastructure; they don't create or manage it.

Objective 1a. Learn it in [Episode 01: What Is Terraform? Infrastructure as Code Explained](../ep01_what_is_terraform/).

</details>

### Question 2

Someone changed a firewall rule by hand in the cloud console. How does managing it with Terraform help?

- **A.** Terraform blocks all console access
- **B.** Terraform silently copies the manual change into the code
- **C.** Nothing; Terraform can't see changes made outside it
- **D.** The next plan shows the difference between the configuration and the real resource

<details>
<summary>Show answer</summary>

**Answer: D**

Terraform refreshes the real objects during plan, so it detects drift and proposes changes that bring the resource back to what the code says.

Objective 1b. Learn it in [Episode 01: What Is Terraform? Infrastructure as Code Explained](../ep01_what_is_terraform/).

</details>

### Question 3

True or false: Terraform can manage services that aren't cloud infrastructure, such as GitHub repositories or monitoring dashboards.

- **A.** True
- **B.** False

<details>
<summary>Show answer</summary>

**Answer: A**

Terraform is service-agnostic. Any platform with an API can have a provider, and the registry has providers for SaaS tools, DNS, monitoring and more.

Objective 1c. Learn it in [Episode 01: What Is Terraform? Infrastructure as Code Explained](../ep01_what_is_terraform/).

</details>

### Question 4

Which approach is imperative rather than declarative?

- **A.** A Terraform module with input variables
- **B.** A Terraform configuration that lists the resources you want
- **C.** A Kubernetes manifest describing a deployment
- **D.** A shell script that runs CLI commands to create resources step by step

<details>
<summary>Show answer</summary>

**Answer: D**

An imperative script says how to reach the result, step by step. Declarative tools describe the desired result and work out the steps themselves.

Objective 1a. Learn it in [Episode 01: What Is Terraform? Infrastructure as Code Explained](../ep01_what_is_terraform/).

</details>

### Question 5

How can one Terraform configuration manage both on-premises and public cloud resources?

- **A.** By using a provider for each platform in the same configuration
- **B.** It can't; Terraform only supports public clouds
- **C.** By running a separate Terraform binary for each platform
- **D.** By converting on-premises servers to cloud resources first

<details>
<summary>Show answer</summary>

**Answer: A**

Hybrid setups use several providers side by side, for example one for an on-premises virtualization platform and one for a public cloud, in one workflow.

Objective 1c. Learn it in [Episode 01: What Is Terraform? Infrastructure as Code Explained](../ep01_what_is_terraform/).

</details>

## Part 2: Terraform fundamentals

### Question 6

In `required_providers`, the source `hashicorp/random` is short for which full address?

- **A.** hashicorp.com/providers/random
- **B.** releases.hashicorp.com/random
- **C.** github.com/hashicorp/random
- **D.** registry.terraform.io/hashicorp/random

<details>
<summary>Show answer</summary>

**Answer: D**

A source address is `[HOSTNAME/]NAMESPACE/TYPE`. When the hostname is left out, Terraform uses the public registry, `registry.terraform.io`.

Objective 2a. Learn it in [Episode 03: Terraform Providers Explained: Registry, Versions and the Lock File](../ep03_providers/).

</details>

### Question 7

Which constraint allows versions from 1.2.0 up to, but not including, 2.0.0?

- **A.** ~> 1.2
- **B.** ~> 1.2.0
- **C.** = 1.2
- **D.** >= 1.2

<details>
<summary>Show answer</summary>

**Answer: A**

`~> 1.2` means `>= 1.2, < 2.0`. `~> 1.2.0` would stop below 1.3.0, and `>= 1.2` has no upper limit.

Objective 2a. Learn it in [Episode 03: Terraform Providers Explained: Registry, Versions and the Lock File](../ep03_providers/).

</details>

### Question 8

Developers use macOS and CI runs on Linux. CI fails because the lock file doesn't contain checksums for Linux. What fixes it?

- **A.** Delete the lock file in CI
- **B.** Run terraform init -reconfigure
- **C.** Add the lock file to .gitignore
- **D.** Run terraform providers lock with a -platform flag for each platform, and commit the lock file

<details>
<summary>Show answer</summary>

**Answer: D**

`terraform providers lock -platform=linux_amd64 -platform=darwin_arm64 ...` records checksums for every listed platform, so all machines verify against one committed lock file.

Objective 2a. Learn it in [Episode 03: Terraform Providers Explained: Registry, Versions and the Lock File](../ep03_providers/).

</details>

### Question 9

A resource type is used, but its provider isn't listed in `required_providers`. Which source does Terraform assume?

- **A.** A provider from the local plugin cache only
- **B.** hashicorp/<name>
- **C.** The provider is skipped
- **D.** The first provider in the configuration

<details>
<summary>Show answer</summary>

**Answer: B**

Without a declaration, Terraform takes the first word of the resource type and assumes the `hashicorp` namespace. Community providers must be declared with their real source, in every module that uses them.

Objective 2b. Learn it in [Episode 03: Terraform Providers Explained: Registry, Versions and the Lock File](../ep03_providers/).

</details>

### Question 10

True or false: a single configuration can use resources from several different providers.

- **A.** True
- **B.** False

<details>
<summary>Show answer</summary>

**Answer: A**

Configurations often combine providers, for example a cloud provider with random and tls. Terraform installs each one during init.

Objective 2c. Learn it in [Episode 03: Terraform Providers Explained: Registry, Versions and the Lock File](../ep03_providers/).

</details>

### Question 11

Which TWO statements about the state file are true? (Choose two.)

- **A.** You should not edit it by hand
- **B.** It can contain secrets in plain text, so access to it must be protected
- **C.** Terraform deletes it after every apply
- **D.** Committing it to Git is the recommended way for teams to share it
- **E.** It is only used by terraform destroy

<details>
<summary>Show answer</summary>

**Answer: A, B**

State holds every attribute, including secrets, so keep it in a protected remote backend, not in Git. Change it only through Terraform commands and blocks, never by hand.

Objective 2d. Learn it in [Episode 07: Terraform State Deep Dive: Inspect, Drift and Refresh-Only](../ep07_state/).

</details>

## Part 3: Core Terraform workflow

### Question 12

Which step of the core workflow shows what Terraform will change before it changes anything?

- **A.** apply
- **B.** init
- **C.** plan
- **D.** write

<details>
<summary>Show answer</summary>

**Answer: C**

`terraform plan` compares the configuration with the state and real infrastructure, and lists the actions it would take. Nothing changes until apply.

Objective 3a. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/).

</details>

### Question 13

You added a new provider to `required_providers`, and plan fails with "Inconsistent dependency lock file". What fixes it?

- **A.** terraform apply -refresh-only
- **B.** terraform fmt
- **C.** terraform init
- **D.** terraform validate

<details>
<summary>Show answer</summary>

**Answer: C**

The lock file doesn't list the new provider yet. `terraform init` installs it and records it in the lock file, which you then commit.

Objective 3b. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/).

</details>

### Question 14

Where does `terraform init` install providers by default?

- **A.** In the .terraform directory inside the working directory
- **B.** In the lock file
- **C.** In /usr/bin
- **D.** In the state file

<details>
<summary>Show answer</summary>

**Answer: A**

Providers and modules go into `.terraform/` in the working directory. That folder isn't committed; the lock file is.

Objective 3b. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/).

</details>

### Question 15

True or false: `terraform validate` needs an initialized working directory, with providers and modules installed.

- **A.** True
- **B.** False

<details>
<summary>Show answer</summary>

**Answer: A**

Validation uses the provider schemas to check arguments, so the working directory must be initialized first. It still doesn't contact any remote API or state.

Objective 3c. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/).

</details>

### Question 16

Which command shows what `terraform destroy` would remove, without destroying anything?

- **A.** terraform state list -destroy
- **B.** terraform show -destroy
- **C.** terraform destroy -check
- **D.** terraform plan -destroy

<details>
<summary>Show answer</summary>

**Answer: D**

`plan -destroy` creates a destroy plan for review. You can save it with `-out` and apply that plan file later.

Objective 3d. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/).

</details>

### Question 17

In plan output, what does the `~` symbol mean?

- **A.** A data source will be read
- **B.** The resource will be destroyed
- **C.** The resource will be created
- **D.** The resource will be updated in place

<details>
<summary>Show answer</summary>

**Answer: D**

`~` is an in-place update: the resource keeps its identity and only some arguments change.

Objective 3d. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/).

</details>

### Question 18

What does `terraform apply -auto-approve` do?

- **A.** Approves the plan in HCP Terraform
- **B.** Runs plan only
- **C.** Applies without asking for interactive approval
- **D.** Applies only resources marked as approved

<details>
<summary>Show answer</summary>

**Answer: C**

`-auto-approve` skips the yes prompt. Use it in automation or throwaway environments, not when a human should review the plan.

Objective 3e. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/) · [Episode 11: Terraform depends_on and lifecycle: Control Order and Replacement](../ep11_depends_on_and_lifecycle/).

</details>

### Question 19

In current Terraform versions, how do you force one resource to be destroyed and recreated?

- **A.** terraform destroy -target=ADDRESS then apply
- **B.** terraform apply -replace=ADDRESS
- **C.** terraform taint ADDRESS
- **D.** terraform state rm ADDRESS

<details>
<summary>Show answer</summary>

**Answer: B**

`-replace` plans a replacement of that resource, and you can preview it with `plan -replace` first. `terraform taint` is deprecated in favour of it.

Objective 3e. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/) · [Episode 11: Terraform depends_on and lifecycle: Control Order and Replacement](../ep11_depends_on_and_lifecycle/).

</details>

### Question 20

True or false: `terraform destroy` removes the managed infrastructure and its entries in the state, but leaves your configuration files unchanged.

- **A.** True
- **B.** False

<details>
<summary>Show answer</summary>

**Answer: A**

Destroy deletes the real objects and removes them from state. Your `.tf` files are untouched, so a later apply would create everything again.

Objective 3f. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/).

</details>

### Question 21

Which TWO things does `terraform fmt` do by default? (Choose two.)

- **A.** Lists the names of the files it changed
- **B.** Removes unused variables
- **C.** Upgrades provider versions
- **D.** Rewrites configuration files in the canonical style
- **E.** Checks references between resources

<details>
<summary>Show answer</summary>

**Answer: A, D**

`fmt` rewrites files to the standard layout and prints the names of the files it changed. It doesn't check logic; that's `validate`.

Objective 3g. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/).

</details>

## Part 4: Terraform configuration

### Question 22

A data source reads an attribute of a resource that is created in the same apply. When is the data source read?

- **A.** Only during terraform refresh
- **B.** During plan, before the resource exists
- **C.** Never; this is an error
- **D.** During apply, after the resource it depends on is created

<details>
<summary>Show answer</summary>

**Answer: D**

Data sources are normally read during plan. When their arguments depend on values not known until apply, Terraform defers the read to apply.

Objective 4a. Learn it in [Episode 04: Terraform Resources, References and the Dependency Graph](../ep04_resources_and_dependencies/) · [Episode 08: Terraform Data Sources Explained](../ep08_data_sources/).

</details>

### Question 23

`aws_instance.web` uses `count`. What does `aws_instance.web[*].id` return?

- **A.** A list of the IDs of all instances
- **B.** The number of instances
- **C.** An error; splat only works with for_each
- **D.** The ID of the first instance

<details>
<summary>Show answer</summary>

**Answer: A**

The splat expression `[*]` collects the attribute from every instance into a list.

Objective 4b. Learn it in [Episode 04: Terraform Resources, References and the Dependency Graph](../ep04_resources_and_dependencies/) · [Episode 10: Terraform count vs for_each: Create Many Resources from One Block](../ep10_count_and_for_each/).

</details>

### Question 24

A variable has no default, and you run `terraform plan -input=false` without setting it anywhere. What happens?

- **A.** The plan fails with an error about the missing variable
- **B.** Terraform prompts for the value
- **C.** The variable is set to null
- **D.** Terraform uses an empty string

<details>
<summary>Show answer</summary>

**Answer: A**

A variable without a default is required. With `-input=false`, Terraform can't prompt, so it stops with an error.

Objective 4c. Learn it in [Episode 05: Terraform Input Variables and Types Explained](../ep05_input_variables/) · [Episode 06: Terraform Outputs and Locals Explained](../ep06_outputs_and_locals/).

</details>

### Question 25

An output refers to a sensitive value but isn't marked sensitive. What happens?

- **A.** The value is printed in plain text
- **B.** The output is skipped silently
- **C.** Terraform encrypts the value
- **D.** Terraform reports an error until the output is marked sensitive = true

<details>
<summary>Show answer</summary>

**Answer: D**

Terraform refuses to expose a sensitive value through an unmarked output. Adding `sensitive = true` makes the output show `<sensitive>`.

Objective 4c. Learn it in [Episode 05: Terraform Input Variables and Types Explained](../ep05_input_variables/) · [Episode 06: Terraform Outputs and Locals Explained](../ep06_outputs_and_locals/).

</details>

### Question 26

A shell script needs an output's value without quotes or formatting. Which command fits?

- **A.** terraform show NAME
- **B.** terraform output NAME
- **C.** terraform output -raw NAME
- **D.** terraform state show NAME

<details>
<summary>Show answer</summary>

**Answer: C**

`-raw` prints a string output as plain text, ready for a shell variable. `-json` prints JSON, which is better for complex types.

Objective 4c. Learn it in [Episode 05: Terraform Input Variables and Types Explained](../ep05_input_variables/) · [Episode 06: Terraform Outputs and Locals Explained](../ep06_outputs_and_locals/).

</details>

### Question 27

In an `object` type constraint, how do you make an attribute optional, with a default?

- **A.** name = default(string)
- **B.** name = optional(string, "default")
- **C.** name = string?
- **D.** name = nullable(string)

<details>
<summary>Show answer</summary>

**Answer: B**

`optional(type)` makes an attribute optional, and the second argument sets its default value.

Objective 4d. Learn it in [Episode 05: Terraform Input Variables and Types Explained](../ep05_input_variables/).

</details>

### Question 28

How does `map(string)` differ from an `object` type?

- **A.** Maps can't be used with for_each
- **B.** All values in a map must be the same type; an object's attributes are named and can each have their own type
- **C.** Objects can't be nested
- **D.** A map's keys are fixed in the type

<details>
<summary>Show answer</summary>

**Answer: B**

A map has any keys but one value type. An object has a fixed set of named attributes, each with its own type.

Objective 4d. Learn it in [Episode 05: Terraform Input Variables and Types Explained](../ep05_input_variables/).

</details>

### Question 29

Which expression turns every string in `var.names` into upper case?

- **A.** map(upper, var.names)
- **B.** var.names[*].upper
- **C.** upper(var.names)
- **D.** [for s in var.names : upper(s)]

<details>
<summary>Show answer</summary>

**Answer: D**

A `for` expression transforms each element. `upper()` takes a single string, not a list.

Objective 4e. Learn it in [Episode 09: Terraform Expressions and Functions with terraform console](../ep09_expressions_and_functions/) · [Episode 10: Terraform count vs for_each: Create Many Resources from One Block](../ep10_count_and_for_each/).

</details>

### Question 30

Which function renders a template file, filling in variables?

- **A.** file
- **B.** templatefile
- **C.** jsonencode
- **D.** format

<details>
<summary>Show answer</summary>

**Answer: B**

`templatefile(path, vars)` reads a template and fills in the variables. `file` only reads a file as-is.

Objective 4e. Learn it in [Episode 09: Terraform Expressions and Functions with terraform console](../ep09_expressions_and_functions/) · [Episode 10: Terraform count vs for_each: Create Many Resources from One Block](../ep10_count_and_for_each/).

</details>

### Question 31

How does Terraform usually learn that one resource depends on another?

- **A.** From the file names
- **B.** From references between them, such as using another resource's attribute
- **C.** From the order of the blocks in the file
- **D.** Only from depends_on

<details>
<summary>Show answer</summary>

**Answer: B**

Referencing an attribute creates an implicit dependency, and Terraform builds its dependency graph from those references. Block order doesn't matter.

Objective 4f. Learn it in [Episode 04: Terraform Resources, References and the Dependency Graph](../ep04_resources_and_dependencies/) · [Episode 11: Terraform depends_on and lifecycle: Control Order and Replacement](../ep11_depends_on_and_lifecycle/).

</details>

### Question 32

A resource must be replaced, and you want the new one created before the old one is destroyed to avoid downtime. What do you use?

- **A.** lifecycle { create_before_destroy = true }
- **B.** lifecycle { prevent_destroy = true }
- **C.** lifecycle { ignore_changes = all }
- **D.** depends_on

<details>
<summary>Show answer</summary>

**Answer: A**

`create_before_destroy` reverses the default order of a replacement: create the new object first, then destroy the old one.

Objective 4f. Learn it in [Episode 04: Terraform Resources, References and the Dependency Graph](../ep04_resources_and_dependencies/) · [Episode 11: Terraform depends_on and lifecycle: Control Order and Replacement](../ep11_depends_on_and_lifecycle/).

</details>

### Question 33

Where do you write a rule that rejects invalid values for an input variable?

- **A.** In the provider block
- **B.** In a postcondition
- **C.** In a validation block inside the variable block
- **D.** In a check block

<details>
<summary>Show answer</summary>

**Answer: C**

A `validation` block, with a `condition` and an `error_message`, lives inside the `variable` block and rejects bad input before planning.

Objective 4g. Learn it in [Episode 12: Terraform Custom Conditions: Validation, Preconditions, Postconditions and Checks](../ep12_custom_conditions/).

</details>

### Question 34

Which TWO features can keep a secret out of the state file? (Choose two.)

- **A.** Write-only arguments
- **B.** sensitive = true
- **C.** terraform output -json
- **D.** Storing the secret in terraform.tfvars
- **E.** Ephemeral resources

<details>
<summary>Show answer</summary>

**Answer: A, E**

Ephemeral values are never written to plan or state, and write-only arguments send a value to the provider without storing it. `sensitive` only hides values in CLI output.

Objective 4h. Learn it in [Episode 13: Terraform Sensitive Data: sensitive, State Secrets, Ephemeral Values and Vault](../ep13_sensitive_data/).

</details>

## Part 5: Terraform modules

### Question 35

Which module source uses a specific Git tag?

- **A.** git::https://example.com/vpc.git?ref=v1.2.0
- **B.** vpc:v1.2.0
- **C.** ./modules/vpc?ref=v1.2.0
- **D.** example.com/vpc@v1.2.0

<details>
<summary>Show answer</summary>

**Answer: A**

Git sources select a tag, branch or commit with the `ref` query argument. Pin to a tag, not a moving branch.

Objective 5a. Learn it in [Episode 14: Using Terraform Modules: Sources, Versions and Outputs](../ep14_using_modules/).

</details>

### Question 36

Which TWO statements about the root module are true? (Choose two.)

- **A.** It is the configuration in the directory where you run Terraform commands
- **B.** It must be published to a registry
- **C.** It can contain only one resource
- **D.** It can't have outputs
- **E.** It can call child modules

<details>
<summary>Show answer</summary>

**Answer: A, E**

Every configuration has a root module: the files in the working directory. It can call any number of child modules and define outputs.

Objective 5a. Learn it in [Episode 14: Using Terraform Modules: Sources, Versions and Outputs](../ep14_using_modules/).

</details>

### Question 37

A module's version constraint allows newer releases, but Terraform keeps using the version it downloaded before. Which command fetches the newest allowed version?

- **A.** terraform get -update or terraform init -upgrade
- **B.** terraform fmt
- **C.** terraform state pull
- **D.** terraform validate

<details>
<summary>Show answer</summary>

**Answer: A**

Installed modules are reused until you ask for an update. `terraform init -upgrade` (or `terraform get -update`) checks for newer versions that match the constraint.

Objective 5d. Learn it in [Episode 14: Using Terraform Modules: Sources, Versions and Outputs](../ep14_using_modules/).

</details>

### Question 38

What is the recommended way for a reusable module to declare its provider requirements?

- **A.** Declare required_providers with a minimum version (>=), and let the root module choose the exact version
- **B.** Pin exact provider versions with =
- **C.** Don't declare providers in modules at all
- **D.** Configure provider credentials inside the module

<details>
<summary>Show answer</summary>

**Answer: A**

Modules state the minimum provider version they need. Strict pins in modules cause conflicts when several modules are combined. The root module pins versions and configures providers.

Objective 5b. Learn it in [Episode 15: Writing Your Own Terraform Module: Structure and Variable Scope](../ep15_writing_modules/).

</details>

### Question 39

What is the full address of `aws_vpc.main` inside a module called `network`?

- **A.** aws_vpc.network.main
- **B.** network.aws_vpc.main
- **C.** module.aws_vpc.main
- **D.** module.network.aws_vpc.main

<details>
<summary>Show answer</summary>

**Answer: D**

Resources in modules are addressed as `module.<MODULE_NAME>.<TYPE>.<NAME>`, which you'll see in plans and in `terraform state list`.

Objective 5c. Learn it in [Episode 14: Using Terraform Modules: Sources, Versions and Outputs](../ep14_using_modules/).

</details>

### Question 40

True or false: the root module can reference a resource inside a child module directly, for example `aws_vpc.main.id`.

- **A.** True
- **B.** False

<details>
<summary>Show answer</summary>

**Answer: B**

Child module resources aren't visible to the caller. The child must expose the value as an output.

Objective 5b. Learn it in [Episode 15: Writing Your Own Terraform Module: Structure and Variable Scope](../ep15_writing_modules/).

</details>

## Part 6: Terraform state management

### Question 41

What is the default name of the state file created by the local backend?

- **A.** terraform.state
- **B.** .terraform/state
- **C.** terraform.tfstate
- **D.** state.json

<details>
<summary>Show answer</summary>

**Answer: C**

The local backend writes `terraform.tfstate` in the working directory, unless you set a different `path`.

Objective 6a. Learn it in [Episode 16: Terraform Backends, State Locking and Remote State](../ep16_backends_and_remote_state/).

</details>

### Question 42

You configured a new backend and want to copy your existing state into it. What do you run?

- **A.** terraform apply -refresh-only
- **B.** terraform init -reconfigure
- **C.** terraform state push
- **D.** terraform init -migrate-state

<details>
<summary>Show answer</summary>

**Answer: D**

`-migrate-state` copies existing state to the new backend. `-reconfigure` points at the new backend without copying anything.

Objective 6c. Learn it in [Episode 16: Terraform Backends, State Locking and Remote State](../ep16_backends_and_remote_state/) · [Episode 26: Fix terraform init Errors: Provider Not Found, Lock File and Backend Config](../ep26_init_errors/).

</details>

### Question 43

Which data source reads the root module outputs of another Terraform configuration?

- **A.** terraform_data
- **B.** local_file
- **C.** terraform_remote_state
- **D.** external

<details>
<summary>Show answer</summary>

**Answer: C**

`terraform_remote_state` reads another configuration's state through its backend and exposes that configuration's root module outputs.

Objective 6c. Learn it in [Episode 16: Terraform Backends, State Locking and Remote State](../ep16_backends_and_remote_state/) · [Episode 26: Fix terraform init Errors: Provider Not Found, Lock File and Backend Config](../ep26_init_errors/).

</details>

### Question 44

In a CI pipeline, you want plan to wait for a lock held by another job instead of failing at once. Which option do you add?

- **A.** -refresh=false
- **B.** -lock-timeout=5m
- **C.** -parallelism=1
- **D.** -lock=false

<details>
<summary>Show answer</summary>

**Answer: B**

`-lock-timeout` keeps retrying to acquire the lock for up to the given time. `-lock=false` disables locking, which is unsafe.

Objective 6b. Learn it in [Episode 16: Terraform Backends, State Locking and Remote State](../ep16_backends_and_remote_state/) · [Episode 25: Unlock a Locked Terraform State: Error Acquiring the State Lock](../ep25_unlock_state/).

</details>

### Question 45

You want Terraform to stop managing a resource without destroying the real object. Which block do you use?

- **A.** check
- **B.** removed, with lifecycle { destroy = false }
- **C.** moved
- **D.** import

<details>
<summary>Show answer</summary>

**Answer: B**

A `removed` block with `destroy = false` makes Terraform forget the object through a planned, reviewable change. The real object stays where it is.

Objective 6d. Learn it in [Episode 07: Terraform State Deep Dive: Inspect, Drift and Refresh-Only](../ep07_state/) · [Episode 19: Refactoring Terraform Safely: moved, removed and -replace](../ep19_refactoring/).

</details>

### Question 46

Which TWO of these are remote backends that support state locking? (Choose two.)

- **A.** azurerm
- **B.** A shared spreadsheet
- **C.** An FTP server
- **D.** A Git repository
- **E.** s3

<details>
<summary>Show answer</summary>

**Answer: A, E**

The S3 backend locks with a lock file in the bucket (or a DynamoDB table, now deprecated), and azurerm uses a lease on the state blob. Git, FTP and spreadsheets aren't Terraform backends.

Objective 6c. Learn it in [Episode 16: Terraform Backends, State Locking and Remote State](../ep16_backends_and_remote_state/) · [Episode 26: Fix terraform init Errors: Provider Not Found, Lock File and Backend Config](../ep26_init_errors/).

</details>

## Part 7: Maintain infrastructure with Terraform

### Question 47

Which statement about the older `terraform import` command is true?

- **A.** It only works inside HCP Terraform
- **B.** It must be reviewed in a plan before anything changes
- **C.** It writes the object into state right away, and the resource block must already exist in the configuration
- **D.** It generates the resource configuration automatically

<details>
<summary>Show answer</summary>

**Answer: C**

The `terraform import` command changes state immediately, with no plan to review, and needs the resource block written first. Import blocks are the reviewable alternative.

Objective 7a. Learn it in [Episode 18: Importing Existing Infrastructure into Terraform](../ep18_import/).

</details>

### Question 48

Which two arguments does an `import` block use to identify where the object goes and which existing object it is?

- **A.** to and id
- **B.** from and to
- **C.** address and arn
- **D.** resource and id

<details>
<summary>Show answer</summary>

**Answer: A**

An import block takes `to`, the resource address in your configuration, and `id`, the provider's identifier for the existing object, for example `to = aws_instance.web` and `id = "i-0abc123"`.

Objective 7a. Learn it in [Episode 18: Importing Existing Infrastructure into Terraform](../ep18_import/).

</details>

### Question 49

Which command prints the current state, or a saved plan, in a human-readable form?

- **A.** terraform console
- **B.** terraform show
- **C.** terraform state list
- **D.** terraform output

<details>
<summary>Show answer</summary>

**Answer: B**

`terraform show` displays the whole state in a readable format, or a plan file if you give it one. `-json` gives machine-readable output.

Objective 7b. Learn it in [Episode 07: Terraform State Deep Dive: Inspect, Drift and Refresh-Only](../ep07_state/).

</details>

### Question 50

Which command prints the raw state, including from a remote backend, so you can save a backup?

- **A.** terraform output -json
- **B.** terraform state list
- **C.** terraform show -raw
- **D.** terraform state pull

<details>
<summary>Show answer</summary>

**Answer: D**

`terraform state pull` prints the current state from whatever backend is configured. Redirect it to a file to keep a copy before any state surgery.

Objective 7b. Learn it in [Episode 07: Terraform State Deep Dive: Inspect, Drift and Refresh-Only](../ep07_state/).

</details>

### Question 51

Which `TF_LOG` level produces the most detailed output?

- **A.** TRACE
- **B.** INFO
- **C.** DEBUG
- **D.** ERROR

<details>
<summary>Show answer</summary>

**Answer: A**

From most to least detailed: TRACE, DEBUG, INFO, WARN, ERROR.

Objective 7c. Learn it in [Episode 20: Terraform Test and TF_LOG: Testing and Troubleshooting Your Code](../ep20_testing_and_troubleshooting/).

</details>

## Part 8: HCP Terraform

### Question 52

In a CLI-driven HCP Terraform workspace, where does `terraform plan` run?

- **A.** It doesn't run; only apply is remote
- **B.** In your cloud account's own build service
- **C.** On your laptop, with state uploaded afterwards
- **D.** Remotely, on HCP Terraform's infrastructure, with the output streamed to your terminal

<details>
<summary>Show answer</summary>

**Answer: D**

With remote operations, the CLI uploads the configuration, HCP Terraform runs the plan on its own workers, and the output appears in your terminal.

Objective 8a. Learn it in [Episode 21: HCP Terraform Explained: Remote Runs, terraform login and the cloud Block](../ep21_hcp_terraform_workflow/).

</details>

### Question 53

Which TWO are ways to start runs in HCP Terraform? (Choose two.)

- **A.** SSH-driven: runs start from an SSH session to HCP Terraform
- **B.** Spreadsheet-driven: runs start from a shared sheet
- **C.** Email-driven: runs start from a message to the workspace
- **D.** CLI-driven: runs start from terraform plan and apply on your machine
- **E.** VCS-driven: runs start from commits and pull requests in a connected repository

<details>
<summary>Show answer</summary>

**Answer: D, E**

HCP Terraform supports VCS-driven, CLI-driven and API-driven workflows.

Objective 8a. Learn it in [Episode 21: HCP Terraform Explained: Remote Runs, terraform login and the cloud Block](../ep21_hcp_terraform_workflow/).

</details>

### Question 54

How do HCP Terraform workspaces differ from CLI workspaces?

- **A.** They are identical
- **B.** CLI workspaces have their own permissions per workspace
- **C.** Each HCP Terraform workspace has its own variables, state, run history and permissions
- **D.** HCP Terraform workspaces can't hold state

<details>
<summary>Show answer</summary>

**Answer: C**

CLI workspaces are separate state files sharing one backend and its credentials. HCP Terraform workspaces are full units of management, with their own settings and access.

Objective 8c. Learn it in [Episode 17: Terraform Workspaces: One Configuration, Many States](../ep17_workspaces/) · [Episode 22: HCP Terraform for Teams: Projects, Variable Sets, Run Triggers and Policy](../ep22_hcp_terraform_governance/).

</details>

### Question 55

What is the HCP Terraform private registry for?

- **A.** Storing secrets
- **B.** Sharing approved modules and providers within the organization
- **C.** Hosting the organization's state files
- **D.** Running policy checks

<details>
<summary>Show answer</summary>

**Answer: B**

The private registry publishes internal modules and providers, so teams build from the same reviewed code.

Objective 8b. Learn it in [Episode 22: HCP Terraform for Teams: Projects, Variable Sets, Run Triggers and Policy](../ep22_hcp_terraform_governance/).

</details>

### Question 56

What do HCP Terraform health assessments provide?

- **A.** Drift detection and continuous validation of checks
- **B.** Cost estimates
- **C.** Faster plans
- **D.** Automatic provider upgrades

<details>
<summary>Show answer</summary>

**Answer: A**

Health assessments run in the background to detect drift and to re-evaluate check blocks and conditions, notifying you when something changes.

Objective 8b. Learn it in [Episode 22: HCP Terraform for Teams: Projects, Variable Sets, Run Triggers and Policy](../ep22_hcp_terraform_governance/).

</details>

### Question 57

What do dynamic provider credentials in HCP Terraform do?

- **A.** Store long-lived cloud keys in a variable set
- **B.** Use workload identity (OIDC) to get short-lived cloud credentials for each run
- **C.** Share credentials between organizations
- **D.** Rotate the HCP Terraform API token

<details>
<summary>Show answer</summary>

**Answer: B**

With dynamic credentials, HCP Terraform proves its identity to the cloud through OIDC and receives temporary credentials per run, so no static keys are stored.

Objective 8d. Learn it in [Episode 21: HCP Terraform Explained: Remote Runs, terraform login and the cloud Block](../ep21_hcp_terraform_workflow/) · [Episode 22: HCP Terraform for Teams: Projects, Variable Sets, Run Triggers and Policy](../ep22_hcp_terraform_governance/).

</details>

---

## Answer key

| Question | Answer | Objective |
|---|---|---|
| 1 | A | 1a |
| 2 | D | 1b |
| 3 | A | 1c |
| 4 | D | 1a |
| 5 | A | 1c |
| 6 | D | 2a |
| 7 | A | 2a |
| 8 | D | 2a |
| 9 | B | 2b |
| 10 | A | 2c |
| 11 | A, B | 2d |
| 12 | C | 3a |
| 13 | C | 3b |
| 14 | A | 3b |
| 15 | A | 3c |
| 16 | D | 3d |
| 17 | D | 3d |
| 18 | C | 3e |
| 19 | B | 3e |
| 20 | A | 3f |
| 21 | A, D | 3g |
| 22 | D | 4a |
| 23 | A | 4b |
| 24 | A | 4c |
| 25 | D | 4c |
| 26 | C | 4c |
| 27 | B | 4d |
| 28 | B | 4d |
| 29 | D | 4e |
| 30 | B | 4e |
| 31 | B | 4f |
| 32 | A | 4f |
| 33 | C | 4g |
| 34 | A, E | 4h |
| 35 | A | 5a |
| 36 | A, E | 5a |
| 37 | A | 5d |
| 38 | A | 5b |
| 39 | D | 5c |
| 40 | B | 5b |
| 41 | C | 6a |
| 42 | D | 6c |
| 43 | C | 6c |
| 44 | B | 6b |
| 45 | B | 6d |
| 46 | A, E | 6c |
| 47 | C | 7a |
| 48 | A | 7a |
| 49 | B | 7b |
| 50 | D | 7b |
| 51 | A | 7c |
| 52 | D | 8a |
| 53 | D, E | 8a |
| 54 | C | 8c |
| 55 | B | 8b |
| 56 | A | 8b |
| 57 | B | 8d |

## Score by area

Count your correct answers in each area. An area well below the rest is the one to review first.

| Area | Questions | Your score |
|---|---|---|
| 1. Infrastructure as Code (IaC) with Terraform | 5 | |
| 2. Terraform fundamentals | 6 | |
| 3. Core Terraform workflow | 10 | |
| 4. Terraform configuration | 13 | |
| 5. Terraform modules | 6 | |
| 6. Terraform state management | 6 | |
| 7. Maintain infrastructure with Terraform | 5 | |
| 8. HCP Terraform | 6 | |
| **Total** | **57** | |
