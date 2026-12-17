# Terraform interview questions

[Back to technology index](README.md)

Audited question groups: 98. Difficulty: Beginner, Intermediate, Advanced; Practical is a hands-on format and is mapped to Intermediate unless explicitly advanced. Related variants are consolidated into one numbered study entry. Category-level sources are not individual attributions.

## State and backends

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 1 | How do you detect Terraform drift? Explain automated drift checks and preventive controls against console changes. Explain the plan output after a colleague changes an instance in the console. | Intermediate | Category-level (see below); [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md); [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md); [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md) |
| 2 | How do you configure a remote backend? | Intermediate | Category-level (see below); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| 3 | How does Terraform state locking work? Discuss concurrent engineers and drift prevention. | Intermediate | Category-level (see below); [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| 4 | How do you recover a corrupted remote state file? Include deleted remote state and preventive controls. | Advanced | Category-level (see below); [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 5 | How do you import manually created EC2 instances? Include manually created AWS or GCP resources and the import command. | Intermediate | Category-level (see below); [Altimetrik/SRE.md](../Altimetrik/SRE.md); [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md); [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md); [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md) |
| 6 | What is a Terraform state file? Explain how you manage state securely. Explain state purpose and where your organization stores it. | Beginner | [Belcan/DevOps_Engineer.md](../Belcan/DevOps_Engineer.md); [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md); [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md); [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md) |
| 7 | Why might Terraform state not appear in the configured Azure Storage backend? | Advanced | [CTS/DevOps_Engineer_1.md](../CTS/DevOps_Engineer_1.md) |
| 8 | How do you safely force-unlock a stale Terraform state lock? | Intermediate | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| 9 | Compare Terraform import and data sources. | Intermediate | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| 10 | How do you migrate local Terraform state to an S3 backend, including locking? Include recovery if the migrated state is lost. | Intermediate | [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md) |
| 11 | How do you protect secrets in Terraform configuration, plans and state? | Advanced | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 12 | How do you secure Terraform state and isolate environments? | Advanced | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 13 | How do you reconstruct deleted Terraform state when no remote backend or backup exists? | Advanced | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md); [F5/Associate_Consultant.md](../F5/Associate_Consultant.md) |
| 14 | What happens if an instance is manually deleted when local and remote Terraform state copies exist, and how do you reconcile safely? | Advanced | [Intact_Green_Services/DevOps_Engineer.md](../Intact_Green_Services/DevOps_Engineer.md) |
| 15 | How do you configure S3 lifecycle retention for Terraform state versions without expiring active state? | Advanced | [LTIMindtree/DevOps_Engineer_4.md](../LTIMindtree/DevOps_Engineer_4.md) |
| 16 | How do you reconcile existing Azure resources with Terraform using state removal, import and plan? | Intermediate | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| 17 | How do you restructure a growing Terraform codebase to improve maintainability and performance? How do you refactor a Terraform monorepo with hundreds of state files into modules without downtime? | Advanced | [Persistent_Systems/DevOps_Engineer_2.md](../Persistent_Systems/DevOps_Engineer_2.md); [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 18 | How do you use terraform state mv to refactor resource addresses without recreating infrastructure? | Intermediate | [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md) |
| 19 | What happens to Terraform state when resource creation or provisioning fails partway through an apply? | Advanced | [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md) |
| 20 | Explain Terraform core, providers and backend architecture. | Intermediate | [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md) |
| 21 | How do you enable native S3 backend state locking using use_lockfile? | Intermediate | [Wipro/DevOps_Engineer_4.md](../Wipro/DevOps_Engineer_4.md) |

## Modules and expressions

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 22 | What is the difference between locals and variables? | Beginner | Category-level (see below); [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md) |
| 23 | Explain Terraform modules and their folder structure. Describe VPC and EKS Terraform file structure. Explain how to create and reference a module. | Intermediate | Category-level (see below); [CMT/SRE.md](../CMT/SRE.md); [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md); [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md); [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 24 | Explain Terraform dependency graph building. | Advanced | Category-level (see below); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md); [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 25 | How do you organize shared Terraform modules and separate dev, QA and production environments? | Advanced | [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md); [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| 26 | Compare count and for_each with examples. | Intermediate | [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md) |
| 27 | How do you use locals and cidrsubnet to divide a /16 network into /21 subnets? | Intermediate | [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md) |
| 28 | Write a reusable Terraform module to provision an EKS cluster. | Intermediate | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md); [ITC_Infotech/DevOps_Engineer.md](../ITC_Infotech/DevOps_Engineer.md) |
| 29 | What happens when the middle element of a list used with count is removed, and how can for_each prevent unwanted replacement? | Advanced | [LTIMindtree/DevOps_Engineer_1.md](../LTIMindtree/DevOps_Engineer_1.md) |
| 30 | How do you provision multiple EC2 instances with different AMIs, types, tags and volumes using a map and for_each? | Intermediate | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| 31 | Compare Terraform list and string types. | Beginner | [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md) |
| 32 | Compare Terraform list and tuple types. | Intermediate | [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md) |
| 33 | How does the external data source execute an external program and return data to Terraform? | Intermediate | [Optum/DevOps_Engineer.md](../Optum/DevOps_Engineer.md) |
| 34 | How do you verify that a particular AMI exists in an AWS account using Terraform? | Intermediate | [Optum/DevOps_Engineer.md](../Optum/DevOps_Engineer.md) |
| 35 | How do you use dynamic blocks in an Azure resource configuration? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 36 | How do you pass a subnet ID output from a VNet module to a VM module? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 37 | How do you define and use a map of objects? | Intermediate | [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md) |
| 38 | How do you upgrade a versioned Terraform module safely? | Intermediate | [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md) |
| 39 | How do circular dependencies arise in Terraform dependency graphs and how do you resolve them? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| 40 | How do you isolate resource ownership when multiple Terraform teams deploy into one AWS account? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| 41 | How do you evaluate a module change that proposes resource replacement and determine whether an in-place update is possible? | Advanced | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |

## Provisioning exercises

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 42 | How do you provision EC2 instances in multiple regions? Write a multi-region EC2 Terraform configuration. | Intermediate | Category-level (see below); [Accenture/DevOps_Engineer.md](../Accenture/DevOps_Engineer.md) |
| 43 | Write Terraform code to create a VPC, subnet, EC2 and S3 bucket. Variant: create a VPC and attach a public or private subnet. | Intermediate | Category-level (see below); [Altimetrik/SRE.md](../Altimetrik/SRE.md); [Amazon/DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md) |
| 44 | How do you remove resources from Terraform management without destroying them? How do you retain a provisioned resource when removing its configuration from Terraform? | Advanced | Category-level (see below); [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md) |
| 45 | Provision an Azure VNet, tiered subnets, NICs, VMs, Bastion and load balancer using Terraform. Include VM authentication, public IPs where required, and correct NIC-to-subnet associations. | Intermediate | [Alphadyne/DevOps_Engineer_2.md](../Alphadyne/DevOps_Engineer_2.md) |
| 46 | Compare Terraform providers and provisioners. | Beginner | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md) |
| 47 | Write Terraform code for an EC2 instance with SSH access restricted to an approved CIDR. | Intermediate | [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md) |
| 48 | Explain local-exec, remote-exec and file provisioners and when to avoid them. | Intermediate | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md); [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md) |
| 49 | Write Terraform configuration for EC2 with an attached EBS volume. | Intermediate | [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md) |
| 50 | Compare EC2 user data and Terraform remote-exec provisioners. | Intermediate | [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md) |
| 51 | How do you onboard a large manually provisioned production infrastructure into Terraform without unintended changes? | Advanced | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| 52 | Write Terraform configuration to deploy an AWS Lambda function. | Intermediate | [LTIMindtree/DevOps_Engineer_3.md](../LTIMindtree/DevOps_Engineer_3.md) |
| 53 | How do you generate Terraform configuration for existing Azure resources? | Intermediate | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| 54 | How do you provision infrastructure for ML model deployment using Terraform? | Advanced | [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md) |
| 55 | Write Terraform configuration for an S3 lifecycle rule that expires objects after seven days; explain why this does not delete the bucket itself. | Intermediate | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 56 | Can the same Terraform configuration provision resources across different cloud providers? | Intermediate | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 57 | How do you add a second EC2 instance without replacing the first? | Intermediate | [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md) |
| 58 | Write Terraform configuration for an EventBridge rule and target. | Intermediate | [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md) |
| 59 | Write Terraform configuration to create multiple S3 buckets. | Intermediate | [Others/DevOps_Engineer_8.md](../Others/DevOps_Engineer_8.md) |
| 60 | Write Terraform configuration for EC2 with a custom security group and user data. | Intermediate | [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md) |
| 61 | How do you diagnose Terraform provisioning errors and distinguish validation failures from provider or API failures? | Intermediate | [Rapidsoft/DevOps_Engineer.md](../Rapidsoft/DevOps_Engineer.md) |
| 62 | How do you provision CPU-triggered EC2 scaling and configure new instances to retrieve an image from S3? | Intermediate | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| 63 | Write Terraform configuration to provision 50 EC2 instances with configurable region and instance type. | Intermediate | [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md) |

## Workflow and governance

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 64 | What happens when you execute `terraform init`? | Beginner | Category-level (see below); [Accenture/DevOps_Engineer.md](../Accenture/DevOps_Engineer.md); [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md) |
| 65 | What is the difference between data and resource blocks? | Intermediate | Category-level (see below) |
| 66 | What are Terraform workspaces? | Intermediate | Category-level (see below); [Accion_Labs/SRE.md](../Accion_Labs/SRE.md) |
| 67 | How do you minimize downtime during Terraform resource replacement? | Advanced | Category-level (see below) |
| 68 | How do you implement policy-as-code using Sentinel or OPA? | Advanced | Category-level (see below); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 69 | What is the difference between CloudFormation and Terraform? Compare Terraform, CloudFormation and Azure ARM templates. | Beginner | Category-level (see below); [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md); [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md) |
| 70 | What does terraform fmt do? Compare terraform validate and terraform fmt. | Beginner | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md); [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md) |
| 71 | Compare terraform destroy and refresh, including refresh-only mode. Compare terraform plan and refresh-only operations. | Beginner | [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md); [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md); [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md) |
| 72 | How do you prevent accidental or unauthorized Terraform destruction? | Advanced | [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md) |
| 73 | How do you execute Terraform safely through a CI/CD pipeline? | Intermediate | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| 74 | Compare terraform plan and terraform apply. | Beginner | [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md) |
| 75 | How do you promote an RDS read replica to a primary instance using Terraform? Explain the parameter or code change needed for promotion. | Advanced | [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md) |
| 76 | Explain Terraform lifecycle meta-arguments. | Intermediate | [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md) |
| 77 | What is the purpose of .terraform.lock.hcl? | Intermediate | [F5/Associate_Consultant.md](../F5/Associate_Consultant.md) |
| 78 | What Terraform best practices do you follow? | Intermediate | [F5/Associate_Consultant.md](../F5/Associate_Consultant.md) |
| 79 | Compare Terraform and Terragrunt. | Intermediate | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 80 | How do you recover from unexpected changes after terraform apply? Explain rollback after problematic changes. | Advanced | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 81 | How do you safely destroy only a specific load balancer managed by Terraform? | Intermediate | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 82 | What is terraform apply -auto-approve and when should it be avoided? | Beginner | [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md) |
| 83 | What do the plus and minus symbols in a Terraform plan mean? | Beginner | [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md) |
| 84 | What happens when terraform apply runs without a preceding explicit plan after a console change? Consider manually resizing EC2 from t3.medium to t3.large and committing matching configuration before the next pipeline run. | Intermediate | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md); [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md) |
| 85 | Design blue-green deployment and rollback on Azure using Terraform and pipelines. | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 86 | How do you optimize a Terraform pipeline that takes more than 25 minutes? | Advanced | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| 87 | Compare Terraform and Ansible and explain how they complement each other. | Intermediate | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| 88 | How do you configure a null_resource to rerun on every apply, and what are the tradeoffs? | Intermediate | [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md) |
| 89 | How do you prevent deployment to one environment while allowing Terraform changes in another? | Intermediate | [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md) |
| 90 | What does terraform taint do and how does the modern -replace option differ? | Intermediate | [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md) |
| 91 | How do you enable Terraform debug logging? | Intermediate | [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md) |
| 92 | What is Terraform Cloud (HCP Terraform) and how does it support team workflows? | Intermediate | [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md) |
| 93 | How do you change an S3 bucket name managed by Terraform without losing its contents? | Advanced | [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md) |
| 94 | How do you diagnose a terraform apply that takes unusually long? | Intermediate | [TCS/SRE_1.md](../TCS/SRE_1.md) |
| 95 | Why might Terraform apply attempt to recreate all existing resources and how do you recover safely? | Advanced | [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md) |

## Source-content audit additions — Batch 1

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 96 | With multiple regional AWS provider configurations, how do you determine which region an EC2 resource uses? | Intermediate | [Accenture/DevOps_Engineer.md](../Accenture/DevOps_Engineer.md) |
| 97 | How do you use Terraform to provision Kubernetes cluster nodes? | Intermediate | [Altimetrik/SRE.md](../Altimetrik/SRE.md) |
| 98 | What belongs in the Terraform provider configuration and main.tf when provisioning cluster nodes? | Intermediate | [Altimetrik/SRE.md](../Altimetrik/SRE.md) |

## Source-content audit additions — Batch 2

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 99 | List commonly used Terraform CLI commands and explain each. | Intermediate | [Belcan/DevOps_Engineer.md](../Belcan/DevOps_Engineer.md) |

## Initial category-level sources

- [Accenture — DevOps_Engineer.md](../Accenture/DevOps_Engineer.md)
- [Amazon — DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md)
- [Amazon — DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md)
- [EPAM — DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md)
- [SquareOps — DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md)
- [Sigmoid — DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md)
- [Virtusa — Tech_Lead.md](../Virtusa/Tech_Lead.md)

## Additional topic-level source references

- State management and drift: [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md)
- Import: [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md)
- Corrupted state recovery: [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md)
- CloudFormation comparison: [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md)
- Initialization and refresh: [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md)
- State backends and modules: [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md)
- Concurrent state locking and drift: [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md)
- Import and modules: [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md)
- State loss recovery: [F5/Associate_Consultant.md](../F5/Associate_Consultant.md)
- Provisioner types: [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md)
- State, dependencies and folder structure: [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md)
- Drift detection and state management: [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md); [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md)
- Local versus pipeline execution: [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md)
- Resource configuration and modules: [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md); [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md)
- Terraform provisioning and usage: [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md); [Infosys/SRE.md](../Infosys/SRE.md)
- Remote state security and locking: [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md); [LTIMindtree/DevOps_Engineer_L2.md](../LTIMindtree/DevOps_Engineer_L2.md)
- Drift, state recovery, workspaces, provisioners and CI/CD: [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md)
- Reusable modules and count versus for_each: [LTIMindtree/DevOps_Engineer_L2.md](../LTIMindtree/DevOps_Engineer_L2.md)
- Drift after manual deletion and import: [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md)
- Modules and provisioning: [Nice/SRE_1.md](../Nice/SRE_1.md); [Nice/SRE_2.md](../Nice/SRE_2.md); [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md)
- Refresh, environment separation and locking: [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md)
- Lifecycle, workspaces, provisioners and meta-arguments: [Optum/DevOps_Engineer.md](../Optum/DevOps_Engineer.md); [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md)
- Corrupted state recovery: [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md)
- Infrastructure provisioning and CI/CD: [Others/Cloud_Administrator_senior.md](../Others/Cloud_Administrator_senior.md); [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md)
- Init, plan, apply and deleted state: [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md)
- State locking: [Others/DevOps_Engineer_10.md](../Others/DevOps_Engineer_10.md)
- Provisioners and EC2 provisioning: [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md)
- State storage and lifecycle: [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md)
- State recovery and provisioners: [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md); [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md)
- Remote state management: [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md)
- EC2 provisioning: [Others/DevOps_Engineer_2.md](../Others/DevOps_Engineer_2.md)
- CloudFormation comparison: [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md)
- State and dependency lock file: [Others/DevOps_Engineer_6.md](../Others/DevOps_Engineer_6.md)
- State conflicts and locking: [Others/DevOps_Engineer_8.md](../Others/DevOps_Engineer_8.md)
- Reusable modules: [Persistent_Systems/DevOps_Engineer_2.md](../Persistent_Systems/DevOps_Engineer_2.md)
- State file: [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md)
- Environment variables in pipelines: [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md)
- Remote backend migration and environment separation: [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md)
- S3 provisioning: [Qentelli_Solutions/DevOps_Engineer.md](../Qentelli_Solutions/DevOps_Engineer.md)
- Modules, state locking and drift: [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md); [Sapient/DevOps_Engineer.md](../Sapient/DevOps_Engineer.md)
- Null resources and failed apply troubleshooting: [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md)
- Environment separation and data blocks: [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md)
- Apply failure guardrails: [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md)
- Multi-region provisioning and destruction protection: [Syncortex/Release_Engineer.md](../Syncortex/Release_Engineer.md)
- Drift: [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md)
- Drift, state and provisioners: [TCS/SRE_2.md](../TCS/SRE_2.md); [Techdome/DevOps_Engineer.md](../Techdome/DevOps_Engineer.md); [Turning/Cloud_Engineer.md](../Turning/Cloud_Engineer.md)
- Import, state recovery and pipeline integration: [Turning/Cloud_Engineer.md](../Turning/Cloud_Engineer.md); [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md)
- State, modules and destroy: [Wipro/DevOps_Engineer_4.md](../Wipro/DevOps_Engineer_4.md)
- for_each, multi-region providers and EKS modules: [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md)
- init and plan: [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md)

## Frequently referenced question groups

Candidate distinct company-folder counts from explicit links only; not verified interview frequency.

- How do you organize shared Terraform modules and separate dev, QA and production environments? — 3 company folders
- How do you restructure a growing Terraform codebase to improve maintainability and performance? How do you refactor a Terraform monorepo with hundreds of state files into modules without downtime? — 2 company folders
- Write a reusable Terraform module to provision an EKS cluster. — 2 company folders
- What does terraform fmt do? Compare terraform validate and terraform fmt. — 2 company folders
- Compare terraform destroy and refresh, including refresh-only mode. Compare terraform plan and refresh-only operations. — 2 company folders
- What happens when terraform apply runs without a preceding explicit plan after a console change? — 2 company folders

## Source-content audit additions — Batch 4

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 100 | What is a Terraform provider? | Beginner | [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |

## Source-content audit additions — Batch 5

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 101 | How do you manage cross-region deployments with Terraform in a multicloud environment? | Advanced | [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 102 | Explain Terraform fundamentals. (EY source specifies only the topic.) | Beginner | [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md) |
| 103 | Which Terraform resources and components are needed to provision a three-tier architecture? | Intermediate | [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md) |

## Source-content audit additions — Batch 6

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 104 | Where can Terraform execution logs be stored besides S3? Distinguish logs from state (source says logs). | Intermediate | [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md) |
| 105 | Describe a virtual machine you provisioned using Terraform. | Intermediate | [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md) |
| 106 | Write a sample Terraform configuration showing its overall skeleton. | Beginner | [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md); [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md) |

## Source-content audit additions — Batch 7

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 107 | What is Terraform, how does it work, and which resources have you provisioned with it? | Beginner | [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
| 108 | Where does your organization execute Terraform code: locally, on a dedicated server or in CI? | Intermediate | [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md) |
