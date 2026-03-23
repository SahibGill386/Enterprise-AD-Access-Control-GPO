# Enterprise Active Directory: Access Control & GPO Management

## Objective
The objective of this project was to construct and secure an Active Directory Domain Services (AD DS) environment. This infrastructure build focused on establishing a logical organizational structure, enforcing the Principle of Least Privilege through Role-Based Access Control (RBAC), and deploying system-wide security policies using Group Policy Objects (GPO).

## Skills & Technologies Demonstrated
- **Windows Server Administration:** Active Directory Users and Computers (ADUC), Server Manager.
- **Identity & Access Management (IAM):** Configured Organizational Units (OUs), Global Groups, and Domain Local Groups.
- **Access Control Methods:** Implemented the AGDLP (Accounts, Global, Domain Local, Permissions) nested group strategy for secure file sharing.
- **Group Policy Management:** Hardened domain workstations by modifying Local Security Policies and restricting shutdown privileges.
- **Automation:** Deployed user-specific logon batch scripts triggered via OU-linked GPOs.
- **Profile Management:** Configured network-based roaming user profiles.

---

## Architecture & Configuration Breakdown

### 1. Organizational Structure & IAM
To mimic an enterprise environment, isolated Organizational Units (OUs) were created for specific departments: `Developers`, `Sales`, and `Admins`. 
* Global "shadow" security groups were created within each OU to logically group users by their job function, rather than assigning permissions directly to user accounts.
* Created distinct user accounts (e.g., standard users vs. domain admins) and assigned them to their respective departmental groups.

<img width="596" height="331" alt="01_Developers_OU" src="https://github.com/user-attachments/assets/c7ceb199-ebd7-4d47-b53c-536d1a5322aa" />



### 2. Network Roaming Profiles
Configured roaming profiles mapped to `\\server\profiles\%username%` to ensure user environments (desktop, documents, settings) dynamically followed them across any domain-joined workstation, centralized on the server's File Services.

<img width="768" height="602" alt="04_Roaming_Profile_Config" src="https://github.com/user-attachments/assets/3dbb6a68-35ee-40eb-af58-5882d5f00db1" />


### 3. Role-Based Access Control via AGDLP
Configured a restricted network file share (`\SalesRecords`) utilizing the industry-standard AGDLP method to enforce strict Least Privilege.
* **Full Control:** Granted to the Sales department by nesting the `sales` Global Group into the `SalesRecords-FC-DL` Domain Local Group.
* **Read-Only:** Granted to the Developers department by nesting the `developers` Global Group into the `SalesRecords-RO-DL` Domain Local Group.
* **Implicit Deny:** Verified that unauthorized users (even those within the `admins` group) were completely denied access to the share.

<img width="786" height="548" alt="07_Access_Denied_Test" src="https://github.com/user-attachments/assets/243c33ba-4998-4f36-af27-4c02f17cbe6d" />


### 4. System Hardening via Group Policy (GPO)
Edited the `Default Domain Policy` to push system-wide security configurations to all domain-joined machines upon boot:
* **Interactive Logon Restrictions:** Disabled the display of the last logged-on user and explicitly required `CTRL+ALT+DEL` to mitigate unauthorized access attempts.
* **Physical Security Controls:** Removed the shutdown button from the lock screen.
* **User Rights Assignment:** Further restricted system power controls so that only authenticated members of the `admins` group possessed the right to shut down workstations. 

<img width="265" height="303" alt="10_Standard_User_No_Power" src="https://github.com/user-attachments/assets/b3a104f6-305b-4d98-b4b6-c941d95e05f0" />
ser_No_Power.png])

### 5. OU-Specific Automation (Logon Scripts)
Instead of applying scripts globally, created a custom GPO (`Default Admin Policy`) linked strictly to the `Admins` OU. 
* Engineered a batch script (`admin_logon.bat`) stored in the server's `SYSVOL` directory that automatically launches a PowerShell terminal upon login for administrative tasks.
* Modified the domain-level Administrative Templates to disable the default 5-minute logon script delay, ensuring immediate script execution.
* 
<img width="620" height="183" alt="11_Admin_Logon_Script" src="https://github.com/user-attachments/assets/7468a258-1882-4bae-894a-88c12c7ec74e" />

