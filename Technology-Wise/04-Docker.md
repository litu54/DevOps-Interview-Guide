# Docker interview questions

[Back to technology index](README.md)

Initial curated classification from eight company interview files. Questions are paraphrased and consolidated; difficulty labels are editorial estimates. Sources below are category-level references, not individual question attributions.

| No. | Question | Difficulty |
| --- | --- | --- |
| 1 | What is the difference between CMD and ENTRYPOINT? | Basic |
| 2 | Write a three-stage Dockerfile. | Practical |
| 3 | How are Docker image layers created? | Intermediate |
| 4 | What happens to intermediate images in a multi-stage build? | Advanced |
| 5 | What happens when multiple CMD or ENTRYPOINT instructions are defined? | Intermediate |
| 6 | How do you pass environment variables during Docker builds? | Practical |
| 7 | How do you build, tag and push an image to Docker Hub? | Practical |
| 8 | What is the difference between COPY and RUN? | Basic |
| 9 | How do you manage container images during CI? | Intermediate |
| 10 | How do you scan Docker images during build and at registry level? | Advanced |

## Source files

- [Deloitte — DevOps_Engineer_2.md](../Deloitte/DevOps_Engineer_2.md)
- [Sigmoid — DevOps_Engineer_4.md](../Sigmoid/DevOps_Engineer_4.md)
- [Virtusa — Tech_Lead.md](../Virtusa/Tech_Lead.md)
- [Amazon — DevOps_Consultant_1.md](../Amazon/DevOps_Consultant_1.md)
- [Amazon — DevOps_Consultant_2.md](../Amazon/DevOps_Consultant_2.md)

## Expansion batch 1

| Question | Difficulty | Source |
| --- | --- | --- |
| What is the difference between Docker and Kubernetes? | Basic | [AMEX/DevOps_Engineer.md](../AMEX/DevOps_Engineer.md) |

## Expansion batch 2

| Question | Difficulty | Sources |
| --- | --- | --- |
| Compare virtual machines and Docker containers, including kernel sharing. | Basic | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |
| Explain Docker storage drivers. | Intermediate | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |
| Explain Docker network types and how to isolate communication between containers. | Intermediate | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |
| Explain Linux cgroups and namespaces in Docker. | Intermediate | [Arrise_Solutions/DevOps_Engineer.md](../Arrise_Solutions/DevOps_Engineer.md) |

## Expansion batch 3

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you reduce Docker image size? | Practical | [CTS/DevOps_Engineer_3.md](../CTS/DevOps_Engineer_3.md) |

## Expansion batch 4

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you publish a Tomcat container port 8080 on host port 9090? | Practical | [Deloitte/DevOps_Engineer_3.md](../Deloitte/DevOps_Engineer_3.md) |
| Compare Dockerfile COPY and ADD. | Basic | [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |
| Compare docker run and docker exec. | Basic | [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md) |

### Additional references for existing questions

- CMD versus ENTRYPOINT: [EPAM/DevOps_Engineer_1.md](../EPAM/DevOps_Engineer_1.md)
- Docker purpose: [EY/DevOps_Engineer_1.md](../EY/DevOps_Engineer_1.md); [EY/DevOps_Engineer_2.md](../EY/DevOps_Engineer_2.md)

## Expansion batch 5

| Question | Difficulty | Sources |
| --- | --- | --- |
| Which registry does docker pull use by default, and how do you pull from a private registry? | Basic | [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md) |
| Compare a Docker image and a container. | Basic | [Flentas/DevOps_Engineer.md](../Flentas/DevOps_Engineer.md) |

### Additional references for existing questions

- Dockerfile construction: [Emphasis/DevOps_Engineer_1.md](../Emphasis/DevOps_Engineer_1.md); [HCL/DevOps_Engineer_1.md](../HCL/DevOps_Engineer_1.md)
- Multi-stage builds: [HCL/DevOps_Engineer_2.md](../HCL/DevOps_Engineer_2.md)

## Expansion batch 6

| Question | Difficulty | Sources |
| --- | --- | --- |
| What is Docker Compose and how do you use it for multi-container applications? | Intermediate | [HCL/DevOps_Engineer_software.md](../HCL/DevOps_Engineer_software.md) |

### Additional references for existing questions

- Dockerfile construction: [HCL/DevOps_Engineer_software.md](../HCL/DevOps_Engineer_software.md)

## Expansion batch 7

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you troubleshoot Docker image build failures? | Practical | [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md) |
| Which alternative container registries can you use when Docker Hub access fails, and how do you authenticate and push? | Practical | [Intact_Green_Services/DevOps_Engineer.md](../Intact_Green_Services/DevOps_Engineer.md) |

### Additional references for existing questions

- Dockerfile and CMD versus ENTRYPOINT: [Infosys/DevOps_Engineer_1.md](../Infosys/DevOps_Engineer_1.md); [Infosys/DevOps_Engineer_2.md](../Infosys/DevOps_Engineer_2.md)
- Image size reduction: [Infosys/DevOps_Engineer_3.md](../Infosys/DevOps_Engineer_3.md); [Intact_Green_Services/DevOps_Engineer.md](../Intact_Green_Services/DevOps_Engineer.md)

## Expansion batch 8

| Question | Difficulty | Sources |
| --- | --- | --- |
| Compare Docker volumes and explain safe use of docker prune. | Intermediate | [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md) |
| Can Docker run inside a container? Compare Docker-in-Docker and socket mounting. | Intermediate | [LTIMindtree/DevOps_Engineer_1.md](../LTIMindtree/DevOps_Engineer_1.md) |
| How do you containerize a legacy monolithic application? | Practical | [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md) |
| How does Docker Compose depends_on work and how do you account for service readiness? | Intermediate | [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md) |

### Additional references for existing questions

- CMD versus ENTRYPOINT: [Koerber_Pharma/DevOps_Engineer.md](../Koerber_Pharma/DevOps_Engineer.md)
- Dockerfile: [LTIMindtree/DevOps_Engineer_2.md](../LTIMindtree/DevOps_Engineer_2.md); [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md)
- Compose and virtualization comparison: [L_and_T/DevOps_Engineer.md](../L_and_T/DevOps_Engineer.md)

## Expansion batch 9

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you configure Docker build caching and explain what happens to layers 6–10 when layer 5 changes? | Advanced | [Marsh_McLennan/DevOps_Engineer.md](../Marsh_McLennan/DevOps_Engineer.md); [Nextturn/DevOps_Engineer.md](../Nextturn/DevOps_Engineer.md) |
| How do you troubleshoot packet loss inside a container when the application is accessible externally? | Practical | [NPCI/DevOps_Engineer.md](../NPCI/DevOps_Engineer.md) |
| How do you retrieve Docker container logs? | Practical | [NPCI/DevOps_Engineer.md](../NPCI/DevOps_Engineer.md) |
| How do you manage image versions and tags in Amazon ECR? | Practical | [Moodys/MLOps_Engineer.md](../Moodys/MLOps_Engineer.md) |

### Additional references for existing questions

- Image size and multi-stage builds: [Marsh_McLennan/DevOps_Engineer.md](../Marsh_McLennan/DevOps_Engineer.md); [NUOS_INFO_Systems/DevOps_Engineer.md](../NUOS_INFO_Systems/DevOps_Engineer.md)
- Compose startup dependencies: [NPCI/DevOps_Engineer.md](../NPCI/DevOps_Engineer.md)

## Expansion batch 10

| Question | Difficulty | Sources |
| --- | --- | --- |
| Write a Dockerfile for a Java application. | Practical | [OPT_IT/DevOps_Engineer.md](../OPT_IT/DevOps_Engineer.md) |

### Additional references for existing questions

- CMD versus ENTRYPOINT and COPY versus ADD: [Nice/SRE_1.md](../Nice/SRE_1.md); [Nisum_Technologies/DevOps_Engineer.md](../Nisum_Technologies/DevOps_Engineer.md)
- Multi-stage builds and image layers: [Nitor_Infotech/DevOps_Engineer.md](../Nitor_Infotech/DevOps_Engineer.md); [Oracle/DevOps_Engineer.md](../Oracle/DevOps_Engineer.md)

## Expansion batch 11

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you investigate and reclaim excessive Docker disk usage without deleting required data? | Practical | [Others/DevOps_Engineer_1.md](../Others/DevOps_Engineer_1.md) |
| What happens when the application listening port differs from the Dockerfile EXPOSE port or published host port? | Intermediate | [Others/DevOps_Engineer_10.md](../Others/DevOps_Engineer_10.md) |

### Additional references for existing questions

- Dockerfile construction: [Others/DevOps_Engineer_10.md](../Others/DevOps_Engineer_10.md); [Others/DevOps_Engineer_11.md](../Others/DevOps_Engineer_11.md); [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md)
- ADD versus COPY and CMD versus ENTRYPOINT: [Others/DevOps_Engineer_12.md](../Others/DevOps_Engineer_12.md)

## Expansion batch 12

| Question | Difficulty | Sources |
| --- | --- | --- |
| What is a Docker base image and when can FROM scratch be used? | Intermediate | [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md) |
| Explain Docker architecture, including client, daemon and container runtime. | Intermediate | [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md) |
| How do you roll back a failed standalone Docker container deployment? | Intermediate | [Others/DevOps_Engineer_3.md](../Others/DevOps_Engineer_3.md) |

### Additional references for existing questions

- Image size optimization: [Others/DevOps_Engineer_13.md](../Others/DevOps_Engineer_13.md); [Others/DevOps_Engineer_5.md](../Others/DevOps_Engineer_5.md)
- CMD versus ENTRYPOINT: [Others/DevOps_Engineer_15.md](../Others/DevOps_Engineer_15.md)

## Expansion batch 13

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you build, authenticate and push a Docker image to Azure Container Registry? | Practical | [Others/DevOps_Engineer_6.md](../Others/DevOps_Engineer_6.md) |

### Additional references for existing questions

- COPY versus ADD and CMD versus ENTRYPOINT: [Others/DevOps_Engineer_6.md](../Others/DevOps_Engineer_6.md)
- Dockerfile and multi-stage builds: [Others/DevOps_Engineer_7.md](../Others/DevOps_Engineer_7.md)

## Expansion batch 14

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you stream logs from a specific path inside a Docker container to S3? | Practical | [Plansource_ValueLabs/DevOps_Engineer.md](../Plansource_ValueLabs/DevOps_Engineer.md) |

### Additional references for existing questions

- COPY versus ADD, image size and build arguments: [Qburst/DevOps_Engineer.md](../Qburst/DevOps_Engineer.md)
- Docker Swarm: [Rapidsoft/DevOps_Engineer.md](../Rapidsoft/DevOps_Engineer.md)

## Expansion batch 15

| Question | Difficulty | Sources |
| --- | --- | --- |
| How do you create a non-root user in a Dockerfile and run the application as that user? | Practical | [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md) |

### Additional references for existing questions

- Custom image creation: [Sigmoid/DevOps_Engineer_3.md](../Sigmoid/DevOps_Engineer_3.md)

## Expansion batch 16

| Question | Difficulty | Sources |
| --- | --- | --- |
| Why might a container exit immediately in production even though the application works locally? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| How do you optimize container images for fast cold starts? | Advanced | [Sony/DevOps_Engineer.md](../Sony/DevOps_Engineer.md) |
| Compare Docker and Docker Compose. | Basic | [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md) |

### Additional references for existing questions

- Dockerfile and CMD versus ENTRYPOINT: [Synechron/DevOps_Engineer_1.md](../Synechron/DevOps_Engineer_1.md)
- ADD versus COPY and Compose versus Kubernetes: [Synechron/DevOps_Engineer_2.md](../Synechron/DevOps_Engineer_2.md)

## Expansion batch 17

| Question | Difficulty | Sources |
| --- | --- | --- |
| Compare Docker bind mounts and managed volumes. | Intermediate | [TCS/SRE_2.md](../TCS/SRE_2.md); [Techdome/DevOps_Engineer.md](../Techdome/DevOps_Engineer.md) |
| What is the default Docker network when running a standalone container? | Intermediate | [Techdome/DevOps_Engineer.md](../Techdome/DevOps_Engineer.md) |

### Additional references for existing questions

- COPY versus ADD, layer caching and image size: [TCS/SRE_2.md](../TCS/SRE_2.md); [Wipro/DevOps_Engineer_1.md](../Wipro/DevOps_Engineer_1.md)
- Networking and image versus container: [Techdome/DevOps_Engineer.md](../Techdome/DevOps_Engineer.md)
- Port publishing: [Verizon/DevOps_Engineer.md](../Verizon/DevOps_Engineer.md)

## Expansion batch 18

| Question | Difficulty | Sources |
| --- | --- | --- |
| What does privileged mode in Docker do, and what risks does it introduce? | Intermediate | [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md) |
| Which Docker commands list running and stopped containers? | Basic | [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md) |
| How do you remove Docker containers and images? | Basic | [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md) |

### Additional references for existing questions

- Container exit troubleshooting: [Wipro/DevOps_Engineer_5.md](../Wipro/DevOps_Engineer_5.md)
- Multi-stage builds and layer caching: [ZS_Associates/DevOps_Engineer.md](../ZS_Associates/DevOps_Engineer.md)
- Networking and Dockerfile instructions: [Zensar/DevOps_Engineer.md](../Zensar/DevOps_Engineer.md); [ZopSmart/DevOps_Engineer.md](../ZopSmart/DevOps_Engineer.md)
