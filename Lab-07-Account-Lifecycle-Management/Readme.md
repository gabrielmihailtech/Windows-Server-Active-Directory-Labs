
# **Lab 07 – Account Lifecycle Management**

**Date:** 21 December 2026\
**Project:** Windows Server & Active Directory – Practical Labs\
**Status:** Completed\
**Method:** Practical administration and simulated HR service requests

## **1. Scenario**

The HR department submitted three service requests involving different stages of the employee account lifecycle.

The IT Administrator was responsible for provisioning a new employee account, managing an internal department transfer and disabling the account of an employee who had left the company.

All administrative changes were performed within an existing Active Directory laboratory environment.

## **2. Objectives**

- Provision new domain user accounts.
- Configure employee information.
- Assign departmental security group membership.
- Manage internal employee transfers.
- Remove unnecessary access permissions.
- Perform employee offboarding.
- Retain disabled accounts according to simulated company requirements.
- Verify account configurations using PowerShell.

## **3. Lab Environment**

| Component               | Configuration       |
| ----------------------- | ------------------- |
| Operating System        | Windows Server 2022 |
| Virtualisation Platform | Oracle VirtualBox   |
| Domain Controller       | DC01                |
| Active Directory Domain | corp.example.test   |
| NetBIOS Domain          | CORP                |
| IPv4 Address            | 10.10.10.10         |
| Administration Tools    | ADUC, PowerShell    |

## **4. Employee Account Lifecycle**

This laboratory covered three stages of the identity management lifecycle, commonly known as the **Joiner, Mover, Leaver (JML)** process.

**Joiner – Michael Johnson**

Account creation and departmental access assignment

**Mover – David Brown**

Department transfer and access adjustment

**Leaver – Emma Taylor**

Account deactivation and access removal

## **5. Employee Onboarding – Joiner**

### **5.1 – Service Request**

| Parameter        | Details                    |
| ---------------- | -------------------------- |
| Request ID       | REQ00701                   |
| Employee         | Michael Johnson            |
| Department       | Purchasing                 |
| Job Title        | Purchasing Administrator   |
| Start Date       | 21 December 2026           |
| Requested Access | Standard Purchasing access |

HR authorised the creation of a new domain user account.

### **5.2 – Account Creation**

The user account was created using Active Directory Users and Computers.

**ADUC → Company → Purchasing → New → User**

| Property            | Configuration                      |
| ------------------- | ---------------------------------- |
| First name          | Michael                            |
| Last name           | Johnson                            |
| Display name        | Michael Johnson                    |
| Username            | michael.johnson                    |
| UPN                 | michael.johnson\@corp.example.test |
| Organisational Unit | Purchasing                         |
| Account Enabled     | Yes                                |

A temporary password was configured, and the user was required to change it at the next logon.

### **5.3 – Employee Information**

The General and Organization properties were configured.

| Property    | Value                     |
| ----------- | ------------------------- |
| Description | Purchasing Administration |
| Office      | Limerick-Main Office      |
| Job Title   | Purchasing Administrator  |
| Department  | Purchasing                |
| Company     | Example Engineering       |

### **5.4 – Group Membership**

The user was added to the appropriate departmental security group through:

**User Properties → Member Of → Add**

| Security Group | Membership   |
| -------------- | ------------ |
| Domain Users   | Retained     |
| SG-Purchasing  | Added        |
| Domain Admins  | Not assigned |

The account was provisioned according to the principle of Least Privilege.

**Screenshot 01 – Employee Onboarding**

<img width="741" height="606" alt="image" src="https://github.com/user-attachments/assets/ae627cb4-cb0e-47b1-b77c-0279d132965b" />

**Result:** Successfully completed.

## **6. Department Transfer – Mover**

### **6.1 – Service Request**

| Parameter           | Details               |
| ------------------- | --------------------- |
| Request ID          | REQ00702              |
| Employee            | David Brown           |
| Original Department | Purchasing            |
| New Department      | Finance               |
| New Job Title       | Finance Administrator |
| Existing Account    | Must be retained      |

HR requested a permanent transfer from Purchasing to Finance.

### **6.2 – Locating the Existing Account**

An initial search for David Brown returned no results.

The investigation identified that the search scope was restricted to the Domain Controllers OU.

The search scope was changed to the entire Active Directory domain:

```
corp.example.test
```

The existing user account was subsequently located successfully.

No duplicate account was created.

### **6.3 – Employee Property Updates**

The existing account properties were updated.

| Property    | New Value             |
| ----------- | --------------------- |
| Description | Finance Administrator |
| Job Title   | Finance Administrator |
| Department  | Finance               |

### **6.4 – Security Group Changes**

The user's departmental group membership was adjusted to reflect the new role.

| Security Group | Action   |
| -------------- | -------- |
| SG-Purchasing  | Removed  |
| SG-Finance     | Added    |
| Domain Users   | Retained |

Removing previous departmental group membership helps prevent the accumulation of unnecessary access permissions, commonly referred to as privilege creep.

**Screenshot 02 – Department Transfer Membership**

<img width="757" height="958" alt="image" src="https://github.com/user-attachments/assets/e0c87ddb-cffa-4215-8a07-10f8f91bdc62" />

### **6.5 – Organisational Unit Transfer**

The existing user object was moved to the Finance OU using the **Move** option in Active Directory Users and Computers.

Previous location:

```
Company/Purchasing/David Brown
```

New location:

```
Company/Finance/David Brown
```

The Active Directory interface was refreshed using F5 to confirm the new object location.

Moving a user between Organisational Units does not automatically modify their security group membership. Both operations must be managed separately unless an automation process exists.

**Screenshot 03 – Department Transfer OU**

<img width="759" height="631" alt="image" src="https://github.com/user-attachments/assets/6d8b7214-3fda-460d-883a-b401f6af83ba" />

**Result:** Successfully completed.

## **7. Employee Offboarding – Leaver**

### **7.1 – Service Request**

| Parameter                     | Details     |
| ----------------------------- | ----------- |
| Request ID                    | REQ00703    |
| Employee                      | Emma Taylor |
| Department                    | HR          |
| Employment Status             | Terminated  |
| Effective Date                | Immediately |
| Account Retention Requirement | 90 days     |

HR requested immediate account deactivation and removal of departmental access.

### **7.2 – Account Deactivation**

The user's Account properties were accessed through Active Directory Users and Computers.

Initially, account expiration was considered as a method of restricting authentication.

However, setting an expiration date at the end of the current day would not satisfy the requirement for immediate deactivation.

The following configuration was therefore applied:

| Account Property    | Configuration |
| ------------------- | ------------- |
| Account is disabled | Enabled       |
| Account expires     | Never         |
| Account object      | Retained      |

Disabling the account prevents new normal domain authentication without deleting the Active Directory object.

### **7.3 – Departmental Access Removal**

The user's group memberships were reviewed.

| Security Group | Action                    |
| -------------- | ------------------------- |
| SG-HR          | Removed                   |
| Domain Users   | Retained as primary group |

The account remained within the HR OU.

The account object was retained to support the simulated company's administrative and auditing requirements.

**Screenshot 04 – Employee Offboarding**

<img width="734" height="612" alt="image" src="https://github.com/user-attachments/assets/c7e3daf7-cdf2-404b-b69e-3c8bd0babbcc" />

The required 90-day retention period was documented as a business requirement. Automatic deletion or a scheduled retention review was not configured.

**Result:** Successfully completed.

## **8. Final PowerShell Verification**

The three employee accounts were verified using Windows PowerShell.

```
'michael.johnson','david.brown','emma.taylor' | ForEach-Object { Get-ADUser $_ -Properties Department,Title,MemberOf } | Format-List Name,Enabled,Department,Title,DistinguishedName,MemberOf
```

### **8.1 – Michael Johnson**

| Property   | Observed Value           |
| ---------- | ------------------------ |
| Enabled    | True                     |
| Department | Purchasing               |
| Title      | Purchasing Administrator |
| OU         | Purchasing               |
| MemberOf   | SG-Purchasing            |

**Verification:** Passed.

### **8.2 – David Brown**

| Property   | Observed Value        |
| ---------- | --------------------- |
| Enabled    | True                  |
| Department | Finance               |
| Title      | Finance Administrator |
| OU         | Finance               |
| MemberOf   | SG-Finance            |

**Verification:** Passed.

### **8.3 – Emma Taylor**

| Property             | Observed Value |
| -------------------- | -------------- |
| Enabled              | False          |
| Department attribute | Not populated  |
| Title attribute      | Not populated  |
| OU                   | HR             |
| MemberOf             | Empty          |
| Account object       | Exists         |

The empty `MemberOf` attribute confirmed that no additional direct security group memberships were returned.

The primary group, Domain Users, is represented separately and is not included in the `MemberOf` attribute.

**Verification:** Passed.

**Screenshot 05 – Final Lifecycle Verification**

<img width="1262" height="843" alt="image" src="https://github.com/user-attachments/assets/c76a271a-9c2a-45f4-8e63-a59da5ea5ff3" />

## **9. Final Active Directory Structure**

```
corp.example.test
└── Company
    │
    ├── IT
    │   ├── John Smith
    │   └── SG-IT
    │
    ├── Finance
    │   ├── Sarah Wilson
    │   ├── David Brown
    │   └── SG-Finance
    │
    ├── Purchasing
    │   ├── Michael Johnson
    │   └── SG-Purchasing
    │
    └── HR
        ├── Emma Taylor (Disabled)
        └── SG-HR
```

## **10. Final Results**

| Lifecycle Operation | User            | Account Status | Result     |
| ------------------- | --------------- | -------------- | ---------- |
| Joiner              | Michael Johnson | Enabled        | Successful |
| Mover               | David Brown     | Enabled        | Successful |
| Leaver              | Emma Taylor     | Disabled       | Successful |

All three account lifecycle operations were successfully verified through PowerShell.

## **11. Skills Developed**

- Active Directory user provisioning.
- Employee onboarding and offboarding.
- Joiner, Mover, Leaver lifecycle management.
- Employee attribute administration.
- Organisational Unit transfers.
- Security group membership management.
- Account deactivation.
- Active Directory search scope troubleshooting.
- Least Privilege implementation.
- Prevention of privilege creep.
- PowerShell account verification.
- HR service request implementation.

## **12. Lessons Learned**

- Employee account management should follow authorised business requests.
- Creating an account and assigning access are separate administrative operations.
- Department transfers require both organisational and security group changes.
- Previous departmental access should be removed when it is no longer required.
- Account expiration and account deactivation serve different purposes.
- Disabled accounts can be retained without immediately deleting their directory objects.
- Search scope should be verified when an existing object cannot be located.
- PowerShell provides an efficient method of independently verifying administrative changes.

## **13. Conclusion**

The three stages of the employee identity lifecycle were successfully implemented within the Active Directory laboratory.

Michael Johnson was provisioned as a new Purchasing employee. David Brown was transferred to Finance while retaining his existing identity. Emma Taylor's account was disabled, and her departmental group membership was removed without deleting her account.

The final PowerShell verification confirmed that all three accounts were configured according to the simulated HR requests.

The laboratory demonstrated practical identity administration skills relevant to Service Desk, IT Support, Identity and Access Management, and Junior System Administrator responsibilities.

End-user authentication, existing session termination and effective application or file access were outside the scope of this laboratory.











