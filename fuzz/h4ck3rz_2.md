<img width="686" height="347" alt="image" src="https://github.com/user-attachments/assets/2ce31472-e2a7-43fd-acf2-b26d191f26a7" />

# Challenge H4ck3rz #2

**Difficulté :** Easy
**Objectif :** récupérer `root.txt`
**Catégorie :** FUZZ
**Point de départ :** accès `www-data` avec droits sudo vers `titouan` (obtenu dans [H4ck3rz #1](/fuzz/h4ck3rz_1.md))

## Techniques utilisées

- Contournement d'une liste noire (blacklist) de commandes via   échappement de caractères
- Exploitation d'un binaire SUID personnalisé
- Élévation de privilèges via maintien de l'EUID (option `-p`)

## Outils utilisés

- sudo -u (exécution en tant qu'un autre utilisateur)
- bash (invocation via échappement de caractères)
- 42sh (binaire SUID root, détourné)


## 1. Nouvelle énumération et contournement avancé de la blacklist

Le filtre de sécurité (blacklist) sur la machine bloque l'utilisation de mots-clés classiques. Pour vérifier à nouveau le contenu du répertoire de travail courant, nous contournons ce filtre en utilisant le caractère d'échappement `\` (backslash). Cette technique empêche la liste noire de reconnaître les mots interdits, tandis que le système d'exploitation les comprendra normalement.

```bash
s\udo -u titouan b\ash -c "ls -la /home/titouan"

```

*Explication de la commande :*

* `s\udo` : Échappe la lettre 's' pour tromper le filtre tout en appelant l'utilitaire `sudo`.
* `-u titouan` : Permet d'exécuter la suite de la commande en tant qu'utilisateur `titouan` (grâce aux droits vus dans la partie 1).
* `b\ash -c "..."` : Échappe la lettre 'b' de `bash` pour appeler un shell, et utilise l'argument `-c` pour exécuter la chaîne de caractères qui suit.
* `ls -la /home/titouan` : Liste le contenu complet et détaillé du répertoire de travail `/home/titouan`.

---

## 2. Vérification de l'exécution du shell binaire SUID

Lors de l'étape précédente (Hackers #1), nous avions repéré le fichier exécutable `/home/titouan/42sh` possédant les droits SUID root (`-rwsrwsrwt 1 root root`). Nous allons l'exécuter pour confirmer le contexte d'exécution et nos privilèges.

```bash
s\udo -u titouan /home/titouan/42sh -c "id"

```

*Explication de la commande :*

* `s\udo -u titouan` : Lance l'exécution en tant que l'utilisateur `titouan` (pour contourner le fait que `www-data` n'a peut-être pas le droit de lancer directement ce fichier).
* `/home/titouan/42sh` : Appelle le shell personnalisé (notre fichier de travail ciblé).
* `-c "id"` : Passe la commande `id` au shell `42sh`. Puisque le binaire `42sh` appartient à `root` et a le bit SUID activé, l'UID effectif (EUID) retourné devrait indiquer `root`.

---

## 3. Élévation de privilèges (Root) et capture du flag final

Sachant que le binaire `42sh` nous permet d'exécuter des commandes en tant que root, nous passons à l'attaque finale : la lecture du flag root. Il nous faut pour cela utiliser une option spécifique pour conserver les privilèges de l'EUID, et contourner une nouvelle fois la blacklist pour la lecture.

```bash
s\udo -u titouan /home/titouan/42sh -p -c "c\at /root/root.txt"

```

*Explication de la commande :*

* `/home/titouan/42sh -p` : Le flag `-p` (privileged) indique au shell de ne pas réinitialiser l'identifiant utilisateur effectif (EUID) à celui de l'utilisateur réel. Cela permet de conserver les privilèges `root` octroyés par le SUID.
* `-c "c\at /root/root.txt"` : Demande au shell d'exécuter la commande entre guillemets. Nous échappons la lettre 'c' de `cat` (`c\at`) pour contourner silencieusement la blacklist, afin de lire le fichier de travail final : `/root/root.txt`.

*(Résultat attendu : Affichage du flag Root)*

```{EPI-masked-flag}```

---

# Chaîne complète d'exploitation (Hackers #2)

```text
Contournement de la blacklist via échappement de caractères (s\udo, b\ash)
 ↓
Accès au répertoire /home/titouan en tant que titouan
 ↓
Exploitation du binaire SUID (/home/titouan/42sh)
 ↓
Maintien des privilèges root via l'argument shell -p
 ↓
Contournement de la blacklist sur la commande cat (c\at)
 ↓
Lecture du fichier restreint /root/root.txt
 ↓
Compromission totale (Flag Root)

```

---

# Conclusion

* **Mauvaise configuration SUID (Set-owner User ID)** : Le binaire personnalisé `42sh` appartient à `root` et possède le bit SUID (`s`) activé. Le fait de laisser un shell avec de tels droits accessible à un utilisateur standard permet une élévation de privilèges triviale (Privilege Escalation) vers une compromission totale de la machine.
* **Validation des entrées défaillante (Blacklist naïve)** : Le filtre de sécurité implémenté analyse les commandes brutes sans les normaliser. L'ajout d'un simple caractère d'échappement (`\`) permet de fragmenter les mots-clés (`s\udo`, `b\ash`, `c\at`) et de rendre le filtre totalement aveugle, tout en restant parfaitement interprétable par le système Linux. Les listes noires sont conceptuellement vulnérables à ce type de contournement syntaxique.
