# Task 1 – Lab Setup (Kali + Metasploitable)

This is my basic cyber lab for the internship: Kali Linux as the attacker, Metasploitable2 as the target, and Wireshark to watch traffic. A short video shows everything working

## What I set up
- Kali Linux in VirtualBox. I can open a terminal and start Metasploit (msf6 banner shows) 
- Metasploitable2 VM boots and logs in with the default account 
- Wireshark captures live packets 

## Proof (screenshots)
- Kali desktop running in VirtualBox.
- Metasploitable2 login screen after signing in.
- Wireshark live capture window with packets.
- Metasploit splash screen on Kali.

## How to repeat
1. Make two VMs in VirtualBox: Kali and Metasploitable2 on the same network.
2. In Kali, run `msfconsole` and open Wireshark to see traffic.
3. Keep Metasploitable2 running so Kali can reach it for later tasks.

