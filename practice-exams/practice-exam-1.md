# Terraform Associate (004) Practice Exam 1

Practice for the **HashiCorp Certified: Terraform Associate (004)** exam, written to match the
[Terraform from Zero](../README.md) course. 57 questions, weighted across the eight exam areas like the real exam.

## How to use it

1. Set a timer for **60 minutes**, the length of the real exam.
2. Answer every question before you open any answer. Note your choice for each one.
3. Check your answers with the [answer key](#answer-key) at the end, then read the explanations under the questions you missed.
4. Every explanation links to the episode that teaches the topic. Rewatch it, and run its demo from this repository.

Questions are single answer unless they say **(Choose two.)**, in which case both answers must be right to score.
The exam tests Terraform 1.12, so nothing here depends on a newer version.
When you're done, try [Practice Exam 2](practice-exam-2.md).

---

## Part 1: Infrastructure as Code (IaC) with Terraform

### Question 1

Which statement best describes infrastructure as code (IaC)?

- **A.** Defining and managing infrastructure with machine-readable configuration files that can be versioned and reviewed
- **B.** Running a provisioning script once and deleting it afterwards
- **C.** Creating resources in a cloud console from saved templates
- **D.** Documenting infrastructure settings in a shared wiki

<details>
<summary>Show answer</summary>

**Answer: A**

IaC means the infrastructure is described in code: files you keep in version control, review in pull requests and apply repeatedly. A wiki only documents, a one-off script isn't managed over time, and console templates are still manual steps.

Objective 1a. Learn it in [Episode 01: What Is Terraform? Infrastructure as Code Explained](../ep01_what_is_terraform/).

</details>

### Question 2

Which TWO are advantages of managing infrastructure as code? (Choose two.)

- **A.** Engineers no longer need to understand the cloud services they use
- **B.** Infrastructure changes can be reviewed in pull requests before they are applied
- **C.** Environments can be created consistently and repeatably
- **D.** Cloud costs are guaranteed to go down
- **E.** Infrastructure can no longer change outside of code

<details>
<summary>Show answer</summary>

**Answer: B, C**

Code gives you repeatable environments and a reviewable history of changes. It doesn't remove the need to understand the services, it doesn't guarantee lower costs, and people can still change things by hand, which is why Terraform detects drift.

Objective 1b. Learn it in [Episode 01: What Is Terraform? Infrastructure as Code Explained](../ep01_what_is_terraform/).

</details>

### Question 3

How does Terraform let one team use the same workflow across several cloud platforms?

- **A.** The Terraform binary contains the API code for every cloud
- **B.** It uses one language and workflow, with a provider plugin for each platform
- **C.** It requires a separate Terraform installation per cloud
- **D.** It converts every configuration into the cloud's own template format

<details>
<summary>Show answer</summary>

**Answer: B**

Terraform core handles the language, planning and state; providers are plugins that talk to each platform's API. The same write, plan, apply workflow works for every provider.

Objective 1c. Learn it in [Episode 01: What Is Terraform? Infrastructure as Code Explained](../ep01_what_is_terraform/).

</details>

### Question 4

Terraform is described as declarative. What does that mean?

- **A.** Every change must be declared in a change ticket first
- **B.** You list the exact API calls to run, in order
- **C.** Terraform only reads infrastructure and never changes it
- **D.** You describe the end state you want, and Terraform works out the actions to reach it

<details>
<summary>Show answer</summary>

**Answer: D**

In a declarative tool you describe what should exist. Terraform compares that with the current state and plans the creates, updates and deletes itself. Listing the calls in order is the imperative approach.

Objective 1a. Learn it in [Episode 01: What Is Terraform? Infrastructure as Code Explained](../ep01_what_is_terraform/).

</details>

### Question 5

True or false: with infrastructure as code, the same configuration can create matching development, staging and production environments.

- **A.** True
- **B.** False

<details>
<summary>Show answer</summary>

**Answer: A**

Reusing one configuration, with different input variables per environment, is one of the main benefits of IaC: the environments stay alike because they come from the same code.

Objective 1b. Learn it in [Episode 01: What Is Terraform? Infrastructure as Code Explained](../ep01_what_is_terraform/).

</details>

## Part 2: Terraform fundamentals

### Question 6

A configuration requires a provider with `version = "~> 3.9"`. Which versions does this allow?

- **A.** Any version from 3.0.0 upward
- **B.** Any 3.9.x release, but not 3.10
- **C.** 3.9.0 or newer, but lower than 4.0.0
- **D.** Only 3.9.0

<details>
<summary>Show answer</summary>

**Answer: C**

The pessimistic operator `~>` allows the rightmost version component to increase. With two components, `~> 3.9` means `>= 3.9, < 4.0`. To stay within 3.9.x you would write `~> 3.9.0`.

Objective 2a. Learn it in [Episode 03: Terraform Providers Explained: Registry, Versions and the Lock File](../ep03_providers/).

</details>

### Question 7

What does the `.terraform.lock.hcl` file record?

- **A.** The values of all input variables
- **B.** The versions of the modules the configuration uses
- **C.** The last known state of every resource
- **D.** The provider versions Terraform selected, with their checksums

<details>
<summary>Show answer</summary>

**Answer: D**

The dependency lock file records the exact provider versions chosen by `terraform init` and their checksums, so every run and every teammate gets the same providers. It doesn't cover modules, and it never holds state or variable values.

Objective 2a. Learn it in [Episode 03: Terraform Providers Explained: Registry, Versions and the Lock File](../ep03_providers/).

</details>

### Question 8

You raised a provider's version constraint so that a newer major version is allowed. The lock file still pins the old version. Which command selects the newest version that matches the new constraint?

- **A.** terraform validate
- **B.** terraform providers
- **C.** terraform apply -refresh-only
- **D.** terraform init -upgrade

<details>
<summary>Show answer</summary>

**Answer: D**

`terraform init` keeps the versions in the lock file. Adding `-upgrade` tells it to pick the newest versions allowed by the constraints and update the lock file.

Objective 2a. Learn it in [Episode 03: Terraform Providers Explained: Registry, Versions and the Lock File](../ep03_providers/).

</details>

### Question 9

Which statement about Terraform providers is true?

- **A.** Providers are plugins that Terraform installs during init and that call the platform's API
- **B.** Providers are compiled into the Terraform binary
- **C.** A configuration can only use one provider
- **D.** Resources can be created without any provider

<details>
<summary>Show answer</summary>

**Answer: A**

Providers are separate plugins. `terraform init` downloads them, and each one knows how to create, read, update and delete its resource types through an API. A configuration can use many providers.

Objective 2b. Learn it in [Episode 03: Terraform Providers Explained: Registry, Versions and the Lock File](../ep03_providers/).

</details>

### Question 10

One configuration must create resources in two AWS regions. What is the standard approach?

- **A.** Create a CLI workspace per region
- **B.** Use two state files in the same directory
- **C.** Add a second aws provider block with an alias, and set provider = aws.<alias> on the resources for that region
- **D.** Write two terraform blocks, one per region

<details>
<summary>Show answer</summary>

**Answer: C**

Multiple configurations of the same provider are made with the `alias` argument. Resources (and modules) then choose the non-default one with the `provider` meta-argument.

Objective 2c. Learn it in [Episode 03: Terraform Providers Explained: Registry, Versions and the Lock File](../ep03_providers/).

</details>

### Question 11

Which TWO are purposes of Terraform state? (Choose two.)

- **A.** Encrypting sensitive values automatically
- **B.** Tracking metadata, such as dependencies, so Terraform can order operations correctly
- **C.** Storing the provider binaries
- **D.** Mapping resources in the configuration to real-world objects
- **E.** Replacing version control for the configuration

<details>
<summary>Show answer</summary>

**Answer: B, D**

State binds each resource address to a real object and keeps metadata, such as dependencies needed to destroy resources in the right order. It also caches attributes for performance. It doesn't store plugins, and it isn't encrypted by default.

Objective 2d. Learn it in [Episode 07: Terraform State Deep Dive: Inspect, Drift and Refresh-Only](../ep07_state/).

</details>

## Part 3: Core Terraform workflow

### Question 12

What is the order of Terraform's core workflow?

- **A.** Write, apply, plan
- **B.** Apply, plan, write
- **C.** Plan, write, apply
- **D.** Write, plan, apply

<details>
<summary>Show answer</summary>

**Answer: D**

You write the configuration, preview the changes with plan, then apply them. Planning before applying is the whole point: you review before anything changes.

Objective 3a. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/).

</details>

### Question 13

Which TWO things does `terraform init` do? (Choose two.)

- **A.** Deletes the existing state
- **B.** Creates the resources in the configuration
- **C.** Installs the providers the configuration needs
- **D.** Reformats the configuration files
- **E.** Initializes the backend where state is stored

<details>
<summary>Show answer</summary>

**Answer: C, E**

`init` prepares the working directory: it configures the backend, installs providers and downloads modules. It never creates infrastructure or changes your files.

Objective 3b. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/).

</details>

### Question 14

True or false: it is safe to run `terraform init` more than once in the same working directory.

- **A.** True
- **B.** False

<details>
<summary>Show answer</summary>

**Answer: A**

`terraform init` is designed to be run again whenever the configuration's providers, modules or backend change. Running it again doesn't delete state or change infrastructure.

Objective 3b. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/).

</details>

### Question 15

What does `terraform validate` check?

- **A.** That the cloud credentials are valid
- **B.** Whether real infrastructure has drifted from the state
- **C.** How much the planned infrastructure will cost
- **D.** That the configuration is syntactically valid and internally consistent, without contacting remote services

<details>
<summary>Show answer</summary>

**Answer: D**

`validate` checks syntax, argument names, types and references. It doesn't call provider APIs or read remote state, so it can't check credentials or drift.

Objective 3c. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/).

</details>

### Question 16

You want to review a plan and then apply exactly that plan, with nothing new added in between. What do you run?

- **A.** terraform plan -refresh-only, then terraform apply
- **B.** terraform validate, then terraform apply
- **C.** terraform plan -out=tfplan, then terraform apply tfplan
- **D.** terraform plan, then terraform apply -auto-approve

<details>
<summary>Show answer</summary>

**Answer: C**

A saved plan file records exactly the reviewed actions. `terraform apply tfplan` carries them out without planning again. A plain `apply` creates a new plan, which might differ from the one you reviewed.

Objective 3d. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/).

</details>

### Question 17

In plan output, which symbol shows that a resource will be destroyed and then created again?

- **A.** -/+
- **B.** <=
- **C.** +
- **D.** ~

<details>
<summary>Show answer</summary>

**Answer: A**

`-/+` means replace: destroy, then create. `+` is create, `~` is update in place, and `<=` is a data source being read.

Objective 3d. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/).

</details>

### Question 18

What happens when you run `terraform apply` without a saved plan file?

- **A.** It fails, because a plan file is required
- **B.** It applies the most recent plan without asking
- **C.** It only refreshes the state
- **D.** It creates a new plan, shows it, and asks for approval before changing anything

<details>
<summary>Show answer</summary>

**Answer: D**

Without a plan file, `apply` plans first and asks you to type `yes`. `-auto-approve` skips that question, which is only sensible in automation or throwaway environments.

Objective 3e. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/) · [Episode 11: Terraform depends_on and lifecycle: Control Order and Replacement](../ep11_depends_on_and_lifecycle/).

</details>

### Question 19

Which TWO commands destroy all the infrastructure a configuration manages? (Choose two.)

- **A.** terraform fmt
- **B.** terraform init -reconfigure
- **C.** terraform apply -destroy
- **D.** terraform state rm
- **E.** terraform destroy

<details>
<summary>Show answer</summary>

**Answer: C, E**

`terraform destroy` is a shortcut for `terraform apply -destroy`. `state rm` only makes Terraform forget a resource; the real object stays.

Objective 3f. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/).

</details>

### Question 20

Your CI pipeline should fail when files aren't formatted, without changing any files. Which command fits?

- **A.** terraform fmt -recursive
- **B.** terraform fmt -check
- **C.** terraform validate
- **D.** terraform fmt

<details>
<summary>Show answer</summary>

**Answer: B**

`-check` only reports. It exits with a non-zero code when files need formatting, which fails the build. Plain `fmt` rewrites the files.

Objective 3g. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/).

</details>

### Question 21

By default, which files does `terraform fmt` process?

- **A.** Only .tfvars files
- **B.** Only files inside modules
- **C.** Configuration files in the current directory only; subdirectories need -recursive
- **D.** All configuration files in every subdirectory

<details>
<summary>Show answer</summary>

**Answer: C**

`terraform fmt` scans the current directory. Add `-recursive` to include subdirectories, such as local modules.

Objective 3g. Learn it in [Episode 02: Install Terraform and Master the Core Workflow](../ep02_install_and_workflow/).

</details>

## Part 4: Terraform configuration

### Question 22

What is the difference between a `resource` block and a `data` block?

- **A.** A data block creates infrastructure faster
- **B.** There is no difference; they are aliases
- **C.** A resource block can only read information
- **D.** A data block reads information about something that exists; Terraform doesn't create or manage it

<details>
<summary>Show answer</summary>

**Answer: D**

Resources are created, updated and destroyed by Terraform. Data sources only read: another team's network, an image ID, a file. Terraform never changes the object behind a data source.

Objective 4a. Learn it in [Episode 04: Terraform Resources, References and the Dependency Graph](../ep04_resources_and_dependencies/) · [Episode 08: Terraform Data Sources Explained](../ep08_data_sources/).

</details>

### Question 23

`aws_instance.web` uses `count = 3`. How do you reference the ID of the second instance?

- **A.** aws_instance.web[2].id
- **B.** aws_instance.web[1].id
- **C.** aws_instance.web.1.id
- **D.** aws_instance.web.id[1]

<details>
<summary>Show answer</summary>

**Answer: B**

Count instances are numbered from zero, so the second one is index 1: `aws_instance.web[1].id`.

Objective 4b. Learn it in [Episode 04: Terraform Resources, References and the Dependency Graph](../ep04_resources_and_dependencies/) · [Episode 10: Terraform count vs for_each: Create Many Resources from One Block](../ep10_count_and_for_each/).

</details>

### Question 24

`aws_instance.web` uses `for_each` over a map whose keys are `"api"` and `"worker"`. How do you reference the ID of the `api` instance?

- **A.** aws_instance.web[0].id
- **B.** aws_instance.api.id
- **C.** aws_instance.web["api"].id
- **D.** aws_instance.web.api.id

<details>
<summary>Show answer</summary>

**Answer: C**

for_each instances are addressed by key, in square brackets: `aws_instance.web["api"]`.

Objective 4b. Learn it in [Episode 04: Terraform Resources, References and the Dependency Graph](../ep04_resources_and_dependencies/) · [Episode 10: Terraform count vs for_each: Create Many Resources from One Block](../ep10_count_and_for_each/).

</details>

### Question 25

The same variable is set in `terraform.tfvars`, in a `*.auto.tfvars` file, in a `TF_VAR_` environment variable and with `-var` on the command line. Which value does Terraform use?

- **A.** The TF_VAR_ environment variable
- **B.** The -var value on the command line
- **C.** The value in terraform.tfvars
- **D.** The value in the *.auto.tfvars file

<details>
<summary>Show answer</summary>

**Answer: B**

Later sources win. The order is: environment variables, then terraform.tfvars, then *.auto.tfvars files, then -var and -var-file on the command line, which have the highest precedence.

Objective 4c. Learn it in [Episode 05: Terraform Input Variables and Types Explained](../ep05_input_variables/) · [Episode 06: Terraform Outputs and Locals Explained](../ep06_outputs_and_locals/).

</details>

### Question 26

Which environment variable sets the input variable `region`?

- **A.** VAR_region
- **B.** TF_region
- **C.** TF_VAR_region
- **D.** TERRAFORM_REGION

<details>
<summary>Show answer</summary>

**Answer: C**

Terraform reads environment variables named `TF_VAR_` followed by the variable name.

Objective 4c. Learn it in [Episode 05: Terraform Input Variables and Types Explained](../ep05_input_variables/) · [Episode 06: Terraform Outputs and Locals Explained](../ep06_outputs_and_locals/).

</details>

### Question 27

How do local values (`locals`) differ from input variables?

- **A.** Locals are named expressions inside a module and can't be set from outside it
- **B.** Locals are stored in the state file and variables are not
- **C.** Locals can only hold strings
- **D.** Locals can be set from the command line

<details>
<summary>Show answer</summary>

**Answer: A**

Variables are a module's inputs. Locals give a name to an expression used inside the module, to avoid repeating it. They can hold any type.

Objective 4c. Learn it in [Episode 05: Terraform Input Variables and Types Explained](../ep05_input_variables/) · [Episode 06: Terraform Outputs and Locals Explained](../ep06_outputs_and_locals/).

</details>

### Question 28

Which type constraint describes a list of objects that each have a string `name` and a number `port`?

- **A.** map(object({ name = string }))
- **B.** list(object({ name = string, port = number }))
- **C.** list(map(string))
- **D.** set(string)

<details>
<summary>Show answer</summary>

**Answer: B**

`object({...})` describes named attributes with their own types, and `list(...)` wraps it. A `map(string)` would force every value to be a string.

Objective 4d. Learn it in [Episode 05: Terraform Input Variables and Types Explained](../ep05_input_variables/).

</details>

### Question 29

What is the difference between a list and a set?

- **A.** A list can only hold strings
- **B.** A set is unordered and holds only unique values; a list is ordered and can repeat values
- **C.** There is no difference in Terraform
- **D.** A set keeps its elements in the order they were added

<details>
<summary>Show answer</summary>

**Answer: B**

Lists are ordered and indexed by position. Sets have no order and no duplicates, which is why `toset()` is common with `for_each`.

Objective 4d. Learn it in [Episode 05: Terraform Input Variables and Types Explained](../ep05_input_variables/).

</details>

### Question 30

Which expression returns 3 when `var.env` is `"prod"` and 1 otherwise?

- **A.** var.env ? 3 : 1
- **B.** if var.env == "prod" then 3 else 1
- **C.** var.env == "prod" ? 3 : 1
- **D.** lookup(var.env, "prod", 3)

<details>
<summary>Show answer</summary>

**Answer: C**

Terraform's conditional expression is `condition ? true_value : false_value`. There is no if/then/else syntax in expressions.

Objective 4e. Learn it in [Episode 09: Terraform Expressions and Functions with terraform console](../ep09_expressions_and_functions/) · [Episode 10: Terraform count vs for_each: Create Many Resources from One Block](../ep10_count_and_for_each/).

</details>

### Question 31

Which built-in function combines several maps into one?

- **A.** concat
- **B.** join
- **C.** merge
- **D.** lookup

<details>
<summary>Show answer</summary>

**Answer: C**

`merge` combines maps (later keys win). `concat` combines lists, `join` makes a string from a list, and `lookup` reads one key from a map.

Objective 4e. Learn it in [Episode 09: Terraform Expressions and Functions with terraform console](../ep09_expressions_and_functions/) · [Episode 10: Terraform count vs for_each: Create Many Resources from One Block](../ep10_count_and_for_each/).

</details>

### Question 32

When should you use the `depends_on` meta-argument?

- **A.** On every resource, to make the order explicit
- **B.** To make two resources be created in parallel
- **C.** When a resource depends on another one in a way Terraform can't see through references
- **D.** To reference an attribute of another resource

<details>
<summary>Show answer</summary>

**Answer: C**

References already create dependencies automatically. `depends_on` is for hidden dependencies, for example an application that needs a permission to exist first without referencing it.

Objective 4f. Learn it in [Episode 04: Terraform Resources, References and the Dependency Graph](../ep04_resources_and_dependencies/) · [Episode 11: Terraform depends_on and lifecycle: Control Order and Replacement](../ep11_depends_on_and_lifecycle/).

</details>

### Question 33

Which custom condition reports a failed assertion as a warning instead of stopping the run?

- **A.** A precondition
- **B.** A variable validation block
- **C.** A check block
- **D.** A postcondition

<details>
<summary>Show answer</summary>

**Answer: C**

Validation, preconditions and postconditions stop the operation when they fail. Assertions in a `check` block only produce warnings, so they report problems without blocking.

Objective 4g. Learn it in [Episode 12: Terraform Custom Conditions: Validation, Preconditions, Postconditions and Checks](../ep12_custom_conditions/).

</details>

### Question 34

Which TWO statements about `sensitive = true` are true? (Choose two.)

- **A.** The value is still stored in the state file in plain text
- **B.** It prevents the value from being used by other resources
- **C.** It keeps the value out of saved plan files
- **D.** It encrypts the state file
- **E.** It hides the value in plan and apply output

<details>
<summary>Show answer</summary>

**Answer: A, E**

`sensitive` is a display setting: it redacts the value in CLI output. The real value is still written to state and plan files, so state itself must be protected.

Objective 4h. Learn it in [Episode 13: Terraform Sensitive Data: sensitive, State Secrets, Ephemeral Values and Vault](../ep13_sensitive_data/).

</details>

## Part 5: Terraform modules

### Question 35

Which module source refers to a module in the public Terraform Registry?

- **A.** git::https://example.com/vpc.git
- **B.** terraform-aws-modules/vpc/aws
- **C.** s3::https://bucket.s3.amazonaws.com/vpc.zip
- **D.** ./modules/vpc

<details>
<summary>Show answer</summary>

**Answer: B**

Registry modules use the `<NAMESPACE>/<NAME>/<PROVIDER>` format. The others are a local path, a Git repository and an S3 bucket.

Objective 5a. Learn it in [Episode 14: Using Terraform Modules: Sources, Versions and Outputs](../ep14_using_modules/).

</details>

### Question 36

Where do you pin the version of a module from the Terraform Registry?

- **A.** With the version argument in the module block
- **B.** In the module's source path
- **C.** In the dependency lock file
- **D.** In required_providers

<details>
<summary>Show answer</summary>

**Answer: A**

Registry modules take a `version` argument in the `module` block. The lock file only covers providers.

Objective 5d. Learn it in [Episode 14: Using Terraform Modules: Sources, Versions and Outputs](../ep14_using_modules/).

</details>

### Question 37

True or false: the dependency lock file records the versions of the modules a configuration uses.

- **A.** True
- **B.** False

<details>
<summary>Show answer</summary>

**Answer: B**

`.terraform.lock.hcl` only tracks providers. Pin modules with the `version` argument (registry) or a `ref` (Git).

Objective 5d. Learn it in [Episode 14: Using Terraform Modules: Sources, Versions and Outputs](../ep14_using_modules/).

</details>

### Question 38

The root module needs the ID of a resource created inside a child module. How should it get it?

- **A.** The child module exposes it as an output, and the root references module.<NAME>.<OUTPUT>
- **B.** Read the child module's state file
- **C.** Pass the root's variables into the resource
- **D.** Reference the resource directly, such as aws_vpc.main.id

<details>
<summary>Show answer</summary>

**Answer: A**

A module's resources are private. The only way out is an `output` in the child, which the caller reads as `module.<NAME>.<OUTPUT>`.

Objective 5b. Learn it in [Episode 15: Writing Your Own Terraform Module: Structure and Variable Scope](../ep15_writing_modules/).

</details>

### Question 39

Can a child module read the root module's input variables directly?

- **A.** Only if both modules are in the same directory
- **B.** Yes, all variables are global
- **C.** Only if they are marked sensitive
- **D.** No; values must be passed in as the child module's input variables

<details>
<summary>Show answer</summary>

**Answer: D**

Each module has its own scope. The caller passes values in as arguments of the `module` block, which become the child's input variables.

Objective 5b. Learn it in [Episode 15: Writing Your Own Terraform Module: Structure and Variable Scope](../ep15_writing_modules/).

</details>

### Question 40

You added a new `module` block that uses a registry module. What must you run before plan?

- **A.** terraform validate
- **B.** terraform refresh
- **C.** terraform fmt
- **D.** terraform init (or terraform get)

<details>
<summary>Show answer</summary>

**Answer: D**

New or changed modules must be installed into `.terraform/modules`. `terraform init` does that, and `terraform get` downloads modules only.

Objective 5c. Learn it in [Episode 14: Using Terraform Modules: Sources, Versions and Outputs](../ep14_using_modules/).

</details>

## Part 6: Terraform state management

### Question 41

Which backend does Terraform use when no backend is configured?

- **A.** The local backend, storing state in terraform.tfstate
- **B.** The s3 backend
- **C.** HCP Terraform
- **D.** No backend; state is kept in memory

<details>
<summary>Show answer</summary>

**Answer: A**

Without a backend block, Terraform uses the local backend and writes `terraform.tfstate` in the working directory.

Objective 6a. Learn it in [Episode 16: Terraform Backends, State Locking and Remote State](../ep16_backends_and_remote_state/).

</details>

### Question 42

What does state locking protect against?

- **A.** Two operations writing the same state at the same time
- **B.** Deleting the state file
- **C.** Reading state without permission
- **D.** Changes made outside Terraform

<details>
<summary>Show answer</summary>

**Answer: A**

When a backend supports locking, Terraform takes a lock for every operation that could write state, so concurrent runs can't overwrite each other.

Objective 6b. Learn it in [Episode 16: Terraform Backends, State Locking and Remote State](../ep16_backends_and_remote_state/) · [Episode 25: Unlock a Locked Terraform State: Error Acquiring the State Lock](../ep25_unlock_state/).

</details>

### Question 43

A CI job was killed during apply and left a lock on remote state. You confirmed no run is still active. What should you do?

- **A.** Run terraform force-unlock with the lock ID from the error
- **B.** Run every command with -lock=false from now on
- **C.** Run terraform init -reconfigure
- **D.** Delete the state file

<details>
<summary>Show answer</summary>

**Answer: A**

`terraform force-unlock LOCK_ID` releases a stale lock. Only use it when you're sure nothing is running. `-lock=false` turns off the protection instead of fixing the problem.

Objective 6b. Learn it in [Episode 16: Terraform Backends, State Locking and Remote State](../ep16_backends_and_remote_state/) · [Episode 25: Unlock a Locked Terraform State: Error Acquiring the State Lock](../ep25_unlock_state/).

</details>

### Question 44

Why can't a backend block use input variables?

- **A.** Variables are only allowed in modules
- **B.** The backend is configured during init, before variables are evaluated; use partial configuration with -backend-config instead
- **C.** Backend blocks are deprecated
- **D.** Backends only accept numbers

<details>
<summary>Show answer</summary>

**Answer: B**

Terraform needs the backend before it can evaluate anything else. Leave the varying settings out of the block and pass them with `terraform init -backend-config=...`.

Objective 6c. Learn it in [Episode 16: Terraform Backends, State Locking and Remote State](../ep16_backends_and_remote_state/) · [Episode 26: Fix terraform init Errors: Provider Not Found, Lock File and Backend Config](../ep26_init_errors/).

</details>

### Question 45

You rename a resource in the configuration and want Terraform to treat it as the same object instead of destroying and recreating it. What do you add?

- **A.** depends_on
- **B.** lifecycle { prevent_destroy = true }
- **C.** A removed block
- **D.** A moved block

<details>
<summary>Show answer</summary>

**Answer: D**

A `moved` block with `from` (old address) and `to` (new address) tells Terraform the object was renamed, so the plan shows a move instead of a replacement.

Objective 6d. Learn it in [Episode 07: Terraform State Deep Dive: Inspect, Drift and Refresh-Only](../ep07_state/) · [Episode 19: Refactoring Terraform Safely: moved, removed and -replace](../ep19_refactoring/).

</details>

### Question 46

Someone changed a resource outside Terraform. You want to update the state to match reality without changing any infrastructure. What do you run?

- **A.** terraform validate
- **B.** terraform destroy
- **C.** terraform apply -refresh-only
- **D.** terraform apply -replace

<details>
<summary>Show answer</summary>

**Answer: C**

Refresh-only mode updates state (and outputs) to match the real objects and changes nothing else. Run `terraform plan -refresh-only` first to review the differences.

Objective 6d. Learn it in [Episode 07: Terraform State Deep Dive: Inspect, Drift and Refresh-Only](../ep07_state/) · [Episode 19: Refactoring Terraform Safely: moved, removed and -replace](../ep19_refactoring/).

</details>

## Part 7: Maintain infrastructure with Terraform

### Question 47

Which TWO statements about the `import` block are true? (Choose two.)

- **A.** The import is planned and can be reviewed before it is applied
- **B.** terraform plan -generate-config-out can write resource code for the imported object
- **C.** It requires running the terraform import command as well
- **D.** It only works with HCP Terraform
- **E.** It changes the state as soon as the block is saved

<details>
<summary>Show answer</summary>

**Answer: A, B**

Import blocks are part of the normal plan and apply workflow, so imports are reviewed like any change. With `-generate-config-out`, the plan also writes starting configuration for the imported resources.

Objective 7a. Learn it in [Episode 18: Importing Existing Infrastructure into Terraform](../ep18_import/).

</details>

### Question 48

Which command lists every resource address tracked in the state?

- **A.** terraform state list
- **B.** terraform show -list
- **C.** terraform output
- **D.** terraform providers

<details>
<summary>Show answer</summary>

**Answer: A**

`terraform state list` prints one resource address per line. `terraform state show ADDRESS` shows one resource's attributes.

Objective 7b. Learn it in [Episode 07: Terraform State Deep Dive: Inspect, Drift and Refresh-Only](../ep07_state/).

</details>

### Question 49

Which command shows all the attributes of one resource, as recorded in the state?

- **A.** terraform console <ADDRESS>
- **B.** terraform output <ADDRESS>
- **C.** terraform state show <ADDRESS>
- **D.** terraform plan -target=<ADDRESS>

<details>
<summary>Show answer</summary>

**Answer: C**

`state show` prints a single resource's recorded attributes in a readable format.

Objective 7b. Learn it in [Episode 07: Terraform State Deep Dive: Inspect, Drift and Refresh-Only](../ep07_state/).

</details>

### Question 50

Which environment variable enables detailed Terraform logs?

- **A.** TF_DEBUG
- **B.** TF_VERBOSE
- **C.** TF_LOG
- **D.** TF_TRACE

<details>
<summary>Show answer</summary>

**Answer: C**

Set `TF_LOG` to a level such as `TRACE`, `DEBUG`, `INFO`, `WARN` or `ERROR`. Add `TF_LOG_PATH` to write the log to a file.

Objective 7c. Learn it in [Episode 20: Terraform Test and TF_LOG: Testing and Troubleshooting Your Code](../ep20_testing_and_troubleshooting/).

</details>

### Question 51

True or false: `TF_LOG_CORE` and `TF_LOG_PROVIDER` let you set different log levels for Terraform core and for providers.

- **A.** True
- **B.** False

<details>
<summary>Show answer</summary>

**Answer: A**

Besides `TF_LOG`, you can set `TF_LOG_CORE` and `TF_LOG_PROVIDER` separately, for example to see detailed provider logs without the core noise.

Objective 7c. Learn it in [Episode 20: Terraform Test and TF_LOG: Testing and Troubleshooting Your Code](../ep20_testing_and_troubleshooting/).

</details>

## Part 8: HCP Terraform

### Question 52

What does the `cloud` block in a terraform block do?

- **A.** Encrypts the local state
- **B.** Connects the working directory to HCP Terraform workspaces for state and remote runs
- **C.** Installs cloud provider plugins
- **D.** Configures which cloud provider to use

<details>
<summary>Show answer</summary>

**Answer: B**

The `cloud` block names the HCP Terraform organization and workspaces. State then lives in HCP Terraform, and CLI plans and applies run remotely.

Objective 8a. Learn it in [Episode 21: HCP Terraform Explained: Remote Runs, terraform login and the cloud Block](../ep21_hcp_terraform_workflow/).

</details>

### Question 53

How do you authenticate the Terraform CLI to HCP Terraform on your own machine?

- **A.** terraform init -login
- **B.** terraform auth
- **C.** Set TF_CLOUD=1
- **D.** terraform login

<details>
<summary>Show answer</summary>

**Answer: D**

`terraform login` opens a browser to create an API token and saves it locally. In CI, the token is provided through an environment variable instead.

Objective 8a. Learn it in [Episode 21: HCP Terraform Explained: Remote Runs, terraform login and the cloud Block](../ep21_hcp_terraform_workflow/).

</details>

### Question 54

Which HCP Terraform feature shares the same variables, such as credentials, across many workspaces?

- **A.** Projects
- **B.** Health assessments
- **C.** Run triggers
- **D.** Variable sets

<details>
<summary>Show answer</summary>

**Answer: D**

A variable set is defined once and applied to selected workspaces or projects, or to the whole organization.

Objective 8b. Learn it in [Episode 22: HCP Terraform for Teams: Projects, Variable Sets, Run Triggers and Policy](../ep22_hcp_terraform_governance/).

</details>

### Question 55

Which HCP Terraform feature groups related workspaces so you can give a team access to all of them at once?

- **A.** Run triggers
- **B.** Projects
- **C.** Variable sets
- **D.** Policy sets

<details>
<summary>Show answer</summary>

**Answer: B**

Projects organize workspaces, and team permissions can be granted at the project level.

Objective 8c. Learn it in [Episode 17: Terraform Workspaces: One Configuration, Many States](../ep17_workspaces/) · [Episode 22: HCP Terraform for Teams: Projects, Variable Sets, Run Triggers and Policy](../ep22_hcp_terraform_governance/).

</details>

### Question 56

Which HCP Terraform feature starts a run in one workspace automatically after another workspace applies successfully?

- **A.** Sentinel
- **B.** Explorer
- **C.** Run triggers
- **D.** Variable sets

<details>
<summary>Show answer</summary>

**Answer: C**

Run triggers connect workspaces, for example so an app workspace re-plans after the network workspace it depends on changes.

Objective 8b. Learn it in [Episode 22: HCP Terraform for Teams: Projects, Variable Sets, Run Triggers and Policy](../ep22_hcp_terraform_governance/).

</details>

### Question 57

Which TWO policy-as-code frameworks can HCP Terraform enforce? (Choose two.)

- **A.** tflint
- **B.** Trivy
- **C.** Open Policy Agent (OPA)
- **D.** Sentinel
- **E.** Checkov

<details>
<summary>Show answer</summary>

**Answer: C, D**

HCP Terraform policy sets run Sentinel or OPA policies between plan and apply. Checkov, tflint and Trivy are useful tools, but they run in your own pipeline, not as HCP Terraform policies.

Objective 8d. Learn it in [Episode 21: HCP Terraform Explained: Remote Runs, terraform login and the cloud Block](../ep21_hcp_terraform_workflow/) · [Episode 22: HCP Terraform for Teams: Projects, Variable Sets, Run Triggers and Policy](../ep22_hcp_terraform_governance/).

</details>

---

## Answer key

| Question | Answer | Objective |
|---|---|---|
| 1 | A | 1a |
| 2 | B, C | 1b |
| 3 | B | 1c |
| 4 | D | 1a |
| 5 | A | 1b |
| 6 | C | 2a |
| 7 | D | 2a |
| 8 | D | 2a |
| 9 | A | 2b |
| 10 | C | 2c |
| 11 | B, D | 2d |
| 12 | D | 3a |
| 13 | C, E | 3b |
| 14 | A | 3b |
| 15 | D | 3c |
| 16 | C | 3d |
| 17 | A | 3d |
| 18 | D | 3e |
| 19 | C, E | 3f |
| 20 | B | 3g |
| 21 | C | 3g |
| 22 | D | 4a |
| 23 | B | 4b |
| 24 | C | 4b |
| 25 | B | 4c |
| 26 | C | 4c |
| 27 | A | 4c |
| 28 | B | 4d |
| 29 | B | 4d |
| 30 | C | 4e |
| 31 | C | 4e |
| 32 | C | 4f |
| 33 | C | 4g |
| 34 | A, E | 4h |
| 35 | B | 5a |
| 36 | A | 5d |
| 37 | B | 5d |
| 38 | A | 5b |
| 39 | D | 5b |
| 40 | D | 5c |
| 41 | A | 6a |
| 42 | A | 6b |
| 43 | A | 6b |
| 44 | B | 6c |
| 45 | D | 6d |
| 46 | C | 6d |
| 47 | A, B | 7a |
| 48 | A | 7b |
| 49 | C | 7b |
| 50 | C | 7c |
| 51 | A | 7c |
| 52 | B | 8a |
| 53 | D | 8a |
| 54 | D | 8b |
| 55 | B | 8c |
| 56 | C | 8b |
| 57 | C, D | 8d |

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
