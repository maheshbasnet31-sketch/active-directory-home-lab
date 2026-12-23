# Active Directory & Group Policy Home Lab

A virtualized Windows Server and Windows 11 lab built in Oracle VirtualBox to practice Level 1 IT Support, Helpdesk, and Windows System Administration workflows.

## Lab Architecture & Network

Virtual machines communicate over an isolated VirtualBox Internal Network (`intnet`).

| VM Name | Role / OS | Static IP | DNS Server | Domain |
| :--- | :--- | :--- | :--- | :--- |
| **DC01** | Windows Server 2025 (AD DS, DNS, File Shares) | `192.168.101.10` | `192.168.101.10` | `corp.local` |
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
* **Account Recovery:** Handled forgotten user credentials and account lockouts via `dsa.msc` password resets and account unlocks.

## Screenshots

<img width="1917" height="1078" alt="Screenshot 2026-12-23 185347" src="https://github.com/user-attachments/assets/42a9fc31-aaa4-43f3-bd71-414ccac05f44" />
<img width="1907" height="1077" alt="Screenshot 2026-12-15 113050" src="https://github.com/user-attachments/assets/a4381048-6bfa-41ba-aad1-f92e5a6caa88" />
<img width="1896" height="1077" alt="Screenshot 2026-12-15 111753" src="https://github.com/user-attachments/assets/897d3dfb-d962-4f01-bf61-86016841f235" />
<img width="1913" height="1067" alt="Screenshot 2026-12-14 180747" src="https://github.com/user-attachments/assets/ce2e6b4f-84e8-4fdc-9fc5-fc67a8c5aab9" />
<img width="1917" height="1078" alt="Screenshot 2026-12-14 180028" src="https://github.com/user-attachments/assets/c408c373-e167-4198-9204-9288ab61abb3" />

5. **Mapped `Finance Share (F:)` Drive & `DC01` Verification**  
   <img width="1917" height="1078" alt="Screenshot 2026-12-23 185347" src="https://github.com/user-attachments/assets/ecdc4ff3-e7ff-4f43-9fb3-c30a34a8f4c3" />
