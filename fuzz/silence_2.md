<img width="692" height="347" alt="image" src="https://github.com/user-attachments/assets/f61a41fb-4929-4cae-8672-5e0478044398" />

# Challenge Silence #2

**Difficulté :** Medium
**Objectif :** récupérer `root.txt`
**Catégorie :** FUZZ
**Point de départ :** accès SSH en tant que `janja` (obtenu dans
[Silence #1](/fuzz/silence_1.md))

## Techniques utilisées

- Énumération post-exploitation automatisée (LinPEAS)
- Analyse de tâches planifiées (Cron) exécutées en `root`
- Exploitation d'un partage Samba (SMB) mal configuré (accès anonyme en écriture)
- Contournement de permissions Linux via un service réseau
- Tunneling SSH (port forwarding local)
- Élévation de privilèges via écrasement de script et bit SUID

## Outils utilisés

- linpeas.sh - énumération locale automatisée
- ssh -L - tunneling SSH (redirection de port local)
- smbclient - interaction avec un partage SMB/CIFS
- chmod - modification de permissions (bit SUID)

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



```cat /root/root.txt```

```{EPI-masked-flag}```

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

# Conclusion

* **Tâche planifiée (Cron) vulnérable :** Faire exécuter par l'utilisateur `root` un script situé dans le répertoire personnel d'un utilisateur standard (ou accessible via d'autres moyens) permet l'exécution de code arbitraire avec les plus hauts privilèges du système.
* **Mauvaise configuration des partages Samba (SMB) :** Les options `guest ok = yes` et `writable = yes` appliquées au répertoire personnel d'Adam ont créé une violation de contrôle d'accès. Bien que le système de fichiers Linux interdisait l'accès local (`chmod 700`), le service réseau SMB offrait une porte dérobée permettant l'écriture anonyme.
* **Absence de filtrage réseau interne (Bypass via SSH) :** Le fait que le service Samba écoute localement (localhost) n'a pas suffi à le sécuriser. Le tunneling SSH a permis à un utilisateur authentifié non privilégié (`janja`) d'exposer ce service vulnérable vers l'extérieur pour l'exploiter avec ses propres outils.
