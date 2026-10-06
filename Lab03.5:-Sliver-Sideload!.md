# Sliver-Sideload!

> In this lab, I will learn to investigate and detect different **code injection techniques** used by threat actors to evade detection and maintain persistence on a compromised system.

#### Overview

`sideload` enables the execution of native Portable Executable (PE) files, including DLLs and EXEs, on the target machine.

It works by using [Donut](https://github.com/TheWover/donut), creating a process from a PE file in memory, to convert the payload into shellcode. This is then injected into a target process! Unlike other execution methods, `sideload` always spawns a new, sacrificial process to receive the injection. **It cannot inject into the inject's own process**.

## Lab Setup and Getting Ready

First, I ensured that I have my beacon ready and running from the previous lab. After this is verified, I downloaded the DLL used as the DLL injection for this lab on my Sliver server aka Kali. I saved it to /home/kali/Desktop:

<img width="356" height="217" alt="image" src="https://github.com/user-attachments/assets/4de0b516-32b0-4948-af22-3a389726fc45" />

## DLL Injection Investigation

On my Sliver client, I ran the following command:

<img width="842" height="56" alt="image" src="https://github.com/user-attachments/assets/6665387b-90d2-40ea-95ce-3aa4cd62ae67" />

The below screenshot shows the result of running the command, as seen on my Windows 11 VM:

<img width="462" height="422" alt="image" src="https://github.com/user-attachments/assets/92cc9a49-976c-44ea-bd5c-f3c4acd2f032" />

The `sideload` command loads and executes a shared object, such as a DLL, in a remote process. The `--entry-point` flag used gives the entry point for the DLL. The `2` within the command tells to only prompt for the user credentials twice before quitting.

Now, I navigated to the `Applications and Services Logs -> Microsoft -> Windows -> Sysmon -> Operational`. 




## Reflection

