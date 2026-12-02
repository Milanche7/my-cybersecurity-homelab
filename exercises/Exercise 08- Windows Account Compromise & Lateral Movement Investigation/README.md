# Exercise 08 - Windows Account Compromise & Lateral Movement Investigation

## Overview

In this exercise, I investigated a controlled simulation of suspicious domain-account use and remote access to a Windows SMB share.

I used a temporary, non-administrative domain account from a Kali Linux machine to make one failed authentication attempt, then authenticate successfully to a dedicated SMB share on a Windows client. I reviewed the resulting Windows Security events and Wazuh alerts, correlated the activity with the Domain Controller logs, and verified the transferred file.

This was a lab simulation. No real account compromise or malware was involved.

## Lab Environment

- **Domain Controller:** Windows Server with Active Directory
- **Target:** Domain-joined Windows client
- **Source:** Kali Linux
- **Monitoring:** Wazuh Manager and Windows Event Logs
- **Protocols:** SMB over TCP 445; NTLMv2 authentication

Hostnames, domain details, usernames and private IP addresses have been omitted from this public write-up.

## Preparation

I verified that the Windows client and Domain Controller were reporting to Wazuh. I checked Windows auditing for:

- Logon — Success and Failure
- File Share — Success and Failure
- Detailed File Share — Success and Failure
- Credential Validation — Success and Failure

I created a temporary domain account with standard **Domain Users** membership and no administrative privileges. On the Windows client, I created a dedicated folder and a custom SMB share, then granted the test account the access required for the exercise.

## Simulation

From Kali Linux, I used `smbclient` to access the custom SMB share.

1. I attempted to authenticate with an incorrect password.
2. I authenticated successfully with the temporary test account.
3. I listed the share contents.
4. I uploaded a harmless text file named `exercise08-proof.txt`.
5. I checked the file on the Windows client and calculated its SHA-256 hash on both systems.

The source and destination hashes matched, confirming that the file arrived without a content change.

## Investigation and Evidence

I reviewed the **Security** log on the Windows client and the Domain Controller, then compared the events with the Wazuh alerts.

| Event ID | System | Finding |
|---|---|---|
| 4625 | Windows client | Failed network logon for the temporary account. Logon Type 3; the substatus `0xC000006A` indicated an incorrect password. |
| 4776 | Domain Controller | NTLM credential validation failed with `0xC000006A`, then succeeded with `0x0`. |
| 4624 | Windows client | Successful network logon, Logon Type 3, using NTLMv2. The source was the Kali system. |
| 5140 | Windows client | The custom SMB share was accessed. |
| 5145 | Windows client | Detailed share-access checks included a granted `WriteData (or AddFile)` request for `exercise08-proof.txt`. |

The successful logon (4624) and subsequent share-access events (5140 and 5145) used the same logon ID, which allowed me to correlate them as part of the same logon session.

### Wazuh Findings

The supplied Wazuh records included these alerts:

| Event ID | Wazuh rule | Level | Description / result |
|---|---:|---:|---|
| 4625 | 60122 | 5 | Logon failure — unknown user or bad password |
| 4624 | 92657 | 6 | Successful remote logon detected |
| 5140 | 67017 | 3 | A network share was accessed |
| 4776 | 60104 | 5 | Windows audit failure event |

Event ID 5145 was confirmed in the Windows Security log, but I did not find a corresponding 5145 record in the Wazuh alert results I reviewed. The absence of that alert does not mean the Windows event was absent; I used the local Security log as evidence for the detailed file-access check.

Wazuh's description for rule **92657** mentioned possible Pass-the-Hash activity and a possible RDP connection. I treated this as an investigation lead, not proof. In this simulation, I used `smbclient` with the test account's password to access an SMB share. I did not perform an RDP connection or a Pass-the-Hash technique. The Windows event showed a network logon (Type 3) using NTLMv2.

Wazuh rule **67017** mapped the share-access event to `T1021.002` (SMB/Windows Admin Shares). The share used in this exercise was a custom lab share, not a Windows administrative share. The MITRE mapping is therefore useful context, but it should not be read as proof that an administrative share was accessed.

## Timeline

The following times are from the lab's local event logs on November 28, 2026.

| Time | System | Event | Activity |
|---|---|---:|---|
| 16:52:25 | Domain Controller | 4776 | Credential validation failed (`0xC000006A`). |
| 16:52:25 | Windows client | 4625 | Network logon failed for the same test account. |
| 16:52:55 | Domain Controller | 4776 | Credential validation succeeded (`0x0`). |
| 16:52:55 | Windows client | 4624 | Successful NTLMv2 network logon, Type 3. |
| 16:52:55 | Windows client | 5140 | The custom SMB share was accessed. |
| 16:53:05–16:53:17 | Windows client | 5145 | Share-object access checks were recorded, including the file-write request. |

## File Verification

The file uploaded from Kali was present on the Windows client.

- **File:** `exercise08-proof.txt`
- **Size:** 29 bytes
- **Content:** `Exercise 08 -SMB access test`
- **SHA-256:** `22CD95FDFB88F0EC8817708D7DF405F79A24C1ECB58EFB647FFFC5DC72E0A38F`

I calculated the SHA-256 hash on both Kali and Windows. The values matched.

This hash identifies the harmless test file created for this exercise; it is not an indicator of malware.

## Findings and Impact Assessment

- A failed network authentication attempt was followed by a successful authentication for the same temporary account.
- The successful session originated from the Kali system and used NTLMv2.
- The account accessed the custom SMB share and was granted permission to write the test file.
- The transferred file was verified on the target system, and its hash matched the source file.
- The test account belonged to **Domain Users** and did not have administrative group membership.
- This exercise confirmed remote SMB access and file transfer. It did **not** demonstrate remote command execution, administrative access, or movement to another endpoint.

In a real environment, an unexpected successful network logon followed by SMB file access would require investigation of the account, source endpoint, accessed resources and any related activity. The events from this controlled lab do not, by themselves, establish a real account compromise.

## Recommended Response

For a similar activity that was not authorized, I would:

1. Validate whether the account owner and source device are expected to access the target share.
2. Temporarily disable or reset the account if compromise is suspected, following the incident-response process.
3. Review the source endpoint and search for use of the same account on other systems.
4. Check the accessed share, file activity and permissions, preserving relevant logs and evidence.
5. Restrict SMB access to the systems and users that require it.

## Cleanup

After collecting the evidence, I:

- Removed the custom SMB share and its test folder from the Windows client.
- Deleted the temporary domain account.
- Removed the test file from Kali.
- Kept the Windows Security and Wazuh event records for documentation.
- Verified that the relevant auditing settings remained set to **Success and Failure**.

## Conclusion

This exercise helped me investigate domain authentication and SMB access across multiple systems. By correlating Events 4625, 4624, 4776, 5140 and 5145, I reconstructed the failed and successful authentication attempts and confirmed the subsequent file transfer.

It also showed why SIEM alerts need to be validated against the underlying event details: an alert's description or MITRE mapping is a lead for investigation, not proof that every technique named in the alert occurred.
