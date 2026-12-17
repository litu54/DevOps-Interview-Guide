# DevSecOps interview questions

[Back to technology index](README.md)

Audited question groups: 101. Difficulty: Beginner, Intermediate, Advanced; Practical is a hands-on format and is mapped to Intermediate unless explicitly advanced. Related variants are consolidated into one numbered study entry. Category-level sources are not individual attributions.

## Identity and permissions

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 1 | How do you implement identity federation? Include Azure AD and AWS IAM federation. | Advanced | Category-level (see below); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 2 | How have you used HashiCorp Vault for secrets management? How do you store and retrieve secrets in HashiCorp Vault, and what authentication methods and injectors are available? | Intermediate | [BMW_TechWorks/DevOps_Engineer.md](../BMW_TechWorks/DevOps_Engineer.md); [Marsh_McLennan/DevOps_Engineer.md](../Marsh_McLennan/DevOps_Engineer.md) |
| 3 | How do you secure AKS and integrate Microsoft Entra ID authentication? | Advanced | [Blue_Yonder/DevOps_Engineer.md](../Blue_Yonder/DevOps_Engineer.md) |
| 4 | How do you configure AWS IAM permissions for Kubernetes service accounts? How do you grant an EKS pod least-privilege access to an S3 bucket? How do you configure an EKS workload identity to access both S3 and Lambda with least privilege? Describe service account setup end to end and IAM role selection. | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md); [Sapient/DevOps_Engineer.md](../Sapient/DevOps_Engineer.md); [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |
| 5 | Compare IAM group policies, individual user policies, inline policies and managed policies. | Intermediate | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| 6 | What are IAM permissions boundaries and how do they restrict effective permissions? | Intermediate | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| 7 | What is an AWS IAM OIDC provider and how is it used for workload identity? | Intermediate | [ITC_Infotech/DevOps_Engineer.md](../ITC_Infotech/DevOps_Engineer.md) |
| 8 | How do you integrate Okta for application identity and access management? | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 9 | Compare IAM roles and policies and explain secure administrator onboarding. | Intermediate | [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md) |
| 10 | How do you write a least-privilege IAM policy allowing only EC2 start and stop operations? | Intermediate | [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md); [Optum/DevOps_Engineer.md](../Optum/DevOps_Engineer.md) |
| 11 | Compare long-lived IAM user credentials, GitHub Actions OIDC roles and Terraform workload identity federation. | Advanced | [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md) |
| 12 | How do you identify IAM access keys unused for more than 90 days? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 13 | How do you audit and safely remediate overly permissive IAM inline policies? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 14 | Compare authentication and authorization. | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| 15 | How do you authenticate a Jenkins pipeline to AWS using a dedicated identity? | Intermediate | [Publicis_Global_Delivery/DevOps_Engineer.md](../Publicis_Global_Delivery/DevOps_Engineer.md) |
| 16 | How does IAM evaluate conflicting explicit Allow and Deny statements? | Intermediate | [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md) |
| 17 | How do you restrict an IAM user to only permitted EC2 and RDS operations? | Intermediate | [TCS/SRE_1.md](../TCS/SRE_1.md) |
| 18 | How do you enforce tenant isolation at the API layer in a multi-tenant application? | Advanced | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |

## Secrets and cryptography

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 19 | How do you securely manage Kubernetes secrets? How do you encrypt Kubernetes Secrets at rest? | Intermediate | Category-level (see below); [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md); [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md) |
| 20 | How do you securely access AWS Secrets Manager from EKS? | Intermediate | Category-level (see below); [Accenture/DevOps_Engineer.md](../Accenture/DevOps_Engineer.md) |
| 21 | How do AKS workloads consume Azure Key Vault secrets and handle secret rotation? | Advanced | [Blue_Yonder/DevOps_Engineer.md](../Blue_Yonder/DevOps_Engineer.md) |
| 22 | How do TLS certificates authenticate and secure communication between a client and server? Explain the TLS handshake. | Intermediate | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md); [F5/Associate_Consultant.md](../F5/Associate_Consultant.md); [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md) |
| 23 | How do you privately integrate a MySQL workload with Azure Key Vault without public traffic? | Advanced | [Capgemini/DevOps_Engineer_1.md](../Capgemini/DevOps_Engineer_1.md) |
| 24 | Where should CI/CD credentials and application secrets be stored? | Intermediate | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| 25 | How do you respond when a developer accidentally commits AWS credentials to Git? How do you detect and remediate hardcoded passwords committed to a repository through CI security controls? | Advanced | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md); [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md) |
| 26 | How do you rotate Azure Key Vault secrets and PFX certificates used by Application Gateway and AKS ingress? | Advanced | [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md) |
| 27 | How do you pass AWS Secrets Manager secrets securely to a CI/CD pipeline? | Intermediate | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 28 | How do you integrate Azure Key Vault with Jenkins or Azure Pipelines? | Intermediate | [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md) |
| 29 | What is a personal access token and how should it be secured? | Beginner | [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md) |
| 30 | How do you implement dynamic secret rotation in Azure DevOps pipelines? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 31 | How do you manage AWS certificate renewal and respond to certificate expiration? | Intermediate | [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md) |
| 32 | How do you issue and manage TLS certificates for multiple subdomains? | Intermediate | [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md) |
| 33 | How do you configure Azure Key Vault access policies for CI/CD? | Intermediate | [Nice/SRE_2.md](../Nice/SRE_2.md) |
| 34 | Compare AWS Secrets Manager and Systems Manager Parameter Store. | Intermediate | [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md) |
| 35 | What are the different Kubernetes Secret types? Explain how to create a service-account token Secret when required. | Intermediate | [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md); [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 36 | How do you integrate CyberArk secrets management into a CI/CD pipeline? | Intermediate | [Others/DevOps_Engineer_7.md](../Others/DevOps_Engineer_7.md) |
| 37 | What is AWS KMS and how is it used to protect cloud resources? Discuss experience with Secrets Manager as well as KMS. | Intermediate | [Qentelli_Solutions/DevOps_Engineer.md](../Qentelli_Solutions/DevOps_Engineer.md); [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| 38 | How do you automate certificate request and conversion workflows involving CSR, CER and PFX files? | Intermediate | [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md) |
| 39 | How do you retrieve AWS Secrets Manager secrets using Python and protect them with encryption and access controls? | Intermediate | [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md) |
| 40 | How do you respond when credentials appear in CI/CD pipeline logs? | Advanced | [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md) |
| 41 | How do you troubleshoot secret retrieval when a pod hosting Vault is unavailable? | Advanced | [Wipro/DevOps_Engineer_1.md](../Wipro/DevOps_Engineer_1.md) |

## Pipeline and supply chain

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 42 | How do you design an end-to-end DevSecOps pipeline? How do you integrate security checks into CI pipelines? Include fintech PCI-DSS and security tool integrations. | Advanced | Category-level (see below); [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |
| 43 | How do you integrate SonarQube quality gates? | Intermediate | Category-level (see below) |
| 44 | How do you configure code coverage thresholds? | Intermediate | Category-level (see below) |
| 45 | How do you scan container images throughout CI/CD? | Advanced | Category-level (see below); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 46 | How do you sign Helm charts? | Advanced | Category-level (see below); [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md) |
| 47 | How do you integrate SonarQube and Snyk into Azure Pipelines? | Intermediate | [Blue_Yonder/DevOps_Engineer.md](../Blue_Yonder/DevOps_Engineer.md) |
| 48 | How do you interpret and remediate SonarQube code smells and vulnerabilities? | Intermediate | [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md) |
| 49 | How do you scan application source code for vulnerabilities? | Intermediate | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| 50 | How do you enforce infrastructure security policy to prevent Terraform from applying an unrestricted security group rule? | Advanced | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| 51 | Compare code quality and code coverage and explain SonarQube default quality gates. | Intermediate | [LTIMindtree/DevOps_Engineer_1.md](../LTIMindtree/DevOps_Engineer_1.md) |
| 52 | How do you harden Docker containers and images? | Intermediate | [LTIMindtree/DevOps_Engineer_4.md](../LTIMindtree/DevOps_Engineer_4.md) |
| 53 | How do you enforce Azure tag and location policies using Terraform at scale? | Advanced | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| 54 | How do you remediate vulnerabilities found in Docker images? | Intermediate | [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md) |
| 55 | How do you assess the security of third-party GitHub Actions before using them? | Intermediate | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 56 | How do you verify Docker image and artifact integrity? | Intermediate | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 57 | What are the tradeoffs of running SonarQube on pull requests versus every push? | Intermediate | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 58 | How do you respond to a request to remove a slow code quality gate? | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| 59 | How do you enforce least privilege for CloudFormation and Terraform execution identities? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 60 | Which code validations should run before a commit and which should run in CI after a commit? | Intermediate | [Perfios/DevOps_Engineer.md](../Perfios/DevOps_Engineer.md) |
| 61 | How do you maintain patched and vulnerability-scanned base images? | Intermediate | [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md) |
| 62 | How do you enforce admission policies allowing only authorized container images? | Intermediate | [Syncortex/Release_Engineer.md](../Syncortex/Release_Engineer.md) |
| 63 | What is JFrog Xray and how does it scan artifacts for vulnerabilities? | Intermediate | [TCS/DevOps_Engineer_1.md](../TCS/DevOps_Engineer_1.md) |

## Network and runtime security

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 64 | How do you harden Kubernetes control plane components? | Advanced | Category-level (see below); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 65 | How do you implement runtime threat detection using Falco or Sysdig? | Advanced | Category-level (see below); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 66 | How do you enforce GDPR, HIPAA or PCI-DSS compliance in CI/CD? | Advanced | Category-level (see below); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 67 | How do you identify, remediate and patch vulnerabilities on EC2 instances? | Intermediate | [BMW_TechWorks/DevOps_Engineer.md](../BMW_TechWorks/DevOps_Engineer.md) |
| 68 | What are CVEs, and which tools identify and remediate them? Describe production CVEs you remediated and name five tools. | Intermediate | [CGI/DevOps_Engineer.md](../CGI/DevOps_Engineer.md) |
| 69 | How do you secure a publicly exposed API in an on-premises environment? | Advanced | [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md) |
| 70 | What is a web application firewall and how does it protect applications? Source also mentions AAF (Application Access Firewall); terminology unclear. | Intermediate | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md) |
| 71 | How do you harden an AWS load balancer and customize WAF rules? | Intermediate | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| 72 | How do you secure multiple microservices and their backend API communications? | Advanced | [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md) |
| 73 | How do you protect a cloud web application against OWASP Top 10 risks? | Advanced | [F5/Associate_Consultant.md](../F5/Associate_Consultant.md); [HCL/DevOps_Engineer_software.md](../HCL/DevOps_Engineer_software.md) |
| 74 | Do security groups, WAF and DDoS protection alone stop malicious bots? What additional controls are needed? | Advanced | [F5/Associate_Consultant.md](../F5/Associate_Consultant.md) |
| 75 | How do you mitigate a production application vulnerability when a permanent fix will take months? Include immediate production mitigation, a Python application with a six-month fix timeline, and applicable standards. | Advanced | [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md) |
| 76 | How do you disable direct SSH root login securely? Specify the SSH configuration file and path. | Intermediate | [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md) |
| 77 | How do you protect sensitive information stored in S3? | Intermediate | [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md) |
| 78 | How do you secure Spring Boot Actuator endpoints? | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 79 | How do you configure Azure Application Gateway with WAF for a sensitive banking application? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 80 | How do you contain and remediate malware in a client environment and rebuild securely? | Advanced | [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md) |
| 81 | How do you secure AWS Lambda functions? | Intermediate | [LTIMindtree/DevOps_Engineer_2.md](../LTIMindtree/DevOps_Engineer_2.md) |
| 82 | Compare an Azure firewall and a network security group. | Intermediate | [LTIMindtree/DevOps_Engineer_3.md](../LTIMindtree/DevOps_Engineer_3.md) |
| 83 | How do you prevent unauthorized provisioning or misuse of AWS ML services? | Advanced | [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md) |
| 84 | How do you apply repository security policies programmatically using the Azure DevOps REST API? | Advanced | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| 85 | What is CORS and how do you securely enable cross-origin application requests? | Intermediate | [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md) |
| 86 | Compare Azure managed identities and service principals. | Intermediate | [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md) |
| 87 | How do you grant only one AKS workload access to an Azure storage account? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 88 | How do you contain and investigate a compromised EC2 instance? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 89 | How do you protect data on production EC2 instances? | Intermediate | [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md) |
| 90 | Compare S3 bucket policies and access control lists. | Intermediate | [Others/DevOps_Engineer_8.md](../Others/DevOps_Engineer_8.md) |
| 91 | How do you secure and audit an S3 bucket accidentally made public? | Advanced | [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md) |
| 92 | How do you authenticate Jenkins securely to a container registry? | Intermediate | [Others/DevOps_Engineer_8.md](../Others/DevOps_Engineer_8.md) |
| 93 | How do you provide an external vendor access to an AWS-hosted dashboard without requiring their own AWS account? | Intermediate | [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md) |
| 94 | Compare HTTP and HTTPS from a transport security perspective. | Beginner | [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md) |
| 95 | How do you restrict public access to standalone or GKE load balancers? | Intermediate | [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md) |
| 96 | How do you respond when a developer accidentally makes a private subnet public? | Advanced | [Qentelli_Solutions/DevOps_Engineer.md](../Qentelli_Solutions/DevOps_Engineer.md) |
| 97 | How do you protect an API Gateway endpoint? | Intermediate | [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md) |
| 98 | How do you implement zero-trust Kubernetes networking without a service mesh? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| 99 | How do you automate secure VM decommissioning and verify data sanitization? | Intermediate | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 100 | What security policies should be implemented in a service mesh? | Advanced | [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md) |

## Source-content audit additions — Batch 1

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 101 | How do you map an AWS IAM user to Kubernetes role-based access in EKS? | Intermediate | [Accenture/DevOps_Engineer.md](../Accenture/DevOps_Engineer.md) |

## Initial category-level sources

- [EPAM — DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md)
- [Deloitte — DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md)
- [SquareOps — DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md)
- [Sigmoid — DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md)
- [Accenture — DevOps_Engineer.md](../Accenture/DevOps_Engineer.md)

## Additional topic-level source references

- SonarQube integration: [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md)
- Pipeline security integrations: [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md)
- WAF and cloud security: [F5/Associate_Consultant.md](../F5/Associate_Consultant.md)
- SonarQube integration: [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md)
- OWASP risks: [HCL/DevOps_Engineer_software.md](../HCL/DevOps_Engineer_software.md)
- SonarQube: [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md)
- Secure credentials: [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md)
- Cloud security and S3 security: [Infosys/SRE.md](../Infosys/SRE.md)
- Code coverage and secure microservice communication: [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md)
- AWS security best practices: [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md)
- Secrets in infrastructure and pipelines: [LTIMindtree/DevOps_Engineer_L2.md](../LTIMindtree/DevOps_Engineer_L2.md); [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md)
- Pipeline secrets and Vault: [Marsh_McLennan/DevOps_Engineer.md](../Marsh_McLennan/DevOps_Engineer.md)
- Secure multi-stage Docker builds and hybrid pipeline security: [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md)
- SonarQube and Azure Key Vault pipeline integration: [Nice/SRE_2.md](../Nice/SRE_2.md)
- Service control policies: [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md)
- TLS management: [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md)
- Least privilege: [Optum/DevOps_Engineer.md](../Optum/DevOps_Engineer.md)
- Jenkins secrets and TLS renewal: [Orion_Innovation/DevOps_Engineer.md](../Orion_Innovation/DevOps_Engineer.md)
- Kubernetes hardening: [Others/Cloud_Administrator_senior.md](../Others/Cloud_Administrator_senior.md)
- AWS security best practices: [Others/Cloud_Engineer.md](../Others/Cloud_Engineer.md)
- S3 bucket policies: [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md)
- IAM and pipeline credentials: [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md)
- Pipeline credentials and static analysis: [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md); [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md); [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md); [Others/DevOps_Engineer_2.md](../Others/DevOps_Engineer_2.md)
- TLS and infrastructure security: [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md); [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md)
- IAM policies: [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md)
- IAM policy types and cross-account secret access: [Others/DevOps_Engineer_8.md](../Others/DevOps_Engineer_8.md)
- Pipeline vulnerability response (behavioral scenario): [Others/DevOps_Engineer_behavioral.md](../Others/DevOps_Engineer_behavioral.md)
- SonarQube integration and quality gates: [Persistent_Systems/DevOps_Engineer_4.md](../Persistent_Systems/DevOps_Engineer_4.md)
- Sensitive S3 data protection: [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md)
- Security groups, NACLs and AWS security: [Qentelli_Solutions/DevOps_Engineer.md](../Qentelli_Solutions/DevOps_Engineer.md)
- Jenkins secret storage: [Rapidsoft/DevOps_Engineer.md](../Rapidsoft/DevOps_Engineer.md)
- Private database access and pipeline secrets: [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md)
- EBS encryption: [Sapient/DevOps_Engineer.md](../Sapient/DevOps_Engineer.md)
- AKS endpoint protection and TLS storage: [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md)
- Managed versus inline IAM policies: [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md)
- SonarQube and pipeline security: [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md); [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md)
- Secure pipeline credentials: [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md); [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md)
- DevSecOps image scanning: [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md)
- Dockerfile hardening and Secrets Manager versus Parameter Store: [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md)
- Image scanning: [Volkswagen_Group_Digital/DevOps_Engineer.md](../Volkswagen_Group_Digital/DevOps_Engineer.md)
- Azure Key Vault pipeline integration: [Wipro/DevOps_Engineer_1.md](../Wipro/DevOps_Engineer_1.md)
- Secrets encryption at rest: [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md)
- Pipeline security policies: [Wipro/DevOps_Engineer_4.md](../Wipro/DevOps_Engineer_4.md)
- ServiceAccount role association: [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md)
- IAM roles: [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md)

## Frequently referenced question groups

Candidate distinct company-folder counts from explicit links only; not verified interview frequency.

- How do you configure AWS IAM permissions for Kubernetes service accounts? How do you grant an EKS pod least-privilege access to an S3 bucket? How do you configure an EKS workload identity to access both S3 and Lambda with least privilege? — 3 company folders
- How do TLS certificates authenticate and secure communication between a client and server? Explain the TLS handshake. — 3 company folders
- How have you used HashiCorp Vault for secrets management? How do you store and retrieve secrets in HashiCorp Vault, and what authentication methods and injectors are available? — 2 company folders
- How do you write a least-privilege IAM policy allowing only EC2 start and stop operations? — 2 company folders
- How do you respond when a developer accidentally commits AWS credentials to Git? How do you detect and remediate hardcoded passwords committed to a repository through CI security controls? — 2 company folders

## Source-content audit additions — Batch 6

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 102 | What is a web application firewall (WAF)? | Beginner | [F5/Associate_Consultant.md](../F5/Associate_Consultant.md) |
| 103 | What cloud security best practices do you follow? | Intermediate | [F5/Associate_Consultant.md](../F5/Associate_Consultant.md) |
| 104 | Have you deployed a security application on Kubernetes? Describe it. | Intermediate | [F5/Associate_Consultant.md](../F5/Associate_Consultant.md) |
| 105 | What capabilities does an IAM role attached to EC2 grant, and how do you inspect its effective permissions? | Intermediate | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| 106 | What is SonarQube and why is it used? | Beginner | [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md) |
