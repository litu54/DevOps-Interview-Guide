# Jenkins interview questions

[Back to technology index](README.md)

Initial curated classification from eight company interview files. Questions are paraphrased and consolidated; difficulty labels are editorial estimates. Sources below are category-level references, not individual question attributions.

| No. | Question | Difficulty |
| --- | --- | --- |
| 1 | Explain your end-to-end Jenkins CI/CD pipeline. | Intermediate |
| 2 | What are Jenkins shared libraries? | Intermediate |
| 3 | How do you troubleshoot a Jenkins pipeline that runs but does not build? | Advanced |
| 4 | What is a webhook, and how is it used in CI/CD? | Basic |
| 5 | How do you integrate quality checks into Jenkins? | Intermediate |
| 6 | How do you configure branch-specific deployments? | Practical |
| 7 | How do you implement automatic rollback in CI/CD? | Advanced |
| 8 | How do you troubleshoot a stuck Jenkins job? | Advanced |
| 9 | What is a publisher in Jenkins? | Basic |
| 10 | What are Jenkins executors, and how do they work? | Intermediate |
| 11 | How do you integrate SonarQube into Jenkins? | Practical |
| 12 | How do you manage SonarQube tokens securely? | Intermediate |

## Source files

- [Deloitte — DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md)
- [SquareOps — DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md)
- [Sigmoid — DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md)

## Expansion batch 1

| Question | Difficulty | Source |
| --- | --- | --- |
| How do you configure a Jenkins multibranch pipeline, and why choose it over a normal SCM pipeline? | Intermediate | [Alphadyne/DevOps_Engineer_1.md](../Alphadyne/DevOps_Engineer_1.md) |

## Expansion batch 2

| Question | Difficulty | Sources |
| --- | --- | --- |
| Write a declarative Jenkins pipeline and explain agent, environment and post blocks. | Practical | [Belcan/DevOps_Engineer.md](../Belcan/DevOps_Engineer.md) |
| How do you back up Jenkins jobs, configuration and authentication data? | Advanced | [Belcan/DevOps_Engineer.md](../Belcan/DevOps_Engineer.md) |
| What are the different ways to trigger a Jenkins pipeline? | Intermediate | [Belcan/DevOps_Engineer.md](../Belcan/DevOps_Engineer.md) |
| How do you grant users view-only access to selected Jenkins jobs? | Practical | [Belcan/DevOps_Engineer.md](../Belcan/DevOps_Engineer.md) |
| How would you reduce a Jenkins pipeline runtime from one hour to twenty minutes? | Advanced | [CGI/DevOps_Engineer.md](../CGI/DevOps_Engineer.md) |
| Write a Jenkins checkout stage using Git credentials. | Practical | [CGI/DevOps_Engineer.md](../CGI/DevOps_Engineer.md) |
| How do you define, share and reference variables in Jenkins pipelines? | Intermediate | [CGI/DevOps_Engineer.md](../CGI/DevOps_Engineer.md) |

## Expansion batch 3

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you automatically trigger a downstream Jenkins pipeline after an upstream pipeline completes? | Practical | [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md) |
| How do you implement conditional or dynamic Jenkinsfile stages based on environment variables? | Practical | [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md) |

### Additional references for existing questions

- Multibranch pipelines: [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md)

## Expansion batch 4

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you configure a new Jenkins installation to connect to GitHub, including credentials and webhooks? | Practical | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md) |
| How do you run pipeline stages in parallel? | Intermediate | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md) |
| Compare declarative and scripted Jenkins pipelines. | Basic | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |
| How do you manage concurrent Jenkins builds without degrading performance? | Advanced | [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |

### Additional references for existing questions

- End-to-end CI/CD and branch-specific deployment: [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md)

## Expansion batch 5

| Question | Difficulty | Sources |
| --- | --- | --- |
| What are the tradeoffs of a standalone Jenkins server setup? | Intermediate | [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md) |
| How do you supply environment-specific tfvars securely to a Jenkins pipeline? | Practical | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| How do you schedule a Jenkins pipeline for a specific branch? | Practical | [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md) |

### Additional references for existing questions

- CI/CD pipeline stages: [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md); [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md)
- Pipeline triggers and declarative pipeline: [Emphasis/DevOps_Engineer_2.md](../Emphasis/DevOps_Engineer_2.md)
- Branch-specific deployments: [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md); [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md)

## Expansion batch 6

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you implement manual approval gates before production deployment? | Practical | [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md) |
| How do you troubleshoot intermittent kubectl apply timeouts during Jenkins deployment to EKS? | Advanced | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| Design a CI/CD pipeline for a Node.js application. | Practical | [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md) |

### Additional references for existing questions

- Pipeline stages and branch-based deployments: [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md)
- Build optimization, agents, triggers and parallel stages: [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md)

## Expansion batch 7

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you diagnose memory issues in a Jenkins pipeline? | Advanced | [Intact_Green_Services/DevOps_Engineer.md](../Intact_Green_Services/DevOps_Engineer.md) |
| What are the advantages and drawbacks of using Kubernetes pods as Jenkins agents? | Intermediate | [Intact_Green_Services/DevOps_Engineer.md](../Intact_Green_Services/DevOps_Engineer.md) |
| How do you troubleshoot intermittent Jenkins artifact upload failures? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| How do you handle a production pipeline blocked by missing approvals when approvers are unavailable? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |

### Additional references for existing questions

- End-to-end pipeline: [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md); [Infosys/SRE.md](../Infosys/SRE.md)
- Multibranch and pipeline types: [Intact_Green_Services/DevOps_Engineer.md](../Intact_Green_Services/DevOps_Engineer.md)
- Pipeline performance optimization: [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md)

## Expansion batch 8

| Question | Difficulty | Sources |
| --- | --- | --- |
| What happens if the fifth stage of a Jenkinsfile contains a syntax error? Distinguish parse-time and runtime errors. | Intermediate | [LTIMindtree/DevOps_Engineer_1.md](../LTIMindtree/DevOps_Engineer_1.md) |
| How do you deploy a Python application to AWS using Jenkins? | Practical | [LTIMindtree/DevOps_Engineer_4.md](../LTIMindtree/DevOps_Engineer_4.md) |
| Which Jenkins plugins support AWS-based CI/CD and what are their roles? | Intermediate | [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md) |

### Additional references for existing questions

- Declarative versus scripted: [LTIMindtree/DevOps_Engineer_1.md](../LTIMindtree/DevOps_Engineer_1.md)
- Pipeline optimization: [LTIMindtree/DevOps_Engineer_4.md](../LTIMindtree/DevOps_Engineer_4.md)
- Rollback and parallel execution: [LTIMindtree/DevOps_Engineer_L2.md](../LTIMindtree/DevOps_Engineer_L2.md)

## Expansion batch 9

| Question | Difficulty | Sources |
| --- | --- | --- |
| Compare continuous integration, continuous delivery and continuous deployment. | Intermediate | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| Compare Jenkins and GitHub Actions. | Intermediate | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| How do you troubleshoot and restore a failed Jenkins controller? | Advanced | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| At which pipeline stage should artifacts be published to Nexus or Artifactory, and why? | Intermediate | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| How do you investigate a pipeline that fails only on Tuesdays without code changes? | Advanced | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |

### Additional references for existing questions

- Credentials management: [Marsh_McLennan/DevOps_Engineer.md](../Marsh_McLennan/DevOps_Engineer.md)
- End-to-end pipeline and stages: [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md)

## Expansion batch 10

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you implement dependency and build caching in Jenkins? | Practical | [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md) |
| How do you integrate automated tests into CI/CD pipelines? | Practical | [Nice/SRE_2.md](../Nice/SRE_2.md) |

### Additional references for existing questions

- Pipeline efficiency and SonarQube: [Nice/SRE_2.md](../Nice/SRE_2.md)
- Shared libraries, parallel stages and pipeline runtime: [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md)
- End-to-end CI/CD: [Nice/SRE_1.md](../Nice/SRE_1.md); [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md); [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md); [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md)

## Expansion batch 11

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you create a new Jenkins job by copying an existing job? | Practical | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |

### Additional references for existing questions

- Declarative and scripted pipelines: [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md)
- Pipeline stages: [Others/DevOps_Engineer_10.md](../Others/DevOps_Engineer_10.md)
- Manual approval gates: [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md)

## Expansion batch 12

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you design reusable Jenkins pipelines for ten frontend and ten backend microservices? | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| How do you move build execution between Jenkins agents without losing required artifacts? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| How do you establish connectivity and authentication between Jenkins and Kubernetes? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |

### Additional references for existing questions

- Pipeline syntax, backup, triggers and view-only access: [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md)
- Delivery versus deployment: [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md)

## Expansion batch 13

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you troubleshoot a Jenkins pipeline that fails to push a Docker image to a registry? | Practical | [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md) |
| When should you use one parameterized pipeline versus separate pipelines for three environments? | Intermediate | [Perfios/DevOps_Engineer.md](../Perfios/DevOps_Engineer.md) |
| How do you automate provisioning of the deployment platform as part of CI/CD? | Practical | [Perfios/DevOps_Engineer.md](../Perfios/DevOps_Engineer.md) |

### Additional references for existing questions

- Pipeline syntax: [Others/DevOps_Engineer_7.md](../Others/DevOps_Engineer_7.md)
- SonarQube integration: [Others/DevOps_Engineer_8.md](../Others/DevOps_Engineer_8.md)
- Rollback: [Others/DevOps_Engineer_9.md](../Others/DevOps_Engineer_9.md)
- Build, test and deploy stages: [Perfios/DevOps_Engineer.md](../Perfios/DevOps_Engineer.md)

## Expansion batch 14

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you manage CI/CD pipelines consistently across multiple cloud environments? | Advanced | [Rapidsoft/DevOps_Engineer.md](../Rapidsoft/DevOps_Engineer.md) |

### Additional references for existing questions

- Node.js build, image push and Kubernetes deployment: [Persistent_Systems/DevOps_Engineer_4.md](../Persistent_Systems/DevOps_Engineer_4.md)
- Pipeline failure investigation: [Rapidsoft/DevOps_Engineer.md](../Rapidsoft/DevOps_Engineer.md)

## Expansion batch 16

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you trigger a Jenkins pipeline only after a specified number of commits have been pushed? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| What is Jenkins Blue Ocean? | Basic | [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md) |
| How do you configure a Jenkins pipeline for a Flask application? | Practical | [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md) |
| Compare AWS CodePipeline and Jenkins and explain when to choose each. | Intermediate | [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md) |
| How do you design a CI/CD pipeline for both cloud and on-premises deployments? | Advanced | [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md) |
| How do you integrate Jenkins monitoring with Nagios? | Practical | [TCS/DevOps_Engineer_1.md](../TCS/DevOps_Engineer_1.md) |

### Additional references for existing questions

- Pipeline optimization and security: [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md)
- Environment variables, feature branches and deployment verification: [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md)
- Artifact publishing: [TCS/DevOps_Engineer_1.md](../TCS/DevOps_Engineer_1.md)
- Approvals and environment promotion: [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md)

## Expansion batch 18

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you troubleshoot a Jenkins deployment that succeeds in development but fails in production? | Advanced | [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md) |
| How do you integrate feature toggles into deployment pipelines? | Intermediate | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |

### Additional references for existing questions

- Pipeline design and environment promotion: [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md); [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md)
- Parallel jobs and agents: [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md)
- Declarative pipeline and AWS CI/CD alternatives: [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md)
