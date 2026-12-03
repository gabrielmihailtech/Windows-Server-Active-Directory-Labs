
# **Lab 03 – Active Directory Domain Services & Domain Controller Installation**

**Date:** 2–3 December 2026\
**Project:** Windows Server & Active Directory – Practical Labs\
**Status:** Completed – Follow-up health check pending

## **1. Scenario**

A small company requires a centralised identity management system to manage employee accounts, computers, authentication and access to company resources.

The existing Windows Server 2022 environment must be configured as the first Domain Controller in a new Active Directory forest.

## **2. Objective**

Install and configure Active Directory Domain Services (AD DS), establish a new Active Directory domain, configure internal DNS services and verify the functionality of the Domain Controller.

## **3. Lab Environment**

| Component               | Configuration                           |
| ----------------------- | --------------------------------------- |
| Host Operating System   | Windows 10 Home                         |
| Host RAM                | 16 GB                                   |
| Virtualisation Platform | Oracle VirtualBox                       |
| Virtual Machine         | WIN-SRV2022-LAB                         |
| Operating System        | Windows Server 2022 Standard Evaluation |
| Server Name             | DC01                                    |
| Allocated RAM           | 4096 MB                                 |
| Virtual CPUs            | 2                                       |
| Network Mode            | NAT Network                             |
| Network Name            | AD-LAB-NET                              |
| Network Prefix          | 10.10.10.0/24                           |
| Static IPv4 Address     | 10.10.10.10                             |
| Default Gateway         | 10.10.10.1                              |

## **4. Tasks**

- Verify server readiness and network configuration.
- Verify clock synchronisation.
- Install Active Directory Domain Services.
- Create a new Active Directory forest and domain.
- Promote the server to Domain Controller.
- Configure internal DNS services.
- Verify domain authentication and DNS resolution.
- Verify SYSVOL and NETLOGON shares.
- Investigate Domain Controller diagnostic errors.
- Verify Active Directory Users and Computers functionality.

## **5. Implementation**

### **5.1 – Server Readiness Verification**

Before installing Active Directory Domain Services, the existing server configuration was verified using the following commands:

```
ipconfig /all
w32tm /query /status
ping 1.1.1.1
```

The static IPv4 configuration established in Lab 02 was successfully retained.

| Parameter                   | Value            |
| --------------------------- | ---------------- |
| IPv4 Address                | 10.10.10.10      |
| Subnet Mask                 | 255.255.255.0    |
| Default Gateway             | 10.10.10.1       |
| Temporary DNS Server        | 1.1.1.1          |
| DHCP Enabled                | No               |
| Time Synchronisation Source | time.windows.com |
| Internet Connectivity       | Successful       |
| Packet Loss                 | 0%               |

Clock synchronisation and external network connectivity were successfully verified.

<img width="946" height="667" alt="image" src="https://github.com/user-attachments/assets/b724a3d9-e60f-4a45-ab3f-b4e823401327" />


### **5.2 – Active Directory Domain Services Installation**

The AD DS role was installed using Windows Server Manager.

Navigation:

**Server Manager → Manage → Add Roles and Features**

The following installation options were selected:

| Parameter          | Selection                                |
| ------------------ | ---------------------------------------- |
| Installation Type  | Role-based or feature-based installation |
| Destination Server | DC01                                     |
| Server Role        | Active Directory Domain Services         |
| Management Tools   | Included                                 |
| Automatic Restart  | Disabled                                 |

The installation included the following components:

- Active Directory Domain Services.
- Group Policy Management.
- Remote Server Administration Tools (RSAT).
- Active Directory module for Windows PowerShell.
- Active Directory Administrative Center.
- AD DS administration tools.

<img width="764" height="542" alt="image" src="https://github.com/user-attachments/assets/c7f51142-e005-4902-8528-6bb766bdf8f7" />


The installation completed successfully, and Server Manager displayed the option to promote the server to a Domain Controller.

<img width="662" height="461" alt="image" src="https://github.com/user-attachments/assets/9d4f61f3-ea96-404e-9275-41bd3f85baba" />


### **5.3 – Active Directory Forest and Domain Creation**

Following the successful installation of AD DS, the Active Directory Domain Services Configuration Wizard was launched.

The deployment option **Add a new forest** was selected.

| Parameter            | Configuration     |
| -------------------- | ----------------- |
| Deployment Operation | Add a new forest  |
| Root Domain Name     | corp.example.test |
| Forest Name          | corp.example.test |
| NetBIOS Domain Name  | CORP              |
| Target Server        | DC01              |

The domain name was selected specifically for the isolated laboratory environment.

<img width="831" height="658" alt="image" src="https://github.com/user-attachments/assets/8cc1b114-c0d3-423f-a285-2715eff68cc9" />


### **5.4 – Domain Controller Options**

The following Domain Controller options were configured:

| Parameter                                | Configuration       |
| ---------------------------------------- | ------------------- |
| Forest Functional Level                  | Windows Server 2016 |
| Domain Functional Level                  | Windows Server 2016 |
| DNS Server                               | Enabled             |
| Global Catalog                           | Enabled             |
| Read-Only Domain Controller              | Disabled            |
| Directory Services Restore Mode Password | Configured          |
| DNS Delegation                           | Not configured      |

Windows Server 2016 was selected as the highest functional level supported by Windows Server 2022.

The Directory Services Restore Mode (DSRM) password was configured for potential Active Directory recovery operations.

### **5.5 – Active Directory Storage Configuration**

The default storage locations were retained.

| Component                 | Location            |
| ------------------------- | ------------------- |
| Active Directory Database | `C:\Windows\NTDS`   |
| Database Transaction Logs | `C:\Windows\NTDS`   |
| SYSVOL                    | `C:\Windows\SYSVOL` |

The NTDS database stores Active Directory objects and associated directory information.

SYSVOL stores files associated with Group Policy and domain logon scripts.

<img width="751" height="718" alt="image" src="https://github.com/user-attachments/assets/f2761aff-ec44-4cd9-8d43-92fc74252dbf" />


### **5.6 – Prerequisites Check**

The configuration wizard performed automatic prerequisite validation before installation.

All mandatory prerequisite checks passed successfully.

Two warnings were identified:

| Warning                            | Explanation                                                                                                                 | Action                                       |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| Legacy Cryptographic Compatibility | Windows Server 2022 prevents the use of weaker cryptographic algorithms associated with legacy Windows NT 4.0 environments. | No configuration changes required.           |
| DNS Delegation                     | An authoritative parent DNS zone was not available for the new laboratory domain.                                           | No delegation required for this environment. |

Neither warning prevented the deployment.

<img width="878" height="893" alt="image" src="https://github.com/user-attachments/assets/91b70460-f4ac-48a8-bb90-87d1a2b524dc" />


### **5.7 – Domain Controller Promotion**

Following successful prerequisite validation, the Domain Controller promotion process was initiated.

Windows Server automatically restarted after completing the configuration.

After the restart, authentication was performed using the domain Administrator account:

```
CORP\Administrator
```

Server Manager confirmed that the server was no longer operating as a standalone workgroup machine and was now associated with the newly created Active Directory domain.

| Parameter       | Configuration     |
| --------------- | ----------------- |
| Computer Name   | DC01              |
| Domain          | corp.example.test |
| IPv4 Address    | 10.10.10.10       |
| Time Zone       | Dublin            |
| AD DS Role      | Installed         |
| DNS Server Role | Installed         |

<img width="930" height="682" alt="image" src="https://github.com/user-attachments/assets/a8bd8a12-576c-49c7-b4d9-6b0d9f4d44ec" />


## **6. Active Directory and DNS Verification**

### **6.1 – Domain Authentication**

The following command was executed:

```
whoami
```

Output:

```
corp\administrator
```

The result confirmed successful authentication using the domain Administrator account.

### **6.2 – Internal DNS Configuration**

The updated network configuration was verified using:

```
ipconfig /all
```

The following settings were identified:

| Parameter              | Value             |
| ---------------------- | ----------------- |
| Host Name              | DC01              |
| Primary DNS Suffix     | corp.example.test |
| DNS Suffix Search List | corp.example.test |
| IPv4 Address           | 10.10.10.10       |
| Default Gateway        | 10.10.10.1        |
| DHCP Enabled           | No                |
| IPv4 DNS Server        | 127.0.0.1         |
| IPv6 DNS Server        | ::1               |

The temporary public DNS configuration was automatically replaced with local loopback addresses during Domain Controller promotion.

DC01 was now configured to use its own DNS service.

### **6.3 – Domain Controller Hostname Resolution**

The following command was executed:

```
nslookup dc01.corp.example.test
```

Output:

```
Name:    dc01.corp.example.test
Address: 10.10.10.10
```

The DNS server successfully resolved the fully qualified domain name (FQDN) of the Domain Controller.

### **6.4 – Active Directory SRV Record Verification**

The following command was executed:

```
nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.example.test
```

The following service information was returned:

| Parameter    | Value                  |
| ------------ | ---------------------- |
| Service      | LDAP                   |
| Priority     | 0                      |
| Weight       | 100                    |
| Port         | 389                    |
| Server       | dc01.corp.example.test |
| IPv4 Address | 10.10.10.10            |

The successful DNS query confirmed that the LDAP service location record was available.

SRV records allow domain clients to locate Domain Controllers and Active Directory services through DNS.

### **6.5 – SYSVOL and NETLOGON Verification**

The available shared resources were verified using:

```
net share
```

The following domain-related shares were identified:

| Share    | Location                                             |
| -------- | ---------------------------------------------------- |
| NETLOGON | `C:\Windows\SYSVOL\sysvol\corp.example.test\SCRIPTS` |
| SYSVOL   | `C:\Windows\SYSVOL\sysvol`                           |

The presence of both shares provided evidence that SYSVOL had been initialised and that the required domain shares were available.

<img width="891" height="766" alt="image" src="https://github.com/user-attachments/assets/54499440-33ed-4ce7-814b-1551ce5c7d5b" />


## **7. Domain Controller Diagnostics**

The following diagnostic command was executed:

```
dcdiag /q
```

Two failed diagnostic tests were initially identified:

| Diagnostic Test | Identified Issue                                                          |
| --------------- | ------------------------------------------------------------------------- |
| DFSREvent       | DFS Replication warnings or errors recorded within the previous 24 hours. |
| SystemLog       | Dynamic DNS record registration error.                                    |

Additional investigations were performed to determine whether these events represented active configuration problems.

### **7.1 – Domain DNS Resolution**

```
nslookup corp.example.test
```

The domain name was successfully resolved to:

```
10.10.10.10
```

### **7.2 – Active Directory Services Verification**

```
dcdiag /test:Services
```

The following tests passed:

| Test         | Result |
| ------------ | ------ |
| Connectivity | Passed |
| Services     | Passed |

<img width="892" height="758" alt="image" src="https://github.com/user-attachments/assets/b2cfef0e-2a99-450d-a97c-0dacc1c75f79" />


### **7.3 – DNS Record Registration Verification**

```
dcdiag /test:DNS /DnsRecordRegistration
```

The following tests passed:

| Test                           | Result |
| ------------------------------ | ------ |
| Domain Controller Connectivity | Passed |
| DC01 DNS Test                  | Passed |
| Domain DNS Test                | Passed |

<img width="840" height="718" alt="image" src="https://github.com/user-attachments/assets/184a390e-4708-4ccc-8dec-35a08a795dc3" />


The successful DNS tests indicated that the DNS registration error was no longer affecting the functionality tested.

## **8. Troubleshooting – DFS Replication**

### **8.1 – Problem Identification**

On 3 December 2026, following a normal server shutdown and subsequent startup, the diagnostic command was executed again.

```
dcdiag /q
```

The previous SystemLog failure was no longer reported. However, the DFSREvent test continued to report a failure.

Because this test examines events recorded during the previous 24 hours, further investigation was required to distinguish historical installation errors from an active service failure.

### **8.2 – Event Viewer Investigation**

Windows Event Viewer was opened using:

```
eventvwr.msc
```

The following event log was investigated:

**Event Viewer → Applications and Services Logs → DFS Replication**

Three relevant warning and error events were identified.

| Event ID | Level   | Date and Time         | Description                                                                     |
| -------- | ------- | --------------------- | ------------------------------------------------------------------------------- |
| 6104     | Error   | 02/12/2026 – 14:11:53 | DFSR failed to register the WMI providers.                                      |
| 1202     | Error   | 02/12/2026 – 14:11:54 | DFSR failed to contact a Domain Controller to access configuration information. |
| 6016     | Warning | 02/12/2026 – 14:22:10 | DFSR failed to update its configuration in Active Directory Domain Services.    |

All identified DFSR errors and warnings occurred during the initial AD DS installation and Domain Controller promotion.

<img width="951" height="715" alt="image" src="https://github.com/user-attachments/assets/bf68c0e7-195f-44fc-a43c-fa944481fb85" />


### **8.3 – Recovery Event Verification**

Subsequent information events were investigated to determine whether the affected services had recovered.

| Event ID | Date and Time         | Description                                                             |
| -------- | --------------------- | ----------------------------------------------------------------------- |
| 6102     | 02/12/2026 – 14:21:43 | Successful WMI provider registration indicated by the event identifier. |
| 4602     | 02/12/2026 – 14:22:11 | Successful SYSVOL initialisation.                                       |
| 6018     | 02/12/2026 – 14:27:11 | Successful DFSR configuration update in Active Directory.               |
| 1210     | 03/12/2026 – 09:19:01 | Successful initialisation of the RPC listener for replication requests. |

#### **Event ID 4602 – SYSVOL Initialisation**

Event Viewer confirmed that the DFS Replication service successfully initialised the SYSVOL replicated folder.

The server was designated as the primary member of the replicated folder.

The event description indicated that no user action was required.

<img width="912" height="893" alt="image" src="https://github.com/user-attachments/assets/72833920-59de-4fc6-871b-3a17111754e9" />


#### **Event ID 6018 – Configuration Update**

Event Viewer confirmed that the DFS Replication service successfully updated its configuration in Active Directory Domain Services.

The Domain Controller identified in the event was:

```
DC01.corp.example.test
```

<img width="883" height="892" alt="image" src="https://github.com/user-attachments/assets/61ac938b-92cd-43c2-b155-a7cbdac23c3f" />


### **8.4 – Troubleshooting Conclusion**

The investigation identified evidence that the DFS Replication service recovered following the initial configuration errors.

The following observations supported this conclusion:

- SYSVOL was successfully initialised.
- SYSVOL and NETLOGON shares were available.
- Active Directory service diagnostics passed.
- DNS registration diagnostics passed.
- Subsequent DFSR configuration updates succeeded.
- No new DFSR warnings or errors were visible in the reviewed event log on 3 December 2026.

No corrective configuration changes were performed.

Services were not unnecessarily restarted, and event logs were preserved.

**Incident status:** Recovery supported by diagnostic evidence – follow-up monitoring required.

A further `dcdiag /q` check will be performed after the historical events are outside the 24-hour diagnostic window.

Replication between multiple Domain Controllers was not tested because the laboratory currently contains only one Domain Controller.

## **9. Active Directory Users and Computers Verification**

Active Directory Users and Computers (ADUC) was accessed through:

**Server Manager → Tools → Active Directory Users and Computers**

The newly created domain `corp.example.test` was successfully displayed.

The following default containers and organisational units were identified:

| Name                      | Purpose                                                            |
| ------------------------- | ------------------------------------------------------------------ |
| Builtin                   | Default built-in security groups                                   |
| Computers                 | Default container for domain-joined computers                      |
| Domain Controllers        | Organisational Unit containing Domain Controller computer accounts |
| ForeignSecurityPrincipals | Security principals from external trusted domains                  |
| Managed Service Accounts  | Managed service account objects                                    |
| Users                     | Default user and group container                                   |

The **Domain Controllers** Organisational Unit was opened to verify the presence of DC01.

| Parameter   | Value                   |
| ----------- | ----------------------- |
| Name        | DC01                    |
| Object Type | Computer                |
| DC Type     | Global Catalog (GC)     |
| Site        | Default-First-Site-Name |

The presence of DC01 confirmed that the Domain Controller object was available within the Active Directory structure and identified as a Global Catalog server.

<img width="731" height="520" alt="image" src="https://github.com/user-attachments/assets/90566300-b60d-4bd5-99c8-7fa5a0898502" />


## **10. Final Laboratory Architecture**

```
                    Internet
                        |
                  NAT Gateway
                   10.10.10.1
                        |
                   AD-LAB-NET
                  10.10.10.0/24
                        |
                      DC01
              Windows Server 2022
                   10.10.10.10
                        |
          +-------------+-------------+
          |             |             |
        AD DS          DNS      Global Catalog
          |
    corp.example.test
          |
    Active Directory
          |
    +-----+-----------+---------+
    |                 |         |
   Users          Computers    Domain
                             Controllers
                                 |
                                DC01
```

## **11. Final Configuration**

| Parameter               | Configuration                           |
| ----------------------- | --------------------------------------- |
| Server Name             | DC01                                    |
| Operating System        | Windows Server 2022 Standard Evaluation |
| Active Directory Forest | corp.example.test                       |
| Active Directory Domain | corp.example.test                       |
| NetBIOS Domain Name     | CORP                                    |
| Domain Controller       | DC01.corp.example.test                  |
| IPv4 Address            | 10.10.10.10                             |
| IPv4 DNS Server         | 127.0.0.1                               |
| IPv6 DNS Server         | ::1                                     |
| Forest Functional Level | Windows Server 2016                     |
| Domain Functional Level | Windows Server 2016                     |
| AD DS                   | Installed                               |
| DNS Server              | Operational – diagnostic tests passed   |
| Global Catalog          | Enabled                                 |
| SYSVOL                  | Available                               |
| NETLOGON                | Available                               |
| Domain Authentication   | Verified                                |
| ADUC                    | Accessible                              |
| DFS Replication         | Recovery evidence confirmed             |
| DCDIAG                  | Follow-up verification pending          |

## **12. Skills Developed**

- Windows Server role installation and configuration.
- Active Directory Domain Services deployment.
- Active Directory forest and domain creation.
- Domain Controller promotion.
- DNS configuration and verification.
- Understanding Active Directory functional levels.
- Understanding Global Catalog functionality.
- Domain authentication verification.
- DNS A and SRV record investigation.
- SYSVOL and NETLOGON verification.
- Domain Controller diagnostics using DCDIAG.
- Windows Event Viewer investigation.
- DFS Replication troubleshooting.
- Differentiating historical errors from active service failures.
- Active Directory Users and Computers administration interface navigation.

## **13. Lessons Learned**

Active Directory relies heavily on DNS services to locate Domain Controllers and authentication services.

Installing the AD DS role is a separate operation from promoting a server to Domain Controller.

Diagnostic failures do not necessarily indicate an active service failure. Historical event logs must be investigated alongside current service status and subsequent recovery events.

Troubleshooting should be based on evidence rather than unnecessary configuration changes or service restarts.

Preserving event logs is important for understanding the sequence of technical problems and recovery operations.

## **14. Conclusion**

Active Directory Domain Services was successfully installed on Windows Server 2022, and DC01 was promoted to the first Domain Controller in the newly created `corp.example.test` forest.

Internal DNS functionality, domain authentication, LDAP service location records, SYSVOL, NETLOGON and the Active Directory management interface were successfully verified.

Initial DNS registration and DFS Replication errors were investigated using DCDIAG and Windows Event Viewer. Subsequent diagnostic tests and recovery events provided evidence that the initial problems were temporary.

The Active Directory environment is ready for basic user, group and organisational unit administration exercises. A final DCDIAG health check remains scheduled for the next laboratory session.





