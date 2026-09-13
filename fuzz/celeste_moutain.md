<img width="714" height="450" alt="image" src="https://github.com/user-attachments/assets/7ea112cd-73d5-4cae-8ad1-07805f4d5dfc" />

# Non abouti - Celeste Moutain #1


Principe de base, à la récupération de l’ip, c’est ping + nmap complet pour tester tous les ports 

# PING

ping 10.10.0.17

```
[Sep 11, 2026 - 15:52:41 (CEST)] exegol-BS /workspace # ping 10.10.0.17
PING 10.10.0.17 (10.10.0.17) 56(84) bytes of data.
64 bytes from 10.10.0.17: icmp_seq=1 ttl=63 time=155 ms
64 bytes from 10.10.0.17: icmp_seq=2 ttl=63 time=142 ms
64 bytes from 10.10.0.17: icmp_seq=3 ttl=63 time=123 ms
64 bytes from 10.10.0.17: icmp_seq=4 ttl=63 time=105 ms
64 bytes from 10.10.0.17: icmp_seq=5 ttl=63 time=80.7 ms
64 bytes from 10.10.0.17: icmp_seq=6 ttl=63 time=66.6 ms
64 bytes from 10.10.0.17: icmp_seq=7 ttl=63 time=47.3 ms
64 bytes from 10.10.0.17: icmp_seq=8 ttl=63 time=28.7 ms
64 bytes from 10.10.0.17: icmp_seq=9 ttl=63 time=13.5 ms
```
le serveur répond

# NMAP


```nmap -sC -sV -p- -T4	IP```

là en l’occurence : nmap -sC -sV -p- -T4 10.10.0.17


```
[Sep 11, 2026 - 15:52:00 (CEST)] exegol-BS /workspace # nmap -sC -sV -p- -T4 10.10.0.17     
Starting Nmap 7.93 ( https://nmap.org ) at 2026-09-11 15:52 CEST
Nmap scan report for 10.10.0.17
Host is up (0.013s latency).
Not shown: 65531 closed tcp ports (reset)
PORT    STATE SERVICE     VERSION
22/tcp  open  ssh         OpenSSH 10.0p2 Debian 7+deb13u4 (protocol 2.0)
80/tcp  open  http        Apache httpd 2.4.68 ((Debian))
|_http-title: My_RPG
|_http-server-header: Apache/2.4.68 (Debian)
139/tcp open  netbios-ssn Samba smbd 4.6.2
445/tcp open  netbios-ssn Samba smbd 4.6.2
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Host script results:
| smb2-time: 
|   date: 2026-09-11T13:52:36
|_  start_date: N/A
| smb2-security-mode: 
|   311: 
|_    Message signing enabled but not required

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 29.08 seconds

```

# port qui ont répondu : 22, 80, 139, 445


# Description des ports : 

22 SSH connection 
80 http 
139, 445 SMB

```

Le port 139 (TCP) est le port par défaut du Service de Session NetBIOS (netbios-ssn), utilisé historiquement pour le partage de fichiers et d'imprimantes via le protocole SMB (Server Message Block) sur les réseaux Windows. 

Contrairement au port 445 qui utilise le SMB directement sur TCP/IP, le port 139 fait fonctionner le SMB au-dessus de la couche de transport NetBIOS sur TCP/IP (NBT).  Il est souvent ouvert simultanément avec les ports 137 (résolution de noms) et 138 (services de datagramme) sur les systèmes où NetBIOS est activé.

SMB (Server Message Block) est un protocole réseau client-serveur principalement utilisé pour le partage de fichiers, d'imprimantes et d'autres ressources (comme les stocks ou les ports série) sur un réseau local ou étendu. 

Développé initialement par IBM en 1983 et ensuite adopté par Microsoft, il est devenu le standard de facto pour les environnements Windows, permettant aux utilisateurs d'accéder à des fichiers distants comme s'ils étaient locaux.  Il fonctionne sur le modèle requête-réponse via les protocoles TCP/IP, en utilisant généralement les ports 445 (SMB direct) ou 139 (SMB sur NetBIOS). 

Les versions modernes (SMB 2 et SMB 3) offrent des performances accrues, le chiffrement de bout en bout, la compression et le multicanal (SMB Multichannel), contrairement à l'ancienne version SMB 1.0 qui est aujourd'hui considérée comme obsolète et vulnérable. Sur les systèmes non-Windows (Linux, Unix), l'implémentation open-source Samba est couramment utilisée pour assurer la compatibilité avec le protocole SMB.


```




Par quoi on creuse ? C’est par où Azur ?


on va commencer par CURL, GOBUSTERiser et ffufer l’ip avec le port http


# CURL 

```
[Sep 11, 2026 - 16:05:54 (CEST)] exegol-BS /workspace # curl -v http://10.10.0.17:80
*   Trying 10.10.0.17:80...
* Connected to 10.10.0.17 (10.10.0.17) port 80 (#0)
> GET / HTTP/1.1
> Host: 10.10.0.17
> User-Agent: curl/7.88.1
> Accept: */*
> 
< HTTP/1.1 200 OK
< Date: Fri, 11 Sep 2026 14:06:02 GMT
< Server: Apache/2.4.68 (Debian)
< Last-Modified: Thu, 23 Jul 2026 13:42:51 GMT
< ETag: "a43-657476eb0310c"
< Accept-Ranges: bytes
< Content-Length: 2627
< Vary: Accept-Encoding
< Content-Type: text/html
<

```

```
<!DOCTYPE html>
<html>
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">

        <title>My_RPG</title>

        <meta name="viewport" content="width=device-width, initial-scale=0.7, user-scalable=no">

        <link rel="icon" href="images/ico.png">
        <link rel="shortcut icon" href="images/ico.png" type="image/x-icon">
        <link href="style/css" rel="stylesheet" type="text/css">
        <link rel="stylesheet" href="style/normalize.css">
        <link rel="stylesheet" href="style/style.css">

    </head>

    <body cz-shortcut-listen="true">
        <div class="section banner">
            <div class="layer layer-oshiro" data-scroll="0.05" data-yoffset="200" style="transform: translate3d(0px, 173.157px, 0px);">&nbsp;</div>
            <div class="layer layer-dash" data-scroll="0.20" data-yoffset="200" style="transform: translate3d(0px, 173.007px, 0px);">&nbsp;</div>
            <div class="layer layer-theo" data-scroll="0.05" data-yoffset="300" style="transform: translate3d(0px, 259.76px, 0px);">&nbsp;</div>
            <div class="layer layer-granny" data-scroll="0.10" data-yoffset="290" style="transform: translate3d(0px, 251.049px, 0px);">&nbsp;</div>
            <div class="layer layer-badeline" data-scroll="0.15" data-yoffset="0" style="transform: translate3d(0px, -0.15px, 0px);">&nbsp;</div>
            <div class="layer layer-madeline" data-scroll="0.20" data-yoffset="0" style="transform: translate3d(0px, -0.2px, 0px);">&nbsp;</div>
            <div class="layer layer-logo" data-scroll="0.25" data-yoffset="0" style="transform: translate3d(0px, -0.25px, 0px);">&nbsp;</div>
            <div class="layer layer-strawberry" data-scroll="0.30" data-yoffset="0" style="transform: translate3d(0px, -0.3px, 0px);">&nbsp;</div>
            <div class="layer layer-clouds" data-scroll="0.01" data-yoffset="100" style="transform: translate3d(0px, 86.5933px, 0px);">&nbsp;</div>
            <div class="edge">&nbsp;</div>
        </div>

        <div class="section content">
            <div class="wrapper">
                <h1>
                    <p>
                        This is my site about my own INCREDIBLE rpg totally NOT inspired by an existing game.
                    </p>
                    <p>
                        Be sure to come back when the site is ready!
                    </p>
                    <!-- Note to self: securise the samba share so no one can access my private emails. -->
                </h1>
            </div>
        </div>

        <script src="celeste.js" type="text/javascript"></script>
    </body>
</html>

```
* Connection #0 to host 10.10.0.17 left intact


# Un commentaire sort du lot, qui nous dit de : 

```
« Sécurisez le partage Samba afin que personne ne puisse accéder à mes e-mails privés. »
<!-- Note to self: securise the samba share so no one can access my private emails. -->

```

# on devra surement se focaliser sur les ports 139 et 445 par la suite mais creusons un peu plus
# GOBUSTER 

l’idée étant de ratisser large, voir très large j’ai ciblé les extensions html, bak, sql, json, txt, php en utilisant la librairie common.txt

```

[Sep 11, 2026 - 16:06:02 (CEST)] exegol-BS /workspace # gobuster dir -u http://10.10.0.17:80/ -w /usr/share/seclists/Discovery/Web-Content/common.txt -x txt,php,html,bak,sql,json
===============================================================
Gobuster v3.8.2
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://10.10.0.17:80/
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/seclists/Discovery/Web-Content/common.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.8.2
[+] Extensions:              html,bak,sql,json,txt,php
[+] Timeout:                 10s

```


# RAPPORT : 

```
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
.hta                 (Status: 403) [Size: 315]
.hta.txt             (Status: 403) [Size: 315]
.htaccess            (Status: 403) [Size: 315]
.hta.sql             (Status: 403) [Size: 315]
.htaccess.php        (Status: 403) [Size: 315]
.hta.html            (Status: 403) [Size: 315]
.hta.json            (Status: 403) [Size: 315]
.hta.php             (Status: 403) [Size: 315]
.htaccess.html       (Status: 403) [Size: 315]
.hta.bak             (Status: 403) [Size: 315]
.htaccess.txt        (Status: 403) [Size: 315]
.htaccess.bak        (Status: 403) [Size: 315]
.htaccess.sql        (Status: 403) [Size: 315]
.htpasswd.bak        (Status: 403) [Size: 315]
.htpasswd.php        (Status: 403) [Size: 315]
.htpasswd.sql        (Status: 403) [Size: 315]
.htpasswd            (Status: 403) [Size: 315]
.htpasswd.txt        (Status: 403) [Size: 315]
.htpasswd.html       (Status: 403) [Size: 315]
.htaccess.json       (Status: 403) [Size: 315]
.htpasswd.json       (Status: 403) [Size: 315]
images               (Status: 301) [Size: 349] [--> http://10.10.0.17/images/]
index.html           (Status: 200) [Size: 2627]
index.html           (Status: 200) [Size: 2627]
server-status        (Status: 403) [Size: 315]
style                (Status: 301) [Size: 348] [--> http://10.10.0.17/style/]
Progress: 33257 / 33257 (100.00%)
===============================================================
Finished
===============================================================

```


Deux chemins vers des dossiers, images et styles sont sortis des résultats.  
