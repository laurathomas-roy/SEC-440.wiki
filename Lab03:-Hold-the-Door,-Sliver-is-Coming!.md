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


## Reflection
