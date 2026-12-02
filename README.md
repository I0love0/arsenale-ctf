# 🛡️ Arsenale CTF

Catalogo curato di **101 repository GitHub** per risolvere challenge CTF, divisi in **16 categorie**: enumerazione, crypto, web, SSH, pwn, reverse engineering, steganografia, forensics, hash cracking, OSINT, misc e librerie.

Ogni voce è **verificata via GitHub API** (stelle e data dell'ultimo push reali). I dati si riferiscono al **2026-12-02**: le stelle cambiano nel tempo.

> 💡 Esiste anche una **versione interattiva** con ricerca e filtri: [apri la pagina](https://claude.ai/artifact/4ydAbiwgkeDuby1KKKShSN) *(richiede accesso condiviso)*.

**Legenda:** ⭐ consigliato · 🆕 aggiunto in un secondo momento · ⚠️ archiviato/attenzione

## Indice

- [Solver AI / autonomi](#solver-ai-autonomi) (9)
- [Solver classici (non-AI)](#solver-classici-nonai) (4)
- [Crypto](#crypto) (8)
- [Web](#web) (8)
- [Enumeration / Recon](#enumeration-recon) (7)
- [Wordlist (DB ottimizzati)](#wordlist-db-ottimizzati) (10)
- [Steganografia](#steganografia) (6)
- [Forensics / analisi file](#forensics-analisi-file) (4)
- [PWN / binary exploitation](#pwn-binary-exploitation) (8)
- [Reverse engineering](#reverse-engineering) (4)
- [Hash cracking](#hash-cracking) (3)
- [SSH / credenziali](#ssh-credenziali) (3)
- [OSINT / meta / infra](#osint-meta-infra) (3)
- [Misc / esoteric](#misc-esoteric) (4)
- [Particolari / nicchia](#particolari-nicchia) (12)
- [Librerie Python](#librerie-python) (8)

## Solver AI / autonomi

*I 'complessi': agenti che orchestrano o risolvono da soli*

| Repo | ⭐ | Ultimo push | Descrizione |
|---|---:|:---:|---|
| [ljagiello/ctf-skills](https://github.com/ljagiello/ctf-skills) ⭐ | 3,829 | 2026-12 | Skills per agenti AI (Claude/Codex/Gemini): crypto, web, pwn con tool automatizzati. |
| [SWE-agent/SWE-agent](https://github.com/SWE-agent/SWE-agent) ⭐ 🆕 | 20,906 | 2026-12 | Contiene EnIGMA, agente offensivo/CTF di Princeton. |
| [aliasrobotics/cai](https://github.com/aliasrobotics/cai) 🆕 ⚠️ | 9,887 | 2026-08 | Framework 'Cybersecurity AI'. Molto grande ma ora archiviato. |
| [0xSteph/pentest-ai-agents](https://github.com/0xSteph/pentest-ai-agents) 🆕 | 2,506 | 2026-10 | Trasforma Claude Code in assistente di offensive security. |
| [ipa-lab/hackingBuddyGPT](https://github.com/ipa-lab/hackingBuddyGPT) 🆕 | 1,358 | 2026-10 | LLM per pentest 'in 50 righe' (progetto accademico). |
| [verialabs/ctf-agent](https://github.com/verialabs/ctf-agent) | 960 | 2026-03 | Fa competere più modelli AI in parallelo sulla stessa challenge. |
| [tszdanger/CTFKnow](https://github.com/tszdanger/CTFKnow) 🆕 | 300 | 2025-06 | Repo del paper su misurazione/potenziamento di LLM per CTF. |
| [NYU-LLM-CTF/nyuctf_agents](https://github.com/NYU-LLM-CTF/nyuctf_agents) 🆕 | 183 | 2026-07 | Agenti D-CIPHER + baseline del NYU CTF Benchmark. |
| [foxibu/CTF-Solver](https://github.com/foxibu/CTF-Solver) | 82 | 2026-03 | Server MCP che collega Claude/ChatGPT ai tool di Kali. |

## Solver classici (non-AI)

*Automatismi deterministici per categoria*

| Repo | ⭐ | Ultimo push | Descrizione |
|---|---:|:---:|---|
| [zardus/ctf-tools](https://github.com/zardus/ctf-tools) 🆕 | 9,592 | 2026-12 | Script di setup per decine di tool CTF. |
| [JohnHammond/katana](https://github.com/JohnHammond/katana) ⭐ 🆕 | 1,363 | 2024-03 | 'Automatic CTF Challenge Solver' in Python3, multi-categoria. |
| [ChrisTheCoolHut/Zeratool](https://github.com/ChrisTheCoolHut/Zeratool) 🆕 | 1,148 | 2023-09 | Auto exploit generation (AEG) + flag capture per pwn. |
| [heimao-box/pwnpasi](https://github.com/heimao-box/pwnpasi) 🆕 | 410 | 2025-10 | Framework di PWN automatico per CTF. |

## Crypto

*RSA, attacchi, decode automatico*

| Repo | ⭐ | Ultimo push | Descrizione |
|---|---:|:---:|---|
| [gchq/CyberChef](https://github.com/gchq/CyberChef) | 36,643 | 2026-11 | Il 'coltellino svizzero' per decode/encode/crypto nel browser. |
| [bee-san/Ciphey](https://github.com/bee-san/Ciphey) ⚠️ | 21,806 | 2026-12 | Decode automatico senza chiave. Non più mantenuto → usa Ares. |
| [RsaCtfTool/RsaCtfTool](https://github.com/RsaCtfTool/RsaCtfTool) | 7,238 | 2026-12 | Praticamente ogni attacco RSA da chiave pubblica debole. |
| [ashutosh1206/Crypton](https://github.com/ashutosh1206/Crypton) ⚠️ | 1,629 | 2021-06 | Teoria + implementazione di tutti gli attacchi noti (archiviato). |
| [jvdsn/crypto-attacks](https://github.com/jvdsn/crypto-attacks) ⭐ 🆕 | 1,298 | 2026-01 | Attacchi crypto in Python: RSA, ECC, lattice, Coppersmith… |
| [bee-san/Ares](https://github.com/bee-san/Ares) ⭐ 🆕 | 883 | 2026-12 | Decode automatico, successore di Ciphey (riscritto in Rust). |
| [ValarDragon/CTF-Crypto](https://github.com/ValarDragon/CTF-Crypto) 🆕 | 339 | 2022-03 | Tool per RSA e altri problemi crypto in CTF. |
| [DaWouw/SCWF](https://github.com/DaWouw/SCWF) 🆕 | 81 | 2025-10 | Identifica, forza e decodifica schemi di cifratura. |

## Web

*Fuzzing, payload, SQLi, SSTI, SSRF, JWT*

| Repo | ⭐ | Ultimo push | Descrizione |
|---|---:|:---:|---|
| [swisskyrepo/PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) ⭐ | 83,134 | 2026-10 | La 'bibbia' dei payload e bypass per web app. |
| [sqlmapproject/sqlmap](https://github.com/sqlmapproject/sqlmap) ⭐ 🆕 | 39,107 | 2026-11 | SQL injection e takeover del database automatici. |
| [projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei) ⭐ 🆕 | 33,496 | 2026-12 | Scanner di vulnerabilità veloce basato su template. |
| [ffuf/ffuf](https://github.com/ffuf/ffuf) | 17,148 | 2026-09 | Fuzzer web velocissimo scritto in Go. |
| [epi052/feroxbuster](https://github.com/epi052/feroxbuster) | 8,214 | 2026-12 | Content discovery ricorsivo scritto in Rust. |
| [ticarpi/jwt_tool](https://github.com/ticarpi/jwt_tool) 🆕 | 6,833 | 2025-05 | Test, modifica e cracking di token JWT. |
| [vladko312/SSTImap](https://github.com/vladko312/SSTImap) 🆕 | 1,748 | 2026-08 | Rilevamento ed exploit di SSTI, erede mantenuto di tplmap. |
| [swisskyrepo/SSRFmap](https://github.com/swisskyrepo/SSRFmap) 🆕 | 3,658 | 2026-08 | Fuzzer ed exploit automatico per SSRF. |

## Enumeration / Recon

*Port, directory, vhost, subdomain*

| Repo | ⭐ | Ultimo push | Descrizione |
|---|---:|:---:|---|
| [bee-san/RustScan](https://github.com/bee-san/RustScan) ⭐ 🆕 | 20,872 | 2026-12 | Port scanner moderno e velocissimo. |
| [laramies/theHarvester](https://github.com/laramies/theHarvester) 🆕 | 18,516 | 2026-12 | OSINT: email, subdomain e nomi. |
| [maurosoria/dirsearch](https://github.com/maurosoria/dirsearch) 🆕 | 15,139 | 2026-12 | Web path scanner. |
| [OJ/gobuster](https://github.com/OJ/gobuster) 🆕 | 14,371 | 2026-11 | Brute-force di directory, DNS e vhost (Go). |
| [AutoRecon/AutoRecon](https://github.com/AutoRecon/AutoRecon) | 6,158 | 2026-11 | Recon multi-thread, standard per OSCP/CTF. |
| [pry0cc/axiom](https://github.com/pry0cc/axiom) 🆕 | 4,439 | 2024-09 | Infrastruttura distribuita per scansioni massive. |
| [josemlwdf/CTFEnum](https://github.com/josemlwdf/CTFEnum) | 43 | 2026-01 | Piccolo enum tool per network pentest in CTF. |

## Wordlist (DB ottimizzati)

*Liste per brute-force e fuzzing*

| Repo | ⭐ | Ultimo push | Descrizione |
|---|---:|:---:|---|
| [danielmiessler/SecLists](https://github.com/danielmiessler/SecLists) ⭐ | 75,082 | 2026-12 | La raccolta definitiva di wordlist e payload. |
| [berzerk0/Probable-Wordlists](https://github.com/berzerk0/Probable-Wordlists) ⭐ 🆕 | 9,397 | 2023-10 | Wordlist ordinate per probabilità: i primi hit arrivano prima. |
| [fuzzdb-project/fuzzdb](https://github.com/fuzzdb-project/fuzzdb) 🆕 | 9,015 | 2023-11 | Dizionario di pattern di attacco e primitive. |
| [Bo0oM/fuzz.txt](https://github.com/Bo0oM/fuzz.txt) 🆕 | 3,407 | 2026-07 | Elenco di file potenzialmente pericolosi. |
| [six2dez/OneListForAll](https://github.com/six2dez/OneListForAll) 🆕 | 3,304 | 2026-09 | 'Rockyou per web fuzzing': una lista per tutto. |
| [kkrypt0nn/wordlists](https://github.com/kkrypt0nn/wordlists) | 2,437 | 2026-11 | Wordlist ordinate per contenuto, con conteggio righe. |
| [trickest/wordlists](https://github.com/trickest/wordlists) 🆕 | 1,819 | 2026-10 | Wordlist real-world aggiornate di frequente. |
| [assetnote/wordlists](https://github.com/assetnote/wordlists) ⭐ 🆕 | 1,754 | 2026-02 | Content discovery Assetnote (le liste citate in SecLists). |
| [gmelodie/awesome-wordlists](https://github.com/gmelodie/awesome-wordlists) | 1,302 | 2026-09 | Indice curato di raccolte di wordlist. |
| [xajkep/wordlists](https://github.com/xajkep/wordlists) 🆕 | 952 | 2026-11 | Varie wordlist infosec. |

## Steganografia

*Dati nascosti in immagini e file*

| Repo | ⭐ | Ultimo push | Descrizione |
|---|---:|:---:|---|
| [GuidoBartoli/sherloq](https://github.com/GuidoBartoli/sherloq) 🆕 | 3,275 | 2026-07 | Toolset forense per immagini. |
| [DominicBreuker/stego-toolkit](https://github.com/DominicBreuker/stego-toolkit) ⭐ 🆕 | 2,704 | 2022-11 | Raccolta Docker di tutti i tool di steganografia. |
| [zed-0xff/zsteg](https://github.com/zed-0xff/zsteg) 🆕 | 1,634 | 2026-01 | Rileva dati stego nascosti in PNG e BMP. |
| [RickdeJager/stegseek](https://github.com/RickdeJager/stegseek) ⭐ 🆕 | 1,360 | 2023-10 | Il cracker steghide più veloce al mondo. |
| [Zeecka/AperiSolve](https://github.com/Zeecka/AperiSolve) 🆕 | 878 | 2026-12 | Piattaforma web di steganalisi (layer, zsteg, binwalk…). |
| [DimitarPetrov/stegify](https://github.com/DimitarPetrov/stegify) 🆕 | 1,268 | 2023-04 | Tool Go per steganografia LSB: nasconde file in immagini. |

## Forensics / analisi file

*Memoria, disco, firmware, metadati*

| Repo | ⭐ | Ultimo push | Descrizione |
|---|---:|:---:|---|
| [ReFirmLabs/binwalk](https://github.com/ReFirmLabs/binwalk) ⭐ 🆕 | 14,760 | 2026-08 | Analisi firmware e carving di file embedded. |
| [exiftool/exiftool](https://github.com/exiftool/exiftool) 🆕 | 5,342 | 2026-11 | Lettura e scrittura di metadati. |
| [volatilityfoundation/volatility3](https://github.com/volatilityfoundation/volatility3) 🆕 | 4,645 | 2026-11 | Memory forensics su dump di RAM. |
| [sleuthkit/sleuthkit](https://github.com/sleuthkit/sleuthkit) 🆕 | 3,208 | 2026-12 | Disk e filesystem forensics. |

## PWN / binary exploitation

*Exploit dev, ROP, symbolic execution*

| Repo | ⭐ | Ultimo push | Descrizione |
|---|---:|:---:|---|
| [Gallopsled/pwntools](https://github.com/Gallopsled/pwntools) ⭐ 🆕 | 13,908 | 2026-11 | Framework essenziale per exploit development. |
| [pwndbg/pwndbg](https://github.com/pwndbg/pwndbg) 🆕 | 11,268 | 2026-12 | GDB/LLDB potenziato per exploit e reverse. |
| [angr/angr](https://github.com/angr/angr) 🆕 | 9,449 | 2026-12 | Esecuzione simbolica e analisi binaria. |
| [hugsy/gef](https://github.com/hugsy/gef) 🆕 | 8,457 | 2026-11 | GDB Enhanced Features. |
| [JonathanSalwan/ROPgadget](https://github.com/JonathanSalwan/ROPgadget) 🆕 | 4,526 | 2026-06 | Ricerca di gadget ROP nei binari. |
| [david942j/one_gadget](https://github.com/david942j/one_gadget) 🆕 | 2,371 | 2026-11 | Trova one-gadget RCE in libc. |
| [io12/pwninit](https://github.com/io12/pwninit) 🆕 | 1,144 | 2026-07 | Setup automatico delle challenge pwn. |
| [zardus/preeny](https://github.com/zardus/preeny) 🆕 | 1,655 | 2026-10 | Librerie da precaricare per il pwning (desock, ecc.). |

## Reverse engineering

*Disassembler e decompiler*

| Repo | ⭐ | Ultimo push | Descrizione |
|---|---:|:---:|---|
| [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra) ⭐ 🆕 | 101,922 | 2026-12 | Framework di reverse engineering della NSA. |
| [radareorg/radare2](https://github.com/radareorg/radare2) 🆕 | 25,558 | 2026-12 | Framework RE da riga di comando. |
| [rizinorg/cutter](https://github.com/rizinorg/cutter) 🆕 | 20,301 | 2026-12 | GUI di reverse engineering basata su rizin. |
| [rizinorg/rizin](https://github.com/rizinorg/rizin) 🆕 | 4,270 | 2026-12 | Fork moderno di radare2. |

## Hash cracking

*Cracking e identificazione hash*

| Repo | ⭐ | Ultimo push | Descrizione |
|---|---:|:---:|---|
| [hashcat/hashcat](https://github.com/hashcat/hashcat) ⭐ 🆕 | 27,453 | 2026-12 | Il password cracker su GPU più veloce. |
| [openwall/john](https://github.com/openwall/john) 🆕 | 13,982 | 2026-11 | John the Ripper (jumbo), cracker offline. |
| [bee-san/Name-That-Hash](https://github.com/bee-san/Name-That-Hash) 🆕 | 1,678 | 2025-12 | Identifica il tipo di hash. |

## SSH / credenziali

*Brute-force e default credentials*

| Repo | ⭐ | Ultimo push | Descrizione |
|---|---:|:---:|---|
| [vanhauser-thc/thc-hydra](https://github.com/vanhauser-thc/thc-hydra) 🆕 ⚠️ | 12,625 | 2026-12 | Lo strumento di brute-force SSH (repo archiviato, tool ancora standard). |
| [Pennyw0rth/NetExec](https://github.com/Pennyw0rth/NetExec) ⭐ 🆕 | 6,078 | 2026-12 | NetExec (ex CrackMapExec): SSH/SMB/WinRM con liste di credenziali. |
| [danielmiessler/SecLists · Default-Credentials](https://github.com/danielmiessler/SecLists/tree/master/Passwords/Default-Credentials) ⭐ | — | — | 2084 password di default per 523 vendor: provale sempre per prime. |

## OSINT / meta / infra

*Ricerca, indici, piattaforme*

| Repo | ⭐ | Ultimo push | Descrizione |
|---|---:|:---:|---|
| [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) 🆕 | 120,182 | 2026-12 | Caccia username sui social network. |
| [apsdehal/awesome-ctf](https://github.com/apsdehal/awesome-ctf) | 12,041 | 2024-07 | Indice curato di tool CTF per ogni categoria. |
| [CTFd/CTFd](https://github.com/CTFd/CTFd) | 6,936 | 2026-11 | Piattaforma per ospitare le proprie CTF. |

## Misc / esoteric

*Hex, stringhe, QR, analisi file varie*

| Repo | ⭐ | Ultimo push | Descrizione |
|---|---:|:---:|---|
| [WerWolv/ImHex](https://github.com/WerWolv/ImHex) ⭐ 🆕 | 56,149 | 2026-12 | Editor esadecimale per reverse engineer, con pattern language. |
| [mandiant/flare-floss](https://github.com/mandiant/flare-floss) 🆕 | 4,250 | 2026-12 | Estrae automaticamente stringhe offuscate dai binari. |
| [DidierStevens/DidierStevensSuite](https://github.com/DidierStevens/DidierStevensSuite) 🆕 | 2,587 | 2026-10 | Suite di script per analisi file (PDF, Office, ecc.). |
| [zxing-cpp/zxing-cpp](https://github.com/zxing-cpp/zxing-cpp) 🆕 | 2,124 | 2026-12 | Decodifica QR code e barcode (port C++ di ZXing). |

## Particolari / nicchia

*Tool mirati a sfide insolite (ZIP, .git, QR, SSTV, USB)*

| Repo | ⭐ | Ultimo push | Descrizione |
|---|---:|:---:|---|
| [Z3Prover/z3](https://github.com/Z3Prover/z3) ⭐ 🆕 | 13,031 | 2026-12 | Risolutore SMT: risolve vincoli complessi (crypto, rev, misc). |
| [frohoff/ysoserial](https://github.com/frohoff/ysoserial) ⭐ 🆕 | 9,119 | 2025-12 | Payload per sfruttare la deserializzazione Java. |
| [aircrack-ng/aircrack-ng](https://github.com/aircrack-ng/aircrack-ng) 🆕 | 7,994 | 2026-10 | Suite per auditing WiFi (handshake WPA/WPA2). |
| [internetwache/GitTools](https://github.com/internetwache/GitTools) ⭐ 🆕 | 4,193 | 2026-09 | Scova e sfrutta repository .git esposti su un sito. |
| [corkami/collisions](https://github.com/corkami/collisions) ⭐ 🆕 | 3,422 | 2025-02 | Collisioni di hash (MD5/SHA1) e relativi sfruttamenti. |
| [arthaud/git-dumper](https://github.com/arthaud/git-dumper) 🆕 | 2,721 | 2026-09 | Scarica un intero repository .git da un sito web. |
| [kimci86/bkcrack](https://github.com/kimci86/bkcrack) ⭐ 🆕 | 2,253 | 2026-11 | Crack di ZIP cifrati: attacco known-plaintext su ZipCrypto. |
| [dolevf/graphw00f](https://github.com/dolevf/graphw00f) 🆕 | 923 | 2026-05 | Fingerprint del motore di un server GraphQL. |
| [Merricx/qrazybox](https://github.com/Merricx/qrazybox) 🆕 | 538 | 2025-08 | Analisi e recupero di QR code danneggiati (web). |
| [colaclanth/sstv](https://github.com/colaclanth/sstv) 🆕 | 286 | 2019-11 | Decoder SSTV: ricostruisce immagini da segnali audio. |
| [sherlly/PCRT](https://github.com/sherlly/PCRT) 🆕 | 259 | 2022-08 | PNG Check & Repair Tool: ripara immagini PNG corrotte. |
| [ptrshark/CTF-Usb_Keyboard_Parser](https://github.com/ptrshark/CTF-Usb_Keyboard_Parser) 🆕 | 41 | 2026-04 | Estrae i tasti premuti da una cattura pcap USB. |

## Librerie Python

*Mattoni per il tuo solver*

| Repo | ⭐ | Ultimo push | Descrizione |
|---|---:|:---:|---|
| [mitmproxy/mitmproxy](https://github.com/mitmproxy/mitmproxy) | 47,292 | 2026-12 | Proxy HTTP intercettante per l'analisi del traffico web. |
| [secdev/scapy](https://github.com/secdev/scapy) | 12,723 | 2026-12 | Manipolazione e dissezione interattiva di pacchetti. |
| [paramiko/paramiko](https://github.com/paramiko/paramiko) | 9,924 | 2026-10 | Libreria SSHv2/SFTP nativa per Python. |
| [Legrandin/pycryptodome](https://github.com/Legrandin/pycryptodome) | 3,296 | 2026-12 | Libreria crittografica self-contained per Python. |
| [sagemath/sage](https://github.com/sagemath/sage) | 2,658 | 2026-12 | Ambiente matematico completo per crypto avanzata. |
| [rushter/selectolax](https://github.com/rushter/selectolax) | 1,719 | 2026-11 | Parser HTML velocissimo con selettori CSS. |
| [kbandla/dpkt](https://github.com/kbandla/dpkt) | 1,163 | 2024-07 | Parsing veloce di pacchetti e PCAP offline. |
| [gmpy2/gmpy2](https://github.com/gmpy2/gmpy2) | 605 | 2026-11 | Aritmetica multi-precisione (GMP/MPFR) per Python. |

---

*Catalogo generato e verificato con [Claude Code](https://claude.com/claude-code). Le stelle e le date riflettono lo stato al 2026-12-02.*
