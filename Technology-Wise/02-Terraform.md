# Terraform interview questions

[Back to technology index](README.md)

Initial curated classification from eight company interview files. Questions are paraphrased and consolidated; difficulty labels are editorial estimates. Sources below are category-level references, not individual question attributions.

| No. | Question | Difficulty |
| --- | --- | --- |
| 1 | What happens when you execute `terraform init`? | Basic |
| 2 | How do you provision EC2 instances in multiple regions? | Intermediate |
| 3 | Write Terraform code to create a VPC, subnet, EC2 and S3 bucket. | Practical |
| 4 | What is the difference between locals and variables? | Basic |
| 5 | How do you detect Terraform drift? | Intermediate |
| 6 | Explain Terraform modules and their folder structure. | Intermediate |
| 7 | How do you configure a remote backend? | Intermediate |
| 8 | How does Terraform state locking work? | Intermediate |
| 9 | How do you recover a corrupted remote state file? | Advanced |
| 10 | Explain Terraform dependency graph building. | Advanced |
| 11 | What is the difference between data and resource blocks? | Intermediate |
| 12 | How do you remove resources from Terraform management without destroying them? | Advanced |
| 13 | What are Terraform workspaces? | Intermediate |
| 14 | How do you import manually created EC2 instances? | Practical |
| 15 | How do you minimize downtime during Terraform resource replacement? | Advanced |
| 16 | How do you implement policy-as-code using Sentinel or OPA? | Advanced |
| 17 | What is the difference between CloudFormation and Terraform? | Basic |

## Source files

- [Accenture — DevOps_Engineer.md](../Accenture/DevOps_Engineer.md)
- [Amazon — DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md)
- [Amazon — DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md)
- [EPAM — DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md)
- [SquareOps — DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md)
- [Sigmoid — DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md)
- [Virtusa — Tech_Lead.md](../Virtusa/Tech_Lead.md)

## Expansion batch 1

| Question | Difficulty | Source |
| --- | --- | --- |
| Provision an Azure VNet, tiered subnets, NICs, VMs, Bastion and load balancer using Terraform. | Practical | [Alphadyne/DevOps_Engineer_2.md](../Alphadyne/DevOps_Engineer_2.md) |

## Expansion batch 2

| Question | Difficulty | Sources |
| --- | --- | --- |
| What does terraform fmt do? | Basic | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md) |
| Compare Terraform providers and provisioners. | Basic | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md) |
| What is a Terraform state file? | Basic | [Belcan/DevOps_Engineer.md](../Belcan/DevOps_Engineer.md) |
| Why might Terraform state not appear in the configured Azure Storage backend? | Advanced | [CTS/DevOps_Engineer_1.md](../CTS/DevOps_Engineer_1.md) |

## Expansion batch 3

| Question | Difficulty | Sources |
| --- | --- | --- |
| Compare terraform destroy and refresh, including refresh-only mode. | Basic | [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md) |
| How do you prevent accidental or unauthorized Terraform destruction? | Advanced | [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md) |
| How do you safely force-unlock a stale Terraform state lock? | Practical | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| Compare Terraform import and data sources. | Intermediate | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| How do you migrate local Terraform state to an S3 backend, including locking? | Practical | [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md) |
| Write Terraform code for an EC2 instance with SSH access restricted to an approved CIDR. | Practical | [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md) |
| Explain local-exec, remote-exec and file provisioners and when to avoid them. | Intermediate | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |

### Additional references for existing questions

- State management and drift: [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md)
- Import: [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md)
- Corrupted state recovery: [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md)

## Expansion batch 4

| Question | Difficulty | Sources |
| --- | --- | --- |
| Write Terraform configuration for EC2 with an attached EBS volume. | Practical | [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md) |
| How do you organize shared Terraform modules and separate dev, QA and production environments? | Advanced | [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md); [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| How do you execute Terraform safely through a CI/CD pipeline? | Practical | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |

### Additional references for existing questions

- CloudFormation comparison: [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md)
- Initialization and refresh: [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md)
- State backends and modules: [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md)
- Concurrent state locking and drift: [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md)

## Expansion batch 5

| Question | Difficulty | Sources |
| --- | --- | --- |
| Compare terraform plan and terraform apply. | Basic | [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md) |
| How do you promote an RDS read replica to a primary instance using Terraform? | Advanced | [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md) |
| Explain Terraform lifecycle meta-arguments. | Intermediate | [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md) |
| Compare count and for_each with examples. | Practical | [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md) |
| How do you use locals and cidrsubnet to divide a /16 network into /21 subnets? | Practical | [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md) |
| What is the purpose of .terraform.lock.hcl? | Intermediate | [F5/Associate_Consultant.md](../F5/Associate_Consultant.md) |
| What Terraform best practices do you follow? | Intermediate | [F5/Associate_Consultant.md](../F5/Associate_Consultant.md) |
| Compare EC2 user data and Terraform remote-exec provisioners. | Intermediate | [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md) |
| Compare Terraform and Terragrunt. | Intermediate | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| How do you recover from unexpected changes after terraform apply? | Advanced | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| How do you safely destroy only a specific load balancer managed by Terraform? | Practical | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| How do you protect secrets in Terraform configuration, plans and state? | Advanced | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |

### Additional references for existing questions

- Import and modules: [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md)
- State loss recovery: [F5/Associate_Consultant.md](../F5/Associate_Consultant.md)
- Provisioner types: [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md)
- State, dependencies and folder structure: [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md)

## Expansion batch 6

| Question | Difficulty | Sources |
| --- | --- | --- |
| What is terraform apply -auto-approve and when should it be avoided? | Basic | [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md) |
| What do the plus and minus symbols in a Terraform plan mean? | Basic | [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md) |
| What happens when terraform apply runs without a preceding explicit plan after a console change? | Intermediate | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md); [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md) |
| How do you secure Terraform state and isolate environments? | Advanced | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| Compare Terraform, CloudFormation and Azure ARM templates. | Intermediate | [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md) |
| Write a reusable Terraform module to provision an EKS cluster. | Practical | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md); [ITC_Infotech/DevOps_Engineer.md](../ITC_Infotech/DevOps_Engineer.md) |
| How do you reconstruct deleted Terraform state when no remote backend or backup exists? | Advanced | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md) |

### Additional references for existing questions

- Drift detection and state management: [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md); [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md)
- Local versus pipeline execution: [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md)

## Expansion batch 7

| Question | Difficulty | Sources |
| --- | --- | --- |
| What happens if an instance is manually deleted when local and remote Terraform state copies exist, and how do you reconcile safely? | Advanced | [Intact_Green_Services/DevOps_Engineer.md](../Intact_Green_Services/DevOps_Engineer.md) |
| Design blue-green deployment and rollback on Azure using Terraform and pipelines. | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |

### Additional references for existing questions

- Resource configuration and modules: [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md); [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md)
- Terraform provisioning and usage: [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md); [Infosys/SRE.md](../Infosys/SRE.md)

## Expansion batch 8

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you onboard a large manually provisioned production infrastructure into Terraform without unintended changes? | Advanced | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| What happens when the middle element of a list used with count is removed, and how can for_each prevent unwanted replacement? | Advanced | [LTIMindtree/DevOps_Engineer_1.md](../LTIMindtree/DevOps_Engineer_1.md) |
| Write Terraform configuration to deploy an AWS Lambda function. | Practical | [LTIMindtree/DevOps_Engineer_3.md](../LTIMindtree/DevOps_Engineer_3.md) |
| How do you configure S3 lifecycle retention for Terraform state versions without expiring active state? | Advanced | [LTIMindtree/DevOps_Engineer_4.md](../LTIMindtree/DevOps_Engineer_4.md) |

### Additional references for existing questions

- Remote state security and locking: [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md); [LTIMindtree/DevOps_Engineer_L2.md](../LTIMindtree/DevOps_Engineer_L2.md)
- Drift, state recovery, workspaces, provisioners and CI/CD: [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md)
- Reusable modules and count versus for_each: [LTIMindtree/DevOps_Engineer_L2.md](../LTIMindtree/DevOps_Engineer_L2.md)

## Expansion batch 9

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you optimize a Terraform pipeline that takes more than 25 minutes? | Advanced | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| How do you reconcile existing Azure resources with Terraform using state removal, import and plan? | Practical | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| How do you generate Terraform configuration for existing Azure resources? | Practical | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| Compare Terraform and Ansible and explain how they complement each other. | Intermediate | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| Compare terraform plan and refresh-only operations. | Basic | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| How do you provision multiple EC2 instances with different AMIs, types, tags and volumes using a map and for_each? | Practical | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| How do you provision infrastructure for ML model deployment using Terraform? | Advanced | [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md) |

### Additional references for existing questions

- Drift after manual deletion and import: [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md)

## Expansion batch 10

| Question | Difficulty | Sources |
| --- | --- | --- |
| Compare Terraform list and string types. | Basic | [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md) |
| Compare Terraform list and tuple types. | Intermediate | [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md) |
| How does the external data source execute an external program and return data to Terraform? | Intermediate | [Optum/DevOps_Engineer.md](../Optum/DevOps_Engineer.md) |
| How do you verify that a particular AMI exists in an AWS account using Terraform? | Practical | [Optum/DevOps_Engineer.md](../Optum/DevOps_Engineer.md) |

### Additional references for existing questions

- Modules and provisioning: [Nice/SRE_1.md](../Nice/SRE_1.md); [Nice/SRE_2.md](../Nice/SRE_2.md); [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md)
- Refresh, environment separation and locking: [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md)
- Lifecycle, workspaces, provisioners and meta-arguments: [Optum/DevOps_Engineer.md](../Optum/DevOps_Engineer.md); [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md)
- Corrupted state recovery: [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md)

## Expansion batch 11

| Question | Difficulty | Sources |
| --- | --- | --- |
| Compare terraform validate and terraform fmt. | Basic | [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md) |
| Write Terraform configuration for an S3 lifecycle rule that expires objects after seven days; explain why this does not delete the bucket itself. | Practical | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |

### Additional references for existing questions

- Infrastructure provisioning and CI/CD: [Others/Cloud_Administrator_senior.md](../Others/Cloud_Administrator_senior.md); [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md)
- Init, plan, apply and deleted state: [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md)
- State locking: [Others/DevOps_Engineer_10.md](../Others/DevOps_Engineer_10.md)
- Provisioners and EC2 provisioning: [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md)
- State storage and lifecycle: [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md)

## Expansion batch 12

| Question | Difficulty | Sources |
| --- | --- | --- |
| Can the same Terraform configuration provision resources across different cloud providers? | Intermediate | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| How do you use dynamic blocks in an Azure resource configuration? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| How do you pass a subnet ID output from a VNet module to a VM module? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| How do you add a second EC2 instance without replacing the first? | Intermediate | [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md) |
| How do you configure a null_resource to rerun on every apply, and what are the tradeoffs? | Intermediate | [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md) |
| How do you define and use a map of objects? | Intermediate | [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md) |
| Write Terraform configuration for an EventBridge rule and target. | Intermediate | [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md) |

### Additional references for existing questions

- State recovery and provisioners: [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md); [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md)
- Remote state management: [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md)
- EC2 provisioning: [Others/DevOps_Engineer_2.md](../Others/DevOps_Engineer_2.md)
- CloudFormation comparison: [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md)

## Expansion batch 13

| Question | Difficulty | Sources |
| --- | --- | --- |
| Write Terraform configuration to create multiple S3 buckets. | Practical | [Others/DevOps_Engineer_8.md](../Others/DevOps_Engineer_8.md) |
| Write Terraform configuration for EC2 with a custom security group and user data. | Practical | [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md) |

### Additional references for existing questions

- State and dependency lock file: [Others/DevOps_Engineer_6.md](../Others/DevOps_Engineer_6.md)
- State conflicts and locking: [Others/DevOps_Engineer_8.md](../Others/DevOps_Engineer_8.md)

## Expansion batch 14

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you restructure a growing Terraform codebase to improve maintainability and performance? | Advanced | [Persistent_Systems/DevOps_Engineer_2.md](../Persistent_Systems/DevOps_Engineer_2.md) |
| How do you use terraform state mv to refactor resource addresses without recreating infrastructure? | Practical | [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md) |
| How do you retain a provisioned resource when removing its configuration from Terraform? | Practical | [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md) |
| How do you diagnose Terraform provisioning errors and distinguish validation failures from provider or API failures? | Practical | [Rapidsoft/DevOps_Engineer.md](../Rapidsoft/DevOps_Engineer.md) |

### Additional references for existing questions

- Reusable modules: [Persistent_Systems/DevOps_Engineer_2.md](../Persistent_Systems/DevOps_Engineer_2.md)
- State file: [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md)
- Environment variables in pipelines: [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md)
- Remote backend migration and environment separation: [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md)
- S3 provisioning: [Qentelli_Solutions/DevOps_Engineer.md](../Qentelli_Solutions/DevOps_Engineer.md)

## Expansion batch 15

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you prevent deployment to one environment while allowing Terraform changes in another? | Practical | [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md) |
| What does terraform taint do and how does the modern -replace option differ? | Intermediate | [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md) |
| What happens to Terraform state when resource creation or provisioning fails partway through an apply? | Advanced | [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md) |
| How do you enable Terraform debug logging? | Practical | [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md) |
| How do you upgrade a versioned Terraform module safely? | Practical | [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md) |
| What is Terraform Cloud (HCP Terraform) and how does it support team workflows? | Intermediate | [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md) |
| How do you change an S3 bucket name managed by Terraform without losing its contents? | Advanced | [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md) |

### Additional references for existing questions

- Modules, state locking and drift: [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md); [Sapient/DevOps_Engineer.md](../Sapient/DevOps_Engineer.md)
- Null resources and failed apply troubleshooting: [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md)
- Environment separation and data blocks: [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md)

## Expansion batch 16

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you refactor a Terraform monorepo with hundreds of state files into modules without downtime? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| How do circular dependencies arise in Terraform dependency graphs and how do you resolve them? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| How do you isolate resource ownership when multiple Terraform teams deploy into one AWS account? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| How do you provision CPU-triggered EC2 scaling and configure new instances to retrieve an image from S3? | Practical | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| Explain Terraform core, providers and backend architecture. | Intermediate | [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md) |
| How do you diagnose a terraform apply that takes unusually long? | Practical | [TCS/SRE_1.md](../TCS/SRE_1.md) |

### Additional references for existing questions

- Apply failure guardrails: [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md)
- Multi-region provisioning and destruction protection: [Syncortex/Release_Engineer.md](../Syncortex/Release_Engineer.md)
- Drift: [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md)

## Expansion batch 17

| Question | Difficulty | Sources |
| --- | --- | --- |
| Why might Terraform apply attempt to recreate all existing resources and how do you recover safely? | Advanced | [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md) |
| Write Terraform configuration to provision 50 EC2 instances with configurable region and instance type. | Practical | [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md) |

### Additional references for existing questions

- Drift, state and provisioners: [TCS/SRE_2.md](../TCS/SRE_2.md); [Techdome/DevOps_Engineer.md](../Techdome/DevOps_Engineer.md); [Turning/Cloud_Engineer.md](../Turning/Cloud_Engineer.md)
- Import, state recovery and pipeline integration: [Turning/Cloud_Engineer.md](../Turning/Cloud_Engineer.md); [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md)

## Expansion batch 18

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you enable native S3 backend state locking using use_lockfile? | Practical | [Wipro/DevOps_Engineer_4.md](../Wipro/DevOps_Engineer_4.md) |
| How do you evaluate a module change that proposes resource replacement and determine whether an in-place update is possible? | Advanced | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |

### Additional references for existing questions

- State, modules and destroy: [Wipro/DevOps_Engineer_4.md](../Wipro/DevOps_Engineer_4.md)
- for_each, multi-region providers and EKS modules: [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md)
- init and plan: [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md)
