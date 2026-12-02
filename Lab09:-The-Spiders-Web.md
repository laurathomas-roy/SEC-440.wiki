# The Spiders Web - Deploying and Detecting Webshells and Backdoors

> In this lab, I will step into the role of a Threat Hunter tasked with detecting and analyzing malicious activity using Sysmon logs. The scenario centers around a compromised web server where an attacker uploads a WebShell and then leverages it to establish a PowerShell reverse shell. I will reconfigure Sysmon to improve visibility into process execution, file creation, and network connections, then correlate events to uncover attacker behaviors. This lab mimics real-world intrusion tactics and shows how defenders can use endpoint telemetry to identify signs of web exploitation, lateral movement preparation, and persistence mechanisms.

## Reconfiguring Sysmon to Monitor Process Execution + File Creation

Beginning this lab on the Threat Hunter Machine (DC01), I made sure that the **Process Creation** (Event ID 1) and **File Creation** (Event ID 11) events were in my sysmon config:

<img width="616" height="110" alt="image" src="https://github.com/user-attachments/assets/d63ec1b0-2a94-43d2-8c7a-767a1330e5f1" />

<img width="597" height="112" alt="image" src="https://github.com/user-attachments/assets/8167169e-0a88-451c-ab9f-7bab02aad582" />

To save and apply the new rules, I ran the following command:

<img width="871" height="303" alt="image" src="https://github.com/user-attachments/assets/d927b8da-d818-4579-a773-fab9a6536a5d" />

### Expectations and Hunting Tips

I expect to see logs with my newly edited configuration in the following ways:

* For Event ID 1, I will be able to see if the user starts **cmd.exe** or **powershell.exe**. As well as this, I will be able to see the full command line process argument (eg. **cmd.exe /c whoami**). Lastly, I will be able to spot the parent process.

* For Event ID 11, I will be able to see creation events for **.aspx** files (Webshells) when they are copied or dropped into **C:\inetpub\wwwroot**. As well as this, the full file path will be captured, as well as user context (eg. IUSR, Network Service, or attacker user).

For hunting purposes, I will be able to correlate these event types. A likely exploitation sequence is as such:

**Event ID 11:** WebShell file dropped by -> **Event ID 1:** Web server process (eg. **w3wp.exe) starts **cmd.exe** using that shell.

## Detecting WebShell Activity Using Sysmon

On the Threat Actor's Machine (Kali), I want to explore the available services running on the target (SRV02). I ran an nmap port scan against the SRV02 server with the following command:

<img width="718" height="184" alt="image" src="https://github.com/user-attachments/assets/0ad87570-696b-4fcf-812e-098d98482652" />

From this, an output file was created. I was able to find out that