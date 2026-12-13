# MCSA Study Notes: Active Directory Domain Services (AD DS) & Joining a Domain

A comprehensive lab and lecture reference covering Windows Server promotion to a Domain Controller, Active Directory object management, security best practices, and client domain-join troubleshooting.

---

## 1. System & Environment Setup

* **Virtual Machine Snapshots:** Always take a live **Snapshot** of your virtual machines before major configuration steps. This allows you to revert to a clean baseline state and repeat labs without reinstalling the OS from scratch.
* **Server Initialization:** By default, a fresh installation of Windows Server acts as a standard operating system. To perform specialized network functions, you must install a **Role** and complete its post-deployment **Configuration**.

---

## 2. Core Concepts: Domain vs. Domain Controller

| Concept | Nature | Definition |
| :--- | :--- | :--- |
| **Domain** | **Logical** | A logical administrative boundary/section where users, computers, and resources are grouped together (e.g., `test.local`). |
| **Domain Controller (DC)** | **Physical / Virtual** | The actual physical or virtual server running Windows Server with the **Active Directory Domain Services (AD DS)** role installed and configured. |

* **Domain vs. Forest:** A **Domain** is a single logical container of objects, whereas a **Forest** is the top-level security boundary and collection of one or more domains sharing a common schema and Global Catalog.

---

## 3. Installing the AD DS Role

1. Open **Server Manager** and select **Add Roles and Features**.
2. Choose **Role-based or feature-based installation** and select the target server from the **Server Pool** (e.g., `PDC`).
3. Select **Active Directory Domain Services** and click **Add Features** when prompted to include required management tools.

> **Role vs. Feature:** A **Role** is a primary service the server provides to clients on the network (e.g., AD DS, DNS, DHCP). A **Feature** is an internal component or capability that supports the OS or helps a Role function properly.

---

## 4. Promoting the Server to a Domain Controller

After installing the role, click **Promote this server to a domain controller** and configure the following settings:

### A. Deployment Configuration
* Select **Add a new forest** when building a brand-new environment and specify the **Root domain name** (e.g., `test.local`).

![Deployment Configuration](images/1.png)

### B. Domain Controller Options
* **Functional Levels:** Define the minimum Windows Server OS version supported across the Forest and Domain (e.g., `Windows Server 2016`).
* **Domain Name System (DNS) Server:** Essential for name-to-IP and IP-to-name resolution across the network.
* **Global Catalog (GC):** Stores a partial, searchable replica of all objects across the entire Forest to speed up authentication and cross-domain searches.
* **Read-Only Domain Controller (RODC):** A DC that does not cache user passwords locally (except for explicitly allowed accounts). Deployed in branch offices with low physical security; if stolen, credentials remain safe, and authentication requests are forwarded to a writable DC.
* **DSRM Password:** The **Directory Services Restore Mode** password is used by the local Administrator account to boot into recovery mode and restore Active Directory from a System State Backup.

![Domain Controller Options - Levels|696](images/2.png)
![Domain Controller Options - Capabilities](images/3.png)
![Domain Controller Options - DSRM Password](images/4.png)

### C. Additional Options (NetBIOS Name)
* **NetBIOS Domain Name:** The short, pre-Windows 2000 name before the dot (e.g., `TEST`). Used for legacy compatibility and short logon formats (`TEST\username`).

![Additional Options - NetBIOS](images/5.png)

### D. Paths (Database, Logs & SYSVOL)
* **AD DS Database (`NTDS.dit`):** Stored by default in `C:\Windows\NTDS`. Contains all Active Directory objects, attributes, and password hashes.
* **Log Files:** Transaction logs stored in `C:\Windows\NTDS` to ensure database integrity before committing changes.
* **SYSVOL Folder:** Stored in `C:\Windows\SYSVOL`. A system-created shared folder (with read-only permissions for standard users) that replicates across all DCs and stores **Group Policy Objects (GPOs)** and logon/startup **scripts**.

![AD DS Paths](images/6.png)

### E. Prerequisites Check
* Windows automatically validates network settings (static IP, DNS configuration) and system readiness before beginning installation and automatically rebooting the server.

---

## 5. Active Directory Objects

Managed via the **Active Directory Users and Computers (ADUC)** console:

![ADUC Context Menu](images/7.png)

1. **User Accounts:** Represent employees or service accounts. Requires a unique logon name and a complex password.
   * *Naming Convention Tip:* Standardize usernames using `FirstName.LastName` (e.g., `ahmed.ali`). If two employees share identical first and last names, include the middle/father's name or family name to maintain uniqueness.
2. **Computer Accounts:** Automatically created inside the default **Computers** container when a client machine joins the domain.
3. **Organizational Units (OUs):** Administrative containers used to mirror company departments (e.g., `HR`, `IT`, `Finance`, `Sales`, `CRM`).
   * **GPOs** are linked and applied to **OUs**.
   * **Permissions** (access rights) *cannot* be assigned directly to an OU.
   * Always keep **Protect container from accidental deletion** checked when creating OUs.

![Create Organizational Unit](images/8.png)

4. **Security Groups:** Used to group users together to assign **Permissions / Access Control** to shared folders and network resources (Role-Based Access Control).
   * **Permissions** are assigned to **Groups**.
   * **GPOs** *cannot* be applied directly to Security Groups.

---

## 6. Practical User & Administrator Management

* **Force Password Change:** Enable **User must change password at next logon** for new hires so IT support does not retain knowledge of the user's active password.
* **Disable Instead of Delete:** When an employee leaves the company, **Disable** their account and move it to a dedicated archival OU rather than deleting it, preserving SID history, audit trails, and file ownership.
* **Copy User Accounts:** Copy an existing template user to rapidly provision new accounts with identical group memberships and base settings.
* **Securing the Built-in Administrator Account:**
  1. **Copy** the default `Administrator` account to create a custom administrative account (e.g., `New Admin` / `newadmin@test.local`) with a strong password (`New@123456` / `Asd`).
  2. Verify the new account is a member of **Domain Admins**.
  3. **Disable** the built-in `Administrator` account to mitigate automated brute-force and credential-stuffing attacks targeting the well-known default name.

![Copy User - Account Details](images/9.png)
![Copy User - Password Options](images/10.png)
![Copy User - Confirmation](images/11.png)
![ADUC Users and OUs Overview](images/12.png)
![Domain Admins Properties Context](images/13.png)
![Domain Admins Members Tab](images/14.png)
![Final ADUC Structure](images/15.png)

---

## 7. Joining a Client Machine to the Domain & Troubleshooting

### A. Client Join Steps (Windows 10)
1. Open **System Properties** $\rightarrow$ **Advanced system settings** $\rightarrow$ **Computer Name** tab $\rightarrow$ click **Change...** (Rename this PC).
2. Switch membership from **Workgroup** to **Domain**, enter `test.local`, and provide authorized domain credentials.

### B. Behind the Scenes: The AAA Process
When a computer joins the domain, three steps occur via the **Kerberos** protocol:
1. **Authentication:** Verifies the identity of the user credentials provided (username and password).
2. **Authorization:** Confirms the account has privileges to join machines to the domain and has no restrictions (e.g., not disabled or flagged for mandatory password reset).
3. **Accounting (Uniqueness Check):** Verifies that no existing computer object in Active Directory uses the same hostname to guarantee a unique machine identity.

### C. Common Troubleshooting Scenarios

| Issue / Error | Root Cause | Resolution |
| :--- | :--- | :--- |
| **Domain Controller cannot be contacted** | Client cannot resolve the domain name `test.local` via DNS. | 1. Run `ping <DC_IP_Address>` to verify basic network connectivity.<br>2. Open client NIC TCP/IPv4 settings and set the **Preferred DNS server** to the Domain Controller's IP address. |
| **Computer account already exists** | Another machine on the domain already has the same hostname. | Rename the client PC before joining, or delete/reset the stale computer object in ADUC. |

### D. Logon Formats & Least Privilege Security
* **Domain Logon Formats:**
  * UPN Format: `username@test.local`
  * Down-Level NetBIOS Format: `TEST\username`
* **Local Machine Logon:** To bypass the domain and log into a local account on a domain-joined PC, prefix the username with a dot and backslash: `.\local_admin`.
* **Standard User Restrictions:** Domain users log in as **Normal Users** by default (preventing software installation or network adapter modifications), significantly reducing the attack surface against malware and ransomware.