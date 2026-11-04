# Dracarys Burning Down Attack Vectors!

> In this lab, I will detect and analyze malicious files on Windows endpoints using YARA and Velociraptor. I will generate custom YARA rules using yarGen, use YARA to scan and identify malicious files, and leverage Velociraptor for advanced endpoint threat hunting.

#### Requirements

For this lab, I ensured that my Kali and Ubuntu boxes are running. As well as this, I will need my GOAD Windows VMs, and my Velociraptor server installed on Ubuntu.

For tools, I will be using [Sliver C2](https://github.com/BishopFox/sliver/), [SysInternals](https://docs.microsoft.com/en-us/sysinternals/) [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon), [Velociraptor](https://docs.velociraptor.app/downloads/), [Process Hacker](https://processhacker.sourceforge.io/), [yarGen](https://github.com/Neo23x0/yarGen), [YARA](https://github.com/VirusTotal/yara/releases/tag/v4.5.2), and Velociraptor.

## Installing and Using yarGen to Generate YARA Rules

To begin, I made sure that Python3 is installed on my Kali VM. After verifying this, I moved onto creating a python virtual environment. In a terminal, I navigated to my directory `tools`, which is where I want to install yarGen. I then created a virtual environment with the command `python3 -m venv yargen_env`. From here, I activated the virtual environment:

<img width="394" height="122" alt="image" src="https://github.com/user-attachments/assets/a372d201-83b7-49c9-b8cb-b2d55c9b3c0a" />

And then I cloned the yarGen repo:

<img width="831" height="211" alt="image" src="https://github.com/user-attachments/assets/31885bb8-e503-4cde-8ed1-70a2b4a8604d" />

After navigating into the `yarGen` directory, I installed the required dependencies:

<img width="1105" height="297" alt="image" src="https://github.com/user-attachments/assets/a0dfb9fb-1484-43c2-b5da-727bf75db9f9" />

### Updating the yarGen Database

To ensure the latest rules are implemented, I updated the yarGen database:

<img width="1338" height="403" alt="image" src="https://github.com/user-attachments/assets/2ec33a39-d98b-4984-ab2a-e258eaaf9de8" />

### Collecting .exes into a "threats" Directory

Navigating to my working directory, I made a directory called `threats`. I copied all of the previous executables from the past labs into this directory. 

<img width="878" height="584" alt="image" src="https://github.com/user-attachments/assets/e05b0c4a-8fc5-45d4-b16d-e95aeeba3adc" />

### Generating YARA Rules