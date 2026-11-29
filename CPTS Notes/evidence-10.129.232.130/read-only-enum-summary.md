# HTB Voleur — read-only authenticated enumeration

- Target: `10.129.232.130`
- Date: `2026-11-29` (Asia/Singapore)
- Scope: SMB/LDAP/Kerberos/RPC authenticated enumeration and secrets; no writes.
- Credentials were not sent because no target service accepted a TCP connection.

## Evidence

1. Windows nmap full TCP scan (`tcp-full.txt`): host responded, but all `65535` TCP ports were `filtered (admin-prohibited)`.
2. Windows targeted scan (`ad-targeted.txt`): ports `53, 88, 135, 139, 389, 445, 464, 636, 3268, 3269, 5985, 9389` all `filtered`.
3. WSL tunnel targeted scan (run through the HTB route): the same ports all returned `filtered/no-response`.
4. WSL routing showed `10.129.0.0/16 via 10.10.14.1` on the HTB interface, so this is not only a missing Windows route.
5. Direct TCP probe to `10.129.232.130:445` failed.

## Result

Authenticated SMB/LDAP/Kerberos/RPC enumeration and secret discovery are blocked at transport reachability. No target-side finding or credential validation was established, and no target state was changed.

## Resume condition

Re-run the same targeted scan after the HTB VPN/target is confirmed reachable or the target is restarted. Once any of `445/389/88/135` is open, use the supplied account selectively for SMB share/domain metadata, LDAP naming contexts and ACLs, Kerberos clock/SPN checks, and RPC enumeration.
