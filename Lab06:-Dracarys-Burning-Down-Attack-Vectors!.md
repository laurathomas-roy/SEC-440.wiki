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

I now utilized yarGen to analyze the executables, generating a `yargen_rules.yar` file. This command sets `tools/` as the target directory and outputs the generated rules into a new file:

<img width="1004" height="572" alt="image" src="https://github.com/user-attachments/assets/471bfdc1-96c1-48e0-aed3-f3ec82038953" />

After waiting a little bit for the generation to occur, I am able to see a populated `yargen_rules.yar` file with rules!

<img width="661" height="353" alt="image" src="https://github.com/user-attachments/assets/f4ab614e-c2c2-40d3-bb26-35f85ed0cb4b" />

### Verifying the Generated YARA Rules

Now that I have a set of YARA rules, I want to check that they cover rules for the injects of previous labs that we have done. Looking closer into the file, I was able to find several examples of this! Here are examples from NamedPipe and Remote File Execution:

<img width="761" height="217" alt="image" src="https://github.com/user-attachments/assets/f593be3b-44e3-4223-aca4-2b45087f3607" />

<img width="717" height="167" alt="image" src="https://github.com/user-attachments/assets/c4b8dcee-2d50-49ac-bbb8-87e35a24e38c" />

Now, I am going to test the rules against a sample file! If an executable matches a rule, I will see an output indicating a match... and I do!

<img width="823" height="251" alt="image" src="https://github.com/user-attachments/assets/cb7e06ab-1d16-4000-9d10-f60328788337" />

## Threat Hunting using YARA

Now that I have generated YARA rules from past executables, I can begin to hunt for malicious files on my Windows system! For this section, I will be utilizing my Win11 VM.

### Downloading and Installing YARA

I started by opening PowerShell as an Administrator. I went to the directory where I wanted to download YARA. I used `C:\Tools` for this. Next, I downloaded the latest YARA release to my Kali VM and shared it with my Windows system using a web server:

<img width="913" height="159" alt="image" src="https://github.com/user-attachments/assets/02d78fc6-cf2c-4b56-a7da-cb0e112135c0" />

I downloaded the `yara64.exe` to my Windows system:

<img width="573" height="223" alt="image" src="https://github.com/user-attachments/assets/7ee383e5-b908-4d9f-88b7-655c8e5fa0fa" />

I lastly verified the installation:

<img width="284" height="54" alt="image" src="https://github.com/user-attachments/assets/23a8ed23-63d0-4984-b53a-d73439cdd53c" />

### Copying YARA Rules to the System

Now that I have the YARA rules that I generated, as well as YARA on my Windows VM, I can copy these rules to my system. I copied over the file:

<img width="829" height="209" alt="image" src="https://github.com/user-attachments/assets/7861e38f-2db7-4d7c-a2ca-d49600511453" />

I moved this file to my `C:\Tools` directory.

### Hunt for Malicious Files with YARA

Now, to hunt! I ran YARA against common malware drop locations, including Windows Temp, Pubic Downloads, and all User folders. I lastly specifically ran against `C:\Users\ltho\Downloads\`, as I downloaded `NamedPipeClient.exe` and Simulation Tools here, which has several executables:

<img width="654" height="156" alt="image" src="https://github.com/user-attachments/assets/6559f7ae-d22f-49b2-9f1d-3474694c2f0b" />

After this, I saved the output of this scan, then opened and reviewed the results:

<img width="958" height="212" alt="image" src="https://github.com/user-attachments/assets/cb9dc1d3-fdcc-4ae5-b950-d7a93c01e6ba" />

Since I was able to find malicious files, I want to move these to quarantine:

<img width="710" height="273" alt="image" src="https://github.com/user-attachments/assets/cb4934b7-9aeb-4505-87a5-c0383ad18403" />

Now I have a very efficient way of hunting for malware on my system, and a way to migrate their location to somewhere more secure!

## Threat Hunting Using Velociraptor

It's time to use Velociraptor!! I am going to utilize it to threat hunt, tracking downloaded files, detecting the use of Sysinternals tools, parsing event logs, analyzing executed applications, and listing running processes to uncover potential security incidents.

...my Velociraptor is not operational. I went to continue with this portion of the lab, and my Velociraptor web host was no longer accessible. I rolled back my Ubuntu snapshot to pre-Velociraptor install and reinstalled it, eventually being able to pull up my web interface. I spent a few hours trying to deploy the agent, but the commands I attempted to run were not recognized. After speaking with the professor, we agreed to move on with the labs with the absence of Velociraptor.

For this section, I have done very similar work within the Elastic Stack environment. An example of how I would search for files that were downloaded to the system would be the following:

- I first would navigate to the space containing my system. From there, I would filter by just that hostname.
- Next, I would find any alerts pertaining to file download events. Within this alert, I can analyze logs in the timeline around the alert spawn time and attempt to detect any specific file events. As well as this, I can open the analyzer and find downloaded files from a specific process!
- In the case of suspicious process execution and file activity, Elastic has a great selection of alerts that will assist in that hunt for activity.

**This concludes my work for this lab!**

### Reflection

I really enjoyed this lab, as it was really cool to learn more about YARA rules and how to really implement them into threat hunting and searching. I haven't previously worked with YARA rules, so it was definitely a great skillset to learn. It is unfortunate that my Velociraptor was not operational for the latter portion of this lab, but from what I know of Elastic, it would definitely aid a lot in my threat hunting, narrowing down file events, process events, and more.