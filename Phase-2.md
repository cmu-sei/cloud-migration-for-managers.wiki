### What are we doing?
Migrate the MariaDB server currently running in the local pi data center to an
Azure PaaS offering.

Shared Responsibility model (abbreviated click
[here](https://blogs.msdn.microsoft.com/azuresecurity/2016/04/18/what-does-shared-responsibility-in-the-cloud-mean/)
for full treatment)
- Azure is responsible for
    - All physical server and network configuration
    - Operating system configuration
    - MariaDB Database configuration
    - Software updates/patches
- **YOU** are responsible for 
    - Configuring Azure settings correctly
    - Responsible use of credentials
    - Conforming to security and regulatory constraints

### Desired End State

![Phase 2 Data Center](images/phase-2-data-center.png)

### Why?
Databases migrations are a great way to demonstrate big wins with minimal
effort.
- Decoupled stand alone architectural components
- The only required application change is a connection string update
- On-premise database servers require maintenance and are difficult to scale
- PaaS cloud database offerings require little to no maintenance and can be
    scaled in minutes

### Bonus!
The first team to bring a facilitator a working _Server name_ and _Server admin
login name_ gets very special bragging rights! A facilitator will update the
REST API running in the local pi data center to point to their database.

### Complete [[Exercise 4]]

[[Next ->|Phase 2 Retrospect]]
