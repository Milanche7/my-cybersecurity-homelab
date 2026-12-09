# Exercise 09 - Windows Privilege Escalation & Local Administrator Group Abuse Investigation

## Overview

In this exercise, I investigated a controlled privilege-assignment scenario on a domain-joined Windows client.

A standard domain user was added to the local **Administrators** group. I reviewed the Windows Security events, verified the user's elevated logon token, tested a harmless administrative action in the registry, and checked how Wazuh reported the activity. I then removed the test changes and confirmed the group membership was reverted.

This was an authorized lab simulation. No exploit or malware was used, and the test account was not granted Domain Admin privileges.

## Lab Environment

- **Domain Controller:** Windows Server with Active Directory
- **Target:** Domain-joined Windows client
- **Monitoring:** Wazuh Manager and Windows Security Event Logs
- **Tools:** PowerShell, Event Viewer, Wazuh Dashboard

Hostnames, domain details, account identifiers and private IP addresses have been omitted from this public write-up.

## Preparation

I checked the existing members of the local **Administrators** group and confirmed that the temporary test account initially had standard **Domain Users** membership.

On the Windows client, I checked and enabled the required auditing categories:

- Security Group Management — Success and Failure
- Special Logon — Success
- Logon — Success and Failure

I also verified that the Wazuh agent was active and collecting Windows Security events.

## Simulation

I used an administrative account to add the temporary domain user to the local **Administrators** group on the Windows client.

After the group change, I signed in with the test account and checked its group membership and token information using `whoami /groups` and `whoami /priv`.

To verify that the elevated session could perform an administrative operation, I created a dedicated test key under:

```text
HKLM\SOFTWARE\Exercise09Lab
```

I added a harmless string value named `PrivilegeCheck` and verified that it was present. This was a controlled registry change created only for the exercise.

## Investigation and Evidence

I reviewed the Windows **Security** log on the client and correlated the events by account, timestamp and logon ID.

| Event ID | Finding |
|---|---|
| 4732 | A member was added to the local **Administrators** group. The event identified the administrative account that made the change. The member SID matched the temporary test account. |
| 4624 | The test account successfully signed in locally (Logon Type 2). Windows recorded both a standard and an elevated linked logon session. The elevated session showed `Elevated Token: Yes`. |
| 4672 | Windows assigned special privileges to the test account's elevated logon session. The logon ID matched the elevated 4624 event. |
| 4733 | During cleanup, the test account was removed from the local **Administrators** group. The member SID matched the temporary account. |

The elevated 4624 and 4672 events shared the same logon ID (`0xA18C99`). This linked the successful elevated logon to the special privileges recorded by Windows.

The 4672 event included these privileges:

- `SeSecurityPrivilege`
- `SeTakeOwnershipPrivilege`
- `SeLoadDriverPrivilege`
- `SeBackupPrivilege`
- `SeRestorePrivilege`
- `SeDebugPrivilege`
- `SeSystemEnvironmentPrivilege`
- `SeImpersonatePrivilege`
- `SeDelegateSessionUserImpersonatePrivilege`

Event ID 4672 records privileges assigned to a logon session. It does not, by itself, prove that every listed privilege was used. The separate registry test confirmed that the elevated account could perform the specific administrative write used in this lab.

## Wazuh Findings

Wazuh received and displayed the main events from the Windows client:

| Event ID | Wazuh rule | Level | Description / result |
|---|---:|---:|---|
| 4732 | 60154 | 12 | Administrators Group Changed |
| 4624 | 60118 | 3 | Windows Workstation Logon Success |
| 4672 | 67028 | 3 | Special privileges assigned to new logon |

The 4732 alert was the main detection in this exercise. It identified a change to the local Administrators group and included the actor and member SID fields needed for investigation.

I also checked the Wazuh event for 4672 using the logon ID from the elevated 4624 event. This avoided confusing the test user's event with unrelated 4672 events generated for Windows system accounts.

Wazuh attached the MITRE mapping **T1484 — Domain Policy Modification** to some of these records. The activity in this lab was a change to local group membership, not a domain policy or Group Policy modification. I treated the mapping as alert metadata to validate, not as evidence that a domain policy was changed.

The 4733 cleanup event was confirmed in the Windows Security log. I did not rely on a Wazuh alert for that event.

## Timeline

The following times are from the lab's local event logs on December 6 and December 8, 2026 (CET, UTC+1).

| Date and time | System | Event | Activity |
|---|---|---:|---|
| Dec 6, 17:14:34 | Windows client | 4732 | The temporary test account was added to the local Administrators group. Wazuh generated rule 60154, level 12. |
| Dec 6, 17:27:53 | Windows client | 4624 | The test account signed in interactively (Logon Type 2). The elevated linked session showed `Elevated Token: Yes`. |
| Dec 6, 17:27:53 | Windows client | 4672 | Special privileges were assigned to the elevated session. The logon ID matched the elevated 4624 event. |
| Dec 6, after logon | Windows client | — | The elevated account successfully created and verified the dedicated test registry value. |
| Dec 8, 17:40:10 | Windows client | 4733 | The test account was removed from the local Administrators group. |

## Findings and Impact Assessment

- A standard domain user was added to the local **Administrators** group on one Windows client.
- The Windows Security event identified the administrative account that made the group change.
- The test account later signed in interactively and received an elevated token.
- Event ID 4672 recorded special privileges for the same elevated logon session.
- The elevated account successfully created the dedicated test value under `HKLM`.
- The account was a local administrator on the test client only. It was not made a Domain Admin.
- This exercise did not demonstrate compromise of the Domain Controller or lateral movement to another endpoint.

In a real environment, an unauthorized addition to a local Administrators group would warrant a high-priority investigation because it grants broad control over that endpoint. In this lab, the change was intentional and restricted to the test client.

## Recommended Response

For a similar change that was not authorized, I would:

1. Confirm who made the group change and whether it was approved.
2. Remove the unapproved account from the local Administrators group after preserving the relevant evidence.
3. Review the account's logon activity and check other endpoints for unexpected privilege changes.
4. Investigate administrative actions performed after the elevated logon, including registry, service, software and security-setting changes.
5. Review the source administrative account and its use if the change was not expected.
6. Keep the relevant Windows Security and SIEM records for follow-up investigation.

## Cleanup

After collecting the evidence, I:

- Removed the test registry key from `HKLM\SOFTWARE\Exercise09Lab`.
- Removed the temporary account from the local **Administrators** group.
- Confirmed the removal with Event ID 4733 in the Windows Security log.
- Deleted the temporary domain account from Active Directory.
- Kept the Windows Security and Wazuh event records.
- Left the required audit settings enabled for future lab monitoring.

## Conclusion

This exercise helped me investigate local privilege changes on a Windows endpoint. By correlating Events 4732, 4624 and 4672, I identified the group change, verified the elevated logon session and reviewed the special privileges assigned to it. I also confirmed the removal with Event ID 4733 and checked how Wazuh reported the activity.

It reinforced the importance of checking the underlying event fields and correlating logon IDs instead of relying only on an alert description or MITRE mapping.
