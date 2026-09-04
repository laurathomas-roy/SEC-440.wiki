<!-- obsidian --><h1 data-heading="Preparing the Kingdom">Preparing the Kingdom</h1>
<p>In this lab, we verified access to the GOAD environment, installed and configured Sysmon on all of the Windows systems to collect logs, installed and configured Velociraptor on our Ubuntu VMs, and finally deployed the Velociraptor on all Windows VMs.</p>
<h2 data-heading="IP Addresses">IP Addresses</h2>

Name | IP
-- | --
Ubuntu | 10.2.10.140/24
Win11 | 10.2.10.238/24
Kali | 10.2.10.116/24
SRV-02 (CASTELBLACK) | 10.2.10.23/24
SRV-03 (BRAAVOS) | 10.3.10.154/24
DC-01 (KINGSLANDING) | 10.2.10.10/24
DC-02 (WINTERFELL) | 10.2.10.11/24
DC-03 (MEEREEN) | 10.2.10.12/24


<h1 data-heading="Lab Procedure">Lab Procedure</h1>
<h2 data-heading="Part 1: Verifying Access to the GOAD Environment">Part 1: Verifying Access to the GOAD Environment</h2>
<p>To begin, I made sure I had access to all of my VMs. I checked access to my GOAD 5 VMs first, which have their hostnames and IPs noted above. Next, I logged into my Windows 11 VM, noting the IP address above as well. Kali and Ubuntu worked the same as well!</p>
<blockquote>
<p>I am NOT able to SSH into my Ubuntu VM. Will verify if this is necessary.</p>
</blockquote>
<img width="808" height="235" alt="image" src="https://github.com/user-attachments/assets/b03a9969-a2d9-460c-836e-d2fe55bd0c16" />
<img width="827" height="277" alt="image" src="https://github.com/user-attachments/assets/7becfa53-d70f-433d-9f30-1a5af5622058" />
<img width="615" height="299" alt="image" src="https://github.com/user-attachments/assets/ecee8afa-8e74-4cb9-8902-d18daafa019d" />
<h2 data-heading="Part 2: Installing Sysmon and Configuring Logging">Part 2: Installing Sysmon and Configuring Logging</h2>
<p>Now that I have verified access to all of my VMs, I will begin installing Sysmon (System Monitor) on all of the Windows systems in my environment. Sysmon is responsible for logging system activity (process creation, network connections, file changes, etc). I will be able to monitor for suspicious activity with Sysmon.</p>
<p>First, I downloaded Sysmon from the <a href="https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon" data-tooltip-position="top">official Sysinternals page</a>.</p>
<blockquote>
<p>for this journal, I am showing my process on my Client Win11 VM. This process is being done on ALL of my Windows systems.</p>
</blockquote>
<p>Along with this, I downloaded <a href="https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml" data-tooltip-position="top">this configuration file</a>. </p>
<p>Sysmon Config Pusher was giving me a very hard time, so I did it manually.</p>
<p><code>sysmon.exe -accepteula -i sysmonconfig.xml</code></p>
<p><code>sysmon.exe -c</code></p>
<p><span class="internal-embed" src="Pasted image 20260904131335.png" alt="Pasted image 20260904131335.png">Pasted image 20260904131335.png</span></p>
<p>To verify that Sysmon is generating logs, I navigated to Event Viewer > Applications and Services Logs > Microsoft > Sysmon/Operational:</p>
<p><span class="internal-embed" src="Pasted image 20260904131632.png" alt="Pasted image 20260904131632.png">Pasted image 20260904131632.png</span></p>
<p>I am able to see logging working correctly through opening Notepad and pinging google.com:</p>
<p><span class="internal-embed" src="Pasted image 20260904131814.png" alt="Pasted image 20260904131814.png">Pasted image 20260904131814.png</span></p>
<p><span class="internal-embed" src="Pasted image 20260904131855.png" alt="Pasted image 20260904131855.png">Pasted image 20260904131855.png</span></p>
<p>The same tests were conducted on each machine and all showed proper logging!</p>
<h2 data-heading="Part 3: Installing and Configuring Velociraptor">Part 3: Installing and Configuring Velociraptor</h2>
<p>Now that I have Sysmon working across my Windows 11 VMs, I can begin setting up Velociraptor on my Ubuntu VM. This will allow me to establish a central platform to monitor and collect forensic data from endpoints in my environment. On my Ubuntu VM, I navigated to <a href="https://www.velocidex.com/" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://www.velocidex.com/" data-tooltip-position="top">Velociraptor’s official site</a> and downloaded the latest binary for Linux:</p>
<p><span class="internal-embed" src="Pasted image 20260904163137.png" alt="Pasted image 20260904163137.png">Pasted image 20260904163137.png</span></p>
<p>After it is downloaded, I moved the downloaded binary to <code>/opt/velociraptor</code>. I ran the following commands to set up Velociraptor as a server:</p>
<p><span class="internal-embed" src="Pasted image 20260904163633.png" alt="Pasted image 20260904163633.png">Pasted image 20260904163633.png</span></p>
<p>I followed the interactive prompts to configure the server. Lastly, I ran the following command to start the server:</p>
<p><code>sudo ./velociraptor-xyz-linux-amd64 --config server.config.yaml debian server</code></p>
<p>Now I can access the web interface!</p>
<p><span class="internal-embed" src="Pasted image 20260904170150.png" alt="Pasted image 20260904170150.png">Pasted image 20260904170150.png</span></p>
<h2 data-heading="Part 4: Deploying Velociraptor Agents">Part 4: Deploying Velociraptor Agents</h2>
<p>Lastly, I need to deploy Velociraptor agents to all of the Windows VMs in the GOAD environment. They will connect back to my Velociraptor server, which will establish endpoint detection/response.</p>
<p>To begin, I generated an agent for Windows in Velociraptor through the <strong>Build Windows client MSI</strong> section:</p>
<p><span class="internal-embed" src="Pasted image 20260904172459.png" alt="Pasted image 20260904172459.png">Pasted image 20260904172459.png</span></p>
<p> created a file to ship, and I then downloaded the file to ship off to my Windows VMs:</p>
<p><span class="internal-embed" src="Pasted image 20260904172345.png" alt="Pasted image 20260904172345.png">Pasted image 20260904172345.png</span></p>
<p>From my Windows VMs, I was able to secure copy the file over from Ubuntu via <code>scp account@ubuntuserverip:/opt/velociraptor/nameofcreatedinstallfile C:\destinationpathofwindowsbox\</code>. I ran the MSI from here (just by double-clicking) and navigated to the Velociraptor folder <code>C:\Program Files\Velociraptor</code>. I ran <code>Velociraptor.exe --config client.config.yaml</code> to install the agent!</p>
<p>Checking my Velociraptor web interface, I am able to verify all of the Windows VMs have connected and are reporting data!</p>
<p><span class="internal-embed" src="Pasted image 20260904182142.png" alt="Pasted image 20260904182142.png">Pasted image 20260904182142.png</span></p>
<p>I was able to query the clients and was able to get their client IDs and hostnames:</p>
<p><span class="internal-embed" src="Pasted image 20260904183723.png" alt="Pasted image 20260904183723.png">Pasted image 20260904183723.png</span></p>
<p><strong>This concludes my work for this lab!</strong></p># Preparing the Kingdom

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
# Lab Procedure
## Part 1: Verifying Access to the GOAD Environment
To begin, I made sure I had access to all of my VMs. I checked access to my GOAD 5 VMs first, which have their hostnames and IPs noted above. Next, I logged into my Windows 11 VM, noting the IP address above as well. Kali and Ubuntu worked the same as well!

> I am NOT able to SSH into my Ubuntu VM. Will verify if this is necessary.

<img width="808" height="235" alt="image" src="https://github.com/user-attachments/assets/b03a9969-a2d9-460c-836e-d2fe55bd0c16" />

<img width="827" height="277" alt="image" src="https://github.com/user-attachments/assets/7becfa53-d70f-433d-9f30-1a5af5622058" />

<img width="615" height="299" alt="image" src="https://github.com/user-attachments/assets/ecee8afa-8e74-4cb9-8902-d18daafa019d" />

## Part 2: Installing Sysmon and Configuring Logging
Now that I have verified access to all of my VMs, I will begin installing Sysmon (System Monitor) on all of the Windows systems in my environment. Sysmon is responsible for logging system activity (process creation, network connections, file changes, etc). I will be able to monitor for suspicious activity with Sysmon.

First, I downloaded Sysmon from the [[official Sysinternals page](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon).
> for this journal, I am showing my process on my Client Win11 VM. This process is being done on ALL of my Windows systems.

Along with this, I downloaded [[this configuration file](https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml)](https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml). 

Sysmon Config Pusher was giving me a very hard time, so I did it manually.

`sysmon.exe -accepteula -i sysmonconfig.xml`

`sysmon.exe -c`

![[Pasted image 20260904131335.png]]

To verify that Sysmon is generating logs, I navigated to Event Viewer > Applications and Services Logs > Microsoft > Sysmon/Operational:

![[Pasted image 20260904131632.png]]

I am able to see logging working correctly through opening Notepad and pinging google.com:

![[Pasted image 20260904131814.png]]

![[Pasted image 20260904131855.png]]

The same tests were conducted on each machine and all showed proper logging!
## Part 3: Installing and Configuring Velociraptor

Now that I have Sysmon working across my Windows 11 VMs, I can begin setting up Velociraptor on my Ubuntu VM. This will allow me to establish a central platform to monitor and collect forensic data from endpoints in my environment. On my Ubuntu VM, I navigated to [[Velociraptor’s official site](https://www.velocidex.com/)](https://www.velocidex.com/) and downloaded the latest binary for Linux:

![[Pasted image 20260904163137.png]]

After it is downloaded, I moved the downloaded binary to `/opt/velociraptor`. I ran the following commands to set up Velociraptor as a server:

![[Pasted image 20260904163633.png]]

I followed the interactive prompts to configure the server. Lastly, I ran the following command to start the server:

`sudo ./velociraptor-xyz-linux-amd64 --config server.config.yaml debian server`

Now I can access the web interface!

![[Pasted image 20260904170150.png]]

## Part 4: Deploying Velociraptor Agents

Lastly, I need to deploy Velociraptor agents to all of the Windows VMs in the GOAD environment. They will connect back to my Velociraptor server, which will establish endpoint detection/response.

To begin, I generated an agent for Windows in Velociraptor through the **Build Windows client MSI** section:

![[Pasted image 20260904172459.png]]

 created a file to ship, and I then downloaded the file to ship off to my Windows VMs:

![[Pasted image 20260904172345.png]]

From my Windows VMs, I was able to secure copy the file over from Ubuntu via `scp account@ubuntuserverip:/opt/velociraptor/nameofcreatedinstallfile C:\destinationpathofwindowsbox\`. I ran the MSI from here (just by double-clicking) and navigated to the Velociraptor folder `C:\Program Files\Velociraptor`. I ran `Velociraptor.exe --config client.config.yaml` to install the agent!

Checking my Velociraptor web interface, I am able to verify all of the Windows VMs have connected and are reporting data!

![[Pasted image 20260904182142.png]]

I was able to query the clients and was able to get their client IDs and hostnames:

![[Pasted image 20260904183723.png]]

**This concludes my work for this lab!**