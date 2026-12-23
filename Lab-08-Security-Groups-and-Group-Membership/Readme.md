
# **Lab 08 – Security Groups & Group Membership**

**Date:** 23 December 2026\
**Project:** Windows Server & Active Directory – Practical Labs\
**Status:** Completed\
**Method:** Practical administration and simulated service requests

## **1. Scenario**

A company requires a structured security group model to manage resource access for employees across multiple departments.

The IT Administrator must configure group nesting to simplify permission management while following the principle of Least Privilege.

## **2. Objectives**

- Investigate existing Active Directory security groups.
- Understand Global, Domain Local and Universal group scopes.
- Differentiate between Security and Distribution groups.
- Configure nested security groups.
- Understand the AGDLP permission management model.
- Differentiate between direct and indirect group membership.
- Verify group membership using PowerShell.

## **3. Lab Environment**

| Component               | Configuration       |
| ----------------------- | ------------------- |
| Operating System        | Windows Server 2022 |
| Virtualisation Platform | Oracle VirtualBox   |
| Domain Controller       | DC01                |
| Active Directory Domain | corp.example.test   |
| IPv4 Address            | 10.10.10.10         |
| Administration Tools    | ADUC, PowerShell    |

## **4. Existing Security Group Investigation**

The properties of the existing `SG-Finance` security group were investigated using Active Directory Users and Computers.

Navigation:

**ADUC → Company → Finance → SG-Finance → Properties**

| Property    | Configuration                |
| ----------- | ---------------------------- |
| Group Name  | SG-Finance                   |
| Group Scope | Global                       |
| Group Type  | Security                     |
| Description | Finance department employees |

The Members tab confirmed the following departmental members:

- David Brown.
- Sarah Wilson.

David's membership also confirmed the department transfer completed during Lab 07.

**Screenshot 01 – Finance Group Members**

<img width="774" height="614" alt="image" src="https://github.com/user-attachments/assets/4b6c67fc-d24c-4afb-87a3-d20cbd286592" />

### **4.1 – Members vs Member Of**

| Property  | Description                                                       |
| --------- | ----------------------------------------------------------------- |
| Members   | Displays the direct members of the selected group.                |
| Member Of | Displays the groups to which the selected group directly belongs. |

A security group can contain other eligible security groups, allowing hierarchical group membership management.

## **5. Group Scopes and Types**

### **5.1 – Group Scopes**

| Group Scope  | Primary Purpose                                                               |
| ------------ | ----------------------------------------------------------------------------- |
| Global       | Organises eligible accounts and groups from the same domain.                  |
| Domain Local | Commonly used to assign permissions to resources within its domain.           |
| Universal    | Organises eligible accounts and groups from multiple domains within a forest. |

### **5.2 – Group Types**

| Group Type   | Purpose                                                        |
| ------------ | -------------------------------------------------------------- |
| Security     | Access control and permission assignment.                      |
| Distribution | Email distribution rather than security permission assignment. |

## **6. Cross-Departmental Security Group**

### **6.1 – Service Request**

**Request ID:** REQ00801

Management requested a security group for Finance and Purchasing employees who require access to company financial reports.

### **6.2 – Domain Local Group Creation**

A new security group was created directly within the Company Organisational Unit.

**ADUC → Company → New → Group**

| Property            | Configuration               |
| ------------------- | --------------------------- |
| Group Name          | SG-Financial-Reports        |
| Group Scope         | Domain Local                |
| Group Type          | Security                    |
| Organisational Unit | Company                     |
| Description         | Access to financial reports |

**Screenshot 02 – Domain Local Group Creation**

<img width="760" height="607" alt="image" src="https://github.com/user-attachments/assets/f923f6ee-13a3-4287-9b18-4e5dc86330d5" />

### **6.3 – Nested Group Configuration**

Instead of adding individual employees directly, the existing departmental Global Security Groups were added to the Domain Local Security Group.

Navigation:

**SG-Financial-Reports → Properties → Members → Add**

| Parent Group         | Nested Group  |
| -------------------- | ------------- |
| SG-Financial-Reports | SG-Finance    |
| SG-Financial-Reports | SG-Purchasing |

This configuration allows eligible employees to receive indirect membership through their departmental groups.

**Screenshot 03 – Nested Group Membership**

<img width="720" height="608" alt="image" src="https://github.com/user-attachments/assets/e8c9d730-cc66-4133-8ce3-f238771c5bc1" />

## **7. AGDLP Permission Management Model**

The laboratory introduced the AGDLP model.

| Component | Meaning             | Implementation                                  |
| --------- | ------------------- | ----------------------------------------------- |
| A         | Accounts            | Domain user accounts                            |
| G         | Global Groups       | SG-Finance, SG-Purchasing                       |
| DL        | Domain Local Groups | SG-Financial-Reports                            |
| P         | Permissions         | Intended financial reports resource permissions |

The purpose of this model is to separate employee membership management from resource permission management.

The Accounts, Global Groups and Domain Local Group components were implemented during this laboratory. Resource permissions were not yet assigned.

## **8. Direct and Indirect Group Membership Verification**

PowerShell was used to investigate the difference between direct and recursive group membership.

### **8.1 – Direct Membership**

```powershell
Get-ADGroupMember SG-Financial-Reports
```

Results:

| Name          | Object Class |
| ------------- | ------------ |
| SG-Purchasing | Group        |
| SG-Finance    | Group        |

The command returned the two departmental groups directly assigned to SG-Financial-Reports.

### **8.2 – Recursive Membership**

```powershell
Get-ADGroupMember SG-Financial-Reports -Recursive
```

Results:

| Name            | Object Class |
| --------------- | ------------ |
| Michael Johnson | User         |
| David Brown     | User         |
| Sarah Wilson    | User         |

The recursive command identified the individual users through nested group membership.

**Screenshot 04 – Direct and Recursive Membership**

<img width="1207" height="811" alt="image" src="https://github.com/user-attachments/assets/be47488f-c55b-4649-a92b-a4eae2cac21f" />

## **9. Individual Access Request**

### **9.1 – Service Request**

**Request ID:** REQ00802

John Smith from the IT department was authorised to review financial reports without receiving general Finance or Purchasing permissions.

| Parameter                      | Details                |
| ------------------------------ | ---------------------- |
| Employee                       | John Smith             |
| Department                     | IT                     |
| Required Access                | Financial reports only |
| Additional departmental access | Not authorised         |

### **9.2 – Access Management Investigation**

Adding John directly to the Domain Local Security Group would have been technically possible.

However, to maintain the AGDLP model and simplify future administration, a dedicated Global Security Group was introduced.

| Property            | Configuration       |
| ------------------- | ------------------- |
| Group Name          | SG-Report-Reviewers |
| Group Scope         | Global              |
| Group Type          | Security            |
| Organisational Unit | Company             |
| Member              | John Smith          |

### **9.3 – Nested Membership Configuration**

The new group was added to the existing Domain Local Security Group using the alternative **Member Of** configuration method.

Navigation:

**SG-Report-Reviewers → Properties → Member Of → Add → SG-Financial-Reports**

John was not added to SG-Finance or SG-Purchasing.

This approach provides a dedicated membership path for employees who require financial report access without broader departmental permissions.

## **10. Final Group Architecture**

```plaintext
SG-Financial-Reports (Domain Local)
│
├── SG-Finance (Global)
│   ├── David Brown
│   └── Sarah Wilson
│
├── SG-Purchasing (Global)
│   └── Michael Johnson
│
└── SG-Report-Reviewers (Global)
    └── John Smith
```

## **11. Final PowerShell Verification**

The following command was executed:

```powershell
Get-ADGroupMember SG-Financial-Reports -Recursive | Select Name
```

Observed output:

```plaintext
Name
----
John Smith
Michael Johnson
David Brown
Sarah Wilson
```

The result confirmed that all four expected user accounts were included through the configured group membership structure.

**Screenshot 05 – Final Nested Membership Verification**

<img width="1215" height="829" alt="image" src="https://github.com/user-attachments/assets/49dd27db-79c1-407e-845e-938a06e07448" />

## **12. Final Results**

| Activity                                | Result                     |
| --------------------------------------- | -------------------------- |
| Existing security group investigation   | Successful                 |
| Domain Local Security Group creation    | Successful                 |
| Departmental group nesting              | Successful                 |
| Direct membership verification          | Successful                 |
| Recursive membership verification       | Successful                 |
| Individual access request configuration | Successful                 |
| AGDLP group structure                   | Configured                 |
| Actual resource permissions             | Not yet assigned or tested |

## **13. Skills Developed**

- Active Directory security group administration.
- Group scope and group type selection.
- Cross-departmental access management.
- Nested security group configuration.
- Direct and indirect membership investigation.
- AGDLP permission management principles.
- Least Privilege implementation.
- PowerShell recursive membership verification.
- Security group troubleshooting.

## **14. Lessons Learned**

- Security groups can contain other eligible security groups.
- Nested group membership simplifies the administration of multiple users.
- Group scope should be selected according to its administrative purpose.
- The AGDLP model separates user accounts, group membership and resource permissions.
- Direct group membership and recursive group membership provide different information.
- Individual access requirements do not necessarily justify broader departmental access.
- Group membership alone does not confirm effective access to a resource.

## **15. Conclusion**

Existing Active Directory security groups were investigated, and a cross-departmental Domain Local Security Group was successfully configured.

Finance and Purchasing groups were nested within the new group. A dedicated Global Security Group was also created for John Smith's authorised financial reporting responsibilities.

PowerShell verification confirmed that all four expected employees were included in the recursive group membership results.

The completed configuration provides a foundation for future file server and NTFS permission management exercises.

Actual file access, resource permissions and end-user authentication were not tested during this laboratory.










