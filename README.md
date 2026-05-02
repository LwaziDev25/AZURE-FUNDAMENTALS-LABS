# AZURE-FUNDAMENTALS-LABS
Below are the AZ-900 hands on labs explained step by step

1.Creating a Virtual Machine
-Creating a virtual needs multiple configurations,the First one being the Basics of the Virtual Machine,Disks,Networking,Monitoring and Tags

BASICS
Subscription-A subscription is an agreement with Microsoft to use Azure services. It acts as a container that holds all your resources (VMs, storage, databases, etc.) and defines how they are billed and managed.
Resource groups-is a logical container that holds related resources for an application or workload
Naming -You will have to name your virtual machine
Region-You will have to select a region of deployemnt.A Region is a set of datacenters deployed within a specific geographic area, connected by a low‑latency network.
Availability Zones-An Availability Zone (AZ) is a physically separate datacenter within an Azure region. Each zone has its own independent power, cooling, and networking.You can select up to 3 availability zones for your virtual Machine(datacentres).Think of Availability Zones like three separate branches of the same bank in one city
Security-is a broad but critical pillar that ensures your resources, data, and identities are protected.You can select the level of securing your virtual machine according your use and data protection requirements
Size-size is the soace of your virtual machine,that includes the CPU and memory
Administration-you have to create an admin account of the VM with a username and password.
Firewall rules-This is used to setup the rules for the inbound and outbound traffic allowed into your VM network


DISK
OS disk-setting up the primary disk of your operating system(Windows/Linux)


NETWORKING
Virtual network- is the foundation of networking for your cloud resources. It’s essentially your own private network in the cloud, isolated from other tenants.
Network security group-An NSG is a set of allow/deny rules that act like a firewall for Azure resources.It fitlers inbound and outbound traffic based on soruces,destination,port and protocol

Managements
Microsoft Defebder for Cloud-Microsoft Defender for Cloud provides unified security management and advanced threat protection across hybrid cloud workloads.
Microsoft Entra ID -Authenticates users, devices, and apps; enforces policies; provides secure access.It has a Role Based Access Control,that is A system for managing access to Azure resources
by assigning roles instead of direct permissions.
Back up-Choosing to back up your data and the amount of time it can saty in the back up system.

Monitoring
Alerts
Diagnostics
Health
