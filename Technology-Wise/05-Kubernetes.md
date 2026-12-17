# Kubernetes interview questions

[Back to technology index](README.md)

Audited question groups: 180. Difficulty: Beginner, Intermediate, Advanced; Practical is a hands-on format and is mapped to Intermediate unless explicitly advanced. Related variants are consolidated into one numbered study entry. Category-level sources are not individual attributions.

## Networking and traffic

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 1 | What is the purpose of CNI? | Intermediate | Category-level (see below); [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md); [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md) |
| 2 | How do you troubleshoot slow Ingress traffic? | Advanced | Category-level (see below) |
| 3 | How do you implement Kubernetes network policies? | Intermediate | Category-level (see below); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 4 | How do you implement blue-green deployments? How do you implement blue-green deployments in the same namespace and switch traffic using Service selectors? | Advanced | Category-level (see below); [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md); [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md); [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md); [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md) |
| 5 | How does Kubernetes service discovery work? | Intermediate | [Amadeus_Labs/SRE.md](../Amadeus_Labs/SRE.md) |
| 6 | What are the roles of CoreDNS, kube-proxy and the scheduler? Explicitly compare CoreDNS and kube-proxy. | Intermediate | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md); [ITC_Infotech/DevOps_Engineer.md](../ITC_Infotech/DevOps_Engineer.md) |
| 7 | How do you verify that network policies are enforced by the cluster networking implementation? | Intermediate | [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md) |
| 8 | Write microservice Deployment, Service and Ingress manifests. | Intermediate | [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md); [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md); [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md) |
| 9 | How do you implement canary deployments in Kubernetes? How do you route 10% of traffic to a canary and evaluate its health before promotion? Include real-time monitoring and rollback. | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md); [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |
| 10 | How is traffic load-balanced across multiple pods? | Intermediate | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md) |
| 11 | How do you isolate communication between namespaces using NetworkPolicy? How do you securely enable communication between pods in different namespaces? | Intermediate | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md); [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md) |
| 12 | How does pod-to-pod communication work? How do you troubleshoot communication failure between two healthy pods when logs and events show no errors? Explain internal traffic routing. | Intermediate | [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md); [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md); [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
| 13 | What is a service mesh and how does it work? | Intermediate | [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |
| 14 | What is Calico and how does it support Kubernetes networking? | Intermediate | [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md) |
| 15 | How do you install and configure an Ingress controller? | Intermediate | [Infinite_Solutions/DevOps_Engineer.md](../Infinite_Solutions/DevOps_Engineer.md) |
| 16 | How do you troubleshoot a canary deployment when half of requests return HTTP 502? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 17 | How do you isolate HTTP 403 errors affecting external users but not internal users? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 18 | Compare HTTP, TCP, exec and gRPC Kubernetes probes. | Intermediate | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| 19 | During a two-replica rollout, one replacement pod is healthy and the other enters CrashLoopBackOff. Which endpoints receive traffic and why? | Advanced | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| 20 | How do you troubleshoot HTTP 404 from an application gateway when backend services are healthy? | Advanced | [LTIMindtree/DevOps_Engineer_3.md](../LTIMindtree/DevOps_Engineer_3.md) |
| 21 | How do you troubleshoot an AKS application across ingress, application and infrastructure layers when logs are incomplete? | Advanced | [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md) |
| 22 | How do reverse proxies, load balancers, DNS and ingress work together to expose a three-tier application? Trace the request to the application pod. | Intermediate | [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md); [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md); [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
| 23 | How does Istio traffic mirroring work? | Advanced | [Oracle/DevOps_Engineer_2.md](../Oracle/DevOps_Engineer_2.md) |
| 24 | How do you troubleshoot a healthy running pod that receives no user traffic? | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| 25 | Compare Ingress resources and Ingress controllers. Define Kubernetes Ingress. | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md); [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md); [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md) |
| 26 | How do you configure TLS certificates in an Ingress manifest? | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| 27 | How do you evaluate alternatives to ingress-nginx when planning a migration? | Intermediate | [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md) |
| 28 | How do you design an Istio installation for a Kubernetes cluster? | Intermediate | [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md) |
| 29 | Write a one-replica httpd:alpine Deployment with an exec readiness probe running stat /tmp/ready, initial delay 10 seconds and period 5 seconds. | Intermediate | [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md) |
| 30 | How do you design multi-region Gateway API routing and avoid conflicting routing decisions? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| 31 | How do you isolate resource consumption, networking and upgrade cycles in a multi-tenant Kubernetes platform? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| 32 | How do you troubleshoot HTTP 504 Gateway Timeout errors in a containerized application? | Advanced | [Wipro/DevOps_Engineer_2.md](../Wipro/DevOps_Engineer_2.md) |
| 33 | How do you size and choose the number of service mesh control planes and data planes? | Advanced | [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md) |
| 34 | When is Istio justified compared with simpler alternatives? | Intermediate | [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md) |
| 35 | Compare Calico and AWS VPC CNI, including pod IP allocation and CIDR usage. | Intermediate | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |
| 36 | Compare Kubernetes Ingress and Gateway API. | Intermediate | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |

## Storage and stateful workloads

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 37 | Explain Deployment, ReplicaSet, DaemonSet and StatefulSet. Compare a ReplicaSet and a Deployment. Explicitly compare ReplicaSet and DaemonSet. Explicitly compare DaemonSet and StatefulSet. Explicitly compare Deployment and StatefulSet. Define a Deployment. Name default DaemonSets in a typical cluster. | Beginner | Category-level (see below); [Others/DevOps_Engineer_7.md](../Others/DevOps_Engineer_7.md); [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md); [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md); [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md); [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md); [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md); [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md); [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
| 38 | How do multiple pods share persistent storage across nodes? | Advanced | Category-level (see below) |
| 39 | Compare PersistentVolumes and PersistentVolumeClaims. | Beginner | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md); [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| 40 | Compare stateful and stateless workloads and explain how stateless applications manage data. | Intermediate | [Blue_Yonder/DevOps_Engineer.md](../Blue_Yonder/DevOps_Engineer.md) |
| 41 | What is the Container Storage Interface (CSI)? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md); [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md) |
| 42 | Compare static and dynamic persistent storage provisioning. | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 43 | How do you back up a Kubernetes cluster and restore etcd onto a replacement control plane? How do you back up Kubernetes workloads and persistent data? | Advanced | [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md); [Sigmoid/DevOps_Engineer_1.md](../Sigmoid/DevOps_Engineer_1.md); [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md); [Infinite_Solutions/DevOps_Engineer.md](../Infinite_Solutions/DevOps_Engineer.md) |
| 44 | What name does a replacement StatefulSet pod receive when mongo-0 fails? | Intermediate | [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md) |
| 45 | Compare rolling updates for Deployments and StatefulSets. | Advanced | [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md) |
| 46 | How do you respond to an etcd outage in managed EKS? | Advanced | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md) |
| 47 | How do you plan disaster recovery for stateful container workloads? Include Kubernetes disaster recovery management. | Advanced | [Infinite_Solutions/DevOps_Engineer.md](../Infinite_Solutions/DevOps_Engineer.md); [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 48 | How does automatic persistent volume expansion work? | Intermediate | [NPCI/DevOps_Engineer.md](../NPCI/DevOps_Engineer.md) |
| 49 | What is a StorageClass and how does it support dynamic provisioning? | Intermediate | [Netcracker/DevOps_Engineer.md](../Netcracker/DevOps_Engineer.md) |
| 50 | Why would you deploy RabbitMQ as a StatefulSet rather than a Deployment? Why use a StatefulSet instead of a Deployment with a PVC for MySQL? | Intermediate | [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md); [TCS/SRE_2.md](../TCS/SRE_2.md) |
| 51 | How does HPA work with StatefulSets and application-level metrics? | Advanced | [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md) |
| 52 | How can a newly scaled StatefulSet replica serve requests when its PVC is initially empty? | Advanced | [Others/Cloud_Administrator_senior.md](../Others/Cloud_Administrator_senior.md) |
| 53 | How do you troubleshoot a Pending pod caused by disk pressure or storage constraints? | Intermediate | [Others/DevOps_Engineer_14.md](../Others/DevOps_Engineer_14.md) |
| 54 | How do you handle a cluster upgrade blocked by an incompatible storage plugin? | Intermediate | [Others/DevOps_Engineer_14.md](../Others/DevOps_Engineer_14.md) |
| 55 | How do you troubleshoot a PVC stuck in Pending? | Intermediate | [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md) |
| 56 | Why should direct writes to etcd be avoided in Kubernetes? | Intermediate | [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md) |
| 57 | What are Kubernetes persistent volume access modes and when do you use each? | Intermediate | [Publicis_Global_Delivery/DevOps_Engineer.md](../Publicis_Global_Delivery/DevOps_Engineer.md) |
| 58 | How do you schedule a stateful application on a specified Kubernetes node? | Intermediate | [Publicis_Global_Delivery/DevOps_Engineer.md](../Publicis_Global_Delivery/DevOps_Engineer.md) |
| 59 | How do you design a stateful Kubernetes platform to survive an availability zone failure without data loss? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| 60 | How does elevated etcd latency affect the API server, scheduler and controllers? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| 61 | Does a StatefulSet guarantee that a replacement pod runs on the same node? | Intermediate | [TCS/SRE_2.md](../TCS/SRE_2.md) |
| 62 | What happens when a Deployment sharing one PVC scales from one to three replicas? | Advanced | [TCS/SRE_2.md](../TCS/SRE_2.md) |
| 63 | What limitations arise when using EBS volumes with EKS? | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| 64 | What type of database is etcd and why does Kubernetes use it? | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md); [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md) |
| 65 | How do you deploy MongoDB on EKS with persistent storage and availability? | Intermediate | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |

## Scheduling and scaling

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 66 | What are node affinity and pod affinity? Include node anti-affinity. | Intermediate | Category-level (see below); [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 67 | Explain taints and tolerations. Explain why workers are tainted and how to prevent scheduling on a selected node. | Intermediate | Category-level (see below); [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md); [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md); [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| 68 | Explain HPA and Cluster Autoscaler. Explain how to configure Cluster Autoscaler. | Intermediate | Category-level (see below); [Amazon/DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md); [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 69 | Explain Custom Resources and CRDs. | Advanced | Category-level (see below); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| 70 | How do you limit resource usage at namespace level? Include storage quotas for five application teams. | Intermediate | Category-level (see below); [Amadeus_Labs/SRE.md](../Amadeus_Labs/SRE.md); [Amazon/DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md); [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 71 | How do you troubleshoot an HPA that suddenly stops scaling? | Intermediate | [Amadeus_Labs/SRE.md](../Amadeus_Labs/SRE.md) |
| 72 | How do you identify and safely remove orphaned Kubernetes resources? | Intermediate | [Aspire/DevOps_Engineer.md](../Aspire/DevOps_Engineer.md) |
| 73 | Which metrics can trigger HPA scaling? | Intermediate | [Blue_Yonder/DevOps_Engineer.md](../Blue_Yonder/DevOps_Engineer.md) |
| 74 | How do you configure pod memory requests and limits and troubleshoot memory pressure or OOMKilled? | Advanced | [Capgemini/DevOps_Engineer_1.md](../Capgemini/DevOps_Engineer_1.md) |
| 75 | Can workloads run on a Kubernetes control plane node, and what controls scheduling? Why are application pods normally not scheduled on control-plane nodes? | Intermediate | [F5/Associate_Consultant.md](../F5/Associate_Consultant.md); [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| 76 | On a node with 8 vCPU and 32 GB RAM, how many pods requesting 2 vCPU and 10 GB RAM each can be scheduled, assuming no other reservations and a maximum of four replicas? | Intermediate | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 77 | When should you use Vertical Pod Autoscaler? | Intermediate | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 78 | How would you configure CPU-based scaling at 70% utilization, distinguishing replica scaling from CPU allocation changes? | Advanced | [HCL/DevOps_Engineer_software.md](../HCL/DevOps_Engineer_software.md) |
| 79 | Write an HPA manifest and explain its prerequisites. | Intermediate | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| 80 | How do you troubleshoot a memory leak in a deployed service? | Advanced | [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md) |
| 81 | How do you schedule recurring workloads using Kubernetes CronJobs? | Intermediate | [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
| 82 | How do you investigate high pod CPU utilization when application logs show no errors? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 83 | What is CPU throttling in Kubernetes and how do you identify it? | Intermediate | [Netcracker/DevOps_Engineer.md](../Netcracker/DevOps_Engineer.md) |
| 84 | How does Karpenter provision and consolidate worker nodes based on workload requirements? How do you provision Karpenter and configure node pools and resource constraints? | Intermediate | [Others/Cloud_Administrator_senior.md](../Others/Cloud_Administrator_senior.md); [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |
| 85 | How do you troubleshoot scheduling failure due to insufficient memory? | Intermediate | [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md) |
| 86 | How do you migrate workloads between GKE node pools safely? | Intermediate | [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md) |
| 87 | How can a new deployment cause existing pods to fail through resource exhaustion, and how do you prevent it? | Advanced | [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md) |
| 88 | How can misconfigured HPA cause cascading failures and how do you prevent them? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| 89 | Explain Kubernetes Guaranteed, Burstable and BestEffort QoS classes. | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| 90 | Why can pods remain Pending after HPA scales a workload? | Advanced | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |

## Workloads and releases

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 91 | What is a PodDisruptionBudget? | Intermediate | Category-level (see below); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md); [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |
| 92 | Explain Helm chart folder structure. Describe chart contents and integration in your project. Define Helm chart. | Intermediate | Category-level (see below); [Altimetrik/SRE.md](../Altimetrik/SRE.md); [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md); [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md); [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md); [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md); [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md) |
| 93 | How do you securely inject secrets into Helm charts? | Advanced | Category-level (see below) |
| 94 | How does `kubectl rollout undo` work internally? How do you roll back a Deployment to a specific revision using kubectl? | Advanced | Category-level (see below); [Others/DevOps_Engineer_8.md](../Others/DevOps_Engineer_8.md) |
| 95 | Can a pod run with runAsNonRoot set to true and runAsUser set to 0? | Advanced | [Amadeus_Labs/SRE.md](../Amadeus_Labs/SRE.md) |
| 96 | How do you troubleshoot a database connection failure from a pod? | Advanced | [CGI/DevOps_Engineer.md](../CGI/DevOps_Engineer.md) |
| 97 | How do you troubleshoot a pod stuck in Pending state? | Intermediate | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| 98 | How do you troubleshoot mismatched pod labels and selectors? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 99 | What Helm commands do you use to install or upgrade an application? | Intermediate | [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md); [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md) |
| 100 | What is the purpose of Helm template, install and _helpers.tpl? How do you render Helm manifests and inspect the generated output? | Intermediate | [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md); [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md) |
| 101 | Compare a pod and a container. | Beginner | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 102 | Can a single running container belong to two pods? | Intermediate | [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md) |
| 103 | What are init containers and when should you use them? | Intermediate | [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| 104 | What happens internally when kubectl get pods runs? | Intermediate | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| 105 | How do you retrieve logs from a previous container instance after a restart? | Intermediate | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| 106 | How do you diagnose a failed Kubernetes manifest submission? | Intermediate | [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md) |
| 107 | How do you troubleshoot a crashed application when you cannot exec into its pod? | Advanced | [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md) |
| 108 | How do you automate rollback of failed Kubernetes deployments? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 109 | How do you troubleshoot failing liveness and readiness probes? | Intermediate | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| 110 | Does a rolling restart of a single-replica Deployment cause downtime, and what determines the restart sequence? | Advanced | [JPMorgan/DevOps_SRE.md](../JPMorgan/DevOps_SRE.md) |
| 111 | What is the pause container and what happens if it is removed? | Intermediate | [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md) |
| 112 | How do you apply a Kubernetes manifest from standard input without saving a YAML file? | Intermediate | [LTIMindtree/DevOps_Engineer_1.md](../LTIMindtree/DevOps_Engineer_1.md) |
| 113 | How do you deploy three images from ECR or ACR into Kubernetes using manifests? | Intermediate | [LTIMindtree/DevOps_Engineer_3.md](../LTIMindtree/DevOps_Engineer_3.md) |
| 114 | Write a Deployment manifest for two Nginx replicas. | Intermediate | [LTIMindtree/DevOps_Engineer_4.md](../LTIMindtree/DevOps_Engineer_4.md) |
| 115 | How do container restart policies work in Kubernetes? | Intermediate | [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md) |
| 116 | How do you troubleshoot a failed or partially applied Helm release and roll it back safely? | Advanced | [Marsh_McLennan/DevOps_Engineer.md](../Marsh_McLennan/DevOps_Engineer.md); [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| 117 | How do you troubleshoot pods that cannot be evicted during a node drain? | Advanced | [Netcracker/DevOps_Engineer.md](../Netcracker/DevOps_Engineer.md) |
| 118 | Write a Deployment for nginx:1.25 with three replicas, container port 80 and app=web labels, and expose it through a NodePort Service with service port 8080. | Intermediate | [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md) |
| 119 | What is the role of a container runtime in Kubernetes and how do you choose one? | Intermediate | [Oracle/DevOps_Engineer_2.md](../Oracle/DevOps_Engineer_2.md) |
| 120 | How do you deploy one Tomcat pod on each eligible worker node? | Intermediate | [Orion_Innovation/DevOps_Engineer.md](../Orion_Innovation/DevOps_Engineer.md) |
| 121 | Compare a Kubernetes Service and a Deployment. | Intermediate | [Others/DevOps_Engineer_10.md](../Others/DevOps_Engineer_10.md) |
| 122 | Compare a standalone Pod and a Deployment. | Beginner | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 123 | When should multiple containers run in a single pod? | Intermediate | [Others/DevOps_Engineer_2.md](../Others/DevOps_Engineer_2.md) |
| 124 | What happens to existing workloads and new deployments if control plane to worker connectivity fails? | Intermediate | [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md) |
| 125 | How do you add labels and annotations to an existing pod using kubectl? | Intermediate | [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md) |
| 126 | How do you list pods running on a particular node using kubectl? | Intermediate | [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md) |
| 127 | Which KPIs should you validate before retiring old pods after a canary or blue-green deployment? | Advanced | [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md) |
| 128 | Compare ReplicaSet and ReplicationController. | Intermediate | [Sigmoid/DevOps_Engineer_1.md](../Sigmoid/DevOps_Engineer_1.md) |
| 129 | What happens when a liveness probe succeeds but a readiness probe fails? | Intermediate | [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md) |
| 130 | How do you investigate intermittent node-induced pod termination despite passing health probes? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| 131 | How do you recover when a Kubernetes rollback itself fails? | Intermediate | [TCS/SRE_1.md](../TCS/SRE_1.md) |
| 132 | Why do Deployment pod names contain a ReplicaSet hash and a generated suffix? | Intermediate | [TCS/SRE_2.md](../TCS/SRE_2.md) |
| 133 | Which Kubernetes components typically run outside pods? | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| 134 | Compare init containers and sidecar containers. | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| 135 | What production-readiness settings should be included in a pod specification? | Intermediate | [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md) |

## Architecture and administration

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 136 | Explain Kubernetes control plane components. Explain worker components as well as control plane components and their uses. Explain controller manager responsibilities. Discuss creating clusters with Terraform. | Beginner | Category-level (see below); [Accolite/DevOps_Engineer.md](../Accolite/DevOps_Engineer.md); [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md); [CMT/SRE.md](../CMT/SRE.md); [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md); [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md); [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md); [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md); [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md); [F5/Associate_Consultant.md](../F5/Associate_Consultant.md); [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md); [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md) |
| 137 | How do you troubleshoot CrashLoopBackOff? | Intermediate | Category-level (see below); [AMEX/DevOps_Engineer.md](../AMEX/DevOps_Engineer.md); [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md); [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md); [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md) |
| 138 | How do you troubleshoot ImagePullBackOff? | Intermediate | Category-level (see below); [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md) |
| 139 | How do you upgrade an EKS cluster without downtime? Include updating worker nodes. Include on-premises cluster upgrades and post-upgrade validation. | Advanced | Category-level (see below); [Amazon/DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md); [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md); [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md); [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md); [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md); [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md) |
| 140 | How do you configure RBAC in EKS? | Intermediate | Category-level (see below); [Accenture/DevOps_Engineer.md](../Accenture/DevOps_Engineer.md); [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| 141 | Explain rolling updates, maxSurge and maxUnavailable. Explain how rolling updates reduce deployment downtime. | Intermediate | Category-level (see below); [AMEX/DevOps_Engineer.md](../AMEX/DevOps_Engineer.md); [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md) |
| 142 | What are Kubernetes operators? | Advanced | Category-level (see below) |
| 143 | How do you respond to control plane or worker node failure? | Advanced | [Accion_Labs/SRE.md](../Accion_Labs/SRE.md) |
| 144 | How does Kubernetes API endpoint authentication work? | Intermediate | [AMEX/DevOps_Engineer.md](../AMEX/DevOps_Engineer.md) |
| 145 | How do you ensure high availability in Kubernetes? | Advanced | [Accion_Labs/SRE.md](../Accion_Labs/SRE.md) |
| 146 | How do you optimize AKS costs? | Advanced | [Blue_Yonder/DevOps_Engineer.md](../Blue_Yonder/DevOps_Engineer.md) |
| 147 | Compare ClusterRole and ClusterRoleBinding. | Beginner | [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md) |
| 148 | Compare labels and annotations. | Beginner | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 149 | What happens internally when kubectl apply is executed? | Intermediate | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 150 | How do you coordinate startup dependencies between workloads? | Advanced | [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md) |
| 151 | Explain Kubernetes Service types. | Beginner | [Capgemini/DevOps_Engineer_3.md](../Capgemini/DevOps_Engineer_3.md) |
| 152 | What are Kubernetes namespaces? Describe the namespace count in your project. | Beginner | [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md); [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 153 | How do you expose an application internally without NodePort or LoadBalancer? | Intermediate | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md) |
| 154 | What is a ConfigMap? | Beginner | [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md); [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md) |
| 155 | How do you troubleshoot a node that cannot join a Kubernetes cluster? | Intermediate | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 156 | Compare Kubernetes control plane and data plane. | Beginner | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 157 | What happens when one of three Kubernetes control plane nodes fails? | Advanced | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| 158 | How do you implement A/B testing for Kubernetes workloads? | Intermediate | [IBM/DevOps_Engineer_1.md](../IBM/DevOps_Engineer_1.md) |
| 159 | How do you troubleshoot an unhealthy EKS node group before deploying workloads? Include preventive steps after diagnosing an unhealthy node group. | Advanced | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md) |
| 160 | How do you diagnose intermittent health check failures in AKS? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 161 | How do you investigate recurring ten-second latency spikes every fifteen minutes in AKS without recent code changes? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 162 | How do you perform zero-downtime database migrations in distributed applications? | Advanced | [JPMorgan/DevOps_Engineer_senior.md](../JPMorgan/DevOps_Engineer_senior.md) |
| 163 | How do you configure a stable external IP for a Kubernetes Service? | Intermediate | [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md) |
| 164 | Compare Role and RoleBinding and configure namespace-scoped read-only access. | Intermediate | [Netcracker/DevOps_Engineer.md](../Netcracker/DevOps_Engineer.md) |
| 165 | How do you diagnose a NotReady worker node beyond basic kubectl checks when the other 29 nodes are healthy? | Advanced | [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| 166 | Compare Docker Swarm and Kubernetes for a three-tier application. | Intermediate | [One2N/DevOps_Engineer.md](../One2N/DevOps_Engineer.md) |
| 167 | Compare Kubernetes ConfigMaps and Secrets. | Beginner | [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md) |
| 168 | When would you choose on-premises Kubernetes rather than managed EKS? | Intermediate | [Others/Cloud_Administrator_senior.md](../Others/Cloud_Administrator_senior.md) |
| 169 | When would you choose a NodePort Service instead of a LoadBalancer Service? | Intermediate | [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md) |
| 170 | What is an OpenShift image pull secret? | Intermediate | [Others/DevOps_Engineer_14.md](../Others/DevOps_Engineer_14.md) |
| 171 | What happens when targetPort is omitted from a Service? | Intermediate | [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md) |
| 172 | How do you securely access a private EKS API endpoint using kubectl? | Intermediate | [Sapient/DevOps_Engineer.md](../Sapient/DevOps_Engineer.md) |
| 173 | How do you bind Kubernetes RBAC permissions to a ServiceAccount? | Intermediate | [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md) |
| 174 | Explain ExternalName and headless Services and their use cases. | Intermediate | [TCS/SRE_2.md](../TCS/SRE_2.md) |
| 175 | What is a kubeconfig context and how do you switch between clusters? | Intermediate | [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md) |
| 176 | What prerequisites and infrastructure decisions are needed when migrating a monolith to Kubernetes microservices? | Advanced | [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md) |

## Source-content audit additions — Batch 1

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 177 | How do Kubernetes resource requests and limits ensure pods receive appropriate resources? (Original assessment wording is ambiguous.) | Intermediate | [Alphadyne/DevOps_Engineer_2.md](../Alphadyne/DevOps_Engineer_2.md); [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md); [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md) |
| 178 | What is defined in a Helm values.yaml file? | Beginner | [Altimetrik/SRE.md](../Altimetrik/SRE.md) |
| 179 | How do you troubleshoot a failing or terminating application pod in GKE during deployment? | Advanced | [Altimetrik/SRE.md](../Altimetrik/SRE.md) |
| 180 | Describe how you optimized Kubernetes deployment configurations and your role. | Advanced | [Altimetrik/SRE.md](../Altimetrik/SRE.md) |

## Source-content audit additions — Batch 2

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 181 | How do you troubleshoot an application inaccessible to end users despite configured Ingress? | Advanced | [Amadeus_Labs/SRE.md](../Amadeus_Labs/SRE.md) |
| 182 | What happens to stored database data when a database pod fails, with and without persistent storage? | Intermediate | [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md) |
| 183 | How do you create and manage Kubernetes clusters across multiple regions? Include zero-downtime upgrades across regions. | Intermediate | [Amazon/DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md); [EPAM/DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md) |

## Initial category-level sources

- [SquareOps — DevOps_Engineer.md](../SquareOps/DevOps_Engineer.md)
- [EPAM — DevOps_Engineer_3.md](../EPAM/DevOps_Engineer_3.md)
- [Deloitte — DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md)
- [Amazon — DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md)
- [Amazon — DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md)
- [Virtusa — Tech_Lead.md](../Virtusa/Tech_Lead.md)
- [Sigmoid — DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md)

## Additional topic-level source references

- Architecture, affinity, taints, resource limits and blue-green deployments: [Capgemini/DevOps_Engineer_2.md](../Capgemini/DevOps_Engineer_2.md)
- Zero-downtime upgrades and restarting pods: [Cisco/DevOps_Engineer.md](../Cisco/DevOps_Engineer.md)
- DaemonSet versus StatefulSet: [CTS/DevOps_Engineer_2.md](../CTS/DevOps_Engineer_2.md)
- Architecture and Helm charts: [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md)
- Zero-downtime EKS upgrade: [Deloitte/DevOps_Engineer_4.md](../Deloitte/DevOps_Engineer_4.md); [EPAM/DevOps_Engineer_2.md](../EPAM/DevOps_Engineer_2.md)
- CRDs, RBAC and autoscaling: [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md)
- Deployment strategies and ingress request flow: [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md)
- PDB and CrashLoopBackOff: [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md)
- Architecture and Ingress: [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md)
- CSI, CNI, Helm structure and CrashLoopBackOff: [Encora/DevOps_Engineer.md](../Encora/DevOps_Engineer.md)
- Namespaces, requests and limits, HPA, Cluster Autoscaler and EKS upgrades: [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md)
- PV/PVC, architecture, StatefulSets and EKS upgrades: [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md)
- DaemonSets, taints and resource requests: [HCL/DevOps_Engineer_3.md](../HCL/DevOps_Engineer_3.md)
- Deployment and Service manifests, ReplicaSets and Helm chart structure: [Hexaware/DevOps_Engineer.md](../Hexaware/DevOps_Engineer.md)
- Pod communication: [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md)
- CoreDNS, kube-proxy and ingress traffic flow: [ITC_Infotech/DevOps_Engineer.md](../ITC_Infotech/DevOps_Engineer.md)
- Cluster backup and recovery: [Infinite_Solutions/DevOps_Engineer.md](../Infinite_Solutions/DevOps_Engineer.md)
- Architecture and blue-green deployments: [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md)
- Workload types, traffic routing and pod/node troubleshooting: [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md)
- HPA and pod affinity: [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md)
- CrashLoopBackOff: [Infosys/SRE.md](../Infosys/SRE.md)
- Service types: [Intact_Green_Services/DevOps_Engineer.md](../Intact_Green_Services/DevOps_Engineer.md)
- HPA and blue-green deployment: [JPMorgan/DevOps_Engineer_1.md](../JPMorgan/DevOps_Engineer_1.md)
- Architecture, scheduling, Services and failed pods: [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md)
- Architecture: [LTIMindtree/DevOps_Engineer_2.md](../LTIMindtree/DevOps_Engineer_2.md); [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md)
- EKS upgrades: [LTIMindtree/DevOps_Engineer_4.md](../LTIMindtree/DevOps_Engineer_4.md)
- Blue-green, canary and CrashLoopBackOff: [LTIMindtree/DevOps_Engineer_L2.md](../LTIMindtree/DevOps_Engineer_L2.md)
- Ingress and kube-proxy: [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md)
- CNI, CSI, static and dynamic provisioning and direct pod communication: [NPCI/DevOps_Engineer.md](../NPCI/DevOps_Engineer.md)
- Ingress troubleshooting, CRDs, upgrades, node scheduling and network policies: [Netcracker/DevOps_Engineer.md](../Netcracker/DevOps_Engineer.md)
- Pod failure states and worker failure: [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md)
- Deployment, StatefulSet and Helm: [Nice/SRE_1.md](../Nice/SRE_1.md); [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md); [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md); [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md)
- High availability, scaling and rollback: [Nice/SRE_2.md](../Nice/SRE_2.md)
- Control plane scheduling and pod troubleshooting: [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md); [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md)
- Networking, affinity, taints and tolerations: [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md); [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md)
- Private database connectivity and manifests: [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md)
- Init containers and PodDisruptionBudget: [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md)
- Namespace RBAC, ingress, service types and CRDs: [Oracle/DevOps_Engineer_2.md](../Oracle/DevOps_Engineer_2.md)
- Tomcat manifests and external access: [Orion_Innovation/DevOps_Engineer.md](../Orion_Innovation/DevOps_Engineer.md)
- Architecture, node joining, HPA, VPA, scheduling, Pending pods, EKS upgrades and Helm: [Others/Cloud_Administrator_senior.md](../Others/Cloud_Administrator_senior.md)
- Pending pods: [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md)
- Architecture, Swarm comparison, blue-green, canary, etcd failure and services: [Others/DevOps_Engineer_10.md](../Others/DevOps_Engineer_10.md)
- Architecture, deployment strategies and probes: [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md)
- Upgrade, drain and operators: [Others/DevOps_Engineer_14.md](../Others/DevOps_Engineer_14.md)
- Helm, rolling updates, service discovery and image pull errors: [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md)
- Resource requests and limits: [Others/DevOps_Engineer_16.md](../Others/DevOps_Engineer_16.md)
- Node failure and joining: [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md)
- Affinity, probes, selectors and init containers: [Others/DevOps_Engineer_4.md](../Others/DevOps_Engineer_4.md)
- Architecture, taints, StatefulSet, PDB, PV/PVC, kubelet, kube-proxy and namespaces: [Others/DevOps_Engineer_6.md](../Others/DevOps_Engineer_6.md)
- ConfigMaps and Deployment manifests: [Others/DevOps_Engineer_7.md](../Others/DevOps_Engineer_7.md)
- HPA, StatefulSet and blue-green: [Others/DevOps_Engineer_8.md](../Others/DevOps_Engineer_8.md)
- ImagePullBackOff and scheduler: [Others/SRE.md](../Others/SRE.md)
- ClusterIP versus NodePort and zero-downtime upgrades: [Perfios/DevOps_Engineer.md](../Perfios/DevOps_Engineer.md)
- Cluster upgrades, affinity, HPA and VPA: [Persistent_Systems/DevOps_Engineer_1.md](../Persistent_Systems/DevOps_Engineer_1.md)
- Pod communication and EKS scaling: [Persistent_Systems/DevOps_Engineer_3.md](../Persistent_Systems/DevOps_Engineer_3.md)
- Cluster upgrade and disruption budgets (source says PDP): [Publicis_Global_Delivery/DevOps_Engineer.md](../Publicis_Global_Delivery/DevOps_Engineer.md)
- Service types: [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md)
- CrashLoopBackOff and Deployment versus StatefulSet: [Rapidsoft/DevOps_Engineer.md](../Rapidsoft/DevOps_Engineer.md)
- Scheduling and autoscaling: [SAP/DevOps_Engineer.md](../SAP/DevOps_Engineer.md)
- EBS and EFS: [Sapient/DevOps_Engineer.md](../Sapient/DevOps_Engineer.md)
- Control plane failure and rollout recovery: [Sigmoid/DevOps_Engineer_1.md](../Sigmoid/DevOps_Engineer_1.md)
- Resource requests and limits: [Sigmoid/DevOps_Engineer_2.md](../Sigmoid/DevOps_Engineer_2.md)
- Helm and AKS networking: [Sonata_Software/DevOps_Engineer_1.md](../Sonata_Software/DevOps_Engineer_1.md)
- Zero downtime and cluster performance: [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md)
- Taints, HPA and backups: [Syncortex/Release_Engineer.md](../Syncortex/Release_Engineer.md)
- AKS troubleshooting: [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md)
- Architecture and Helm: [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md); [Synechron/DevOps_Engineer_3.md](../Synechron/DevOps_Engineer_3.md)
- Canary and blue-green: [TCS/DevOps_Engineer_2.md](../TCS/DevOps_Engineer_2.md)
- PV/PVC, CrashLoopBackOff, Pending pods and revision rollback: [TCS/SRE_1.md](../TCS/SRE_1.md)
- Architecture and Deployment versus StatefulSet: [Techdome/DevOps_Engineer.md](../Techdome/DevOps_Engineer.md)
- Requests, limits, OOM, probes and upgrades: [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md)
- Production troubleshooting and manifests: [Volkswagen_Group_Digital/DevOps_Engineer.md](../Volkswagen_Group_Digital/DevOps_Engineer.md); [Wipro/DevOps_Engineer_1.md](../Wipro/DevOps_Engineer_1.md)
- HTTP 403, 404 and 503 troubleshooting and service discovery: [Wipro/DevOps_Engineer_3.md](../Wipro/DevOps_Engineer_3.md)
- CrashLoopBackOff, external access and node failure: [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md)
- Pod networking, replica troubleshooting and autoscaling: [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md)
- ReplicaSet, ConfigMap, Secrets, etcd and control plane failure: [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md)
- Cluster authentication: [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md)

## Frequently referenced question groups

Candidate distinct company-folder counts from explicit links only; not verified interview frequency.

- How do you implement blue-green deployments? How do you implement blue-green deployments in the same namespace and switch traffic using Service selectors? — 2 company folders
- How do you implement canary deployments in Kubernetes? How do you route 10% of traffic to a canary and evaluate its health before promotion? — 2 company folders
- How do you isolate communication between namespaces using NetworkPolicy? How do you securely enable communication between pods in different namespaces? — 2 company folders
- How does pod-to-pod communication work? How do you troubleshoot communication failure between two healthy pods when logs and events show no errors? — 2 company folders
- How do you back up a Kubernetes cluster and restore etcd onto a replacement control plane? How do you back up Kubernetes workloads and persistent data? — 2 company folders
- How do you plan disaster recovery for stateful container workloads? — 2 company folders
- Why would you deploy RabbitMQ as a StatefulSet rather than a Deployment? Why use a StatefulSet instead of a Deployment with a PVC for MySQL? — 2 company folders
- Can workloads run on a Kubernetes control plane node, and what controls scheduling? Why are application pods normally not scheduled on control-plane nodes? — 2 company folders
- How does Karpenter provision and consolidate worker nodes based on workload requirements? How do you provision Karpenter and configure node pools and resource constraints? — 2 company folders
- What is the purpose of Helm template, install and _helpers.tpl? How do you render Helm manifests and inspect the generated output? — 2 company folders

## Source-content audit additions — Batch 4

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 184 | Which command accesses a running pod, and how do you define or create a Kubernetes object? | Intermediate | [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md) |

## Source-content audit additions — Batch 5

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 185 | Compare rolling, blue-green and canary deployments. Which would you choose for a mission-critical application and why? Explain redeployment without downtime. | Intermediate | [EXL_Service/DevOps_Engineer.md](../EXL_Service/DevOps_Engineer.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md); [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md); [IBM/DevOps_Engineer_2.md](../IBM/DevOps_Engineer_2.md) |
| 186 | What is a Kubernetes Service and why is it used? | Beginner | [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |
| 187 | What is a Kubernetes PersistentVolume? | Beginner | [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md) |

## Source-content audit additions — Batch 6

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 188 | Compare PersistentVolume and PersistentVolumeClaim in Kubernetes. | Beginner | [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md) |

## Source-content audit additions — Batch 7

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 189 | Describe Kubernetes or EKS issues you encountered and how you resolved them. | Intermediate | [IBM/DevOps_Engineer_3.md](../IBM/DevOps_Engineer_3.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
| 190 | Which basic kubectl commands do you use daily? | Beginner | [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
| 191 | What is a Kubernetes pod? | Beginner | [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
