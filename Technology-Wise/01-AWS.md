# AWS interview questions

[Back to technology index](README.md)

Audited question groups: 160. Difficulty: Beginner, Intermediate, Advanced; Practical is a hands-on format and is mapped to Intermediate unless explicitly advanced. Related variants are consolidated into one numbered study entry. Category-level sources are not individual attributions.

## Networking and DNS

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 1 | Does S3 require a VPC? | Beginner | Category-level (see below); [Accenture/DevOps_Engineer.md](../Accenture/DevOps_Engineer.md) |
| 2 | Can a NAT Gateway be created in a private subnet? | Intermediate | Category-level (see below); [Amazon/DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md); [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |
| 3 | How do users access applications deployed in private subnets? | Advanced | Category-level (see below); [Accenture/DevOps_Engineer.md](../Accenture/DevOps_Engineer.md); [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| 4 | How does traffic flow from Route 53 to backend pods? | Advanced | Category-level (see below); [ITC_Infotech/DevOps_Engineer.md](../ITC_Infotech/DevOps_Engineer.md) |
| 5 | How do you migrate an application from a public EC2 instance to private subnets with HTTPS and high availability? How do you migrate an EC2 application from public to private subnets without downtime and with a rollback plan? | Advanced | [Alphadyne/DevOps_Engineer_1.md](../Alphadyne/DevOps_Engineer_1.md); [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| 6 | Compare public and private hosted zones. | Intermediate | [Akamai/SRE.md](../Akamai/SRE.md) |
| 7 | How do you configure a highly available VPC? | Intermediate | [Accion_Labs/SRE.md](../Accion_Labs/SRE.md) |
| 8 | How would you connect an AWS VPC to an IBM Cloud VPC? | Advanced | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |
| 9 | How do public and private subnets differ, and how can a private subnet reach the internet? | Beginner | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md); [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md) |
| 10 | Compare NAT Gateway and NAT instance. | Intermediate | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md) |
| 11 | Compare Elastic IP and automatically assigned public IP. | Beginner | [Belcan/DevOps_Engineer.md](../Belcan/DevOps_Engineer.md) |
| 12 | Compare NAT Gateway and Internet Gateway. Explain NAT source address translation; NAT is not a substitute for security controls. | Beginner | [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md); [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md); [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md); [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| 13 | Explain the difference between a subnet and a network ACL. | Beginner | [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md) |
| 14 | How do you resolve subnet IP exhaustion and maintain connectivity to existing instances? Can an existing subnet CIDR be extended, and can instances in a new subnet communicate with old instances? | Advanced | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| 15 | Compare interface and gateway VPC endpoints. | Intermediate | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md); [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| 16 | How do you configure a third-party domain in Route 53? Define Route 53 and explain configuration. | Intermediate | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| 17 | How does VPC peering work? | Intermediate | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| 18 | How do you configure Transit Gateway attachments and VPC route tables? Explain attachment subnet selection and CIDR routing. | Advanced | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md); [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md); [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md); [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| 19 | How do you use VPC Flow Logs and CloudWatch or S3 logs to investigate a specific IP? | Intermediate | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md); [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| 20 | Explain AWS Direct Connect and its use cases. | Intermediate | [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| 21 | What is AWS Storage Gateway? | Intermediate | [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| 22 | How do you isolate traffic between VPCs attached to Transit Gateway? | Advanced | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| 23 | Can a VPC have multiple CIDR blocks? | Intermediate | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| 24 | How do you configure API Gateway? Discuss deployment timeout troubleshooting and the API gateway used. | Intermediate | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md); [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md) |
| 25 | How can overlapping VPC CIDRs communicate without Transit Gateway? | Advanced | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| 26 | How do you securely access an RDS database in a private subnet? Exclude NAT gateways, NAT instances and bastion hosts in this scenario. | Intermediate | [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md); [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md) |
| 27 | How do you configure DNS failover when an endpoint becomes unreachable? | Intermediate | [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md) |
| 28 | When would you attach an additional network interface to an EC2 instance? | Intermediate | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| 29 | How do you securely access S3 from EC2 using an instance role and a VPC endpoint? Clarify that S3 is not deployed inside an EC2 subnet. Include uploading files generated daily by an EC2 script. | Intermediate | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md); [ITC_Infotech/DevOps_Engineer.md](../ITC_Infotech/DevOps_Engineer.md) |
| 30 | How do you patch EC2 instances in private subnets without exposing them publicly? | Intermediate | [Infosys/SRE.md](../Infosys/SRE.md) |
| 31 | How do you allow VPC A to initiate connections to VPC B while preventing B from initiating connections to A? | Advanced | [Intact_Green_Services/DevOps_Engineer.md](../Intact_Green_Services/DevOps_Engineer.md) |
| 32 | How does Route 53 latency-based routing work? | Intermediate | [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md) |
| 33 | Compare Transit Gateway and VPC peering. | Intermediate | [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md) |
| 34 | Compare DNS A and CNAME records. | Intermediate | [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md) |
| 35 | Compare VPC endpoints, internet gateways, transit gateways and virtual private gateways. | Intermediate | [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md) |
| 36 | What is a DNS MX record and what does it contain? | Beginner | [Orion_Innovation/DevOps_Engineer.md](../Orion_Innovation/DevOps_Engineer.md) |
| 37 | How many NAT gateways are needed for two public and two private subnets, considering availability and cost? | Intermediate | [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md) |
| 38 | How does DNS TTL affect caching and record changes? | Intermediate | [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md) |
| 39 | How do you determine the maximum number of subnets allowed in an AWS VPC? | Intermediate | [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md) |
| 40 | Compare AWS VPCs and Google Cloud VPCs. | Intermediate | [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md) |
| 41 | Compare REST and WebSocket APIs in API Gateway. | Intermediate | [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md) |
| 42 | Which default components are created with a new non-default VPC? | Intermediate | [TCS/SRE_1.md](../TCS/SRE_1.md) |
| 43 | How do you associate route tables with public and private subnets? | Intermediate | [Wipro/DevOps_Engineer_4.md](../Wipro/DevOps_Engineer_4.md) |

## Databases and caching

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 44 | How do you troubleshoot RDS performance issues? | Advanced | Category-level (see below) |
| 45 | Compare RDS Multi-AZ standby instances and read replicas. | Intermediate | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| 46 | How would you restrict an RDS database to one concurrent user session? | Advanced | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| 47 | How do you perform an RDS major engine version upgrade? Discuss MySQL major-version upgrade; source version 7.0 is questionable. | Advanced | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| 48 | How do you optimize costs specifically for ECS, RDS and ElastiCache? | Advanced | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 49 | How does RDS Proxy solve database connection pooling problems? | Intermediate | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 50 | Compare Redis and Memcached. | Beginner | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 51 | How do you connect a backend container on EC2 to a private RDS database? | Intermediate | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md); [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md) |
| 52 | What best practices do you follow when provisioning EC2, RDS and MongoDB infrastructure? | Intermediate | [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md) |
| 53 | How do you configure a cross-region RDS read replica between India and London? | Advanced | [Orion_Innovation/DevOps_Engineer.md](../Orion_Innovation/DevOps_Engineer.md) |
| 54 | How do you select an RDS instance size and storage configuration based on workload requirements? | Intermediate | [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md) |
| 55 | How do you grant a developer read-only access to an RDS database? | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| 56 | How do you respond to RDS storage utilization reaching 95% and prevent recurrence? | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| 57 | How do you migrate an RDS database with minimal downtime? Explain ongoing data synchronization during migration. | Advanced | [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md); [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md) |
| 58 | How do you migrate an on-premises PostgreSQL database to the cloud? | Advanced | [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md) |
| 59 | How do you verify data loss during database failback? | Advanced | [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md) |
| 60 | How do you promote a cross-region RDS read replica during regional failure while controlling standby costs? | Advanced | [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md) |
| 61 | Compare Amazon Aurora and conventional RDS engines, including automatic backups. | Intermediate | [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md) |
| 62 | How do you preserve transaction consistency and handle in-flight writes during database failover? | Advanced | [Turning/Cloud_Engineer.md](../Turning/Cloud_Engineer.md) |
| 63 | How do you scale an RDS database vertically and horizontally? | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |

## Storage and backup

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 64 | How do you transfer EC2 logs to S3? | Intermediate | Category-level (see below); [Amazon/DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md) |
| 65 | Why might an IAM administrator be denied S3 access? | Advanced | Category-level (see below); [Amazon/DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md) |
| 66 | Explain S3 lifecycle policies and versioning. | Intermediate | Category-level (see below); [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| 67 | What is the difference between EBS and EFS? | Intermediate | Category-level (see below) |
| 68 | Explain S3 cross-region replication (CRR). | Intermediate | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md) |
| 69 | How do you automate AWS backups and retain backup logs? | Intermediate | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md) |
| 70 | How do you inventory EC2 instances and attached EBS volumes across 50–60 AWS accounts? | Advanced | [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md) |
| 71 | Compare AMIs and EBS snapshots. | Beginner | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| 72 | When would you host a frontend on S3 and CloudFront instead of EKS? | Advanced | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 73 | How do you encrypt an EBS volume? | Intermediate | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| 74 | Design an event-driven data ingestion architecture using S3, Lambda and SNS. | Advanced | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| 75 | How do you protect backups against simultaneous regional and multi-cloud outages? | Advanced | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| 76 | Compare S3 object storage and EBS block storage. | Intermediate | [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md) |
| 77 | How do you restore an EBS snapshot to a volume and attach it to another EC2 instance? | Intermediate | [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md) |
| 78 | How do you serve a static S3 website through CloudFront without making the bucket public? | Intermediate | [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md) |
| 79 | Compare EBS-backed and instance-store-backed EC2 instances. | Intermediate | [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md) |
| 80 | Compare Amazon S3 storage classes and their use cases. | Intermediate | [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md) |
| 81 | How do you accelerate large S3 uploads and verify uploaded parts after an interrupted multipart upload? | Advanced | [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md) |

## Compute and containers

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 82 | How do you configure Auto Scaling based on memory and disk utilization? | Advanced | Category-level (see below) |
| 83 | Explain ECS, EKS and Fargate. Compare Fargate with EKS worker nodes. | Intermediate | Category-level (see below); [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md); [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| 84 | What event sources can trigger AWS Lambda? | Intermediate | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md) |
| 85 | How do you partition EC2 storage for an application and its observability stack? Explain partitioning steps and AWS tools. | Intermediate | [BMW_TechWorks/DevOps_Engineer.md](../BMW_TechWorks/DevOps_Engineer.md) |
| 86 | Compare Lambda and Step Functions and explain how they work together. | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 87 | Explain Auto Scaling policy types and target tracking. | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md); [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 88 | How do you migrate an EC2 instance between AWS regions? | Intermediate | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| 89 | How do you configure ECS using EC2 capacity? | Intermediate | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md) |
| 90 | What types of EKS node groups are available? Define node group. | Intermediate | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md); [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 91 | What prerequisites are needed to create an EKS cluster with worker nodes? | Intermediate | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md) |
| 92 | How do you troubleshoot an inaccessible web application when EC2 is running? | Intermediate | [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md) |
| 93 | What are Lambda execution limits and how do Lambda container images work? | Intermediate | [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| 94 | What is an EC2 instance profile? | Intermediate | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| 95 | How do you roll out a new AMI using an Auto Scaling group launch template? | Advanced | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| 96 | What is EC2 user data? | Beginner | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| 97 | How do you handle slow EC2 initialization and premature replacement during Auto Scaling? | Advanced | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| 98 | How do you schedule Auto Scaling for predictable daily peak traffic? | Intermediate | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| 99 | What is EC2 Image Builder? | Intermediate | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| 100 | How do you select EC2 instance families for a workload? How do you select and provision an appropriately sized EC2 development instance? | Intermediate | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md); [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md); [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| 101 | How do you design a serverless application using AWS Lambda? Give a real-world Lambda use case. | Advanced | [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md); [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| 102 | How do you access EC2 without password authentication? | Intermediate | [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md) |
| 103 | How do you share a KMS-encrypted AMI across AWS accounts? | Intermediate | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| 104 | How do you troubleshoot an EC2 instance without internet connectivity? | Intermediate | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| 105 | How do you shift traffic between EKS clusters in different regions during an outage? | Advanced | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| 106 | How do Lambda retries and failure handling differ by invocation type? | Intermediate | [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md) |
| 107 | How do you run a container on an ECS cluster? | Intermediate | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md) |
| 108 | How do you optimize AWS Lambda cold starts? | Advanced | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 109 | How do you install a package on an EC2 instance when SSH is unavailable? | Intermediate | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| 110 | How do you transfer payloads between Lambda functions in different AWS accounts? | Advanced | [Optum/DevOps_Engineer.md](../Optum/DevOps_Engineer.md) |
| 111 | How do you troubleshoot missing CloudWatch logs from a Lambda function? | Intermediate | [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md) |
| 112 | When should you choose EC2 instead of Lambda? | Intermediate | [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md) |
| 113 | How do you recover access to an EC2 instance after losing its PEM private key? | Intermediate | [Persistent_Systems/DevOps_Engineer_1.md](../Persistent_Systems/DevOps_Engineer_1.md) |
| 114 | How do you diagnose an unreachable EC2 instance after ruling out security groups? | Advanced | [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md) |
| 115 | Compare ECS tasks and services. | Intermediate | [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md) |
| 116 | How does ECS service auto scaling work? | Intermediate | [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md) |
| 117 | Can an Auto Scaling group and its load balancer reside in different AWS regions? | Intermediate | [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md) |
| 118 | How do you troubleshoot intermittent external API connectivity from a Lambda payment application while preventing duplicate payments? | Advanced | [Turning/Cloud_Engineer.md](../Turning/Cloud_Engineer.md) |
| 119 | How do you configure ECR lifecycle policies to remove old or untagged images? | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |

## Traffic and resilience

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 120 | Explain a highly available three-tier architecture in AWS. Include security protocols for each tier. | Advanced | Category-level (see below); [Amazon/DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md); [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md); [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md); [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md); [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md) |
| 121 | Design a two-tier application architecture in AWS. | Advanced | [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md) |
| 122 | Explain AWS Availability Zones and their physical isolation. | Beginner | [Capgemini/DevOps_Engineer_1.md](../Capgemini/DevOps_Engineer_1.md) |
| 123 | How do you monitor load balancer target health? Explain target health probes in an Auto Scaling context. | Intermediate | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md); [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 124 | How do you configure CloudFront? | Intermediate | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md); [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |
| 125 | How do you design disaster recovery with RTO, RPO, failover and traffic redirection? | Advanced | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| 126 | Compare active-active and active-passive architectures. | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| 127 | Explain AWS Elastic Disaster Recovery architecture, failover and failback. | Advanced | [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md) |
| 128 | How does weighted load balancer routing work? | Intermediate | [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md) |
| 129 | How does global server load balancing work? | Intermediate | [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md) |
| 130 | How do you reduce latency for international users of an application hosted in India? | Intermediate | [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md) |
| 131 | How do you recover application traffic when a region hosting an AWS load balancer fails? | Advanced | [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md) |
| 132 | How do you troubleshoot a load balancer that does not accept HTTPS requests? | Intermediate | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |

## Operations and governance

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 133 | How do you securely access multiple AWS accounts without access keys? | Advanced | Category-level (see below); [Accenture/DevOps_Engineer.md](../Accenture/DevOps_Engineer.md) |
| 134 | What is the difference between NACL and Security Group? | Beginner | Category-level (see below); [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md); [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md); [F5/Associate_Consultant.md](../F5/Associate_Consultant.md) |
| 135 | How do you implement AWS cost optimization? | Intermediate | Category-level (see below) |
| 136 | Compare ALB and NLB and explain when to choose each. Discuss ACM certificates, routing and security groups. | Intermediate | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md); [CMT/SRE.md](../CMT/SRE.md); [Belcan/DevOps_Engineer.md](../Belcan/DevOps_Engineer.md); [Alphadyne/DevOps_Engineer_1.md](../Alphadyne/DevOps_Engineer_1.md); [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md); [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md); [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| 137 | How do ALB sticky sessions work? Troubleshoot load-balancer sticky-session failures. | Intermediate | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md); [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md) |
| 138 | How do you troubleshoot SQS processing slowness? | Advanced | [CMT/SRE.md](../CMT/SRE.md) |
| 139 | What is connection draining or target deregistration delay? | Intermediate | [CTS/DevOps_Engineer_1.md](../CTS/DevOps_Engineer_1.md) |
| 140 | How do you configure cross-account AWS resource access and network connectivity? Scenario: connect 200 EC2 instances across ten accounts. | Advanced | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md); [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md) |
| 141 | Compare AWS Config and CloudTrail. | Intermediate | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md) |
| 142 | How do you route different URL paths to different application targets? Discuss whether multiple load balancers can serve different subpages. | Intermediate | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| 143 | Compare Spot and Reserved Instances. | Beginner | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| 144 | How do AWS landing zones, Control Tower, guardrails and service control policies work together? | Advanced | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| 145 | How would you design a highly available application for Black Friday traffic? | Advanced | [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md) |
| 146 | How do you connect on-premises infrastructure to AWS for secure file transfers? | Advanced | [ITC_Infotech/DevOps_Engineer.md](../ITC_Infotech/DevOps_Engineer.md) |
| 147 | What are the default inbound and outbound rules of a newly created AWS security group? | Beginner | [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md) |
| 148 | What is the purpose of appspec.yml in AWS CodeDeploy? | Intermediate | [LTIMindtree/DevOps_Engineer_2.md](../LTIMindtree/DevOps_Engineer_2.md) |
| 149 | How do you configure application environment variables in AWS services? | Intermediate | [LTIMindtree/DevOps_Engineer_2.md](../LTIMindtree/DevOps_Engineer_2.md) |
| 150 | How do you control AWS costs for ML training and inference workloads? | Advanced | [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md) |
| 151 | What are CloudWatch log groups and log streams? | Intermediate | [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md) |
| 152 | How do you migrate an on-premises application to AWS? | Advanced | [Others/Cloud_Engineer.md](../Others/Cloud_Engineer.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 153 | How do you publish a custom CloudWatch metric? | Intermediate | [Persistent_Systems/DevOps_Engineer_1.md](../Persistent_Systems/DevOps_Engineer_1.md) |
| 154 | What is Amazon Athena and when would you use it? | Beginner | [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md) |
| 155 | How do you build a CI/CD pipeline using CodeBuild, CodeDeploy and CodePipeline? | Intermediate | [Persistent_Systems/DevOps_Engineer_4.md](../Persistent_Systems/DevOps_Engineer_4.md) |
| 156 | How do you investigate an unexpected spike in AWS billing? | Intermediate | [Qentelli_Solutions/DevOps_Engineer.md](../Qentelli_Solutions/DevOps_Engineer.md) |
| 157 | What is AWS AppConfig and how is it used? Discuss configuration storage for a migrated monolith. | Intermediate | [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md); [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md) |
| 158 | Compare CloudWatch and CloudFormation. | Beginner | [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md) |
| 159 | How does HTTP-to-HTTPS redirection work, and where must a valid TLS certificate be configured? | Intermediate | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |

## Source-content audit additions — Batch 1

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 160 | What are the ways to sign in to an AWS account? | Beginner | [Accenture/DevOps_Engineer.md](../Accenture/DevOps_Engineer.md) |

## Source-content audit additions — Batch 2

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 161 | Can an S3 bucket be accessed from another AWS region? The source region us-south-1 is not a standard AWS region identifier. | Intermediate | [Amazon/DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md) |
| 162 | Automate EC2 log delivery to S3 and send a CloudWatch CPU alarm notification. | Advanced | [Amazon/DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md) |
| 163 | Which AWS filesystem would you choose when migrating a monolith that uses local filesystem storage? | Intermediate | [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md) |
| 164 | Design availability, scalability and security for a trading application onboarded to AWS. | Advanced | [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md) |
| 165 | Explain all AWS Elastic Load Balancing types and their use cases. | Intermediate | [Belcan/DevOps_Engineer.md](../Belcan/DevOps_Engineer.md); [CTS/DevOps_Engineer_1.md](../CTS/DevOps_Engineer_1.md) |

## Initial category-level sources

- [Amazon — DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md)
- [Amazon — DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md)
- [Accenture — DevOps_Engineer.md](../Accenture/DevOps_Engineer.md)
- [SquareOps — DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md)
- [Sigmoid — DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md)
- [Virtusa — Tech_Lead.md](../Virtusa/Tech_Lead.md)

## Additional topic-level source references

- NAT Gateway placement: [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md)
- Private subnet access: [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md)
- Cost optimization: [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md)
- ALB versus NLB; EKS versus ECS: [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md)
- Cost optimization: [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md); [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md)
- VPC endpoints, private subnet access, VPC Flow Logs and EKS upgrades: [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md)
- Lambda use cases: [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md)
- Three-tier architecture, private subnet internet access and NACL versus security group: [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md)
- Three-tier architecture: [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md)
- Security group versus NACL and Transit Gateway: [F5/Associate_Consultant.md](../F5/Associate_Consultant.md)
- EC2 scaling and Lambda/API Gateway: [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md)
- EC2 IAM roles, S3 lifecycle, Transit Gateway, ALB/NLB and NAT: [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md)
- EKS application architecture: [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md)
- Cost optimization and zero-downtime deployments: [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md)
- EC2-to-S3 file uploads: [ITC_Infotech/DevOps_Engineer.md](../ITC_Infotech/DevOps_Engineer.md)
- VPC connectivity: [Intact_Green_Services/DevOps_Engineer.md](../Intact_Green_Services/DevOps_Engineer.md)
- ECS versus EKS, regions and Availability Zones, serverless architecture: [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md)
- Private subnet migration and disaster recovery: [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md)
- Cost optimization, EC2 pricing, NAT, Lambda and connectivity: [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md)
- AWS cost optimization: [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md)
- Fargate: [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md)
- S3 access denied despite IAM permissions: [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md)
- S3 lifecycle policies: [Optum/DevOps_Engineer.md](../Optum/DevOps_Engineer.md)
- Three-tier architecture: [Oracle/DevOps_Engineer_2.md](../Oracle/DevOps_Engineer_2.md)
- A and CNAME records, VPC connectivity: [Orion_Innovation/DevOps_Engineer.md](../Orion_Innovation/DevOps_Engineer.md)
- ECR: [Others/Cloud_Administrator_senior.md](../Others/Cloud_Administrator_senior.md)
- Cost optimization, Lambda, S3 and CloudFormation: [Others/Cloud_Engineer.md](../Others/Cloud_Engineer.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md)
- RDS, S3 lifecycle and network security: [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md)
- VPC and load balancing: [Others/DevOps_Engineer_10.md](../Others/DevOps_Engineer_10.md)
- Scalable microservices architecture: [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md)
- Secure S3 access, cross-account inventory and hybrid connectivity: [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md)
- VPC, security groups, Transit Gateway and private instance access: [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md)
- Cost optimization and NAT: [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md)
- Scalable architecture, Fargate, Lambda, NACLs and security groups: [Others/DevOps_Engineer_7.md](../Others/DevOps_Engineer_7.md)
- Cross-account access and autoscaling: [Others/DevOps_Engineer_8.md](../Others/DevOps_Engineer_8.md)
- Highly available backend: [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md)
- Private subnet traffic, two-tier and three-tier architecture, ALB and NLB: [Perfios/DevOps_Engineer.md](../Perfios/DevOps_Engineer.md)
- ACM, CloudTrail, CloudFront, CloudFormation and NAT placement: [Persistent_Systems/DevOps_Engineer_1.md](../Persistent_Systems/DevOps_Engineer_1.md)
- Private EC2 connectivity, ECS versus EKS, Lambda and EKS scaling: [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md)
- S3 cost optimization, ALB and autoscaling: [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md)
- Private instance patching: [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md)
- CloudWatch metrics, ELB traffic and SSH troubleshooting: [Qentelli_Solutions/DevOps_Engineer.md](../Qentelli_Solutions/DevOps_Engineer.md)
- Disaster recovery and database migration: [Rapidsoft/DevOps_Engineer.md](../Rapidsoft/DevOps_Engineer.md)
- DR, backup and cost optimization: [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md)
- Route 53 records, VPC and subnet architecture: [Sapient/DevOps_Engineer.md](../Sapient/DevOps_Engineer.md)
- Regional failover and three-tier architecture: [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md)
- Lambda cold starts, NAT versus IGW and ASG replacement: [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md)
- Regional disaster recovery and billing spikes: [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md)
- ACM and S3: [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md)
- VPC endpoint types and AWS CI/CD services: [TCS/SRE_1.md](../TCS/SRE_1.md)
- Lambda cold starts and disaster recovery: [Turning/Cloud_Engineer.md](../Turning/Cloud_Engineer.md); [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md)
- EC2 access without PEM, RDS Multi-AZ versus replicas: [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md)
- Route 53 and S3 versus EBS: [Wikreate_Media/DevOps_Engineer.md](../Wikreate_Media/DevOps_Engineer.md)
- NAT versus IGW: [Wipro/DevOps_Engineer_4.md](../Wipro/DevOps_Engineer_4.md)
- EC2 behind load balancer, billing and DNS subdomains: [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md)
- Regional failover and DNS routing: [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md)
- VPC peering and EBS versus EFS: [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md)

## Frequently referenced question groups

Candidate distinct company-folder counts from explicit links only; not verified interview frequency.

- How do you select EC2 instance families for a workload? How do you select and provision an appropriately sized EC2 development instance? — 3 company folders
- Compare ALB and NLB and explain when to choose each. — 3 company folders
- How do you migrate an application from a public EC2 instance to private subnets with HTTPS and high availability? How do you migrate an EC2 application from public to private subnets without downtime and with a rollback plan? — 2 company folders
- Compare NAT Gateway and Internet Gateway. — 2 company folders
- How do you securely access S3 from EC2 using an instance role and a VPC endpoint? — 2 company folders

## Source-content audit additions — Batch 3

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 166 | Which AWS services have you used in your projects? | Beginner | [CMT/SRE.md](../CMT/SRE.md) |
| 167 | Design a highly available, fault-tolerant AWS system, including ECS on Fargate or EKS. | Advanced | [CMT/SRE.md](../CMT/SRE.md) |
| 168 | Which metrics monitor EC2 CPU and memory, and how do you collect them? | Intermediate | [CMT/SRE.md](../CMT/SRE.md) |
| 169 | How do you set up networking in an AWS VPC? Include services required to expose an EC2 application to the internet. | Intermediate | [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md); [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| 170 | Where should an RDS database be deployed within a VPC? | Intermediate | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |

## Source-content audit additions — Batch 4

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 171 | How can a user obtain authorized access to an S3 bucket? | Intermediate | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md) |
| 172 | How do you connect AWS databases, EC2, EKS and ECS services, including using ECS Exec? | Intermediate | [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md) |
| 173 | How do you create Lambda functions and package and deploy artifacts? | Intermediate | [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md) |
| 174 | What are common CloudWatch use cases? | Beginner | [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| 175 | Can AMI metadata be recovered from an EBS snapshot, and what limitations apply? | Intermediate | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |

## Source-content audit additions — Batch 6

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 176 | Compare an AWS Transit Gateway with a VPC itself, rather than VPC peering. | Beginner | [F5/Associate_Consultant.md](../F5/Associate_Consultant.md) |
| 177 | Describe what you implemented using Lambda and API Gateway in your project. | Intermediate | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 178 | Can an AWS CodeBuild buildspec be reused? Explain the context and constraints (source mentions Terraform). | Intermediate | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |

## Source-content audit additions — Batch 7

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 179 | Describe how you deploy applications on AWS, including supporting services used with EKS. | Intermediate | [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md) |
