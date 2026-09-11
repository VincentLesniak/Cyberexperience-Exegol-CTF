> ![Batman's Secret](/screenshots/batmans_secret/batmans_secret.png)
# Challenge Batman's Secret

**Difficulté :** Easy
**Objectif :** récupérer `user.txt`
**Catégorie :** Injection

## Techniques utilisées

- Reconnaissance réseau (scan de ports)
- Identification d'un service TCP non-HTTP
- Accès FTP anonyme et récupération de fichiers
- Analyse de code source applicatif (revue de code)
- Injection de commande OS (exploitation d'un appel `os.system()` non filtré)
- Exfiltration de résultats via un canal détourné (dossier partagé en écriture FTP)

## Outils utilisés

- **nmap** - scan de ports et détection de services
- **curl** - tentative d'interaction HTTP (infructueuse)
- **ffuf** - énumération web (tentative, infructueuse)
- **gobuster** - énumération web (tentative, infructueuse)
- **ftp** - accès anonyme, récupération et dépôt de fichiers
- **nc (Netcat)** - dialogue direct avec le service TCP brut

## Étapes réalisées

### 1. Connexion au VPN

Connexion au réseau du lab via OpenVPN à l'aide du fichier de
configuration fourni par la plateforme.

```
sudo openvpn --config NOMVPN.ovpn
```

- `sudo` : nécessaire pour créer l'interface réseau virtuelle (tun/tap).
- `--config NOMVPN.ovpn` : fichier de configuration OpenVPN fourni par
  la plateforme, à remplacer par le nom réel du fichier.

Le terminal est resté ouvert tant que la connexion VPN devait rester
active.

### 2. Lancement de l'environnement Exegol

Exegol est un environnement de pentest conteneurisé (basé sur Docker) qui embarque les outils nécessaires (nmap, gobuster, ffuf, etc.).

```
exegol start NOMCHOISI
```

- `NOMCHOISI` : nom donné au conteneur Exegol.

Cette commande ouvre un shell interactif à l'intérieur de l'environnement Exegol, dans lequel toutes les commandes suivantes ont été exécutées.

### 3. Scan Nmap

```
nmap -sV -sC IP
```
> ![Nmap](/screenshots/batmans_secret/nmap.png)

**Découvertes :**

- Port 21 (FTP)
- Port 22 (SSH)
- Port 3000 : service TCP brut ("Gotham Hotline")
- Via le script `ftp-anon` : un fichier `alert.py` (exécutable, appartenant à `root`) et un dossier `logs` accessible en écriture par tout le monde (writeable)


### 4. Tentatives classiques (échecs, curl / ffuf / gobuster)

```
curl -v http://IP:3000
```
> ![Curl](/screenshots/batmans_secret/curl_batman.png)

→ Erreur `Received HTTP/0.9 when not allowed`. Une réponse est bien reçue, mais elle ne ressemble pas du tout à du HTTP.

```
ffuf -c -w $(fzf-wordlists) -u "http://IP:3000/FUZZ"
```

→ 4751 erreurs sur 4751 requêtes. Aucune n'a abouti à un vrai résultat.

```
gobuster dir -u http://IP:3000 -w /opt/lists/seclists/Discovery/Web-Content/common.txt
```
> ![Curl](/screenshots/batmans_secret/gobuster.png)

→ Message d'erreur : `malformed HTTP status code "Gotham"`. Gobuster tente de parser le mot "Gotham" comme un code de statut HTTP (comme 200 ou 404), ce qui prouve qu'il ne s'agit pas d'un serveur web.

**Constat :** le port 3000 n'héberge pas un serveur web classique, mais un service TCP brut, avec son propre protocole de dialogue.


### 5. Connexion FTP vers l'IP cible

```
ftp <IP>
```
> ![Ftp](/screenshots/batmans_secret/ftp_anonymous.png)

N'accepte que la connexion `anonymous`. Connexion établie en tant que `anonymous`.

Listing du contenu :

```
ls -la
```
> ![Anonymous ls -la](/screenshots/batmans_secret/anonymous_ls_la.png)

Récupération du script Python `alert.py` :

```
get alert.py
```
> ![Get alert.py](/screenshots/batmans_secret/get_alert_py.png)

Puis sortie du FTP et lecture du fichier en local depuis Exegol:

```
cat alert.py
```
> ![Cat alert.py](/screenshots/batmans_secret/cat_alert.png)

#### Analyse du script

- Écoute sur le port 3000 (`HOST = "0.0.0.0"`, `PORT = 3000`).
- À la connexion d'un client, envoi du message :
  `"Gotham Hotline: Identify yourself."`
- Attente d'une réponse (`conn.recv(1024)`), comparée à une chaîne précise :

```python
if data == "G0th4mN33dsTh3B4t!":
```

### 6. Connexion au service via Netcat

```
nc -nv IP 3000
```

- `nc` (Netcat) permet de créer des connexions réseau brutes,
  utilisées ici pour dialoguer directement avec le service "Gotham
  Hotline" sans passer par un navigateur ou un outil HTTP.

> ![Netcat](/screenshots/batmans_secret/netcat_1.png)

En utilisant le mot de passe : 
G0th4mN33dsTh3B4t!

### 7. Identification de la faille

Le service attend une réponse libre après authentification, ce qui permet l'injection.

Extrait du code du script :

```
alert_text = conn.recv(1024).strip().decode()
os.system("bash -c 'echo %s > /opt/hotline/logs/report.txt'" % alert_text)
```
> ![Faille script](/screenshots/batmans_secret/faille_script.png)

**Faille identifiée :** le texte `alert_text`, entièrement contrôlé par l'utilisateur, est inséré tel quel, sans vérification, dans une commande shell exécutée par le système. 
Le shell interprète certains caractères de façon spéciale (`;`, `|`, `&&`, `` ` ``, `$()`, etc.) comme des séparateurs ou des enchaîneurs de commandes.

**Preuve d'exploitation :** avec l'entrée `test; whoami`, la faille
est exploitée.

**Conséquences :**

- Possibilité d'exécuter n'importe quelle commande shell sur le   serveur cible, en dialoguant normalement avec le service Gotham Hotline sur le port 3000.
- Les commandes s'exécutent avec les privilèges du script `alert.py` (appartenant à `root`), si le script tourne en tant que `root`, les commandes injectées s'exécutent aussi en tant que `root`.
- Le dossier `logs` (writeable en FTP) sert de canal de sortie : le service ne renvoyant jamais directement le résultat des commandes, il faut rediriger leur sortie vers un fichier lisible via FTP.

Fichier ciblé : `report.txt`

Récupération du résultat via FTP (connexion anonyme) :

```
cd logs
get report.txt
```
> ![Netcat Login](/screenshots/batmans_secret/ftp_logs.png)

Puis lecture en local :

```
cat report.txt
```

**Résultat :** le script tourne sous l'utilisateur `bruce`.
> ![Netcat Login](/screenshots/batmans_secret/cat_report.png)

## Conclusion

Le service TCP brut Gotham Hotline (port 3000) accepte, après une phase d'authentification par mot de passe fixe, une entrée libre directement injectée dans un appel `os.system()` côté serveur, sans aucune validation ni échappement. 

Cette absence de séparation entre donnée utilisateur et commande shell (injection de commande OS) permet d'exécuter des commandes arbitraires avec les privilèges du script (`bruce`), le dossier `logs` exposé en écriture via FTP anonyme servant de canal de récupération des résultats, faute de retour direct du service.

[Voir Batman's Secret #2](/injection/batmans_secret_2.md)