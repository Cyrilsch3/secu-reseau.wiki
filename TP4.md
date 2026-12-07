# Rapport TP4 — Sécurité Web (OWASP Juice Shop)

Note : Les manipulations techniques, captures d'écran et analyses ont été réalisées par mes soins ; Gemini a été utilisé uniquement comme aide à la structuration et à la mise en forme rédactionnelle de ce rapport.(Excepté au moment ou ça coinçait, utilisé dans un but de troubleshooting).

**Environnement :** Kali Linux, Burp Suite, `sqlmap`, `john` — Cible : OWASP Juice Shop (`http://127.0.0.1:3001`, base SQLite).

---

## Introduction : HTTPS vs Sécurité applicative

Le protocole **HTTPS** chiffre uniquement les échanges sur le réseau entre le navigateur et le serveur (ça protège contre l'écoute réseau ou le Man-in-the-Middle). Par contre, une fois que le serveur reçoit et déchiffre la requête, il la passe à l'application. Si le code est mal protégé (concaténation SQL ou affichage HTML non filtré), HTTPS transporte simplement l'attaque jusqu'au serveur sans la bloquer.

---

## Mission 1 — Connexion administrateur sans mot de passe (SQLi)

### Ce qu'on a fait
1. On a intercepté la requête de connexion `POST /rest/user/login` dans Burp Proxy et on l'a envoyée dans **Burp Repeater**.
2. On a remplacé l'email par `admin@juice-sh.op'--` (avec un mot de passe bidon) :
   * L'apostrophe `'` ferme la chaîne de caractères dans la requête SQL du serveur.
   * Les deux tirets `--` mettent en commentaire la fin de la requête, ce qui ignore la vérification du mot de passe.
3. Le serveur renvoie **`200 OK`** avec le token de session de l'administrateur.

<img width="1255" height="648" alt="image" src="https://github.com/user-attachments/assets/7e23407f-df8c-40cf-b947-a46a3076b438" />

### Comment corriger
Utiliser des **requêtes paramétrées** (*prepared statements*) pour que les entrées utilisateur soient traitées comme du texte simple et jamais comme du code SQL.

---

## Mission 2 — Extraction de la base de données (`UNION SELECT` & `sqlmap`)

### 1. Erreur SQL et structure de la requête
Sur la barre de recherche (`GET /rest/products/search?q=apple'`), l'ajout d'une apostrophe déclenche une erreur **`500 Internal Server Error`**. Le message d'erreur affiche directement la requête SQLite du serveur :
`SELECT * FROM Products WHERE ((name LIKE '%apple'%' OR description LIKE '%apple'%') ...`

On voit qu'il faut fermer la chaîne et les deux parenthèses avec `'))` avant d'injecter du SQL.

<img width="1259" height="731" alt="image" src="https://github.com/user-attachments/assets/a840ee9a-5d89-4b8b-b5c2-6fc08d97ebb9" />

### 2. Extraction manuelle avec `UNION SELECT`
Après avoir testé le nombre de colonnes, on trouve que la table `Products` en contient **10**. On injecte alors un `UNION SELECT` pour récupérer les colonnes `email` et `password` de la table `Users` à la place du nom et de la description des produits :
`GET /rest/products/search?q=apple'))%20UNION%20SELECT%201,email,password,4,5,6,7,8,9,10%20FROM%20Users--`

Le serveur affiche tous les comptes et leurs mots de passe hachés en MD5 dans la réponse JSON.

<img width="1272" height="774" alt="image" src="https://github.com/user-attachments/assets/1318b0f6-97a0-4c00-8733-5593d829c0e1" />

### 3. Vérification avec `sqlmap`
En lançant `sqlmap` sur le paramètre `q` avec `--prefix="'))"` et `--suffix="--"`, l'outil confirme automatiquement la faille `UNION` sur 10 colonnes sous SQLite. Il bloque en revanche sur le dump automatique à cause d'une limite de longueur sur le paramètre `q`, ce qui montre l'intérêt de savoir faire la requête à la main.

<img width="1335" height="245" alt="image" src="https://github.com/user-attachments/assets/0af9aa9a-fad8-4f70-b5fe-81bf863b3ea6" />

### Comment corriger
* Utiliser des **requêtes paramétrées** même pour les recherches `LIKE`.
* **Masquer les erreurs SQL** en production (ne jamais renvoyer la requête ou l'erreur SQLite au client).

---

## Bonus — Cassage d'un hash MD5

On a récupéré le hash MD5 du compte admin (`0192023a7bbd73250516f069df18b500`) et on l'a passé dans **John the Ripper** avec la wordlist `rockyou.txt`. Le mot de passe (`admin123`) est trouvé en moins d'une seconde car MD5 est beaucoup trop rapide et n'utilise pas de sel (*salt*). Il faudrait utiliser **bcrypt** ou **Argon2**.

<img width="749" height="252" alt="image" src="https://github.com/user-attachments/assets/15dd2608-4079-488b-a1a1-c207633bd2bf" />

---

## Mission 3 — Exécution de code dans le navigateur (DOM XSS & Stored XSS)

Contrairement aux injections SQL qui s'exécutent sur le **serveur**, les failles XSS exécutent du code JavaScript dans le **navigateur de la victime**.

### 1. DOM XSS (dans la recherche)
En tapant `<iframe src="javascript:alert('XSS')">` dans la barre de recherche, le navigateur interprète la balise et affiche immédiatement la pop-up. L'attaque ne touche ici que notre propre navigateur.

<img width="957" height="241" alt="image" src="https://github.com/user-attachments/assets/60b99d73-71c9-40cb-8dd6-efe04b1c24bd" />

### 2. Stored XSS (via création de compte)
Pour piéger un autre utilisateur (ici l'admin), on enregistre le script directement en base de données :
1. Le formulaire web bloquant les caractères spéciaux dans l'email, on a envoyé directement la requête `POST /api/Users/` dans **Burp Repeater** avec l'email `"<iframe src=\"javascript:alert('StoredXSS')\">@test.com"`. Le serveur accepte et répond **`201 Created`**.

<img width="1207" height="447" alt="image" src="https://github.com/user-attachments/assets/be719e89-9723-44af-b145-9ad24fd3ffeb" />

2. Quand on se connecte ensuite en **administrateur** et qu'on ouvre la page `/#/administration`, le navigateur charge la liste des utilisateurs et exécute automatiquement la pop-up `StoredXSS`. En situation réelle, cela permettrait de voler le token de session de l'admin.

<img width="1192" height="463" alt="image" src="https://github.com/user-attachments/assets/75bdc599-bec4-4b06-b12d-caba8c376276" />

### Comment corriger
* **Échapper les caractères spéciaux HTML** (`<`, `>`, `"`, `'`) avant de les afficher dans la page.
* **Valider le format de l'email côté serveur** (et pas seulement dans le navigateur).
* Ajouter un en-tête **CSP (*Content-Security-Policy*)** pour bloquer les scripts inline et `javascript:`.

---

## Résumé

| Faille | Où ça s'exécute | Risque principal | Protection |
| :--- | :--- | :--- | :--- |
| **SQL Injection** | Serveur (SQLite) | Connexion sans mot de passe, vol de la BDD | Requêtes paramétrées |
| **DOM XSS** | Navigateur (local) | Exécution de JS via l'URL ou un champ | Échappement HTML |
| **Stored XSS** | Navigateur (victime) | Vol de session admin via données enregistrées | Validation serveur + Échappement + CSP |