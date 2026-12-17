# GitOps and Argo CD interview questions

[Back to technology index](README.md)

Audited question groups: 11. Difficulty: Beginner, Intermediate, Advanced; Practical is a hands-on format and is mapped to Intermediate unless explicitly advanced. Related variants are consolidated into one numbered study entry. Category-level sources are not individual attributions.

## Reconciliation and architecture

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 1 | How do you implement GitOps in a Kubernetes environment? | Intermediate | Category-level (see below); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 2 | If Git is the source of truth, why use Argo CD rather than deploying directly from CI with Helm or kubectl? | Advanced | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| 3 | Compare push-based and pull-based GitOps deployment approaches. | Intermediate | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| 4 | Explain Argo CD architecture and the responsibilities of its core components. | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| 5 | Compare GitHub Actions and Argo CD and explain their complementary roles. | Intermediate | [Wipro/DevOps_Engineer_4.md](../Wipro/DevOps_Engineer_4.md) |

## Configuration and fleet management

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 6 | How do you manage secrets securely without compromising GitOps workflows? | Advanced | Category-level (see below); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 7 | How do you create a Kustomize configuration? | Intermediate | [Akamai/SRE.md](../Akamai/SRE.md) |
| 8 | How do you manage multiple environments using Argo CD? | Intermediate | [Nice/SRE_1.md](../Nice/SRE_1.md) |
| 9 | Compare Argo CD and Flux as GitOps controllers. | Intermediate | [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md) |
| 10 | How do you scope Argo CD deployments to selected workloads, clusters or regions without updating other destinations? | Advanced | [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md) |
| 11 | How do you design GitOps for over 1000 clusters with drift detection, emergency hotfixes and controlled manual overrides? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |

## Initial category-level sources

- [EPAM — DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md)

## Additional topic-level source references

- GitOps drift detection and secure secrets: [LTIMindtree/DevOps_Engineer_L2.md](../LTIMindtree/DevOps_Engineer_L2.md)
- Pull-based deployment practice question: [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md)
- GitOps approach: [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md)
- Argo CD versus direct CI deployment: [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md)
- GitOps and Argo CD fundamentals: [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md); [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md)

## Supplementary practice (not company-attributed)

- How does Argo CD's pull-based deployment mechanism work?
- What is the difference between desired state and actual state?
- How does Argo CD detect configuration drift?
- What happens when auto-sync is disabled?
- What happens when someone manually changes the replica count?
- How do you implement rollback using GitOps?
- How do self-heal and prune work?
- How do you integrate Jenkins with Argo CD?

## Frequently referenced question groups

Candidate distinct company-folder counts from explicit links only; not verified interview frequency.



## Source-content audit additions — Batch 6

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 12 | Describe your practical experience using Argo CD and Helm. | Intermediate | [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md) |
