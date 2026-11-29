# HTB Voleur — AD fast-lane read-only results

Target: `dc.voleur.htb` / `10.129.232.130` / `VOLEUR.HTB`  
Scope: authenticated SMB, LDAP, Kerberos, RPC, SPN, ACL, ADCS and interesting-user checks. No AD or filesystem writes.

## Confirmed

- DNS: `dc.voleur.htb -> 10.129.232.130`.
- SMB: Kerberos authentication succeeds as `svc_ldap`; signing is enabled and required; SMBv1 is disabled; NTLM is disabled; host is a DC.
- LDAP: Kerberos authentication succeeds; domain SID is `S-1-5-21-3927696377-1337352550-2781715495`.
- Clock: SMB reports `2026-11-29T13:52:55Z`, consistent with the operator UTC clock; no clock-skew blocker observed.
- ADCS: Certipy over LDAP found 0 CAs, 0 certificate templates, and 0 enabled templates. ADCS is currently a negative branch.
- SPNs: `GetUserSPNs.py` returned `No entries found!`; the enumerated users have no roastable service SPNs. `kadmin/changepw` on `krbtgt` is the only observed user SPN.
- AS-REP: all tested named users either require pre-authentication or returned `KDC_ERR_CLIENT_REVOKED`; no AS-REP hash was obtained.
- Users: LDAP/GetADUsers returned 12 users, including `Todd.Wolfe`, `svc_ldap`, `svc_iis`, `svc_backup`, and `svc_winrm`.
- Todd.Wolfe: OU `Second-Line Support Technicians`; member of `Second-Line Technicians` and `Remote Management Users`; UAC `66048` (`NORMAL_ACCOUNT | DONT_EXPIRE_PASSWORD`).
- `svc_ldap`: OU `Service Accounts`; member of `Restore_Users`; UAC `NORMAL_ACCOUNT | DONT_EXPIRE_PASSWORD`.

## Concrete ACL edge

BloodHound plus a direct `dacledit.py -action read` verification show:

`svc_ldap` (RID `1106`) -> `svc_winrm` (RID `1601`) -> validated-SPN property write (`f3a64788-5306-11d1-a9c5-0000f80367c1`, `ReadProperty, WriteProperty`, access mask `0x30`).

This is a target-side control edge. It was not exercised because adding/changing an SPN would modify AD.

## Minimal next tests

1. If the scope remains strictly read-only: validate `svc_ldap` and `svc_iis` credential reuse only against already exposed authenticated services (for example SMB/WinRM), one account at a time; do not spray.
2. If a controlled AD write is later authorized: the shortest evidence-backed branch is `svc_ldap -> validated-SPN write on svc_winrm -> one SPN assignment -> one TGS request -> offline crack/validation`. This requires explicit approval because it changes the `svc_winrm` object.
3. Before any write, resolve the current `svc_winrm` ACL again and record the exact object/attribute; after any approved test, remove the temporary SPN and verify the attribute is restored.
4. Do not spend more time on ADCS, generic Kerberoasting, or AS-REP roasting unless new directory evidence changes those prerequisites.

## Local artifact

The read-only BloodHound collection is in WSL at `/home/pai/.nxc/logs/DC_dc.voleur.htb_2026-11-29_215306_bloodhound.zip`.
