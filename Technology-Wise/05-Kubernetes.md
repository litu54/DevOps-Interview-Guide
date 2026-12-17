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

## Expansion batch 3

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you verify that network policies are enforced by the cluster networking implementation? | Practical | [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md) |
| Compare ClusterRole and ClusterRoleBinding. | Basic | [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md) |
| Write microservice Deployment, Service and Ingress manifests. | Practical | [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md) |
| How do you configure pod memory requests and limits and troubleshoot memory pressure or OOMKilled? | Advanced | [Capgemini/DevOps_Engineer_1.md](../Capgemini/DevOps_Engineer_1.md) |
| Compare labels and annotations. | Basic | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| What happens internally when kubectl apply is executed? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| How do you coordinate startup dependencies between workloads? | Advanced | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| How do you implement canary deployments in Kubernetes? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| What is the Container Storage Interface (CSI)? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| Compare static and dynamic persistent storage provisioning. | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| How do you troubleshoot a pod stuck in Pending state? | Practical | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| Explain Kubernetes Service types. | Basic | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| How do you troubleshoot mismatched pod labels and selectors? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |

### Additional references for existing questions

- Architecture, affinity, taints, resource limits and blue-green deployments: [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md)
- Zero-downtime upgrades and restarting pods: [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md)
- DaemonSet versus StatefulSet: [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md)

## Expansion batch 4

| Question | Difficulty | Sources |
| --- | --- | --- |
| How is traffic load-balanced across multiple pods? | Intermediate | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md) |
| What are Kubernetes namespaces? | Basic | [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| How do you expose an application internally without NodePort or LoadBalancer? | Practical | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| How do you isolate communication between namespaces using NetworkPolicy? | Practical | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| How do you route 10% of traffic to a canary and evaluate its health before promotion? | Advanced | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| How does pod-to-pod communication work? | Intermediate | [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |
| What Helm commands do you use to install or upgrade an application? | Practical | [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |
| What is a ConfigMap? | Basic | [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |
| What is a service mesh and how does it work? | Intermediate | [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |

### Additional references for existing questions

- Architecture and Helm charts: [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md)
- Zero-downtime EKS upgrade: [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md); [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md)
- CRDs, RBAC and autoscaling: [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md)
- Deployment strategies and ingress request flow: [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md)
- PDB and CrashLoopBackOff: [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md)

## Expansion batch 5

| Question | Difficulty | Sources |
| --- | --- | --- |
| What is the purpose of Helm template, install and _helpers.tpl? | Intermediate | [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md) |
| Can workloads run on a Kubernetes control plane node, and what controls scheduling? | Intermediate | [F5/Associate_Consultant.md](../F5/Associate_Consultant.md) |
| How do you troubleshoot a node that cannot join a Kubernetes cluster? | Practical | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| Compare Kubernetes control plane and data plane. | Basic | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| Compare a pod and a container. | Basic | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| On a node with 8 vCPU and 32 GB RAM, how many pods requesting 2 vCPU and 10 GB RAM each can be scheduled, assuming no other reservations and a maximum of four replicas? | Practical | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| When should you use Vertical Pod Autoscaler? | Intermediate | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| What is Calico and how does it support Kubernetes networking? | Intermediate | [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md) |
| How do you back up a Kubernetes cluster and restore etcd onto a replacement control plane? | Advanced | [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md) |
| Can a single running container belong to two pods? | Intermediate | [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md) |
| What name does a replacement StatefulSet pod receive when mongo-0 fails? | Intermediate | [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md) |
| Compare rolling updates for Deployments and StatefulSets. | Advanced | [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md) |

### Additional references for existing questions

- Architecture and Ingress: [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md)
- CSI, CNI, Helm structure and CrashLoopBackOff: [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md)
- Namespaces, requests and limits, HPA, Cluster Autoscaler and EKS upgrades: [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md)
- PV/PVC, architecture, StatefulSets and EKS upgrades: [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md)

## Expansion batch 6

| Question | Difficulty | Sources |
| --- | --- | --- |
| What are init containers and when should you use them? | Intermediate | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| How would you configure CPU-based scaling at 70% utilization, distinguishing replica scaling from CPU allocation changes? | Advanced | [HCL/DevOps_Engineer_software.md](../HCL/DevOps_Engineer_software.md) |
| How do you render Helm manifests and inspect the generated output? | Practical | [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md) |
| Write an HPA manifest and explain its prerequisites. | Practical | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| What happens when one of three Kubernetes control plane nodes fails? | Advanced | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| How do you implement A/B testing for Kubernetes workloads? | Intermediate | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| What happens internally when kubectl get pods runs? | Intermediate | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| How do you retrieve logs from a previous container instance after a restart? | Practical | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| How do you troubleshoot a memory leak in a deployed service? | Advanced | [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md) |
| How do you respond to an etcd outage in managed EKS? | Advanced | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md) |
| How do you troubleshoot an unhealthy EKS node group before deploying workloads? | Advanced | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md) |

### Additional references for existing questions

- DaemonSets, taints and resource requests: [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md)
- Deployment and Service manifests, ReplicaSets and Helm chart structure: [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md)
- Pod communication: [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md)
- CoreDNS, kube-proxy and ingress traffic flow: [ITC_Infotech/DevOps_Engineer.md](../ITC_Infotech/DevOps_Engineer.md)

## Expansion batch 7

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you install and configure an Ingress controller? | Practical | [Infinite_Solutions/DevOps_Engineer.md](../Infinite_Solutions/DevOps_Engineer.md) |
| How do you diagnose a failed Kubernetes manifest submission? | Practical | [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md) |
| How do you troubleshoot a crashed application when you cannot exec into its pod? | Advanced | [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md) |
| How do you schedule recurring workloads using Kubernetes CronJobs? | Intermediate | [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
| How do you diagnose intermittent health check failures in AKS? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| How do you troubleshoot a canary deployment when half of requests return HTTP 502? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| How do you investigate high pod CPU utilization when application logs show no errors? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| How do you isolate HTTP 403 errors affecting external users but not internal users? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| How do you investigate recurring ten-second latency spikes every fifteen minutes in AKS without recent code changes? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| How do you automate rollback of failed Kubernetes deployments? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| How do you plan disaster recovery for stateful container workloads? | Advanced | [Infinite_Solutions/DevOps_Engineer.md](../Infinite_Solutions/DevOps_Engineer.md); [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| How do you perform zero-downtime database migrations in distributed applications? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |

### Additional references for existing questions

- Cluster backup and recovery: [Infinite_Solutions/DevOps_Engineer.md](../Infinite_Solutions/DevOps_Engineer.md)
- Architecture and blue-green deployments: [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md)
- Workload types, traffic routing and pod/node troubleshooting: [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md)
- HPA and pod affinity: [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md)
- CrashLoopBackOff: [Infosys/SRE.md](../Infosys/SRE.md)
- Service types: [Intact_Green_Services/DevOps_Engineer.md](../Intact_Green_Services/DevOps_Engineer.md)
- HPA and blue-green deployment: [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md)

## Expansion batch 8

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you troubleshoot communication failure between two healthy pods when logs and events show no errors? | Advanced | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| How do you troubleshoot failing liveness and readiness probes? | Practical | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| Compare HTTP, TCP, exec and gRPC Kubernetes probes. | Intermediate | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| Does a rolling restart of a single-replica Deployment cause downtime, and what determines the restart sequence? | Advanced | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| During a two-replica rollout, one replacement pod is healthy and the other enters CrashLoopBackOff. Which endpoints receive traffic and why? | Advanced | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| What is the pause container and what happens if it is removed? | Intermediate | [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md) |
| How do you apply a Kubernetes manifest from standard input without saving a YAML file? | Practical | [LTIMindtree/DevOps_Engineer_1.md](../LTIMindtree/DevOps_Engineer_1.md) |
| How do you deploy three images from ECR or ACR into Kubernetes using manifests? | Practical | [LTIMindtree/DevOps_Engineer_3.md](../LTIMindtree/DevOps_Engineer_3.md) |
| How do you troubleshoot HTTP 404 from an application gateway when backend services are healthy? | Advanced | [LTIMindtree/DevOps_Engineer_3.md](../LTIMindtree/DevOps_Engineer_3.md) |
| Write a Deployment manifest for two Nginx replicas. | Practical | [LTIMindtree/DevOps_Engineer_4.md](../LTIMindtree/DevOps_Engineer_4.md) |
| How do container restart policies work in Kubernetes? | Intermediate | [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md) |
| How do you configure a stable external IP for a Kubernetes Service? | Practical | [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md) |

### Additional references for existing questions

- Architecture, scheduling, Services and failed pods: [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md)
- Architecture: [LTIMindtree/DevOps_Engineer_2.md](../LTIMindtree/DevOps_Engineer_2.md); [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md)
- EKS upgrades: [LTIMindtree/DevOps_Engineer_4.md](../LTIMindtree/DevOps_Engineer_4.md)
- Blue-green, canary and CrashLoopBackOff: [LTIMindtree/DevOps_Engineer_L2.md](../LTIMindtree/DevOps_Engineer_L2.md)
- Ingress and kube-proxy: [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md)

## Expansion batch 9

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you troubleshoot a failed or partially applied Helm release and roll it back safely? | Advanced | [Marsh_McLennan/DevOps_Engineer.md](../Marsh_McLennan/DevOps_Engineer.md); [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| How does automatic persistent volume expansion work? | Intermediate | [NPCI/DevOps_Engineer.md](../NPCI/DevOps_Engineer.md) |
| What is CPU throttling in Kubernetes and how do you identify it? | Intermediate | [Netcracker/DevOps_Engineer.md](../Netcracker/DevOps_Engineer.md) |
| Compare Role and RoleBinding and configure namespace-scoped read-only access. | Intermediate | [Netcracker/DevOps_Engineer.md](../Netcracker/DevOps_Engineer.md) |
| How do you troubleshoot pods that cannot be evicted during a node drain? | Advanced | [Netcracker/DevOps_Engineer.md](../Netcracker/DevOps_Engineer.md) |
| What is a StorageClass and how does it support dynamic provisioning? | Intermediate | [Netcracker/DevOps_Engineer.md](../Netcracker/DevOps_Engineer.md) |
| How do you diagnose a NotReady worker node beyond basic kubectl checks when the other 29 nodes are healthy? | Advanced | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| How do you troubleshoot an AKS application across ingress, application and infrastructure layers when logs are incomplete? | Advanced | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |

### Additional references for existing questions

- CNI, CSI, static and dynamic provisioning and direct pod communication: [NPCI/DevOps_Engineer.md](../NPCI/DevOps_Engineer.md)
- Ingress troubleshooting, CRDs, upgrades, node scheduling and network policies: [Netcracker/DevOps_Engineer.md](../Netcracker/DevOps_Engineer.md)
- Pod failure states and worker failure: [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md)

## Expansion batch 10

| Question | Difficulty | Sources |
| --- | --- | --- |
| Write a Deployment for nginx:1.25 with three replicas, container port 80 and app=web labels, and expose it through a NodePort Service with service port 8080. | Practical | [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md) |
| Why would you deploy RabbitMQ as a StatefulSet rather than a Deployment? | Intermediate | [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md) |
| How does HPA work with StatefulSets and application-level metrics? | Advanced | [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md) |
| Compare Docker Swarm and Kubernetes for a three-tier application. | Intermediate | [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md) |
| How do reverse proxies, load balancers, DNS and ingress work together to expose a three-tier application? | Intermediate | [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md) |
| Compare Kubernetes ConfigMaps and Secrets. | Basic | [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md) |

### Additional references for existing questions

- Deployment, StatefulSet and Helm: [Nice/SRE_1.md](../Nice/SRE_1.md); [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md); [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md); [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md)
- High availability, scaling and rollback: [Nice/SRE_2.md](../Nice/SRE_2.md)
- Control plane scheduling and pod troubleshooting: [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md); [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md)
- Networking, affinity, taints and tolerations: [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md); [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md)
- Private database connectivity and manifests: [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md)
- Init containers and PodDisruptionBudget: [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md)

## Expansion batch 11

| Question | Difficulty | Sources |
| --- | --- | --- |
| What is the role of a container runtime in Kubernetes and how do you choose one? | Intermediate | [Oracle/DevOps_Engineer_2.md](../Oracle/DevOps_Engineer_2.md) |
| How does Istio traffic mirroring work? | Advanced | [Oracle/DevOps_Engineer_2.md](../Oracle/DevOps_Engineer_2.md) |
| How do you deploy one Tomcat pod on each eligible worker node? | Practical | [Orion_Innovation/DevOps_Engineer.md](../Orion_Innovation/DevOps_Engineer.md) |
| How can a newly scaled StatefulSet replica serve requests when its PVC is initially empty? | Advanced | [Others/Cloud_Administrator_senior.md](../Others/Cloud_Administrator_senior.md) |
| When would you choose on-premises Kubernetes rather than managed EKS? | Intermediate | [Others/Cloud_Administrator_senior.md](../Others/Cloud_Administrator_senior.md) |
| How does Karpenter provision and consolidate worker nodes based on workload requirements? | Intermediate | [Others/Cloud_Administrator_senior.md](../Others/Cloud_Administrator_senior.md) |
| Compare a Kubernetes Service and a Deployment. | Intermediate | [Others/DevOps_Engineer_10.md](../Others/DevOps_Engineer_10.md) |
| Compare a standalone Pod and a Deployment. | Basic | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| When would you choose a NodePort Service instead of a LoadBalancer Service? | Intermediate | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |

### Additional references for existing questions

- Namespace RBAC, ingress, service types and CRDs: [Oracle/DevOps_Engineer_2.md](../Oracle/DevOps_Engineer_2.md)
- Tomcat manifests and external access: [Orion_Innovation/DevOps_Engineer.md](../Orion_Innovation/DevOps_Engineer.md)
- Architecture, node joining, HPA, VPA, scheduling, Pending pods, EKS upgrades and Helm: [Others/Cloud_Administrator_senior.md](../Others/Cloud_Administrator_senior.md)
- Pending pods: [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md)
- Architecture, Swarm comparison, blue-green, canary, etcd failure and services: [Others/DevOps_Engineer_10.md](../Others/DevOps_Engineer_10.md)
- Architecture, deployment strategies and probes: [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md)

## Expansion batch 12

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you troubleshoot a Pending pod caused by disk pressure or storage constraints? | Intermediate | [Others/DevOps_Engineer_14.md](../Others/DevOps_Engineer_14.md) |
| How do you handle a cluster upgrade blocked by an incompatible storage plugin? | Intermediate | [Others/DevOps_Engineer_14.md](../Others/DevOps_Engineer_14.md) |
| What is an OpenShift image pull secret? | Intermediate | [Others/DevOps_Engineer_14.md](../Others/DevOps_Engineer_14.md) |
| How do you troubleshoot a healthy running pod that receives no user traffic? | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| How do you troubleshoot a PVC stuck in Pending? | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| Compare Ingress resources and Ingress controllers. | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| How do you configure TLS certificates in an Ingress manifest? | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| How do you evaluate alternatives to ingress-nginx when planning a migration? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| When should multiple containers run in a single pod? | Intermediate | [Others/DevOps_Engineer_2.md](../Others/DevOps_Engineer_2.md) |
| Why should direct writes to etcd be avoided in Kubernetes? | Intermediate | [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md) |
| What happens when targetPort is omitted from a Service? | Intermediate | [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md) |
| How do you troubleshoot scheduling failure due to insufficient memory? | Intermediate | [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md) |
| What happens to existing workloads and new deployments if control plane to worker connectivity fails? | Intermediate | [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md) |
| How do you add labels and annotations to an existing pod using kubectl? | Intermediate | [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md) |
| How do you design an Istio installation for a Kubernetes cluster? | Intermediate | [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md) |

### Additional references for existing questions

- Upgrade, drain and operators: [Others/DevOps_Engineer_14.md](../Others/DevOps_Engineer_14.md)
- Helm, rolling updates, service discovery and image pull errors: [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md)
- Resource requests and limits: [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md)
- Node failure and joining: [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md)
- Affinity, probes, selectors and init containers: [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md)

## Expansion batch 13

| Question | Difficulty | Sources |
| --- | --- | --- |
| Compare a ReplicaSet and a Deployment. | Intermediate | [Others/DevOps_Engineer_7.md](../Others/DevOps_Engineer_7.md) |
| How do you roll back a Deployment to a specific revision using kubectl? | Practical | [Others/DevOps_Engineer_8.md](../Others/DevOps_Engineer_8.md) |

### Additional references for existing questions

- Architecture, taints, StatefulSet, PDB, PV/PVC, kubelet, kube-proxy and namespaces: [Others/DevOps_Engineer_6.md](../Others/DevOps_Engineer_6.md)
- ConfigMaps and Deployment manifests: [Others/DevOps_Engineer_7.md](../Others/DevOps_Engineer_7.md)
- HPA, StatefulSet and blue-green: [Others/DevOps_Engineer_8.md](../Others/DevOps_Engineer_8.md)
- ImagePullBackOff and scheduler: [Others/SRE.md](../Others/SRE.md)
- ClusterIP versus NodePort and zero-downtime upgrades: [Perfios/DevOps_Engineer.md](../Perfios/DevOps_Engineer.md)
- Cluster upgrades, affinity, HPA and VPA: [Persistent_Systems/DevOps_Engineer_1.md](../Persistent_Systems/DevOps_Engineer_1.md)

## Expansion batch 14

| Question | Difficulty | Sources |
| --- | --- | --- |
| What are Kubernetes persistent volume access modes and when do you use each? | Intermediate | [Publicis_Global_Delivery/DevOps_Engineer.md](../Publicis_Global_Delivery/DevOps_Engineer.md) |
| How do you schedule a stateful application on a specified Kubernetes node? | Practical | [Publicis_Global_Delivery/DevOps_Engineer.md](../Publicis_Global_Delivery/DevOps_Engineer.md) |
| How do you list pods running on a particular node using kubectl? | Practical | [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md) |
| How do you migrate workloads between GKE node pools safely? | Practical | [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md) |

### Additional references for existing questions

- Pod communication and EKS scaling: [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md)
- Cluster upgrade and disruption budgets (source says PDP): [Publicis_Global_Delivery/DevOps_Engineer.md](../Publicis_Global_Delivery/DevOps_Engineer.md)
- Service types: [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md)
- CrashLoopBackOff and Deployment versus StatefulSet: [Rapidsoft/DevOps_Engineer.md](../Rapidsoft/DevOps_Engineer.md)

## Expansion batch 15

| Question | Difficulty | Sources |
| --- | --- | --- |
| How can a new deployment cause existing pods to fail through resource exhaustion, and how do you prevent it? | Advanced | [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md) |
| How do you implement blue-green deployments in the same namespace and switch traffic using Service selectors? | Practical | [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md); [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md) |
| Which KPIs should you validate before retiring old pods after a canary or blue-green deployment? | Advanced | [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md) |
| How do you securely access a private EKS API endpoint using kubectl? | Practical | [Sapient/DevOps_Engineer.md](../Sapient/DevOps_Engineer.md) |
| Compare ReplicaSet and ReplicationController. | Intermediate | [Sigmoid/DevOps_Engineer_1.md](../Sigmoid/DevOps_Engineer_1.md) |
| How do you back up Kubernetes workloads and persistent data? | Practical | [Sigmoid/DevOps_Engineer_1.md](../Sigmoid/DevOps_Engineer_1.md) |
| Write a one-replica httpd:alpine Deployment with an exec readiness probe running stat /tmp/ready, initial delay 10 seconds and period 5 seconds. | Practical | [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md) |
| What happens when a liveness probe succeeds but a readiness probe fails? | Intermediate | [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md) |
| How do you bind Kubernetes RBAC permissions to a ServiceAccount? | Practical | [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md) |

### Additional references for existing questions

- Scheduling and autoscaling: [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md)
- EBS and EFS: [Sapient/DevOps_Engineer.md](../Sapient/DevOps_Engineer.md)
- Control plane failure and rollout recovery: [Sigmoid/DevOps_Engineer_1.md](../Sigmoid/DevOps_Engineer_1.md)
- Resource requests and limits: [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md)
- Helm and AKS networking: [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md)

## Expansion batch 16

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you design a stateful Kubernetes platform to survive an availability zone failure without data loss? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| How do you design multi-region Gateway API routing and avoid conflicting routing decisions? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| How do you investigate intermittent node-induced pod termination despite passing health probes? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| How does elevated etcd latency affect the API server, scheduler and controllers? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| How do you isolate resource consumption, networking and upgrade cycles in a multi-tenant Kubernetes platform? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| How can misconfigured HPA cause cascading failures and how do you prevent them? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| How do you recover when a Kubernetes rollback itself fails? | Practical | [TCS/SRE_1.md](../TCS/SRE_1.md) |

### Additional references for existing questions

- Zero downtime and cluster performance: [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md)
- Taints, HPA and backups: [Syncortex/Release_Engineer.md](../Syncortex/Release_Engineer.md)
- AKS troubleshooting: [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md)
- Architecture and Helm: [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md); [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md)
- Canary and blue-green: [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md)
- PV/PVC, CrashLoopBackOff, Pending pods and revision rollback: [TCS/SRE_1.md](../TCS/SRE_1.md)

## Expansion batch 17

| Question | Difficulty | Sources |
| --- | --- | --- |
| Why use a StatefulSet instead of a Deployment with a PVC for MySQL? | Intermediate | [TCS/SRE_2.md](../TCS/SRE_2.md) |
| Does a StatefulSet guarantee that a replacement pod runs on the same node? | Intermediate | [TCS/SRE_2.md](../TCS/SRE_2.md) |
| What happens when a Deployment sharing one PVC scales from one to three replicas? | Advanced | [TCS/SRE_2.md](../TCS/SRE_2.md) |
| Explain ExternalName and headless Services and their use cases. | Intermediate | [TCS/SRE_2.md](../TCS/SRE_2.md) |
| Why do Deployment pod names contain a ReplicaSet hash and a generated suffix? | Intermediate | [TCS/SRE_2.md](../TCS/SRE_2.md) |
| Which Kubernetes components typically run outside pods? | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| Explain Kubernetes Guaranteed, Burstable and BestEffort QoS classes. | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| What limitations arise when using EBS volumes with EKS? | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| Why are application pods normally not scheduled on control-plane nodes? | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| What is a kubeconfig context and how do you switch between clusters? | Practical | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| What type of database is etcd and why does Kubernetes use it? | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| Compare init containers and sidecar containers. | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |

### Additional references for existing questions

- Architecture and Deployment versus StatefulSet: [Techdome/DevOps_Engineer.md](../Techdome/DevOps_Engineer.md)
- Requests, limits, OOM, probes and upgrades: [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md)
- Production troubleshooting and manifests: [Volkswagen_Group_Digital/DevOps_Engineer.md](../Volkswagen_Group_Digital/DevOps_Engineer.md); [Wipro/DevOps_Engineer_1.md](../Wipro/DevOps_Engineer_1.md)

## Expansion batch 18

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you troubleshoot HTTP 504 Gateway Timeout errors in a containerized application? | Advanced | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| What prerequisites and infrastructure decisions are needed when migrating a monolith to Kubernetes microservices? | Advanced | [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md) |
| How do you size and choose the number of service mesh control planes and data planes? | Advanced | [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md) |
| When is Istio justified compared with simpler alternatives? | Intermediate | [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md) |
| What production-readiness settings should be included in a pod specification? | Practical | [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md) |
| Compare Calico and AWS VPC CNI, including pod IP allocation and CIDR usage. | Intermediate | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |
| Why can pods remain Pending after HPA scales a workload? | Advanced | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |
| How do you provision Karpenter and configure node pools and resource constraints? | Practical | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |
| How do you deploy MongoDB on EKS with persistent storage and availability? | Practical | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |
| Compare Kubernetes Ingress and Gateway API. | Intermediate | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |
| How do you securely enable communication between pods in different namespaces? | Practical | [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md) |

### Additional references for existing questions

- HTTP 403, 404 and 503 troubleshooting and service discovery: [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md)
- CrashLoopBackOff, external access and node failure: [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md)
- Pod networking, replica troubleshooting and autoscaling: [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md)
- ReplicaSet, ConfigMap, Secrets, etcd and control plane failure: [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md)
- Cluster authentication: [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md)
