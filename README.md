# Investigation Report: An active 'MalPack' hacktool was detected

## Alert Information

| **Field**          | **Details**                               |
|--------------------|-------------------------------------------|
| Alert Name         | An active 'MalPack' hacktool was detected |
| Alert ID           | dade5a4348-06f6-45bd-a0e6-0bef1430c547_1  |
| Severity           | Medium                                    |
| Status             | Escalated                                 |
| Analyst            | Mohammed Rashad Abdallah                  |
| Date               | 2026-12-05                                |
| Affected Device    | MTS-Web                                   |
| Affected Account   | MTS-Web\root                              |
| Investigation Date | 2026-12-08                                |

## Findings 

**Time Frame:**
- Start Time: 2026-12-05 00:23:41 UTC
- End Time: 2026-12-05 00:28:54 UTC

**Affected Assets:**

**Hostname:**
- MTS-Web

**User Account:**
- root

## Indicators of Compromise (IOCs)

**Directories and Files**
- /tmp/wpcheck
- /tmp/httpd
- /tmp/javavm64
- /tmp/.perf.c/
- /tmp/.perf.c/python3
- /tmp/.perf.c/perfctl
- /tmp/tmp.7ZmpJTp2Bm
- /usr/lib/libfsnldev.so
- /tmp/libwxfhrvyu.so
- /tmp/libwxkwdtpg.so
- /usr/lib/libgcwrap.so
- /usr/bin/.local/bin/htop
- /usr/bin/.local/bin/crontab
- /tmp/lwtr
- /tmp/lgctr
- /tmp/lgctr2
- /tmp/wttwe2
- /tmp/.install.pid
- /etc/ld.so.preload
- /var/spool/cron/
- /root/.config/cron/perfcc
- /usr/bin/perfcc
- /etc/cron.hourly/perfclean
- /etc/cron.daily/perfclean
- /etc/crontab

**IP Addresses**
- 74[.]207[.]235[.]70
- 165[.]227[.]37[.]172
- 188[.]214[.]132[.]18
- 192[.]42[.]116[.]151
- 141[.]227[.]149[.]119
- 192[.]42[.]116[.]145

**Hashes**
- 4eda8c243c1c359890c7f814d2d9fcfa2812fa1f
- 61f5e3e6e8dec0a03f61dc39c5549a237f709296
- 000e9c4b97a131e8bff0feb82e577ff09756a85a
- 6dff8a300095eb8cbe3eb36b564f87ca23343618
- cbab50bea29b5677e8b6c3d67b0661c3ad930447

## Investigation

On 5 December 2026, an unknown source gained root-level SSH access to the Linux server MTS-Web and executed suspicious scripts. The activity involved downloading and running a file linked to the Perfctl (a Linux malware family known for crypto mining and proxy jacking), modifying system settings, and creating scheduled tasks to maintain persistence. The process also attempted to contact external IP addresses, although successful connections were not confirmed. Microsoft Defender Antivirus detected and quarantined a related file, javavm64.

The SSH source, full extent of the compromise, and effectiveness of persistence mechanisms remain unresolved. The server should be treated as potentially compromised pending further investigation.

## The 5 Ws and How

**WHO**

The investigation identified activity associated with the root account on MTS-Web.

- A successful SSH remote connection was recorded on 2026-12-05 00:23:41 UTC. Subsequent commands and suspicious file execution were associated with the root account.

- The original remote source IP address and the identity of the person or system responsible for the connection have not been established.

- The IP address 165[.]227[.]37[.]172 was supplied to /tmp/wpcheck through the environment variable VEI. This does not establish that it was the SSH source address.

**WHERE**

The activity was observed on:

- MTS-Web

The downloaded file was obtained from:

- 74.207.235.70

**HOW**

The activity began with remote SSH access and the execution of a temporary script with root privileges. The process downloaded and ran suspicious files, copied and renamed executables, used custom shared libraries, and changed the system's executable search path. It also used a suspicious Python executable to launch the Microsoft Azure Monitor Agent's metrics collection script. Further activity included running programs in the background, terminating selected processes, modifying startup settings, and attempting to communicate with external IP addresses.

**WHAT**

The investigation identified successful SSH access, execution of suspicious scripts and programs, collection of system information, changes to system file protections, and attempts to establish persistence through cron and the root user's login profile. It also identified suspicious executable activity involving /tmp/.perf.c/python3, the use of custom shared libraries, and attempted external network connections. Microsoft Defender Antivirus detected and quarantined javavm64, while other temporary files were created, modified, and deleted.

**WHEN**

- Start Time: 2026-12-05 00:23:41 UTC
- End Time: 2026-12-05 00:28:54 UTC

**WHY**

The exact objective remains unknown. However, the activity suggests an attempt to execute unauthorized code, manipulate system processes, and communicate with external infrastructure. 

## MITRE ATT&CK Mapping

| Tactic              | Technique                                                             | Evidence                                                                                                                |
|---------------------|-----------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| Initial Access      | T1021.004 - Remote Services: SSH                                      | Successful remote SSH connection recorded on MTS-Web. The source IP and authorization status have not been established. |
| Execution           | T1059.004 - Unix Shell                                                | Execution of /tmp/wpcheck and subsequent shell commands.                                                                |
| Command and Control | T1105 - Ingress Tool Transfer                                         | curl downloaded a file from 74[.]207[.]235[.]70 and saved it as /tmp/httpd.                                             |
| Discovery           | T1082 - System Information Discovery                                  | uname -m, getconf CLK_TCK, and getconf PAGESIZE retrieved system information.                                           |
| Discovery           | T1049 - System Network Connections Discovery                          | The script read /proc/net/tcp to inspect TCP connection information.                                                   |
| Defense Evasion     | T1036 - Masquerading                                                  | A copy of the suspicious executable was placed in /tmp/.perf.c/ and named python3.                                      |
| Defense Evasion     | T1574.006 - Dynamic Linker Hijacking                                  | Custom shared libraries were supplied through LD_PRELOAD when launching multipathd.                                     |
| Defense Evasion     | T1222.002 - Linux and Mac File and Directory Permissions Modification | File protection attributes were changed on /tmp, cron-related locations, and /etc/ld.so.preload.                        |
| Defense Evasion     | T1036 - Masquerading                                                  | Copied an executable to /lib/libfsnldev.so, using a filename resembling a shared library.                               |
| Defense Evasion     | T1070.006 - Timestomp                                                  | Changed file timestamps on /bin/perfcc and /root/.profile to match /bin/sh.                                             |
| Persistence         | T1053.003 - Cron                                                      | Scheduled /root/.config/cron/perfcc to run automatically every hour.                                                    |
| Persistence         | T1546.004 - Unix Shell Configuration Modification                     | Modified /root/.profile to execute /bin/perfcc when the root user logs in.                                              |
| Defense Evasion     | T1070.004 - File Deletion                                              | Temporary files and files matching .install.pid* were deleted.                                                         |
| Execution           | T1059.004 - Unix Shell                                                | Shell commands launched background processes and modified executable search paths.                                      |

## Recommendations

- Restrict remote SSH access: Review the successful SSH connection and identify its original source IP address. Restrict SSH access to approved management addresses and disable direct root login where operationally possible.
- Reset privileged credentials: Rotate the root account password and any credentials that may have been exposed. Review SSH keys and remove unauthorized keys.
- Investigate the suspicious wpcheck file. Available telemetry did not establish its source or creation timestamp.
- Review system library configuration: Inspect /etc/ld.so.preload for unauthorized entries and verify its contents against a trusted baseline. Restore appropriate file protection settings after confirming the correct configuration.
- Investigate network activity by reviewing firewall, DNS, and proxy logs to identify domains associated with the identified IP addresses. Available network telemetry confirmed the connection status of these IP addresses. And also assess whether the IP addresses and domains require blocking.
- Review the Azure Monitor Agent: Verify the integrity of the installed Azure Monitor Agent files and confirm that its Python execution path and related components have not been modified.
- Remove unauthorized files created during the suspicious activity.
- Check for persistence mechanisms: Inspect systemd services, timers, cron configurations (/etc/crontab and /var/spool/cron/), SSH authorized keys, startup scripts, and other Linux startup locations for unauthorized changes or entries. This is necessary because two persistence mechanisms were identified during the investigation, and direct server inspection may reveal additional entries or related activity that was not captured or forwarded.
- Conduct a full security assessment: Perform a comprehensive review of the server for additional suspicious files, unauthorized accounts, unexpected services, and modifications to system configuration.
- Consider server rebuilding: If system integrity cannot be established, consider rebuilding MTS-Web from a trusted image and restoring only verified data and configurations.
- Improve monitoring: Create detections for suspicious execution from /tmp, unexpected LD_PRELOAD use, executable files masquerading as system utilities, changes to /etc/ld.so.preload, and unusual root-level SSH activity.

## Conclusion

The investigation identified suspicious activity with root-level privileges on MTS-Web following a successful SSH connection on 5 December 2026. The activity involved running suspicious programs, changing system settings, using custom libraries, and replacing the expected Python executable with a suspicious file when launching the Azure Monitor Agent's metrics collection script. Changes to the root user's scheduled tasks and login profile also indicated attempts to maintain automatic execution.

The suspicious activity attempted to communicate with four external IP addresses, although successful connections were not confirmed. Microsoft Defender Antivirus detected and quarantined javavm64.

The source of the SSH connection, the full extent of the compromise, and whether unauthorized access remains active have not been established. MTS-Web should therefore be treated as a suspected compromised server until further investigation and remediation are completed.

## Appendix A: Technical Evidence & Screenshots

**1. Initial Access**
<img width="1852" height="230" alt="Initial Access" src="https://github.com/user-attachments/assets/1d3e4935-34ac-43ef-9003-d50bd65e45a8" />

KQL
```
DeviceProcessEvents
| where Timestamp between (datetime(2026-12-05 00:00:00) .. datetime(2026-12-05 23:59:59))
| where DeviceName == "mts-web"
| where InitiatingProcessAccountName == "root"
| where InitiatingProcessCommandLine contains "sshd"
| project Timestamp, DeviceName, InitiatingProcessAccountName, ProcessCommandLine, InitiatingProcessCommandLine
| sort by Timestamp asc
```

**2. Processes Created by wpcheck**
<img width="1847" height="707" alt="wpcheck" src="https://github.com/user-attachments/assets/44746852-ce43-4726-8be8-c2f3ebb4abff" />
<img width="1847" height="792" alt="wpcheck2" src="https://github.com/user-attachments/assets/ad2c71e4-c604-491d-815f-5f5cc77e18fe" />
<img width="1847" height="810" alt="wpcheck3" src="https://github.com/user-attachments/assets/3b9e9932-28b7-4329-8115-5692a97e7c2d" />
KQL
```
DeviceProcessEvents
| where Timestamp between (datetime(2026-12-05 00:00:00) .. datetime(2026-12-06 23:59:59))
| where DeviceName == "mts-web"
| where InitiatingProcessAccountName == "root"
| search "wpcheck"
| where isnotempty(ProcessCommandLine)
| project Timestamp, InitiatingProcessFileName, ProcessCommandLine, InitiatingProcessCommandLine
| sort by Timestamp asc
```

**3. Processes Created by httpd**
<img width="1850" height="749" alt="httpd" src="https://github.com/user-attachments/assets/4930fb75-e217-43f5-9d25-7103f0ea52bb" />
<img width="1865" height="796" alt="httpd2" src="https://github.com/user-attachments/assets/f2e57b73-8e6d-41ac-b28e-4b1be18083aa" />
KQL
```
DeviceProcessEvents
| where Timestamp between (datetime(2026-12-05 00:00:00) .. datetime(2026-12-06 23:59:59))
| where DeviceName == "mts-web"
| where InitiatingProcessAccountName == "root"
| search "httpd"
| where isnotempty(ProcessCommandLine)
| project Timestamp, InitiatingProcessFileName, ProcessCommandLine, InitiatingProcessCommandLine
| sort by Timestamp asc
```

**4. Processes created by python3**
<img width="1891" height="748" alt="python3" src="https://github.com/user-attachments/assets/c4bbc9b6-6d1b-43fb-8883-2a2160aac658" />
<img width="1890" height="768" alt="python3" src="https://github.com/user-attachments/assets/f6118675-0e72-4bb7-83c1-aea4e8c09ff4" />
<img width="1892" height="361" alt="python3" src="https://github.com/user-attachments/assets/c8386824-4c14-4f88-b6d7-20376ab44695" />
KQL
```
DeviceProcessEvents
| where Timestamp between (datetime(2026-12-05 00:00:00) .. datetime(2026-12-06 23:59:59))
| where DeviceName == "mts-web"
| where InitiatingProcessAccountName == "root"
| search "python3"
| where isnotempty(ProcessCommandLine)
| project Timestamp, InitiatingProcessFileName, ProcessCommandLine, InitiatingProcessCommandLine
| sort by Timestamp asc
```

**5. Processes created by javavm64**
<img width="1849" height="790" alt="javavm64" src="https://github.com/user-attachments/assets/9409b1f0-e5ae-448f-a467-a9343560815f" />
KQL
```
DeviceProcessEvents
| where Timestamp between (datetime(2026-12-05 00:00:00) .. datetime(2026-12-06 23:59:59))
| where DeviceName == "mts-web"
| where InitiatingProcessAccountName == "root"
| search "javavm64"
| where isnotempty(ProcessCommandLine)
| project Timestamp, InitiatingProcessFileName, ProcessCommandLine, InitiatingProcessCommandLine
| sort by Timestamp asc
```


**6. Files Created**
<img width="1850" height="755" alt="FilesCreated" src="https://github.com/user-attachments/assets/80fea4b8-c8d9-4785-a468-31e4a24d5216" />
<img width="1847" height="478" alt="FilesCreated2" src="https://github.com/user-attachments/assets/cfd749fd-042e-4d66-967e-d29354731304" />


KQL
```
DeviceFileEvents
| where Timestamp between (datetime(2026-12-05 00:00:00) .. datetime(2026-12-05 23:59:59))
| where DeviceName == "mts-web"
| where ActionType == "FileCreated"
| project Timestamp, FileName, FolderPath, InitiatingProcessCommandLine, InitiatingProcessAccountName, InitiatingProcessParentFileName
| sort by Timestamp asc
```

**7. Files deleted**
<img width="1842" height="350" alt="FilesDeleted" src="https://github.com/user-attachments/assets/cd990bbc-dca4-41d4-a8fd-2987da068b9f" />
KQL
```
DeviceFileEvents
| where Timestamp between (datetime(2026-12-05 00:00:00) .. datetime(2026-12-05 23:59:59))
| where DeviceName == "mts-web"
| where ActionType == "FileDeleted"
| project Timestamp, FileName, FolderPath, InitiatingProcessCommandLine, InitiatingProcessAccountName, InitiatingProcessParentFileName
| sort by Timestamp asc
```

**8. Network Connections**
<img width="1850" height="264" alt="NetworkConnections" src="https://github.com/user-attachments/assets/60ce344b-d75c-4db5-b771-f77eaa09716c" />
KQL
```
DeviceNetworkEvents
| where Timestamp between (datetime(2026-12-05 00:00:00) .. datetime(2026-12-05 23:00:00))
| where DeviceName == "mts-web"
| where RemoteIP != "127.0.0.1"
| where InitiatingProcessFileName in ( "python3", "curl" )
| project Timestamp, ActionType, RemoteIP, InitiatingProcessFolderPath, RemotePort, Protocol, RemoteIPType
| sort by Timestamp asc
```

## Appendix B: Threat Intelligence Findings Screenshots

**1. httpd**
<img width="1917" height="875" alt="httpd VT" src="https://github.com/user-attachments/assets/fbefe35b-4fe0-4ef6-a03f-0d837eac4df8" />

**2. 74.207.235.70**
<img width="1911" height="681" alt="74 207 235 70 VT" src="https://github.com/user-attachments/assets/f26e1a94-b203-4c21-a947-154b982d9912" />
<img width="1772" height="741" alt="74 207 235 70" src="https://github.com/user-attachments/assets/86badc29-7519-45fc-bf8a-ea5d44542e7b" />

**3. 188.214.132.18**
<img width="1912" height="632" alt="188 214 132 18 VT" src="https://github.com/user-attachments/assets/95526aa6-132e-4ced-82e1-2f533a777362" />
<img width="1777" height="762" alt="188 214 132 18" src="https://github.com/user-attachments/assets/90c56f6b-94ff-4b46-a842-f895b5d6c546" />

**4. 141.227.149.119**
<img width="1917" height="747" alt="141 227 149 119 VT" src="https://github.com/user-attachments/assets/dbafe81e-f204-4b98-b972-a3cd5c088fd4" />
<img width="1782" height="755" alt="141 227 149 119" src="https://github.com/user-attachments/assets/4cf7c96c-00ef-4427-a067-029d5820d933" />

**5. 192.42.116.151**
<img width="1917" height="640" alt="192 42 116 151 VTpng" src="https://github.com/user-attachments/assets/df6674d3-cae8-4740-938e-617af1e29a87" />
<img width="1777" height="712" alt="192 42 116 151" src="https://github.com/user-attachments/assets/6db7f2a2-7259-4513-98ef-9a27d876af16" />

**6. 192.42.116.145**
<img width="1916" height="872" alt="192 42 116 145 VT" src="https://github.com/user-attachments/assets/48a789d7-4f4d-40a7-9a10-819043a3738c" />
<img width="1776" height="725" alt="192 42 116 145" src="https://github.com/user-attachments/assets/81938f48-7586-4023-abed-41335dd0bf8d" />

**7. 165.227.37.172**
<img width="1917" height="872" alt="165 227 37 172" src="https://github.com/user-attachments/assets/b9a0ac44-faf0-4eff-b809-8a598641a6e6" />
<img width="1767" height="705" alt="165 227 37 172 AB" src="https://github.com/user-attachments/assets/de71abc0-2096-4261-a047-e58e79ed04a1" />



































