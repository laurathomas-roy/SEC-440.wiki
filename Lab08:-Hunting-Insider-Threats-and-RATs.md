# Hunting Insider Threats and RATs!

> In this lab, I will gain hands-on experience with **Quasar** RAT, an open-source Remote Access Trojan (RAT). I will learn how to install, configure, and use Quasar RAT to simulate a real-world attack, performing various actions on a victim machine. Afterward, I will switch to a defender role and investigate the attack using Sysmon and Velociraptor to detect and analyze malicious activities.

## Setting Up and Configuring the QuasarRAT

On my Threat Actor's Machine (DC01 in my case), I downloaded **QuasarRAT** from Github and followed the configuration steps from [Getting Started](https://github.com/quasar/Quasar/wiki/Getting-Started). After this process, I downloaded the payload to my victim Windows system (Win11) by copying it over via Google Drive. After transferring `qrat.exe` to my victim, I executed it with regular permissions, not as an administrator.