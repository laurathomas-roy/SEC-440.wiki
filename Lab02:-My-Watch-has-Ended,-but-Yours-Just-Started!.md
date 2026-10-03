# My Watch has Ended, but Yours Just Started!

> In this lab, I will install Zeek and utilize it to detect and analyze suspicious network traffic. This will be done through analyzing PCAP files, running Zeek Scripts, and more!

#### Requirements

For this lab, I am using my Kali VM and my Ubuntu VM. As well as this, I have a Zeek script that I will use (along with a PCAP file) located [here](https://drive.google.com/file/d/1S-Y4jzNlnxTpDOD3dRHMIAKSdwEpuboA/view?usp=sharing) or [here](https://pastebin.com/9LThmKPs). Password **infected**.

## Installing Zeek

To begin, I will be installing Zeek on my Ubuntu VM. For the easiest way to copy and paste commands and instructions, I will ssh into my Ubuntu via my Kali VM:

```
ssh lthomasroy@10.2.10.140
```

After this, I ran the following commands:

```
echo 'deb https://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list
curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null
sudo apt update
sudo apt install zeek-8.0
```

> I did not opt in for web courier config settings:)

Moving to my Ubuntu VM, I created a new directory called **traffic** and copied the given Zeek script file into it from my Kali VM:

```
scp /home/kali/Downloads/Lab2-NetworkTraffic.7z   username@10.2.10.207:~/traffic

# Password = infected

p7zip -d Lab2-NetworkTraffic.7z
```

I edited my `.bashrc.` file on Ubuntu and added the following lines:

```
PATH=$PATH:/opt/zeek/bin
export PATH
```

> This allows for me to run the zeek command from any folder without typing the full installation location!

Lastly, I saved and ran `source ~/.bashrc`, which reloads the .bashrc after making changes. I can now see my Zeek version number from my install:

<img width="346" height="54" alt="image" src="https://github.com/user-attachments/assets/4f56337a-9b8c-4663-b38e-ac1163040ef2" />

## Capturing and Analyzing Network Traffic

Now, it's time to start utilizing Zeek by capturing network traffic! I used the following command to do so:

`sudo /opt/bin/zeek -i ens18 -C -w goad.pcap`

> I determined the network interface via `ip a`.

During the time I was capturing, I generated some traffic, pinging google, champlain, and curling wikipedia. When this was done, I stopped the capture with `Ctrl+C`:

<img width="1443" height="408" alt="image" src="https://github.com/user-attachments/assets/c74150d5-40eb-469f-82e2-a1757b820e6d" />

To verify the creation of this file and that it is formatted properly, I ran `file goad.pcap`:

<img width="706" height="56" alt="image" src="https://github.com/user-attachments/assets/4ac2e347-16aa-4cf1-93fa-87b2d0836f0a" />

Now that I have my packet capture, I can analyze the traffic using Zeek. I used the following command to analyze the file:

<img width="563" height="81" alt="image" src="https://github.com/user-attachments/assets/fb6f4a55-927b-4323-9d48-875466d6d131" />

This created five files: `conn.log, packet_filter.log, ssl.log, dns.log, and ssh.log`. conn.log represents TCP/UDP/ICMP connections, ssl.log represents SSL/TLS handshake information, dns.log represents DNS activity, and ssh.log represents SSH connections. Lastly, packet_filter.log seems to be for storing configurations used for filtering for the capture.

Looking in the contents of the `conn.log` file, I researched what the headers mean:

<img width="1701" height="307" alt="image" src="https://github.com/user-attachments/assets/48ca31ad-e298-4e4b-8dc9-ce48e49d2a3c" />

```
ts: timestamp
uid: unique ID
id.orig_h: source IP
id.orig_p: source port
id.resp_h: dest IP
id.resp_p: dest port
proto: transport protocol
service: application protocol
duration: time connection lasted
orig_bytes: bytes sent by source
resp_bytes: bytes recieved from dest
conn_state: ending state of the connection
local_orig: where the source is on the network
local_resp: where the dest is on the network
missed_bytes: bytes dropped
history: letters showing flow of packets and flags
orig_pkts: packets sent by source
orig_ip_bytes: total IP packets sent by source
resp_pkts: packets sent by dest
resp_ip_bytes: total IP packets sent by dest
tunnel_parents: UID of the parent connection (if encapsulated in a tunnel)
```
I used the `zeek-cut` command to only display the source IP and port, the dest IP and port, and the transport protocol used.

<img width="788" height="162" alt="image" src="https://github.com/user-attachments/assets/c5605d3f-fdda-465c-8037-503d291d24e7" />

The results displayed here are connections to `10.2.10.140` and `10.2.10.254` mostly, with connections to 8000 and 53. To add to these results the duration and unique identifier, I could add the `uid` and `duration` headers via zeek-cut.

To find the details for the domains I accessed in testing, I ran the following commands:

<img width="1100" height="84" alt="image" src="https://github.com/user-attachments/assets/e12c0f2d-f4b7-4d4f-a102-a1135340d94f" />

<img width="725" height="68" alt="image" src="https://github.com/user-attachments/assets/f2ad7fe4-0e58-417f-b702-5ec62933a489" />

<img width="682" height="34" alt="image" src="https://github.com/user-attachments/assets/d0e50bd1-4bc9-4537-80c4-db61561c24de" />

## Configuring Zeek using ZeekControl

Zeek can be controlled and configured through the `ZeekControl` shell, which provides the ability to check Zeek and deploy/start/restart/stop Zeek.

To begin ZeekControl, I ran the following command:

`sudo /opt/zeek/bin/zeekctl`

From here, I am provided with a shell and a ZeekControl command prompt. 

<img width="449" height="153" alt="image" src="https://github.com/user-attachments/assets/26defd02-7aae-4a2e-bd39-bdbf69ce0eb4" />

Below shows the status of Zeek, the deployment type, where it is running, and when it started. It is not currently running so there is no time for when it started:

<img width="511" height="70" alt="image" src="https://github.com/user-attachments/assets/0157497d-1a70-49b7-b9ad-5caa0544b57b" />

> I can use the `help` command to get an idea of what commands can be utilized, and for what!

Below are sets of screenshots showing the following information: 

##### Disk usage stats

<img width="554" height="70" alt="image" src="https://github.com/user-attachments/assets/9afc62af-05fa-46d9-94e9-16209d4c7a55" />

##### Currently loaded scripts

<img width="565" height="281" alt="image" src="https://github.com/user-attachments/assets/b7f5863c-3279-4eae-a54f-dad7cac79c39" />

##### What the deploy command does

<img width="655" height="218" alt="image" src="https://github.com/user-attachments/assets/c5798259-170c-4b21-aadb-210843c633d7" />

##### Where the zeekbase and zeekscriptdir for Zeek is

<img width="351" height="83" alt="image" src="https://github.com/user-attachments/assets/cc450ce8-931c-4b4e-9e2e-b9ee8ede4319" />

<img width="321" height="85" alt="image" src="https://github.com/user-attachments/assets/e178cb83-f74c-4132-a371-5ccf41062005" />

##### Running version of Zeek

Via config:

<img width="227" height="78" alt="image" src="https://github.com/user-attachments/assets/082ee6a4-9137-415e-b564-a3a38c9b8547" />

##### Where Zeek logs are stored

<img width="515" height="588" alt="image" src="https://github.com/user-attachments/assets/bd9bf4ce-e98f-440f-a1c7-5e6ba140e7ed" />

I made sure I had a deployed Zeek instance before continuing, and I exited the ZeekControl shell.

<img width="335" height="159" alt="image" src="https://github.com/user-attachments/assets/84e71f94-6aee-4684-a021-361de4b3db31" />

<img width="619" height="113" alt="image" src="https://github.com/user-attachments/assets/1e4cad81-8b65-448d-865e-806dcfcee0ae" />

## Using Zeek Scripts

With the help of written scripts, Zeek can provide more features to help with my analysis. I am going to use a script to extract all files that were seen within the .pcap file.

> Zeek scripts have the file extension `.bro` or `.zeek`.

Before beginning, I created a new directory for each pcap file, otherwise the files will be overwritten by Zeek. The password for the script is `infected_20180524`.

Within my pcap1 directory, I ran:

`sudo /opt/zeek/bin/zeek –Cr 2018-05-24-Trickbot-infection-in-AD-environment.pcap ~/traffic/extract-all-files.bro`

<img width="1145" height="203" alt="image" src="https://github.com/user-attachments/assets/2274d8ce-c7d1-41fc-81cf-7b99595413ae" />

Within my pcap2 directory, I ran:

`sudo /opt/zeek/bin/zeek –Cr 2018-05-24-Trickbot-infection-on-single-host.pcap ~/traffic/extract-all-files.bro`

<img width="1141" height="135" alt="image" src="https://github.com/user-attachments/assets/1e4eb428-a4f9-468d-af8c-f9e7cac54eb1" />

After running these commands, I am able to see that log files were created, as well as a directory called `extract_files`. Within this directory are a series of files:

<img width="1088" height="348" alt="image" src="https://github.com/user-attachments/assets/3c7506ab-5707-44bf-b87d-cbd0db2eb123" />

I can check what file types have been extracted like below. The mime_type will show the file types, which are plaintext files and Windows executable files.

<img width="853" height="388" alt="image" src="https://github.com/user-attachments/assets/d1c10b11-1310-4fe1-8f3c-bf1f9feab83f" />

I can then check where exactly the file was downloaded from with the same command, but instead looking at the `filename` section. This shows each file and where it was downloaded from!

<img width="1043" height="161" alt="image" src="https://github.com/user-attachments/assets/2aeb89a9-5c98-4f52-a123-d51c8b3b6d8d" />

## Traffic Analysis using Zeek + Friends

Now, I will now start doing some recon against the domain environment and see how I can discover this using Zeek and other tools!

### Clear Windows Event Logs

Before I start with the discovery process, I want to clear the logs on the target system so I can focus on one threat at a time. To clear the event logs, I used the below command with administrator privileges (via `cmd.exe`). Since I am going to focus on one system only, I will only be running this on GOAD-DC01. However, it is better to do this on all systems generally.

`for /F "tokens=*" %1 in ('wevtutil.exe el') DO wevtutil.exe cl "%1"`

### Using CrackMapExec

Now, I will begin the discovery process by running `CrackMapExec` using the **smb** protocol! I made sure my Zeek instance was running prior to starting:

<img width="915" height="346" alt="image" src="https://github.com/user-attachments/assets/11735db2-5ff3-4e94-aca7-44cae9b90d11" />

To examiine the traffic created, I utilized the conn.log Zeek-generated file, filtering for only port 445, aka the port used for SMB traffic. However, there was no logs of such connections within this view. I'm not really sure why this happened, and will probably need to discuss it with my professor.

<img width="901" height="102" alt="image" src="https://github.com/user-attachments/assets/90c2cc07-4f7a-4e9f-89cc-3942cd1cd865" />

Now, I will check the endpoint, aka GOAD-DC01, for its Windows Event Logs. Below shows my findings:

##### Network Connections

<img width="722" height="106" alt="image" src="https://github.com/user-attachments/assets/16fc881f-ed9b-4043-a1cc-0704711e608f" />

Can't see anything, 5156, event viewer, etc:(

##### Null Sessions

Below shows how CrackMapExec operates when scanning SMB, as it creates an anonymous session without credentials to gather info. 

<img width="840" height="539" alt="image" src="https://github.com/user-attachments/assets/10c71229-538d-4a05-9271-eaa18dbd4ba6" />

<img width="593" height="457" alt="image" src="https://github.com/user-attachments/assets/301eacbc-c85e-461e-ae27-d16bd83fc5f1" />

##### User Enumeration

I was unable to find logs of User Enumeration:

<img width="842" height="128" alt="image" src="https://github.com/user-attachments/assets/4f375f51-d617-4ecf-923d-c892625cbcd9" />

##### Weird User Logon/Logoff

<img width="842" height="211" alt="image" src="https://github.com/user-attachments/assets/0d72c57b-ca43-4780-af0e-10a392e0c73a" />

##### Other Findings

n/a

### Starting Fresh

Before moving forward, I deleted all the Zeek logs:

<img width="643" height="472" alt="image" src="https://github.com/user-attachments/assets/5f6d87ec-df2d-4db4-abee-4bff0c9fecc0" />

And then I cleared all Windows Event Logs:

<img width="690" height="210" alt="image" src="https://github.com/user-attachments/assets/4d2df02b-7c66-466f-83eb-b82a2257eee8" />

### Running Nmap

Time to run a full nmap scan and save the results to later use against my domain! I used the below command:

<img width="587" height="105" alt="image" src="https://github.com/user-attachments/assets/15049b59-8530-4f90-bca4-6846a658e6c0" />

The result of this command generated information from all of the hosts, except for the Windows 11 VM. This did not have any open ports.

Looking at the created files, I have a .gnmap, .nmap, and a .xml file. 

<img width="1009" height="58" alt="image" src="https://github.com/user-attachments/assets/cadcf1d3-016f-4f85-a9c4-f211a7e3ddcd" />

I was able to analyze the connections made between Kali and Zeek (Ubuntu) using the below command. This was able to capture the SSH traffic created with the scan.

<img width="1087" height="61" alt="image" src="https://github.com/user-attachments/assets/410c79ab-a7e1-4a3d-9f12-18a3f5b6255f" />

Now, moving back to Windows (DC-01). I checked the following Event Logs again:

##### Network Connections

I was unable to record any network connections. I am not sure what the reason for this is, as I should be able to see some connections via nmap, but even after restarting this task (clearing event log/zeek and starting over), I was unable to capture any traffic.

<img width="1187" height="199" alt="image" src="https://github.com/user-attachments/assets/56939ab2-b083-433b-98c0-50e0c38d9d9c" />

##### Null Sessions

There were no records of Null Sessions from DC-01, using the Event ID 4624. I believe this is due to the fact that nmap doesn't create sessions, unlike CrackMapExec.

<img width="1180" height="64" alt="image" src="https://github.com/user-attachments/assets/017ce392-064f-4d5a-a3b0-ca8ac76d59f2" />

##### User Enumeration

I could not find any instances of User Enumeration. This is due to the fact that nmap was used with the flags -sV and -sC, which do not attempt authentication, rather just run version and service detection.

##### Weird User Logon/Logoff

I was unable to find any weird user logons or logoffs.

##### Other Findings

n/a

## Reflection
- This lab gave me a very hard time. Initially, I had to completely redo lab01 because I did not notice the document drift for our Ubuntu OS version. The lab instructions were listed for a 24.04 installation of Zeek while i was on 26.04. This completely broke my Ubuntu VM somehow and made me have to redo everything.
- Another issue I ran into was not being able to get any information from Windows Event Logs. I tried researching countless Powershell commands as well as looked within the physical Windows Event Viewer, and I was not able to access information I assume I should be able to get.
- Overall, I did learn a lot about Zeek and its ability to collect information via logs! I hope to be able to learn more about Zeek in different settings to see how it would interact with systems within a real enterprise infrastructure.