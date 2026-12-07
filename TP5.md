# TP5 — Sécurité web : contrôle d'accès et authentification

Note : Les manipulations techniques, captures d'écran et analyses ont été réalisées par mes soins ; Gemini a été utilisé uniquement comme aide à la structuration et à la mise en forme rédactionnelle de ce rapport.(Excepté au moment ou ça coinçait, utilisé dans un but de troubleshooting).

## Mission 1 : Regarder le panier d'un autre client (IDOR)

Modification de la valeur numérique `bid` dans le *Session Storage* du navigateur pour accéder au panier d'un autre utilisateur sans autorisation.

* **Mécanisme (A01 Broken Access Control) :** Le serveur fait confiance à l'identifiant de panier envoyé par le navigateur (`bid`) sans vérifier qu'il appartient bien à l'utilisateur connecté.
* **Défense :** Vérifier côté serveur, à chaque requête, que l'objet demandé appartient à l'utilisateur authentifié.

<img width="1395" height="507" alt="image" src="https://github.com/user-attachments/assets/1dbc55fc-fbc9-4532-b355-e5ffd97a4586" />

---

## Mission 2 : Se connecter en administrateur (Force brute)

Récupération de l'adresse e-mail de l'administrateur (`admin@juice-sh.op`) directement dans les avis des produits.

<img width="618" height="142" alt="image" src="https://github.com/user-attachments/assets/f0fc2944-b5a9-4461-b48a-af776a39b1db" />

Automatisation des tentatives de connexion avec `ffuf` contre l'API `/rest/user/login` à l'aide d'une wordlist, révélant le mot de passe faible `admin123` (code HTTP 200).

<img width="684" height="627" alt="image" src="https://github.com/user-attachments/assets/f958fdc3-455f-437b-9409-9d1b1d6f04e3" />

Connexion réussie sur la boutique avec le compte administrateur.

* **Mécanisme (A07 Authentication Failures) :** Combinaison d'un mot de passe faible par défaut et de l'absence de limitation du nombre de tentatives de connexion.
* **Défense :** Imposer une politique de mots de passe forts, mettre en place du *rate limiting* (ralentissement/blocage après échecs), activer la MFA et supprimer les comptes par défaut.

<img width="1627" height="551" alt="image" src="https://github.com/user-attachments/assets/e8f5b666-945b-40dc-8207-aba66490a3fb" />

---

## Mission 2b : Fabriquer son propre compte administrateur (Mass Assignment)

Interception de la requête d'inscription (`POST /api/Users`) dans Burp Suite et ajout manuel du champ `"role": "admin"` dans le corps JSON.

<img width="1150" height="569" alt="image" src="https://github.com/user-attachments/assets/5490b407-aed1-476e-b312-8dcb9e192b50" />

Connexion avec le compte nouvellement créé (`test123456@gmail.com`), disposant directement des droits d'administration (*Administration* visible dans le menu).

* **Mécanisme (A01 Broken Access Control) :** Le serveur enregistre directement tous les champs JSON envoyés par le client (*Mass Assignment*) sans filtrer les attributs sensibles.
* **Défense :** Définir une liste blanche des champs autorisés lors de l'inscription et fixer le rôle côté serveur uniquement.

<img width="1691" height="772" alt="image" src="https://github.com/user-attachments/assets/2d9171bc-ff8e-427f-8153-44180f9c02fc" />

---

## Mission 3 : Passer une commande avec un total négatif (Faille de logique métier)

Interception de la requête d'ajout au panier (`POST /api/BasketItems`) dans Burp Suite pour remplacer la quantité par une valeur négative (`-100`).

<img width="1184" height="662" alt="image" src="https://github.com/user-attachments/assets/65bfbee8-0904-4e42-a422-31080085cae8" />

Le panier affiche un montant total négatif (`-199.00¤`), et la validation de la commande déclenche le flag.

* **Mécanisme (A06 Insecure Design) :** L'API vérifie uniquement que la quantité est un nombre, sans contrôler les règles métier (quantité strictement positive).
* **Défense :** Valider les règles métier côté serveur (`quantité > 0` et `total >= 0`) et ne jamais faire confiance aux valeurs calculées ou envoyées par le client.

<img width="793" height="96" alt="image" src="https://github.com/user-attachments/assets/1c182131-9c57-445d-9294-b4e388d64861" />

<img width="1465" height="650" alt="image" src="https://github.com/user-attachments/assets/8f1d9c4c-f07f-4f77-9bfb-8e363b4f79f8" />

---

## Synthèse des défenses

| Attaque | Ce qui l'a permise | Défense côté serveur |
| :--- | :--- | :--- |
| **IDOR (Panier)** | Identifiant `bid` modifiable côté client sans vérification d'appartenance. | Vérifier à chaque requête que l'objet appartient à l'utilisateur connecté. |
| **Compte admin (Force brute)** | Mot de passe faible (`admin123`) et tentatives illimitées. | Politique de mots de passe forts, *rate limiting*, MFA. |
| **Compte admin (Mass Assignment)** | Acceptation du champ `"role": "admin"` envoyé par le client. | Liste blanche des champs acceptés, rôle défini côté serveur. |
| **Commande négative (A06)** | Absence de validation métier sur les quantités reçues par l'API. | Contrôler côté serveur que `quantité > 0` et `total >= 0`. |