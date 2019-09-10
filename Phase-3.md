### What are we doing?
Migrate the last two servers to Azure VMs, which is an IaaS offering.

Shared Responsibility model (abbreviated click
[here](https://blogs.msdn.microsoft.com/azuresecurity/2016/04/18/what-does-shared-responsibility-in-the-cloud-mean/)
for full treatment)
- Azure is responsible for
    - All physical server and network configuration
- **YOU** are responsible for 
    - Operating System
    - All app running on the VM
    - Software updates/patches
    - Configuring Azure settings correctly
    - Responsible use of credentials
    - Conforming to security and regulatory constraints

### Desired End State

![Phase 3 Data Center](images/phase-3-data-center.png)

### Why?
It's often desirable to perform an initial "lift-and-shift" of applications into
the cloud.
- Migrate all on-premise machines to cloud virtual machines using IaaS
    offerings and update all relevant networking, DNS entries, etc...
- Should be considered an initial step and not an end state
- Most expensive cloud offering
- Easily vertical scaling
- It's much easier to iteratively re-architect an application to cloud native
    when it's already in the cloud

### Complete [[Exercise 5]]

[[Next ->|Phase 3 Retrospect]]
