# Hunting Insider Threats and RATs!

> In this lab, I will gain hands-on experience with **Quasar** RAT, an open-source Remote Access Trojan (RAT). I will learn how to install, configure, and use Quasar RAT to simulate a real-world attack, performing various actions on a victim machine. Afterward, I will switch to a defender role and investigate the attack using Sysmon and Velociraptor to detect and analyze malicious activities.

## Setting Up and Configuring the QuasarRAT

On my Threat Actor's Machine (DC01 in my case), I downloaded **QuasarRAT** from Github and followed the configuration steps from [Getting Started](https://github.com/quasar/Quasar/wiki/Getting-Started). After this process, I downloaded the payload to my victim Windows system (Win11) by copying it over via Google Drive. After transferring `qrat.exe` to my victim, I executed it with regular permissions, not as an administrator. Going back to my threat actor, I can see that the victim now appears as an active session!

<img width="1257" height="303" alt="image" src="https://github.com/user-attachments/assets/f937c2aa-f783-4065-a408-9a29c20b634c" />

## Performing Remote Actions

Once connected, I can explore **QuasarRAT's functionalities** by playing around with the RAT! I first cleaned up my victim's Sysmon events.

### Uploading Files to the Victim

On the Threat Actor's VM, I used the `File Manager` through Quasar to upload a file to `C:\Users\Public\Documents`:

<img width="995" height="417" alt="image" src="https://github.com/user-attachments/assets/5cd96abd-754f-4514-8720-c54bdcec5e20" />

I could then see that the upload was in progress on my victim, as well as successful!

<img width="402" height="133" alt="image" src="https://github.com/user-attachments/assets/f1070389-29b7-4da5-acbc-b479df533852" />

<img width="569" height="216" alt="image" src="https://github.com/user-attachments/assets/d084451e-889f-48db-a5a4-67ea5450f44a" />

### Trolling the Victim

I sent a message box to the victim:

<img width="819" height="311" alt="image" src="https://github.com/user-attachments/assets/1af53763-1b82-4ac1-b038-1cf0e12966f3" />

<img width="853" height="390" alt="image" src="https://github.com/user-attachments/assets/8bf6c22e-e6b0-4ef8-939b-4dc1779141ac" />

On my victim machine:

<img width="201" height="157" alt="image" src="https://github.com/user-attachments/assets/73aae647-6095-4392-a851-2e038a622e4a" />

### Opening a Website

I redirected the victim's browser to the Champlain site:

<img width="960" height="302" alt="image" src="https://github.com/user-attachments/assets/ccc57509-f17f-45d3-8f8c-13170445d9b6" />

<img width="858" height="311" alt="image" src="https://github.com/user-attachments/assets/77c4d3fa-5dd0-45a7-932d-dfb1712bfd94" />

On my victim:

<img width="742" height="236" alt="image" src="https://github.com/user-attachments/assets/9206f2fd-df4e-414b-8160-66e9d47f3906" />

### Changing the Desktop Background

I created an image to utilize as a desktop background via Paint on my threat actor machine. I then uploaded the image to be used as their background:

<img width="926" height="355" alt="image" src="https://github.com/user-attachments/assets/066cffa0-3f96-4929-8d42-1e335135e922" />

I then set it as the background!

<img width="1679" height="950" alt="image" src="https://github.com/user-attachments/assets/fae85690-5dee-44ee-a668-8d0d1da88456" />

yeah... perfect.

### Dropping a Desktop Message

I created a simple text file named `README.txt` and uploaded it to the victim's desktop:

<img width="963" height="399" alt="image" src="https://github.com/user-attachments/assets/562e7fe3-a9fc-4beb-bbeb-3521f097fbc5" />

<img width="554" height="243" alt="image" src="https://github.com/user-attachments/assets/7e5e7bed-b928-4ca1-bc21-d83142d12d49" />

### Monitoring the Victim

I enabled Keylogger and typed passwords on the victim's machine:

<img width="1024" height="321" alt="image" src="https://github.com/user-attachments/assets/cf9c5be0-78af-4e74-9ba8-dfc3a236738f" />

<img width="1159" height="466" alt="image" src="https://github.com/user-attachments/assets/48b7dbe9-ad17-4041-9ef7-f76c572609ec" />

Next, I utilized the **Remote Desktop** to observe activity:

<img width="1177" height="855" alt="image" src="https://github.com/user-attachments/assets/1af40104-b516-41fd-bba1-61963ff343ed" />

> terrifying!!

### Process Control

On the victim machine, I opened an instance of notepad. From Quasar, I terminated the process:

<img width="598" height="368" alt="image" src="https://github.com/user-attachments/assets/4a77a2fa-fd13-40d7-b400-56d89b4ef041" />

### Open Remote CMD

I executed the following commands:

<img width="692" height="353" alt="image" src="https://github.com/user-attachments/assets/37d87077-cd61-48ef-b024-1448ca40fa66" />

<img width="291" height="196" alt="image" src="https://github.com/user-attachments/assets/4a409f52-c471-4f60-ac20-cb34cf95e6b6" />

### Attempt Privilege Escalation

I lastly used the `Client Management -> Elevate Client Permissions` to elevate my privileges to admin:

<img width="847" height="397" alt="image" src="https://github.com/user-attachments/assets/de8a3b26-ef0d-45eb-a62c-9bf38fb0aae0" />

## Hunting QuasarRAT with Sysmon

Now, I will be switching to the Threat Hunter role. First, I found evidence that proves the threat actor uploaded files to `C:\Users\Public\Documents`. I was able to find this via Sysmon:

<img width="726" height="317" alt="image" src="https://github.com/user-attachments/assets/5d2e1074-5ee1-44a2-bf9c-9cb8ae5a89e5" />

Next, I found logs for the sent Message Box. It does not necessarily show any specific logs signifying the message box, but this is the network connection that is created following the message box being sent, including the IP address of the Threat Actor.

<img width="932" height="473" alt="image" src="https://github.com/user-attachments/assets/b7cd7d47-096f-4a7b-8767-b2759acd97a5" />

Next was for the image upload to for the Desktop Background. Through my Quasar process, I was not able to change the background from there, I had to do it manually after a file upload. Below shows the evidence of the file upload:

<img width="714" height="320" alt="image" src="https://github.com/user-attachments/assets/5679dd58-5687-4558-9809-b00433986701" />

Below shows the logs from adding a desktop message as a text file (the README.txt file):

<img width="713" height="317" alt="image" src="https://github.com/user-attachments/assets/1a77636e-c8a6-45a0-8902-75babd8e3f56" />

Now, to find evidence that the keylogger was enabled. Since my Velociraptor was not functional after the previous lab, I was unfortunately unable to find any evidence of the keylogger being active except for Quasar notifying when logs were requested or accessed:

<img width="504" height="166" alt="image" src="https://github.com/user-attachments/assets/f7e87cf6-fe8c-473f-852a-bcb7ba71b59d" />

For a confirmation of Remote Desktop activity, I was able to see the session begin via a notification:

<img width="507" height="160" alt="image" src="https://github.com/user-attachments/assets/08a0ee75-d47d-4fcd-b28d-9ff6bdb72ae8" />

I was able to see these logs pertaining to process termination on the victim machine:

<img width="1026" height="508" alt="image" src="https://github.com/user-attachments/assets/48ce9707-bef0-4401-aaeb-6166cee20425" />

Below shows evidence of a new user account being created, as well as being able to escalate their privileges:

<img width="984" height="396" alt="image" src="https://github.com/user-attachments/assets/63f7ddf1-436e-4ab3-a0bd-7d5de6ce0433" />

<img width="804" height="417" alt="image" src="https://github.com/user-attachments/assets/12bcd883-0d0b-4548-ae99-4f04011d7e45" />

Lastly, I looked for evidence showing privilege escalation from the threat actor. Same as the keylogger, I was not able to find such evidence just through Sysmon. This shows me the capabilities of Sysmon alone aren't enough for monitoring on a system.

**This concludes my work for this lab!**

## Reflection

I really enjoyed this lab, I think it is one of my favorites so far! While it was relatively straightforward, I found it extremely informative in several aspects. Firstly, it was nice to get experience with a RAT such as Quasar, and I was very surprised by all of its capabilities with one simple process execution. I am curious how difficult it would be to obfuscate this process like we have done in the past, as well as hide the notifications that appear during certain events created by the threat actor. Another thing I have learned about this lab was the significance of utilizing multiple monitoring tools, such as Sysmon, Event Logs, and Velociraptor. I did not have the ability to utilize Velociraptor due to it breaking a few labs ago. While I was trying to acquire evidence for the final part of this lab, I was unable to find evidence for some components. I believe with the presence of more monitoring tools, I would be able to catch more evidence. In a real life scenario, I would ensure that I have multiple facets of monitoring configured and operational.