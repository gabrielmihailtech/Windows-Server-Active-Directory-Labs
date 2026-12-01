

# **Lab 02 – Windows Server Configuration & Network Settings**

**Date:** 1 December 2026\
**Project:** Windows Server & Active Directory – Practical Labs\
**Status:** Completed

## **1. Scenario**

A small company is preparing a Windows Server 2022 environment to implement centralised user, computer and access management through Active Directory.

Before installing Active Directory Domain Services (AD DS), the server must be properly configured, assigned a meaningful hostname and connected to a dedicated network using a static IP address.

## **2. Objective**

Prepare the existing Windows Server 2022 virtual machine for future Active Directory installation and configuration.

## **3. Lab Environment**

| Component               | Configuration                           |
| ----------------------- | --------------------------------------- |
| Host Operating System   | Windows 10 Home                         |
| Host RAM                | 16 GB                                   |
| Virtualisation Platform | Oracle VirtualBox                       |
| Virtual Machine         | WIN-SRV2022-LAB                         |
| Guest Operating System  | Windows Server 2022 Standard Evaluation |
| Installation Type       | Desktop Experience                      |
| Virtual CPUs            | 2                                       |
| Virtual Disk            | 60 GB VDI                               |
| Initial VM RAM          | 3072 MB                                 |
| Updated VM RAM          | 4096 MB                                 |

## **4. Tasks**

- Review the existing virtual machine configuration.
- Increase the allocated RAM.
- Verify the Windows Server configuration.
- Rename the server.
- Configure the correct time zone.
- Create a dedicated virtual network.
- Configure a static IPv4 address.
- Verify network connectivity and DNS resolution.

## **5. Implementation**

### **5.1 – Virtual Machine Configuration**

The existing Windows Server virtual machine was reviewed in Oracle VirtualBox.

Following the physical laptop memory upgrade from 8 GB to 16 GB, the virtual machine memory allocation was increased from 3072 MB to 4096 MB.

The existing CPU and virtual disk configurations were retained.

Windows Server was successfully started, and the updated memory allocation was confirmed through Server Manager.


<img width="908" height="667" alt="image" src="https://github.com/user-attachments/assets/b647e59e-360a-4554-91f1-546c646612ef" />

*Screenshot 01 – Server Manager showing the initial server configuration and 4 GB RAM.*

### **5.2 – Initial Network Configuration**

The initial network configuration was investigated using Command Prompt.

```
ipconfig /all
hostname
```

The following settings were identified:

| Parameter       | Initial Configuration |
| --------------- | --------------------- |
| Computer Name   | WIN-CJ8TTMHJDKA       |
| Workgroup       | WORKGROUP             |
| Network Mode    | NAT                   |
| DHCP Enabled    | Yes                   |
| IPv4 Address    | 10.0.2.15             |
| Subnet Mask     | 255.255.255.0         |
| Default Gateway | 10.0.2.2              |
| DHCP Server     | 10.0.2.2              |
| DNS Server      | 192.168.18.1          |

<img width="955" height="658" alt="image" src="https://github.com/user-attachments/assets/4f3b360d-bf0c-456c-9fd2-d7cc56d98c07" />

*Screenshot 02 – Initial network configuration displayed in Command Prompt.*

### **5.3 – Server Renaming**

The default computer name was replaced with a meaningful hostname suitable for the future Domain Controller.

The server was renamed using:

**Server Manager → Local Server → Computer Name → Change**

| Parameter     | Value           |
| ------------- | --------------- |
| Original Name | WIN-CJ8TTMHJDKA |
| New Name      | DC01            |
| Workgroup     | WORKGROUP       |

The server was restarted to apply the changes.

Following the restart, Server Manager confirmed the new computer name.

<img width="890" height="652" alt="image" src="https://github.com/user-attachments/assets/7ae8b834-6347-4ef4-bc2e-b931f6129939" />

*Screenshot 03 – Server Manager displaying DC01 after the restart.*

### **5.4 – Time Zone Configuration**

The server was initially configured with the UTC-08:00 time zone.

The time zone was changed to:

**(UTC+00:00) Dublin, Edinburgh, Lisbon, London**

Correct time configuration is important in Active Directory environments because Kerberos authentication depends on accurate clock synchronisation.

Clock synchronisation will be verified separately before Active Directory deployment.

### **5.5 – Virtual Network Creation**

The original VirtualBox NAT configuration was replaced with a dedicated NAT Network.

Unlike standard VirtualBox NAT, NAT Network allows virtual machines connected to the same virtual network to communicate with each other while maintaining external network connectivity.

The following network was created:

| Parameter    | Configuration |
| ------------ | ------------- |
| Network Name | AD-LAB-NET    |
| Network Type | NAT Network   |
| IPv4 Prefix  | 10.10.10.0/24 |
| DHCP Server  | Disabled      |
| IPv6 Support | Disabled      |

The VirtualBox DHCP service was disabled to allow future implementation of Windows Server DHCP services.

### **5.6 – Virtual Network Adapter Configuration**

The Windows Server virtual machine was connected to the newly created NAT Network.

**VirtualBox → Settings → Network → Adapter 1**

| Parameter        | Configuration             |
| ---------------- | ------------------------- |
| Network Adapter  | Enabled                   |
| Attached To      | NAT Network               |
| Network Name     | AD-LAB-NET                |
| Adapter Type     | Intel PRO/1000 MT Desktop |
| Promiscuous Mode | Deny                      |
| Virtual Cable    | Connected                 |

<img width="1135" height="662" alt="image" src="https://github.com/user-attachments/assets/1a54d3d7-ab70-45f3-accb-e240c3e5cae0" />

*Screenshot 04 – VirtualBox network adapter connected to AD-LAB-NET.*

### **5.7 – Static IPv4 Configuration**

A static IPv4 address was configured because the server will provide Active Directory and DNS services in future laboratories.

The network configuration was accessed using:

```
ncpa.cpl
```

The following settings were applied through Ethernet Properties and Internet Protocol Version 4 (TCP/IPv4) Properties:

| Parameter            | Configuration  |
| -------------------- | -------------- |
| IP Address           | 10.10.10.10    |
| Subnet Mask          | 255.255.255.0  |
| Default Gateway      | 10.10.10.1     |
| Preferred DNS Server | 1.1.1.1        |
| Alternate DNS Server | Not configured |

Cloudflare DNS (1.1.1.1) was configured temporarily to verify external DNS resolution.

The DNS configuration will be updated when Active Directory and the internal DNS service are installed.

<img width="764" height="623" alt="image" src="https://github.com/user-attachments/assets/29e20248-00ea-4a68-941e-d39d1bf53ac5" />

*Screenshot 05 – Manual IPv4 configuration in Ethernet Properties.*

## **6. Network Architecture**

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
```

## **7. Connectivity Verification**

### **7.1 – Default Gateway Connectivity**

```
ping 10.10.10.1
```

Results:

- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Packet loss: 0%

**Result: Successful**

### **7.2 – External Network Connectivity**

```
ping 1.1.1.1
```

Results:

- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Packet loss: 0%
- Average response time: 10 ms

**Result: Successful**

### **7.3 – DNS Resolution**

```
nslookup microsoft.com
```

The configured DNS server successfully resolved the Microsoft domain name and returned IPv4 and IPv6 addresses.

**Result: Successful**


<img width="1073" height="607" alt="image" src="https://github.com/user-attachments/assets/0f4ce1fa-31a7-4420-989c-562e16a93542" />

*Screenshot 06 – Gateway connectivity, external connectivity and DNS resolution tests.*

### **7.4 – Final Network Configuration Verification**

```
ipconfig /all
```

The command confirmed that the static IPv4 configuration had been successfully applied.

| Parameter       | Final Value   |
| --------------- | ------------- |
| Host Name       | DC01          |
| DHCP Enabled    | No            |
| IPv4 Address    | 10.10.10.10   |
| Subnet Mask     | 255.255.255.0 |
| Default Gateway | 10.10.10.1    |
| DNS Server      | 1.1.1.1       |

**Result: Successful**

<img width="1073" height="646" alt="image" src="https://github.com/user-attachments/assets/5ad6ef12-b4f2-4895-9fdb-d5f34e566bc2" />

*Screenshot 07 – Final network configuration displayed using ipconfig /all.*

## **8. Troubleshooting**

### **Issue 1 – Windows Server Lock Screen**

**Problem:** The Windows Server login screen did not respond to normal mouse clicks.

**Cause:** Windows Server required the Ctrl+Alt+Delete key combination before authentication.

**Resolution:** The required key combination was sent through the VirtualBox Input menu.

**Status:** Resolved.

### **Issue 2 – Server Name Not Updated**

**Problem:** The original computer name remained unchanged after the first configuration attempt.

**Resolution:** System Properties was accessed using:

```
sysdm.cpl
```

The correct computer name field was modified, and the server was restarted.

**Status:** Resolved.

### **Issue 3 – NAT Network IPv6 Configuration Error**

**Problem:** VirtualBox displayed the following error:

```
No IPv6 prefix specified
```

**Cause:** IPv6 support was enabled without a configured IPv6 network prefix.

**Resolution:** IPv6 support was disabled in the NAT Network configuration, and the changes were successfully applied.

IPv6 was not disabled within the Windows Server operating system.

**Status:** Resolved.

## **9. Final Server Configuration**

| Parameter             | Final Configuration                     |
| --------------------- | --------------------------------------- |
| Virtual Machine       | WIN-SRV2022-LAB                         |
| Computer Name         | DC01                                    |
| Operating System      | Windows Server 2022 Standard Evaluation |
| RAM                   | 4096 MB                                 |
| CPU                   | 2 vCPU                                  |
| Workgroup             | WORKGROUP                               |
| Network Mode          | NAT Network                             |
| Network Name          | AD-LAB-NET                              |
| Network Prefix        | 10.10.10.0/24                           |
| IPv4 Address          | 10.10.10.10                             |
| Subnet Mask           | 255.255.255.0                           |
| Default Gateway       | 10.10.10.1                              |
| DNS Server            | 1.1.1.1 (temporary)                     |
| DHCP                  | Disabled                                |
| Gateway Connectivity  | Verified                                |
| External Connectivity | Verified                                |
| DNS Resolution        | Verified                                |
| Time Zone             | Dublin                                  |
| AD DS                 | Not installed                           |

## **10. Skills Developed**

- Windows Server administration.
- Virtual machine resource management.
- Server Manager navigation.
- Computer naming conventions.
- VirtualBox network configuration.
- Understanding NAT and NAT Network.
- Static IPv4 configuration.
- Default gateway configuration.
- DNS configuration and verification.
- Network connectivity testing.
- Basic Windows Server troubleshooting.

## **11. Conclusion**

The existing Windows Server 2022 virtual machine was successfully configured and connected to a dedicated virtual network.

The server was assigned a meaningful hostname, a static IPv4 address and temporary DNS settings.

Gateway connectivity, external network connectivity and DNS resolution were successfully verified.

The basic server and network configuration is now ready for the next stage of the laboratory. Clock synchronisation, Windows updates and the internal DNS configuration remain outstanding.

## **12. Next Laboratory**

**Lab 03 – Active Directory Domain Services & Domain Controller Installation**

- Verify server readiness.
- Install Active Directory Domain Services.
- Create a new Active Directory forest.
- Configure the proposed domain `corp.example.test`.
- Promote DC01 to Domain Controller.
- Configure and verify internal DNS services.

