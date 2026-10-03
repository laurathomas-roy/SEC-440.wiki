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

## Reflection
