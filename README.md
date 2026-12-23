# Active Directory & Group Policy Home Lab

A virtualized Windows Server and Windows 11 lab built in Oracle VirtualBox to practice core Level 1 IT Support, Helpdesk, and System Administration tasks.

## Lab Architecture & Network

All virtual machines communicate over an isolated VirtualBox Internal Network (`intnet`).

| VM Name | Role / OS | Static IP | DNS Server | Domain |
| :--- | :--- | :--- | :--- | :--- |
| **DC01** | Windows Server (AD DS, DNS) | `192.168.101.10` | `127.0.0.1` | `corp.local` |
| **Win11-Client01** | Windows 11 Workstation | `192.168.101.20` | `192.168.101.10` | `corp.local` |

## What I Built & Verified

* **Active Directory Domain Services (AD DS) & DNS:** Promoted `DC01` to Domain Controller for `corp.local`, configured static IP addressing, and verified DNS resolution between client and server.
* **Domain Join & User Management:** Joined `Win11-Client01` to `corp.local`, created Organizational Units (OUs) and domain user accounts (e.g., `CORP\sarah.chen`), and verified domain sign-in.
* **Group Policy Drive Mapping:** Configured and linked a GPO to automatically map a shared network drive (`F:`) for domain users upon logon.
* **Password & Account Lockout Policy:** Configured the **Default Domain Policy** (`gpmc.msc`) with password complexity requirements, minimum length (10 characters), and an account lockout threshold (3 invalid attempts).
* **Helpdesk Lockout & Unlock Workflow:** Simulated a user lockout on `Win11-Client01` with failed login attempts and resolved it by unlocking the account and resetting passwords via Active Directory Users and Computers (`dsa.msc`).
* **Snapshot Preservation:** Created clean VirtualBox snapshots (`Working-AD-GPO-Lab`) on both VMs for safe rollback and future testing.

## Troubleshooting Highlights

* **Resolved `127.0.0.1` Loopback DNS Misconfiguration:** Identified that pointing `Win11-Client01` DNS to `127.0.0.1` caused local loopback lookup failures; updated client Preferred DNS to `192.168.101.10` (`DC01`) to enable domain join and `corp.local` resolution.
* **Resolved Duplicate IP Conflict:** Diagnosed and cleared IP address conflicts on the isolated `intnet` adapter to restore reliable client-server communication.

## Screenshots

*(Upload your screenshots here using GitHub's drag-and-drop image uploader)*
1. Active Directory Users and Computers (`dsa.msc`) showing `corp.local` OU structure and `sarah.chen`
2. Group Policy Management (`gpmc.msc`) showing Drive Mapping & Account Lockout policies
3. `Win11-Client01` File Explorer showing the GPO-mapped `F:` drive connected as `CORP\sarah.chen`
