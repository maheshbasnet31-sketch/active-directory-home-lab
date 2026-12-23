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
<img width="1907" height="1077" alt="Screenshot 2026-12-15 113050" src="https://github.com/user-attachments/assets/dc903c26-4502-4b0e-8078-4c73d73f3d64" />
<img width="1896" height="1077" alt="Screenshot 2026-12-15 111753" src="https://github.com/user-attachments/assets/5fa16526-b4cb-46a6-803f-cb3618ee48c0" />
<img width="1896" height="1077" alt="Screenshot 2026-12-15 111753" src="https://github.com/user-attachments/assets/c58d5fe2-b028-4583-bdbb-66eb8ba36cd4" />
<img width="1913" height="1067" alt="Screenshot 2026-12-14 180747" src="https://github.com/user-attachments/assets/9be40586-a01a-436b-81fe-8716be8cc65a" />
<img width="1913" height="1067" alt="Screenshot 2026-12-14 180747" src="https://github.com/user-attachments/assets/e2adc01a-e27e-44f4-8120-c8f545257604" />
<img width="1917" height="1078" alt="Screenshot 2026-12-14 180028" src="https://github.com/user-attachments/assets/361050ed-633a-49ac-9335-5d1fac0d25f5" />
<img width="1917" height="1078" alt="Screenshot 2026-12-14 180028" src="https://github.com/user-attachments/assets/9af82584-e7d8-496e-9afb-f2775bb85d50" />
<img width="1917" height="1078" alt="Screenshot 2026-12-23 185347" src="https://github.com/user-attachments/assets/ecdc4ff3-e7ff-4f43-9fb3-c30a34a8f4c3" />
<img width="1917" height="1078" alt="Screenshot 2026-12-23 185347" src="https://github.com/user-attachments/assets/4c132b6c-d03e-4aa6-b465-b1ee02cf5b3c" />
<img width="1907" height="1077" alt="Screenshot 2026-12-15 113050" src="https://github.com/user-attachments/assets/9c7c1363-cecd-4201-b9c6-6174e77cdeb0" />
<img width="1913" height="1067" alt="Screenshot 2026-12-14 180747" src="https://github.com/user-attachments/assets/e81d5932-db9b-493d-8279-7c69ea3bf2ec" />
<img width="1917" height="1078" alt="Screenshot 2026-12-14 180028" src="https://github.com/user-attachments/assets/7ccfae6b-3177-4241-8c16-430f73399b79" />
<img width="1917" height="1078" alt="Screenshot 2026-12-14 180028" src="https://github.com/user-attachments/assets/20b3ee13-57c4-4ec9-a253-74986d3ebd6c" />
<img width="1917" height="1078" alt="Screenshot 2026-12-23 185347" src="https://github.com/user-attachments/assets/166dbffe-1cd3-40c2-97ff-b2b0f8d93cb6" />
<img width="1917" height="1078" alt="Screenshot 2026-12-23 185347" src="https://github.com/user-attachments/assets/84bf4343-57fb-4d09-8229-a812cd6bf0e2" />
<img width="1907" height="1077" alt="Screenshot 2026-12-15 113050" src="https://github.com/user-attachments/assets/4822163d-6931-480f-a75f-c8ef88e70222" />
<img width="1907" height="1077" alt="Screenshot 2026-12-15 113050" src="https://github.com/user-attachments/assets/01f8a6dd-5739-4fcc-8e03-52d1fe593c82" />
<img width="1896" height="1077" alt="Screenshot 2026-12-15 111753" src="https://github.com/user-attachments/assets/2ed4ca8c-9037-42b0-9cbc-57a913edcfd3" />
<img width="1896" height="1077" alt="Screenshot 2026-12-15 111753" src="https://github.com/user-attachments/assets/bcb5e426-a61c-4f78-b228-a6785f7daaf6" />
<img width="1917" height="1078" alt="Screenshot 2026-12-23 185347" src="https://github.com/user-attachments/assets/97266950-7dce-406b-ae52-7fadffa5cefd" />
<img width="1907" height="1077" alt="Screenshot 2026-12-15 113050" src="https://github.com/user-attachments/assets/573cebc3-ecb3-43a0-97f6-afbf8af4cfaf" />
<img width="1896" height="1077" alt="Screenshot 2026-12-15 111753" src="https://github.com/user-attachments/assets/e94b68ec-e7b3-46be-a8f2-55b468adc751" />
<img width="1913" height="1067" alt="Screenshot 2026-12-14 180747" src="https://github.com/user-attachments/assets/7726f0c2-d25a-4248-bd6d-e2c9bf1e5a5f" />
<img width="1913" height="1067" alt="Screenshot 2026-12-14 180747" src="https://github.com/user-attachments/assets/ecbbf364-f040-4693-9173-6d1d75c8766b" />
<img width="1917" height="1078" alt="Screenshot 2026-12-14 180028" src="https://github.com/user-attachments/assets/b97cf242-b02c-46ed-af33-efce62d45bfb" />

