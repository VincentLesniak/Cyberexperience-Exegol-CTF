# Compte-rendu : Jormungandr

## 1. Reconnaissance
* Cible : Analyse des ports ouverts via Nmap révélant le service FTP sur le port 21 et SSH sur le port 22.
* FTP Anonyme : Connexion autorisée sans authentification préalable avec l'utilisateur anonymous.
* Fichiers découverts :
  * .yggdrasil.cache (fichier binaire contenant des données sérialisées).
  * poem.txt (indice textuel en vieux norrois faisant référence à Fenrir).

---

## 2. Récupération et Traitement de .yggdrasil.cache
* Téléchargement : Récupération du fichier cache via la session FTP active.
* Conversion binaire : Le contenu brut se présente sous la forme d'une suite de bits (0 et 1), convertie en octets exploitables via la commande Perl : perl -0777 -pe 's/\s+//g; $_=pack("B*", $_)' .yggdrasil.cache > yggdrasil.bin

---

## 3. Analyse et Désérialisation (Pickle)
* Inspection : Analyse du fichier yggdrasil.bin révélant le protocole de sérialisation Python (Pickle v4) et des chaînes morcelées (ssh_user0, ssh_pass0, etc.).
* Reconstruction : Écriture d'un script Python pour charger le pickle, trier les fragments d'identifiants selon leurs index numériques et reconstituer les chaînes finales.
* Identifiants obtenus : 
  * Username : fenrir
  * Password : I_will_kill_odin_during_ragnarok

---

## 4. Connexion SSH et Investigation
* Accès initial : Connexion SSH réussie sur la machine cible en tant qu'utilisateur fenrir.
* Découverte de fichiers : Présence d'un fichier bytecode Python suspect dans le répertoire utilisateur : mjollnir.pyc.
* Exfiltration : Récupération du fichier .pyc sur la machine hôte via scp pour analyse locale.

---

## 5. Décompilation de mjollnir.pyc
* Analyse : Utilisation de l'outil pycdc (Decompyle++) pour décompiler le module bytecode CPython 3.8.
* Révélations du code source :
  * Présence d'un service réseau TCP interne écoutant sur le port 7432.
  * Identifiants d'un second utilisateur encodés sous forme d'entiers hexadécimaux (jormungandr).
  * Utilisation non sécurisée de subprocess.Popen avec shell=True permettant l'exécution directe de commandes.

---

## 6. Compromission Finale et Récupération du Flag
* Connexion au service interne : Connexion au port 7432 via Netcat en fournissant les identifiants décodés (jormungandr / Jag_ar_Jormungandr_midgardsormen).
* Exécution de commandes : Accès à un shell interactif distant sous l'UID jormungandr.
* Lecture du flag : Localisation et lecture du fichier cible : /home/jormungandr/user.txt -> flag

---

## Chaîne complète d'exploitation

FTP anonyme
    ↓
.yggdrasil.cache (suite de bits)
    ↓
Conversion en fichier binaire (yggdrasil.bin)
    ↓
Désérialisation Pickle Python & tri des fragments
    ↓
Identifiants SSH récupérés (fenrir)
    ↓
Connexion SSH
    ↓
Découverte de mjollnir.pyc
    ↓
Décompilation avec pycdc
    ↓
Extraction des identifiants et découverte du service TCP 7432
    ↓
Connexion Netcat au service (jormungandr)
    ↓
Exécution de commandes système via subprocess (shell=True)
    ↓
Lecture de /home/jormungandr/user.txt (Flag final)

# Faiblesses utilisées

* Accès FTP anonyme non sécurisé : L'activation de la connexion anonyme sur le serveur FTP permet de récupérer des fichiers cachés ou sensibles sans aucune authentification préalable.
* Stockage de données sensibles encodées ou sérialisées : La présence de fichiers de cache contenant des objets sérialisés (pickle) ou des données fragmentées permet à un attaquant de reconstituer des identifiants par analyse statique.
* Exposition de bytecode Python non protégé : Laisser des fichiers .pyc sur un système permet leur décompilation rapide via des outils de rétro-ingénierie, exposant directement la logique d'un service interne, ses ports d'écoute et ses secrets.
* Service réseau interne mal cloisonné : L'implémentation d'un service TCP personnalisé exécutant les commandes reçues via un sous-processus non sécurisé (subprocess avec shell=True) permet une prise de contrôle totale et une RCE après authentification.