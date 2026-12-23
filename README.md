# Active Directory & Group Policy Home Lab

A virtualized Windows Server and Windows 11 lab built in Oracle VirtualBox to practice Level 1 IT Support, Helpdesk, and Windows System Administration workflows.

## Lab Architecture & Network

Virtual machines communicate over an isolated VirtualBox Internal Network (`intnet`).

| VM Name | Role / OS | Static IP | DNS Server | Domain |
| :--- | :--- | :--- | :--- | :--- |
| **DC01** | Windows Server 2025 (AD DS, DNS, File Shares) | `192.168.101.10` | `127.0.0.1` | `corp.local` |
| **Win11-Client01** | Windows 11 Workstation | `192.168.101.20` | `192.168.101.10` | `corp.local` |

## What I Built & Verified

* **AD DS & DNS Deployment:** Installed Active Directory Domain Services on `DC01` and promoted the server to a Domain Controller for `corp.local`.
* **OU & Identity Design:** Organized `corp.local` under `Corp_Departments` (`Finance`, `HR`, `IT_Support`, `Sales`), provisioned domain users (including `CORP\sarah.chen`), and configured security groups such as `SG_Finance`.
* **Shared Folder & NTFS Permissions:** Created department share structure under `C:\CompanyShares\Finance` and reviewed NTFS permission entries (`Administrators`, `SYSTEM`, `CORP\Users`, `CREATOR OWNER`).
* **Group Policy Drive Mapping:** Linked a GPO to map `Finance Share (F:)` automatically for `Win11-Client01` sign-ins.
* **Password & Account Lockout Policy:** Configured the **Default Domain Policy** (`gpmc.msc`) with complexity requirements, 10-character minimum length, and a 3-attempt lockout threshold, then verified lockout/unlock and password reset workflows in `dsa.msc`.
* **Snapshot Checkpoints:** Saved `Working-AD-GPO-Lab` snapshots on both `DC01` and `Win11-Client01` for safe rollback.

## Troubleshooting Highlights

* **DNS & Domain Resolution:** Pointed `Win11-Client01` DNS to `DC01` (`192.168.101.10`) rather than loopback so domain join and `corp.local` lookups succeed.
* **One-Way ICMP / Ping Testing:** Verified `Win11-Client01` can reach `DC01` (`0% loss`), while reverse pings from `DC01` timed out due to default Windows Firewall ICMP blocking on the client.
* **Account Recovery:** Handled forgotten user credentials and account lockouts via `dsa.msc` password resets and account unlocks.

## Screenshots

1. **AD DS Role Installation & Promotion**
   ![AD DS Role Installation](screenshots/01-adds-role-install.png)

2. **Domain Controller Sign-In (`CORP\Administrator`)**
   ![Domain Controller Sign-In](screenshots/02-domain-logon.png)

3. **Active Directory OU & User Hierarchy (`Corp_Departments`)**
   ![Active Directory OU Structure](screenshots/03-ad-ou-structure.png)

4. **NTFS Security Permissions (`C:\CompanyShares\Finance`)**
   ![NTFS Permissions](screenshots/04-ntfs-permissions.png)

5. **Mapped `Finance Share (F:)` Drive & `DC01` Verification**
   ![Mapped Drive and ADUC](screenshots/05-mapped-drive-and-ou.png)
<img width="1917" height="1078" alt="Screenshot 2026-12-23 185347" src="https://github.com/user-attachments/assets/9d5ccfa0-d10d-4d5f-8b7a-7d7e3c9bafa1" />
<img width="1907" height="1077" alt="Screenshot 2026-12-15 113050" src="https://github.com/user-attachments/assets/f4ce678d-3d2d-4485-9f9d-4c1254b87e2b" />
<img width="1896" height="1077" alt="Screenshot 2026-12-15 111753" src="https://github.com/user-attachments/assets/83bd2716-cb93-4ef4-9684-9b0a82ed7c61" />
<img width="1913" height="1067" alt="Screenshot 2026-12-14 180747" src="https://github.com/user-attachments/assets/d6cccf47-ee03-4be0-817a-7750273e32e0" />
<img width="1917" height="1078" alt="Screenshot 2026-12-14 180028" src="https://github.com/user-attachments/assets/9d380c50-86ad-4654-83f6-050050094d39" />
