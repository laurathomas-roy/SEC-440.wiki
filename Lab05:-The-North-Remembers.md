# The North Remembers

> In this lab, I will detect adversarial activities on Windows endpoints using Sysmon and Velociraptor. I will learn how attackers leverage PsExec for lateral movement, Named Pipes for covert communication, and various injection techniques to execute code stealthily. The lab will cover Windows Event Logs, and Sysmon logging,  to detect and analyze these threats effectively. By the end of the lab, I will have a structured approach to threat hunting, leveraging Sysmon for deep endpoint visibility and forensic analysis.

#### Requirements

For this lab, I ensured that my Kali and Ubuntu boxes are running. As well as this, I will need my GOAD Windows VMs, and my Velociraptor server installed on Ubuntu.

For tools, I will be using Sliver C2, Sysinternals Sysmon, Velociraptor, and Process Hacker. I used [these simulation tools](https://drive.google.com/file/d/142UU2R-Z5YYplYAvI6SAOVBcp8I7kryO/view?usp=sharing).

## Detecting Named Pipes

### Introduction to Named Pipes in Windows

Before beginning, I needed to understand a bit better what named pipes actually are. Named pipes are an inter-process communication (IPC) mechanism in Windows that allow data exchange between local and remote processes. Some legitimate uses of named pipes include:

- Windows RPC (Remote Procedure Call) communications.
- Client-server applications exchanging data securely.
- Communication between system processes (e.g., lsass.exe, svchost.exe).

However, adversaries exploit named pipes for covert command execution and stealthy lateral movement using tools like:

- Cobalt Strike
- Meterpreter
- Impacket's SMBExec and PsExec
- Sliver C2

Named Pipes are a security concerns for several reasons:

- Attackers use named pipes to execute commands remotely without dropping files to disk.
- They facilitate "fileless" attacks that evade traditional antivirus solutions.
- Named pipes help attackers blend in with legitimate Windows system processes.

### Setting Up the Lab

