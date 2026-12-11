# Healthcare IT Infrastructure Lab

**Personal homelab project by Alexis Battiste**  
Hands-on work completed November–December 2026.

I built a Windows domain environment for a fictional clinic to practice entry-level IT support and systems administration. The project covers user accounts, department access, workstation policies and common account-support tasks.

All employee identities and sample files are fictional. This project did not use real patient records, deploy an EHR application or assess healthcare compliance.

## Results

- Deployed Windows Server 2025 with Active Directory Domain Services and DNS.
- Joined a Windows 11 workstation to `clinic.example.test`.
- Verified Maya Carter and Jordan Ellis could sign in with their domain accounts and correct department groups.
- Configured Registration and Billing shares with department-specific NTFS and share permissions.
- Tested sample file creation, editing and deletion in each user’s own department, plus denied access to the other department.
- Automatically mapped Registration as **R:** for Maya and Billing as **B:** for Jordan using Group Policy Preferences and group targeting.
- Configured a 300-second inactivity lock and verified the applied GPO; the lock behavior was observed during testing.
- Reset Maya’s password, required her to choose a new password, and tested disabling and re-enabling her account.
- Confirmed Registration access returned after restoration while Billing remained restricted.

## Lab topology

![Healthcare IT lab network diagram](Healthcare_IT_Lab_Network_Diagram.png)

| System | Role | Address |
|---|---|---|
| CLINIC-SRV01 | Windows Server 2025 Evaluation; AD DS, DNS and department shares | 192.168.77.10/24 |
| CLINIC-PC01 | Windows 11 Enterprise Evaluation; domain workstation | 192.168.77.20/24 |

The VMs use the Hyper-V **Clinic-Lab Internal switch**. Both use `192.168.77.10` for DNS and have no default gateway in the final lab setup. Each VM has 2 virtual processors, 4 GB fixed RAM and an 80 GB dynamically expanding disk. The Windows 11 Pro host has an Intel i5-8500T and 32 GB RAM.

## Directory and access design

Domain: `clinic.example.test`  
NetBIOS name: `CLINIC`

The **Clinic** OU contains Registration, Billing, Clinical, IT and Workstations. Clinical and IT are placeholders. The workstation computer object is in Workstations; the two user accounts are in their corresponding department OUs.

| Fictional user | Global security group | Allowed share and drive | Other department |
|---|---|---|---|
| Maya Carter | GG_Registration_Staff | Registration, R: | Billing denied |
| Jordan Ellis | GG_Billing_Staff | Billing, B: | Registration denied |

Each department group has NTFS **Modify** and share **Change + Read**. Broad Users folder entries and Everyone share permissions were removed. Administrative and system permissions were retained. Drive targeting chooses the mapping; share and NTFS permissions control access.

## Group Policy

| GPO | Link | Configuration |
|---|---|---|
| Clinic- Workstation Auto Lock | Clinic/Workstations | Computer inactivity limit: 300 seconds |
| Clinic - Department Drive Maps | Clinic | User Preferences drive maps R: and B:, targeted to the corresponding security group |

Drive items use Replace, Reconnect, and removal when no longer applied. Removal after changing group membership was not tested.

## Verification

I used `nslookup`, `whoami`, `whoami /groups`, `gpupdate /force` and `gpresult /r`, alongside client sign-ins and direct network-share tests. Screenshots and test context are included in the final report.

| Scenario | Outcome |
|---|---|
| Exact DNS and LDAP SRV queries | Returned the expected server address and LDAP service record |
| Domain sign-in and group membership | Correct user and department group for both accounts |
| Own-department sample files | Created, edited and deleted |
| Cross-department shares | Access denied in both directions |
| Group-targeted drive maps | Correct drive only; each mapped share opened |
| Idle workstation lock | Applied GPO shown; password required after observed idle lock |
| Password reset | Required change completed and sign-in restored |
| Disabled account | New sign-in blocked |
| Re-enabled account | Sign-in and Registration restored; Billing still denied |

## Troubleshooting examples

- **DNS timeouts:** used an exact fully qualified name with a trailing period and configured a reverse zone/PTR record. Later lookups resolved without timeouts. The screenshots do not establish the cause of every earlier timeout.
- **Domain-join authentication:** corrected the account/password used for the join; sign-in as `Administrator@clinic.example.test` succeeded.
- **Command syntax:** corrected spelling and spacing, and used `gpresult /r` in an elevated prompt to verify computer policies.
- **Drive-map warning:** accepted Replace mode when enabling removal of an item that no longer applies, then verified both user mappings.

## Documentation

[Final project report](Healthcare_IT_Infrastructure_Lab_Final_Report.docx) includes the environment, results, selected screenshots, troubleshooting and limitations. The separate Stage 01–05 reports record the detailed sessions.

The project stages were: server setup; Active Directory/DNS; workstation/access control; drive mapping; account support/testing; portfolio documentation.

## Scope and limitations

This is a training design with one domain controller, which also hosts shares for lab simplicity. No separate file server, second domain controller, backup/restore test, monitoring platform or EHR system was deployed. The operating systems are evaluation editions.

Account-disable testing covered a new sign-in after sign-out, not revocation of existing sessions. Drive cleanup after group removal was not tested. Checkpoints recorded during setup are not a claim of a tested backup strategy. The project demonstrates the outcomes above; it does not establish production readiness or regulatory compliance.

## Skills practiced

Hyper-V, Windows Server, Active Directory, DNS, static IPv4 configuration, organizational units, security groups, Group Policy Preferences, NTFS/share permissions, account support, access testing and technical documentation.
