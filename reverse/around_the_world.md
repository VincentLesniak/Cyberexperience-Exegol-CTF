> ![Around the world](/screenshots/around_the_world/around_the_world.png)
# Compte-rendu : Around the World

**Difficulté :** Hard
**Objectif :** récupérer `user.txt`
**Catégorie :** Reverse


## Techniques utilisées

- Reconnaissance et énumération des routes d'une application web Node.js
- Exploitation d'une faille logique (race condition) sur un mécanisme métier
- Contournement d'un contrôle d'accès fonctionnel basé sur un solde
- Exécution de code à distance (RCE) via injection de code Node.js non sécurisé

## Outils utilisés

- curl - création de compte, authentification et interaction avec
  l'API
- Requêtes HTTP répétées / scriptées - exploitation de la race
  condition sur les transferts d'or
- Cookie de session (`connect.sid`) - maintien de l'authentification
  entre les requêtes

## **1. Reconnaissance et Analyse Initiale**
* **Cible :** Application Web Node.js / Express tournant sur le port `5555`.
* **Endpoints découverts :**
  * `/` : Page d'accueil du site de fans de Daft Punk.
  * `/login.html` & `/create.html` : Interfaces d'authentification et d'enregistrement de compte.
  * `/api/create` & `/api/login` : API de traitement des comptes utilisateurs.
  * `/home.html` : Tableau de bord utilisateur (affichant le solde d'or et les options de navigation).
  * `/purchase.html` & `/giving.html` : Pages de gestion et de transfert de monnaie virtuelle.
  * `/premiumfeatures.html` : Page protégée réservée aux utilisateurs disposant du statut premium.

---

## **2. Vecteurs d'attaque et Vulnérabilités exploitées**

* **Création de compte et Authentification :**
  * Inscription d'un utilisateur test via l'API, renvoyant un cookie de session chiffré/signé `connect.sid` géré par `express-session`.
  
* **Faille Logique / Course aux conditions (Race Condition) sur les transferts d'or :**
  * En spammant la fonction de don d'or (`/giving.html`), tu as réussi à dupliquer les fonds de ton compte (passant de 1 à 10 pièces d'or), te permettant de débloquer l'accès aux fonctionnalités premium.

* **Exécution de Code à Distance (RCE / Remote Code Execution) :**
  * Une fois dans la section Premium, la calculatrice (« Calculator ») s'est avérée vulnérable à une injection de code Node.js non sécurisée (via une fonction d'évaluation type `eval()` ou un parseur dangereux).
  * En envoyant un payload exploitant l'objet global de Node.js (`global.process.mainModule`), il est possible de charger le module système `child_process` pour exécuter des commandes arbitraires sur le serveur cible.

---

## **3. Payload Final d'Exploitation (Récupération du Flag)**

La commande `curl` permettant de contourner le contexte et d'afficher le contenu du fichier `user.txt` :

```bash
curl -X POST http://<IP_CIBLE>:5555/api/calculate \
  -b "connect.sid=<TON_COOKIE_DE_SESSION>" \
  -d "calculation=global.process.mainModule.require('child_process').execSync('cat /home/*/user.txt').toString()" \
  -i
```

le flag: {EPI-masked-flag}

## Chaîne complète d'exploitation

Nmap (Découverte port 5555 Node.js Express)
 ↓
Création de compte et connexion (/api/create & /api/login)
 ↓
Obtention d'un cookie de session valide (connect.sid)
 ↓
Exploitation d'une course aux conditions (Race Condition) sur les transferts d'or (/giving.html)
 ↓
Achat du statut premium grâce à l'or dupliqué
 ↓
Accès à la page protégée des fonctionnalités premium (/premiumfeatures.html)
 ↓
Injection de code Node.js non sécurisé dans la calculatrice (/api/calculate)
 ↓
Utilisation de global.process.mainModule pour charger child_process
 ↓
Exécution de la commande système cat /home/*/user.txt
 ↓
Flag utilisateur

```

```

## Conclusions

* **Gestion de session prévisible et signée** : L'utilisation de cookies de session standards (`connect.sid`) gérés par `express-session` permet d'authentifier les utilisateurs, mais repose entièrement sur la robustesse du secret de signature côté serveur.
* **Défaut de logique métier (Race Condition)** : Le mécanisme de transfert d'or (`/giving.html`) souffre d'un défaut de concurrence, permettant de spammer les requêtes pour dupliquer les fonds virtuels de manière anormale.
* **Contrôle d'accès fonctionnel insuffisant** : L'accès à la route premium repose uniquement sur une vérification de solde ou de statut facilement contournable une fois l'or dupliqué.
* **Exécution de code non sécurisée (RCE via Eval / Parseur)** : La fonctionnalité de calculatrice (`/api/calculate`) évalue les entrées utilisateur sans filtrage strict, permettant d'injecter du code Node.js et d'exploiter l'objet global pour charger des modules système.
