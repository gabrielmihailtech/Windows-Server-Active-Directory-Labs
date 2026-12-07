
# **Lab 04 – Organisational Units, Users & Groups**

**Date:** 7 December 2026\
**Project:** Windows Server & Active Directory – Practical Labs\
**Status:** Completed

## **1. Scenario**

A company requires a structured Active Directory environment to manage employees across different departments, organise user accounts and simplify access management through security groups.

The IT administrator is responsible for creating departmental Organisational Units, provisioning employee accounts and assigning users to the appropriate security groups.

## **2. Objective**

Develop practical Active Directory administration skills by creating Organisational Units, domain user accounts and security groups, configuring group membership and verifying the configuration using PowerShell.

## **3. Lab Environment**

| Component               | Configuration                           |
| ----------------------- | --------------------------------------- |
| Virtualisation Platform | Oracle VirtualBox                       |
| Virtual Machine         | WIN-SRV2022-LAB                         |
| Operating System        | Windows Server 2022 Standard Evaluation |
| Domain Controller       | DC01                                    |
| Active Directory Domain | corp.example.test                       |
| NetBIOS Domain Name     | CORP                                    |
| Server IPv4 Address     | 10.10.10.10                             |
| Allocated RAM           | 4096 MB                                 |
| Administration Tools    | ADUC and Windows PowerShell             |

## **4. Tasks**

- Perform a Domain Controller health check.
- Create a company Organisational Unit.
- Create four departmental Organisational Units.
- Create domain user accounts.
- Configure temporary passwords and account security settings.
- Create departmental security groups.
- Configure group membership.
- Verify Active Directory objects using PowerShell.

## **5. Implementation**

### **5.1 – Domain Controller Health Check**

Before modifying the Active Directory environment, the outstanding diagnostic verification from Lab 03 was performed.

```
dcdiag /q
```

The command completed without reporting any errors.

The previously identified DFS Replication and SystemLog diagnostic failures were no longer reported.

No corrective configuration changes were required, and the previous investigation was closed.

### **5.2 – Organisational Units Creation**

Active Directory Users and Computers (ADUC) was accessed through:

**Server Manager → Tools → Active Directory Users and Computers**

A parent Organisational Unit named `Company` was created within the domain `corp.example.test`.

Four departmental Organisational Units were subsequently created within the Company OU.

| Organisational Unit | Purpose                               |
| ------------------- | ------------------------------------- |
| Company             | Central organisational structure      |
| IT                  | Information Technology department     |
| Finance             | Financial administration department   |
| Purchasing          | Procurement and purchasing department |
| HR                  | Human Resources department            |

Protection against accidental deletion was retained during OU creation.

The resulting organisational structure was:

```
corp.example.test
└── Company
    ├── IT
    ├── Finance
    ├── Purchasing
    └── HR
```

**Screenshot 01 – Departmental OU Structure**

<img width="929" height="701" alt="image" src="https://github.com/user-attachments/assets/1274a6f3-b025-4486-a59c-1f66136d7ccb" />

### **5.3 – Domain User Account Creation**

Four fictional employee accounts were created within their corresponding departmental Organisational Units.

Navigation:

**Departmental OU → New → User**

| Employee     | Username     | Department |
| ------------ | ------------ | ---------- |
| John Smith   | john.smith   | IT         |
| Sarah Wilson | sarah.wilson | Finance    |
| David Brown  | david.brown  | Purchasing |
| Emma Taylor  | emma.taylor  | HR         |

Each user was assigned a User Principal Name (UPN) and a corresponding pre-Windows 2000 logon name.

For example, John Smith was configured with the following authentication identifiers:

| Authentication Format     | Value                         |
| ------------------------- | ----------------------------- |
| User Principal Name (UPN) | john.smith\@corp.example.test |
| Down-level logon name     | CORP\john.smith               |
| sAMAccountName            | john.smith                    |

**Screenshot 02 – Domain User Creation**

<img width="812" height="655" alt="image" src="https://github.com/user-attachments/assets/af584766-54a7-45c1-90b2-f7abdfa2df9b" />

### **5.4 – Password and Account Security Configuration**

Temporary passwords were configured for the laboratory accounts.

The following account settings were applied:

| Security Setting                        | Configuration |
| --------------------------------------- | ------------- |
| User must change password at next logon | Enabled       |
| User cannot change password             | Disabled      |
| Password never expires                  | Disabled      |
| Account is disabled                     | Disabled      |

Requiring users to change their temporary passwords at the next logon helps ensure that administrators do not retain knowledge of employees' final passwords.

Temporary passwords are not included in this documentation for security reasons.

### **5.5 – Security Groups Creation**

Departmental security groups were created to simplify future access and permission management.

Navigation:

**Departmental OU → New → Group**

The following configuration was used:

| Parameter         | Configuration |
| ----------------- | ------------- |
| Group Scope       | Global        |
| Group Type        | Security      |
| Naming Convention | SG-Department |

Four security groups were created:

| Group Name    | Organisational Unit | Scope  | Type     |
| ------------- | ------------------- | ------ | -------- |
| SG-IT         | IT                  | Global | Security |
| SG-Finance    | Finance             | Global | Security |
| SG-Purchasing | Purchasing          | Global | Security |
| SG-HR         | HR                  | Global | Security |

The `SG` prefix was used to identify security groups consistently.

Global Security Groups were selected to organise departmental user accounts belonging to the same domain.

**Screenshot 03 – Security Group Creation**

<img width="913" height="619" alt="image" src="https://github.com/user-attachments/assets/c02afcc9-1eab-48e1-9928-c1d33d29ab83" />

### **5.6 – Group Membership Configuration**

Each employee was assigned to the security group corresponding to their department.

Navigation:

**Security Group → Properties → Members → Add**

The usernames were entered and validated using the **Check Names** option before saving the configuration.

| Security Group | Assigned Member |
| -------------- | --------------- |
| SG-IT          | John Smith      |
| SG-Finance     | Sarah Wilson    |
| SG-Purchasing  | David Brown     |
| SG-HR          | Emma Taylor     |

Group membership was configured explicitly because placing users and groups within the same Organisational Unit does not automatically establish group membership.

This configuration provides a foundation for future resource access management using security groups rather than individual user permissions.

**Screenshot 04 – Security Group Membership**

<img width="781" height="546" alt="image" src="https://github.com/user-attachments/assets/682cad2f-8858-446e-b1c8-ffc737a4a83f" />

## **6. Final Active Directory Structure**

```
corp.example.test
│
└── Company
    │
    ├── IT
    │   ├── John Smith
    │   └── SG-IT
    │
    ├── Finance
    │   ├── Sarah Wilson
    │   └── SG-Finance
    │
    ├── Purchasing
    │   ├── David Brown
    │   └── SG-Purchasing
    │
    └── HR
        ├── Emma Taylor
        └── SG-HR
```

## **7. PowerShell Verification**

Windows PowerShell was used to independently verify the Active Directory configuration created through the graphical administration interface.

### **7.1 – User Account Verification**

The following command was executed:

```
Get-ADUser -Filter * -SearchBase "OU=Company,DC=corp,DC=example,DC=test" | Select-Object Name, SamAccountName, Enabled
```

The command returned the following results:

| Name         | SamAccountName | Enabled |
| ------------ | -------------- | ------- |
| John Smith   | john.smith     | True    |
| Sarah Wilson | sarah.wilson   | True    |
| David Brown  | david.brown    | True    |
| Emma Taylor  | emma.taylor    | True    |

All four user accounts were successfully identified and confirmed as enabled.

### **7.2 – Security Group Verification**

The following command was executed:

```
Get-ADGroup -Filter "Name -like 'SG-*'" | Select-Object Name, GroupScope, GroupCategory
```

The following results were returned:

| Name          | GroupScope | GroupCategory |
| ------------- | ---------- | ------------- |
| SG-Finance    | Global     | Security      |
| SG-HR         | Global     | Security      |
| SG-IT         | Global     | Security      |
| SG-Purchasing | Global     | Security      |

All four departmental groups were confirmed as Global Security Groups.

### **7.3 – Group Membership Verification**

The following command was initially executed:

```
Get-ADGroup -Filter "Name -like 'SG-*'" | ForEach-Object { $_.Name; Get-ADGroupMember $_ | Select-Object Name }
```

The command successfully returned the group names and their associated members. However, the output mixed plain text with formatted PowerShell objects, making the results less readable.

An alternative command was executed to improve the output presentation:

```
Get-ADGroup -Filter "Name -like 'SG-*'" | ForEach-Object { "$($_.Name): $((Get-ADGroupMember $_).Name -join ', ')" }
```

The following output was returned:

```
SG-Finance: Sarah Wilson
SG-HR: Emma Taylor
SG-IT: John Smith
SG-Purchasing: David Brown
```

The results confirmed that all four employees were assigned to their appropriate departmental security groups.

Both commands were read-only verification operations and did not modify Active Directory objects.

**Screenshot 05 – PowerShell Verification**

<img width="1215" height="823" alt="image" src="https://github.com/user-attachments/assets/b12f7b53-456c-486a-a701-4e32e1d87395" />

## **8. Troubleshooting**

### **8.1 – VirtualBox Shared Clipboard Not Working**

**Problem**

PowerShell commands could not be copied from the host operating system into the Windows Server virtual machine.

Enabling the Bidirectional Shared Clipboard option did not resolve the issue.

**Investigation**

Windows Services was opened using:

```
services.msc
```

The VirtualBox Guest Additions Service was not present in the services list.

This indicated that Guest Additions was either missing or not correctly installed.

**Resolution**

The VirtualBox Guest Additions installation image was mounted using:

**VirtualBox → Devices → Insert Guest Additions CD Image**

The CD drive was accessed through Windows File Explorer, and the following installer was selected:

```
VBoxWindowsAdditions-amd64.exe
```

VirtualBox Guest Additions was installed to restore integration between the host and guest operating systems.

**Verification**

PowerShell commands were subsequently copied into the virtual machine and executed successfully.

**Status:** Resolved.

### **8.2 – PowerShell Output Formatting**

**Problem**

The initial group membership verification command produced output containing separate group names, column headings and user names.

**Cause**

The command combined plain text strings with PowerShell objects returned by `Select-Object`.

**Resolution**

The command was adjusted using string interpolation and the `-join` operator to display each security group and its associated members on a single line.

**Status:** Resolved. No Active Directory configuration changes were required.

## **9. Active Directory Concepts**

| Concept                  | Description                                                                                                  |
| ------------------------ | ------------------------------------------------------------------------------------------------------------ |
| Organisational Unit (OU) | Logical container used to organise Active Directory objects, delegate administration and apply Group Policy. |
| Domain User              | User account managed centrally within Active Directory.                                                      |
| Security Group           | Group used to simplify access and permission management.                                                     |
| Distribution Group       | Group primarily used for email distribution rather than security permissions.                                |
| Global Group             | Group used to organise accounts and eligible groups from the same domain.                                    |
| Domain Local Group       | Group commonly used to assign permissions to resources within its domain.                                    |
| Universal Group          | Group that can contain eligible accounts and groups from multiple domains within a forest.                   |
| Group Membership         | Association between a user or other eligible object and a group.                                             |
| UPN                      | User Principal Name, commonly used for domain authentication.                                                |
| sAMAccountName           | Legacy-compatible account logon name.                                                                        |

## **10. Final Configuration Summary**

| Component                                 | Configuration      |
| ----------------------------------------- | ------------------ |
| Domain Controller Health Check            | No errors reported |
| Parent Organisational Units Created       | 1                  |
| Departmental Organisational Units Created | 4                  |
| Domain User Accounts Created              | 4                  |
| Enabled User Accounts                     | 4                  |
| Global Security Groups Created            | 4                  |
| Departmental Group Memberships            | 4                  |
| PowerShell User Verification              | Successful         |
| PowerShell Group Verification             | Successful         |
| PowerShell Membership Verification        | Successful         |
| VirtualBox Shared Clipboard               | Operational        |

## **11. Skills Developed**

- Active Directory Users and Computers administration.
- Organisational Unit design and creation.
- Domain user account provisioning.
- Temporary password configuration.
- User account security settings.
- Security group creation and management.
- Understanding Active Directory group scopes.
- Group membership administration.
- Active Directory object verification using PowerShell.
- Basic PowerShell output formatting.
- VirtualBox Guest Additions troubleshooting.
- Domain Controller health verification.

## **12. Lessons Learned**

Organisational Units and security groups serve different purposes within Active Directory.

Organisational Units provide a logical administrative structure, while security groups simplify permission and resource access management.

Users do not automatically become members of security groups simply because they are located within the same Organisational Unit.

PowerShell provides an efficient alternative to graphical administration tools and allows multiple Active Directory objects to be verified through individual commands.

Technical troubleshooting should identify the underlying cause of a problem before unnecessary configuration changes are introduced.

## **13. Conclusion**

A structured Active Directory environment was successfully created within the `corp.example.test` domain.

Four departmental Organisational Units, four domain user accounts and four Global Security Groups were configured.

Each employee was assigned to the appropriate departmental security group, and the configuration was successfully verified using PowerShell.

The outstanding Domain Controller diagnostic investigation from Lab 03 was closed following a health check that reported no errors.

The VirtualBox Shared Clipboard issue was also resolved, improving the efficiency of future laboratory activities.

The Active Directory environment is now prepared for Windows client domain joining and subsequent access management, authentication and Group Policy exercises.

User authentication from a domain-joined workstation and resource access permissions have not yet been tested.


















