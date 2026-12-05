# Power is Power

> This labs will provide me with practical experience in post-exploitation privilege escalation techniques in Windows environments. Students start with initial access via a reverse shell or web shell, and progressively work through enumeration, privilege escalation using SeImpersonatePrivilege, hash dumping with mimikatz, and performing pass-the-hash attacks.

> Using the Game of Active Directory (GOAD) as the target lab environment, Iwill learn how real-world attackers exploit misconfigurations, abuse Windows privileges, and pivot within a domain. The lab combines offensive techniques with forensic and detection insights to promote attacker–defender thinking.

## Exploiting SeImpersonatePrivilege to Gain SYSTEM Access

SeImpersonatePrivilege is a Windows privilege that allows processes act as other users following authentication via a connection or token. Threat actors could take advantage of this privilege to escalate privileges and access systems with full escalation that is not intended.

To begin this lab, I started a netcat listener on my Kali VM:

<img width="512" height="177" alt="image" src="https://github.com/user-attachments/assets/0261cd32-e7b3-4649-99a5-994075438dc3" />

I then used the `revshell.ps1` file to begin my reverse shell, as was done in the previous lab.