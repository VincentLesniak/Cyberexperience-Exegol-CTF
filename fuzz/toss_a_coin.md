> ![Toss a coin](/screenshots/toss_a_coin/toss_a_coin.png)
# Challenge Toss A Coin

**Difficulté :** Easy
**Catégorie :** FUZZ
**Objectif :** récupérer `user.txt`

## Techniques utilisées

- Connexion VPN au lab
- Énumération web / fuzzing de répertoires
- Exploration de chemins imbriqués formant un message caché
- Fuite d'identifiants en clair dans une page web
- Connexion à distance authentifiée (SSH)
- Énumération locale (utilisateurs système, fichiers personnels)

## Outils utilisés

- Exegol (environnement de pentest conteneurisé)
- ffuf - fuzzing de répertoires web
- gobuster - énumération de répertoires/fichiers web
- curl - interaction HTTP manuelle
- ssh-keygen - nettoyage du fichier `known_hosts`
- ssh - connexion à distance authentifiée

## Étapes réalisées

### 1. Initialisation de l'environnement

Lancement de l'environnement de travail Exegol et configuration du VPN pour accéder au réseau cible :

```bash
exegol start BS --vpn "C:\dev\cyber\EPI_Renaud_Baussart.ovpn"
```

### 2. Reconnaissance web et fuzzing

Une fois sur le réseau, la première étape a consisté à énumérer les répertoires web disponibles sur la cible avec `ffuf` :

```bash
ffuf -c -w `fzf-wordlists` -u "http://10.10.0.54/FUZZ"
```

**Résultat :** découverte des répertoires `/img` et `/t`.

Cette recherche a été complétée avec `gobuster` pour trouver des fichiers spécifiques :

```bash
gobuster dir -u http://10.10.0.54/ -w /usr/share/seclists/Discovery/Web-Content/common.txt -x txt,php,html,bak -t 3
```

**Résultat :** mise en évidence de fichiers de configuration Apache protégés (`.htaccess`, `.htpasswd`).

### 3. Exploration des chemins imbriqués (rabbit hole)

En fouillant le répertoire `/t` découvert précédemment, nouveau fuzzing :

```bash
ffuf -c -w `fzf-wordlists` -u "http://10.10.0.33/t/FUZZ"
```

Cette exploration a conduit à une arborescence très grnade formant une phrase cachée (référence à la série The Witcher). En suivant le chemin complet, la page finale a été atteinte :

```bash
curl http://10.10.0.20/t/o/s/s/_/a/_/c/o/i/n/_/t/o/_/y/o/u/r/_/w/i/t/c/h/e/r/_/o/h/_/v/a/l/l/e/y/_/o/f/_/p/l/e/n/t/y/
```

**Résultat :** récupération d'identifiants en clair dans le texte de
la page :

```text
jaskier:YouHaveTheMostIncredibleNeckItsLikeASexyGoose
```

### 4. Accès initial via SSH

Avant la connexion, le fichier `known_hosts` a été nettoyé pour éviter un conflit d'empreinte lié aux redémarrages de la machine cible :

```bash
ssh-keygen -f "/root/.ssh/known_hosts" -R "10.10.0.20"
```

Connexion avec les identifiants trouvés :

```bash
ssh jaskier@10.10.0.3
```

(Note : l'IP a varié au cours des tests, passant à `10.10.0.3`, mais l'authentification a fonctionné.)

Un shell a été obtenu sur la machine `the_continent` en tant que
`jaskier`.

### 5. Énumération système et découverte du flag

Une fois connecté, le dossier `/home` a été inspecté, révélant plusieurs utilisateurs : `ciri`, `geralt`, `jaskier`, `yen`.

Dans le répertoire personnel (`/home/jaskier`), deux fichiers intéressants ont été trouvés :

- `user.txt` user.txt : {EPI-masked-flag}
- `toss-a-coin.py` (piste pour la suite de l'exploitation)

> ![Flag](/screenshots/toss_a_coin/flag_toss_a_coin.png)

## Conclusion

Le flag `user.txt` a été obtenu en remontant une chaîne d'exploitation entièrement basée sur de la reconnaissance web approfondie : un fuzzing classique a révélé un répertoire menant à une arborescence de dossiers dont les noms collés, formaient une phrase.
Un système d'obfuscation a fini par livrer des identifiants en clair directement lisibles sur une page web.
Ces identifiants ont permis une connexion SSH directe, donnant accès au flag ainsi qu'à un script Python (`toss-a-coin.py`).