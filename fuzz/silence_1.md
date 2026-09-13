<img width="692" height="347" alt="image" src="https://github.com/user-attachments/assets/c62ef106-28ec-4b1b-907c-ed90cc45cea0" />

# Challenge Silence #1

**Difficulté :** Easy
**Objectif :** récupérer `user.txt`
**Catégorie :** FUZZ

## Techniques utilisées

- Reconnaissance réseau (scan de ports)
- Énumération web (répertoires/fichiers)
- Exploitation d'un directory listing activé
- Déchiffrement GPG à partir d'une clé privée mal protégée
- Extraction de données depuis un fichier Excel (arborescence XML)
- Réutilisation de mots de passe (fuite vers un accès SSH)

## Outils utilisés

- nmap - scan de ports
- gobuster - énumération de répertoires web
- curl - interaction HTTP manuelle
- gpg - import de clé privée et déchiffrement
- unzip - extraction d'archive et inspection du format XLSX
- ssh - connexion à distance authentifiée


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

```*{EPI-masked-flag}*```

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

# Conclusion

* **Directory Listing (Index of) activé** : La configuration du serveur Apache sur le port 80 autorise le listage des répertoires. Cela a permis de naviguer visuellement dans le dossier `/hidden/` et de télécharger directement l'archive `stats.zip` au lieu de devoir deviner le nom exact des fichiers qu'elle contient.
* **Mauvaise gestion des secrets (Stockage de clé privée)** : Laisser une clé privée GPG (`.hidden-key`) dans le même répertoire que les données qu'elle est censée protéger (`ClimbersStats.xlsx.gpg`) annule totalement le principe du chiffrement.
* **Fuite de données sensibles (Mots de passe en clair)** : Le stockage de mots de passe d'infrastructure (SSH) en clair au sein d'un simple tableau de suivi Excel expose directement l'accès au serveur.
* **Réutilisation des mots de passe / Absence de ségrégation** : Les mots de passe stockés dans le document de "statistiques de grimpeurs" fonctionnent directement pour l'authentification système SSH de la machine.
