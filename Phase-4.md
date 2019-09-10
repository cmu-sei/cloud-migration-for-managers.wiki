### What are we doing?
Migrate the two VMs created in Phase 4 to Cloud Native apps running on
Kubernetes using Azure Kubernetes Service. The Azure Kubernetes service is a
cloud offering somewhere between SaaS and PaaS.

Shared Responsibility model (abbreviated click
[here](https://blogs.msdn.microsoft.com/azuresecurity/2016/04/18/what-does-shared-responsibility-in-the-cloud-mean/)
for full treatment)
- Azure is responsible for
    - All physical server and network configuration
    - Operating systems and base software for the Kubernetes master and service
        nodes
    - Secure containers repository
- **YOU** are responsible for 
    - Containers running in Kubernetes
    - Applications running inside the containers
    - Software updates/patches for containerized apps
    - Configuring Azure settings correctly
    - Responsible use of credentials
    - Conforming to security and regulatory constraints

### Desired End State

![Phase 4 Data Center](images/phase-4-data-center.png)

### Why?
Migrating to a cloud-native architecture is the only way to take _full_
advantage of the cloud.
- The advantages listed in most cloud marketing materials assume cloud native
    architectures
    - Elastic Scaling
    - Zero Downtime Deployments
    - Zero Downtime Rollbacks
    - Infrastructure as Code
- Trivial horizontal scale
- Azure Kubernetes Service is a robust offering that is somewhere between PaaS
    and SaaS. All major cloud providers have an equivalent which makes it easy
    to change vendors

### Complete [[Exercise 6]]

[[Next ->|Phase 4 Retrospect]]
