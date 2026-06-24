# Active Directory Home Lab
### Windows Server 2022 · VirtualBox · PowerShell

A self-built domain environment simulating real enterprise help desk and sysadmin workflows. Built to develop hands-on IT support skills before entering the workforce as a Computer Science co-op student.

---

## Architecture
┌─────────────────────────────────────────┐
│              VirtualBox Host            │
│                                         │
│  ┌─────────────────┐  ┌──────────────┐  │
│  │  Windows Server │  │  Windows 10  │  │
│  │      2022       │  │    Client    │  │
│  │                 │  │              │  │
│  │  Domain         │  │  Joined to   │  │
│  │  Controller     │◄─┤  lab.local   │  │
│  │  (lab.local)    │  │              │  │
│  │                 │  │              │  │
│  │  AD DS          │  │  Standard    │  │
│  │  DNS            │  │  User        │  │
│  │  DHCP           │  │  Account     │  │
│  └─────────────────┘  └──────────────┘  │
│         Internal Network (NAT)          │
└─────────────────────────────────────────┘

---

## Environment

| Component | Details |
|---|---|
| Hypervisor | VirtualBox |
| Domain Controller OS | Windows Server 2022 Datacenter |
| Client OS | Windows 10 Pro |
| Domain Name | lab.local |
| Networking | Internal Network + NAT |
| Admin Tools | ADUC, Group Policy Management, PowerShell |

---

## What I Built

### Active Directory
- Configured a Windows Server 2022 VM as a Domain Controller
- Set up a Windows 10 client and joined it to the domain
- Created 10+ user accounts and security groups across multiple Organizational Units (OUs)
- Structured OUs to reflect a realistic department hierarchy (IT, HR, Finance)

### Group Policy
- Created and linked GPOs to enforce password complexity and expiration policies
- Restricted Control Panel access for standard users via GPO
- Configured network drive mapping on login via GPO logon scripts

### PowerShell Automation
- Automated bulk user account creation from a CSV template
- Scripted password resets and account unlocks to reduce manual steps
- Used `Get-ADUser`, `Set-ADAccountPassword`, `Unlock-ADAccount` cmdlets

### Help Desk Scenario Practice
Simulated and resolved the following real-world tickets:
- Domain join failures — diagnosed via `ipconfig /all` and DNS configuration
- Locked user accounts — resolved via ADUC and `Unlock-ADAccount`
- DNS resolution errors — traced and fixed using `nslookup` and DNS Manager
- GPO not applying — diagnosed using `gpresult /r` and `gpupdate /force`
- User cannot access network drive — resolved via GPO scope and OU membership

---

## PowerShell Scripts

### Bulk User Creation
```powershell
Import-Csv "users.csv" | ForEach-Object {
    New-ADUser `
        -Name "$($_.FirstName) $($_.LastName)" `
        -GivenName $_.FirstName `
        -Surname $_.LastName `
        -SamAccountName $_.Username `
        -UserPrincipalName "$($_.Username)@lab.local" `
        -Path "OU=$($_.Department),DC=lab,DC=local" `
        -AccountPassword (ConvertTo-SecureString $_.Password -AsPlainText -Force) `
        -Enabled $true
}
```

### Account Unlock
```powershell
Unlock-ADAccount -Identity "jsmith"
```

### Password Reset
```powershell
Set-ADAccountPassword -Identity "jsmith" `
    -NewPassword (ConvertTo-SecureString "NewP@ss123" -AsPlainText -Force) `
    -Reset
```

### Find All Locked Accounts
```powershell
Search-ADAccount -LockedOut | Select-Object Name, SamAccountName, LockedOut
```

---

## Key Concepts Learned

- How Active Directory domain structure works (Forest → Domain → OU → User)
- How DNS underpins AD authentication and why DNS errors break domain joins
- How GPOs are applied, inherited, and overridden across OUs
- How PowerShell cmdlets map to GUI actions in ADUC
- How to systematically diagnose help desk tickets using Windows native tools

---

## Tools & Technologies

`Windows Server 2022` `Active Directory` `Group Policy` `PowerShell` `VirtualBox` `DNS` `DHCP` `ADUC` `Windows Event Viewer` `ipconfig` `gpresult` `nslookup`

---

## Author

**Michael Guo** — Computer Science Co-op Student, Toronto Metropolitan University  
[LinkedIn](https://linkedin.com/in/michael-guo) · [Email](mailto:m1guo@torontomu.ca)
