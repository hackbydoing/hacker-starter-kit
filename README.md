<p align="center">
  <img src="vex.webp" alt="Vex — the Fr0stbyt3 hacker teacher" width="240">
</p>

# The Hacker Starter Kit

**The starter kit Vex hands every new student on day one.** These are the real tools the pros use — free, open source, and organized in the order you should learn them. No random tool dumps, no "top 100" noise. Learn one stage at a time and you'll actually know what you're doing.

> 🎓 **Want someone to walk you through these, step by step?** That's what **Hackbydoing** is for — hands-on labs that teach these exact tools in a safe practice network. Start free: **https://hackbydoing.com/free** (185 labs; $9.99/mo unlocks everything).

---

## ⚖️ The One Rule Before You Touch Any of This

> **Only ever use these tools on systems you own, or systems you have written permission to test. Nothing else. Ever.**

Scanning, probing, or cracking into a network that isn't yours isn't "practice" — it's a crime, and it can follow you for life. Every tool below is legal to own and learn; *where you point it* is what makes it legal or not. The safe place to practice is a lab: your own machines, a home lab, or the guided labs at Hackbydoing where breaking things is the whole point and nobody gets hurt.

Learn the tool. Learn the law. Be the hacker the good guys hire.

---

## 🗺️ How to Use This Kit

Work the stages **in order**. Each stage builds on the one before it:

1. **Recon** — find what's there before you touch anything
2. **Web** — understand how websites get attacked (and defended)
3. **Passwords** — how credentials fall, and how to make yours hold
4. **Network & WiFi** — see the traffic, own the airwaves (yours)
5. **Exploitation & Post** — how pros get in and map a network *after* access
6. **Deep Craft** — reverse engineering and memory forensics, the long game

For every tool: what it does in plain words, and the first thing a beginner should do with it. Links go to each tool's **original** repo — credit where it's due.

---

## 1. 🔍 Recon — See Before You Strike

**[nmap](https://github.com/nmap/nmap)** — The port scanner. Asks every door on a machine "are you open, and what's behind you?"
*First move:* scan your own home network and list every device connected to it. You'll be surprised what's there.

**[subfinder](https://github.com/projectdiscovery/subfinder)** — Finds subdomains (mail.example.com, dev.example.com…) that companies forgot they had.
*First move:* run it against a domain you own and count how many subdomains you'd never have found by hand.

**[gobuster](https://github.com/OJ/gobuster)** — Guesses hidden directories and files on a website (/admin, /backup, /old) by trying thousands of common names.
*First move:* point it at a practice site in a lab and find the page that wasn't linked anywhere.

**[ffuf](https://github.com/ffuf/ffuf)** — The faster, more flexible cousin of gobuster — fuzzes URLs, parameters, and headers with wordlists.
*First move:* fuzz a lab site's login parameter and watch how the responses change.

**[SecLists](https://github.com/danielmiessler/SecLists)** — Not a tool — *the* collection of wordlists (passwords, usernames, directories) that half the tools in this kit feed on.
*First move:* download it and open `Passwords/Common-Credentials` — then check none of *your* passwords are in there.

---

## 2. 🌐 Web — Where Most Break-Ins Begin

**[OWASP ZAP](https://github.com/zaproxy/zaproxy)** — A free web security scanner and proxy from OWASP. Sits between your browser and a site and shows you every request.
*First move:* browse a lab site through ZAP and read the traffic — seeing real requests is worth ten tutorials.

**[sqlmap](https://github.com/sqlmapproject/sqlmap)** — Automates finding and exploiting SQL injection, the classic "trick the database into talking" attack.
*First move:* run it against a deliberately vulnerable lab app and watch it pull a table you never typed a query for.

**[Nikto](https://github.com/sullo/nikto)** — Scans web servers for dangerous files, outdated software, and misconfigurations.
*First move:* scan a server you own and fix the first three things it complains about.

**[PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)** — A giant field manual of payloads and bypass techniques for every web flaw, with explanations.
*First move:* pick one vulnerability type (start with XSS) and read its page end to end before touching a tool.

---

## 3. 🔑 Passwords — How Credentials Fall

**[hashcat](https://github.com/hashcat/hashcat)** — The fastest password cracker on Earth. Turns stolen password *hashes* back into passwords using your GPU.
*First move:* hash a password you make up, then crack it with a wordlist + rules and time how long weak ones survive. (Seconds. It's always seconds.)

**[John the Ripper](https://github.com/openwall/john)** — The original password cracker — slower than hashcat on GPUs, smarter out of the box, runs anywhere.
*First move:* run it in single-crack mode on a sample hash file and learn what a "cracked in 0 seconds" password looks like.

**[Hydra](https://github.com/vanhauser-thc/thc-hydra)** — Tries username/password lists against live login services (SSH, FTP, web forms…) — the online guessing tool.
*First move:* in a lab only, attack your own test VM's SSH login with a tiny wordlist and watch the logs light up — then learn how defenders spot it.

---

## 4. 📡 Network & WiFi — Own the Airwaves (Yours)

**[Wireshark](https://github.com/wireshark/wireshark)** — Captures and displays network traffic packet by packet. Not flashy — fundamental. Every pro reads packets.
*First move:* capture your own browsing for 60 seconds, follow one conversation, and find your own data in plain text on an unencrypted site.

**[aircrack-ng](https://github.com/aircrack-ng/aircrack-ng)** — The classic WiFi auditing suite: captures handshakes and cracks weak WiFi passwords.
*First move:* capture the handshake from *your own* router, then crack it offline — the difficulty of that crack *is* your WiFi password's report card.

**[Wifite2](https://github.com/derv82/wifite2)** — Automates aircrack-style WiFi audits end to end. What Vex's students use when learning WiFi in the lab.
*First move:* run its scan-only mode against your neighborhood's airwaves and just *look* at how much your router announces to the street.

**[bettercap](https://github.com/bettercap/bettercap)** — The Swiss-army framework for network attacks and monitoring: recon, sniffing, spoofing, all in one interactive shell.
*First move:* use its network recon module on your home LAN and map every device it finds.

**[Responder](https://github.com/lgandx/Responder)** — Poisons name-resolution requests on Windows networks and harvests password hashes from them. A staple of internal pentests.
*First move:* lab only — run it on a test network, trigger one lookup from a Windows VM, and see how fast a hash lands in your lap.

---

## 5. 💥 Exploitation & Post — After the Door Opens

**[Metasploit Framework](https://github.com/rapid7/metasploit-framework)** — The exploitation platform: thousands of tested exploit modules in one console. The tool every beginner asks about first — and should learn *fifth*.
*First move:* in a lab, exploit a deliberately vulnerable VM (Metasploitable is made for this), then read the module's code to see *why* it worked.

**[impacket](https://github.com/fortra/impacket)** — A Python library of network protocols that half the Windows/Active Directory attack tools are built on.
*First move:* use its `psexec.py` example to log into your own lab Windows box — then study what just happened at the protocol level.

**[NetExec](https://github.com/Pennyw0rth/NetExec)** — The successor to CrackMapExec: sweeps whole networks, tests credentials, and tells you where you have access.
*First move:* run it against your lab range and produce your first real "where can I log in?" map.

**[BloodHound](https://github.com/SpecterOps/BloodHound)** — Maps Active Directory as a graph and shows attack paths — the shortest route from a nobody account to Domain Admin, drawn for you.
*First move:* feed it data from a lab AD and ask it for the shortest path to Domain Admins. The picture teaches more than a chapter of text.

**[PEASS-ng](https://github.com/peass-ng/PEASS-ng)** — LinPEAS and WinPEAS: the privilege-escalation checklists-in-a-script that hunt for every misconfiguration that turns small access into root/SYSTEM.
*First move:* run LinPEAS on a lab Linux box and work through its findings one by one — each red line is a lesson.

---

## 6. 🧠 Deep Craft — The Long Game

**[Ghidra](https://github.com/NationalSecurityAgency/ghidra)** — The NSA's reverse-engineering platform, released free: disassembles programs and decompiles them back toward readable code.
*First move:* load a tiny program you wrote yourself and find your own password check inside it. Seeing your code through a reverser's eyes changes how you write it forever.

**[Volatility 3](https://github.com/volatilityfoundation/volatility3)** — Memory forensics: takes a snapshot of RAM and answers "what was this machine *doing*?" — processes, connections, injected code.
*First move:* capture a memory image of a lab VM and list the processes and network connections Volatility pulls out of thin air.

---

## 🎓 Learn Them Properly

Reading about tools isn't learning them. At **Hackbydoing**, Vex walks you through these tools hands-on — every attack paired with how it works, how to spot it, and how to stop it, all inside a safe practice network where you're allowed to break things.

- **Free account** — starter labs + the full Cybersecurity Checklist: **https://hackbydoing.com/free**
- **Membership ($9.99/mo)** — all 185 labs, every course, new material added daily

**Learn by doing. Master the craft.**

---

*All tools listed are the work of their respective authors and communities, linked to their original repositories. This kit is a learning path, not a distribution — download each tool from its own repo. Use everything here legally and ethically: your systems, your lab, or written permission. Nothing else.*
