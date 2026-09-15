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



## Configuring Zeek using ZeekControl



## Using Zeek Scripts



## Traffic Analysis using Zeek + Friends



## Reflection
- had bad time bc lab was for 24.04 while i was on 26.04


## Traffic Analysis using Zui