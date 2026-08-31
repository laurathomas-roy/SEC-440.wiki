# Preparing the Kingdom

In this lab, we verified access to the GOAD environment, installed and configured Sysmon on all of the Windows systems to collect logs, installed and configured Velociraptor on our Ubuntu VMs, and finally deployed the Velociraptor on all Windows VMs.

## IP Addresses

| Name                            | IP             |
|---------------------------------|----------------|
| Ubuntu                          | 10.2.10.140/24 |
| Win11                           | 10.2.10.238/24 |
| Kali                            | 10.2.10.116/24 |
| SRV-02 (CASTELBLACK)            | 10.2.10.23/24  |
| SRV-03 (BRAAVOS)                | 10.3.10.154/24 |
| DC-01 (KINGSLANDING)            | 10.2.10.10/24  |
| DC-02 (WINTERFELL)              | 10.2.10.11/24  |
| DC-03 (MEEREEN)                 | 10.2.10.12/24  |

# Important Commands
* ****

# Lab Procedure
## Part 1: Verifying Access to the GOAD Environment
To begin, I made sure I had access to all of my VMs. I checked access to my GOAD 5 VMs first, which have their hostnames and IPs noted above. Next, I logged into my Windows 11 VM, noting the IP address above as well. Kali and Ubuntu worked the same as well!

> I am NOT able to SSH into my Ubuntu VM. Will verify if this is necessary.

<img width="808" height="235" alt="image" src="https://github.com/user-attachments/assets/b03a9969-a2d9-460c-836e-d2fe55bd0c16" />

<img width="827" height="277" alt="image" src="https://github.com/user-attachments/assets/7becfa53-d70f-433d-9f30-1a5af5622058" />

<img width="615" height="299" alt="image" src="https://github.com/user-attachments/assets/ecee8afa-8e74-4cb9-8902-d18daafa019d" />

## Part 2: Installing Sysmon and Configuring Logging
Now that I have verified access to all of my VMs, I will begin installing Sysmon (System Monitor) on all of the Windows systems in my environment. Sysmon is responsible for logging system activity (process creation, network connections, file changes, etc). I will be able to monitor for suspicious activity with Sysmon.

First, I downloaded Sysmon from the [official Sysinternals page](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon).
> for this journal, I am showing my process on my Client Win11 VM. This process is being done on ALL of my Windows systems.

Along with this, I downloaded [this configuration file](https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml). 



## Part 3: Installing and Configuring Velociraptor

## Part 4: Deploying Velociraptor Agents


**This concludes my work for this lab!**

# Important Notes/Troubleshooting
* 