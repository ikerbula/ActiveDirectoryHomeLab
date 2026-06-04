# 🖥️ Active Directory Home Lab — Oracle VirtualBox + PowerShell

A hands-on home lab project simulating a real enterprise Windows environment using Oracle VirtualBox. This lab covers setting up a Windows Server 2019 domain controller, configuring Active Directory Domain Services, setting up DHCP and NAT routing, enforcing Group Policy, and automating bulk user creation with PowerShell — resulting in **1,052 users** created automatically.

---

## 📋 Overview

| Component | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Server OS | Windows Server 2019 Standard Evaluation |
| Client OS | Windows 10 (64-bit) |
| Domain | mydomain.com / MYDOMAIN |
| DC IP Address | 172.16.0.1 |
| DHCP Scope | 172.16.0.100 – 172.16.0.200 |
| Users Created | 1,052 (via PowerShell) |

---

## 🌐 Network Configuration

| VM | Role | Network Adapters |
|---|---|---|
| DC | Domain Controller / DHCP / NAT Router | Adapter 1: NAT (Internet), Adapter 2: Internal Network (intnet) |
| CLIENT1 | Windows 10 Domain Client | Adapter 1: Internal Network (intnet) |

The DC uses dual NICs — one facing the internet (NAT) and one facing the internal network. It acts as the default gateway and DNS server for all internal clients.

---

## 🛠️ What Was Built

**1. VM Setup**
- Created two VMs in VirtualBox: DC (Windows Server 2019) and CLIENT1 (Windows 10)
- Configured dual network adapters on the DC for NAT + Internal networking
- Installed VirtualBox Guest Additions on both VMs

**2. Network & IP Configuration**
- Set static IP on DC internal adapter: `172.16.0.1 / 255.255.255.0`
- Set DNS server to loopback `127.0.0.1` (DC serves its own DNS)
- Renamed network adapters to "Internet" and "Internal" for clarity

**3. Active Directory Domain Services**
- Installed AD DS + Group Policy Management via Server Manager
- Promoted the server to a Domain Controller
- Created a new forest with root domain: `mydomain.com` (NetBIOS: `MYDOMAIN`)

**4. Routing & Remote Access (NAT)**
- Installed Remote Access role with DirectAccess/VPN and Routing services
- Configured NAT so internal clients route internet traffic through the DC's external NIC

**5. DHCP Server**
- Installed DHCP Server role
- Created IPv4 scope named `172.16.0.100-200`
- IP range: `172.16.0.100` – `172.16.0.200`, subnet `255.255.255.0`
- Default gateway set to `172.16.0.1`
- Verified: CLIENT1 received `172.16.0.100` automatically and successfully pinged `www.google.com`

**6. Organizational Units & Admin Account**
- Created `_USERS` OU to hold all PowerShell-generated accounts
- Created `Admins` OU with personal admin account `Iker Bula` (a-ibula)
- Added admin account to Domain Admins group

**7. PowerShell Bulk User Creation**
- Downloaded AD_PS-master script package
- Ran `1_CREATE_USERS.ps1` in PowerShell ISE as Administrator
- Script read from `names.txt` and created **1,052 domain user accounts** in the `_USERS` OU
- Verified all users appeared in Active Directory Users and Computers

**8. Windows 10 Client — Domain Join**
- Installed Windows 10 on CLIENT1 VM
- Confirmed DHCP assignment: IP `172.16.0.100`, gateway `172.16.0.1`, DNS suffix `mydomain.com`
- Joined CLIENT1 to `mydomain.com` domain (received "Welcome to the mydomain.com domain" confirmation)
- CLIENT1 appeared in AD Computers container as `CLIENT1`
- Logged into CLIENT1 with domain account `mydomain\ibula` — confirmed with `whoami`

---

## ⚙️ PowerShell Script — Bulk User Creation

```powershell
# ----- Edit these Variables for your own Use Case ----- #
$PASSWORD_FOR_USERS   = "Password1"
$USER_FIRST_LAST_LIST = Get-Content .\names.txt
# ------------------------------------------------------ #

$password = ConvertTo-SecureString $PASSWORD_FOR_USERS -AsPlainText -Force
New-ADOrganizationalUnit -Name _USERS -ProtectedFromAccidentalDeletion $false

foreach ($n in $USER_FIRST_LAST_LIST) {
    $first    = $n.Split(" ")[0].ToLower()
    $last     = $n.Split(" ")[1].ToLower()
    $username = "$($first.Substring(0,1))$($last)".ToLower()
    Write-Host "Creating user: $($username)" -BackgroundColor Black -ForegroundColor Cyan

    New-AdUser -AccountPassword $password `
               -GivenName $first `
               -Surname $last `
               -DisplayName $username `
               -Name $username `
               -EmployeeID $username `
               -PasswordNeverExpires $true `
               -Path "ou=_USERS,$(([ADSI]'').distinguishedName)" `
               -Enabled $true
}
```

---

## 📺 Demo

🎥 [Full Video Walkthrough](https://youtu.be/MHsI8hJmggI?si=xzoItR_VKSnOYmw9)

---

## 📚 Skills Demonstrated

- Windows Server 2019 administration
- Active Directory Domain Services (AD DS) setup and management
- DNS and DHCP configuration
- NAT routing with Remote Access role
- Organizational Unit (OU) and Group Policy structure
- PowerShell scripting and automation
- Windows 10 domain join and user authentication
- Oracle VirtualBox networking (NAT + Internal Network)

---

## 🔗 Related Projects

- [pfSense Firewall Lab](https://github.com/ikerbula/pfsense-firewall-lab)
- [Full Home Lab Integration](https://github.com/ikerbula/home-lab-integration)
