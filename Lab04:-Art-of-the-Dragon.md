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

#### Find the Downloaded DLL Using Sysmon

I downloaded and executed `RemoteDLLInjection.exe` on the victim machine. Navigating to Event Viewer and to the Sysmon -> Operational Logs, I looked at the following events:

**Event ID 11 (FileCreate)**: Below shows the file creation event, including the filename as `Dll1.dll` with the file path as `C:\Windows\Temp\Dll1.dll`:

<img width="504" height="211" alt="image" src="https://github.com/user-attachments/assets/6c7d0b53-041f-4d17-ba5d-31fe5fd9fbbe" />

**Event ID 8 (CreateRemoteThread)**: Below shows remote thread creation events, with the source process and the target process (explorer.exe, PID 5792):

<img width="456" height="304" alt="image" src="https://github.com/user-attachments/assets/bcf167c5-2b44-4c10-a939-2eda87c683d3" />

**Parent Processes and Related Sysmon Events**:

<img width="784" height="238" alt="image" src="https://github.com/user-attachments/assets/bd911ff9-ece8-4e92-af3c-7c6d55ba5fd9" />

---

<img width="484" height="236" alt="image" src="https://github.com/user-attachments/assets/05e374d0-5ef8-4f4d-91cf-64292803ce6d" />

---

<img width="708" height="405" alt="image" src="https://github.com/user-attachments/assets/ea859a82-2125-41cc-8418-273261568a72" />

<img width="331" height="80" alt="image" src="https://github.com/user-attachments/assets/f620efbc-392c-4570-a3e5-574b97c14a97" />

#### Identify the Injected Process

From a command prompt, I ran ListDLLs from SysInternals:

`listdlls64.exe > dlls.txt`

I then searched the output file (dlls.txt) for the DLL name:

`type dlls.txt | findstr /i "Dll1.dll"`

At this step, I ran into trouble finding the targeted DLL. I tried running the DLL again twice, but it did not persist long enough for me to examine its existence within the process. This problem is the same for the next two deliverables, asking to confirm process injection via Process Explorer and via unloading.

## Remote File Execution (Sliver C2 Client)

For this task, a downloader (`RemoteFileExecution.exe`) will retrieve and execute a **Sliver C2 client** (`runme.exe`). I made a copy of my implant.exe, named it runme.exe and made sure it's hosted by my web server. Next, I ran the attack simulation, executing `RemoteFileExecution.exe` on the victim machine as Administrator:

<img width="620" height="541" alt="image" src="https://github.com/user-attachments/assets/f98be8e2-345b-494d-b121-09b36af73162" />

After running this, I found several logs via Event Viewer. I was first able to see a network connection to `10.2.10.116`, which is my `remotesrv.lab`. **Event ID 3** is able to show this Network Connection: 

<img width="868" height="520" alt="image" src="https://github.com/user-attachments/assets/35b5785c-9f19-4a93-83b0-77f6d4329cf5" />

<img width="629" height="232" alt="image" src="https://github.com/user-attachments/assets/7078bb1c-39ce-4805-bb7a-cb5a970972e6" />

Next, **Event ID 1** (ProcessCreate) was able to show me the execution of `runme.exe`:

<img width="997" height="536" alt="image" src="https://github.com/user-attachments/assets/472dd047-8e70-46bd-a159-dfc3b031caf5" />

Now, to check the running process:

<img width="895" height="232" alt="image" src="https://github.com/user-attachments/assets/2b285439-cfae-4d6a-b0e2-6c80f6d8080c" />

After this, I checked network connections using TCPView from SysInternals:

<img width="1524" height="245" alt="image" src="https://github.com/user-attachments/assets/d2719b02-e29a-41c3-8d93-c61ee452ef18" />

Lastly, I investigated registry persistence via Regedit:

<img width="742" height="287" alt="image" src="https://github.com/user-attachments/assets/d8b2fd84-7ffc-48ab-8eb3-8b0ee55c494f" />

It appears to not have registry persistence. To test this, I restarted my VM and checked if the executable had persisted and reopened upon startup. It did not:

<img width="1570" height="223" alt="image" src="https://github.com/user-attachments/assets/1f95b438-5b17-4b8c-bcaa-6f833b3ae053" />

## Remote PE Injection

A downloader `PE_Injection.exe` executes a **fully in-memory PE**, whic hwill continuously spawn a message box. First, I ran the attack simulation by executing `PE_Injection.exe` on my victim machine. I am met with the following text box, confirming execution:

<img width="526" height="212" alt="image" src="https://github.com/user-attachments/assets/449b39a0-a88d-44ea-91ea-6dbb99b57de0" />

Next, I moved to Sysmon to view the events, specifically **Event ID 8** (CreateRemoteThread).

<img width="965" height="514" alt="image" src="https://github.com/user-attachments/assets/5589badb-cacf-422e-bd8b-4ac7dbf26507" />

I was also able to find its parent process via **Event ID 1** (ProcessCreate):

<img width="977" height="577" alt="image" src="https://github.com/user-attachments/assets/cef3fcb1-58b0-4f95-ab57-3c7b813830bb" />

After viewing the Sysmon events, I navigated to Process Explorer. I was not able to examine any of the strings from the message box within the Strings tab of the process properties.

<img width="808" height="570" alt="image" src="https://github.com/user-attachments/assets/6e085a92-d7fe-4ff7-ad8a-9fe2dd93f2c8" />

I was, however, able to find the correlating thread in which was created by the executable:

<img width="601" height="64" alt="image" src="https://github.com/user-attachments/assets/a3fe68d3-091d-4dbf-8082-687338fa9204" />

<img width="570" height="257" alt="image" src="https://github.com/user-attachments/assets/e18b4d0d-5da2-4a1d-aa37-7776889d94b7" />

Dumping the memory for analysis (once again) provided no results:

<img width="1062" height="117" alt="image" src="https://github.com/user-attachments/assets/b7ba5bd0-5195-465a-a916-ada5ff53a212" />

I used Process Explorer to dump the memory of `explorer.exe` And ran the following command to find any strings in the message box in the dumped memory:

<img width="1486" height="219" alt="image" src="https://github.com/user-attachments/assets/734970e7-3634-4320-8b8a-533c2e7c1467" />

As shown, nothing was found:(

## Reflection

For this lab, I was a bit frustrated how many issues I ran into. For example, both the RemoteDLLExecution.exe and PE_Injection.exe provided different outcomes than expected and I did not get to complete the lab as was expected. I feel like this inhibited my learning by not really being able to examine the root cause and effects of the process executions. Besides this, however, I really enjoyed being able to incorporate new and different tools into my examination, such as Process Hacker and Sysmon Tools. I overall got to get more comfortable with the Event Viewer, as while I was not able to view all of the tasks within the lab, I could see all of the related Events.