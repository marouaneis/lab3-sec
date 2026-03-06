# lab3-sec
# Fiche de trace - Audit 

## Périmètre
* **Cible** : Émulateur de labo, cible autorisée.

## Configuration
* **Burp version** : Burp Suite Community Edition v2026.1.5 (Projet temporaire)
* **IP Hôte et Port Proxy** : `<IP_HOTE>`:`<PORT_PROXY>` (ex: 127.0.0.1:8080)
* **Date / Heure** : 06 Mars 2026 (capture entre 11:59:44 et 12:02:47)

## Preuves
<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/d568e801-4144-4a1b-946f-957439b6b1cb" />
<img width="1488" height="403" alt="image copy" src="https://github.com/user-attachments/assets/de2b9979-207d-4d4e-bfd2-219ed9da787d" />
<img width="383" height="400" alt="image copy 2" src="https://github.com/user-attachments/assets/827410e7-e57f-44f3-a067-ce474a3fae5d" />




### 1. Capture de l’historique
Deux requêtes principales sont visibles dans l'historique :
* **GET** `https://m.facebook.com/ig/login_via/app/?lid=...` (le 06/03 à 11:59:44)
* **GET** `http://doc.warda-studio.tech/` (le 06/03 à 12:02:47)

### 2. Détails d’une requête type (Headers + URL)
**Requête HTTP (Image 1)** :
```http
GET / HTTP/1.1
Host: doc.warda-studio.tech
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Linux; Android 8.0.0; Android SDK built for x86_64 Build/OSR1.180418.026) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/69.0.3497.100 Mobile Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Connection: keep-alive
```

**Requête de télémétrie (Image 2 & 3)** :
* **Méthode / URL** : `POST /service/update2?cup2key=8:2816698029&cup2hreq=...`
* **Host** : `update.googleapis.com`
* **Headers notables** : `X-Goog-Update-AppId`, `X-Goog-Update-Interactivity`, `X-Goog-Update-Updater`
* **Body** : Payload XML contenant des détails propres au système de l'émulateur (`<os platform="Android" version="8.0.0" arch="x86" ... />`).

---

## Analyse

### Quelles données transitent :
* **Informations de l'appareil (Fingerprinting)** : L'OS (Android 8.0.0 sur x86_64), la version des outils (Chrome 69), et des specs matérielles via XML (mémoire, architecture).
* **Paramètres en URL** : Des chaînes cryptiques et d'identifiants API (`cup2key`, `cup2hreq` vers Google APIs, ainsi que `lid` et autres fragments vers Facebook, probablement des tokens réseau ou d'identification).

### Risques potentiels :
* **Absence de chiffrement sur la navigation cible** : La requête vers le Host `doc.warda-studio.tech` se fait en clair pur (`HTTP` classique). Les échanges peuvent être vus et altérés en cours de route (Man-In-The-Middle / Écoute réseau).
* **Présence de tokens / identifiants en URL** : Le passage de paramètres qui semblent sensibles (pour du tracking ou une connexion) dans l'URL de requêtes GET vers `m.facebook.com`. Cette pratique présente le risque que ces valeurs leakent côté serveur dans les logs standard ou l'historique du navigateur client.
* **Absence d'en-têtes de sécurité côté client** : Exécution d'appels "aveugles" (pas de flag HSTS impliqué avant la transmission au domaine HTTP, requêtes de suivi sans restriction apparente).

---

## Recommandations défensives

* **Minimiser les données (Principe du moindre privilège)** : Limiter les informations de type User-Agent ou profils télémétriques, susceptibles de simplifier du "device fingerprinting". Ne transmettre que le nécessaire dans de possibles requêtes d'A/B testing ou de tracking.
* **Éviter le passage en URL des secrets** : Les clés cryptographiques (`cup2key...`), paramétrages sensibles, ou tokens (`lid`) ne doivent jamais figurer dans l'URL. Ils doivent être placés au niveau des headers HTTP chiffrés (ex : Header "Authorization") ou dans le payload `POST`.
* **Sécuriser les communications (HTTPS obligatoire)** : Désactiver purement et simplement les endpoints sur HTTP 80 sur le serveur `doc.warda-studio.tech`. Mettre en place la règle **HSTS** (Strict-Transport-Security) pour protéger l'utilisateur contre les downgrades de protocole malicieux. 
* **Sécuriser les cookies côté serveur** : Même s'ils ne sont pas directement illustrés dans la liste ci-dessus, tout futur jeton d'état devra impérativement comporter les drapeaux `Secure` (envoi sur HTTPS uniquement), `HttpOnly` (inaccessible en JavaScript XSS), et `SameSite` pour les politiques strictes.
* **Appliquer de bonnes pratiques Android** : Dans le code de l'application, spécifier un fichier `network_security_config.xml` pour forcer `cleartextTrafficPermitted="false"`, interdisant ainsi à l'application mobile d'initier une requête HTTP non chiffrée.
