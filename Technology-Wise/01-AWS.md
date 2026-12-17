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
