# Art of the Dragon!

> In this lab, I will learn to investigate and detect different code injection and remote file execution techniques used by threat actors to evade detection and maintain persistence on a compromised system. The lab consists of multiple tasks designed to provide hands-on experience in analyzing DLL Injection, Remote File Execution, and Remote PE Injection. These techniques are commonly used by adversaries to execute malicious code in the compromised system or within the address space of legitimate processes, making detection and mitigation more challenging.

#### Requirements

For this lab, I ensured that Ubuntu and Kali were working. As well as this, I checked my GOAD Windows VMs and that the Velociraptor Server was still properly installed on Ubuntu.

The tools I will be using are [Sliver C2](https://github.com/BishopFox/sliver/), [SysInternals](https://docs.microsoft.com/en-us/sysinternals/) [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon), Velociraptor, and [Process Hacker](https://processhacker.sourceforge.io/).

I downloaded the Simulation Tools from [here](https://pastebin.com/37dWXuXD) or [here](https://drive.google.com/file/d/1l_nyeW71s16AoJ-8VQxqdlTl1I4NEt0S/view?usp=sharing). Password: **infected**.

## Lab Setup and Getting Ready

This first part of the lab will focus on setting up the lab environment to simulate the real-world attack scenarios. I will be required to extract the provided files, configure a local HTTP server to serve the malicious payloads, and modify the Windows host file to resolve a simulated attacker's domain. This preparation ensures that all necessary components are in place for analyzing and investigating the various code injection techniques covered in the lab.

#### Extract Lab Files

On my Windows 11 VM, I extracted the provided tools to a working directory, leaving me with five files:

<img width="710" height="310" alt="image" src="https://github.com/user-attachments/assets/c9a8b31a-92ac-45c8-8149-0f4b114920c9" />

#### Setup HTTP Server on Kali

On Kali, I copied the files into a serving directory. I used `/home/kali/Public`. I made sure that `Dll1.dll` was also in this folder.

<img width="543" height="288" alt="image" src="https://github.com/user-attachments/assets/d8e34738-7e2f-42c4-adfd-51e5898c3be0" />

On Kali, I started a simple HTTP server:

`sudo systemctl start apache2 && sudo systemctl status apache2`

<img width="765" height="318" alt="image" src="https://github.com/user-attachments/assets/a4784233-c51b-489e-b87d-cc89a3fb69d0" />

#### Modify Windows Host File

To simulate an attacker's infrastructure, I modified the Windows `hosts` file. Opening notepad as an Administrator, I opened `C:\Windows\System32\drivers\etc\hosts` and added the following line at the end of the file (the IP address is the Kali IP address):

<img width="486" height="128" alt="image" src="https://github.com/user-attachments/assets/6d7a4517-2561-4caa-a3fa-162825acfda4" />

I saved and closed the file once the line has been added!

#### Confirm the Domain Address is Reachable

I opened a command prompt window and pinged the `remotesrv.lab` domain. I made sure the domain was reachable before proceeding:

<img width="535" height="209" alt="image" src="https://github.com/user-attachments/assets/97532be8-3de7-4f5b-bf8a-3584edaf4012" />

## DLL Injection Investigation

> A malicious script downloads a DLL from an attacker’s server and injects it into an unknown process. I need to determine **the location of the downloaded DLL, which process it was injected into, any interesting keywords found inside the injected DLL, and how to remove the injected DLL.**

#### Run the Attack Simulation

I downloaded and executed `RemoteDLLInjection.exe` on the victim machine.

--------------------------------

#### Find the Downloaded DLL Using Sysmon

Navigating to Event Viewer and to the Sysmon -> Operational Logs, I looked at the following events:

**Event ID 11 (FileCreate)**:

**Event ID 8 (CreateRemoteThread)**:

**Parent Processes and Related Sysmon Events**:

#### Identify the Injected Process

From a command prompt, I ran ListDLLs from SysInternals:

`listdlls64.exe > dlls.txt`

I then searched the output file (dlls.txt) for the DLL name:

`type dlls.txt | findstr /i "name.dll"`

> Note: the process that is injected into is

