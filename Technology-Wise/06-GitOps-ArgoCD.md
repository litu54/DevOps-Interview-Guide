# GitOps and Argo CD interview questions

[Back to technology index](README.md)

Initial curated classification from eight company interview files. Questions are paraphrased and consolidated; difficulty labels are editorial estimates. Sources below are category-level references, not individual question attributions.

| No. | Question | Difficulty |
| --- | --- | --- |
| 1 | How do you implement GitOps in a Kubernetes environment? | Intermediate |
| 2 | How do you manage secrets securely without compromising GitOps workflows? | Advanced |

## Source files

- [EPAM — DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md)

## Supplementary practice questions (not extracted from reviewed source files)

- How does Argo CD's pull-based deployment mechanism work?
- What is the difference between desired state and actual state?
- How does Argo CD detect configuration drift?
- What happens when auto-sync is disabled?
- What happens when someone manually changes the replica count?
- How do you implement rollback using GitOps?
- How do self-heal and prune work?
- How do you integrate Jenkins with Argo CD?

## Expansion batch 1

| Question | Difficulty | Source |
| --- | --- | --- |
| How do you create a Kustomize configuration? | Practical | [Akamai/SRE.md](../Akamai/SRE.md) |

## Expansion batch 4

| Question | Difficulty | Sources |
| --- | --- | --- |
| If Git is the source of truth, why use Argo CD rather than deploying directly from CI with Helm or kubectl? | Advanced | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |

## Expansion batch 8

### Additional references for existing questions

- GitOps drift detection and secure secrets: [LTIMindtree/DevOps_Engineer_L2.md](../LTIMindtree/DevOps_Engineer_L2.md)

## Expansion batch 9

| Question | Difficulty | Sources |
| --- | --- | --- |
| Compare push-based and pull-based GitOps deployment approaches. | Intermediate | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |

### Additional references for existing questions

- Pull-based deployment practice question: [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md)

## Expansion batch 10

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you manage multiple environments using Argo CD? | Practical | [Nice/SRE_1.md](../Nice/SRE_1.md) |
| Compare Argo CD and Flux as GitOps controllers. | Intermediate | [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md) |

### Additional references for existing questions

- GitOps approach: [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md)

## Expansion batch 12

| Question | Difficulty | Sources |
| --- | --- | --- |
| Explain Argo CD architecture and the responsibilities of its core components. | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |

## Expansion batch 15

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you scope Argo CD deployments to selected workloads, clusters or regions without updating other destinations? | Advanced | [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md) |

### Additional references for existing questions

- Argo CD versus direct CI deployment: [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md)

## Expansion batch 16

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you design GitOps for over 1000 clusters with drift detection, emergency hotfixes and controlled manual overrides? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |

## Expansion batch 18

| Question | Difficulty | Sources |
| --- | --- | --- |
| Compare GitHub Actions and Argo CD and explain their complementary roles. | Intermediate | [Wipro/DevOps_Engineer_4.md](../Wipro/DevOps_Engineer_4.md) |

### Additional references for existing questions

- GitOps and Argo CD fundamentals: [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md); [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md)
