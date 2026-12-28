---
title: Active Directory Domain Build and Helpdesk Administration
description: Building a Windows domain from scratch with DNS, DHCP, file shares, and Group Policy, then delegating password resets and account unlocks to a helpdesk team.
tags:
  - active-directory
  - group-policy
  - windows-server
  - helpdesk
  - dhcp
type: lab
category: portfolio
date: 2026-12-05
---
## Challenge / Objective
The objective for this lab is to build a Windows domain from scratch that includes Active Directory, DNS, DHCP, file shares, and policies. It should be set up so that a helpdesk team can handle password resets and unlock user accounts.
## Lab Architecture
![[Labs/Portfolio/Active Directory Domain Build and Helpdesk Administration/images/topology.png]]

**Network Infrastructure** 
* The network uses a two-tier network architecture with two distribution switches (`DSW1`, `DSW2`) that act as the core layer and the default gateway for the different VLANs in the network.  
* At the access layer, two switches (`ASW1`, `ASW2`) provide network connectivity to endpoint devices. 
* Devices are assigned to different VLANs: Engineering, Sales, Guests, Servers, Management, and IT. 
* For reaching outside the office network, an edge router (`R1`) provides connectivity to a simulated `ISP` router.
* For in-depth explanation about the network infrastructure, visit my [[Multi-VLAN Office Network]] lab.

| Node     | VLAN and Subnet      | Addressing                                                        | Switch Port |
| -------- | -------------------- | ----------------------------------------------------------------- | ----------- |
| SRV-WIN  | 40, 192.168.11.0/27  | 192.168.11.11 static, gateway 192.168.11.1, DNS 192.168.11.11     | ASW2 e1/1   |
| FSRV-WIN | 40, 192.168.11.0/27  | 192.168.11.10 static, gateway 192.168.11.1, DNS 192.168.11.11     | ASW2 e0/3   |
| PC-ENG   | 10, 192.168.10.0/25  | DHCP from SRV-WIN through the relay on both distribution switches | ASW1 e0/2   |
| HELPDESK | 50, 192.168.11.48/29 | 192.168.11.53 static, gateway 192.168.11.49, DNS 192.168.11.11    | ASW2 e1/2   |

**Active Directory**
- `SRV-WIN` is a Windows Server that acts as the domain controller. It provides AD DS, DNS and DHCP to every device that joins the domain.
- `FSRV-WIN` is a second Windows Server that acts as the file server. It hosts the shared folders.
- `PC-ENG` is a Windows client joined to the domain. Users with different permission levels sign in on this one device, because the lab has limited memory.
- `HELPDESK` is a second Windows client joined to the domain. It provides technical support, using remote administration tools to manage users and computers.

| Node     | Image                                                        | Role                                               |
| -------- | ------------------------------------------------------------ | -------------------------------------------------- |
| SRV-WIN  | Windows Server 2019 Standard Evaluation (Desktop Experience) | Domain controller: AD DS, DNS and DHCP             |
| FSRV-WIN | Windows Server 2019 Standard Evaluation (Desktop Experience) | File server, domain member                         |
| PC-ENG   | Windows 11 Pro                                               | Staff client in Engineering, domain member         |
| HELPDESK | Windows 11 Pro                                               | Remote administration tools, used for support work |
## Tools & Technologies
VMware Workstation Pro · GNS3 · Windows Server · Windows 11 Pro · DNS · DHCP 
## What I Implemented
- [[#Step 1 – Configure Network Settings|Configure Network Settings]]: Connected all devices to the network and tested communication between them.
- [[#Step 2 – Build a domain controller|Build a domain controller]]: Promoted a Windows server to a domain controller with AD DS and DNS.
- [[#Step 3 – Join a Domain|Join a Domain]]: Joined devices to the domain created.
- [[#Step 4 – DHCP Configuration|DHCP Configuration]]: Authorized the DHCP server in Active Directory and configured scopes that give computers their addresses automatically.
- [[#Step 5 – DNS|DNS]]: Verified name resolution by reaching devices by hostname instead of IP address.
- [[#Step 6 – OUs and Users|OUs and Users]]:  Organized users and computers into department Organizational Units (OUs).
- [[#Step 7 – Group Policy|Group Policy]]: Used GPOs to enforce password and lockout rules, map drives, and restrict Control Panel access for domain users.
- [[#Step 8 – Helpdesk Delegation|Helpdesk Delegation]]:  Delegated limited Active Directory rights to a helpdesk group, so it can reset passwords and unlock accounts without full admin access.
## Implementation
> [!tip] How to read the configs
> 
> Each step names the device it was configured on and the device the configuration was implemented on. When the same configuration applies to several devices, only one device is shown in full.
### Step 1 – Configure Network Settings
**Configured on**: SRV-WIN, FSRV-WIN, PC-ENG, HELPDESK  · Shown: SRV-WIN, PC-ENG

All devices are connected to the access layer of the network infrastructure in their respective VLANs and configured with static or automatic IP settings.

![[ad-static-ip-config.png]]

- SRV-WIN has a static IP address (192.168.11.11), so clients and other servers can always find it at the same address.
- Its DNS server is set to itself, because it hosts the domain's DNS.

**Other devices**: FSRV-WIN and HELPDESK are also configured with static IP and DNS settings following the **Network Infrastructure** table.

![[ad-dhcp-ip-config.png]]

PC-ENG is configured to receive an IP automatically by reaching the DHCP server located on SRV-WIN. 

SRV-WIN can successfully ping PC-ENG, which indicates they can reach each other through the deployed network.

![[ad-network-device-reachability.png]]

All devices can successfully communicate with each other after after applying their network settings.
### Step 2 – Build a domain controller
SRV-WIN runs Active Directory Domain Services (AD DS) as the domain controller for `withabran.com`. It stores the domain's users, groups and computers and handles their sign-ins.

![[build-domain-controller.png]]

During the AD DS configuration, I created a new forest with the root domain `withabran.com`. The other Windows machines (FSRV-WIN, PC-ENG, and HELPDESK) join this domain.

![[domain-controller-new-forest.png]]
### Step 3 – Join a Domain
**Configured on**: PC-ENG, HELPDESK, FSRV-WIN  · Shown: PC-ENG

PC-ENG is configured to join the `withabran.com` domain so that Active Directory can authenticate its users and apply Group policy to it. After the join, users sign in with domain accounts instead of local ones, and IT manages the computer's settings from SRV-WIN rather than machine by machine.

![[join-computer-domain.png]]

**Other devices**: - FSRV-WIN and HELPDESK join the domain the same way, using the domain administrator's credentials.

![[domain-controller-computers.png]]

All the computers that join the domain will appear under Computers in Active Directory Users and Computers.
### Step 4 – DHCP Configuration
**Configured on**: SRV-WIN  · Shown: SRV-WIN

Created a pool with the addresses that should be automatically distributed to devices in the engineering department (VLAN 10)

![[domain-controller-dhcp.png]]

* The address range is from `192.168.10.1` to `192.168.10.126`.
* The address range from `192.168.10.1` to `192.168.10.3` is reserved for the default gateway, and the SVIs (Switch Virtual Interfaces) created at the two distribution switches.

### Step 5 – DNS
**Configured on**: SRV-WIN  · Shown: SRV-WIN

A DNS record is created for all the devices that join the domain controller, which helps communicate with devices by using their name instead of their configured IP

![[domain-controller-dns.png]]

SRV-WIN can successfully communicate with PC-ENG by using its hostname instead of its IP.
### Step 6 – OUs and Users
**Configured on**: SRV-WIN, PC-ENG  · Shown: SRV-WIN, PC-ENG

The domain is organized into Organizational Units (OUs) under a top-level `LabCorp` OU, with one OU for each department and one for servers. Each department OU contains `Users`, `Computers` and `Groups` OUs, so accounts, machines and groups stay separate.

![[add-user-eng.png]]

- FSRV-WIN was placed in the `Servers` OU.
- PC-ENG was placed in the `Computers` OU inside `Engineering`.
- HELPDESK was placed in the `Computers` OU inside `IT`.
- The new users were created in the `Users` OU inside their department's OU.


![[add-user-password.png]]

Each user was configured with a default password and is required to change it when logging in for the first time.

![[ad-first-login-password.png]]

When a new user tries to login for the first time using its domain credentials, it is prompted to change its password.
### Step 7 – Group Policy
**Configured on**: SRV-WIN, · Shown: SRV-WIN

Created Group Policy Objects (GPOs) to apply settings across the domain from one place.

**Password policy**
Set a password policy that requires a password of at least 8 characters and left the other settings with their default value. 

![[ad-password-policy.png]]

**Lockout policy**
Configured an account lockout policy that blocks a user's account after five failed login attempts.

![[ad-account-lockout-policy.png]]

**Shared folder**
Created a shared folder for users in the Engineering department on FSRV-WIN. Created a shared folder for users in the Engineering department located in FSRV-WIN. To determine what users can do with it, I created a Domain local group (`DL-Engineering-Modify`) and a global group (`GG-Engineering`) in the Groups OU inside the Engineering OU.
* `GG-Engineering` is a member of the `DL-Engineering-Modify` group.
* All users in the Engineering OU are members of the `GG-Engineering` group.

![[fsrv-win-shared-eng-folder.png]]

Configured share permissions on the shared folder to allow only members of the `DL-Engineering-Modify` group to read and change its contents. The shared folder can be reached on the network by reaching `\\FSRV-WIN\Engineering`.

![[ad-file-share-gop.png]]

Applied item-level targeting to the shared folder with a group policy aimed at the `GG-Engineering` group to determine what users get the mapped drive on their computer. In this case, users in the Engineering department.

![[ad-shared-drive.png]]

Users in the Engineering department can view the shared drive after they log out and log back in.

**Why**
* **Domain local** security groups are typically use to assign permissions to a resource.
* **Global** security groups are typically used to collect people by job or department.
* **Share permissions** determine what a user can do with a shared folder.

**Restrict control panel**
Created a Group Policy Object (`Restrict Control Panel`) in the `Users` OU inside of `Engineering` to restrict access to the Control Panel and Settings to users in the Engineering department.

![[ad-eng-restrict-control-panel.png]]

Users in the Engineering department are blocked from accessing Control Panel and Settings after the GPO is applied.

![[ad-eng-control-panel-block.png]]

### Step 8 – Helpdesk Delegation
Delegated administrative rights to users in the IT department to perform tech support task in Active Directory.

![[ad-helpdesk-group.png]]

Users in the IT department with delegated administrative rights are placed in the `GG-Helpdesk` group.

![[ad-password-reset-delegation.png]]

Members of the `GG-Helpdesk` are given permission to perform password resets on behalf of users in the Engineering department.

Configuration Steps:
1. Right-click the `Engineering` OU and choose **Delegate Control**, then Next.
2. Click Add, enter `GG-Helpdesk`, click OK, then Next.
3. Tick **Reset user passwords and force password change at next logon**, then Next and Finish.

Users in the `GG-Helpdesk` group are also granted administrative rights to unlock accounts of users in the Engineering department.

![[ad-eng-lockout.png]]

Configuration Steps:
1. Right-click `Engineering` and choose **Delegate Control** again, then Next.
2. Add `GG-Helpdesk` and click Next.
3. Choose **Create a custom task to delegate**, then **Only the following objects in the folder**, and tick **User objects**.
4. Tick **Property-specific**, then tick **Read lockoutTime** and **Write lockoutTime**. Click Next, then Finish.

## Result & Key Learning Outcomes
- Built a working Windows domain on an existing network topology. `SRV-WIN` provides AD DS, DNS and DHCP, and the file server and both clients joined it.
- A domain controller must be reachable by DNS before anything else works. Clients need `SRV-WIN` as their DNS server, or the domain join fails.
- A DHCP server must be authorized in Active Directory before it answers clients, which stops unauthorized Windows DHCP servers from handing out addresses.
- Organizing computers and users into OUs lets Group Policy apply to the right machines and people. Servers, workstations and each department are kept separate.
- Group Policy enforces settings in one place: password and lockout rules at the domain level, and drive maps and Control Panel restrictions at the OU level.
## Skills Demonstrated
- Active Directory Domain Services: forest creation, domain controller promotion, domain joins
- DNS and DHCP administration on Windows Server, including DHCP authorization
- Organizational Unit design and user and computer account management
- Group Policy: password and lockout policy, drive mapping with item-level targeting, Control Panel restrictions
- File server setup with shared folders
- Troubleshooting domain issues, such as duplicate SIDs, DNS settings and protected OUs
- Technical documentation
## Files
- [All files for this lab](https://github.com/Al3zama1/knowledge/tree/main/Labs/Portfolio/Active%20Directory%20Domain%20Build%20and%20Helpdesk%20Administration)
