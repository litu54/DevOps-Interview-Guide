# Docker interview questions

[Back to technology index](README.md)

Audited question groups: 45. Difficulty: Beginner, Intermediate, Advanced; Practical is a hands-on format and is mapped to Intermediate unless explicitly advanced. Related variants are consolidated into one numbered study entry. Category-level sources are not individual attributions.

## Images and Dockerfiles

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 1 | What is the difference between CMD and ENTRYPOINT? | Beginner | Category-level (see below); [Akamai/SRE.md](../Akamai/SRE.md); [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md); [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md); [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md) |
| 2 | Write a three-stage Dockerfile. Include basic Dockerfile instructions and reasons for multistage builds. | Intermediate | Category-level (see below); [CGI/DevOps_Engineer.md](../CGI/DevOps_Engineer.md); [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md); [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md); [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md); [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md); [HCL/DevOps_Engineer_software.md](../HCL/DevOps_Engineer_software.md); [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
| 3 | How are Docker image layers created? | Intermediate | Category-level (see below); [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |
| 4 | What happens to intermediate images in a multi-stage build? | Advanced | Category-level (see below) |
| 5 | What happens when multiple CMD or ENTRYPOINT instructions are defined? | Intermediate | Category-level (see below) |
| 6 | How do you pass environment variables during Docker builds? | Intermediate | Category-level (see below); [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md) |
| 7 | How do you build, tag and push an image to Docker Hub? | Intermediate | Category-level (see below); [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md) |
| 8 | What is the difference between COPY and RUN? | Beginner | Category-level (see below) |
| 9 | How do you manage container images during CI? | Intermediate | Category-level (see below); [Amazon/DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md) |
| 10 | How do you scan Docker images during build and at registry level? | Advanced | Category-level (see below); [Deloitte/DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md) |
| 11 | How do you reduce Docker image size? How do you optimize container images for fast cold starts? | Intermediate | [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md); [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| 12 | Compare Dockerfile COPY and ADD. | Beginner | [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| 13 | Which registry does docker pull use by default, and how do you pull from a private registry? | Beginner | [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md) |
| 14 | Compare a Docker image and a container. | Beginner | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |
| 15 | How do you troubleshoot Docker image build failures? | Intermediate | [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md) |
| 16 | How do you configure Docker build caching and explain what happens to layers 6–10 when layer 5 changes? | Advanced | [Marsh_McLennan/DevOps_Engineer.md](../Marsh_McLennan/DevOps_Engineer.md); [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| 17 | How do you manage image versions and tags in Amazon ECR? | Intermediate | [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md) |
| 18 | Write a Dockerfile for a Java application. | Intermediate | [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md) |
| 19 | What happens when the application listening port differs from the Dockerfile EXPOSE port or published host port? | Intermediate | [Others/DevOps_Engineer_10.md](../Others/DevOps_Engineer_10.md) |
| 20 | What is a Docker base image and when can FROM scratch be used? | Intermediate | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| 21 | How do you build, authenticate and push a Docker image to Azure Container Registry? | Intermediate | [Others/DevOps_Engineer_6.md](../Others/DevOps_Engineer_6.md) |
| 22 | How do you create a non-root user in a Dockerfile and run the application as that user? | Intermediate | [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md) |
| 23 | How do you remove Docker containers and images? | Beginner | [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md) |

## Networking and storage

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 24 | Explain Docker storage drivers. | Intermediate | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |
| 25 | Explain Docker network types and how to isolate communication between containers. What is the default Docker network when running a standalone container? | Intermediate | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md); [Techdome/DevOps_Engineer.md](../Techdome/DevOps_Engineer.md) |
| 26 | How do you publish a Tomcat container port 8080 on host port 9090? | Intermediate | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md) |
| 27 | Compare Docker volumes and explain safe use of docker prune. How do you investigate and reclaim excessive Docker disk usage without deleting required data? | Intermediate | [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md); [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md) |
| 28 | Can Docker run inside a container? Compare Docker-in-Docker and socket mounting. | Intermediate | [LTIMindtree/DevOps_Engineer_1.md](../LTIMindtree/DevOps_Engineer_1.md) |
| 29 | How do you troubleshoot packet loss inside a container when the application is accessible externally? | Intermediate | [NPCI/DevOps_Engineer.md](../NPCI/DevOps_Engineer.md) |
| 30 | Compare Docker bind mounts and managed volumes. | Intermediate | [TCS/SRE_2.md](../TCS/SRE_2.md); [Techdome/DevOps_Engineer.md](../Techdome/DevOps_Engineer.md) |

## Runtime and orchestration

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 31 | What is the difference between Docker and Kubernetes? | Beginner | [AMEX/DevOps_Engineer.md](../AMEX/DevOps_Engineer.md) |
| 32 | Compare virtual machines and Docker containers, including kernel sharing. | Beginner | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |
| 33 | Explain Linux cgroups and namespaces in Docker. Source term C name is ambiguous; clarify whether cgroups is intended. | Intermediate | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |
| 34 | Compare docker run and docker exec. | Beginner | [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| 35 | What is Docker Compose and how do you use it for multi-container applications? Compare Docker and Docker Compose. | Intermediate | [HCL/DevOps_Engineer_software.md](../HCL/DevOps_Engineer_software.md); [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md) |
| 36 | Which alternative container registries can you use when Docker Hub access fails, and how do you authenticate and push? | Intermediate | [Intact_Green_Services/DevOps_Engineer.md](../Intact_Green_Services/DevOps_Engineer.md) |
| 37 | How do you containerize a legacy monolithic application? | Intermediate | [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md) |
| 38 | How does Docker Compose depends_on work and how do you account for service readiness? | Intermediate | [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md) |
| 39 | How do you retrieve Docker container logs? | Intermediate | [NPCI/DevOps_Engineer.md](../NPCI/DevOps_Engineer.md) |
| 40 | Explain Docker architecture, including client, daemon and container runtime. | Intermediate | [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md) |
| 41 | How do you roll back a failed standalone Docker container deployment? | Intermediate | [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md) |
| 42 | How do you stream logs from a specific path inside a Docker container to S3? | Intermediate | [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md) |
| 43 | Why might a container exit immediately in production even though the application works locally? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| 44 | What does privileged mode in Docker do, and what risks does it introduce? | Intermediate | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |
| 45 | Which Docker commands list running and stopped containers? | Beginner | [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md) |

## Initial category-level sources

- [Deloitte — DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md)
- [Sigmoid — DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md)
- [Virtusa — Tech_Lead.md](../Virtusa/Tech_Lead.md)
- [Amazon — DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md)
- [Amazon — DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md)

## Additional topic-level source references

- CMD versus ENTRYPOINT: [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md)
- Docker purpose: [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md)
- Dockerfile construction: [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md); [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md)
- Multi-stage builds: [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md)
- Dockerfile construction: [HCL/DevOps_Engineer_software.md](../HCL/DevOps_Engineer_software.md)
- Dockerfile and CMD versus ENTRYPOINT: [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md)
- Image size reduction: [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md); [Intact_Green_Services/DevOps_Engineer.md](../Intact_Green_Services/DevOps_Engineer.md)
- CMD versus ENTRYPOINT: [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md)
- Dockerfile: [LTIMindtree/DevOps_Engineer_2.md](../LTIMindtree/DevOps_Engineer_2.md); [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md)
- Compose and virtualization comparison: [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md)
- Image size and multi-stage builds: [Marsh_McLennan/DevOps_Engineer.md](../Marsh_McLennan/DevOps_Engineer.md); [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md)
- Compose startup dependencies: [NPCI/DevOps_Engineer.md](../NPCI/DevOps_Engineer.md)
- CMD versus ENTRYPOINT and COPY versus ADD: [Nice/SRE_1.md](../Nice/SRE_1.md); [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md)
- Multi-stage builds and image layers: [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md); [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md)
- Dockerfile construction: [Others/DevOps_Engineer_10.md](../Others/DevOps_Engineer_10.md); [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md)
- ADD versus COPY and CMD versus ENTRYPOINT: [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md)
- Image size optimization: [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md); [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md)
- CMD versus ENTRYPOINT: [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md)
- COPY versus ADD and CMD versus ENTRYPOINT: [Others/DevOps_Engineer_6.md](../Others/DevOps_Engineer_6.md)
- Dockerfile and multi-stage builds: [Others/DevOps_Engineer_7.md](../Others/DevOps_Engineer_7.md)
- COPY versus ADD, image size and build arguments: [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md)
- Docker Swarm: [Rapidsoft/DevOps_Engineer.md](../Rapidsoft/DevOps_Engineer.md)
- Custom image creation: [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md)
- Dockerfile and CMD versus ENTRYPOINT: [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md)
- ADD versus COPY and Compose versus Kubernetes: [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md)
- COPY versus ADD, layer caching and image size: [TCS/SRE_2.md](../TCS/SRE_2.md); [Wipro/DevOps_Engineer_1.md](../Wipro/DevOps_Engineer_1.md)
- Networking and image versus container: [Techdome/DevOps_Engineer.md](../Techdome/DevOps_Engineer.md)
- Port publishing: [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md)
- Container exit troubleshooting: [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md)
- Multi-stage builds and layer caching: [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md)
- Networking and Dockerfile instructions: [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md); [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md)

## Frequently referenced question groups

Candidate distinct company-folder counts from explicit links only; not verified interview frequency.

- How do you reduce Docker image size? How do you optimize container images for fast cold starts? — 2 company folders
- How do you configure Docker build caching and explain what happens to layers 6–10 when layer 5 changes? — 2 company folders
- Explain Docker network types and how to isolate communication between containers. What is the default Docker network when running a standalone container? — 2 company folders
- Compare Docker volumes and explain safe use of docker prune. How do you investigate and reclaim excessive Docker disk usage without deleting required data? — 2 company folders
- Compare Docker bind mounts and managed volumes. — 2 company folders
- What is Docker Compose and how do you use it for multi-container applications? Compare Docker and Docker Compose. — 2 company folders

## Source-content audit additions — Batch 5

| No. | Question / related variants | Difficulty | Source references |
| --- | --- | --- | --- |
| 46 | What is the purpose of Docker? | Beginner | [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md); [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md) |
