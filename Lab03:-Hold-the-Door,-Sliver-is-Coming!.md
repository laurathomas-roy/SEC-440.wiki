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


## Reflection
