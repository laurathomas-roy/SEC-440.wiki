# The Spiders Web - Deploying and Detecting Webshells and Backdoors

> In this lab, I will step into the role of a Threat Hunter tasked with detecting and analyzing malicious activity using Sysmon logs. The scenario centers around a compromised web server where an attacker uploads a WebShell and then leverages it to establish a PowerShell reverse shell. I will reconfigure Sysmon to improve visibility into process execution, file creation, and network connections, then correlate events to uncover attacker behaviors. This lab mimics real-world intrusion tactics and shows how defenders can use endpoint telemetry to identify signs of web exploitation, lateral movement preparation, and persistence mechanisms.

## Reconfiguring Sysmon to Monitor Process Execution + File Creation

Beginning this lab on the Threat Hunter Machine (