```bash
$ nmap -sU --top-ports 20 192.168.64.8
Starting Nmap 7.99 ( https://nmap.org ) at 2026-12-11 11:11 -0500
Nmap scan report for 192.168.64.8
Host is up (0.0012s latency).

PORT      STATE         SERVICE
53/udp    open          domain
67/udp    closed        dhcps
68/udp    open|filtered dhcpc
69/udp    open|filtered tftp
123/udp   open|filtered ntp
135/udp   open|filtered msrpc
137/udp   open          netbios-ns
138/udp   open|filtered netbios-dgm
139/udp   closed        netbios-ssn
161/udp   closed        snmp
162/udp   closed        snmptrap
445/udp   open|filtered microsoft-ds
500/udp   closed        isakmp
514/udp   closed        syslog
520/udp   closed        route
631/udp   open|filtered ipp
1434/udp  closed        ms-sql-m
1900/udp  closed        upnp
4500/udp  closed        nat-t-ike
49152/udp closed        unknown
MAC Address: DA:4F:33:3A:FB:C1 (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 7.77 seconds

$ nmap -p- 192.168.64.8
Starting Nmap 7.99 ( https://nmap.org ) at 2026-12-11 11:30 -0500
Nmap scan report for 192.168.64.8
Host is up (0.0014s latency).
Not shown: 65505 closed tcp ports (reset)
PORT      STATE SERVICE
   21/tcp    open  ftp
   22/tcp    open  ssh
23/tcp    open  telnet
25/tcp    open  smtp
53/tcp    open  domain
   80/tcp    open  http
111/tcp   open  rpcbind
139/tcp   open  netbios-ssn
445/tcp   open  microsoft-ds
512/tcp   open  exec
513/tcp   open  login
514/tcp   open  shell
1099/tcp  open  rmiregistry
1524/tcp  open  ingreslock
2049/tcp  open  nfs
2121/tcp  open  ccproxy-ftp
   3306/tcp  open  mysql
3632/tcp  open  distccd
   5432/tcp  open  postgresql
5900/tcp  open  vnc
6000/tcp  open  X11
6667/tcp  open  irc
6697/tcp  open  ircs-u
8009/tcp  open  ajp13
8180/tcp  open  unknown
8787/tcp  open  msgsrvr
40227/tcp open  unknown
42552/tcp open  unknown
56731/tcp open  unknown
60683/tcp open  unknown
MAC Address: DA:4F:33:3A:FB:C1 (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 1.62 seconds


```