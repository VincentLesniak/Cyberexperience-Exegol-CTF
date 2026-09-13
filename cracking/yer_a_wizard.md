> ![Yer a Wizard](/screenshots/yer_a_wizard/yer_a_wizard.png)
# Challenge Yer a Wizard

**Difficulté :** Easy
**Objectif :** récupérer `user.txt`
**Catégorie :** Cracking

## Techniques utilisées

- Reconnaissance réseau (scan de ports et de services)
- Accès FTP anonyme et énumération de fichiers cachés
- Décodage de données encodées (Base64)
- Connexion à distance authentifiée (SSH)

## Outils utilisés

- nmap — scan de ports et détection de services
- ftp — accès anonyme, énumération et récupération de fichiers
- ssh — connexion à distance authentifiée par mot de passe

## Étapes réalisées

### 1. Scan de la cible

IP de la cible :

```text
10.10.0.30
```

Nous avons commencé par identifier les services accessibles avec Nmap :

```bash
nmap -sC -sV -T4 10.10.0.30
```

Résultat important :

```text
PORT   STATE SERVICE VERSION
21/tcp open  ftp     vsftpd 3.0.5
22/tcp open  ssh     OpenSSH 10.0p2 Debian 7+deb13u4
```

Nmap indique également :

```text
Anonymous FTP login allowed
```

Cela signifie que le serveur FTP autorise une connexion sans compte
utilisateur classique.

### 2. Connexion FTP et énumération

Nous avons essayé de nous connecter au service FTP :

```bash
ftp 10.10.0.30
```

Puis utilisé :

```text
Name: anonymous
```

Nous avons listé les fichiers, y compris les fichiers cachés :

```text
ls -la
```

Deux éléments intéressants ont été trouvés : le fichier `.hidden` et
un sous-dossier inhabituel nommé `...` contenant `.reallyHidden`.

### 3. Lecture des fichiers cachés

Nous avons récupéré le contenu de `.reallyHidden` :

```bash
get .reallyHidden -
```

Contenu :

```text
FINE! My password is IAlreadySaidTooMuch
```

Nous obtenons donc un mot de passe valide :

```text
IAlreadySaidTooMuch
```

### 4. Connexion SSH avec l'utilisateur `hagrid`

Nous avons tenté une connexion SSH :

```bash
ssh hagrid@10.10.0.43
```

Mot de passe utilisé :

```text
IAlreadySaidTooMuch
```

Nous obtenons un shell sur la machine. Nous avons lu le fichier
`user.txt` qui contenait une chaîne en Base64. Après trois décodages
successifs, nous avons obtenu le premier flag :

```text
{EPI-masked-flag}
```

## Conclusion

Le flag `user.txt` a été obtenu en exploitant un service FTP mal configuré, autorisant une connexion anonyme vers des répertoires contenant des informations sensibles. 
Un mot de passe stocké en clair dans un fichier volontairement dissimulé (`.reallyHidden`, caché dans un sous-dossier `...`) a permis une connexion SSH directe en tant que `hagrid`. 
Cette chaîne d'exploitation démontre qu'un mécanisme d'accès non authentifié (FTP anonyme), même restreint en apparence, peut suffire à exposer des identifiants valides si l'arborescence n'est pas correctement cloisonnée.