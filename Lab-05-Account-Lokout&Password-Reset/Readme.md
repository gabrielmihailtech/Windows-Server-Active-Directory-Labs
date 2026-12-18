
# **Lab 05 – Account Lockout & Password Reset**

**Date:** 18 December 2026\
**Project:** Windows Server & Active Directory – Practical Labs\
**Status:** Completed\
**Method:** Practical administration and simulated IT support tickets

## **1. Scenario**

A Finance department employee, Sarah Wilson, reported that she was unable to authenticate to her domain account after several unsuccessful password attempts.

The IT Support Technician was required to investigate the account status, review authentication events, identify the potential cause and perform the appropriate recovery procedure.

## **2. Objective**

- Investigate domain authentication issues.
- Differentiate between disabled and locked accounts.
- Review Windows Security event logs.
- Perform a password reset.
- Verify account security settings.
- Understand account lockout policies and recovery procedures.

## **3. Lab Environment**

| Component               | Configuration                  |
| ----------------------- | ------------------------------ |
| Operating System        | Windows Server 2022            |
| Virtualisation Platform | Oracle VirtualBox              |
| Domain Controller       | DC01                           |
| Active Directory Domain | corp.example.test              |
| IPv4 Address            | 10.10.10.10                    |
| Administration Tools    | ADUC, PowerShell, Event Viewer |

## **4. Incident Details**

| Parameter      | Information      |
| -------------- | ---------------- |
| Ticket ID      | INC00501         |
| User           | Sarah Wilson     |
| Username       | sarah.wilson     |
| Department     | Finance          |
| Category       | Authentication   |
| Reported Issue | Unable to log in |

## **5. Account Investigation**

Active Directory Users and Computers was accessed to investigate the user's account properties.

The account was located within:

```
corp.example.test
└── Company
    └── Finance
        └── Sarah Wilson
```

The account status was subsequently verified using PowerShell:

```
Get-ADUser sarah.wilson -Properties LockedOut | Select Name, Enabled, LockedOut
```

Results:

| Property  | Value        |
| --------- | ------------ |
| Name      | Sarah Wilson |
| Enabled   | True         |
| LockedOut | False        |

The investigation confirmed that the account was enabled and not locked.

<img width="1200" height="805" alt="image" src="https://github.com/user-attachments/assets/52e21749-0db7-4c6d-8c79-b13f9757d1ad" />

## **6. Security Log Investigation**

Before performing a password reset, the proposed security procedure included verifying the user's identity and investigating potentially suspicious authentication activity.

Windows Event Viewer was accessed through:

**Event Viewer → Windows Logs → Security → Filter Current Log**

The following Event IDs were selected:

| Event ID | Description                         |
| -------- | ----------------------------------- |
| 4625     | Failed logon                        |
| 4740     | Account lockout                     |
| 4771     | Kerberos pre-authentication failure |
| 4776     | NTLM credential validation          |

The filtered Security log returned nine events from a total of 5,104 events.

| Event ID | Number of events |
| -------- | ---------------- |
| 4625     | 2                |
| 4740     | 0                |
| 4771     | 0                |
| 4776     | 7                |

<img width="1389" height="866" alt="image" src="https://github.com/user-attachments/assets/81bcb772-21b1-433d-925f-c9d8ca4043ca" />

### **6.1 – Failed Logon Analysis**

One Event ID 4625 was investigated in greater detail.

| Parameter              | Observed value                    |
| ---------------------- | --------------------------------- |
| Account Name           | Administrator                     |
| Date                   | 2 December 2026                   |
| Failure Reason         | Unknown user name or bad password |
| Source Network Address | 127.0.0.1                         |
| Workstation            | DC01                              |

The investigated event was associated with the Administrator account, not Sarah Wilson.

Furthermore, the event occurred before the reported incident.

No evidence confirming a current account lockout for Sarah was identified during the investigation.

This demonstrated the importance of correlating account names, timestamps and event details before drawing conclusions.

<img width="1375" height="820" alt="image" src="https://github.com/user-attachments/assets/dca8fe8e-7780-4e74-ba00-4d99027e2a6a" />

## **7. Password Reset**

During the simulated investigation, Sarah confirmed that she had forgotten her temporary password.

After the simulated identity verification, a password reset was performed in Active Directory.

Navigation:

**ADUC → Company → Finance → Sarah Wilson → Reset Password**

The following settings were configured:

| Setting                                 | Configuration |
| --------------------------------------- | ------------- |
| New temporary password                  | Configured    |
| User must change password at next logon | Enabled       |
| Unlock the user's account               | Disabled      |

The password reset was accepted successfully.

The account unlock option was not selected because the investigation had already confirmed that the account was not locked.

<img width="979" height="813" alt="image" src="https://github.com/user-attachments/assets/c4460a22-773e-45e8-ad9d-7bbcd832df41" />

## **8. Final Verification**

The account configuration was verified using PowerShell:

```
Get-ADUser sarah.wilson -Properties LockedOut,pwdLastSet | Select Name,Enabled,LockedOut,pwdLastSet
```

Results:

| Property   | Value |
| ---------- | ----- |
| Enabled    | True  |
| LockedOut  | False |
| pwdLastSet | 0     |

The `pwdLastSet` value of zero indicated that the user was required to change the password at the next logon.

### **8.1 – Account Lockout Policy**

The default domain account lockout policy was investigated using:

```
Get-ADDefaultDomainPasswordPolicy | Select LockoutThreshold,LockoutDuration
```

Results:

| Parameter        | Value    |
| ---------------- | -------- |
| LockoutThreshold | 0        |
| LockoutDuration  | 00:30:00 |

A lockout threshold of zero means that automatic account lockout is disabled under the default domain password policy.

The domain policy was not modified during this laboratory.

<img width="1213" height="831" alt="image" src="https://github.com/user-attachments/assets/0033f89c-d3cf-4e71-b5fe-c0bc215baa88" />

## **9. Additional Simulated Incident – Account Lockout**

| Parameter      | Information                                                   |
| -------------- | ------------------------------------------------------------- |
| Ticket ID      | INC00502                                                      |
| User           | John Smith                                                    |
| Department     | IT                                                            |
| Reported Issue | Account locked following unsuccessful authentication attempts |

The identified recovery procedure was:

1. Verify the user's identity.
2. Investigate the authentication failures.
3. Open Active Directory Users and Computers.
4. Access the user's Properties and select the Account tab.
5. Select Unlock account and apply the changes.
6. Ask the user to verify authentication.

A password reset would not be necessary if the user still knew the correct password.

This scenario was simulated. No actual account lockout or unlocking operation was performed.

## **10. Disabled Account vs Locked Account**

| Disabled Account                                                 | Locked Account                                                           |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Administratively deactivated                                     | Typically locked following failed authentication attempts                |
| May indicate an employee departure or administrative restriction | May indicate forgotten credentials or suspicious authentication attempts |
| Requires authorised account reactivation                         | Requires account unlocking or automatic recovery according to policy     |

Both conditions prevent normal authentication but require different administrative actions.

## **11. Skills Developed**

- Active Directory account investigation.
- Password reset administration.
- Account lockout troubleshooting.
- Identity verification procedures.
- Windows Security event filtering.
- Authentication event analysis.
- PowerShell account verification.
- Domain password policy investigation.
- Differentiating authentication and authorisation issues.
- Evidence-based IT troubleshooting.

## **12. Conclusion**

The account authentication issue was investigated using Active Directory Users and Computers, PowerShell and Windows Event Viewer.

The account was confirmed to be enabled and unlocked. A password reset was successfully performed, and the mandatory password change requirement was verified.

The default domain account lockout policy was also investigated, demonstrating why repeated authentication failures do not automatically result in account lockout under the current default configuration.

The practical password reset was completed successfully. Account unlocking was covered through a simulated support ticket.

End-user authentication was not tested because the laboratory does not currently have a domain-joined Windows workstation.

## **Progres – Final 5 Practical Labs**











