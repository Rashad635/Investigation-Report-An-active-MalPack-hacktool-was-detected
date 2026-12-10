# Investigation-Report-An-active-MalPack-hacktool-was-detected

## Incident Investigation Report
**Date: December 08, 2026**
#
## Incident Information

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

## 1. Executive Summary

The investigation identified suspicious root-level activity on the Linux server MTS-Web on 5 December 2026, following a successful SSH connection at 00:23:41 UTC. SSH allows remote access to a computer. The source IP address of the connection could not be established.

At 00:23:43 UTC, the root account executed /tmp/wpcheck, a temporary script that collected system information, inspected network connections, removed file protection settings, and cleared temporary files. These changes could allow protected system files and scheduled-task settings to be modified.

At 00:23:44 UTC, the script downloaded /tmp/httpd from 74[.]207[.]235[.]70 and executed it. VirusTotal associated the file with Perfctl, a Linux malware family linked to cryptomining and proxy-jacking.

Between 00:23:51 and 00:23:57 UTC, the activity involved copying executables, loading custom libraries through LD_PRELOAD (which controls libraries loaded by programs), and placing a suspicious executable named python3 in /tmp/.perf.c. This executable was used to launch the Azure Monitor Agent's metrics collection script. The process also created /lib/libfsnldev.so, scheduled /root/.config/cron/perfcc to run hourly, and configured /bin/perfcc to run when the root user logs in.

Between 00:24:44 and 00:24:46 UTC, the suspicious process attempted connections to four external IP addresses,  188[.]214[.]132[.]18, 192[.]42[.]116[.]151, 141[.]227[.]149[.]119, and 192[.]42[.]116[.]145. Successful connections were not confirmed.

At approximately 00:25:52 UTC, the activity created and launched /tmp/javavm64 in the background, allowing it to continue running independently of the terminal session. At 00:25:58 UTC, Microsoft Defender Antivirus detected and quarantined the file. Temporary files were deleted at 00:28:43 UTC, followed by runtime directory cleanup at 00:28:54 UTC, which appeared consistent with normal session cleanup.

The original SSH source, full extent of the activity, and continued unauthorized access remain unknown. MTS-Web should be treated as a suspected compromised server pending further investigation and remediation.

## 2. Scope of Investigation

**Time Frame:**

- Start Time: 2026-12-05 00:23:41 UTC

- End Time: 2026-12-05 00:28:54 UTC

**Affected Assets:**

**Hostname:**
- MTS-Web

**User Account:**
- root

## 3. Investigation Objectives

The investigation aimed to establish:

- The initial remote access observed on MTS-Web.
- The user account involved in the suspicious activity.
- The purpose and actions performed by /tmp/wpcheck.
- The changes made to system file protection settings and cron-related files.
- The source and execution of the downloaded /tmp/httpd file.
- The process discovery and termination activities.
- The use and purpose of custom shared libraries through LD_PRELOAD.
- The creation, execution, and detection of javavm64.
- The use of a suspicious executable named python3 in /tmp/.perf.c.
- The changes made to the root user's crontab and login profile.
- The attempted outbound connections and associated external IP addresses.
- The threat intelligence findings for identified files and IP addresses.
- The effectiveness of Microsoft Defender Antivirus in detecting and quarantining suspicious files.
- Any persistence mechanisms, continued access, or further impact on the server.

## 4. The 5 Ws and How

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

## 5. Incident Timeline

**2026-12-05 00:23:41 UTC**

A successful remote SSH connection was recorded on MTS-Web under the root account. The source IP address of the connection was not established from the supplied evidence. 

**2026-12-05 00:23:41 to 00:23:42 UTC**

The system collected basic information about the Linux server. This activity is consistent with initial system discovery following remote access.

**2026-12-05 00:23:43 UTC**

The root account executed a temporary script named wpcheck from the /tmp directory. The script checked system information, inspected network connections, managed temporary files, and modified file protection settings on /tmp, /var/spool/cron/, /etc/crontab, and /etc/ld.so.preload. It also cleared the contents of /tmp/.perf.c and downloaded a file from 74.207.235.70, saving it as /tmp/httpd.
The script received the IP address 165[.]227[.]37[.]172 through the environment variable VEI. However, the available evidence does not establish the creation time of wpcheck or confirm that this IP address was the source of the SSH connection.

**2026-12-05 00:23:44 UTC**

The downloaded file /tmp/httpd was made executable and run. It collected system clock-tick frequency and memory page size information, then searched for running processes whose executable paths contained /.perf.c/ and to forcibly terminate them, excluding its own process.

**2026-12-05 00:23:51 UTC**

The httpd file was copied to /tmp/tmp.7ZmpJTp2Bm and made executable. The process then launched multipathd using the custom library libwxfhrvyu.so. A separate command loaded another custom library, libwxkwdtpg.so, while running multipathd --help for up to 10 seconds. Its output was saved to /tmp/lwtr, and the library was then deleted. The exact purpose of both libraries remains unknown.

**2026-12-05 00:23:52 UTC**

The temporary files lwtr and tmp.7ZmpJTp2Bm were recorded as deleted.

***2026-12-05 00:23:54 UTC**

The running httpd executable was copied to /tmp/.perf.c/ and renamed python3. The httpd process then changed the executable search path and launched the Microsoft Azure Monitor Agent's Python script in the background. Since /tmp/.perf.c was placed before the standard system directories, the command ran the copied file instead of the legitimate Python interpreter. The httpd process was recorded as deleted.

**2026-12-05 00:23:57 UTC**

The suspicious process /tmp/.perf.c/python3, made several changes to the server. It created an executable copy in a system folder, scheduled a suspicious program to run automatically every hour, and configured another program to run whenever the administrator logs in. It also changed file timestamps, making the affected files appear to have been last accessed or modified at a different time.

**2026-12-05 00:24:44 UTC to 2026-12-05 00:24:46 UTC**

The process /tmp/.perf.c/python3, associated with the Azure Monitor Agent command attempted to connect to four external IP addresses:
188[.]214[.]132[.]18
192[.]42[.]116[.]151
141[.]227[.]149[.]119
192[.]42[.]116[.]145

Successful connections were not confirmed.

**2026-12-05 00:25:52 UTC**

The multipathd process used /tmp/tmp.7ZmpJTp2Bm to create a file named javavm64 under the tmp directory, granted it read, write, and execute permissions, and then ran it.

The file javavm64 was launched in the background using nohup, allowing it to continue running independently while its output and error messages were suppressed. It then collected system clock-tick frequency and memory page size information. Finally, it searched for processes running from /.perf.c/ and to forcibly stop them, excluding its own process.

**2026-12-05 00:25:58 UTC**

Microsoft Defender Antivirus detected and quarantined the suspicious javavm64 file.

**2026-12-05 00:28:43 UTC**

Files matching .install.pid* were deleted from the /tmp directory.

This activity may have removed temporary installation-related files or other traces associated with the earlier script execution.

**2026-12-05 00:28:54 UTC**

Last observed related activities shows were root stopped and cleaned up the temporary runtime directory associated with user ID 1000.

This is consistent with normal user-session cleanup. The supplied evidence does not establish that this event was directly related to the suspicious root-level activity.

## 6. Findings 

The investigation identified evidence consistent with:

- Successful remote SSH access to the server.
- Execution of a temporary script with root privileges.
- Collection of Linux system information.
- Removal of file protection attributes from system files and cron-related configuration files.
- Removal of the immutable protection attribute from /etc/ld.so.preload.
- Inspection of active network connections.
- Download and execution of a suspicious external program.
- Searching for and terminating running processes.
- Copying and renaming executable files, including placement of a copy in /lib/libfsnldev.so.
- Use of custom shared libraries through LD_PRELOAD.
- Modification of the system's executable search path to prioritize suspicious files in /tmp/.perf.c.
- Background execution of suspicious processes.
- Modification of the root user's crontab to schedule /root/.config/cron/perfcc for hourly execution.
- Modification of /root/.profile to launch /bin/perfcc when the root user logs in.
- Changes to file timestamps, potentially making it harder to establish when certain files were modified.
- Attempted communication with external IP addresses.
- Detection and quarantine of javavm64 by Microsoft Defender Antivirus.

## 7. Threat Intelligence Findings

The identified IP addresses and executable hash were reviewed using VirusTotal to assess their reputation and obtain multi-engine detection results.

The detection ratios represent the results available at the time of analysis. They should be considered supporting threat-intelligence evidence and evaluated alongside the observed endpoint behavior.

**I. httpd**

VirusTotal reported that 10 of 33 security vendors flagged the file as malicious.

The file is related to ‘Perfctl’, which is a stealthy Linux malware family that hijacks server resources for cryptomining (such as Monero via XMRig) and proxy-jacking while using rootkits and process masquerading to stay hidden

The endpoint evidence shows that the file was executed, relaunched in the background, and subsequently detected and quarantined by Microsoft Defender Antivirus.

**Assessment:**

The VirusTotal result provides supporting evidence that the specific file is potentially malicious. Its execution behavior, use of a misleading filename, background execution, and subsequent Defender quarantine make it a high-priority artifact for investigation.

**II. 74.207.235.70**

VirusTotal reported that 4 of 92 security vendors flagged this IP address as malicious.

AbuseIPDB showed that the IP had a 0% abuse confidence score and two historical reports. The IP belongs to Linode, a data centre hosting provider, and is located in Atlanta, United States. 

Endpoint telemetry confirms that the address was used as the source of the HTTP download that created /tmp/httpd.

**Assessment:**

Its significance comes from its confirmed role in delivering the executable that was subsequently run on MTS-Web.

**III. 188.214.132.18**

VirusTotal reported that 1 of 92 security vendors flagged this IP address as malicious.

AbuseIPDB reported a 3% abuse confidence score for the IP address, with seven historical reports from five reporters. The IP belongs to UAB Cherry Servers, a hosting provider in Siauliai, Lithuania. This reputation information alone does not confirm malicious activity.

The address was among those targeted by the recorded outbound connection attempts.

**Assessment:**

The low detection count provides limited reputation evidence. The address remains relevant because it was included in the attempted outbound communication associated with the suspicious process.

**IV. 141.227.149.119**

VirusTotal reported that 3 of 92 security vendors flagged this IP address as malicious.

AbuseIPDB reported a 14% abuse confidence score for the IP address, with three historical reports from two reporters. The IP is associated with OVH hosting services in Zurich, Switzerland. This reputation information does not independently confirm malicious activity.

The address was among those targeted by the recorded outbound connection attempts.

**Assessment:**

The VirusTotal result provides limited evidence of potential maliciousness. Its relevance to this incident is based on the recorded outbound connection attempt. A successful connection has not been confirmed.

**V. 192.42.116.151**

VirusTotal reported that 2 of 92 security vendors flagged this IP address as malicious.

AbuseIPDB reported an 11% abuse confidence score for this IP address, with six historical reports from three reporters. The IP is associated with SURF B.V., a hosting provider in the Netherlands. This reputation information alone does not confirm malicious activity during the incident.

The address was among those targeted by the recorded outbound connection attempts.

**Assessment:**

The low vendor detection count does not independently establish malicious activity. The address remains relevant because it appeared in the attempted outbound communication list.

**VI. 192.42.116.145**

VirusTotal reported that 14 of 92 security vendors flagged this IP address as malicious.

AbuseIPDB reported a 100% abuse confidence score for this IP address, with 2,179 reports from 595 reporters. The IP is associated with SURF B.V. in Amsterdam, Netherlands, and is classified as a Tor exit node. This indicates a strong history of abuse reports, although it does not confirm malicious activity during this incident.

The address was among those targeted by the recorded outbound connection attempts.

**Assessment:**

The VirusTotal result and the AbuseIPDB reputation provide stronger threat-intelligence indicators than those available for the other listed addresses. However, the supplied evidence does not confirm a successful connection or establish the purpose of the attempted communication.



**VII. 165.227.37.172**

VirusTotal reported 0 out of 92 detections for this IP address. No AbuseIPDB reputation information was provided. The address was supplied to the wpcheck script through the VEI environment variable, but its exact purpose remains unknown.

The IP address was supplied to /tmp/wpcheck through the environment variable VEI.

**Assessment:**

The absence of VirusTotal detections does not establish that the address is benign. The supplied endpoint evidence only confirms that it was passed as an input to the script. It does not confirm that it was the SSH source address or a successful network destination.

Overall, the threat-intelligence findings show that the identified IP addresses have varying levels of historical abuse reporting. The strongest reputation indicator is 192.42.116.145, which has a 100% AbuseIPDB confidence score and 14 of 92 VirusTotal detections.

The strongest endpoint evidence relates to 74.207.235.70, which was confirmed as the source of the downloaded /tmp/httpd file, which was flagged by 10 of 33 VirusTotal vendors and quarantined by Defender Antivirus.

## 8. MITRE ATT&CK Mapping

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

## 9. Response Actions Taken

The investigation reviewed Process Creation, Network, File Creation, Logon, and Device Events to understand the activity on MTS-Web. The identified IOCs were also searched across the entire network to check for signs of related activity on other devices. The investigation period was extended to cover one month before the incident through the current date to determine whether the activity had occurred earlier or continued after the initial detection.

## 10. Recommendations

- Restrict remote SSH access: Review the successful SSH connection and identify its original source IP address. Restrict SSH access to approved management addresses and disable direct root login where operationally possible.
- Reset privileged credentials: Rotate the root account password and any credentials that may have been exposed. Review SSH keys and remove unauthorized keys.
- Investigate the suspicious file wpcheck.
- Review system library configuration: Inspect /etc/ld.so.preload for unauthorized entries and verify its contents against a trusted baseline. Restore appropriate file protection settings after confirming the correct configuration.
- Review scheduled-task configuration: Inspect /etc/crontab and /var/spool/cron/ for unauthorized changes, unfamiliar entries, and unexpected scheduled execution.
- Investigate network activity: Review firewall, DNS, proxy, and network connection logs for communication with the identified IP addresses.
- Review the Azure Monitor Agent: Verify the integrity of the installed Azure Monitor Agent files and confirm that its Python execution path and related components have not been modified.
- Check for persistence: Inspect systemd services, timers, cron jobs, SSH authorized keys, startup scripts, and other Linux startup locations for unauthorized entries.
- Conduct a full security assessment: Perform a comprehensive review of the server for additional suspicious files, unauthorized accounts, unexpected services, and modifications to system configuration.
- Consider server rebuilding: If system integrity cannot be established, consider rebuilding MTS-Web from a trusted image and restoring only verified data and configurations.
- Improve monitoring: Create detections for suspicious execution from /tmp, unexpected LD_PRELOAD use, executable files masquerading as system utilities, changes to /etc/ld.so.preload, and unusual root-level SSH activity.

## 11. Conclusion

The investigation identified suspicious activity with root-level privileges on MTS-Web following a successful SSH connection on 5 December 2026. The activity involved running suspicious programs, changing system settings, using custom libraries, and replacing the expected Python executable with a suspicious file when launching the Azure Monitor Agent's metrics collection script. Changes to the root user's scheduled tasks and login profile also indicated attempts to maintain automatic execution.

The suspicious activity attempted to communicate with four external IP addresses, although successful connections were not confirmed. Microsoft Defender Antivirus detected and quarantined javavm64.

The source of the SSH connection, the full extent of the compromise, and whether unauthorized access remains active have not been established. MTS-Web should therefore be treated as a suspected compromised server until further investigation and remediation are completed.

## Appendix A: Indicators of Compromise (IOCs)

**Directories and Files**

- /tmp/wpcheck
- /tmp/httpd
- /tmp/javavm64
- /tmp/.perf.c/
- /tmp/.perf.c/python3
- /tmp/tmp.7ZmpJTp2Bm
- /usr/lib/libfsnldev.so
- /tmp/libwxfhrvyu.so
- /tmp/libwxkwdtpg.so
- /tmp/lwtr
- /tmp/.install.pid*
- /etc/ld.so.preload
- /var/spool/cron/
- /etc/crontab
- /root/.config/cron/perfcc
- /usr/bin/perfcc
- /etc/cron.hourly/perfclean
- /etc/cron.daily/perfclean

**IP Addresses**

- 74.207.235.70
- 165.227.37.172
- 188.214.132.18
- 192.42.116.151
- 141.227.149.119
- 192.42.116.145

**Hashes**

- Dcf8083121c9a15ea4f0f724d3f6d968ea8de7644021afa4bc07d22bc838c438

## Appendix B: Technical Evidence & Screenshots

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
**2. Processes Created by httpd**
<img width="1845" height="837" alt="Process created by httpd" src="https://github.com/user-attachments/assets/67410005-53f1-4fe7-a373-a91d1ab77bcd" />
<img width="1847" height="576" alt="Process created by httpd2" src="https://github.com/user-attachments/assets/6c28541a-92b7-4144-8848-7d13b8c16d97" />

KQL
```
DeviceProcessEvents
| where Timestamp between (datetime(2026-12-05 00:00:00) .. datetime(2026-12-06 23:59:59))
| where DeviceName == "mts-web"
| where InitiatingProcessAccountName == "root"
| search "httpd"
| project Timestamp, FileName, SHA256, FolderPath, InitiatingProcessFolderPath, InitiatingProcessAccountName, ProcessCommandLine, InitiatingProcessCommandLine
| sort by Timestamp asc
```
**3. Processes Created by paython3**
<img width="1847" height="836" alt="Process created by python3" src="https://github.com/user-attachments/assets/f00aecf0-4ed5-422a-b5bb-17e8307a3429" />
<img width="1822" height="696" alt="Process created by python3" src="https://github.com/user-attachments/assets/774401fc-48e5-4228-a95e-b87e1ce1db3d" />

KQL
```
DeviceProcessEvents
| where Timestamp between (datetime(2026-12-05 00:00:00) .. datetime(2026-12-06 23:59:59))
| where DeviceName == "mts-web"
| where InitiatingProcessAccountName == "root"
| search "python3"
| project Timestamp, FileName, SHA256, FolderPath, InitiatingProcessFolderPath, InitiatingProcessAccountName, ProcessCommandLine, InitiatingProcessCommandLine
| sort by Timestamp asc
```
**4. Processes created by javavm64**
<img width="1846" height="857" alt="Process created by javavm64" src="https://github.com/user-attachments/assets/54d087e2-8e0f-43b5-99b5-6f1f773d1c0c" />
<img width="1840" height="162" alt="Process created by javavm64" src="https://github.com/user-attachments/assets/fa95512e-20c2-44ad-b810-73323b6798de" />

KQL
```
DeviceProcessEvents
| where Timestamp between (datetime(2026-12-05 00:00:00) .. datetime(2026-12-06 23:59:59))
| where DeviceName == "mts-web"
| where InitiatingProcessAccountName == "root"
| search "javavm64"
| project Timestamp, FileName, SHA256, FolderPath, InitiatingProcessFolderPath, InitiatingProcessAccountName, ProcessCommandLine, InitiatingProcessCommandLine
| sort by Timestamp asc
```
**5. Files Created**
<img width="1851" height="816" alt="Files Created" src="https://github.com/user-attachments/assets/6c2d0f56-9fc8-4de2-bf52-ff7c902b1112" />
<img width="1846" height="495" alt="Files Created2" src="https://github.com/user-attachments/assets/2ab89312-0478-481d-bd8c-c74534708390" />

KQL
```
DeviceFileEvents
| where Timestamp between (datetime(2026-12-05 00:00:00) .. datetime(2026-12-05 23:59:59))
| where DeviceName == "mts-web"
| where ActionType == "FileCreated"
| project Timestamp, DeviceName, ActionType, FileName, FolderPath, InitiatingProcessFolderPath, InitiatingProcessAccountName, InitiatingProcessCommandLine, InitiatingProcessParentFileName
| sort by Timestamp asc
```
**6. Files deleted**
<img width="1850" height="442" alt="Deleted files" src="https://github.com/user-attachments/assets/e360b7c3-4d1c-49d9-a317-056591fab2a3" />

KQL
```
DeviceFileEvents
| where Timestamp between (datetime(2026-12-05 00:00:00) .. datetime(2026-12-05 23:59:59))
| where DeviceName == "mts-web"
| where ActionType == "FileDeleted"
| project Timestamp, DeviceName, ActionType, FileName, FolderPath, InitiatingProcessFolderPath, InitiatingProcessAccountName, InitiatingProcessCommandLine, InitiatingProcessParentFileName
| sort by Timestamp asc
```
**7. Network Connections Initiated by python3**
<img width="1846" height="442" alt="python3 network connections" src="https://github.com/user-attachments/assets/8de4f8dc-e2e0-46d8-bab6-64d8995619e1" />

KQL
```
DeviceNetworkEvents
| where Timestamp between (datetime(2026-12-05 00:00:00) .. datetime(2026-12-05 23:59:59))
| where DeviceName == "mts-web"
| where InitiatingProcessFileName == "python3"
| project Timestamp, InitiatingProcessFileName, ActionType, RemoteIP, RemotePort, Protocol, RemoteIPType, InitiatingProcessFolderPath
| sort by Timestamp asc
```
## Appendix C: Threat Intelligence Findings Screenshots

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



































