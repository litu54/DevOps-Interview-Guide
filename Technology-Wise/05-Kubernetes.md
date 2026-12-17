# Kubernetes interview questions

[Back to technology index](README.md)

Initial curated classification from eight company interview files. Questions are paraphrased and consolidated; difficulty labels are editorial estimates. Sources below are category-level references, not individual question attributions.

| No. | Question | Difficulty |
| --- | --- | --- |
| 1 | Explain Kubernetes control plane components. | Basic |
| 2 | Explain Deployment, ReplicaSet, DaemonSet and StatefulSet. | Basic |
| 3 | What are node affinity and pod affinity? | Intermediate |
| 4 | Explain taints and tolerations. | Intermediate |
| 5 | How do you troubleshoot CrashLoopBackOff? | Practical |
| 6 | How do you troubleshoot ImagePullBackOff? | Practical |
| 7 | How do you upgrade an EKS cluster without downtime? | Advanced |
| 8 | What is a PodDisruptionBudget? | Intermediate |
| 9 | Explain HPA and Cluster Autoscaler. | Intermediate |
| 10 | What is the purpose of CNI? | Intermediate |
| 11 | How do you configure RBAC in EKS? | Practical |
| 12 | Explain Helm chart folder structure. | Intermediate |
| 13 | How do you securely inject secrets into Helm charts? | Advanced |
| 14 | How do multiple pods share persistent storage across nodes? | Advanced |
| 15 | How do you troubleshoot slow Ingress traffic? | Advanced |
| 16 | Explain rolling updates, maxSurge and maxUnavailable. | Intermediate |
| 17 | How does `kubectl rollout undo` work internally? | Advanced |
| 18 | Explain Custom Resources and CRDs. | Advanced |
| 19 | What are Kubernetes operators? | Advanced |
| 20 | How do you implement Kubernetes network policies? | Practical |
| 21 | How do you limit resource usage at namespace level? | Intermediate |
| 22 | How do you implement blue-green deployments? | Advanced |

## Source files

- [SquareOps — DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md)
- [EPAM — DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md)
- [Deloitte — DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md)
- [Amazon — DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md)
- [Amazon — DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md)
- [Virtusa — Tech_Lead.md](../Virtusa/Tech_Lead.md)
- [Sigmoid — DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md)

## Expansion batch 1

| Question | Difficulty | Source |
| --- | --- | --- |
| How do you respond to control plane or worker node failure? | Advanced | [Accion_Labs/SRE.md](../Accion_Labs/SRE.md) |
| How do you troubleshoot an HPA that suddenly stops scaling? | Intermediate | [Amadeus_Labs/SRE.md](../Amadeus_Labs/SRE.md) |
| How does Kubernetes service discovery work? | Intermediate | [Amadeus_Labs/SRE.md](../Amadeus_Labs/SRE.md) |
| Can a pod run with runAsNonRoot set to true and runAsUser set to 0? | Advanced | [Amadeus_Labs/SRE.md](../Amadeus_Labs/SRE.md) |
| How does Kubernetes API endpoint authentication work? | Intermediate | [AMEX/DevOps_Engineer.md](../AMEX/DevOps_Engineer.md) |
| How do you ensure high availability in Kubernetes? | Advanced | [Accion_Labs/SRE.md](../Accion_Labs/SRE.md) |

## Expansion batch 2

| Question | Difficulty | Sources |
| --- | --- | --- |
| What are the roles of CoreDNS, kube-proxy and the scheduler? | Intermediate | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |
| Compare PersistentVolumes and PersistentVolumeClaims. | Basic | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md) |
| How do you identify and safely remove orphaned Kubernetes resources? | Practical | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md) |
| Which metrics can trigger HPA scaling? | Intermediate | [Blue_Yonder/DevOps_Engineer.md](../Blue_Yonder/DevOps_Engineer.md) |
| Compare stateful and stateless workloads and explain how stateless applications manage data. | Intermediate | [Blue_Yonder/DevOps_Engineer.md](../Blue_Yonder/DevOps_Engineer.md) |
| How do you troubleshoot a database connection failure from a pod? | Advanced | [CGI/DevOps_Engineer.md](../CGI/DevOps_Engineer.md) |
| How do you optimize AKS costs? | Advanced | [Blue_Yonder/DevOps_Engineer.md](../Blue_Yonder/DevOps_Engineer.md) |
