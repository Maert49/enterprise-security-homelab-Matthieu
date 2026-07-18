# Enterprise Security Homelab
A practical enterprise-style cybersecurity homelab built with Microsoft Hyper-V, FortiGate, Windows Server, Active Directory, Kali Linux, and Ubuntu Server.
The purpose of this project is to design, deploy, secure, test, and document a realistic small-enterprise infrastructure while developing hands-on skills in systems administration, networking, identity management, security monitoring, incident detection, and ISO 27001 governance.
---
## Project Status
**Current phase:** Active Directory deployment and corporate network configuration
### Completed
- Created the Hyper-V virtual environment
- Deployed and configured a FortiGate virtual firewall
- Created isolated Hyper-V virtual switches
- Configured separate corporate and sandbox networks
- Deployed Kali Linux
- Deployed an Ubuntu Server victim machine
- Configured static IP addressing
- Tested communication between virtual machines
- Tested Internet routing through FortiGate
- Created and tested FortiGate firewall policies
- Created a Windows Server 2022 virtual machine
- Configured Windows Server with a static corporate IP address
- Installed Active Directory Domain Services
- Installed DNS Server
- Promoted the server to a Domain Controller
- Created the `corp.homelab.local` Active Directory forest
- Created an initial Organizational Unit structure
### In Progress
- Creating Active Directory users and groups
- Configuring Group Policy Objects
- Joining a Windows 11 workstation to the domain
- Expanding corporate security controls
- Improving project documentation
### Planned
- Deploy Wazuh SIEM
- Install Wazuh agents on Windows and Linux systems
- Configure centralized event collection
- Perform attack simulations from Kali Linux
- Detect authentication and network attacks
- Implement vulnerability management
- Document incident-response procedures
- Map technical controls to ISO 27001
- Create an asset inventory and risk register
---
## Lab Objectives
The main objectives of this homelab are to:
- Build an enterprise-style virtual network
- Implement network segmentation with FortiGate
- Deploy Microsoft Active Directory
- Centralize identity and access management
- Configure secure Windows and Linux systems
- Implement corporate security policies with Group Policy
- Deploy centralized security monitoring
- Simulate realistic cyberattacks
- Detect and investigate security incidents
- Document implemented controls
- Map technical controls to ISO 27001 requirements
---
## Current Architecture
```text
                              Internet
                                  |
                    Hyper-V Default Switch
                                  |
                         FortiGate Firewall
                                  |
              +-------------------+-------------------+
              |                                       |
        Sandbox-Core                           Corporate LAN
        10.0.60.0/24                           10.0.70.0/24
              |                                       |
       Kali Linux                              Windows Server DC
       Ubuntu Victim                           Windows 11 Client
       Test systems                            Future Wazuh Server

⸻

Network Architecture

Zone	Hyper-V Switch	Subnet	Gateway	Purpose
WAN	Default Switch	DHCP	Hyper-V NAT	Internet connectivity
Sandbox	Sandbox-Core	10.0.60.0/24	10.0.60.1	Attack simulation and vulnerable systems
Corporate	Corporate LAN	10.0.70.0/24	10.0.70.1	Active Directory and enterprise systems

Current IP Addressing

System	Role	Network	IP Address
FortiGate port1	WAN interface	Default Switch	DHCP
FortiGate port2	Sandbox gateway	Sandbox-Core	10.0.60.1
FortiGate port3	Corporate gateway	Corporate LAN	10.0.70.1
DC01	Domain Controller and DNS	Corporate LAN	10.0.70.10
Kali Linux	Security testing workstation	Sandbox-Core	10.0.60.10
Ubuntu Victim	Linux test server	Sandbox-Core	10.0.60.20

IP assignments may evolve as the environment expands.

⸻

Active Directory Environment

Domain

corp.homelab.local

NetBIOS Name

CORP

Domain Controller

Property	Value
Hostname	DC01
Operating System	Windows Server 2022
IP Address	10.0.70.10
Default Gateway	10.0.70.1
DNS Server	10.0.70.10
Roles	AD DS and DNS

Organizational Units

The following initial Organizational Units have been created:

corp.homelab.local
├── CORP-Users
├── CORP-Computers
├── CORP-Servers
├── CORP-Groups
└── CORP-Admins

These OUs will be used to separate users, workstations, servers, security groups, and administrative accounts.

The Domain Controller remains in the default Domain Controllers OU.

⸻

FortiGate Configuration

The FortiGate virtual firewall currently provides:

* WAN connectivity through the Hyper-V Default Switch
* Routing between internal networks
* Separate corporate and sandbox interfaces
* Network Address Translation for Internet access
* Firewall policy enforcement
* Traffic logging
* Controlled communication between security zones

Interface Mapping

FortiGate Interface	Hyper-V Switch	Address
port1	Default Switch	DHCP
port2	Sandbox-Core	10.0.60.1/24
port3	Corporate LAN	10.0.70.1/24

Firewall Tests Completed

* Confirmed Kali Linux could reach the FortiGate sandbox interface
* Confirmed Internet connectivity through FortiGate
* Created and tested an ICMP blocking policy
* Verified blocked traffic using FortiGate debug output
* Confirmed Ubuntu and Kali communication
* Confirmed the Windows Server could reach 10.0.70.1

⸻

Virtual Machines

Virtual Machine	Operating System	Role	Status
FortiGate-VM	FortiOS	Firewall and router	Operational
DC01	Windows Server 2022	Active Directory and DNS	Operational
Kali Linux	Kali Linux	Security testing workstation	Operational
Ubuntu-Victim	Ubuntu Server	Vulnerable Linux server	Operational
Windows 11 Client	Windows 11	Corporate workstation	Domain join pending
OpenWrt Router	OpenWrt	Previous routing experiment	Available

⸻

Security Design

The lab separates business infrastructure from attack systems.

Corporate Zone

The Corporate LAN contains systems that represent the production environment:

* Domain Controllers
* Windows workstations
* Corporate servers
* Administrative systems
* Future monitoring infrastructure

Sandbox Zone

The Sandbox network contains systems used for controlled security testing:

* Kali Linux
* Ubuntu victim systems
* Vulnerable applications
* Future intentionally vulnerable machines

The two zones are connected through FortiGate, allowing communication to be explicitly permitted, denied, monitored, and logged.

⸻

Project Roadmap

Phase 1 — Virtual Infrastructure

* Enable Hyper-V
* Create virtual switches
* Deploy FortiGate
* Deploy Kali Linux
* Deploy Ubuntu Server
* Configure internal addressing
* Validate network connectivity

Phase 2 — Network Security

* Configure FortiGate interfaces
* Configure sandbox routing
* Configure corporate routing
* Create Internet access policies
* Test firewall deny rules
* Verify blocked traffic using FortiGate logs
* Create refined inter-zone policies
* Configure administrative access restrictions
* Configure additional logging and alerts

Phase 3 — Active Directory

* Deploy Windows Server 2022
* Configure static addressing
* Rename the server to DC01
* Install Active Directory Domain Services
* Install DNS
* Create the corp.homelab.local forest
* Create the initial OU structure
* Create corporate users
* Create administrative accounts
* Create security groups
* Join Windows 11 to the domain
* Configure Group Policy Objects
* Implement account and authentication policies

Phase 4 — Security Hardening

* Apply Windows security baselines
* Configure Microsoft Defender
* Configure Windows Firewall
* Restrict local administrator privileges
* Configure account lockout
* Configure password policies
* Enable advanced audit policies
* Harden Linux systems
* Document hardening decisions

Phase 5 — Wazuh SIEM

* Deploy Wazuh Manager
* Deploy Wazuh Indexer
* Deploy Wazuh Dashboard
* Install Windows agents
* Install Linux agents
* Collect Active Directory logs
* Collect FortiGate logs
* Configure alerts and dashboards

Phase 6 — Attack and Detection

* Simulate failed authentication attempts
* Simulate SSH brute-force activity
* Test network reconnaissance
* Test suspicious PowerShell activity
* Detect privilege escalation
* Detect lateral movement
* Document incident timelines
* Create incident-response reports

Phase 7 — ISO 27001 Governance

* Define the ISMS scope
* Create an asset inventory
* Create an asset-classification policy
* Create a risk register
* Create a Statement of Applicability
* Map lab controls to ISO 27001 Annex A
* Create security objectives
* Create incident-management procedures
* Record evidence of implemented controls

⸻

Planned Repository Structure

enterprise-security-homelab-Matthieu/
├── README.md
├── docs/
│   ├── architecture/
│   │   ├── network-architecture.md
│   │   ├── ip-addressing-plan.md
│   │   └── virtual-machine-inventory.md
│   ├── fortigate/
│   │   ├── interface-configuration.md
│   │   ├── firewall-policies.md
│   │   └── validation-tests.md
│   ├── active-directory/
│   │   ├── domain-deployment.md
│   │   ├── organizational-units.md
│   │   ├── users-and-groups.md
│   │   └── group-policy.md
│   ├── wazuh/
│   │   ├── deployment.md
│   │   ├── agent-configuration.md
│   │   └── detection-use-cases.md
│   ├── attack-simulations/
│   │   ├── reconnaissance.md
│   │   ├── authentication-attacks.md
│   │   └── incident-analysis.md
│   └── iso27001/
│       ├── scope.md
│       ├── information-security-policy.md
│       ├── risk-register.md
│       └── statement-of-applicability.md
├── diagrams/
├── screenshots/
├── scripts/
└── templates/

⸻

Documentation

Detailed documentation will be added progressively:

* Network Architecture⁠￼
* IP Addressing Plan⁠￼
* Virtual Machine Inventory⁠￼
* FortiGate Interface Configuration⁠￼
* FortiGate Firewall Policies⁠￼
* Active Directory Deployment⁠￼
* Active Directory OU Structure⁠￼
* Users and Security Groups⁠￼
* Group Policy Configuration⁠￼
* Wazuh Deployment⁠￼
* Attack Simulations⁠￼
* ISO 27001 Documentation⁠￼

Some links will become active as the corresponding documentation is created.

⸻

Skills Demonstrated

This project demonstrates practical experience with:

* Microsoft Hyper-V
* Windows Server 2022
* Active Directory Domain Services
* DNS
* Group Policy
* Windows administration
* FortiGate firewall administration
* Network segmentation
* Routing and NAT
* Firewall policy design
* Kali Linux
* Ubuntu Server
* Linux administration
* Network troubleshooting
* Nmap
* SSH
* Web-server deployment
* Security monitoring
* SIEM architecture
* Incident detection
* Incident response
* Vulnerability management
* Security documentation
* ISO 27001
* Git and GitHub

⸻

Security and Privacy

This repository is public.

The following information will never be committed:

* Passwords
* DSRM recovery passwords
* API keys
* Private keys
* Licence keys
* Authentication tokens
* Sensitive configuration backups
* Personal information
* Private IP information from unrelated environments

Screenshots will be reviewed and redacted before being uploaded.

Configuration examples will use sanitized values where necessary.

⸻

Learning Outcomes

By completing this project, I aim to demonstrate that I can:

* Design a segmented enterprise network
* Deploy and manage Active Directory
* Configure Windows and Linux infrastructure
* Administer a next-generation firewall
* Implement identity and access controls
* Configure centralized security monitoring
* Simulate and investigate security incidents
* Document technical and governance controls
* Relate practical security controls to ISO 27001
* Communicate technical work clearly through professional documentation

⸻

Disclaimer

This lab is intended solely for education, cybersecurity training, and authorized testing.

All attack simulations are performed inside an isolated virtual environment owned and controlled by the project author.

A good commit message for this change would be:
```text
docs: add initial enterprise homelab project README
