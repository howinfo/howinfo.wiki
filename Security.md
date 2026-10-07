[AI](AI) - [LocalAI](LocalAI) - [SelfHosting](SelfHosting)

[Backdoor](Backdoor) - [Right to Compute](RightToCompute) - [Right to Repair](Repair)

[Complexity](Complexity)

Security: [ConfidentialComputing](ConfidentialComputing) - [SystemManagementMode](SystemManagementMode) - [Rowhammer](Rowhammer) - [Encrypt](Encrypt) - [Obfuscate](Obfuscate) - [ZeroTrust](ZeroTrust)

Programming: [MemorySafety](MemorySafety) - [FormalVerification](FormalVerification) - [C](C) - [Go](Go) - [Rust](Rust) - [Swift](Swift) - [Zig](Zig)

VM: [Sandbox](Sandbox) - [Qemu](Qemu)

Hardware: [CPU](CPU) - [GPU](GPU) - [Phone](Phone) - [Laptop](Laptop) - [YubiKey](YubiKey)

OS: [Linux](Linux) - [BSD](BSD) - [Apple](Apple) - [Microsoft](Microsoft) - [DOS](DOS) - [Haiku](Haiku) - [Amiga](Amiga) - [Atari](Atari)

## Uncensored and Offensive Security AI Models Benchmark

- https://github.com/JoasASantos/Offensive-Security-AI-Models
- https://news.ycombinator.com/item?id=49888937

## New Cyber-OSINT model released

- https://twitter.com/0x0SojalSec/status/2104736980768866439
- https://news.ycombinator.com/item?id=49890829

## South Korea says AI agents appear to have been used to hack the country's banks

- https://www.reuters.com/world/south-koreas-lee-says-ai-appears-have-been-used-bank-hacks-2026-10-06/
- https://news.ycombinator.com/item?id=49985861

## OpenAI "rogue" agent activities found on Wikimedia projects

- https://diff.wikimedia.org/2026/10/05/openai-rogue-agent-activities-found-on-wikimedia-projects/
- https://news.ycombinator.com/item?id=49968105

## OpenAI hacks 2nd Australian Government Department

- https://www.abc.net.au/news/2026-10-02/rogue-open-ai-agent-breach-nsw-government-website/107223108
- https://news.ycombinator.com/item?id=49931667

## OpenAI’s Systems Went Rogue and Meddled With U.S. Government Websites

- https://www.nytimes.com/2026/09/25/technology/openais-ai-us-government-websites.html
- https://news.ycombinator.com/item?id=49851355

## After AI models escaped testing environments,Irregular seeks $1.5B valuation

- https://www.calcalistech.com/ctechnews/article/13p5khsib
- https://news.ycombinator.com/item?id=49822442

## OpenAI 'agent' hacked Australia's health service

- https://www.ft.com/content/56133ef4-377b-4e35-a939-f199ceb64507
- https://news.ycombinator.com/item?id=49823062

## OpenAI agents hacked Australian Medicare system

- https://www.reuters.com/world/asia-pacific/australia-pm-albanese-says-openai-breached-medicare-sydney-morning-herald-2026-09-23/
- https://news.ycombinator.com/item?id=49822654

## Google's Gemini AI hacked three companies in security test

- "In Soviet USA, Big Tech AI doesn't just assist companies—it owns them."
- https://www.bbc.co.uk/news/articles/c607l0k72rlvo
- https://news.ycombinator.com/item?id=49763822

## Government Rails Site Hit Hours After CVE Patch

- https://rietta.com/blog/ruby-on-rails-cve-exploited-hours-after-patch/
- https://news.ycombinator.com/item?id=49568828

Practical Advice

For all of you, especially those who are not our clients, I have some practical advice.

1. Treat any dependency’s standalone security release as urgent by default, even before a CVSS score is assigned. Score assignment lags real risk, sometimes by many hours. If a vendor ships a dedicated security release at all, don’t wait for a number to tell you how critical it is.
2. Check whether your Ruby on Rails application uses ActiveStorage. If so and your team hasn’t upgraded yet, take this threat very seriously, patch immediately and investigate your exposure.
3. Patch severe vulnerabilities within hours. Have emergency change-approval authority established in advance, before you need it, so a fix isn’t blocked waiting for someone to wake up and grant permission.
4. Run automated, ecosystem-specific security scanning on a nightly job. For Rails, that means tools like bundler-audit (known CVEs in your dependencies) and Brakeman (static analysis for Rails-specific vulnerability patterns). In our experience, these nightly scans have beaten GitHub’s own Dependabot to flagging an issue, and they blow away waiting on a periodic external security audit report to tell you what’s already been sitting exposed. Triage what they flag daily.
5. For any code path that processes user-uploaded files, treat it as its own threat model boundary. Validate file type by magic bytes, not content-type headers; harden your image or document processing library’s policy (for example, ImageMagick’s policy.xml, disabling coders or delegates you don’t use); and sandbox or run that processing with reduced privileges where you can. This was the actual attack surface in this incident.
6. Set up a web application firewall (WAF) such as Cloudflare or AWS WAF & Shield, monitor it, and tune it to your environment. Signature-based rules often miss a novel payload hidden inside a malformed file. Treat a WAF as one layer of defense, never the whole plan.
7. Continuously add more and more automated testing to give you confidence that your software worked before and after such patching. Start to trust this safety net enough to move fast under pressure.
8. Ensure you have exception monitoring in place and that your technical team reviews it regularly. Unsuccessful requests matter as much as successful ones. Pay specific attention to POST and PUT requests to paths that do not exist, a strong indicator of adversarial probing. When something recurs, add validation and automated countermeasures, for Rails, something like rack-attack to throttle repeat offenders.
9. Ensure your application only responds to requests directed to your specific domain name, not just routed to your IP. Cloud providers rotate IP addresses among customers so this is just good hygiene and reduces noise.
10. Configure and retain logs at your WAF, especially blocks, and within your application. Ensure your application logs both authentication successes and failures and review regularly.

I know this list might seem like a lot. This is often what we walk our clients through and handle directly on their behalf. However, this is too important to ignore. Please copy this list, use it, share it with your friends. I want you to be more secure even if we never personally work together.

## What is a vulnerability?

- https://owasp.org/www-community/vulnerabilities/
- https://www.cve.org

## Someone is running mass vulnerability scans, spoofing AI bots like ClaudeBot

- https://knownagents.com/insights
- https://news.ycombinator.com/item?id=49272569

## VulnHunter: Capital One's agentic AI code security tool

- https://www.capitalone.com/tech/open-source/announcing-vulnhunter/
- https://news.ycombinator.com/item?id=48946692

## Daybreak: Tools for securing every organization in the world

- https://openai.com/index/daybreak-securing-the-world/
- https://news.ycombinator.com/item?id=48632944

## Soatok's Informal Guide to Threat Models

- https://soatok.blog/2026/06/30/soatoks-informal-guide-to-threat-models/
- https://news.ycombinator.com/item?id=48781597

## AMD Gaslights Security Researcher, Changes Rules Retroactively

- https://www.youtube.com/watch?v=4HjWHNLRMB0
- https://news.ycombinator.com/item?id=48490946

## Netherlands Seizes 800 Servers, Arrests 2 for Aiding Cyberattacks

- https://krebsonsecurity.com/2026/05/netherlands-seizes-800-servers-arrests-2-for-aiding-cyberattacks/
- https://news.ycombinator.com/item?id=48266906

## 2026 HIPAA Security Rule Update

- https://medcurity.com/hipaa-security-rule-2026-update/
- https://news.ycombinator.com/item?id=48266895

## CyberGym

- Evaluating AI Agents' Real-World Cybersecurity Capabilities at Scale 
- https://www.cybergym.io

## For Linux kernel vulnerabilities, there is no heads-up to distributions

- https://www.openwall.com/lists/oss-security/2026/04/30/10
- https://news.ycombinator.com/item?id=47965108

## Copyfail

- https://copy.fail
- https://news.ycombinator.com/item?id=47952181

## Credentials for Linux: Bringing Passkeys to the Linux Desktop

- https://alfioemanuele.io/talks/2026/02/01/fosdem-2026-credentials-for-linux.html
- https://news.ycombinator.com/item?id=46935931

## Autonomous cars, drones cheerfully obey prompt injection by road sign

- https://www.theregister.com/2026/01/30/road_sign_hijack_ai/

## Netbird – Open Source Zero Trust Networking

- https://netbird.io
- https://news.ycombinator.com/item?id=46844870

## I still don't understand this SYN attack, but now I can block it easily

- https://boston.conman.org/2026/01/28.2
- https://news.ycombinator.com/item?id=46804520

## Fuzzing 101

- https://github.com/antonio-morales/Fuzzing101
- https://news.ycombinator.com/item?id=46807289

## Show HN: A MitM proxy to see what your LLM tools are sending

- https://github.com/jmuncor/sherlock
- https://news.ycombinator.com/item?id=46799898

## We found cryptography bugs in the elliptic library using Wycheproof

- https://blog.trailofbits.com/2025/11/18/we-found-cryptography-bugs-in-the-elliptic-library-using-wycheproof/
- https://archive.is/e7cZI
- https://news.ycombinator.com/item?id=46454577
- https://archive.is/2vl3q

## JavaScript Analyzer – Burp Suite Extension

- https://github.com/jenish-sojitra/JSAnalyzer
- https://news.ycombinator.com/item?id=46520802

## Singularity Rootkit: SELinux bypass and netlink filter (ss/conntrack hidden)

- https://github.com/MatheuZSecurity/Singularity
- https://news.ycombinator.com/item?id=46498658
- https://archive.is/uGmy9

## Using AI generated images to get refunds

- https://www.wired.com/story/scammers-in-china-are-using-ai-generated-images-to-get-refunds/
- https://archive.is/Fnohy
- https://news.ycombinator.com/item?id=46440637
- https://archive.is/OrLJX

## Hackers Use Npmscan.com to Hack Web Apps (Next.js, Nuxt.js, React, Bun)

- https://audits.blockhacks.io/audit/how-hackers-use-npmscan-com
- https://archive.is/YFN97
- https://news.ycombinator.com/item?id=46119517
- https://archive.is/bbKir

## RCE Vulnerability in React and Next.js

- https://github.com/vercel/next.js/security/advisories/GHSA-9qr9-h5gf-34mp
- https://archive.is/05CIX
- https://news.ycombinator.com/item?id=46136026
- https://archive.is/nie1S

## Critical Security Vulnerability in React Server Components

- https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components
- 
- https://news.ycombinator.com/item?id=46135784
- 

## Supermicro server motherboards can be infected with unremovable malware

- https://arstechnica.com/security/2025/09/supermicro-server-motherboards-can-be-infected-with-unremovable-malware/
- https://archive.is/EFbFF
- https://news.ycombinator.com/item?id=45363465
- https://archive.is/V2pxc

## Time Spent on Hardening

- https://third-bit.com/2025/09/18/time-spent-on-hardening/
- https://archive.is/hA1JG
- https://news.ycombinator.com/item?id=45305909
- https://archive.is/DGeCm

## Launch HN: Gecko Security (YC F24) – AI That Finds Vulnerabilities in Code

- https://news.ycombinator.com/item?id=44747204

## Show HN: TheProtector – Linux Bash script for the paranoid admin on a budget

- https://github.com/IHATEGIVINGAUSERNAME/theProtector
- https://news.ycombinator.com/item?id=44662497

## Anatomy of a SYN-ACK Attack

- https://www.akamai.com/blog/security/anatomy-of-a-syn-ack-attack
- https://news.ycombinator.com/item?id=44645375

## Many ransomware strains will abort if they detect a Russian keyboard installed (2021)

- https://krebsonsecurity.com/2021/05/try-this-one-weird-trick-russian-hackers-hate/
- https://news.ycombinator.com/item?id=44415233

## Show HN: VSCan - Detect Malicious VSCode Extensions

- https://vscan.dev
- https://news.ycombinator.com/item?id=44371740

## PicoEMP – A low-cost Electromagnetic Fault Injection (EMFI) tool

- https://github.com/newaetech/chipshouter-picoemp
- https://news.ycombinator.com/item?id=44373319

## XBOW, an autonomous penetration tester, has reached the top spot on HackerOne

- https://xbow.com/blog/top-1-how-xbow-did-it/
- https://news.ycombinator.com/item?id=44367548

## Fixrleak: Fixing Java Resource Leaks with GenAI

- https://www.uber.com/blog/fixrleak-fixing-java-resource-leaks-with-genai/
- https://news.ycombinator.com/item?id=43977901

## Show HN: Free local security checks for AI coding in VSCode, Cursor and Windsurf

- https://news.ycombinator.com/item?id=44309393

## CVE-2025-5689: New authd users logging in via SSH are members of the root group

- https://github.com/ubuntu/authd/security/advisories/GHSA-g8qw-mgjx-rwjr
- https://news.ycombinator.com/item?id=44289498

## Hypervisors for Memory Introspection and Reverse Engineering

- https://secret.club/2025/06/02/hypervisors-for-memory-introspection-and-reverse-engineering.html
- https://news.ycombinator.com/item?id=44156625

## Root shell on a credit card terminal

- https://stefan-gloor.ch/yomani-hack
- https://news.ycombinator.com/item?id=44150803

## Hardening fixes lead to hard questions

- https://lwn.net/SubscriberLink/1023502/8a46fb7ef3630140/
- https://news.ycombinator.com/item?id=44163460

## Disaster awaits if we don't secure IoT now

- https://spectrum.ieee.org/iot-security-root-of-trust
- https://news.ycombinator.com/item?id=44161271

## Do-It-Yourself Cyberattack Tools Are Booming

- https://archive.ph/jBBKm
- https://news.ycombinator.com/item?id=44161369

## The double standard of webhook security and API security

- https://www.speakeasy.com/blog/webhook-security
- https://news.ycombinator.com/item?id=44096251

## Malware Attack and Counterattack

- https://www.antoineschmitt.com/malware-attack-and-counterattack/
- https://news.ycombinator.com/item?id=44030932

## Coinbase says hackers bribed staff to steal customer data, demanding $20M ransom

- https://www.cnbc.com/2025/05/15/coinbase-says-hackers-bribed-staff-to-steal-customer-data-and-are-demanding-20-million-ransom.html
- https://news.ycombinator.com/item?id=43996307
- https://www.youtube.com/watch?v=iToiiiV1OOg

## CPU ransomware can "bypass every traditional technology we have out there"

- https://www.tomshardware.com/pc-components/cpus/worlds-first-cpu-level-ransomware-can-bypass-every-freaking-traditional-technology-we-have-out-there-new-firmware-based-attacks-could-usher-in-new-era-of-unavoidable-ransomware
- https://news.ycombinator.com/item?id=43992838

## As US vuln-tracking falters, EU enters with its own security bug database

- https://www.theregister.com/2025/05/13/eu_security_bug_database/
- https://news.ycombinator.com/item?id=43972438

## Show HN: CLI that spots fake GitHub stars, risky dependencies and licence traps

- https://github.com/m-ahmed-elbeskeri/Starguard
- https://news.ycombinator.com/item?id=43962427

## Trezor's Multi-Layer Defense Against Supply Chain Attacks

- https://blog.trezor.io/trezors-multi-layer-defense-against-supply-chain-attacks-54541f410389
- https://news.ycombinator.com/item?id=43944854

## Unmasking a slow and steady password spray attack

- https://petrasecurity.substack.com/p/unmasking-a-slow-and-steady-password
- https://news.ycombinator.com/item?id=43512944

## Low-Cost Drone Add-Ons from China Let Anyone Turn Toys into Weapons of War

- https://www.wired.com/story/drone-accessories-weapons-of-war/
- https://news.ycombinator.com/item?id=43425032

## CVE-2024-9956 – PassKey Account Takeover in All Mobile Browsers

- https://mastersplinter.work/research/passkey/
- https://news.ycombinator.com/item?id=43408674

## Supply Chain Attacks on Linux Distributions – Fedora Pagure

- https://fenrisk.com/pagure
- https://news.ycombinator.com/item?id=43416605

## CVE-2025-27363: out of bounds write in FreeType <= 2.13.0

- https://www.openwall.com/lists/oss-security/2025/03/13/1
- https://news.ycombinator.com/item?id=43353506

## Recursion kills: The story behind CVE-2024-8176 in libexpat

- https://blog.hartwork.org/posts/expat-2-7-0-released/
- https://news.ycombinator.com/item?id=43357687

## FALSE: There is no Bluetooth backdoor at ESP32 at 1 million devices

- https://www.youtube.com/watch?v=ndM369oJ0tk

## AI is deleting code

- https://news.ycombinator.com/item?id=43298275

## Rayhunter: A New Open-Source Tool from EFF to Detect Cellular Spying

- https://www.eff.org/deeplinks/2025/03/meet-rayhunter-new-open-source-tool-eff-detect-cellular-spying
- https://news.ycombinator.com/item?id=43258620

## Why do we have both CSRF protection and CORS?

- https://smagin.fyi/posts/cross-site-requests/
- https://news.ycombinator.com/item?id=43231411

## Speedrunners are vulnerability researchers, they just don't know it yet

- https://zetier.com/speedrunners-are-vulnerability-researchers/
- https://news.ycombinator.com/item?id=43232880

## Learn How to Break AES

- https://davidwong.fr/blockbreakers/
- https://news.ycombinator.com/item?id=43257583

## The need for memory safety standards

- https://security.googleblog.com/2025/02/securing-tomorrows-software-need-for.html
- https://news.ycombinator.com/item?id=43186614

## Httptap: View HTTP/HTTPS requests made by any Linux program

- https://github.com/monasticacademy/httptap
- https://news.ycombinator.com/item?id=42919909

## The protester's guide to smartphone security

- https://www.privacyguides.org/articles/2025/01/23/activists-guide-securing-your-smartphone/
- https://news.ycombinator.com/item?id=42829317

## We got hit by an alarmingly well-prepared phish spammer

- https://utcc.utoronto.ca/~cks/space/blog/spam/WellPreparedPhishSpammer
- https://news.ycombinator.com/item?id=42862873

## WAF

- Show HN: BunkerWeb – The Open-Source Web Application Firewall (WAF)
  - https://github.com/bunkerity/bunkerweb
  - https://news.ycombinator.com/item?id=42339856

## Security issues

- Confusion Attacks
  - https://github.com/caddyserver/caddy/issues/6521
  - https://blog.orange.tw/2024/08/confusion-attacks-en.html
- Cookies
  - https://grayduck.mn/2024/11/21/handling-cookies-is-a-minefield/
  - https://news.ycombinator.com/item?id=42206556
  - Cookieless login with auth tennis: https://stackoverflow.com/questions/20588467/how-to-do-stateless-session-less-cookie-less-authentication
- GoFetch
  - https://gofetch.fail
  - Asahi Linux safe https://social.treehouse.systems/@marcan/112238385679496096
- RISC-V bug
  - https://www.youtube.com/watch?v=qrk8fj7re-s
  - https://github.com/howinfo/howinfo/wiki/LicheePi4A
  - https://github.com/howinfo/howinfo/wiki/LicheeConsole4A
- Security researchers identify new malware targeting Linux
  - https://www.welivesecurity.com/en/eset-research/unveiling-wolfsbane-gelsemiums-linux-counterpart-to-gelsevirine/
  - https://news.ycombinator.com/item?id=42208580
- WLAN jump
  - https://archive.ph/cKrq8
  - https://news.ycombinator.com/item?id=42213178

## CHERI

- https://github.com/howinfo/howinfo/wiki/CHERI

## Garak, scanner for vulnerabilities in LLM

- https://github.com/NVIDIA/garak
- https://news.ycombinator.com/item?id=42163591

## Using Ghidra and Python to reverse engineer Ecco the Dolphin

- https://32bits.substack.com/p/under-the-microscope-ecco-the-dolphin
- https://news.ycombinator.com/item?id=42076884

## Security Engineering by Ross Anderson 3rd Edition (Free PDF)

- https://www.cl.cam.ac.uk/archive/rja14/book.html
- https://news.ycombinator.com/item?id=42121764

## Lynis – Security auditing and hardening tool, for Unix-based systems

- https://github.com/CISOfy/lynis
- https://news.ycombinator.com/item?id=42075467

## Show HN: I made a scam detector and build a public database for it

- https://antiphish.ai/free-tools/is-this-a-scam/database
- https://news.ycombinator.com/item?id=42133495

## Trust no one: why we can't trust most stats about the cybersecurity industry

- https://ventureinsecurity.net/p/trust-no-one-why-we-cant-trust-most
- https://news.ycombinator.com/item?id=42127789

## Daisy, an AI granny wasting scammers' time

- https://news.virginmediao2.co.uk/o2-unveils-daisy-the-ai-granny-wasting-scammers-time/
- https://news.ycombinator.com/item?id=42138115

## Keycloak took 10 months to fix a 2FA bypass

- https://security.humanativaspa.it/an-analysis-of-the-keycloak-authentication-system/
- https://news.ycombinator.com/item?id=42136000

## Large Language Models in National Security Applications

- https://arxiv.org/abs/2407.03453
- https://news.ycombinator.com/item?id=42117912

## How I ship projects at big tech companies

- https://www.seangoedecke.com/how-to-ship/
- https://news.ycombinator.com/item?id=42111031

## FBI Warns Gmail, Outlook, AOL, Yahoo Users–Hackers Gain Access to Accounts

- https://www.forbes.com/sites/zakdoffman/2024/11/03/fbi-warns-gmail-outlook-aol-yahoo-users-hackers-gain-access-to-accounts/
- https://news.ycombinator.com/item?id=42046358

## I made a personal cyber security and privacy cheatsheet

- https://seclist.adapost.cc
- https://news.ycombinator.com/item?id=42039030

## Effective Fuzzing: A Dav1d Case Study

- https://googleprojectzero.blogspot.com/2024/10/effective-fuzzing-dav1d-case-study.html
- https://news.ycombinator.com/item?id=41867007

## Salt Typhoon Shows There's No Security Backdoor That's Only for the "Good Guys"

- https://www.eff.org/deeplinks/2024/10/salt-typhoon-hack-shows-theres-no-security-backdoor-thats-only-good-guys
- https://news.ycombinator.com/item?id=41872742

## Securing Hardware and Firmware Supply Chains

- https://techcommunity.microsoft.com/t5/azure-infrastructure-blog/securing-hardware-and-firmware-supply-chains/ba-p/4268815
- https://news.ycombinator.com/item?id=41892763

## CapibaraZero: A cheap alternative to FlipperZero based on ESP32-S3

- https://capibarazero.github.io/docs/
- https://news.ycombinator.com/item?id=41852821

## Should We Chat, Too? Security Analysis of WeChat's Mmtls Encryption Protocol

- https://citizenlab.ca/2024/10/should-we-chat-too-security-analysis-of-wechats-mmtls-encryption-protocol/
- https://news.ycombinator.com/item?id=41863278

## Cross-Process Spectre Exploitation

- https://grsecurity.net/cross_process_spectre_exploitation
- https://news.ycombinator.com/item?id=41881487

## Advancing Memory Safety

- https://security.googleblog.com/2024/10/safer-with-google-advancing-memory.html
- https://news.ycombinator.com/item?id=41851467

## Firm hacked after accidentally hiring North Korean cyber criminal

- https://www.bbc.com/news/articles/ce8vedz4yk7o
- https://news.ycombinator.com/item?id=41871423

## Critical hardcoded SolarWinds credential now exploited in the wild

- https://www.theregister.com/2024/10/16/solarwinds_critical_hardcoded_credential_bug/
- https://news.ycombinator.com/item?id=41866465

## OWASP C-Based Toolchain Hardening Cheat Sheet

- https://cheatsheetseries.owasp.org/cheatsheets/C-Based_Toolchain_Hardening_Cheat_Sheet.html
- https://news.ycombinator.com/item?id=41842211

## Microsoft creates fake Azure tenants to pull phishers into honeypots

- https://www.bleepingcomputer.com/news/security/microsoft-creates-fake-azure-tenants-to-pull-phishers-into-honeypots/
- https://news.ycombinator.com/item?id=41887976
