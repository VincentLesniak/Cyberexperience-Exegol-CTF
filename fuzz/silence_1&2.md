# RAPPORT SILENCE #1

---

## 1. Reconnaissance et énumération initiale

La première étape a consisté à analyser la surface d'attaque de la machine cible (IP : `10.10.0.45`). Après une inspection manuelle basique via le navigateur (où un commentaire HTML intéressant `` a été repéré), un scan des ports a été lancé.

Nous travaillons depuis le répertoire de travail local `/workspace`.

```bash
nmap 10.10.0.45
```

*Explication de la commande :*

* `nmap` : Fait appel à l'outil de scan réseau Nmap.
* `10.10.0.45` : L'adresse IP cible à scanner pour identifier les ports ouverts.
*(Résultat : Les ports 22 (SSH) et 80 (HTTP) sont ouverts).*

Pour approfondir l'analyse du service web sur le port 80, une énumération des répertoires a été effectuée :

```bash
gobuster dir -u http://10.10.0.45/ -w /usr/share/seclists/Discovery/Web-Content/common.txt -x txt,php,html,bak
```

*Explication de la commande :*

* `gobuster dir` : Lance l'outil Gobuster en mode énumération de répertoires (directory).
* `-u http://10.10.0.45/` : Spécifie l'URL cible.
* `-w /usr/share/.../common.txt` : Indique le chemin vers le dictionnaire (wordlist) utilisé pour tester les noms de dossiers et fichiers.
* `-x txt,php,html,bak` : Ajoute automatiquement ces extensions à chaque mot testé.
*(Résultat : Découverte du répertoire caché `/hidden` avec un code de statut 301).*

---

## 2. Accès aux fichiers sensibles

Nous vérifions le contenu du répertoire découvert pour voir ce qu'il héberge.

```bash
curl 10.10.0.45/hidden/
```

*Explication de la commande :*

* `curl` : Outil en ligne de commande permettant de transférer des données depuis ou vers un serveur.
* `10.10.0.45/hidden/` : L'URL ciblée. La commande va récupérer et afficher le code HTML de cette page.
*(Résultat : Affichage d'un "Index of /hidden" révélant la présence d'un fichier `stats.zip`).*

Le téléchargement et l'extraction de `stats.zip` (effectués graphiquement ou via `unzip`) nous donnent accès à deux fichiers locaux dans notre dossier de travail `~/Téléchargements/cyber/stats` :

* `.hidden-key` (Une clé GPG privée).
* `ClimbersStats.xlsx.gpg` (Un fichier Excel chiffré).

---

## 3. Import de la clé et déchiffrement GPG

Pour lire le fichier Excel chiffré, nous devons d'abord importer la clé privée trouvée. L'importation a été gérée (via l'interface graphique de gestion des mots de passe/clés ou via terminal), révélant qu'elle appartient à `Adam Ondra (adam@climbing.thm)`.

Ensuite, nous procédons au déchiffrement dans notre répertoire de travail `~/Téléchargements/cyber/stats` :

```bash
gpg --output extraction --decrypt ClimbersStats.xlsx.gpg
```

*Explication de la commande :*

* `gpg` : Fait appel à l'outil GNU Privacy Guard pour la manipulation de clés et le chiffrement/déchiffrement.
* `--output extraction` : Définit le nom du fichier de sortie généré (ici nommé "extraction") qui contiendra les données en clair.
* `--decrypt ClimbersStats.xlsx.gpg` : Indique l'action à réaliser (déchiffrer) et le fichier source chiffré.

---

## 4. Analyse du fichier Excel et extraction des identifiants

Le fichier généré (`extraction`) est en réalité une archive compressée au format XLSX. Un fichier `.xlsx` n'est qu'un dossier `.zip` contenant des fichiers XML. En creusant dans les fichiers extraits (notamment les chaînes de caractères partagées de l'arborescence XML), des identifiants et mots de passe en clair pour différents grimpeurs sont exposés sous forme de table :

* **Adam Ondra** (`adam`) : `bibliographieSeemsTough2022`
* **Magnus Mitbo** (`magnus`) : `youtubeIsClimbingToo`
* **Janja Garnbret** (`janja`) : `theClimbingMonster`
---

## 5. Connexion SSH et capture du flag utilisateur

Ayant récupéré des identifiants valides et sachant que le port 22 (SSH) est ouvert, nous tentons une connexion sur le compte de Janja depuis notre terminal local.

```bash
ssh janja@10.10.0.45
```

*Explication de la commande :*

* `ssh` : Lance le client Secure Shell pour ouvrir une session distante sécurisée.
* `janja@10.10.0.45` : Tente de se connecter en tant que l'utilisateur `janja` sur l'IP `10.10.0.45`.
*(Le mot de passe `theClimbingMonster` est saisi à l'invite, l'authentification réussit).*

Une fois connectés, nous sommes dans le répertoire personnel distant `/home/janja`. Nous listerons son contenu :

```bash
ls -la
```

*Explication de la commande :*

* `ls` : Liste les fichiers et dossiers du répertoire courant.
* `-la` : Les arguments `l` (format long détaillé avec permissions) et `a` (afficher les fichiers cachés commençant par un point) sont combinés.
*(Résultat : Découverte du fichier `user.txt`).*

Pour lire le flag :

```bash
nano user.txt
```

*Explication de la commande :*

* `nano` : Ouvre l'éditeur de texte en ligne de commande Nano.
* `user.txt` : Le fichier de travail ciblé contenant la preuve de compromission.

*(Résultat attendu : Affichage du flag Utilisateur)*

---

# Chaîne complète d'exploitation (Silence)

```text
Nmap (Découverte ports 22, 80) & Enumération web (Gobuster)
 ↓
Découverte du répertoire /hidden et téléchargement de stats.zip
 ↓
Extraction de la clé privée GPG (.hidden-key) et de l'archive chiffrée
 ↓
Import de la clé et déchiffrement de ClimbersStats.xlsx.gpg
 ↓
Fouille de l'arborescence XML du fichier XLSX
 ↓
Fuite de mots de passe en clair (utilisateur janja)
 ↓
Connexion SSH (janja:theClimbingMonster)
 ↓
Lecture du fichier /home/janja/user.txt
 ↓
Compromission initiale (Flag Utilisateur)
```

---

# Faiblesses utilisées

* **Directory Listing (Index of) activé** : La configuration du serveur Apache sur le port 80 autorise le listage des répertoires. Cela a permis de naviguer visuellement dans le dossier `/hidden/` et de télécharger directement l'archive `stats.zip` au lieu de devoir deviner le nom exact des fichiers qu'elle contient.
* **Mauvaise gestion des secrets (Stockage de clé privée)** : Laisser une clé privée GPG (`.hidden-key`) dans le même répertoire que les données qu'elle est censée protéger (`ClimbersStats.xlsx.gpg`) annule totalement le principe du chiffrement.
* **Fuite de données sensibles (Mots de passe en clair)** : Le stockage de mots de passe d'infrastructure (SSH) en clair au sein d'un simple tableau de suivi Excel expose directement l'accès au serveur.
* **Réutilisation des mots de passe / Absence de ségrégation** : Les mots de passe stockés dans le document de "statistiques de grimpeurs" fonctionnent directement pour l'authentification système SSH de la machine.

---

# RAPPORT SILENCE #2

---

## 1. Énumération post-exploitation et découverte de tâches planifiées

Suite à l'accès initial avec l'utilisateur `janja`, une énumération automatisée via le script `linpeas.sh` a été lancée. Face au volume important d'informations (plus de 3000 lignes), une inspection manuelle ciblée a été effectuée. L'analyse des tâches planifiées (Cron jobs) a révélé une configuration particulièrement intéressante :

```bash
cat /etc/cron.d/adam
```

*Explication de la commande :*

* `cat` : Affiche le contenu du fichier ciblé.
* `/etc/cron.d/adam` : Fichier de configuration Cron (fichier de travail) spécifique à l'utilisateur `adam`.
*(Résultat : Affichage de la ligne `* * * * * root /home/adam/checklist.sh`, indiquant que l'utilisateur `root` exécute le script `checklist.sh` toutes les minutes).*

---

## 2. Analyse des permissions système et découverte de la faille SMB

Pour exploiter cette tâche Cron, il fallait modifier le script de travail `/home/adam/checklist.sh`. Cependant, les permissions du système de fichiers Linux bloquaient cet accès :

```bash
ls -ld /home/adam
```

*Explication de la commande :*

* `ls -ld` : Affiche les permissions du répertoire lui-même (et non de son contenu).
*(Résultat : Les permissions sont `drwx------`, signifiant que seul `adam` peut y accéder, interdisant à `janja` toute modification en ligne de commande).*

En reprenant les résultats de Linpeas, une mauvaise configuration du service Samba (SMB) interne a été identifiée dans le fichier `/etc/samba/smb.conf`. Le partage du répertoire personnel d'Adam (`Adam home dir`) possédait les directives `guest ok = yes` (accès anonyme autorisé) et `writable = yes` (écriture autorisée).

---

## 3. Préparation de la charge utile et Tunneling SSH

Puisque le conteneur cible ne disposait pas de l'outil `smbclient` pour interagir avec Samba, un tunnel SSH a été établi depuis la machine d'attaque (Exegol) pour atteindre le service interne (port 445) de la cible.

```bash
ssh -L 4445:127.0.0.1:445 janja@10.10.0.45
```

*Explication de la commande :*

* `ssh -L 4445:127.0.0.1:445` : Ouvre le port local 4445 sur la machine Exegol et redirige tout le trafic vers l'adresse `127.0.0.1` au port `445` (SMB) du point de vue de la machine cible.

En parallèle sur Exegol, un script `checklist.sh` malveillant a été préparé localement :

```bash
echo "chmod +s /bin/bash" > checklist.sh
```

*Explication de la commande :*

* Crée un fichier de travail local nommé `checklist.sh` contenant la commande `chmod +s /bin/bash`, qui aura pour effet d'attribuer le bit SUID au shell bash lorsqu'il sera exécuté par root, permettant à n'importe quel utilisateur de l'exécuter avec les privilèges administrateur.

---

## 4. Exploitation via Samba et écrasement du script

En passant par le tunnel SSH, une connexion anonyme au partage vulnérable a été initiée depuis la machine Exegol à l'aide de l'outil `smbclient`.

```bash
smbclient -p 4445 //127.0.0.1/adam -N
```

*Explication de la commande :*

* `smbclient` : Outil client permettant de communiquer avec un serveur SMB/CIFS.
* `-p 4445` : Spécifie le port de connexion (le port local de notre tunnel SSH qui redirige vers le port 445 de la cible).
* `//127.0.0.1/adam` : Indique l'adresse IP (localhost via le tunnel) et le nom du partage ciblé ("Adam home dir").
* `-N` : Force une connexion anonyme (No pass), exploitant la faille de configuration `guest ok = yes`.

Une fois connecté à l'invite Samba (`smb: \>`), le fichier malveillant créé localement est envoyé pour écraser le script sur la machine cible (le fichier distant `/home/adam/checklist.sh`).

```bash
put checklist.sh
```

*Explication de la commande :*

* `put` : Commande interne à l'invite `smbclient` permettant de transférer un fichier local vers le partage distant.
*(Résultat : Le script légitime `/home/adam/checklist.sh` est écrasé par notre charge utile, car les permissions permissives de Samba contournent les restrictions `700` du système de fichiers Linux).*

---

## 5. Élévation de privilèges (Root) et capture du flag final

Après avoir patienté une minute (le temps que la tâche Cron se déclenche), le fichier `/home/adam/checklist.sh` malveillant a été exécuté par `root`, modifiant les droits de l'interpréteur bash. Il ne restait plus qu'à l'exploiter depuis la session SSH de `janja` pour lire le fichier final `/root/root.txt` :

```bash
/bin/bash -p
```

*Explication de la commande :*

* `/bin/bash` : Appelle l'interpréteur de commandes standard.
* `-p` : Le flag *privileged* indique au shell de conserver l'identifiant utilisateur effectif (EUID) octroyé par le SUID, sans le rabaisser à celui de l'utilisateur courant (`janja`).
*(Résultat : L'invite de commande passe en root `#`. Le flag `/root/root.txt` peut désormais être lu).*

---

**Chaîne complète d'exploitation (Silence #2)**

```text
Enumération système (Cron jobs) 
 ↓
Découverte de l'exécution root sur /home/adam/checklist.sh
 ↓
Permissions Linux bloquées (drwx------ sur /home/adam)
 ↓
Analyse Linpeas : Découverte d'un partage SMB vulnérable (guest ok, writable)
 ↓
Création d'une charge utile locale (chmod +s /bin/bash)
 ↓
Ouverture d'un tunnel SSH pour atteindre le port SMB local (445)
 ↓
Connexion anonyme via smbclient (smbclient -p 4445 //127.0.0.1/adam -N)
 ↓
Écrasement du script distant checklist.sh via la commande put
 ↓
Exécution planifiée de la tâche Cron en tant que root
 ↓
Lancement du shell privilégié (/bin/bash -p)
 ↓
Compromission totale (Flag Root)

```

**Faiblesses utilisées**

* **Tâche planifiée (Cron) vulnérable :** Faire exécuter par l'utilisateur `root` un script situé dans le répertoire personnel d'un utilisateur standard (ou accessible via d'autres moyens) permet l'exécution de code arbitraire avec les plus hauts privilèges du système.
* **Mauvaise configuration des partages Samba (SMB) :** Les options `guest ok = yes` et `writable = yes` appliquées au répertoire personnel d'Adam ont créé une violation de contrôle d'accès. Bien que le système de fichiers Linux interdisait l'accès local (`chmod 700`), le service réseau SMB offrait une porte dérobée permettant l'écriture anonyme.
* **Absence de filtrage réseau interne (Bypass via SSH) :** Le fait que le service Samba écoute localement (localhost) n'a pas suffi à le sécuriser. Le tunneling SSH a permis à un utilisateur authentifié non privilégié (`janja`) d'exposer ce service vulnérable vers l'extérieur pour l'exploiter avec ses propres outils.
