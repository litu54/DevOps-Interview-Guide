# Additional DevOps interview topics

[Back to technology index](README.md)

Second-pass file review complete. Difficulty and topic labels are heuristic study aids. Source links are candidate attributions, not independently verified question matches.

## AI and MLOps

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 1 | Which AWS or open-source services other than SageMaker can train ML models? | Intermediate | [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md) |
| 2 | How do you monitor ML models in production? | Intermediate | [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md) |
| 3 | How can AI improve developer productivity? | Intermediate | [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md) |

## Ansible and configuration management

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 4 | How do you structure Ansible roles for a three-tier application? | Intermediate | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 5 | How do you deploy an application to 100 servers using Ansible? | Intermediate | [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md) |
| 6 | Explain Ansible, its architecture and playbooks. | Advanced | [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md); [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md); [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md); [LTIMindtree/DevOps_Engineer_2.md](../LTIMindtree/DevOps_Engineer_2.md); [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md); [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md); [TCS/SRE_1.md](../TCS/SRE_1.md) |
| 7 | Write an Ansible playbook to install Docker on nodes. | Intermediate | [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md) |
| 8 | Describe your Ansible experience and use cases. | Intermediate | [Accion_Labs/SRE.md](../Accion_Labs/SRE.md); [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md); [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md); [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md); [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md); [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 9 | Which Ansible module ensures a package such as nginx is installed on a new server? | Intermediate | [Alphadyne/DevOps_Engineer_2.md](../Alphadyne/DevOps_Engineer_2.md); [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md); [Nice/SRE_1.md](../Nice/SRE_1.md); [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md) |
| 10 | How do you troubleshoot an Ansible playbook that runs for two to three hours? | Advanced | [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md) |
| 11 | What is Ansible Tower? | Beginner | [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md); [TCS/DevOps_Engineer_1.md](../TCS/DevOps_Engineer_1.md); [TCS/SRE_1.md](../TCS/SRE_1.md) |
| 12 | How do you install Ansible on Ubuntu and Red Hat and start services? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 13 | What are Ansible roles, and how do they differ from templates? What are templates used for? Explain Jinja2 templates. | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md); [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md); [TCS/DevOps_Engineer_1.md](../TCS/DevOps_Engineer_1.md); [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md); [TCS/SRE_1.md](../TCS/SRE_1.md) |
| 14 | How do you initialize a role and publish it to Ansible Galaxy? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md); [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md) |
| 15 | How do you encrypt a playbook with Ansible Vault and execute an encrypted file? How do you store credentials securely, including alternative approaches? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md); [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md); [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md); [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md) |
| 16 | How do you use environment variables for passwords in Ansible? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 17 | How do you create a MySQL dump using an Ansible playbook with encrypted data or credentials? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 18 | How do you shut down servers using an Ansible ad-hoc command? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 19 | How do you reduce execution time on RDBMS servers using Ansible? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 20 | How do you debug playbook errors and increase Ansible debug verbosity? Variant: a playbook times out on one of twenty hosts; what do you check? How do you view logs during playbook execution? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md); [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md); [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md); [Syncortex/Release_Engineer.md](../Syncortex/Release_Engineer.md) |
| 21 | Compare static and dynamic Ansible inventories. | Beginner | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 22 | Write an Ansible playbook to install Apache on a VM. | Intermediate | [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md) |
| 23 | How do you store variables in Ansible across different environments? | Intermediate | [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md); [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md) |
| 24 | How do you execute a single Ansible ad-hoc command without a playbook? Give syntax. | Intermediate | [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md) |
| 25 | Which Ansible modules have you used? | Intermediate | [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md); [Infosys/SRE.md](../Infosys/SRE.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md); [TCS/DevOps_Engineer_1.md](../TCS/DevOps_Engineer_1.md); [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md) |
| 26 | How do you install a patch on more than 20 servers using Ansible? | Intermediate | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md) |
| 27 | How do you run an Ansible playbook and what command-line options are available? | Intermediate | [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md) |
| 28 | Compare Terraform and Ansible and explain how they work together. | Beginner | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| 29 | How do you write an Ansible playbook based on client requirements? Explain a sample. Adapt a playbook to different requirements on two VMs. | Intermediate | [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md); [Others/DevOps_Engineer_10.md](../Others/DevOps_Engineer_10.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md); [Syncortex/Release_Engineer.md](../Syncortex/Release_Engineer.md); [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md) |
| 30 | Compare Ansible and Salt (SaltStack), including practical experience. | Beginner | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 31 | What is an Ansible inventory file and how do you group hosts? | Beginner | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 32 | Compare import and include in Ansible. | Beginner | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 33 | Which Kubernetes, Docker and Ansible commands do you use? | Intermediate | [Others/SRE.md](../Others/SRE.md) |
| 34 | How do you execute Ansible tasks as root using privilege escalation? | Intermediate | [Rapidsoft/DevOps_Engineer.md](../Rapidsoft/DevOps_Engineer.md) |
| 35 | How do you pass registered task outputs between Ansible blocks and subsequent tasks? | Intermediate | [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md) |
| 36 | Explain Ansible block, rescue and always; clarify the source term release_on. | Beginner | [Syncortex/Release_Engineer.md](../Syncortex/Release_Engineer.md) |
| 37 | What does idempotency mean in Ansible? | Intermediate | [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md); [TCS/SRE_1.md](../TCS/SRE_1.md) |
| 38 | Why might an Ansible yum or apt task report command not found, and how do you troubleshoot it? | Advanced | [TCS/SRE_1.md](../TCS/SRE_1.md) |
| 39 | Describe experience automating and optimizing deployments across large infrastructure using AWS, Terraform and Ansible. | Advanced | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |

## Architecture, operations and technical scenarios

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 40 | How do you structure pre-task checks, patching tasks and post-task validation? | Intermediate | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 41 | How do you organize large inventories and name groups and hosts? | Intermediate | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 42 | How do you use conditionals to make roles cloud-agnostic? | Intermediate | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 43 | What is a service connection and how does it differ from a connection string? | Beginner | [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md) |
| 44 | How do you create an app registration? | Intermediate | [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md) |
| 45 | How do you parameterize a workflow so downstream jobs know the target environment? | Intermediate | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 46 | How do you implement optimistic locking in a REST update endpoint to prevent lost updates? | Intermediate | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 47 | How do you identify the root cause of a cloud application outage? | Advanced | [Accion_Labs/SRE.md](../Accion_Labs/SRE.md); [Alphadyne/DevOps_Engineer_1.md](../Alphadyne/DevOps_Engineer_1.md); [Altimetrik/SRE.md](../Altimetrik/SRE.md); [CTS/DevOps_Engineer_1.md](../CTS/DevOps_Engineer_1.md) |
| 48 | What is an ideal error-budget burn rate? | Beginner | [Altimetrik/SRE.md](../Altimetrik/SRE.md) |
| 49 | How do you measure node recovery time after failure or restart? | Intermediate | [Accion_Labs/SRE.md](../Accion_Labs/SRE.md) |
| 50 | Compare IPv4 and IPv6; explain IPv4 address ranges. | Beginner | [Akamai/SRE.md](../Akamai/SRE.md); [CMT/SRE.md](../CMT/SRE.md) |
| 51 | Find files larger than 1 GB using Unix commands. | Intermediate | [Akamai/SRE.md](../Akamai/SRE.md) |
| 52 | Find the keyword ERROR in a text file using a case-insensitive search. Source wording about case sensitivity is ambiguous; explain both case-sensitive and case-insensitive searches. | Intermediate | [Akamai/SRE.md](../Akamai/SRE.md) |
| 53 | Explain the OSI model. | Beginner | [Akamai/SRE.md](../Akamai/SRE.md); [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md); [Others/Cloud_Engineer.md](../Others/Cloud_Engineer.md) |
| 54 | Which command monitors disk reads and writes? | Intermediate | [Alphadyne/DevOps_Engineer_2.md](../Alphadyne/DevOps_Engineer_2.md) |
| 55 | Given a = [0] and b = {0}, what happens when evaluating a[0] and b[0]? | Intermediate | [Akamai/SRE.md](../Akamai/SRE.md) |
| 56 | Describe an on-premises-to-cloud migration and its challenges. | Advanced | [AMEX/DevOps_Engineer.md](../AMEX/DevOps_Engineer.md); [BMW_TechWorks/DevOps_Engineer.md](../BMW_TechWorks/DevOps_Engineer.md); [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md); [HCL/DevOps_Engineer_software.md](../HCL/DevOps_Engineer_software.md); [Others/Cloud_Engineer.md](../Others/Cloud_Engineer.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md); [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md); [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md); [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md) |
| 57 | Describe a major production incident, performance issue or Kubernetes issue you resolved, including RCA and prevention. Describe Kubernetes production issues and preventive measures. | Intermediate | [AMEX/DevOps_Engineer.md](../AMEX/DevOps_Engineer.md); [Accion_Labs/SRE.md](../Accion_Labs/SRE.md); [Alphadyne/DevOps_Engineer_1.md](../Alphadyne/DevOps_Engineer_1.md); [CMT/SRE.md](../CMT/SRE.md); [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md); [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md); [Nice/SRE_2.md](../Nice/SRE_2.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md); [Others/DevOps_Engineer_14.md](../Others/DevOps_Engineer_14.md); [Volkswagen_Group_Digital/DevOps_Engineer.md](../Volkswagen_Group_Digital/DevOps_Engineer.md); [Wipro/DevOps_Engineer_1.md](../Wipro/DevOps_Engineer_1.md) |
| 58 | Describe infrastructure changes, optimizations and challenges you handled. | Advanced | [Alphadyne/DevOps_Engineer_1.md](../Alphadyne/DevOps_Engineer_1.md); [Altimetrik/SRE.md](../Altimetrik/SRE.md) |
| 59 | Describe production system sizing, provisioning, maintenance and decommissioning. | Intermediate | [Altimetrik/SRE.md](../Altimetrik/SRE.md) |
| 60 | Compare a directory and a mount point. | Beginner | [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md); [Netcracker/DevOps_Engineer.md](../Netcracker/DevOps_Engineer.md) |
| 61 | How do you collect worker-node logs when installing Filebeat on the nodes is prohibited? | Intermediate | [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md) |
| 62 | Describe Kubernetes automation you implemented and quantify the time saved. | Intermediate | [Amadeus_Labs/SRE.md](../Amadeus_Labs/SRE.md) |
| 63 | Describe an application you containerized. | Intermediate | [BMW_TechWorks/DevOps_Engineer.md](../BMW_TechWorks/DevOps_Engineer.md) |
| 64 | What happens to sticky-session data when a pod fails, and how can an external session store help? Discuss Redis as an external session store. | Intermediate | [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md) |
| 65 | How do you create three users and map them to prod, task and QA groups in one task? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 66 | How do you include and pass parameters in a playbook? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 67 | What is a process ID (PID)? | Beginner | [CMT/SRE.md](../CMT/SRE.md) |
| 68 | How do you access a VM with only a private IP address? | Intermediate | [CTS/DevOps_Engineer_1.md](../CTS/DevOps_Engineer_1.md) |
| 69 | Which web and application server metrics indicate high availability? | Intermediate | [CMT/SRE.md](../CMT/SRE.md) |
| 70 | Which best practices keep systems highly available? | Intermediate | [CMT/SRE.md](../CMT/SRE.md) |
| 71 | How would you design a two-tier application architecture? Compare two-tier and three-tier architectures. | Advanced | [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md); [Perfios/DevOps_Engineer.md](../Perfios/DevOps_Engineer.md) |
| 72 | Describe cost optimization you implemented in your project. How do you reduce infrastructure costs without compromising performance? Quantify savings and discuss Reserved Instances and Savings Plans. | Advanced | [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md); [Others/DevOps_Engineer_behavioral.md](../Others/DevOps_Engineer_behavioral.md); [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md); [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md); [SquareOps/DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md) |
| 73 | Have you provisioned RDS yourself or only managed existing instances? | Intermediate | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| 74 | How do you identify whether an IP address is public or private? Classify the source examples 170.90.00.9/0 and 192.90.90.88/12, noting noncanonical notation and prefix ambiguity. | Intermediate | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| 75 | Describe a situation where you improved reliability of a critical system. | Intermediate | [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md) |
| 76 | Where and how do you check application performance metrics? | Intermediate | [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md) |
| 77 | Why are distributed traces needed when logs are already available? | Intermediate | [Commonwealth_Bank/SRE_principal.md](../Commonwealth_Bank/SRE_principal.md) |
| 78 | How do you set SLAs and SLOs from a business perspective and choose appropriate SLIs? | Intermediate | [Commonwealth_Bank/SRE_principal.md](../Commonwealth_Bank/SRE_principal.md) |
| 79 | Which five technologies are your strongest? | Intermediate | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md) |
| 80 | Describe the kinds of applications you deploy and deployment tools you use. | Intermediate | [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md) |
| 81 | How do you build and deploy only affected services in a monorepo? | Intermediate | [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 82 | Describe a disaster recovery strategy including RTO, RPO, failover and traffic redirection, including Kubernetes DR. Discuss regional outages and practical difficulties of multiregion infrastructure. What if users cannot access the application during disaster recovery? How do you structure disaster recovery and data-center/DR setup for an application? Include Azure DR scenarios. | Advanced | [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md); [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md); [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md); [Infinite_Solutions/DevOps_Engineer.md](../Infinite_Solutions/DevOps_Engineer.md); [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md); [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md); [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md); [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md); [Rapidsoft/DevOps_Engineer.md](../Rapidsoft/DevOps_Engineer.md); [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md) |
| 83 | Which metrics validate a 10% canary release before full rollout, and how do you automate rollback? Which KPIs must be checked before removing old canary pods? | Intermediate | [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md); [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md); [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md) |
| 84 | How do you handle peak web application traffic after a product launch or during Black Friday while maintaining availability? | Intermediate | [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md); [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md) |
| 85 | Compare IaaS and SaaS deployment models in your project. | Beginner | [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md) |
| 86 | How do on-premises users securely access cloud-hosted applications and code? | Intermediate | [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md) |
| 87 | How do you optimize storage account costs for continuously growing 24/7 recording data, including hot-to-cool tier changes at scale? | Advanced | [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md) |
| 88 | What is land job activity in migration? (Original wording unclear.) | Advanced | [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md) |
| 89 | Explain Apache Hadoop and its ecosystem. | Beginner | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| 90 | Which build tools do you use for Java applications? | Intermediate | [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |
| 91 | Design an application architecture for a new customer with over five million users. | Advanced | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| 92 | What happens when identical PUT requests are sent twice, and when the same name is sent with a different location? Explain idempotency and the role of resource identity. | Intermediate | [F5/Associate_Consultant.md](../F5/Associate_Consultant.md) |
| 93 | Write an algorithm to find the second-largest integer in an array. | Intermediate | [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md) |
| 94 | How do you display the last ten lines of a large log file without opening it fully? | Intermediate | [HCL/DevOps_Engineer_software.md](../HCL/DevOps_Engineer_software.md) |
| 95 | Which frontend and backend applications are deployed in your project? | Intermediate | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 96 | How do you clone a remote repository and transfer changes between local and remote repositories? | Intermediate | [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md); [LTIMindtree/DevOps_Engineer_2.md](../LTIMindtree/DevOps_Engineer_2.md) |
| 97 | What is a personal access token (PAT) in source control? | Beginner | [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md) |
| 98 | What is log rotation and how does a logrotate job work? | Beginner | [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
| 99 | How do you diagnose application slowness reported by users? Variant: e-commerce application slowness. Variant: latency increases from 5 ms to five minutes; perform urgent RCA. | Intermediate | [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md); [Infosys/SRE.md](../Infosys/SRE.md); [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md); [Persistent_Systems/DevOps_Engineer_2.md](../Persistent_Systems/DevOps_Engineer_2.md); [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md) |
| 100 | How do you troubleshoot a service with a memory leak? | Advanced | [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md) |
| 101 | What is A/B testing? | Beginner | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| 102 | Compare reverse and forward proxies. | Beginner | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md); [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md); [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md); [Oracle/DevOps_Engineer_2.md](../Oracle/DevOps_Engineer_2.md) |
| 103 | How do you reduce excessive cloud billing for an existing application? Variant: AWS bill suddenly triples. | Intermediate | [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md); [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md); [Others/Cloud_Engineer.md](../Others/Cloud_Engineer.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md); [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md); [Qentelli_Solutions/DevOps_Engineer.md](../Qentelli_Solutions/DevOps_Engineer.md); [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md); [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md) |
| 104 | How do you connect on-premises systems to AWS to share files? | Intermediate | [ITC_Infotech/DevOps_Engineer.md](../ITC_Infotech/DevOps_Engineer.md) |
| 105 | Explain platform as a service (PaaS); source does not specify further questions. | Beginner | [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
| 106 | What is chaos engineering? | Beginner | [Infosys/SRE.md](../Infosys/SRE.md) |
| 107 | How do you monitor microservice health and enable Spring Boot Actuator? | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 108 | How do you investigate high pod CPU usage when logs look normal? | Intermediate | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 109 | How do you design disaster recovery for stateful containerized applications? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 110 | How do you load test an application? | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 111 | How do you integrate Okta for identity and access management? | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 112 | How do you implement retries for failed API calls? | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 113 | How do you handle a successful payment when order or shipping services fail? | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 114 | Design a cost-optimized architecture for a nightly reporting app with three-year log retention. | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 115 | Design a web application for fluctuating traffic and low latency; explain request flow. | Advanced | [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md) |
| 116 | Use Java streams to count duplicate colors in a list and create a map. | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 117 | Remove duplicate colors from a list. | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 118 | Find all pairs in an array that sum to a specified number. | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 119 | Describe a task or tool you built from scratch. | Intermediate | [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md); [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md) |
| 120 | What do you do in your free time? | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 121 | How do you manage code coverage, and how does it differ from code quality? | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md); [LTIMindtree/DevOps_Engineer_1.md](../LTIMindtree/DevOps_Engineer_1.md) |
| 122 | How do you correct a VM clock that is behind the current time? | Intermediate | [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md) |
| 123 | Explain stdin, stdout and stderr. | Beginner | [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md) |
| 124 | How do you extract errors from log files? | Intermediate | [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md) |
| 125 | What is CORS (Cross-Origin Resource Sharing)? | Beginner | [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md) |
| 126 | Can a domain have multiple aliases? | Intermediate | [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md) |
| 127 | How do you enable communication between applications on two different domains? | Intermediate | [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md) |
| 128 | Compare ingress and egress traffic. Describe ingress and egress rules you configured. | Beginner | [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md); [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md) |
| 129 | How do you design a fault-tolerant cloud architecture? | Advanced | [LTIMindtree/DevOps_Engineer_L2.md](../LTIMindtree/DevOps_Engineer_L2.md) |
| 130 | How do you deploy ML workloads without disrupting running batch jobs? | Intermediate | [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md) |
| 131 | How do you optimize and control cloud costs for ML workloads? | Advanced | [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md) |
| 132 | How do you manage and version ML container images in Amazon ECR? | Intermediate | [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md) |
| 133 | Explain disk I/O and how to assess it. | Beginner | [Netcracker/DevOps_Engineer.md](../Netcracker/DevOps_Engineer.md) |
| 134 | What is CPU throttling? | Beginner | [Netcracker/DevOps_Engineer.md](../Netcracker/DevOps_Engineer.md) |
| 135 | What happens when mvn install runs? | Intermediate | [NatWest_Group/DevOps_Engineer.md](../NatWest_Group/DevOps_Engineer.md) |
| 136 | What is a scraper? (Source does not specify whether it means metrics scraping or another type.) | Beginner | [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md) |
| 137 | What is the difference between content and tuple in Terraform? (Original wording unclear; retained for verification.) | Intermediate | [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md) |
| 138 | How do you collect application-level metrics for autoscaling? | Intermediate | [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md) |
| 139 | Which metrics indicate application availability and how do you quantify the number of users affected by an outage? | Intermediate | [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md) |
| 140 | When would you choose on-premises Kubernetes instead of EKS, and vice versa? | Intermediate | [Others/Cloud_Administrator_senior.md](../Others/Cloud_Administrator_senior.md) |
| 141 | Describe the microservices in your project, including their number, names and which ones you worked on. | Intermediate | [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md) |
| 142 | What did you learn at your previous company? | Intermediate | [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md) |
| 143 | How many Kubernetes clusters do you manage and which add-ons have you deployed? | Intermediate | [Others/Cloud_Administrator_senior.md](../Others/Cloud_Administrator_senior.md) |
| 144 | In C++, which container would you choose to avoid duplicate values: list or set, and why? | Intermediate | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 145 | How do you print the last 15 lines of a file? | Intermediate | [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md) |
| 146 | Describe operating system customizations you implemented for project requirements. | Intermediate | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 147 | How do you troubleshoot server performance problems? | Advanced | [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md) |
| 148 | How do you handle a failed Apache Airflow job? | Intermediate | [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md) |
| 149 | How do you investigate a production RDS instance reaching 95 percent utilization? Source does not specify the metric. | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| 150 | What motivates you to pursue a cloud engineer role? | Intermediate | [Others/Cloud_Engineer.md](../Others/Cloud_Engineer.md) |
| 151 | How do you ingest JSON data and extract its keys as structured fields? | Intermediate | [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md) |
| 152 | How would you design an Istio setup for Kubernetes? | Advanced | [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md) |
| 153 | How do you mitigate a sudden traffic surge that makes a web application unresponsive? | Intermediate | [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md); [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md) |
| 154 | Which ingress controller alternatives would you consider when migrating away from ingress-nginx? | Advanced | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 155 | Describe five infrastructure attack categories and their mitigations. | Intermediate | [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md) |
| 156 | How would you rate your AWS proficiency out of five and justify it? | Intermediate | [Others/DevOps_Engineer_2.md](../Others/DevOps_Engineer_2.md) |
| 157 | Describe the toughest implementation challenge you faced and what you learned. | Intermediate | [Others/DevOps_Engineer_7.md](../Others/DevOps_Engineer_7.md) |
| 158 | What immediate actions do you take when /var is 90% full? | Intermediate | [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md) |
| 159 | How do you ensure collaboration between development and operations under pressure? | Intermediate | [Others/DevOps_Engineer_behavioral.md](../Others/DevOps_Engineer_behavioral.md) |
| 160 | Describe reducing deployment time and your approach. | Intermediate | [Others/DevOps_Engineer_behavioral.md](../Others/DevOps_Engineer_behavioral.md) |
| 161 | Describe a rollback during a major release, what went wrong and lessons learned. | Intermediate | [Others/DevOps_Engineer_behavioral.md](../Others/DevOps_Engineer_behavioral.md) |
| 162 | Describe an automation strategy that failed and your corrective action. | Intermediate | [Others/DevOps_Engineer_behavioral.md](../Others/DevOps_Engineer_behavioral.md) |
| 163 | How do you ensure accountability and ownership during failures? | Intermediate | [Others/DevOps_Engineer_behavioral.md](../Others/DevOps_Engineer_behavioral.md) |
| 164 | Describe a successful DevOps transformation and your role in driving change. | Intermediate | [Others/DevOps_Engineer_behavioral.md](../Others/DevOps_Engineer_behavioral.md) |
| 165 | How do you automate provisioning the deployment platform to eliminate manual intervention after CI builds a package? | Intermediate | [Perfios/DevOps_Engineer.md](../Perfios/DevOps_Engineer.md) |
| 166 | What are microservices? | Beginner | [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md) |
| 167 | How do you decide which deployment environment is required and evaluate prerequisites through outputs for a new infrastructure project? | Intermediate | [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md) |
| 168 | How do you grant access to a user? (Source does not specify the platform.) | Intermediate | [Others/SRE.md](../Others/SRE.md) |
| 169 | Describe an automation initiative you contributed to in your organization. | Intermediate | [Perfios/DevOps_Engineer.md](../Perfios/DevOps_Engineer.md) |
| 170 | How do you manage a growing Terraform codebase of thousands of lines that becomes slow over time? | Intermediate | [Persistent_Systems/DevOps_Engineer_2.md](../Persistent_Systems/DevOps_Engineer_2.md) |
| 171 | How do you provide dashboard access to an external VPN vendor manager who has no AWS account? | Intermediate | [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md) |
| 172 | How do you reduce latency for international users accessing an application hosted in India? | Intermediate | [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md) |
| 173 | How do you patch a VM in a private subnet using apt update? | Intermediate | [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md) |
| 174 | How do you perform regular patching? | Intermediate | [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md) |
| 175 | How do you prevent Terraform deployments to one environment while allowing another? | Intermediate | [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md) |
| 176 | Compare deployment strategies by cost. | Beginner | [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md) |
| 177 | How do you validate a completed blue-green deployment? | Intermediate | [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md) |
| 178 | What is an iteration limit? (Source does not specify context.) | Beginner | [Sapient/DevOps_Engineer.md](../Sapient/DevOps_Engineer.md) |
| 179 | Check whether a string is a palindrome using a for loop. | Intermediate | [Sigmoid/DevOps_Engineer_1.md](../Sigmoid/DevOps_Engineer_1.md) |
| 180 | Count occurrences of Hello in the string Hello World Hello. | Intermediate | [Sigmoid/DevOps_Engineer_1.md](../Sigmoid/DevOps_Engineer_1.md) |
| 181 | Extract the full line containing the first occurrence of a pattern in a file. | Intermediate | [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md) |
| 182 | Find files recursively modified more than five hours ago but still within today. | Intermediate | [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md) |
| 183 | Validate an integer of at least two digits; classify divisibility by 3, 5 or both; otherwise test primality and list nontrivial divisors. | Intermediate | [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md) |
| 184 | Validate a single uppercase alphabet input; for matching letter-number records in a file calculate min, max and sum, then delete matching lines. | Intermediate | [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md) |
| 185 | Extract unique IP addresses and their count from a continuously updated application log. | Intermediate | [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md) |
| 186 | How do you proactively detect issues after a new web deployment before users notice? | Intermediate | [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md) |
| 187 | How do you respond to a production outage during peak hours? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| 188 | How do you decide between rollback and a hotfix during a production issue? | Intermediate | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| 189 | How do you diagnose RDS slowness and relieve memory pressure without resizing or downtime? | Intermediate | [SquareOps/DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md) |
| 190 | What checks occur after deployment to each environment before promotion to the next? | Intermediate | [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md); [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md) |
| 191 | How do real-time multiplayer games or streaming applications handle heavy concurrent sessions with low latency? | Intermediate | [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md) |
| 192 | How does traffic flow between two applications behind public ALBs in the same VPC, and how does cost compare with internal ALBs? | Intermediate | [SquareOps/DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md) |
| 193 | Should app registration precede App Service deployment? Clarify identity requirements. | Intermediate | [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md) |
| 194 | Compare monolithic and microservices architectures. | Advanced | [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md) |
| 195 | How do you handle a failed rollback? | Intermediate | [TCS/SRE_1.md](../TCS/SRE_1.md) |
| 196 | What is a Terraform state file interpreter? Source terminology is unclear. | Beginner | [TCS/SRE_1.md](../TCS/SRE_1.md) |
| 197 | How do you troubleshoot a slow terraform apply? | Advanced | [TCS/SRE_1.md](../TCS/SRE_1.md) |
| 198 | Compare horizontal and vertical scaling. | Beginner | [Wikreate_Media/DevOps_Engineer.md](../Wikreate_Media/DevOps_Engineer.md) |
| 199 | What is a REST API? | Beginner | [Volkswagen_Group_Digital/DevOps_Engineer.md](../Volkswagen_Group_Digital/DevOps_Engineer.md) |
| 200 | How do you investigate intermittent external API connectivity failures in a Lambda payment application while protecting payment consistency? | Intermediate | [Turning/Cloud_Engineer.md](../Turning/Cloud_Engineer.md) |
| 201 | How do you investigate a failing production instance? | Intermediate | [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md) |
| 202 | How do you communicate with a customer when a service has been unavailable for more than two weeks, troubleshoot it and prevent recurrence? | Advanced | [Wipro/DevOps_Engineer_1.md](../Wipro/DevOps_Engineer_1.md) |
| 203 | Which AWS CDK commands do you use? | Intermediate | [Turning/Cloud_Engineer.md](../Turning/Cloud_Engineer.md) |
| 204 | What are the disadvantages of each Kubernetes deployment model? | Beginner | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| 205 | Which Kubernetes architecture components do not run as pods? | Advanced | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| 206 | What are the disadvantages of EBS volumes in EKS? | Beginner | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| 207 | How do you delete old or untagged ECR images? | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| 208 | How do you enforce tenant isolation at the API layer in a multitenant application? | Intermediate | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 209 | How do you automate secure VM decommissioning, including data shredding? | Intermediate | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 210 | How do you determine the number of service mesh control planes and data planes? | Intermediate | [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md) |
| 211 | How do you handle service discovery during migration from a monolith to microservices? | Advanced | [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md) |
| 212 | Compare stateless and stateful applications. | Beginner | [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md) |
| 213 | How are requests for new cloud resources received, reviewed and fulfilled? | Intermediate | [Wipro/DevOps_Engineer_4.md](../Wipro/DevOps_Engineer_4.md) |
| 214 | How do you provision an EC2 instance for a developer's local deployment requirements? | Intermediate | [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md) |
| 215 | How do you securely communicate between pods in different namespaces? | Intermediate | [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md) |
| 216 | Why might Kubernetes be needed even when Docker volumes are available? Original question wording is uncertain. | Intermediate | [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md) |

## Azure and Azure DevOps

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 217 | How do you share custom plugins across roles? | Intermediate | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 218 | How do you configure Azure Monitor alerts? | Intermediate | [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md) |
| 219 | What types of VNet peering are available? | Intermediate | [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md) |
| 220 | How do you evaluate Azure Application Gateway versus a network gateway for cost and functional requirements? | Intermediate | [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md) |
| 221 | How do you analyze logs across 100 applications? | Intermediate | [AMEX/DevOps_Engineer.md](../AMEX/DevOps_Engineer.md) |
| 222 | Which tool automates configuration management and deployment across VMs and containers? | Intermediate | [Alphadyne/DevOps_Engineer_2.md](../Alphadyne/DevOps_Engineer_2.md); [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md) |
| 223 | Describe your experience across Dev, QA and Prod. | Intermediate | [Altimetrik/SRE.md](../Altimetrik/SRE.md) |
| 224 | How do you design an AKS cluster for high availability? | Advanced | [Blue_Yonder/DevOps_Engineer.md](../Blue_Yonder/DevOps_Engineer.md) |
| 225 | What is Azure Application Gateway and how does it handle HTTP and HTTPS encryption? | Beginner | [CTS/DevOps_Engineer_1.md](../CTS/DevOps_Engineer_1.md) |
| 226 | How do you pass variables and parameterize an Azure pipeline? How do you reference an output variable from a previous stage? How do you manage Terraform pipeline variables for dev, live and feature environments? | Intermediate | [Capgemini/DevOps_Engineer_1.md](../Capgemini/DevOps_Engineer_1.md); [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md); [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md) |
| 227 | How do you design a scalable, highly available CI/CD system for microservices across multiple teams? | Advanced | [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 228 | How do you implement centralized logging across multiple clouds and environments? | Intermediate | [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 229 | How do you configure workload identity federation between GitHub Actions and Google Cloud or Azure? | Intermediate | [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 230 | Which basic Azure services have you used or would you select? | Intermediate | [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md); [Volkswagen_Group_Digital/DevOps_Engineer.md](../Volkswagen_Group_Digital/DevOps_Engineer.md) |
| 231 | Explain Azure hub-and-spoke topology. | Beginner | [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md) |
| 232 | Describe an end-to-end Azure deployment you implemented. | Intermediate | [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md) |
| 233 | How do you connect a three-tier .NET application using Azure App Service, Function Apps and Service Bus? | Intermediate | [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md) |
| 234 | Which Azure storage components have you used? Explain Azure storage types. | Intermediate | [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md); [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md) |
| 235 | Which Azure or on-premises backup services have you used and what challenges did you encounter? Explain Azure Recovery Services vault and backup strategies. | Intermediate | [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md); [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md) |
| 236 | Describe resource or data migrations from on-premises to Azure or Azure to Azure, including prechecks. | Advanced | [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md) |
| 237 | How do you rotate Azure Key Vault secrets and deploy a PFX certificate to Application Gateway with AKS ingress? Which Application Gateway setting is used to upload the SSL certificate and why? Describe automation of CSR, CER and PFX certificate operations. | Intermediate | [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md); [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md); [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md) |
| 238 | What is an Azure service principal? Give an example. | Beginner | [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md) |
| 239 | Write a sample YAML CI/CD pipeline showing its overall structure. Write an Azure pipeline structure. | Intermediate | [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md); [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md) |
| 240 | How do you integrate Azure Key Vault with Jenkins or Azure Pipelines, including access policies? Explain authentication and network connectivity between Azure DevOps and Key Vault. | Intermediate | [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md); [Nice/SRE_2.md](../Nice/SRE_2.md); [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md); [Wipro/DevOps_Engineer_1.md](../Wipro/DevOps_Engineer_1.md) |
| 241 | What is Azure Storage Explorer? | Beginner | [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md) |
| 242 | Explain Azure DevOps variable groups, environment variables and secrets. | Beginner | [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md); [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| 243 | How do you monitor and troubleshoot pod or node failures using cluster and external monitoring tools? Include AKS troubleshooting commands. | Advanced | [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md); [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md); [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md); [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md) |
| 244 | How would you choose between AWS and Azure? | Intermediate | [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md) |
| 245 | Compare Terraform, CloudFormation and Azure ARM templates and justify your preference. | Beginner | [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md); [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md); [Virtusa/Tech_Lead.md](../Virtusa/Tech_Lead.md) |
| 246 | Design a highly available logging system for 100+ microservices across three regions. | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 247 | How do you investigate periodic ten-second latency spikes every fifteen minutes in AKS without code changes? | Intermediate | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 248 | What lessons can you learn from recent AWS and Azure outages? | Intermediate | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| 249 | How do you implement transaction management across two databases and ensure rollback on exceptions? | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 250 | How do you debug intermittent health-check failures in AKS end to end? | Intermediate | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 251 | How do you implement secure dynamic secret rotation in Azure DevOps pipelines? | Intermediate | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md); [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md) |
| 252 | How do you use Azure Application Gateway with WAF for a sensitive banking application? | Intermediate | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 253 | What causes intermittent DNS resolution failures during Azure deployments? | Intermediate | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 254 | How do you detect and resolve Azure Functions throttling? | Intermediate | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 255 | Plan blue-green deployment with rollback on Azure using Terraform and pipelines. | Intermediate | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 256 | Compare scaling strategies for compute-intensive and I/O-intensive workloads in Azure. | Beginner | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 257 | Write Terraform code to create an Azure App Service. | Intermediate | [LTIMindtree/DevOps_Engineer_3.md](../LTIMindtree/DevOps_Engineer_3.md) |
| 258 | How do you build three images, push them to Azure Container Registry and deploy to AKS using Kubernetes manifests? | Intermediate | [LTIMindtree/DevOps_Engineer_3.md](../LTIMindtree/DevOps_Engineer_3.md) |
| 259 | Compare Azure Firewall and network security groups. | Beginner | [LTIMindtree/DevOps_Engineer_3.md](../LTIMindtree/DevOps_Engineer_3.md); [Others/DevOps_Engineer_6.md](../Others/DevOps_Engineer_6.md) |
| 260 | How do you export existing Azure resources into Terraform code? | Intermediate | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| 261 | How do you enforce Azure Policy tag and location restrictions using Terraform at scale? | Intermediate | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| 262 | How do you troubleshoot incomplete logs across AKS, ingress, application and infrastructure? | Advanced | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| 263 | How do you monitor Azure VM memory and alert above 80 percent? | Intermediate | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| 264 | Which CI/CD, artifact storage, vulnerability scanning and registry tools would you choose for hybrid on-premises and Azure infrastructure? | Intermediate | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| 265 | How do you assess Azure DevOps migration readiness and plan the transition? | Advanced | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| 266 | How do you manage AWS and Azure with a single DevOps process while controlling security and cost? | Intermediate | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md); [Rapidsoft/DevOps_Engineer.md](../Rapidsoft/DevOps_Engineer.md) |
| 267 | How do you use Azure DevOps REST APIs to apply security policies programmatically to all repositories? | Advanced | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| 268 | Compare YAML and classic build pipelines in Azure DevOps, including practical advantages. | Beginner | [Nice/SRE_2.md](../Nice/SRE_2.md); [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md) |
| 269 | Which cloud platforms or services other than AWS and Azure are you familiar with? | Intermediate | [Nice/SRE_2.md](../Nice/SRE_2.md) |
| 270 | How do you renew an expired TLS certificate on Azure Application Gateway? | Intermediate | [Orion_Innovation/DevOps_Engineer.md](../Orion_Innovation/DevOps_Engineer.md) |
| 271 | Is Azure Application Gateway a Layer 4 or Layer 7 service? | Intermediate | [Orion_Innovation/DevOps_Engineer.md](../Orion_Innovation/DevOps_Engineer.md) |
| 272 | What is SCP? (Nitor source does not expand the acronym; AWS service control policy or secure copy may be intended.) | Intermediate | [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md) |
| 273 | Why use self-hosted runners instead of default hosted runners? Explain runs-on and runner configuration. Compare Microsoft-hosted and self-hosted Azure agents. | Intermediate | [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md); [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md); [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md); [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md) |
| 274 | Compare Azure managed identity and service principal. | Beginner | [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md) |
| 275 | How do you configure Azure VM CPU and memory alerts, action groups and monitoring automation? Include basic KQL troubleshooting in Log Analytics. Variant: CPU or memory exceeds 75%. | Advanced | [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md); [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md) |
| 276 | Compare build artifacts and pipeline artifacts in Azure DevOps; when would you choose each? | Beginner | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 277 | Design an automated pipeline to transfer a file from Azure Blob Storage to Google Cloud Storage. | Advanced | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 278 | Write a Terraform dynamic block skeleton for an Azure resource. | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 279 | How do you pass a subnet ID output from a VNet module into a VM module? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 280 | How do you recover a deleted Azure DevOps pipeline and prevent accidental deletion? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 281 | Compare stakeholder and administrator access in Azure DevOps. | Beginner | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 282 | Can a pod requesting 500 MB with a 4 GiB limit be scheduled in a 32 GB AKS cluster already using 30 GB? Explain scheduling, HPA and VPA. | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 283 | How are pipeline logs stored in Azure DevOps? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 284 | How do you connect VMs in different Azure VNets? | Intermediate | [Others/DevOps_Engineer_6.md](../Others/DevOps_Engineer_6.md) |
| 285 | Explain Azure private endpoints. | Beginner | [Others/DevOps_Engineer_6.md](../Others/DevOps_Engineer_6.md) |
| 286 | Explain Azure ExpressRoute. | Beginner | [Others/DevOps_Engineer_6.md](../Others/DevOps_Engineer_6.md) |
| 287 | How do you build an image and push it to Azure Container Registry? | Intermediate | [Others/DevOps_Engineer_6.md](../Others/DevOps_Engineer_6.md) |
| 288 | Write automation to list running EC2 instances across five AWS accounts using STS. | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 289 | What are the steps to create an Azure DevOps pipeline? | Beginner | [Persistent_Systems/DevOps_Engineer_2.md](../Persistent_Systems/DevOps_Engineer_2.md); [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md) |
| 290 | Design a highly available and redundant three-tier architecture in Azure. | Advanced | [Persistent_Systems/DevOps_Engineer_2.md](../Persistent_Systems/DevOps_Engineer_2.md) |
| 291 | Design a three-tier Azure application with React frontend and Node.js backend; select appropriate services. | Advanced | [Persistent_Systems/DevOps_Engineer_2.md](../Persistent_Systems/DevOps_Engineer_2.md) |
| 292 | Which Azure Monitor metrics do you use for Kubernetes? | Intermediate | [Persistent_Systems/DevOps_Engineer_2.md](../Persistent_Systems/DevOps_Engineer_2.md) |
| 293 | Which Azure DevOps tools have you used and where do you publish CI pipeline output using Azure Artifacts? Define Azure Artifacts. | Intermediate | [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md); [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md) |
| 294 | What is the purpose of an Azure Log Analytics workspace? | Beginner | [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md) |
| 295 | How do you enable communication between Azure subscriptions? | Intermediate | [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md) |
| 296 | How do you retrieve, analyze and present changing data from Azure Data Factory, including pipeline automation? | Intermediate | [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md) |
| 297 | What is PDP in Kubernetes? (Original acronym unclear; may refer to PDB.) | Beginner | [Publicis_Global_Delivery/DevOps_Engineer.md](../Publicis_Global_Delivery/DevOps_Engineer.md) |
| 298 | Compare Azure Application Gateway and Front Door. | Beginner | [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md) |
| 299 | How do you protect AKS endpoints and which AKS networking model do you use? | Intermediate | [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md) |
| 300 | How do you block a particular domain in Azure Application Gateway? | Intermediate | [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md) |
| 301 | Estimate the effort to write IaC and deploy an Azure App Service. | Intermediate | [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md) |
| 302 | How do you scale an Azure SQL database when CPU exceeds 75%? | Intermediate | [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md) |
| 303 | How do you deploy to AKS using Helm charts? | Intermediate | [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md) |
| 304 | What is Azure Boards and what components does it contain? | Beginner | [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md) |
| 305 | How do you securely store credentials in Azure Pipelines? | Intermediate | [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md) |
| 306 | What types of Azure subscriptions are available? | Intermediate | [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md) |
| 307 | Which Azure services would you use for data-center disaster recovery? | Advanced | [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md) |
| 308 | How do you integrate SonarQube with Azure DevOps? Deploy a shared file for two customers to Kubernetes and on-premises systems. | Intermediate | [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md); [Wipro/DevOps_Engineer_1.md](../Wipro/DevOps_Engineer_1.md) |
| 309 | What are deployment groups in Azure DevOps? | Beginner | [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md) |
| 310 | How do you extract the tenth word from a file? Specify whether counting is per line or across the file. | Intermediate | [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md) |
| 311 | How do you onboard a new project from source code to release management across Dev, QA and Prod? | Intermediate | [Volkswagen_Group_Digital/DevOps_Engineer.md](../Volkswagen_Group_Digital/DevOps_Engineer.md) |
| 312 | Which Azure DevOps services would you like to learn next and why? | Intermediate | [Volkswagen_Group_Digital/DevOps_Engineer.md](../Volkswagen_Group_Digital/DevOps_Engineer.md) |
| 313 | How do you route requests to healthy backend pods across three regions if one fails? | Intermediate | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |

## Behavioral and professional experience

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 314 | How do you prevent miscommunication among multilingual stakeholders in email threads? | Intermediate | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 315 | What career achievement are you most satisfied with? Can simple improvements count? | Intermediate | [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md) |
| 316 | Introduce yourself and describe your role and experience. | Intermediate | [Alphadyne/DevOps_Engineer_1.md](../Alphadyne/DevOps_Engineer_1.md); [BMW_TechWorks/DevOps_Engineer.md](../BMW_TechWorks/DevOps_Engineer.md); [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md); [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md); [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md); [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md); [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md); [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md); [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md); [Nice/SRE_2.md](../Nice/SRE_2.md) |
| 317 | Describe your cloud architecture and organizational deployment setup. Draw end-to-end project architecture and explain personal responsibilities and SLA measures. Describe an e-commerce project. | Advanced | [AMEX/DevOps_Engineer.md](../AMEX/DevOps_Engineer.md); [Accion_Labs/SRE.md](../Accion_Labs/SRE.md); [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md); [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md); [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md); [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md); [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md); [SquareOps/DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md); [TCS/SRE_1.md](../TCS/SRE_1.md) |
| 318 | Describe infrastructure administration experience including licensing, billing, cost reduction and security. | Intermediate | [Altimetrik/SRE.md](../Altimetrik/SRE.md) |
| 319 | Describe your hands-on Docker and Terraform deployment experience. | Intermediate | [Accion_Labs/SRE.md](../Accion_Labs/SRE.md) |
| 320 | Describe your Java coding experience. | Intermediate | [BMW_TechWorks/DevOps_Engineer.md](../BMW_TechWorks/DevOps_Engineer.md) |
| 321 | Describe your day-to-day DevOps tasks and Kubernetes and Terraform integration experience. | Intermediate | [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md); [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md); [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md); [LTIMindtree/DevOps_Engineer_2.md](../LTIMindtree/DevOps_Engineer_2.md); [LTIMindtree/DevOps_Engineer_4.md](../LTIMindtree/DevOps_Engineer_4.md); [Wipro/DevOps_Engineer_1.md](../Wipro/DevOps_Engineer_1.md); [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md) |
| 322 | Describe your application and infrastructure deployment experience and primary technology stack. | Intermediate | [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |
| 323 | Describe your production deployment experience and deployment frequency. | Intermediate | [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md) |
| 324 | How do you protect data and recover backups if an entire region and multiple cloud providers experience outages? | Intermediate | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| 325 | What experience do you have with Kafka or other messaging systems? | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 326 | Describe your client industry, project tools and number of pods managed. | Intermediate | [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md) |
| 327 | Describe your team management and client proposal experience. | Intermediate | [Infosys/SRE.md](../Infosys/SRE.md) |
| 328 | Describe a recent challenging task and how you manage pressure or competing deadlines. How do you manage team workload and expectations under tight deadlines? | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md); [Others/DevOps_Engineer_behavioral.md](../Others/DevOps_Engineer_behavioral.md) |
| 329 | How do you work with a technically inexperienced or difficult team member or lead? | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 330 | What questions would you ask your interviewer? | Intermediate | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md); [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md) |
| 331 | How do you migrate a monolithic application to a containerized architecture? What prerequisites must development and technical teams provide before migration to microservices? | Advanced | [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md); [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md) |
| 332 | Explain service mesh architecture and your experience using it. When is a service mesh justified versus alternative tools? | Advanced | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md); [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md) |
| 333 | Describe bare-metal servers and enterprise storage experience (HP/Dell); source gives no specific questions. | Intermediate | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 334 | Describe your RDS MySQL data volume and primary/replica topology. | Intermediate | [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md) |
| 335 | How do you handle a severity-1 incident or failed production deployment causing downtime? Explain stakeholder and team management during a failed deployment. | Intermediate | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md); [Others/DevOps_Engineer_14.md](../Others/DevOps_Engineer_14.md); [Others/DevOps_Engineer_behavioral.md](../Others/DevOps_Engineer_behavioral.md) |
| 336 | Describe introducing a new DevOps tool or practice and obtaining team buy-in. | Intermediate | [Others/DevOps_Engineer_behavioral.md](../Others/DevOps_Engineer_behavioral.md) |
| 337 | Describe a cross-functional team conflict and how you resolved it. | Intermediate | [Others/DevOps_Engineer_behavioral.md](../Others/DevOps_Engineer_behavioral.md) |
| 338 | How do you communicate technical issues to nontechnical stakeholders? | Intermediate | [Others/DevOps_Engineer_behavioral.md](../Others/DevOps_Engineer_behavioral.md) |
| 339 | How do you mentor junior DevOps engineers while delivering projects on time? | Intermediate | [Others/DevOps_Engineer_behavioral.md](../Others/DevOps_Engineer_behavioral.md) |
| 340 | Describe your experience with Docker Swarm. | Intermediate | [Rapidsoft/DevOps_Engineer.md](../Rapidsoft/DevOps_Engineer.md) |

## Build and artifact management

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 341 | What is Maven and what types of repositories does it use? | Beginner | [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md) |
| 342 | Explain the Maven build lifecycle. | Beginner | [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md); [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 343 | How do you use Nexus or Artifactory to store artifacts and dependencies? Explain JFrog repository types and use cases. | Intermediate | [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md); [TCS/DevOps_Engineer_1.md](../TCS/DevOps_Engineer_1.md) |
| 344 | What happens internally during a Maven build when dependencies are fetched from repositories? | Intermediate | [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |
| 345 | Explain pre-build, build and post-build stages and when to publish artifacts to Nexus or Artifactory. | Beginner | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| 346 | Explain the Maven release process. | Beginner | [NatWest_Group/DevOps_Engineer.md](../NatWest_Group/DevOps_Engineer.md) |
| 347 | What is the purpose of dependencyManagement in a Maven POM? | Beginner | [NatWest_Group/DevOps_Engineer.md](../NatWest_Group/DevOps_Engineer.md) |
| 348 | Where is pom.xml located in a Maven project? Explain the purpose of pom.xml. | Intermediate | [NatWest_Group/DevOps_Engineer.md](../NatWest_Group/DevOps_Engineer.md); [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md) |
| 349 | What is artifact management and which tools have you used? | Beginner | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 350 | What is JFrog Xray? | Beginner | [TCS/DevOps_Engineer_1.md](../TCS/DevOps_Engineer_1.md) |
| 351 | Compare a GitHub source repository with a JFrog artifact repository. | Beginner | [TCS/DevOps_Engineer_1.md](../TCS/DevOps_Engineer_1.md) |

## CI/CD and release engineering

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 352 | How do you build, test and deploy a containerized application to Kubernetes using GitHub Actions? | Intermediate | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 353 | Write a YAML pipeline to test and deploy from Dev to UAT. | Intermediate | [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md) |
| 354 | Explain pipeline types, variables, agents and parallel jobs. | Beginner | [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md) |
| 355 | Explain CI/CD briefly. | Beginner | [Accolite/DevOps_Engineer.md](../Accolite/DevOps_Engineer.md) |
| 356 | How do you design a CI/CD workflow from application source code through Dev, QA and Prod? | Advanced | [Alphadyne/DevOps_Engineer_1.md](../Alphadyne/DevOps_Engineer_1.md); [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md); [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md); [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md); [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md); [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md); [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md); [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md); [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md); [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md); [Others/DevOps_Engineer_10.md](../Others/DevOps_Engineer_10.md) |
| 357 | Explain the stages of a CI/CD pipeline. Explain the role of continuous integration and your end-to-end CI/CD process. | Intermediate | [Amazon/DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md); [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md); [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md); [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md); [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md); [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md); [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md); [Volkswagen_Group_Digital/DevOps_Engineer.md](../Volkswagen_Group_Digital/DevOps_Engineer.md); [Wikreate_Media/DevOps_Engineer.md](../Wikreate_Media/DevOps_Engineer.md); [Wipro/DevOps_Engineer_4.md](../Wipro/DevOps_Engineer_4.md); [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md); [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md) |
| 358 | Describe a CI/CD pipeline you built independently. | Intermediate | [BMW_TechWorks/DevOps_Engineer.md](../BMW_TechWorks/DevOps_Engineer.md); [Infosys/SRE.md](../Infosys/SRE.md) |
| 359 | How do you migrate a Git repository from GitHub to GitLab while preserving commit history? | Advanced | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md) |
| 360 | Which CI/CD tools have you used? | Intermediate | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md); [Infosys/SRE.md](../Infosys/SRE.md); [Intact_Green_Services/DevOps_Engineer.md](../Intact_Green_Services/DevOps_Engineer.md); [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md); [Persistent_Systems/DevOps_Engineer_4.md](../Persistent_Systems/DevOps_Engineer_4.md); [SquareOps/DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |
| 361 | What are best practices for pipeline as code in large distributed teams? | Beginner | [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md); [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| 362 | How do you dynamically provision ephemeral dev/test environments through pipelines? | Intermediate | [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 363 | What is an application pipeline? | Beginner | [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md) |
| 364 | Describe your experience with Databricks pipelines. | Intermediate | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| 365 | Describe your team size, support versus project work, responsibilities and QA/UAT pipelines. | Intermediate | [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md); [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md); [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md); [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md) |
| 366 | How do you ensure cost-efficient infrastructure autoscaling under heavy CI/CD workloads? | Intermediate | [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 367 | Where do you write and store pipeline YAML or code? | Intermediate | [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md) |
| 368 | How do you schedule a validated pipeline for a stage or main branch? | Intermediate | [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md) |
| 369 | How do you configure approval gates in a CD pipeline? | Intermediate | [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md); [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md) |
| 370 | Design a CI/CD pipeline for a Node.js application and justify your tool selection. | Advanced | [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md) |
| 371 | How do you monitor end-to-end SLA for a payments pipeline? | Intermediate | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 372 | What do you do when a production pipeline is blocked by missing approvals and stakeholders are unavailable? | Intermediate | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 373 | How do you configure job dependencies and prevent concurrent runs in GitHub Actions? Compare needs and concurrency. | Intermediate | [Marsh_McLennan/DevOps_Engineer.md](../Marsh_McLennan/DevOps_Engineer.md); [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 374 | How do you review a GitHub Actions workflow snippet for incorrect or missing steps? | Intermediate | [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md) |
| 375 | How do you handle parallel execution in CI/CD workflows? | Intermediate | [LTIMindtree/DevOps_Engineer_L2.md](../LTIMindtree/DevOps_Engineer_L2.md); [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md); [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 376 | How do you deploy a Python application on AWS using a Jenkins pipeline? | Intermediate | [LTIMindtree/DevOps_Engineer_4.md](../LTIMindtree/DevOps_Engineer_4.md) |
| 377 | Design an end-to-end CI/CD pipeline for ML models. | Advanced | [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md) |
| 378 | How do you troubleshoot a pipeline that fails only on Tuesdays despite no code changes? | Advanced | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| 379 | Describe specific pipeline optimizations that improved CI/CD efficiency by 60 percent (interviewer scenario). Variant: shorten a 45-minute pipeline. | Advanced | [Nice/SRE_2.md](../Nice/SRE_2.md); [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md); [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md) |
| 380 | How do you integrate automated testing into pipelines to ensure code quality? | Intermediate | [Nice/SRE_2.md](../Nice/SRE_2.md) |
| 381 | Describe the types of CI/CD pipelines you have worked on. | Intermediate | [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md) |
| 382 | Write a GitHub Actions or GitLab CI pipeline deploying three microservices in parallel. | Intermediate | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 383 | Configure pipeline triggers for specific branches, excluded branches and pull requests. | Intermediate | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 384 | How do you configure a manual trigger in GitHub Actions? | Intermediate | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 385 | What is a matrix strategy in GitHub Actions? | Beginner | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md); [Persistent_Systems/DevOps_Engineer_1.md](../Persistent_Systems/DevOps_Engineer_1.md) |
| 386 | Write a GitHub Actions workflow to build and push a Docker image; explain workflow steps and AWS integration. | Intermediate | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 387 | How would you respond to a developer requesting removal of slow code-quality checks from a pipeline? | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| 388 | Design reusable pipeline templates for 50 different applications. | Advanced | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 389 | Explain the structure of a GitHub Actions workflow file. | Beginner | [Others/DevOps_Engineer_6.md](../Others/DevOps_Engineer_6.md) |
| 390 | What is CyberArk and how do you integrate it into CI/CD pipelines? | Beginner | [Others/DevOps_Engineer_7.md](../Others/DevOps_Engineer_7.md) |
| 391 | How do you prioritize multiple critical issues during a CI/CD failure? | Intermediate | [Others/DevOps_Engineer_behavioral.md](../Others/DevOps_Engineer_behavioral.md) |
| 392 | Describe detecting and responding to a pipeline security vulnerability. | Intermediate | [Others/DevOps_Engineer_behavioral.md](../Others/DevOps_Engineer_behavioral.md) |
| 393 | How do you implement rollback capability in a CI/CD pipeline? Explain automatic rollback triggers and CI/CD versus Kubernetes responsibility. | Intermediate | [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md); [Sigmoid/DevOps_Engineer_1.md](../Sigmoid/DevOps_Engineer_1.md); [SquareOps/DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md) |
| 394 | Do you use separate pipelines for three environments or one shared pipeline? Write a Groovy build, test and deploy pipeline. | Intermediate | [Perfios/DevOps_Engineer.md](../Perfios/DevOps_Engineer.md) |
| 395 | How does caching work in GitHub Actions? | Intermediate | [Persistent_Systems/DevOps_Engineer_1.md](../Persistent_Systems/DevOps_Engineer_1.md) |
| 396 | What is GitHub Actions and how does it work? | Beginner | [Persistent_Systems/DevOps_Engineer_2.md](../Persistent_Systems/DevOps_Engineer_2.md) |
| 397 | Write a GitHub Actions workflow to build and test a Java Maven application, create a JAR artifact and upload it; where is the workflow stored? | Intermediate | [Persistent_Systems/DevOps_Engineer_4.md](../Persistent_Systems/DevOps_Engineer_4.md) |
| 398 | Explain GitLab CI rules and your GitLab experience. | Beginner | [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md) |
| 399 | How do you automate iOS builds in a CI/CD pipeline? | Intermediate | [SquareOps/DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md) |
| 400 | Design a CI/CD pipeline deploying to both cloud and on-premises servers. | Advanced | [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md) |
| 401 | How do you securely manage application environment variables in CI/CD? | Intermediate | [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md) |
| 402 | Describe CI/CD challenges, troubleshooting ownership and how you resolved them. | Advanced | [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md); [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md) |
| 403 | Explain pipeline steps for Angular, Java or .NET applications. | Beginner | [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md) |
| 404 | Explain the AWS architecture diagram involving CodePipeline, CodeBuild, CodeDeploy, CloudFormation and CloudWatch; original diagram not supplied. | Advanced | [TCS/SRE_1.md](../TCS/SRE_1.md) |
| 405 | How do you respond when credentials appear in CI/CD logs? | Intermediate | [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md) |
| 406 | How do you implement feature toggles in deployment pipelines? | Intermediate | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 407 | Which policies do you enforce in CI/CD pipelines? | Intermediate | [Wipro/DevOps_Engineer_4.md](../Wipro/DevOps_Engineer_4.md) |

## Databases and data services

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 408 | Given Customers(customer_id, customer_name) and Orders(order_id, customer_id, order_date, amount), write SQL to find customers with more than three orders in the last 90 days. | Intermediate | [Accolite/DevOps_Engineer.md](../Accolite/DevOps_Engineer.md) |
| 409 | How do you execute a playbook on all database servers except one? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 410 | How do you troubleshoot database logs that are not being written? | Advanced | [CGI/DevOps_Engineer.md](../CGI/DevOps_Engineer.md) |
| 411 | How do you handle database connections when a client application has no connection pooling? | Intermediate | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 412 | How do you perform zero-downtime database migrations in a distributed application? Variant: RDS migration with minimal downtime. Variant: migrate an on-premises PostgreSQL database to cloud; specify its default port. | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md); [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md); [Rapidsoft/DevOps_Engineer.md](../Rapidsoft/DevOps_Engineer.md); [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md) |
| 413 | Explain best practices for provisioning EC2, RDS and MongoDB resources, including database-specific considerations. | Intermediate | [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md) |
| 414 | What is MongoDB and how does replica-set high availability work? | Beginner | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 415 | How do you reclaim storage space from a MongoDB database dump? Clarify whether the goal is compression, filtering or database compaction. | Intermediate | [Publicis_Global_Delivery/DevOps_Engineer.md](../Publicis_Global_Delivery/DevOps_Engineer.md) |
| 416 | How do you restrict access to a database in a private subnet to authorized users? | Intermediate | [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md) |
| 417 | How do you detect data loss when switching back between databases after failover? How do you preserve writes during database failover? | Advanced | [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md); [Turning/Cloud_Engineer.md](../Turning/Cloud_Engineer.md) |
| 418 | How do frontend API requests reach the correct backend and database using host/path routing rather than only Kubernetes Services? | Intermediate | [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md) |
| 419 | Is etcd a SQL or NoSQL database and why? | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| 420 | How do you horizontally and vertically scale an RDS database? Explain the steps. | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |

## GCP and multicloud

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 421 | Compare AWS and GCP VPC architecture. | Advanced | [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md) |
| 422 | How do you migrate workloads from one GKE node pool to another? | Advanced | [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md) |
| 423 | What is Identity-Aware Proxy (IAP) in GCP? | Beginner | [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md) |
| 424 | Explain VPC connectivity in GCP (source wording: VPC connect). | Beginner | [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md) |
| 425 | How do you reduce Google Cloud Storage bucket costs? | Intermediate | [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md) |

## Git and source control

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 426 | Which Git commands do you use daily? | Intermediate | [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md); [Belcan/DevOps_Engineer.md](../Belcan/DevOps_Engineer.md); [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md) |
| 427 | What are git stash and git stash pop? | Beginner | [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md); [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md); [Belcan/DevOps_Engineer.md](../Belcan/DevOps_Engineer.md); [Wikreate_Media/DevOps_Engineer.md](../Wikreate_Media/DevOps_Engineer.md) |
| 428 | Explain your branching strategy, why it was chosen, how it supports environments, releases and hotfixes, and how you prevent merges from breaking a release branch. Explain branch-specific deployment, PR checks and approvals. Explain feature-branch triggers and developer-to-deployment workflow. What is Git and what branching strategy do you use? Include pipeline creation mechanism. | Intermediate | [Alphadyne/DevOps_Engineer_1.md](../Alphadyne/DevOps_Engineer_1.md); [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md); [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md); [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md); [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md); [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md); [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md); [LTIMindtree/DevOps_Engineer_3.md](../LTIMindtree/DevOps_Engineer_3.md); [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md); [NatWest_Group/DevOps_Engineer.md](../NatWest_Group/DevOps_Engineer.md); [Nice/SRE_2.md](../Nice/SRE_2.md); [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md); [SquareOps/DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md); [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md); [TCS/DevOps_Engineer_1.md](../TCS/DevOps_Engineer_1.md); [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md); [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md) |
| 429 | Compare git pull and git fetch, including their internal operations. | Beginner | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md); [Capgemini/DevOps_Engineer_1.md](../Capgemini/DevOps_Engineer_1.md); [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md); [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md); [Wikreate_Media/DevOps_Engineer.md](../Wikreate_Media/DevOps_Engineer.md) |
| 430 | Which Git commands stage, commit and push a locally modified file to a remote repository? | Intermediate | [Belcan/DevOps_Engineer.md](../Belcan/DevOps_Engineer.md) |
| 431 | What happens internally in the Git object database and index when git add runs? | Intermediate | [Capgemini/DevOps_Engineer_1.md](../Capgemini/DevOps_Engineer_1.md) |
| 432 | What is git cherry-pick and how do you use it? | Beginner | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md); [LTIMindtree/DevOps_Engineer_2.md](../LTIMindtree/DevOps_Engineer_2.md); [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md) |
| 433 | How do you resolve merge conflicts and inspect source and target commit history? How can conflict resolution be automated safely? Discuss automatic conflict resolution and its risks. | Intermediate | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md); [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md); [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md); [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md) |
| 434 | Compare Git merge and rebase; explain when to use rebase, with main and feature branch examples. | Beginner | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md); [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md); [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md); [LTIMindtree/DevOps_Engineer_2.md](../LTIMindtree/DevOps_Engineer_2.md); [Marsh_McLennan/DevOps_Engineer.md](../Marsh_McLennan/DevOps_Engineer.md); [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 435 | What is Git squash? | Beginner | [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md) |
| 436 | What is git checkout and how is it used? | Beginner | [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md) |
| 437 | Explain AWS CodeCommit workflow and the purpose of appspec.yml in deployment. | Beginner | [LTIMindtree/DevOps_Engineer_2.md](../LTIMindtree/DevOps_Engineer_2.md) |
| 438 | How do you recover a main branch lost after a force push and safely push the recovered branch to the remote? | Intermediate | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| 439 | Explain Git push and pull commands. | Beginner | [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md) |
| 440 | What are Git tags used for? | Beginner | [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md) |
| 441 | Explain types of Git branches and trunk-based development. | Beginner | [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md); [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| 442 | Compare git push --force-with-lease and --force. | Beginner | [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md) |
| 443 | How do you remove the last two Git commits, considering whether they have been shared? | Intermediate | [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md) |
| 444 | Which GitHub validations do you perform before and after a commit? | Intermediate | [Perfios/DevOps_Engineer.md](../Perfios/DevOps_Engineer.md) |
| 445 | What is a stale Git branch? | Beginner | [Persistent_Systems/DevOps_Engineer_1.md](../Persistent_Systems/DevOps_Engineer_1.md) |
| 446 | How do you extract all Git commits from the last three days? | Intermediate | [Publicis_Global_Delivery/DevOps_Engineer.md](../Publicis_Global_Delivery/DevOps_Engineer.md) |
| 447 | What are Git submodules and why are they used? | Beginner | [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md) |
| 448 | Compare git pull and git clone. | Beginner | [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md) |
| 449 | What is git merge? | Beginner | [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md) |
| 450 | How do you compare changes between two Git commits? | Intermediate | [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md) |
| 451 | How do you undo changes from one developer among ten contributors without removing unrelated commits? | Intermediate | [Turning/Cloud_Engineer.md](../Turning/Cloud_Engineer.md) |

## Linux, scripting and programming

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 452 | How does Python's GIL affect multithreaded web services and what alternatives exist? | Intermediate | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 453 | How do you schedule a task every 15 minutes using Windows PowerShell and Linux cron? | Intermediate | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 454 | Which Linux command changes file permissions? Explain Linux file permission types and Windows/Linux experience. | Intermediate | [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md); [TCS/SRE_1.md](../TCS/SRE_1.md) |
| 455 | Which Linux command mounts a filesystem? | Intermediate | [Accion_Labs/SRE.md](../Accion_Labs/SRE.md) |
| 456 | Write a script to validate an IPv4 address. | Intermediate | [Akamai/SRE.md](../Akamai/SRE.md) |
| 457 | How do you log into a Linux machine for the first time and troubleshoot failed access? | Advanced | [Akamai/SRE.md](../Akamai/SRE.md) |
| 458 | Where do you store a user's SSH public key to grant server access? | Intermediate | [Alphadyne/DevOps_Engineer_2.md](../Alphadyne/DevOps_Engineer_2.md) |
| 459 | Where are password hashes stored on modern Linux? | Intermediate | [Alphadyne/DevOps_Engineer_2.md](../Alphadyne/DevOps_Engineer_2.md) |
| 460 | Write a Python script to monitor a directory and print new filenames every minute. | Intermediate | [Accolite/DevOps_Engineer.md](../Accolite/DevOps_Engineer.md) |
| 461 | Compare Python sets and lists. | Beginner | [Accolite/DevOps_Engineer.md](../Accolite/DevOps_Engineer.md) |
| 462 | Write a Python function returning job IDs with FAILED status from a list of job-log dictionaries. | Intermediate | [Accolite/DevOps_Engineer.md](../Accolite/DevOps_Engineer.md) |
| 463 | What are the results of Python 5/2 and 5//2? | Beginner | [Akamai/SRE.md](../Akamai/SRE.md) |
| 464 | Describe scripting tools you have used and an automation you implemented. Describe your most recent script. | Intermediate | [Accion_Labs/SRE.md](../Accion_Labs/SRE.md); [CMT/SRE.md](../CMT/SRE.md); [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md); [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md); [Others/DevOps_Engineer_7.md](../Others/DevOps_Engineer_7.md); [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md); [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md); [Volkswagen_Group_Digital/DevOps_Engineer.md](../Volkswagen_Group_Digital/DevOps_Engineer.md) |
| 465 | What is a leap second in Linux and how can it affect systems? | Beginner | [Amadeus_Labs/SRE.md](../Amadeus_Labs/SRE.md) |
| 466 | How do you list and inspect Linux processes? How do you inspect processes without ps or top? | Intermediate | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md); [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| 467 | Explain the Linux boot sequence and what restarts during a reboot. | Beginner | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |
| 468 | How do you check system load in Linux? Explain load averages, their calculation and output format. | Intermediate | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md); [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md) |
| 469 | Where are Linux kernel logs stored? | Intermediate | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |
| 470 | How do you terminate a running Linux process? Compare kill and kill -9; how do you determine available signals? | Intermediate | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md); [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md); [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| 471 | Explain Linux machine or process states (source wording is ambiguous). | Beginner | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |
| 472 | What information does the Linux top command display? | Intermediate | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |
| 473 | Write a Python script to list running EC2 instances tagged PROD. | Intermediate | [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md) |
| 474 | Which Linux commands do you use to troubleshoot a system outage? | Advanced | [CMT/SRE.md](../CMT/SRE.md) |
| 475 | Write Python code to separate strings starting with a or b, using the example abc, vca, abc, bca. | Intermediate | [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md) |
| 476 | Write a script to monitor a directory and automatically copy new files to a remote server using SCP. | Intermediate | [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md) |
| 477 | Write a shell script to copy /nobackup from an Ubuntu VM to another VM using SSH key authentication. | Intermediate | [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md) |
| 478 | How do you automate AWS service backups using shell scripting and decide where to store backup logs? | Intermediate | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md) |
| 479 | Describe your Linux experience and installations performed. | Intermediate | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md) |
| 480 | Which Linux command reports the number of CPU cores? | Intermediate | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md) |
| 481 | What is cron and how is it used to schedule jobs? Write a cron expression for a scheduled job. | Beginner | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md); [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md); [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| 482 | How do you determine the size of a particular file in Linux? | Intermediate | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md) |
| 483 | What is stored in /var and /opt in Linux? | Beginner | [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| 484 | Write a script accepting test.log as an argument and saving error and warning matches into separate files. | Intermediate | [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| 485 | Explain metrics, logs and traces and the tools used for each. | Beginner | [Commonwealth_Bank/SRE_principal.md](../Commonwealth_Bank/SRE_principal.md) |
| 486 | Describe your experience writing Groovy scripts from scratch. | Intermediate | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md) |
| 487 | Describe automation scripts you wrote for cost optimization and measures to reduce infrastructure costs by 20%. | Advanced | [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md) |
| 488 | What is email signing and how is it used? | Beginner | [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md) |
| 489 | Which source code management tools have you used? | Intermediate | [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |
| 490 | What is hash-based deployment? (Source does not specify the mechanism.) | Beginner | [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |
| 491 | How do you enforce CPU and memory limits on a Linux machine? | Intermediate | [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md) |
| 492 | How do you disable SSH root login on a server? Specify the configuration file and path. | Intermediate | [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md) |
| 493 | Describe Python scripting use cases and tasks you implemented. | Intermediate | [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md); [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md); [Infosys/SRE.md](../Infosys/SRE.md); [Persistent_Systems/DevOps_Engineer_2.md](../Persistent_Systems/DevOps_Engineer_2.md); [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md) |
| 494 | Write a script to delete files older than ten days. Variant: find and delete files older than 30 days. | Intermediate | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md); [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md); [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md) |
| 495 | Compare hard and symbolic links in Linux; give the command to create a symbolic link. | Beginner | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md); [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md); [Qentelli_Solutions/DevOps_Engineer.md](../Qentelli_Solutions/DevOps_Engineer.md); [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| 496 | What is iptables in Linux? | Beginner | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md) |
| 497 | Explain how Linux servers connect to each other. | Beginner | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md) |
| 498 | Which Spring Boot starters have you used? | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 499 | Which serialization and deserialization frameworks have you used, and where do you register Avro schemas? | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 500 | Which Java concurrency APIs have you used, and how do you combine responses from three APIs? | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 501 | How can two candles be used to measure 45 minutes without cutting or measuring them? Source omits burn-duration assumptions. | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 502 | Write a script to monitor a service, restart it on failure and log the actions. | Intermediate | [LTIMindtree/DevOps_Engineer_L2.md](../LTIMindtree/DevOps_Engineer_L2.md); [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md) |
| 503 | What are Linux ulimits, and how do you fix a too many open files error? | Beginner | [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md) |
| 504 | What is the purpose of /proc in Linux? | Beginner | [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md) |
| 505 | What is sed used for, and how do you remove the first and last lines of a file with it? | Beginner | [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md) |
| 506 | Write Python code to find a missing file (source does not specify the expected filename set). | Intermediate | [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md) |
| 507 | How do you restart an HTTP service on a Linux VM? | Intermediate | [Netcracker/DevOps_Engineer.md](../Netcracker/DevOps_Engineer.md) |
| 508 | What is NFS and how is it used? | Beginner | [Netcracker/DevOps_Engineer.md](../Netcracker/DevOps_Engineer.md) |
| 509 | Describe whether your work is client-based or focused on deployment. | Intermediate | [Nice/SRE_2.md](../Nice/SRE_2.md) |
| 510 | Write a script to count processes running under the Linux user ubuntu. | Intermediate | [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md) |
| 511 | Explain why Istio is used with ingress and how Istio traffic mirroring works. | Beginner | [Oracle/DevOps_Engineer_2.md](../Oracle/DevOps_Engineer_2.md) |
| 512 | Compare Python lists and tuples. | Beginner | [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md); [TCS/SRE_1.md](../TCS/SRE_1.md); [Virtusa/Tech_Lead.md](../Virtusa/Tech_Lead.md) |
| 513 | Write Python code to reverse a string and slice it from index 0 to 4. Variants: reverse using a for loop; reverse without loops, slicing or built-in functions. | Intermediate | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md); [Sigmoid/DevOps_Engineer_1.md](../Sigmoid/DevOps_Engineer_1.md); [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md); [Virtusa/Tech_Lead.md](../Virtusa/Tech_Lead.md) |
| 514 | Create a custom Python module that prints Hello, World. | Intermediate | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 515 | Explain inheritance in Python. | Beginner | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 516 | Reverse the words from a given list using Python. | Intermediate | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 517 | Remove the first duplicate element from a Python list. | Intermediate | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 518 | What are Python decorators? | Beginner | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 519 | How do you mount and unmount a filesystem in Linux? | Intermediate | [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md) |
| 520 | How do you create a Linux user without SSH access? | Intermediate | [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md) |
| 521 | Write a shell script to record names of newly created files in a directory into another file. | Intermediate | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 522 | Write a script to compress logs older than 30 days and delete logs older than 90 days; schedule daily with cron. | Intermediate | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 523 | Which Linux commands show CPU details, network details and traffic flows? | Intermediate | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 524 | Write a Bash script for log analysis, including total line count and count of ERR matches. | Intermediate | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 525 | Which Linux commands do you commonly use? | Intermediate | [Others/DevOps_Engineer_10.md](../Others/DevOps_Engineer_10.md) |
| 526 | What are webhooks and where have you used them? | Beginner | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 527 | Why might a filesystem with 50% space usage refuse writes when df -ih shows full inode usage? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 528 | What is a zombie process in Linux? | Beginner | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 529 | Write a script to rename all .txt files by appending the current date. | Intermediate | [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md) |
| 530 | Describe a Linux root cause analysis you performed. | Advanced | [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md) |
| 531 | How do you identify IAM users with access keys unused for over 90 days? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 532 | How do you recover SSH access when locked out without root access? | Intermediate | [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md) |
| 533 | How do you extend /opt by 50 GB using LVM without downtime? | Intermediate | [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md) |
| 534 | Write a shell script to sum integers from 1 through 100. | Intermediate | [Perfios/DevOps_Engineer.md](../Perfios/DevOps_Engineer.md) |
| 535 | Write a shell script accepting integer N and printing a triangular pattern of consecutive numbers, reversing each row and increasing row length by one. | Intermediate | [Perfios/DevOps_Engineer.md](../Perfios/DevOps_Engineer.md) |
| 536 | Which SonarQube edition have you used and which application languages did you scan? | Intermediate | [Persistent_Systems/DevOps_Engineer_4.md](../Persistent_Systems/DevOps_Engineer_4.md) |
| 537 | Write a shell script to back up logs from the last seven days and remove older logs. | Intermediate | [Qentelli_Solutions/DevOps_Engineer.md](../Qentelli_Solutions/DevOps_Engineer.md) |
| 538 | How do you troubleshoot a user unable to connect through SSH? | Advanced | [Qentelli_Solutions/DevOps_Engineer.md](../Qentelli_Solutions/DevOps_Engineer.md) |
| 539 | Find the length of the longest substring without repeated characters in Python (abcabcbb -> 3, bbbbb -> 1, pwwkew -> 3). | Intermediate | [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md) |
| 540 | Find and replace a name in a file using Bash or Python. | Intermediate | [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md) |
| 541 | Explain Linux commands finger, comm, netstat, jq, yq, at, atq, shuf, lsblk, less, last, nc, mtr, iftop, lsof, blkid, mkfs and nice. | Intermediate | [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md) |
| 542 | Compare single ampersand and double ampersand in shell scripting. | Beginner | [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md) |
| 543 | What is search in Python? Clarify whether re.search is intended. | Beginner | [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md) |
| 544 | Compare shallow copy and deep copy in Python. | Beginner | [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md) |
| 545 | Compare find and sed in Linux. | Beginner | [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md) |
| 546 | What is monkey patching in Python? | Beginner | [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md) |
| 547 | How do you check available space on a Linux mount point? | Intermediate | [TCS/DevOps_Engineer_1.md](../TCS/DevOps_Engineer_1.md) |
| 548 | What are Python libraries? | Beginner | [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md) |
| 549 | How do you assign and print a variable in Bash? | Intermediate | [TCS/SRE_1.md](../TCS/SRE_1.md) |
| 550 | How do you monitor Linux system performance? | Intermediate | [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md) |
| 551 | How do you diagnose a Python program failing due to memory issues? | Intermediate | [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md) |
| 552 | Write a script to check external API reachability before sending a request. | Intermediate | [Turning/Cloud_Engineer.md](../Turning/Cloud_Engineer.md) |
| 553 | Is Linux an operating system or a kernel? Explain the distinction. | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| 554 | Explain the Linux filesystem hierarchy. | Beginner | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| 555 | What types of variables exist in Linux shell environments? | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |

## Monitoring, observability and SRE

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 556 | What types of alerts are available in Dynatrace? | Intermediate | [Wipro/DevOps_Engineer_4.md](../Wipro/DevOps_Engineer_4.md) |
| 557 | How do you install and use Dynatrace OneAgent? | Intermediate | [Wipro/DevOps_Engineer_4.md](../Wipro/DevOps_Engineer_4.md); [NatWest_Group/DevOps_Engineer.md](../NatWest_Group/DevOps_Engineer.md) |
| 558 | Describe a project where Docker, Grafana, Prometheus and CI/CD were critical. | Intermediate | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 559 | Compare SRE and DevOps. | Beginner | [AMEX/DevOps_Engineer.md](../AMEX/DevOps_Engineer.md); [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md) |
| 560 | Define SLA, SLO and SLI and explain their importance. | Beginner | [AMEX/DevOps_Engineer.md](../AMEX/DevOps_Engineer.md); [Accion_Labs/SRE.md](../Accion_Labs/SRE.md); [Infosys/SRE.md](../Infosys/SRE.md); [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md); [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md) |
| 561 | Which monitoring agents have you deployed and for which customers? | Intermediate | [AMEX/DevOps_Engineer.md](../AMEX/DevOps_Engineer.md); [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| 562 | Compare monitoring and observability. | Beginner | [Accion_Labs/SRE.md](../Accion_Labs/SRE.md); [Commonwealth_Bank/SRE_principal.md](../Commonwealth_Bank/SRE_principal.md); [Infosys/SRE.md](../Infosys/SRE.md); [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md) |
| 563 | Describe your alerting, logging and incident resolution experience. | Intermediate | [Altimetrik/SRE.md](../Altimetrik/SRE.md); [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
| 564 | Which observability tools and dashboards have you used or created? Include configured Grafana alerts and monitored metrics. | Intermediate | [Altimetrik/SRE.md](../Altimetrik/SRE.md); [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md); [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md); [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md); [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md); [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md); [Infosys/SRE.md](../Infosys/SRE.md); [Nice/SRE_1.md](../Nice/SRE_1.md); [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md) |
| 565 | How do you configure dashboards and alerts using the four golden signals? | Intermediate | [Altimetrik/SRE.md](../Altimetrik/SRE.md) |
| 566 | What is an error budget and how do you use SLO-based learning and alerting? | Beginner | [Altimetrik/SRE.md](../Altimetrik/SRE.md); [Infosys/SRE.md](../Infosys/SRE.md) |
| 567 | How do you implement blameless postmortems and reduce recurring critical incidents? | Intermediate | [Altimetrik/SRE.md](../Altimetrik/SRE.md) |
| 568 | What automation have you implemented to reduce MTTR? | Intermediate | [Altimetrik/SRE.md](../Altimetrik/SRE.md) |
| 569 | What observability capabilities are needed for an application, including monitoring, alerting, logging and remediation? | Intermediate | [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md) |
| 570 | What proactive monitoring solutions have you implemented? | Intermediate | [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md) |
| 571 | Explain observability architecture and how it supports site reliability. | Advanced | [Commonwealth_Bank/SRE_principal.md](../Commonwealth_Bank/SRE_principal.md) |
| 572 | Which metrics do you monitor using Prometheus? | Intermediate | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |
| 573 | How do you integrate Grafana with Prometheus? | Intermediate | [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md); [HCL/DevOps_Engineer_software.md](../HCL/DevOps_Engineer_software.md) |
| 574 | How do you prioritize hundreds of production alerts using customer-defined thresholds? | Intermediate | [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md) |
| 575 | How do you use monitoring tools to optimize infrastructure costs? | Advanced | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| 576 | How are logs segregated in an ELK stack? | Intermediate | [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md) |
| 577 | Explain Prometheus, Grafana and Loki and their respective roles. | Beginner | [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md); [Others/DevOps_Engineer_7.md](../Others/DevOps_Engineer_7.md) |
| 578 | What is Kibana and how do you set it up? | Beginner | [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
| 579 | How does Prometheus collect metrics and how do you configure it to monitor Kubernetes clusters? | Intermediate | [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md); [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md); [Netcracker/DevOps_Engineer.md](../Netcracker/DevOps_Engineer.md) |
| 580 | What data sources do Grafana and Kibana use? | Intermediate | [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
| 581 | How do you configure and receive monitoring alerts? Explain custom alert creation. | Intermediate | [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md); [LTIMindtree/DevOps_Engineer_L2.md](../LTIMindtree/DevOps_Engineer_L2.md); [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md); [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md) |
| 582 | What are Elasticsearch indices in Kibana? | Beginner | [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
| 583 | How do you respond to disk and CPU alerts? | Intermediate | [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
| 584 | How do you set up Prometheus dashboards and configure Grafana alerts? Explain Prometheus and Grafana installation and CPU metric monitoring in Grafana. | Intermediate | [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md); [Nice/SRE_1.md](../Nice/SRE_1.md); [Others/SRE.md](../Others/SRE.md) |
| 585 | Which agents and components are typically installed with Prometheus and what does each do? | Intermediate | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| 586 | Explain EFK/ELK components, log filtering and Elasticsearch indexing. Describe ELK setup and collection agents. | Beginner | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md); [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md); [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md) |
| 587 | What are your strongest DevOps/SRE skills and which technologies do you want to focus on next? | Beginner | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| 588 | Write a Python script to check disk usage and send an alert above a threshold. Variant: at 80% usage, log details and email an alert. | Intermediate | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md); [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md) |
| 589 | Why do you use Prometheus and where have you deployed it? | Intermediate | [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md) |
| 590 | Design a three-tier microservices architecture, selecting tools, database, orchestration (Docker Swarm or Kubernetes), load balancing, reverse proxy, DNS, TLS, CI/CD, image updates and alerting. Explain security considerations for a highly available three-tier application. Compare managed databases versus StatefulSets and static frontend hosting versus pods; justify IP sizing and security. Design a microservices estate with service mesh and load balancing. | Advanced | [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md); [Oracle/DevOps_Engineer_2.md](../Oracle/DevOps_Engineer_2.md); [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md); [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md); [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md); [SquareOps/DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md); [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md) |
| 591 | How do you troubleshoot excessive Prometheus memory growth? | Advanced | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| 592 | How do you configure a Grafana dashboard? | Intermediate | [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md); [Others/DevOps_Engineer_2.md](../Others/DevOps_Engineer_2.md) |
| 593 | How do you create extensions or plugins in Grafana? | Intermediate | [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md) |
| 594 | Parse timestamped logs and alert when an identical error occurs more than three times; source timeout example is inconsistent with threshold. | Intermediate | [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md) |
| 595 | Write a PromQL expression to alert when any node CPU usage exceeds 80%. | Intermediate | [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md) |
| 596 | Configure an alert when CPU usage exceeds 90% for five minutes and running pod count is below five; specify metric scope. | Intermediate | [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md) |
| 597 | Write a YAML snippet showing how Kibana connects to Elasticsearch. | Intermediate | [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md) |
| 598 | How do you investigate user complaints when monitoring metrics show healthy systems? | Intermediate | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| 599 | How do you design alerts to avoid false positives, noise and alert fatigue? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| 600 | What is Nagios and how do you integrate Jenkins with it? | Beginner | [TCS/DevOps_Engineer_1.md](../TCS/DevOps_Engineer_1.md) |
| 601 | How can AI assist with cloud infrastructure monitoring? | Intermediate | [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md) |

## Networking and traffic

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 602 | How do you check firewall protection? | Intermediate | [Akamai/SRE.md](../Akamai/SRE.md) |
| 603 | Explain software architecture components including load balancers, web servers, application servers, databases and integrations. | Advanced | [Altimetrik/SRE.md](../Altimetrik/SRE.md); [Amazon/DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md); [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md); [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md); [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md) |
| 604 | What happens behind the scenes when you enter google.com in a browser? Draw the network request flow for www.clarify.com. | Intermediate | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md); [Commonwealth_Bank/SRE_principal.md](../Commonwealth_Bank/SRE_principal.md); [F5/Associate_Consultant.md](../F5/Associate_Consultant.md); [Perfios/DevOps_Engineer.md](../Perfios/DevOps_Engineer.md); [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md) |
| 605 | Under what circumstances does an application return HTTP 503, and how do you troubleshoot it? | Advanced | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md); [CTS/DevOps_Engineer_1.md](../CTS/DevOps_Engineer_1.md) |
| 606 | What is DNS? | Beginner | [CMT/SRE.md](../CMT/SRE.md); [Commonwealth_Bank/SRE_principal.md](../Commonwealth_Bank/SRE_principal.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 607 | Compare TCP and UDP. | Beginner | [CMT/SRE.md](../CMT/SRE.md) |
| 608 | How do you troubleshoot a web application outage when networking and ports are already verified? Include web server service status, memory, DNS and TLS checks. | Advanced | [CTS/DevOps_Engineer_1.md](../CTS/DevOps_Engineer_1.md) |
| 609 | Explain HTTP request headers and HTTP methods. | Beginner | [F5/Associate_Consultant.md](../F5/Associate_Consultant.md) |
| 610 | Explain the SSL/TLS handshake. | Beginner | [F5/Associate_Consultant.md](../F5/Associate_Consultant.md); [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md); [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 611 | Explain DNS resolution step by step on a new system without cached records. | Beginner | [F5/Associate_Consultant.md](../F5/Associate_Consultant.md) |
| 612 | Explain DNS A, AAAA, MX and CNAME records (source says AAA). | Beginner | [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md); [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md); [Orion_Innovation/DevOps_Engineer.md](../Orion_Innovation/DevOps_Engineer.md); [Sapient/DevOps_Engineer.md](../Sapient/DevOps_Engineer.md) |
| 613 | How does DNS failover work when one IP address becomes unreachable? | Advanced | [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md) |
| 614 | How do you extract HTTP 200 status entries from a log file? | Intermediate | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| 615 | How do you troubleshoot external HTTP 403 errors when internal users can access the application? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 616 | How do you troubleshoot HTTP 502 errors affecting half of canary traffic? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 617 | How do you troubleshoot an Application Gateway returning HTTP 404 when backend services are healthy? | Advanced | [LTIMindtree/DevOps_Engineer_3.md](../LTIMindtree/DevOps_Engineer_3.md) |
| 618 | How do you create TLS certificates covering multiple subdomains? | Intermediate | [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md) |
| 619 | What is an API? Explain HTTP 501 and 504 errors. How do you debug client-reported HTTP 504 Gateway Timeout errors? | Beginner | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md); [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 620 | Explain DNS TTL, how it works and when to use it. | Beginner | [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md) |
| 621 | How do you obtain and renew TLS certificates using Certbot, Let's Encrypt or AWS certificate services? | Intermediate | [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md) |
| 622 | How does global server load balancing (GSLB) work? | Intermediate | [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md) |
| 623 | Compare HTTP and HTTPS. | Beginner | [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md) |
| 624 | How do you associate a domain name with an application service and create DNS records? Describe DNS usage in your project. | Intermediate | [Sapient/DevOps_Engineer.md](../Sapient/DevOps_Engineer.md) |
| 625 | Where do you store Application Gateway TLS certificates? | Intermediate | [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md) |
| 626 | What is a custom DNS resolver and how do you configure it? | Beginner | [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md) |
| 627 | How do you integrate a global load balancer with Kubernetes? | Intermediate | [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md); [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| 628 | How do you calculate CIDR membership? Test 10.11.7.44 in 10.11.0.0/16 and 10.11.44.76 in 10.1.0.0/16; explain /32. | Intermediate | [SquareOps/DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md) |
| 629 | Describe the request flow from a website URL through DNS and load balancing to an ECS Fargate task. | Intermediate | [Virtusa/Tech_Lead.md](../Virtusa/Tech_Lead.md) |
| 630 | How do you troubleshoot an unavailable EC2 application behind a load balancer? | Advanced | [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md) |
| 631 | How do you troubleshoot HTTP 403, 404 and 503 errors when Kubernetes pods are running? | Advanced | [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md) |
| 632 | How do you configure AWS DNS subdomains for a domain registered with a third-party registrar? | Intermediate | [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md) |
| 633 | How do you troubleshoot a load balancer that does not accept HTTPS? Distinguish HTTP-to-HTTPS redirection from TLS termination and certificate requirements. | Advanced | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |

## Security and access management

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 634 | Write a playbook to install Nginx, start the service and enable it at boot; explain how to manage secrets. | Intermediate | [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md) |
| 635 | Compare site-to-site VPN and ExpressRoute, including security, cost and banking-sector budget constraints. | Beginner | [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md) |
| 636 | Should Spring Boot Actuator endpoints be accessible without authentication? | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 637 | How do you configure passwordless authentication between two servers? | Intermediate | [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md) |
| 638 | How do you assess security of third-party GitHub Marketplace actions? | Intermediate | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 639 | What is an OpenShift pull secret? | Beginner | [Others/DevOps_Engineer_14.md](../Others/DevOps_Engineer_14.md) |
| 640 | Describe organizational password security best practices. | Intermediate | [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md) |
| 641 | How do you safely identify and remove overly permissive inline IAM user policies containing wildcards? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 642 | How do you troubleshoot unavailable secrets when a Vault pod fails? | Advanced | [Wipro/DevOps_Engineer_1.md](../Wipro/DevOps_Engineer_1.md) |
| 643 | Which security policies should be implemented in a service mesh? | Advanced | [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md) |

## Historical review log

Reviewed paths: AMEX/DevOps_Engineer.md, Accenture/DevOps_Engineer.md, Accion_Labs/SRE.md, Accolite/DevOps_Engineer.md, Akamai/SRE.md, Alphadyne/DevOps_Engineer_1.md, Alphadyne/DevOps_Engineer_2.md, Altimetrik/SRE.md. Accenture contained technology-scope questions only; no additional-topic entries selected. Existing technical questions remain in the original seven categories. Further review pending.

Reviewed paths: Amadeus_Labs/SRE.md, Amazon/DevOps_Consultant_1.md, Amazon/DevOps_Consultant_2.md, Arrise_Solutions/DevOps_Engineer.md, Aspire/DevOps_Engineer.md, BMW_TechWorks/DevOps_Engineer.md, Belcan/DevOps_Engineer.md, Blue_Yonder/DevOps_Engineer.md. Six existing rows received additional source references; stash/pop variant consolidated. Linux states wording retained as ambiguous. Technical questions already represented in the original categories were not intentionally repeated; cross-category overlap remains subject to final audit.

Reviewed paths: CGI/DevOps_Engineer.md, CMT/SRE.md, CTS/DevOps_Engineer_1.md, CTS/DevOps_Engineer_2.md, CTS/DevOps_Engineer_3.md, Capgemini/DevOps_Engineer_1.md, Capgemini/DevOps_Engineer_2.md, Capgemini/DevOps_Engineer_3.md. Ten existing entries received additional references. Related Ansible variants consolidated; ambiguous encrypted MySQL dump wording retained. Questions already represented in the original seven categories were not intentionally repeated. Final cross-category audit pending.

Reviewed paths: Cisco/DevOps_Engineer.md, Commonwealth_Bank/SRE_principal.md, Deloitte/DevOps_Engineer_1.md, Deloitte/DevOps_Engineer_2.md, Deloitte/DevOps_Engineer_3.md, Deloitte/DevOps_Engineer_4.md, EPAM/DevOps_Engineer_1.md, EPAM/DevOps_Engineer_2.md. 9 existing rows received additional references. Source IP examples retained with notation caveat; EPAM's apparent 'vat' typo interpreted as /var. Technical questions already represented in the original seven categories were not intentionally repeated; final cross-category audit pending.

Reviewed paths: EPAM/DevOps_Engineer_3.md, EXL_Service/DevOps_Engineer.md, EY/DevOps_Engineer_1.md, EY/DevOps_Engineer_2.md, Elixr_Labs/DevOps_Engineer.md, Emphasis/DevOps_Engineer_1.md, Emphasis/DevOps_Engineer_2.md, Encora/DevOps_Engineer.md. 11 existing rows received additional references. Ambiguous migration and hash-based deployment wording retained. Cross-category overlap and completeness remain subject to final audit.

Reviewed paths: F5/Associate_Consultant.md, Five9/DevOps_Engineer.md, Flentas/DevOps_Engineer.md, HCL/DevOps_Engineer_1.md, HCL/DevOps_Engineer_2.md, HCL/DevOps_Engineer_3.md, HCL/DevOps_Engineer_software.md, Hexaware/DevOps_Engineer.md. 9 existing rows received additional references. DNS AAA interpreted as AAAA with source caveat; PUT scenario retains resource-identity ambiguity. HCL Engineer 3 contained AWS/Kubernetes scope questions; no additional entries selected. Cross-category overlap and completeness remain subject to final audit.

Reviewed paths: IBM/Cloud_Engineer.md, IBM/DevOps_Engineer_1.md, IBM/DevOps_Engineer_2.md, IBM/DevOps_Engineer_3.md, ITC_Infotech/DevOps_Engineer.md, Infinite_Solutions/DevOps_Engineer.md, Infosys/DevOps_Engineer_1.md, Infosys/DevOps_Engineer_2.md. 18 existing rows received additional references or variants. PaaS source is nonspecific; retained as a topic prompt. Kubernetes DR reference consolidated into existing DR question. Cross-category completeness and semantic deduplication remain subject to final audit.

Reviewed paths: Infosys/DevOps_Engineer_3.md, Infosys/SRE.md, Intact_Green_Services/DevOps_Engineer.md, JPMorgan/DevOps_Engineer_1.md, JPMorgan/DevOps_Engineer_senior.md, JPMorgan/DevOps_SRE.md, Koerber_Pharma/DevOps_Engineer.md, LTIMindtree/DevOps_Engineer_1.md. 16 existing rows received additional references. Candle puzzle lacks burn-duration assumptions; retained with caveat. Cross-category overlap and completeness remain subject to final audit.

Reviewed paths: LTIMindtree/DevOps_Engineer_2.md, LTIMindtree/DevOps_Engineer_3.md, LTIMindtree/DevOps_Engineer_4.md, LTIMindtree/DevOps_Engineer_L2.md, L_and_T/DevOps_Engineer.md, Marsh_McLennan/DevOps_Engineer.md, Moodys/MLOps_Engineer.md, Morgan_Stanley/Release_Engineer.md. 15 existing rows received additional references or variants. Missing-file coding prompt retained with source ambiguity. MLOps and Azure-specific variants included; technical overlap and exhaustive coverage remain subject to final audit.

Reviewed paths: NPCI/DevOps_Engineer.md, NUOS_INFO_Systems/DevOps_Engineer.md, NatWest_Group/DevOps_Engineer.md, Netcracker/DevOps_Engineer.md, Nextturn/DevOps_Engineer.md, Nice/SRE_1.md, Nice/SRE_2.md, Nisum_Technologies/DevOps_Engineer.md. 16 existing rows received additional references or variants. NPCI questions fall within Docker and Kubernetes scope; no additional rows selected. Nisum scraper and content/tuple wording retained with caveats. Cross-category completeness and semantic deduplication remain subject to final audit.

Reviewed paths: Nitor_Infotech/DevOps_Engineer.md, OPT_IT/DevOps_Engineer.md, One2N/DevOps_Engineer.md, Optum/DevOps_Engineer.md, Oracle/DevOps_Engineer.md, Oracle/DevOps_Engineer_2.md, Orion_Innovation/DevOps_Engineer.md, Others/Cloud_Administrator_senior.md. 11 existing rows received additional references or variants. SCP acronym retained with ambiguity caveat. Optum questions classified within AWS and Terraform scope; no additional rows selected. Three-tier design follow-ups grouped into one study entry. Cross-category completeness and semantic deduplication remain subject to final audit.

Reviewed paths: Others/Cloud_Engineer.md, Others/DevOps_Engineer_1.md, Others/DevOps_Engineer_10.md, Others/DevOps_Engineer_11.md, Others/DevOps_Engineer_12.md, Others/DevOps_Engineer_13.md, Others/DevOps_Engineer_14.md, Others/DevOps_Engineer_15.md. 20 existing rows received additional references. Related variants grouped; RDS 95 percent metric and bare-metal/storage prompts retained with caveats. Technical questions within original seven categories were generally left there without a fresh question-by-question coverage check. Cross-category completeness and semantic deduplication remain subject to final audit.

Reviewed paths: Others/DevOps_Engineer_16.md, Others/DevOps_Engineer_2.md, Others/DevOps_Engineer_3.md, Others/DevOps_Engineer_4.md, Others/DevOps_Engineer_5.md, Others/DevOps_Engineer_6.md, Others/DevOps_Engineer_7.md, Others/DevOps_Engineer_8.md. 15 existing rows received additional references or variants. AKS scheduling scenario preserves original quantities; actual scheduling depends on allocatable resources and requests. AWS/Kubernetes/Terraform/Jenkins core questions generally left in original categories without fresh question-by-question verification. Cross-category completeness and semantic deduplication remain subject to final audit.

Reviewed paths: Others/DevOps_Engineer_9.md, Others/DevOps_Engineer_behavioral.md, Others/SRE.md, Perfios/DevOps_Engineer.md, Persistent_Systems/DevOps_Engineer_1.md, Persistent_Systems/DevOps_Engineer_2.md, Persistent_Systems/DevOps_Engineer_3.md, Persistent_Systems/DevOps_Engineer_4.md. 14 existing rows received additional references or variants. User access prompt lacks platform details; Python samples mentioned but not supplied in source. Core seven-category questions generally left in existing categories without fresh coverage verification. Cross-category completeness and semantic deduplication remain subject to final audit.

Reviewed paths: Plansource_ValueLabs/DevOps_Engineer.md, Publicis_Global_Delivery/DevOps_Engineer.md, Qburst/DevOps_Engineer.md, Qentelli_Solutions/DevOps_Engineer.md, Rapidsoft/DevOps_Engineer.md, RelevantZ/DevOps_Engineer.md, SAP/DevOps_Engineer.md, Sapient/DevOps_Engineer.md. 12 existing rows received additional references or variants. PDP and iteration limit retained as ambiguous source prompts. Core seven-category questions generally left in existing categories without fresh question-by-question verification; comprehensive deduplication and coverage audit pending.

Reviewed paths: Sigmoid/DevOps_Engineer_1.md, Sigmoid/DevOps_Engineer_2.md, Sigmoid/DevOps_Engineer_3.md, Sigmoid/DevOps_Engineer_4.md, Sonata_Software/DevOps_Engineer_1.md, Sonata_Software/DevOps_Engineer_2.md, Sony/DevOps_Engineer.md, SquareOps/DevOps_Engineer.md. 16 existing rows received additional references or variants. Original log example has inconsistent timeout counts; retained with caveat. Core seven-category questions generally left in existing categories without fresh question-by-question verification; comprehensive deduplication and coverage audit pending.

Reviewed paths: Syncortex/Release_Engineer.md, Synechron/DevOps_Engineer_1.md, Synechron/DevOps_Engineer_2.md, Synechron/DevOps_Engineer_3.md, TCS/DevOps_Engineer_1.md, TCS/DevOps_Engineer_2.md, TCS/SRE_1.md, TCS/SRE_2.md. 28 existing rows received additional references or variants. Ambiguous release_on and state file interpreter terms retained; architecture diagram unavailable in source. TCS SRE 2 contains core Docker, Kubernetes and Terraform questions; these were generally left in existing categories without fresh question-by-question verification. Comprehensive deduplication and coverage audit pending.

Reviewed paths: Techdome/DevOps_Engineer.md, Turning/Cloud_Engineer.md, UST/Cloud_Platform_Engineer.md, Verizon/DevOps_Engineer.md, Virtusa/Tech_Lead.md, Volkswagen_Group_Digital/DevOps_Engineer.md, Wikreate_Media/DevOps_Engineer.md, Wipro/DevOps_Engineer_1.md. 20 existing rows received additional references or variants. Techdome contains core technology questions only; core questions generally left in existing categories without fresh question-level verification. Selected technical variants retained for coverage review; comprehensive deduplication and coverage audit pending.

Reviewed paths: Wipro/DevOps_Engineer_2.md, Wipro/DevOps_Engineer_3.md, Wipro/DevOps_Engineer_4.md, Wipro/DevOps_Engineer_5.md, ZS_Associates/DevOps_Engineer.md, Zensar/DevOps_Engineer.md, ZopSmart/DevOps_Engineer.md. 9 existing rows received additional references or variants. Initial seed entries already cover many Wipro, Zensar and ZopSmart prompts. Core technology prompts generally left in existing categories without fresh question-level verification. File review pass complete; exhaustive question coverage, semantic deduplication and attribution audit remain pending.

## Complete original interview source index

- [AMEX/DevOps_Engineer.md](../AMEX/DevOps_Engineer.md)
- [Accenture/DevOps_Engineer.md](../Accenture/DevOps_Engineer.md)
- [Accion_Labs/SRE.md](../Accion_Labs/SRE.md)
- [Accolite/DevOps_Engineer.md](../Accolite/DevOps_Engineer.md)
- [Akamai/SRE.md](../Akamai/SRE.md)
- [Alphadyne/DevOps_Engineer_1.md](../Alphadyne/DevOps_Engineer_1.md)
- [Alphadyne/DevOps_Engineer_2.md](../Alphadyne/DevOps_Engineer_2.md)
- [Altimetrik/SRE.md](../Altimetrik/SRE.md)
- [Amadeus_Labs/SRE.md](../Amadeus_Labs/SRE.md)
- [Amazon/DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md)
- [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md)
- [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md)
- [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md)
- [BMW_TechWorks/DevOps_Engineer.md](../BMW_TechWorks/DevOps_Engineer.md)
- [Belcan/DevOps_Engineer.md](../Belcan/DevOps_Engineer.md)
- [Blue_Yonder/DevOps_Engineer.md](../Blue_Yonder/DevOps_Engineer.md)
- [CGI/DevOps_Engineer.md](../CGI/DevOps_Engineer.md)
- [CMT/SRE.md](../CMT/SRE.md)
- [CTS/DevOps_Engineer_1.md](../CTS/DevOps_Engineer_1.md)
- [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md)
- [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md)
- [Capgemini/DevOps_Engineer_1.md](../Capgemini/DevOps_Engineer_1.md)
- [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md)
- [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md)
- [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md)
- [Commonwealth_Bank/SRE_principal.md](../Commonwealth_Bank/SRE_principal.md)
- [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md)
- [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md)
- [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md)
- [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md)
- [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md)
- [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md)
- [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md)
- [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md)
- [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md)
- [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md)
- [Elixr_Labs/DevOps_Engineer.md](../Elixr_Labs/DevOps_Engineer.md)
- [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md)
- [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md)
- [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md)
- [F5/Associate_Consultant.md](../F5/Associate_Consultant.md)
- [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md)
- [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md)
- [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md)
- [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md)
- [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md)
- [HCL/DevOps_Engineer_software.md](../HCL/DevOps_Engineer_software.md)
- [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md)
- [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md)
- [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md)
- [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md)
- [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md)
- [ITC_Infotech/DevOps_Engineer.md](../ITC_Infotech/DevOps_Engineer.md)
- [Infinite_Solutions/DevOps_Engineer.md](../Infinite_Solutions/DevOps_Engineer.md)
- [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md)
- [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md)
- [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md)
- [Infosys/SRE.md](../Infosys/SRE.md)
- [Intact_Green_Services/DevOps_Engineer.md](../Intact_Green_Services/DevOps_Engineer.md)
- [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md)
- [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md)
- [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md)
- [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md)
- [LTIMindtree/DevOps_Engineer_1.md](../LTIMindtree/DevOps_Engineer_1.md)
- [LTIMindtree/DevOps_Engineer_2.md](../LTIMindtree/DevOps_Engineer_2.md)
- [LTIMindtree/DevOps_Engineer_3.md](../LTIMindtree/DevOps_Engineer_3.md)
- [LTIMindtree/DevOps_Engineer_4.md](../LTIMindtree/DevOps_Engineer_4.md)
- [LTIMindtree/DevOps_Engineer_L2.md](../LTIMindtree/DevOps_Engineer_L2.md)
- [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md)
- [Marsh_McLennan/DevOps_Engineer.md](../Marsh_McLennan/DevOps_Engineer.md)
- [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md)
- [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md)
- [NPCI/DevOps_Engineer.md](../NPCI/DevOps_Engineer.md)
- [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md)
- [NatWest_Group/DevOps_Engineer.md](../NatWest_Group/DevOps_Engineer.md)
- [Netcracker/DevOps_Engineer.md](../Netcracker/DevOps_Engineer.md)
- [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md)
- [Nice/SRE_1.md](../Nice/SRE_1.md)
- [Nice/SRE_2.md](../Nice/SRE_2.md)
- [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md)
- [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md)
- [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md)
- [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md)
- [Optum/DevOps_Engineer.md](../Optum/DevOps_Engineer.md)
- [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md)
- [Oracle/DevOps_Engineer_2.md](../Oracle/DevOps_Engineer_2.md)
- [Orion_Innovation/DevOps_Engineer.md](../Orion_Innovation/DevOps_Engineer.md)
- [Others/Cloud_Administrator_senior.md](../Others/Cloud_Administrator_senior.md)
- [Others/Cloud_Engineer.md](../Others/Cloud_Engineer.md)
- [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md)
- [Others/DevOps_Engineer_10.md](../Others/DevOps_Engineer_10.md)
- [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md)
- [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md)
- [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md)
- [Others/DevOps_Engineer_14.md](../Others/DevOps_Engineer_14.md)
- [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md)
- [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md)
- [Others/DevOps_Engineer_2.md](../Others/DevOps_Engineer_2.md)
- [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md)
- [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md)
- [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md)
- [Others/DevOps_Engineer_6.md](../Others/DevOps_Engineer_6.md)
- [Others/DevOps_Engineer_7.md](../Others/DevOps_Engineer_7.md)
- [Others/DevOps_Engineer_8.md](../Others/DevOps_Engineer_8.md)
- [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md)
- [Others/DevOps_Engineer_behavioral.md](../Others/DevOps_Engineer_behavioral.md)
- [Others/SRE.md](../Others/SRE.md)
- [Perfios/DevOps_Engineer.md](../Perfios/DevOps_Engineer.md)
- [Persistent_Systems/DevOps_Engineer_1.md](../Persistent_Systems/DevOps_Engineer_1.md)
- [Persistent_Systems/DevOps_Engineer_2.md](../Persistent_Systems/DevOps_Engineer_2.md)
- [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md)
- [Persistent_Systems/DevOps_Engineer_4.md](../Persistent_Systems/DevOps_Engineer_4.md)
- [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md)
- [Publicis_Global_Delivery/DevOps_Engineer.md](../Publicis_Global_Delivery/DevOps_Engineer.md)
- [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md)
- [Qentelli_Solutions/DevOps_Engineer.md](../Qentelli_Solutions/DevOps_Engineer.md)
- [Rapidsoft/DevOps_Engineer.md](../Rapidsoft/DevOps_Engineer.md)
- [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md)
- [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md)
- [Sapient/DevOps_Engineer.md](../Sapient/DevOps_Engineer.md)
- [Sigmoid/DevOps_Engineer_1.md](../Sigmoid/DevOps_Engineer_1.md)
- [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md)
- [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md)
- [Sigmoid/DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md)
- [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md)
- [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md)
- [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md)
- [SquareOps/DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md)
- [Syncortex/Release_Engineer.md](../Syncortex/Release_Engineer.md)
- [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md)
- [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md)
- [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md)
- [TCS/DevOps_Engineer_1.md](../TCS/DevOps_Engineer_1.md)
- [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md)
- [TCS/SRE_1.md](../TCS/SRE_1.md)
- [TCS/SRE_2.md](../TCS/SRE_2.md)
- [Techdome/DevOps_Engineer.md](../Techdome/DevOps_Engineer.md)
- [Turning/Cloud_Engineer.md](../Turning/Cloud_Engineer.md)
- [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md)
- [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md)
- [Virtusa/Tech_Lead.md](../Virtusa/Tech_Lead.md)
- [Volkswagen_Group_Digital/DevOps_Engineer.md](../Volkswagen_Group_Digital/DevOps_Engineer.md)
- [Wikreate_Media/DevOps_Engineer.md](../Wikreate_Media/DevOps_Engineer.md)
- [Wipro/DevOps_Engineer_1.md](../Wipro/DevOps_Engineer_1.md)
- [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md)
- [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md)
- [Wipro/DevOps_Engineer_4.md](../Wipro/DevOps_Engineer_4.md)
- [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md)
- [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md)
- [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md)
- [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md)

## Frequently referenced question groups

Candidate distinct company-folder counts from explicit links only; not verified interview frequency.

- Explain your branching strategy, why it was chosen, how it supports environments, releases and hotfixes, and how you prevent merges from breaking a release branch. Explain branch-specific deployment, PR checks and approvals. Explain feature-branch triggers and developer-to-deployment workflow. What is Git and what branching strategy do you use? — 16 company folders
- How do you design a CI/CD workflow from application source code through Dev, QA and Prod? — 11 company folders
- Introduce yourself and describe your role and experience. — 10 company folders
- Describe your cloud architecture and organizational deployment setup. Draw end-to-end project architecture and explain personal responsibilities and SLA measures. Describe an e-commerce project. — 10 company folders
- Describe a major production incident, performance issue or Kubernetes issue you resolved, including RCA and prevention. Describe Kubernetes production issues and preventive measures. — 10 company folders
- Describe a disaster recovery strategy including RTO, RPO, failover and traffic redirection, including Kubernetes DR. Discuss regional outages and practical difficulties of multiregion infrastructure. What if users cannot access the application during disaster recovery? How do you structure disaster recovery and data-center/DR setup for an application? — 10 company folders
- Which observability tools and dashboards have you used or created? — 9 company folders
- Explain the stages of a CI/CD pipeline. Explain the role of continuous integration and your end-to-end CI/CD process. — 9 company folders
- Explain Ansible, its architecture and playbooks. — 8 company folders
- Describe scripting tools you have used and an automation you implemented. Describe your most recent script. — 8 company folders
