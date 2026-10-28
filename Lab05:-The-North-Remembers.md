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

> In my Sysmon config, I will be enabling Event ID 17 and 18 for named pipes.

First, I ran the following command to enable logging for named pipes and process creation:

<img width="870" height="253" alt="image" src="https://github.com/user-attachments/assets/be9006ae-0567-469c-9a1b-d0336bdc2596" />

I then opened up a new application. I verified logging was active through finding a Process Creation event:

<img width="839" height="604" alt="image" src="https://github.com/user-attachments/assets/414acfb8-63f1-43c9-9439-ad45d7751fc2" />

### Simulating Named Pipe Remote Execution

I used my Sliver C2 to upload `NamedPipe.exe` from the simulation tools for this lab to my DC01. After this, I started `NamedPipes.exe` on DC01:

<img width="878" height="359" alt="image" src="https://github.com/user-attachments/assets/0859924a-c527-457d-b7d9-46043c30b32f" />

This named pipe will now wait for connections. Now, it's time to send data via Named Pipe to simulate attacker command execution! On my victim system (DC01), I used the NamedPipesClient.exe and executed it on my Win11 VM:

<img width="1614" height="487" alt="image" src="https://github.com/user-attachments/assets/20492bf6-83f4-4d4e-be56-daac6c142577" />

From the server, I ran the following command to simulate an attacker executing commands via a **malicious named pipe**:

<img width="963" height="173" alt="image" src="https://github.com/user-attachments/assets/c40666ff-b0bf-4612-8830-8783a39491ae" />

### Detecting Named Pipe Execution

Key Event IDs for named pipe activity using Windows Security Event Logs would be to check the Process creation details (**Event ID 4688** - Process Creation)

I used PowerShell to identify suspicious processes:

<img width="947" height="508" alt="image" src="https://github.com/user-attachments/assets/55465a38-1441-42a7-911c-602ee0adc5e0" />

I was able to find the process creation event that was completed through the NamedPipeClient. I am able to see this event, as a cmd.exe process was created through the ran command on the attacker. I am able to see the process command line parameters, which show the exact command that was run due to the attacker.

On my Win11 VM (victim), I checked the created pipes from `pipelist.exe` via **SysInternals**. 

<img width="651" height="78" alt="image" src="https://github.com/user-attachments/assets/5a595146-4183-45c5-8e5b-e80949168d1a" />

### Detecting Named Pipes with Sysmon

Sysmon will log detailed information on named pipe creation and access, specifically through **Event ID 17** (Named Pipe Created) and **Event ID 18** (Named Pipe Connected). I queried Sysmon logs for named pipes:

<img width="1708" height="549" alt="image" src="https://github.com/user-attachments/assets/d555443d-7a16-4100-b46c-e336af94b743" />

In conclusion, named pipes are **critical** for legitimate and malicious IPC. As well as this, attackers will exploit named pipes for **stealthy command execution and lateral movement**. For detection and hunting, **Windows Event Logs, Sysmon, and Powershell** are essential!

## Detecting PsExec

### What is PsExec?

PsExec is a lightweight tool from Sysinternals Suite that allows administrators to run commands on remote systems. It is commonly used for remote command execution, deploying software, and troubleshooting systems. However, **threat actors** also use PsExec for **lateral movement** within networks.

PsExec is a security concern for a few reasons. It provides remote command execution without needing additional software. As well as this, attackers are able to abuse it to move laterally after compromising an initial system. Lastly, it leaves forensics artifacts that defenders can analyze.

### Lab Requirements

For this lab, I will be utilizing two Windows VMs, an Attacker and a Target. I am going to use DC01 as the attacker and my Win11 VM as the target, as I did last section. 

### Using PsExec for Remote Command Execution

I attempted multiple times to run the necessary commands to use PsExec for Remote Command Execution. However, I was met with `access is denied` errors repeatedly, despite troubleshooting steps. A lot of students ran into issues with this, and I attempted similar techniques they did to get my command working. I tried authenticating to the remote machine's IPC share:

<img width="705" height="137" alt="image" src="https://github.com/user-attachments/assets/b698868c-04fa-41fc-9d2c-4d1186cba977" />

While it did authenticate successfully, I was not able to run psexec still:

<img width="679" height="419" alt="image" src="https://github.com/user-attachments/assets/91dcd262-47d7-4056-81fa-f11bc3c67992" />

As seen above, I also tried several flags, such as the `-s` flag, which logs in as SYSTEM. I also tried to accept the EULA to bypass any odd authentication issues. Unfortunately after trying to run the command against Win11, DC02, and DC03, I was unable to successfully complete this portion.

Despite not being able to successfully run the PsExec command, I looked around for any signs that the command was attempted. I was able to find a Sysmon log for PowerShell, but it does not point to my attempt being the PowerShell process:

<img width="939" height="629" alt="image" src="https://github.com/user-attachments/assets/dd54812a-aa10-4161-865a-05e8f5a84d7c" />

In conclusion, PsExec is a very powerful tool, but it is commonly miused by attackers. Detecting PsExec activity requires monitoring Event Logs and Sysmon. Hardening strategies can prevent unauthorized PsExec execution.

## Reflection

I learned a lot from this lab about Named Pipes. Being able to execute a named pipe so easily with the client and host put into perspective how easy it would be for an adversary to take advantage of such a technique using one simple command execution. The first half of the lab, the section focused on Named Pipes, went very well for me and the only problem I ran into was authentication issues with my user accounts. However, the problem was solved when I switched to my named Administrator user, ltho. The second half of the lab, however, is where I ran into many problems and I was unable to complete the second half. I communicated with the professor heavily through my troubleshooting process in class, and working through solutions from them and classmates did not prove to be successful in the end. I believe the errors I was receiving may be due to the structure of the DC servers and the instability that DC02 has been facing across the classes.