
# **Lab 06 – Advanced User Account Properties**

**Date:** 19 December 2026\
**Project:** Windows Server & Active Directory – Practical Labs\
**Status:** Completed\
**Method:** Practical configuration, investigation and simulated service requests

## **1. Scenario**

A company is reviewing its Active Directory user accounts to ensure that employee information, authentication restrictions and security permissions comply with internal company policies.

The IT administrator is required to investigate and configure user account properties while understanding their impact on authentication, access management and administrative responsibilities.

## **2. Objectives**

- Explore advanced Active Directory user properties.
- Configure employee information.
- Configure authentication time restrictions.
- Configure workstation restrictions.
- Configure account expiration.
- Understand account security options.
- Investigate group membership.
- Explore advanced directory attributes.
- Investigate object-level security permissions.
- Understand the principle of Least Privilege.
- Verify account configuration using PowerShell.

## **3. Lab Environment**

| Component               | Configuration       |
| ----------------------- | ------------------- |
| Operating System        | Windows Server 2022 |
| Virtualisation Platform | Oracle VirtualBox   |
| Domain Controller       | DC01                |
| Active Directory Domain | corp.example.test   |
| IPv4 Address            | 10.10.10.10         |
| Administration Tools    | ADUC, PowerShell    |
| Test User               | Sarah Wilson        |
| Username                | sarah.wilson        |
| Department              | Finance             |

## **4. General User Properties**

**Service Request: REQ00601**

HR requested an update to Sarah Wilson's employee information.

Active Directory Users and Computers was accessed through:

**Server Manager → Tools → Active Directory Users and Computers**

The following user properties were configured:

| Property     | Value                           |
| ------------ | ------------------------------- |
| First name   | Sarah                           |
| Last name    | Wilson                          |
| Display name | Sarah Wilson                    |
| Description  | Finance Assistant               |
| Office       | Limerick - Main Office          |
| Email        | sarah.wilson\@corp.example.test |

Entering an email address in Active Directory does not automatically create a mailbox or assign a Microsoft 365 licence. It stores an attribute associated with the user account.

**Screenshot 01 – General User Properties**

<img width="971" height="816" alt="image" src="https://github.com/user-attachments/assets/c25e17f3-3ab4-4e3f-a8b0-bf768c12ae0b" />

## **5. Organization Properties**

The Organization tab was accessed to configure additional employee information.

| Property   | Value               |
| ---------- | ------------------- |
| Job Title  | Finance Assistant   |
| Department | Finance             |
| Company    | Example Engineering |
| Manager    | Not configured      |

Changing the Department attribute does not automatically move the user to another Organisational Unit or modify security group membership.

These are separate administrative operations unless specific automation has been implemented.

**Screenshot 02 – Organization Properties**

<img width="762" height="658" alt="image" src="https://github.com/user-attachments/assets/670ac39a-3919-4ed0-92c1-3ebbf004bda9" />

## **6. Account Properties**

The Account tab was investigated to understand authentication settings and account restrictions.

Two authentication identifiers were identified:

| Authentication Type       | Value                           |
| ------------------------- | ------------------------------- |
| User Principal Name (UPN) | sarah.wilson\@corp.example.test |
| Down-level logon name     | CORP\sarah.wilson               |

### **6.1 – Logon Hours**

**Service Request: REQ00602**

The Finance Manager requested that Sarah be permitted to authenticate only during normal working hours.

The following restrictions were configured through:

**User Properties → Account → Logon Hours**

| Period                     | Configuration |
| -------------------------- | ------------- |
| Monday–Friday, 08:00–17:00 | Permitted     |
| Outside working hours      | Denied        |
| Saturday–Sunday            | Denied        |

The configuration demonstrates that a user may have valid credentials but still be prevented from authenticating because of account restrictions.

**Screenshot 03 – Logon Hours Restriction**

<img width="794" height="527" alt="image" src="https://github.com/user-attachments/assets/0933cefa-9ed1-4d5b-bcfb-bee7d6c507f3" />

### **6.2 – Workstation Restrictions**

**Service Request: REQ00603**

The Finance Manager requested that Sarah authenticate only from her assigned company workstation.

The following configuration was applied through:

**User Properties → Account → Log On To**

| Parameter              | Configuration           |
| ---------------------- | ----------------------- |
| Permitted workstations | The following computers |
| Computer name          | FIN-PC01                |

The restriction was configured successfully in Active Directory.

FIN-PC01 represents a fictional workstation. Authentication from a physical or virtual domain-joined workstation was not tested during this exercise.

**Screenshot 04 – Workstation Restriction**

<img width="730" height="569" alt="image" src="https://github.com/user-attachments/assets/3e3b77c6-28a3-4bc9-9ad1-d3835b92b2bb" />

### **6.3 – Account Expiration**

**Service Request: REQ00604**

HR confirmed that Sarah's temporary employment contract would end on 31 December 2026.

The following setting was configured:

| Property        | Value                   |
| --------------- | ----------------------- |
| Account expires | End of 31 December 2026 |

Account expiration prevents normal domain authentication after the configured expiration time.

The Active Directory object is not automatically deleted, and the user's attributes and group memberships remain present.

**Screenshot 05 – Account Expiration**

<img width="744" height="644" alt="image" src="https://github.com/user-attachments/assets/f0b5508e-021e-4740-b238-26155bd23c4d" />

## **7. Account Security Options**

Additional account security settings were investigated without modifying their existing configuration.

| Account Option                               | Purpose                                                                          |
| -------------------------------------------- | -------------------------------------------------------------------------------- |
| User must change password at next logon      | Requires the user to change their password during the next authentication.       |
| User cannot change password                  | Prevents the user from changing their own password.                              |
| Password never expires                       | Prevents automatic password expiration.                                          |
| Store password using reversible encryption   | Allows password storage using reversible encryption, introducing security risks. |
| Account is disabled                          | Administratively prevents account authentication.                                |
| Smart card is required for interactive logon | Requires smart card authentication for interactive logon.                        |
| Account is sensitive and cannot be delegated | Prevents Kerberos delegation of the account's credentials.                       |
| Use only Kerberos DES encryption types       | Restricts Kerberos encryption to obsolete DES algorithms.                        |
| Kerberos AES encryption support              | Indicates support for AES Kerberos encryption types.                             |

The investigation also distinguished between password expiration and account expiration.

Security-related exceptions should follow organisational policies and require appropriate authorisation before implementation.

No advanced account security options were modified.

## **8. Group Membership Investigation**

The **Member Of** tab was investigated to verify the user's existing security group memberships.

| Group        | Purpose                     |
| ------------ | --------------------------- |
| Domain Users | Default domain user group   |
| SG-Finance   | Departmental security group |

The primary group remained `Domain Users`.

Membership in a departmental group does not automatically grant access to all departmental resources. Appropriate permissions must be assigned to the resources.

The investigation demonstrated the distinction between group membership and effective resource permissions.

No group memberships were modified.

**Screenshot 06 – Group Membership**

<img width="727" height="634" alt="image" src="https://github.com/user-attachments/assets/2a40101e-0bad-4370-ba9d-3a2e82cb2c3a" />

## **9. User Profile Properties**

The Profile tab was investigated to understand user environment configuration.

| Property                 | Purpose                                                                      |
| ------------------------ | ---------------------------------------------------------------------------- |
| Profile path             | Specifies a user profile location, including roaming profile configurations. |
| Logon script             | Specifies a script executed during user logon.                               |
| Home folder – Local path | Specifies a local personal folder.                                           |
| Home folder – Connect    | Maps a network folder to a drive letter.                                     |

An example of a network home folder would be:

```
H: → \\DC01\Home\sarah.wilson
```

All profile settings remained unconfigured. Shared folders and network drive mapping will be implemented in future laboratories.

## **10. Advanced Features and Attribute Editor**

Advanced Features was enabled in Active Directory Users and Computers through:

**ADUC → View → Advanced Features**

This provided access to additional user properties, including:

- Attribute Editor
- Security
- Object
- Published Certificates
- Password Replication

The Attribute Editor was opened to investigate the underlying Active Directory attributes.

### **10.1 – Observed Attributes**

| Attribute       | Observed Value                        |
| --------------- | ------------------------------------- |
| accountExpires  | 01/01/2027 00:00:00 GMT Standard Time |
| badPasswordTime | Never                                 |
| badPwdCount     | 0                                     |
| adminCount      | Not set                               |

The `accountExpires` value confirmed that the account was configured to expire at the end of 31 December 2026.

The password-related attributes showed no recorded incorrect password attempts in the inspected values on DC01.

### **10.2 – Additional Active Directory Attributes**

The following attributes were discussed as useful properties for future administration and troubleshooting.

| Attribute          | Purpose                                                                  |
| ------------------ | ------------------------------------------------------------------------ |
| distinguishedName  | Identifies the object's complete directory location.                     |
| objectGUID         | Unique object identifier.                                                |
| objectSid          | Security identifier associated with the account.                         |
| pwdLastSet         | Records password-setting information.                                    |
| userAccountControl | Stores flags associated with account status and authentication settings. |
| whenCreated        | Records the object's creation date.                                      |

No attributes were modified directly through Attribute Editor.

**Screenshot 07 – Attribute Editor**

<img width="719" height="597" alt="image" src="https://github.com/user-attachments/assets/0291eb95-6fc5-46cd-a3e6-4bea510c37e0" />

## **11. Object Security Permissions**

The Security tab was investigated to understand permissions assigned to the Active Directory user object.

The following security principals were identified:

| Security Principal  | Purpose                                                              |
| ------------------- | -------------------------------------------------------------------- |
| Everyone            | Broad security identity applicable to many users.                    |
| CREATOR OWNER       | Represents the creator or owner in relevant permission entries.      |
| SELF                | Represents the security principal associated with the object itself. |
| Authenticated Users | Represents authenticated security principals.                        |
| SYSTEM              | Operating system security identity.                                  |
| Domain Admins       | Domain administration group.                                         |
| Cert Publishers     | Group associated with certificate publication.                       |

The Domain Admins group was selected, and the assigned Full Control permission was observed.

The investigation demonstrated that object security permissions determine who can read, modify or administer Sarah's Active Directory object.

These permissions are different from Sarah's own permissions to access company files, applications and other resources.

**Screenshot 08 – Object Security Permissions**

<img width="728" height="636" alt="image" src="https://github.com/user-attachments/assets/8c78e24d-b677-4718-ac2d-7c7add51a424" />

### **11.1 – Least Privilege and Administrative Delegation**

A simulated administrative scenario was discussed in which a Service Desk Technician required permission to perform only password resets and account unlocking.

Adding the technician to Domain Admins would provide unnecessarily broad administrative privileges.

The appropriate approach would be to delegate the specific permissions required for the technician's responsibilities.

This follows the principle of Least Privilege.

Administrative delegation was discussed but not implemented during this laboratory. A dedicated practical exercise will cover delegation in Lab 09.

## **12. Restoring the Laboratory Account**

Following the authentication restriction exercises, the temporary restrictions were removed to prepare the account for future laboratories.

| Property           | Restored Configuration       |
| ------------------ | ---------------------------- |
| Logon Hours        | All days and hours permitted |
| Logon Workstations | All computers                |
| Account expires    | Never                        |

The employee information configured during the laboratory was retained.

Existing passwords, group memberships and object security permissions were not modified.

## **13. Final PowerShell Verification**

The account properties were retrieved using PowerShell:

```
$u = Get-ADUser sarah.wilson -Properties *
```

The employee and account information was displayed using:

```
$u | Format-List Name,Description,Office,mail,Title,Department,Company,Enabled,AccountExpirationDate,LogonWorkstations
```

The logon hours configuration was verified using:

```
$u.logonHours | Select-Object -Unique
```

### **Verification Results**

| Property                     | Observed Value                  |
| ---------------------------- | ------------------------------- |
| Name                         | Sarah Wilson                    |
| Description                  | Finance Assistant               |
| Office                       | Limerick- Main Office           |
| mail                         | sarah.wilson\@corp.example.test |
| Title                        | Finance Assistant               |
| Department                   | Finance                         |
| Company                      | Example Engineering             |
| Enabled                      | True                            |
| AccountExpirationDate        | Empty                           |
| LogonWorkstations            | Empty                           |
| Unique LogonHours byte value | 255                             |

The value `255` represents eight enabled bits in each returned byte of the logon hours configuration, confirming that no time restrictions remained.

The empty expiration date and workstation restriction properties confirmed that these temporary account restrictions had also been removed.

**Screenshot 09 – Final Properties Verification**

<img width="1217" height="815" alt="image" src="https://github.com/user-attachments/assets/5f906c70-ed40-46c2-994b-51006d462247" />

## **14. Skills Developed**

- Advanced Active Directory user administration.
- Employee attribute management.
- Logon hours configuration.
- Workstation restriction configuration.
- Account expiration management.
- Understanding authentication restrictions.
- Account security policy investigation.
- Security group membership analysis.
- User profile configuration fundamentals.
- Active Directory Attribute Editor navigation.
- Object-level security permission investigation.
- Understanding administrative privileges.
- Least Privilege and delegated administration principles.
- PowerShell account property verification.

## **15. Lessons Learned**

- Employee information and authentication settings are separate Active Directory properties.
- Valid credentials do not guarantee successful authentication.
- Account restrictions can prevent authentication based on time, workstation or expiration date.
- Group membership does not automatically provide access to every departmental resource.
- Administrative privileges should be limited to the responsibilities of the assigned role.
- Attribute Editor provides additional information useful for technical investigations.
- Configuration changes should be independently verified using administrative tools.

## **16. Conclusion**

The advanced properties of an existing Active Directory user account were successfully investigated.

Employee information, logon hours, workstation restrictions and account expiration were configured using Active Directory Users and Computers.

Additional account security options, group memberships, profile properties, directory attributes and administrative permissions were investigated.

The temporary authentication restrictions were subsequently removed, and the final account configuration was successfully verified using PowerShell.

The laboratory provided practical experience relevant to IT Support, Service Desk, Identity Administration and Junior System Administrator responsibilities.

Authentication from a domain-joined workstation, effective resource access and administrative delegation remain subjects for future practical laboratories.

