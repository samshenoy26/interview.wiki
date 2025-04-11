nmap -p 22 -v -v --script ssh2-enum-algos 100.x.x.x

nmap -sV -p 61714 --script ssl-enum-ciphers 100.



List all hosts on a network:
nmap -sL <target>

Disable port scanning and only discover active hosts:
nmap -sn <target>
nmap -sP <target

Perform a TCP SYN scan:
nmap -sS <target>

Perform a UDP scan:
nmap -sU <target>


nmap -sV -O -A(aggressive) target

Ping is disable 
nmap -Pn 


if you don't specify a port range with the -p flag, Nmap scans the most common 1,000 TCP ports.


* -T0 (paranoid): Very slow, used for intrusion detection system (IDS) evasion.
* -T1 (sneaky): Slow, also for IDS evasion.
* -T2 (polite): Reduces load on the target system.
* -T3 (normal): The default timing, a balanced approach.
* -T4 (aggressive): Speeds up the scan, assumes a reliable network.
* -T5 (insane): Very fast, can overwhelm the target and increase the risk of detection.
