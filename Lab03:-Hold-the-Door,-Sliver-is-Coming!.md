# Hold the Door, Sliver is Coming!

> In this lab, I will configure my environment to begin testing a C2 Framework! I will learn about C2 Frameworks and understand  the different Tactics, Techniques, and Procedures (TTPs) used by threat actors so we can build better detection capabilities.

#### Requirements

For this lab, I will be using the following VMs:

- GOAD Windows VMs
- Kali = 10.2.10.116
- Ubuntu = 10.2.10.140

I will be utilizing the following services:

- Sliver C2
- SysInternals
- Sysmon

## Working with Sliver

To begin, I installed Sliver C2 on Kali.

<img width="558" height="269" alt="image" src="https://github.com/user-attachments/assets/79b5c5c3-1123-4230-9596-b25f9fef8cd0" />

I opened two new tabs within the console (use Ctrl+Shift+T!). One of them will be used for accessing the Sliver server and the other will be for accessing the Sliver client.

### Starting Sliver
On the first tab, I ran the following command, which runs the C2 Sliver server and gives the following greeting message:

<img width="623" height="362" alt="image" src="https://github.com/user-attachments/assets/f40c56f6-82e2-455d-9ab3-82e5700790fc" />

Before I connect my first operator to the server, I need to enable the multi-player mode on the Sliver server. This is done by using the `multiplayer` command as seen below:

<img width="380" height="193" alt="image" src="https://github.com/user-attachments/assets/b82a6bac-b99e-4194-a138-8b89f406d90a" />

The `jobs` command shows that the server is ready and that operators can begin connecting to it. The server is running on tcp and is on port 31337!

### New Client
Now, moving to my third tab, I can try to run the sliver client. As shown below, it does not currently allow my connection.

<img width="577" height="55" alt="image" src="https://github.com/user-attachments/assets/18cff409-181c-48b7-b5f8-7ec929caf54a" />

To fix this, I need to define a new operator:

<img width="596" height="75" alt="image" src="https://github.com/user-attachments/assets/66ec09ad-fe2b-4caa-99ba-dfb60826fc53" />

Now, going back to the client tab, I can import the Sliver client configuration.

<img width="548" height="367" alt="image" src="https://github.com/user-attachments/assets/4562852a-46b0-4361-93e0-1aeedb410fca" />

> I made a new sliver directory and moved the config file there from my home dir!

I am now able to access the Sliver client! Before moving forward, I quickly checked if there were any current sessions running, just to be safe:

<img width="258" height="88" alt="image" src="https://github.com/user-attachments/assets/addf58b3-93d2-4ee4-bd88-31dfc9d7330d" />

With this confirmed, I can continue.

## Creating and Using Implants
I will begin by creating my profiles and two different types of implants: sessions and beacons. Profiles will allow me to build implants much easier, as I can use the profiles as bases.

### Creating Session Implant
I started by creating the profile that I needed using the command below:

<img width="880" height="98" alt="image" src="https://github.com/user-attachments/assets/e245a55a-08ac-4775-882d-4dd88f57a527" />

Now, I created my beacon profile:

<img width="889" height="106" alt="image" src="https://github.com/user-attachments/assets/3957c1a7-f803-4ede-bf09-24bd3b783248" />

> seconds is the duration to connect back to the C2 and jitter randomizes the call back to home!

Below shows the successful creation of my two profiles!

<img width="1137" height="142" alt="image" src="https://github.com/user-attachments/assets/2c0aff30-cd99-49eb-b37c-297f5bf2ac98" />

### Generating Implants & Starting a Web Server

I used the below commands to generate a session and beacon implant:

<img width="688" height="222" alt="image" src="https://github.com/user-attachments/assets/2bf3539d-e10d-4fe1-822e-5d1788660b56" />

Before I host them to be used, I navigated to the `~/Public` directory and check the type of the implants I just created:

<img width="612" height="75" alt="image" src="https://github.com/user-attachments/assets/53a16cf4-f010-48c7-97cb-746eb4a2b1ae" />

As shown, they are both Windows executables!

### Starting a Web Server Using Apache

To install my web server, I ran the following command:

<img width="256" height="93" alt="image" src="https://github.com/user-attachments/assets/53eac670-c074-49ae-8b10-26c8a1fffd01" />

After this, I started the server and checked the status:

<img width="831" height="381" alt="image" src="https://github.com/user-attachments/assets/023d026a-ccdf-43f7-93f1-f4aa679f9a7e" />

### Preparing a Directory for Our Files

Now that I have all of the files that I need, I copied the files to the Apache Web Server root directory. I first created a directory called `files` for organizational purposes. I did this below:

<img width="449" height="216" alt="image" src="https://github.com/user-attachments/assets/0086f068-5125-4a37-b748-7641e852b083" />

## Interacting with Our Sessions

In this task, I will interact with my Sliver sessions. On the server client, I ran the `sessions` command to see what sessions are available:

<img width="268" height="91" alt="image" src="https://github.com/user-attachments/assets/e0d41a91-d678-441a-a17b-479b302c3ac9" />

Still none!

### Activating mtls Listener

Before downloading and running my implants, I activated the MTLS listener using the `mtls` command. I am now able to see the below jobs:

<img width="374" height="203" alt="image" src="https://github.com/user-attachments/assets/bce9e492-4d51-4298-8466-f80169ace43f" />

### Downloading and Deploying Our Implants

Now that I have the listener and the files I need to go to the victim system to test, I used the web browser on my Windows 11 VM to navigate to my Kali System's IP/Apache site. I downloaded the implants I created. 

<img width="436" height="304" alt="image" src="https://github.com/user-attachments/assets/e101204e-8ff7-4f61-87f6-ec44dcceb0ce" />

Now, on my victim, I right-clicked `implant.exe` and ran the executable as an administrator. After this is done, the implant should start is execution and connect back to my C2. I went back to my Kali system and checked my sessions:

<img width="987" height="223" alt="image" src="https://github.com/user-attachments/assets/16d1f6cb-385d-474f-a5c3-6e3b2b3d5f9e" />

Yay! I can now check that I have successfully connected to the host system via `ifconfig`:

<img width="417" height="176" alt="image" src="https://github.com/user-attachments/assets/50757c2a-e12f-4955-800f-e3fe8a36ecfe" />

<img width="568" height="112" alt="image" src="https://github.com/user-attachments/assets/bebd8ebb-4b85-4fdb-868e-11a6c00c9ed0" />

This is the IP for my Windows 11 VM, meaning I have a successful connection!

## PPID Spoofing

Supposed I want to spoof `explorer.exe` (common parent process for user-initiated applications) as the parent of `mspaint.exe`:

### Find the PID of explorer.exe

On Sliver, I used the `ps` command to list processes:

<img width="324" height="161" alt="image" src="https://github.com/user-attachments/assets/2b4d720b-ede9-4701-9596-20bd44215b7c" />

Found one! The left column is the PID and the middle is the PPID. The PID of `explorer.exe` is **5352**. 

Now to spoof! To perform PPID spoofing in Sliver C2, I can run a command with the following syntax:

```
execute -p <PPID> "<path_to_exe>"
```

In my Sliver session I can do:

<img width="708" height="81" alt="image" src="https://github.com/user-attachments/assets/3df391f9-85ad-4f97-8025-1937aacb14c4" />

This spawns `calc.exe` with the parent process ID set to 5352. An alternative way to do this is to seatbelt to run the command from within Sliver. In my Sliver server, I typed the following:

<img width="1147" height="241" alt="image" src="https://github.com/user-attachments/assets/c33772c5-8116-4efb-bd22-d025c080bac8" />

I then, from my Sliver client, ran the following command:

<img width="1002" height="64" alt="image" src="https://github.com/user-attachments/assets/7ec8393a-fcd2-4d4e-b1f4-a4e1343834db" />

> Note: I couldn't get seatbelt to print an output, but the first way worked perfectly for me!

### Verifying PPID Spoofing

To confirm that the PPID spoofing worked, I went to my Windows 11 VM and checked the Process Explorer/Task Manager:

<img width="239" height="85" alt="image" src="https://github.com/user-attachments/assets/725b4820-30db-430b-b937-487c2e93f2ec" />

It can be seen that my process of choice, `calc.exe`, is running with a parent process of `explorer.exe`!

### Detection with Sysmon

To detect PPID spoofing, I can configure Sysmon to log ProcessCreate events and monitor for anomalies in the ParentProcessId field. Detecting PPID spoofing using Sysmon can be tricky because Sysmon does not directly log the PPID (Parent Process ID) in a straightforward way. However, I can configure Sysmon to log ProcessCreate events and analyze the ParentProcessId field to detect anomalies:

<img width="901" height="304" alt="image" src="https://github.com/user-attachments/assets/07e02588-ed65-4def-a0cc-b2174eeda30f" />

After this, I applied the configuration settings:

<img width="787" height="248" alt="image" src="https://github.com/user-attachments/assets/33a0e4ea-d153-46cd-94e1-684c4bac84c4" />

### Analyze Sysmon Logs for PPID Spoofing

Now that Sysmon is configured, I can analyze the logs to detect PPID spoofing. Below are the main things to look for:

- **Unexpected Parent Processes:** Look for processes with unusual parent processes. For example, if mspaint.exe is spawned by a non-standard parent (e.g., cmd.exe instead of explorer.exe), it could indicate PPID spoofing.

- **Anomalies in Parent-Child Relationships:** Investigate processes where the parent process does not typically spawn the child process. For example, explorer.exe is a common parent for user-initiated applications like mspaint.exe. If mspaint.exe is spawned by svchost.exe, it could be suspicious.

- **Detecting PPID Spoofing:** To detect PPID spoofing, you need to have a good Baseline of Normal Behavior:
> Understand the typical parent-child relationships on your system. For example:

> explorer.exe often spawns user-initiated applications like mspaint.exe, notepad.exe, etc.

> svchost.exe or services.exe typically spawns system services.

- **Identify Anomalies:** Look for processes where the parent process does not match the expected behavior. For example:
> If mspaint.exe is spawned by cmd.exe or powershell.exe, it could indicate PPID spoofing.

> If a system service is spawned by explorer.exe, it could be suspicious.

Now, I am going to repeat my process and spoof notepad.exe to run out of svchost.exe. I first checked the running processes again:

<img width="401" height="181" alt="image" src="https://github.com/user-attachments/assets/ace23d07-0526-43d9-a982-fdbc0eca94f7" />

Using this instance of svchost.exe (PID 164), I ran the PPID spoofing technique:

<img width="723" height="107" alt="image" src="https://github.com/user-attachments/assets/5f8c0fbb-026b-4bda-b3a3-67a32a51e999" />

<img width="773" height="635" alt="image" src="https://github.com/user-attachments/assets/63fe5526-7fd1-4294-805f-eeaeb803f720" />

...and it didn't work with notepad.exe:( I tried again with calc.exe and it worked first try:

<img width="708" height="78" alt="image" src="https://github.com/user-attachments/assets/6ec9108b-ef8b-4b47-bb8b-9838681184fc" />

<img width="476" height="80" alt="image" src="https://github.com/user-attachments/assets/ab1c0aff-1564-48ce-b63b-3d2031aeb3ad" />

# I am not sure how to see if my Sysmon config file is logging this :(

I believe this is my calculator instance via Sysmon logs:

<img width="811" height="358" alt="image" src="https://github.com/user-attachments/assets/e62c936a-0297-4364-9826-41beca7ce6c1" />

Now, I tried running the following command:

<img width="505" height="151" alt="image" src="https://github.com/user-attachments/assets/5317e2ad-3fb3-411c-b6d8-e9fa2e8a5be3" />

This might be the command, I could not find the parameters within Sysmon:

<img width="618" height="489" alt="image" src="https://github.com/user-attachments/assets/9e16c309-265d-4140-a022-b39e888595cb" />

## Enable Command Line Auditing

To enable Command Line Process Auditing from the command line, I did the following tasks below. This will allow `Event ID 4688 (A new process has been created)` logs full command-line detail for processes.

### Enable Process Command Line Auditing via AuditPol

I ran the following command as Administrator:

<img width="782" height="70" alt="image" src="https://github.com/user-attachments/assets/6ae70cad-e0e5-43b8-a386-6895a77fb26f" />

This enables the logging of Event ID 4688.

### Enable Command Line Logging via Group Policy (Registry)

By default, Event ID 4688 doesn't capture the full command line. To enable it, I modified the registry:

<img width="960" height="88" alt="image" src="https://github.com/user-attachments/assets/dfe9f8a4-ea94-48e1-bf48-4a829c50c330" />

This ensures command-line arguments are included in Event ID 4688 logs.

### Verify the Configuration

To check if Process Creation Auditing is enabled, run:

<img width="525" height="83" alt="image" src="https://github.com/user-attachments/assets/567a6dd0-dcee-49ca-bdda-badf72e1f367" />

To verify the command line logging registry setting:

<img width="962" height="90" alt="image" src="https://github.com/user-attachments/assets/d83102d2-187f-463d-a37f-d715eb93e466" />

Both returned the expected outputs!

### Apply Group Policy Update

I applied the Group Policy refresh to apply the change immediately without a restart!

<img width="405" height="107" alt="image" src="https://github.com/user-attachments/assets/5414aeab-2368-4006-9a7b-2e994d40b667" />

### Test Logging

I tested by creating a process again:

<img width="912" height="324" alt="image" src="https://github.com/user-attachments/assets/3949718f-81f2-46ad-b923-d4a6866dc9bc" />

<img width="526" height="220" alt="image" src="https://github.com/user-attachments/assets/e80189cc-6b9b-4cd6-b319-40d0aaeb8101" />

I can now see the Command Line Parameters!

I am going to exclude `procexp64.exe` from Sysmon before moving on. I did this by changing my sysmonconfig.xml config:

<img width="699" height="83" alt="image" src="https://github.com/user-attachments/assets/6bb0415c-f0c4-4219-accf-2c1e982c868b" />

I made sure to apply it using the `sysmon -c sysmonconfig.xml` command.

## Process Injection

Now to try different process injection techniques :)

### Uploading the Beacon Implant

Before starting, I uploaded the `beacon.exe` file to the target and named it `OneDrive.exe`. I did this using the below command in Sliver:

<img width="889" height="94" alt="image" src="https://github.com/user-attachments/assets/6703d10f-a51b-4f8f-978b-2c482076885e" />

<img width="400" height="97" alt="image" src="https://github.com/user-attachments/assets/6f280602-7d4c-463e-b0a8-8890a722dcd0" />

We uploaded the `beacon.exe` file to the Public directory so that it can be used across users, not just on the current user.

### Migrate and Run

Now that the beacon is ready, I first migrated to another process and executed to my OneDrive.exe from there. I did this as so:

<img width="455" height="143" alt="image" src="https://github.com/user-attachments/assets/5b01d66d-4ab2-471d-9a9f-89513d07748a" />

<img width="984" height="261" alt="image" src="https://github.com/user-attachments/assets/3e8c0764-996f-4bf4-a4c9-aa555382a6de" />

<img width="595" height="123" alt="image" src="https://github.com/user-attachments/assets/6c5847ab-80ff-4f09-a97a-9a8a63d7da80" />

I now need to change to the new session using the `use` command. After this is done, I launched the new `OneDrive.exe` from the new process migrated to. I can see this process within Process Explorer!

<img width="710" height="58" alt="image" src="https://github.com/user-attachments/assets/0da78059-eb2c-47db-adc2-e78d111c3479" />

<img width="695" height="399" alt="image" src="https://github.com/user-attachments/assets/2ed99e0b-8707-4a73-ac16-52eb8e5a3b5c" />

I had no difficulty migrating to running in session -1 and migrating to the process. I am not sure if I was supposed to run into issues doing this.

<img width="986" height="237" alt="image" src="https://github.com/user-attachments/assets/e35496e1-9c91-4148-ab34-245c1e5ec03b" />

<img width="561" height="338" alt="image" src="https://github.com/user-attachments/assets/99d77af8-1bf1-4d71-a698-f4be2942753f" />

## Reflection

It is a bit hard to wrap my head around exactly what a session is in terms to Windows, but from my broad understanding, it seems to be a kernel object that shares resources between a group of processes. Sessions are usually created via remote or local interactive logon. A process is part of a session and cannot change sessions (technically). 

Overall, this lab was extremely insightful! I learned a lot about the process of utilizing Sliver C2 and hope to continue to use this tool more! As always, one of the greatest challenges of the lab was getting Windows to work well with me, as I always find it difficult to find information, such as through Windows Event Logs/Sysmon. I also could not get seatbelt to work at all for me, but that is something I will hopefully work on more in the future labs. 

In terms of what went well, being able to spoof PIDs and PPIDs was extremely simple and very cool to be able to see in real time on my Windows 11 VM! Lastly, Sliver configuration and setup was very simple and straightforward.