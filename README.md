# Linux employee onboarding and access control

**Cyber Blueprint Academy · CBA-LNX-001 · Ubuntu 24.04.5 LTS · VirtualBox**

A new employee needed to read onboarding instructions without editing them or gaining administrator privileges. I reproduced the access failure, fixed the shared file location and tested both allowed and denied actions from the employee account.

[Read the six-page case study](CBA-LNX-001-Linux-Portfolio.pdf)

## Why the file was inaccessible

The file allowed the staff group to read it, but the path ran through the administrator’s private home directory. Linux checks whether a user can pass through every directory on the path. The employee could not pass through `/home/itadmin`.

I kept the home directory private and copied the document to `/srv/cbastaff/instructions.txt`. I assigned both the directory and the file to `itadmin:cbastaff`. Mode `750` allowed staff to list and enter the directory. Mode `640` allowed them to read the file.

**Result:** The employee read the welcome message. Linux denied the attempted edit, and I confirmed the original message remained intact.

![Employee access checks before and after the change](evidence/access.webp)

## Lab evidence

| Check | What I verified | Terminal captures |
| --- | --- | --- |
| Workstation | Ubuntu version, uptime and administrator privileges | [Baseline](evidence/baseline.webp) |
| File recovery | I recovered the message from a misspelled filename and verified two 35-byte copies on the same disk. | [Recovery](evidence/recovery.webp) |
| Employee account | The employee retained existing group membership, joined cbastaff and could not use sudo. | [Account and groups](evidence/account.webp) |
| Permissions | I checked ownership and tested access as cbaemployee3. | [Ownership](evidence/ownership.webp) · [Read and write tests](evidence/access.webp) |
| Connectivity | I checked the default route, external reachability and hostname resolution. All four ping targets returned four replies each. | [Interface](evidence/interface.webp) · [Routing and ping](evidence/routing.webp) |
| HTTPS | I installed curl and received an HTTP 301 redirect over HTTPS. The test ended at the redirect. | [Installation](evidence/installation.webp) · [Response headers](evidence/https.webp) |

I ran these checks in a simulated workplace environment on 25–28 December 2026. The accounts and private addresses belong to the lab.
