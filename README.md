# active-directory-hardening
## Tools Used
- Windows Server
- Active Directory (AD)
- PowerShell

## Objectives
- Set up and secure an Active Directory domain
- Apply Group Policies and least privilege access
- Monitor logins and enforce security baselines

## Steps Taken
1. Installed AD DS role on Windows Server
2. Configured organizational units (OUs) and user accounts
3. Applied Group Policies (password policies, lockout thresholds, UAC settings)
4. Used PowerShell scripts for auditing login events
5. Implemented least privilege and role-based access controls

## Sample Output
- `powershell_audit.ps1` (audit script)
- `group_policy_screenshot.png` (applied GPOs)

## Lessons Learned
- Importance of access controls
- Benefits of centralized authentication
- How GPOs enforce security at scale
