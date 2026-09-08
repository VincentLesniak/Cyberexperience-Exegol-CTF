# Rapport — The Continent

## 1. Initialisation de l'environnement

Nous avons commencé par lancer notre environnement de travail Exegol et configurer le VPN pour accéder au réseau cible :

```bash
exegol start BS --vpn "C:\\dev\\cyber\\EPI_Renaud_Baussart.ovpn"
```

---

## 2. Reconnaissance Web et Fuzzing

Une fois sur le réseau, la première étape a consisté à énumérer les répertoires web disponibles sur la cible avec `ffuf` :

```bash
ffuf -c -w `fzf-wordlists` -u "[http://10.10.0.54/FUZZ](http://10.10.0.54/FUZZ)"
```

Résultat : Découverte des répertoires `/img` et `/t`.

Nous avons complété cette recherche avec `gobuster` pour trouver des fichiers spécifiques :

```bash
gobuster dir -u [http://10.10.0.54/](http://10.10.0.54/) -w /usr/share/seclists/Discovery/Web-Content/common.txt -x txt,php,html,bak -t 3
```

Résultat : Mise en évidence de fichiers de configuration Apache protégés (`.htaccess`, `.htpasswd`).

---

## 3. Exploration des chemins imbriqués (Rabbit Hole)

En creusant le répertoire `/t` découvert précédemment, nous avons relancé un fuzzing :

```bash
ffuf -c -w `fzf-wordlists` -u "[http://10.10.0.33/t/FUZZ](http://10.10.0.33/t/FUZZ)"
```

Cette exploration nous a conduits dans une arborescence très profonde formant une phrase cachée. En suivant le chemin complet, nous avons accédé à la page finale :

```bash
curl [http://10.10.0.20/t/o/s/s/_/a/_/c/o/i/n/_/t/o/_/y/o/u/r/_/w/i/t/c/h/e/r/_/o/h/_/v/a/l/l/e/y/_/o/f/_/p/l/e/n/t/y/](http://10.10.0.20/t/o/s/s/_/a/_/c/o/i/n/_/t/o/_/y/o/u/r/_/w/i/t/c/h/e/r/_/o/h/_/v/a/l/l/e/y/_/o/f/_/p/l/e/n/t/y/)
```

Résultat : Nous avons récupéré des identifiants en clair dans le texte de la page :
```text
jaskier:YouHaveTheMostIncredibleNeckItsLikeASexyGoose
```

---

## 4. Accès Initial via SSH

Avant de nous connecter, nous avons nettoyé notre fichier `known_hosts` pour éviter un conflit d'empreinte lié aux redémarrages de la machine cible :

```bash
ssh-keygen -f "/root/.ssh/known_hosts" -R "10.10.0.20"
```

Nous nous sommes ensuite connectés avec les identifiants trouvés :

```bash
ssh jaskier@10.10.0.3
```
*(Note : l'IP a varié au cours des tests, passant à 10.10.0.3, mais l'authentification a fonctionné).*

Nous avons obtenu un shell sur la machine `the_continent` en tant que `jaskier`.

---

## 5. Énumération Système et Élévation de Privilèges (En cours)

Une fois connectés, nous avons inspecté le dossier `/home` et identifié plusieurs utilisateurs : `ciri`, `geralt`, `jaskier`, `yen`.

Dans le répertoire personnel de notre utilisateur (`/home/jaskier`), nous avons trouvé deux fichiers intéressants :
* `user.txt` (contenant probablement le premier flag)
* `toss-a-coin.py`

Pour vérifier nos vecteurs d'élévation de privilèges, nous avons listé nos droits `sudo` :

```bash
sudo -l
```

Résultat :
```text
User jaskier may run the following commands on the_continent:
    (yen) /usr/bin/python3 /home/jaskier/toss-a-coin.py
```

Cette règle indique que `jaskier` est autorisé à exécuter le script Python `toss-a-coin.py` en usurpant l'identité de l'utilisateur `yen` sans avoir besoin du mot de passe de cette dernière.

---

# Prochaine étape logique

Puisque le fichier `/home/jaskier/toss-a-coin.py` se trouve dans le répertoire personnel de l'utilisateur courant, il y a de fortes chances qu'il soit modifiable par `jaskier` (à vérifier avec `ls -la`). S'il est modifiable, nous pouvons injecter du code Python malveillant à l'intérieur, puis l'exécuter via `sudo -u yen` pour obtenir un shell en tant que `yen`.