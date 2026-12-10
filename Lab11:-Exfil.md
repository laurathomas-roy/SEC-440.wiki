# "The Raven Files" - Exfiltrating Secrets from the Kingdom

> In this lab, I will simulate a real-world scenario where a threat actor exfiltrates data from a compromised Windows host using DNS queries. The attacker encodes each word of a classified file into hexadecimal and transmits them as subdomain queries to a domain under their control (hosted on a Kali Linux system). On the blue team side, I will use traffic analysis tools like Zeek, Wireshark, or tshark to detect and reconstruct the exfiltrated message, enhancing their visibility into stealthy data leaks. This lab focuses on both the attack simulation and the forensic investigation, giving me hands-on experience in offensive techniques and defensive detection.

## Simulating DNS Exfiltration from Windows

For this lab, I will be using Kali for my Threat Actor system, Ubuntu for my Threat Hunter system, and DC01 for the Victim. I will be using the  same traffic to play the role of the threat actor capturing the traffic and also the threat hunter using the traffic to check what is going on.

First, I ran Zeek on my Ubuntu VM (via Kali through SSH):

<img width="591" height="196" alt="image" src="https://github.com/user-attachments/assets/e7b04d41-6d95-43f7-a603-dd7cebea8ac9" />

On my victim machine, I created a secret file simulating classified data:

<img width="523" height="175" alt="image" src="https://github.com/user-attachments/assets/d212b7c3-ba4e-41bc-943a-a994ff88a42c" />

Now, I will convert the file to hex to be sent over the network as hexadecimal numbers and not clear data:

<img width="791" height="51" alt="image" src="https://github.com/user-attachments/assets/d1bf1e83-7c51-4291-9bf7-59425e8171c6" />

I can now see both documents present:)

<img width="580" height="47" alt="image" src="https://github.com/user-attachments/assets/c1b2ca3e-4338-4590-beb7-3140d7307778" />

Now, I will be using nslookip to perform DNS lookups using the data I want to exfiltrate to a remote location:

<img width="567" height="100" alt="image" src="https://github.com/user-attachments/assets/fc9d90dd-cfb3-48ff-8f4f-b116bb9f7f80" />

## Detection with tshark/Zeek (Hunter Side)

On my Kali VM, I began hunting! First, I extracted DNS queries with `tshark`:

<img width="622" height="153" alt="image" src="https://github.com/user-attachments/assets/e50e0db5-977f-42f0-bff2-4d9e3a0bcc82" />

<img width="512" height="132" alt="image" src="https://github.com/user-attachments/assets/ae82fc2c-af83-4b8c-9672-c3d949b8da1e" />

Then, I reconstructed the hex file with the following command:

<img width="619" height="98" alt="image" src="https://github.com/user-attachments/assets/7d3b80fb-09c5-49fd-8d8d-b5122758c558" />

I was able to see the recovered hex file:

<img width="353" height="154" alt="image" src="https://github.com/user-attachments/assets/24f1f935-8d48-48a7-b543-ebb4803b3e98" />

Then, I converted this hex back into the original message!

<img width="505" height="50" alt="image" src="https://github.com/user-attachments/assets/292981da-50e5-4cb8-a1e0-1d0a8c5f8c24" />

> NOTE: I was a bit concerned about my initial DNS queries from DC01, as I was receiving a lot of DNS requests timing out. For this reason, I stopped the command early and continued with the lab to see if I was running into errors. This looks like the suspected outcome however, and I only received part of the message!

## Analyze with Zeek

Since Zeek generates `dns.log` automatically, I can check it out for DNS activity! From the activity, I was able to find suspicious behavior through the fact that the majority of the DNS activity came from my remotesrv in a short time frame.

<img width="1182" height="549" alt="image" src="https://github.com/user-attachments/assets/2779c9f5-87b1-4f07-b573-1c20ec3151c2" />

**this concludes my work for this lab!**

## Reflection

This lab was super fun! I am still a little bit confused on how it worked, however, as my DNS requests via my command returned errors/timed out. However, it was still very intriguing to see the product through a method I've never seen before! I liked examining this lab with different hats: the threat actor, the threat hunter, and the victim. It felt more realistic to me, as this seems like something that I could examine from a blue team perspective in the future without actually being on the victim machine. It makes me wonder if there is any way to integrate networking rules and queries into a SIEM solution.