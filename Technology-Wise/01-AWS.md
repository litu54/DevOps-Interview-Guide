# AWS interview questions

[Back to technology index](README.md)

Initial curated classification from eight company interview files. Questions are paraphrased and consolidated; difficulty labels are editorial estimates. Sources below are category-level references, not individual question attributions.

| No. | Question | Difficulty |
| --- | --- | --- |
| 1 | Explain a highly available three-tier architecture in AWS. | Advanced |
| 2 | How do you transfer EC2 logs to S3? | Intermediate |
| 3 | Why might an IAM administrator be denied S3 access? | Advanced |
| 4 | How do you securely access multiple AWS accounts without access keys? | Advanced |
| 5 | Does S3 require a VPC? | Basic |
| 6 | Can a NAT Gateway be created in a private subnet? | Intermediate |
| 7 | How do users access applications deployed in private subnets? | Advanced |
| 8 | What is the difference between NACL and Security Group? | Basic |
| 9 | How do you configure Auto Scaling based on memory and disk utilization? | Advanced |
| 10 | How do you troubleshoot RDS performance issues? | Advanced |
| 11 | Explain S3 lifecycle policies and versioning. | Intermediate |
| 12 | What is the difference between EBS and EFS? | Intermediate |
| 13 | Explain ECS, EKS and Fargate. | Intermediate |
| 14 | How do you implement AWS cost optimization? | Intermediate |
| 15 | How does traffic flow from Route 53 to backend pods? | Advanced |

## Source files

- [Amazon — DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md)
- [Amazon — DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md)
- [Accenture — DevOps_Engineer.md](../Accenture/DevOps_Engineer.md)
- [SquareOps — DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md)
- [Sigmoid — DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md)
- [Virtusa — Tech_Lead.md](../Virtusa/Tech_Lead.md)

## Expansion batch 1

| Question | Difficulty | Source |
| --- | --- | --- |
| How do you migrate an application from a public EC2 instance to private subnets with HTTPS and high availability? | Advanced | [Alphadyne/DevOps_Engineer_1.md](../Alphadyne/DevOps_Engineer_1.md) |
| Compare public and private hosted zones. | Intermediate | [Akamai/SRE.md](../Akamai/SRE.md) |
| How do you configure a highly available VPC? | Intermediate | [Accion_Labs/SRE.md](../Accion_Labs/SRE.md) |

## Expansion batch 2

| Question | Difficulty | Sources |
| --- | --- | --- |
| Compare ALB and NLB and explain when to choose each. | Intermediate | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md); [CMT/SRE.md](../CMT/SRE.md); [Belcan/DevOps_Engineer.md](../Belcan/DevOps_Engineer.md) |
| How would you connect an AWS VPC to an IBM Cloud VPC? | Advanced | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |
| How do public and private subnets differ, and how can a private subnet reach the internet? | Basic | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |
| Explain S3 cross-region replication (CRR). | Intermediate | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md) |
| What event sources can trigger AWS Lambda? | Intermediate | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md) |
| Compare NAT Gateway and NAT instance. | Intermediate | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md) |
| How do ALB sticky sessions work? | Intermediate | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md) |
| Compare Elastic IP and automatically assigned public IP. | Basic | [Belcan/DevOps_Engineer.md](../Belcan/DevOps_Engineer.md) |
| How do you troubleshoot SQS processing slowness? | Advanced | [CMT/SRE.md](../CMT/SRE.md) |
| How do you partition EC2 storage for an application and its observability stack? | Practical | [BMW_TechWorks/DevOps_Engineer.md](../BMW_TechWorks/DevOps_Engineer.md) |
| What is connection draining or target deregistration delay? | Intermediate | [CTS/DevOps_Engineer_1.md](../CTS/DevOps_Engineer_1.md) |

## Expansion batch 3

| Question | Difficulty | Sources |
| --- | --- | --- |
| Compare NAT Gateway and Internet Gateway. | Basic | [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md); [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| Explain the difference between a subnet and a network ACL. | Basic | [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md) |
| Design a two-tier application architecture in AWS. | Advanced | [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md) |
| Explain AWS Availability Zones and their physical isolation. | Basic | [Capgemini/DevOps_Engineer_1.md](../Capgemini/DevOps_Engineer_1.md) |
| Compare Lambda and Step Functions and explain how they work together. | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| Explain Auto Scaling policy types and target tracking. | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| Compare RDS Multi-AZ standby instances and read replicas. | Intermediate | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| How would you restrict an RDS database to one concurrent user session? | Advanced | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| How do you perform an RDS major engine version upgrade? | Advanced | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| How do you configure cross-account AWS resource access and network connectivity? | Advanced | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| How do you migrate an EC2 instance between AWS regions? | Practical | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| How do you resolve subnet IP exhaustion and maintain connectivity to existing instances? | Advanced | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| Compare interface and gateway VPC endpoints. | Intermediate | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md) |
| How do you configure ECS using EC2 capacity? | Practical | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md) |
| How do you configure a third-party domain in Route 53? | Practical | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md) |
| Compare AWS Config and CloudTrail. | Intermediate | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md) |
| What types of EKS node groups are available? | Intermediate | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md) |
| How does VPC peering work? | Intermediate | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md) |
| How do you configure Transit Gateway attachments and VPC route tables? | Advanced | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md) |
| How do you use VPC Flow Logs and CloudWatch or S3 logs to investigate a specific IP? | Practical | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md) |
| How do you automate AWS backups and retain backup logs? | Practical | [Deloitte/DevOps_Engineer_1.md](../Deloitte/DevOps_Engineer_1.md) |

### Additional references for existing questions

- NAT Gateway placement: [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md)
- Private subnet access: [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md)
- Cost optimization: [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md)

## Expansion batch 4

| Question | Difficulty | Sources |
| --- | --- | --- |
| What prerequisites are needed to create an EKS cluster with worker nodes? | Practical | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md) |
| How do you troubleshoot an inaccessible web application when EC2 is running? | Practical | [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md) |
| How do you inventory EC2 instances and attached EBS volumes across 50–60 AWS accounts? | Advanced | [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md) |
| What are Lambda execution limits and how do Lambda container images work? | Intermediate | [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| Explain AWS Direct Connect and its use cases. | Intermediate | [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| What is AWS Storage Gateway? | Intermediate | [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| Compare AMIs and EBS snapshots. | Basic | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| How do you monitor load balancer target health? | Practical | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| What is an EC2 instance profile? | Intermediate | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| How do you roll out a new AMI using an Auto Scaling group launch template? | Advanced | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| How do you isolate traffic between VPCs attached to Transit Gateway? | Advanced | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| How do you route different URL paths to different application targets? | Intermediate | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| What is EC2 user data? | Basic | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| How do you handle slow EC2 initialization and premature replacement during Auto Scaling? | Advanced | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| How do you schedule Auto Scaling for predictable daily peak traffic? | Practical | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| Can a VPC have multiple CIDR blocks? | Intermediate | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| How do you configure CloudFront? | Practical | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| What is EC2 Image Builder? | Intermediate | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| How do you select EC2 instance families for a workload? | Intermediate | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md); [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| How do you configure API Gateway? | Practical | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| Compare Spot and Reserved Instances. | Basic | [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md) |
| How can overlapping VPC CIDRs communicate without Transit Gateway? | Advanced | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| How do you design disaster recovery with RTO, RPO, failover and traffic redirection? | Advanced | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |

### Additional references for existing questions

- ALB versus NLB; EKS versus ECS: [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md)
- Cost optimization: [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md); [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md)
- VPC endpoints, private subnet access, VPC Flow Logs and EKS upgrades: [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md)
- Lambda use cases: [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md)

## Expansion batch 5

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you design a serverless application using AWS Lambda? | Advanced | [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md) |
| How do you securely access an RDS database in a private subnet? | Practical | [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md) |
| How do you configure DNS failover when an endpoint becomes unreachable? | Intermediate | [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md) |
| How do you access EC2 without password authentication? | Practical | [Five9/DevOps_Engineer.md](../Five9/DevOps_Engineer.md) |
| When would you host a frontend on S3 and CloudFront instead of EKS? | Advanced | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| How do you optimize costs specifically for ECS, RDS and ElastiCache? | Advanced | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| How does RDS Proxy solve database connection pooling problems? | Intermediate | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| Compare Redis and Memcached. | Basic | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |

### Additional references for existing questions

- Three-tier architecture, private subnet internet access and NACL versus security group: [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md)
- Three-tier architecture: [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md)
- Security group versus NACL and Transit Gateway: [F5/Associate_Consultant.md](../F5/Associate_Consultant.md)
- EC2 scaling and Lambda/API Gateway: [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md)

## Expansion batch 6

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do AWS landing zones, Control Tower, guardrails and service control policies work together? | Advanced | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| How do you share a KMS-encrypted AMI across AWS accounts? | Practical | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| How do you troubleshoot an EC2 instance without internet connectivity? | Practical | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| When would you attach an additional network interface to an EC2 instance? | Intermediate | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| How do you securely access S3 from EC2 using an instance role and a VPC endpoint? | Practical | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md); [ITC_Infotech/DevOps_Engineer.md](../ITC_Infotech/DevOps_Engineer.md) |
| How do you encrypt an EBS volume? | Practical | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| Design an event-driven data ingestion architecture using S3, Lambda and SNS. | Advanced | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| How do you shift traffic between EKS clusters in different regions during an outage? | Advanced | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| How would you design a highly available application for Black Friday traffic? | Advanced | [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md) |
| How do Lambda retries and failure handling differ by invocation type? | Intermediate | [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md) |
| How do you run a container on an ECS cluster? | Practical | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md) |
| How do you connect a backend container on EC2 to a private RDS database? | Practical | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md) |
| How do you connect on-premises infrastructure to AWS for secure file transfers? | Advanced | [ITC_Infotech/DevOps_Engineer.md](../ITC_Infotech/DevOps_Engineer.md) |

### Additional references for existing questions

- EC2 IAM roles, S3 lifecycle, Transit Gateway, ALB/NLB and NAT: [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md)
- EKS application architecture: [IBM/Cloud_Engineer.md](../IBM/Cloud_Engineer.md)
- Cost optimization and zero-downtime deployments: [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md)
- EC2-to-S3 file uploads: [ITC_Infotech/DevOps_Engineer.md](../ITC_Infotech/DevOps_Engineer.md)

## Expansion batch 7

| Question | Difficulty | Sources |
| --- | --- | --- |
| What are the default inbound and outbound rules of a newly created AWS security group? | Basic | [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md) |
| How do you patch EC2 instances in private subnets without exposing them publicly? | Practical | [Infosys/SRE.md](../Infosys/SRE.md) |
| How do you allow VPC A to initiate connections to VPC B while preventing B from initiating connections to A? | Advanced | [Intact_Green_Services/DevOps_Engineer.md](../Intact_Green_Services/DevOps_Engineer.md) |
| How do you optimize AWS Lambda cold starts? | Advanced | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |
| Compare active-active and active-passive architectures. | Intermediate | [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md) |

### Additional references for existing questions

- VPC connectivity: [Intact_Green_Services/DevOps_Engineer.md](../Intact_Green_Services/DevOps_Engineer.md)
- ECS versus EKS, regions and Availability Zones, serverless architecture: [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md)

## Expansion batch 8

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you migrate an EC2 application from public to private subnets without downtime and with a rollback plan? | Advanced | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| How do you protect backups against simultaneous regional and multi-cloud outages? | Advanced | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| How does Route 53 latency-based routing work? | Intermediate | [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md) |
| Compare S3 object storage and EBS block storage. | Intermediate | [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md) |
| How do you restore an EBS snapshot to a volume and attach it to another EC2 instance? | Practical | [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md) |
| Compare Transit Gateway and VPC peering. | Intermediate | [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md) |
| What is the purpose of appspec.yml in AWS CodeDeploy? | Intermediate | [LTIMindtree/DevOps_Engineer_2.md](../LTIMindtree/DevOps_Engineer_2.md) |
| How do you configure application environment variables in AWS services? | Practical | [LTIMindtree/DevOps_Engineer_2.md](../LTIMindtree/DevOps_Engineer_2.md) |

### Additional references for existing questions

- Private subnet migration and disaster recovery: [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md)
- Cost optimization, EC2 pricing, NAT, Lambda and connectivity: [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md)

## Expansion batch 9

| Question | Difficulty | Sources |
| --- | --- | --- |
| Compare DNS A and CNAME records. | Intermediate | [Morgan_Stanley/Release_Engineer.md](../Morgan_Stanley/Release_Engineer.md) |
| How do you control AWS costs for ML training and inference workloads? | Advanced | [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md) |
| How do you install a package on an EC2 instance when SSH is unavailable? | Practical | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |

### Additional references for existing questions

- AWS cost optimization: [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md)

## Expansion batch 10

| Question | Difficulty | Sources |
| --- | --- | --- |
| Compare VPC endpoints, internet gateways, transit gateways and virtual private gateways. | Intermediate | [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md) |
| What best practices do you follow when provisioning EC2, RDS and MongoDB infrastructure? | Practical | [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md) |
| How do you transfer payloads between Lambda functions in different AWS accounts? | Advanced | [Optum/DevOps_Engineer.md](../Optum/DevOps_Engineer.md) |

### Additional references for existing questions

- Fargate: [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md)
- S3 access denied despite IAM permissions: [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md)
- S3 lifecycle policies: [Optum/DevOps_Engineer.md](../Optum/DevOps_Engineer.md)

## Expansion batch 11

| Question | Difficulty | Sources |
| --- | --- | --- |
| What is a DNS MX record and what does it contain? | Basic | [Orion_Innovation/DevOps_Engineer.md](../Orion_Innovation/DevOps_Engineer.md) |
| How do you configure a cross-region RDS read replica between India and London? | Advanced | [Orion_Innovation/DevOps_Engineer.md](../Orion_Innovation/DevOps_Engineer.md) |
| What are CloudWatch log groups and log streams? | Intermediate | [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md) |
| How do you select an RDS instance size and storage configuration based on workload requirements? | Practical | [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md) |
| How do you serve a static S3 website through CloudFront without making the bucket public? | Practical | [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md) |
| How do you troubleshoot missing CloudWatch logs from a Lambda function? | Practical | [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md) |
| When should you choose EC2 instead of Lambda? | Intermediate | [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md) |
| Explain AWS Elastic Disaster Recovery architecture, failover and failback. | Advanced | [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md) |
| How do you migrate an on-premises application to AWS? | Advanced | [Others/Cloud_Engineer.md](../Others/Cloud_Engineer.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |

### Additional references for existing questions

- Three-tier architecture: [Oracle/DevOps_Engineer_2.md](../Oracle/DevOps_Engineer_2.md)
- A and CNAME records, VPC connectivity: [Orion_Innovation/DevOps_Engineer.md](../Orion_Innovation/DevOps_Engineer.md)
- ECR: [Others/Cloud_Administrator_senior.md](../Others/Cloud_Administrator_senior.md)
- Cost optimization, Lambda, S3 and CloudFormation: [Others/Cloud_Engineer.md](../Others/Cloud_Engineer.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md)
- RDS, S3 lifecycle and network security: [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md)
- VPC and load balancing: [Others/DevOps_Engineer_10.md](../Others/DevOps_Engineer_10.md)
- Scalable microservices architecture: [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md)

## Expansion batch 12

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you grant a developer read-only access to an RDS database? | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| How do you respond to RDS storage utilization reaching 95% and prevent recurrence? | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| How many NAT gateways are needed for two public and two private subnets, considering availability and cost? | Intermediate | [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md) |
| How does DNS TTL affect caching and record changes? | Intermediate | [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md) |
| How does weighted load balancer routing work? | Intermediate | [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md) |
| Compare EBS-backed and instance-store-backed EC2 instances. | Intermediate | [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md) |
| How does global server load balancing work? | Intermediate | [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md) |

### Additional references for existing questions

- Secure S3 access, cross-account inventory and hybrid connectivity: [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md)
- VPC, security groups, Transit Gateway and private instance access: [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md)
- Cost optimization and NAT: [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md)

## Expansion batch 13

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you migrate an RDS database with minimal downtime? | Advanced | [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md) |
| How do you publish a custom CloudWatch metric? | Practical | [Persistent_Systems/DevOps_Engineer_1.md](../Persistent_Systems/DevOps_Engineer_1.md) |
| How do you recover access to an EC2 instance after losing its PEM private key? | Practical | [Persistent_Systems/DevOps_Engineer_1.md](../Persistent_Systems/DevOps_Engineer_1.md) |
| How do you diagnose an unreachable EC2 instance after ruling out security groups? | Advanced | [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md) |

### Additional references for existing questions

- Scalable architecture, Fargate, Lambda, NACLs and security groups: [Others/DevOps_Engineer_7.md](../Others/DevOps_Engineer_7.md)
- Cross-account access and autoscaling: [Others/DevOps_Engineer_8.md](../Others/DevOps_Engineer_8.md)
- Highly available backend: [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md)
- Private subnet traffic, two-tier and three-tier architecture, ALB and NLB: [Perfios/DevOps_Engineer.md](../Perfios/DevOps_Engineer.md)
- ACM, CloudTrail, CloudFront, CloudFormation and NAT placement: [Persistent_Systems/DevOps_Engineer_1.md](../Persistent_Systems/DevOps_Engineer_1.md)

## Expansion batch 14

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you reduce latency for international users of an application hosted in India? | Intermediate | [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md) |
| What is Amazon Athena and when would you use it? | Basic | [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md) |
| Compare Amazon S3 storage classes and their use cases. | Intermediate | [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md) |
| How do you build a CI/CD pipeline using CodeBuild, CodeDeploy and CodePipeline? | Practical | [Persistent_Systems/DevOps_Engineer_4.md](../Persistent_Systems/DevOps_Engineer_4.md) |
| How do you determine the maximum number of subnets allowed in an AWS VPC? | Intermediate | [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md) |
| Compare ECS tasks and services. | Intermediate | [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md) |
| How does ECS service auto scaling work? | Intermediate | [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md) |
| How do you accelerate large S3 uploads and verify uploaded parts after an interrupted multipart upload? | Advanced | [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md) |
| Compare AWS VPCs and Google Cloud VPCs. | Intermediate | [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md) |
| How do you investigate an unexpected spike in AWS billing? | Practical | [Qentelli_Solutions/DevOps_Engineer.md](../Qentelli_Solutions/DevOps_Engineer.md) |

### Additional references for existing questions

- Private EC2 connectivity, ECS versus EKS, Lambda and EKS scaling: [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md)
- S3 cost optimization, ALB and autoscaling: [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md)
- Private instance patching: [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md)
- CloudWatch metrics, ELB traffic and SSH troubleshooting: [Qentelli_Solutions/DevOps_Engineer.md](../Qentelli_Solutions/DevOps_Engineer.md)
- Disaster recovery and database migration: [Rapidsoft/DevOps_Engineer.md](../Rapidsoft/DevOps_Engineer.md)

## Expansion batch 15

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you migrate an on-premises PostgreSQL database to the cloud? | Advanced | [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md) |
| How do you verify data loss during database failback? | Advanced | [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md) |
| How do you recover application traffic when a region hosting an AWS load balancer fails? | Advanced | [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md) |
| How do you promote a cross-region RDS read replica during regional failure while controlling standby costs? | Advanced | [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md) |
| Can an Auto Scaling group and its load balancer reside in different AWS regions? | Intermediate | [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md) |
| Compare REST and WebSocket APIs in API Gateway. | Intermediate | [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md) |
| Compare Amazon Aurora and conventional RDS engines, including automatic backups. | Intermediate | [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md) |
| What is AWS AppConfig and how is it used? | Intermediate | [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md) |

### Additional references for existing questions

- DR, backup and cost optimization: [RelevantZ/DevOps_Engineer.md](../RelevantZ/DevOps_Engineer.md)
- Route 53 records, VPC and subnet architecture: [Sapient/DevOps_Engineer.md](../Sapient/DevOps_Engineer.md)
- Regional failover and three-tier architecture: [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md)
- Lambda cold starts, NAT versus IGW and ASG replacement: [Sonata_Software/DevOps_Engineer_2.md](../Sonata_Software/DevOps_Engineer_2.md)

## Expansion batch 16

| Question | Difficulty | Sources |
| --- | --- | --- |
| Compare CloudWatch and CloudFormation. | Basic | [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md) |
| Which default components are created with a new non-default VPC? | Practical | [TCS/SRE_1.md](../TCS/SRE_1.md) |

### Additional references for existing questions

- Regional disaster recovery and billing spikes: [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md)
- ACM and S3: [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md)
- VPC endpoint types and AWS CI/CD services: [TCS/SRE_1.md](../TCS/SRE_1.md)

## Expansion batch 17

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you preserve transaction consistency and handle in-flight writes during database failover? | Advanced | [Turning/Cloud_Engineer.md](../Turning/Cloud_Engineer.md) |
| How do you troubleshoot intermittent external API connectivity from a Lambda payment application while preventing duplicate payments? | Advanced | [Turning/Cloud_Engineer.md](../Turning/Cloud_Engineer.md) |
| How do you scale an RDS database vertically and horizontally? | Practical | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| How do you configure ECR lifecycle policies to remove old or untagged images? | Practical | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |

### Additional references for existing questions

- Lambda cold starts and disaster recovery: [Turning/Cloud_Engineer.md](../Turning/Cloud_Engineer.md); [UST/Cloud_Platform_Engineer.md](../UST/Cloud_Platform_Engineer.md)
- EC2 access without PEM, RDS Multi-AZ versus replicas: [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md)
- Route 53 and S3 versus EBS: [Wikreate_Media/DevOps_Engineer.md](../Wikreate_Media/DevOps_Engineer.md)

## Expansion batch 18

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you select and provision an appropriately sized EC2 development instance? | Practical | [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md) |
| How do you associate route tables with public and private subnets? | Intermediate | [Wipro/DevOps_Engineer_4.md](../Wipro/DevOps_Engineer_4.md) |
| How do you troubleshoot a load balancer that does not accept HTTPS requests? | Practical | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |
| How does HTTP-to-HTTPS redirection work, and where must a valid TLS certificate be configured? | Intermediate | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |

### Additional references for existing questions

- NAT versus IGW: [Wipro/DevOps_Engineer_4.md](../Wipro/DevOps_Engineer_4.md)
- EC2 behind load balancer, billing and DNS subdomains: [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md)
- Regional failover and DNS routing: [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md)
- VPC peering and EBS versus EFS: [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md)
