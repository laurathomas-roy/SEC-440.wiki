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

```
### Deliverable #2.3 – Check the contents of the “conn.log” file. What does the headers in the file mean, and what do values such as (ts, uid, id.orig_h, id.orig_p, etc) represent?

  Results generated with Zeek could be parsed using the “zeek-cut” command.

  
Use the command below to test that:

  
cat conn.log | zeek-cut id.orig_h id.orig_p id.resp_h id.resp_p proto

### Deliverable #2.4 – What are the results displayed, and how could we add to those results the duration and a unique identifier for each entry?

  

### Deliverable #2.5 – Where did you find the details for the domains you accessed in your testing? Provide answers for each of the three tests you made at the beginning of this part of the lab.
```

## Configuring Zeek using ZeekControl

Zeek can be controlled and configured through the `ZeekControl` shell, which provides the ability to check Zeek and deploy/start/restart/stop Zeek.

To begin ZeekControl, I ran the following command:

`sudo /opt/zeek/bin/zeekctl`

From here, I am provided with a shell and a ZeekControl command prompt. 

# HELLO VRO ---------------------------------------

```
I assume you are provided with a shell and a [ZeekControl] command prompt. Check the status of the current deployment. May need to edit 

  

Documentation- [https://docs.zeek.org/en/v8.2.2/tutorial/invoking-zeekctl.html](https://docs.zeek.org/en/v8.2.2/tutorial/invoking-zeekctl.html) 

You may need to edit the node.cfg file to reflect the network interface of your ubuntu machine. Need to deploy after editing config files. 

  

#### Deliverable #3.1 – What are the results for the following:

1. Status of Zeek
    
2. Type of deployment
    
3. Where is it running
    
4. When did it start
```

I can use the `help` command to get an idea of what commands can be utilized, and for what!

```
#### Deliverable #3.2 – Answer based on that the following:

1. Print the disk usage stats
    
2. What scripts are currently loaded
    
3. What does the deploy command do
    
4. Where is the zeekbase and zeekscriptdir for Zeek
    
5. What is the running version of Zeek
    
6. Where are the logs of Zeek stored
```

I made sure I had a deployed Zeek instance before continuing, and I exited the ZeekControl shell.
## Using Zeek Scripts

With the help of written scripts, Zeek can provide more features to help with my analysis. I am going to use a script to extract all files that were seen within the .pcap file.

> Zeek scripts have the file extension `.bro` or `.zeek`.

Before beginning, I created a new directory for each pcap file, otherwise the files will be overwritten by Zeek. The password for the script is `password_20180524`.

Within my pcap1 directory, I ran:

`sudo /opt/zeek/bin/zeek –Cr 2018-05-24-Trickbot-infection-in-AD-environment.pcap extract-all-files.zeek`

Within my pcap2 directory, I ran:

`sudo /opt/zeek/bin/zeek –Cr 2018-05-24-Trickbot-infection-on-single-host.pcap`

```
### Deliverable #4.1 – After running the previous command, what changed in the directory where the results are stored?


### Deliverable #4.2 – How can we check what file types are extracted?


### Deliverable #4.3 – How can we identify each file and from where it was downloaded? (hint → think ☺ )
```

## Traffic Analysis using Zeek + Friends

Now, I will now start doing some recon against the domain environment and see how I can discover this using Zeek and other tools!



## Reflection
- had bad time bc lab was for 24.04 while i was on 26.04


## Traffic Analysis using Zui