# TP1 — OSINT : l'empreinte d'une entreprise, du renseignement au phishing

Note : Les manipulations techniques, captures d'écran et analyses ont été réalisées par mes soins ; Gemini a été utilisé uniquement comme aide à la structuration et à la mise en forme rédactionnelle de ce rapport.(Excepté au moment ou ça coinçait, utilisé dans un but de troubleshooting).

## Mission 0 — Lancer la cible ACME

Accès confirmé à la vitrine locale d'ACME-BE (`http://localhost:8080`).

<img width="1710" height="893" alt="image" src="https://github.com/user-attachments/assets/cb5c13b1-e341-42eb-9c13-02889049d687" />

---

## Mission 1 — La vitrine (Informations publiques vs fuites)

### 1. Informations publiées volontairement
* **Équipe (`equipe.html`) :**
  * Jean Lefevre — CEO (`j.lefevre@acme-be.example` déduit)
  * Sophie Maes — Responsable IT (`s.maes@acme-be.example`)
  * Karim Haddad — Développeur (`k.haddad@acme-be.example`)
  * *Format des e-mails :* `premiere_lettre_prenom.nom@acme-be.example`
* **Actualités (`blog.html`) :** Jean Lefevre est en déplacement au salon EuroElec de Munich du **17 au 20 novembre** (joignable uniquement par e-mail).
* **Contact (`contact.html`) :**
  * Contact général : `communication@acme-be.example`
  * Comptabilité / factures fournisseurs : **Nadia Peeters** (`factures@acme-be.example`, traitement chaque vendredi).

### 2. Fuites involontaires (ce qui n'aurait pas dû être visible)
* **Code source de `blog.html` :** Commentaire oublié révélant un dossier de sauvegarde `/interne-old/` et le flag `ACME{html_source_oublie}`.
* **Dossier caché `/interne-old/index.html` :**
  * Révèle le flag `ACME{robots_cache_le_backup}`.
  * Indique que le **webmail et le VPN partagent les mêmes identifiants que la session Windows**.
  * Mentionne **M. Vandenberghe** (administrateur système), absent de la page équipe officielle.

<img width="895" height="377" alt="image" src="https://github.com/user-attachments/assets/a9b43ddd-f55c-46ca-9e46-61a0722a446f" />

* **Portail Webmail (`webmail.html`) :** Le code source indique que les identifiants circulent en clair (HTTP) et que le HTTPS + MFA ne sont pas encore activés.

<img width="446" height="390" alt="image" src="https://github.com/user-attachments/assets/287fa727-640a-4e45-b7d1-afd4431b7db4" />

---

## Mission 2 — Les fichiers parlent (`/files/`)

Le répertoire `/files/` a l'option **autoindex** activée : tout son contenu est listé publiquement.

* **`equipe-2024.jpg` :** Un post-it visible en arrière-plan révèle le SSID Wi-Fi invité (`ACME-GUEST`) et son mot de passe : `ACME{zoom_sur_le_post_it}`.
* **`notes.txt` :** Note interne de M. Vandenberghe (`TODO (MV) : desactiver l'autoindex de /files/`) contenant un jeton encodé en Base64 : `QUNNRXtiYXNlNjRfZmFjaWxlX2FfbGlyZX0=`.
* **`rapport-2025.pdf` :** Annonce un projet de site e-commerce en cours et mentionne le contact presse `communication@acme-be.example`.
* **`siege.jpg` & `qr.png` :** Photo du siège de l'entreprise et QR code d'accès au réseau Wi-Fi.

---

## Mission 3 — Les fichiers qui mentent (Analyse forensique légère)

* **`file` :** Identifie le vrai type des fichiers indépendamment de leur extension (photos prises avec un iPhone 13, documents Word 2007+).
* **`binwalk` & `unzip` :**
  * `logo.png` embarque une archive ZIP cachée contenant `secret.txt` $\rightarrow$ `ACME{binwalk_zip_planque}`.
  * `procedure-vpn.docx` (qui est en réalité une archive ZIP XML) contient dans `word/document.xml` le flag `ACME{docx_chemin_interne}` ainsi que le chemin interne `C:\Users\m.vandenberghe` (confirmant l'identifiant Windows de l'admin).

<img width="628" height="221" alt="image" src="https://github.com/user-attachments/assets/df355715-60e8-4fa4-b951-70f72a8cea25" />

* **`base64 -d` :** Décodage de la chaîne trouvée dans `notes.txt` (via `echo "QUNNRXtiYXNlNjRfZmFjaWxlX2FfbGlyZX0=" | base64 -d`) $\rightarrow$ `ACME{base64_facile_a_lire}`. *(Note : le Base64 est un simple encodage réversible, pas un chiffrement).*

<img width="834" height="488" alt="image" src="https://github.com/user-attachments/assets/3dfa8078-d9f7-47eb-8902-a9dc0eaa782a" />

* **`zbarimg` :** Lecture du QR code `qr.png` révélant la configuration Wi-Fi complète : `WIFI:S:ACME-Guest;T:WPA;P:ACME{qr_code_scanne}`.

---

## Mission 4 — L'entreprise vue des sources publiques (`ephec.be`)

* **Whois (`whois ephec.be`) :** Domaine enregistré le 19 janvier 1998 auprès du registrar **BELNET**.

<img width="574" height="397" alt="image" src="https://github.com/user-attachments/assets/1f559564-e02a-402e-9f8a-845baa5fba19" />

* **DNS (`dig ephec.be MX +short` et `TXT +short`) :**
  * Serveur mail (`MX`) hébergé chez **Microsoft 365 / Outlook** (`ephec-be.mail.protection.outlook.com`).
  * Enregistrements `TXT` (SPF) confirmant l'usage de services tiers (Microsoft, Adobe).

<img width="621" height="177" alt="image" src="https://github.com/user-attachments/assets/56f1230c-057d-4072-8739-2b49f7e28a68" />

* **Certificats publics (`crt.sh`) :** Sous-domaines exposés utiles à un attaquant : `vpn.ephec.be`, `vpn-lln.ephec.be`, `mail.ephec.be`, `moodleadmin.ephec.be`, `devweb.ephec.be`, `old-inginious.ephec.be`.
* **SpiderFoot (mode passif) :** Agrège automatiquement les enregistrements DNS, sous-domaines et adresses exposées sous forme de graphe.

<img width="1171" height="578" alt="image" src="https://github.com/user-attachments/assets/5f8b22dc-da06-4e81-8b1c-dee5bb94c65c" />
<img width="934" height="534" alt="image" src="https://github.com/user-attachments/assets/d9e4ab76-3f2b-44a7-8c04-14156be73e36" />

---

## Mission 5 — Le profil de la cible (Synthèse Fraude au CEO)

| Question du fraudeur | Réponse | Source |
| :--- | :--- | :--- |
| **Qui** convaincre de faire un virement ? | **Nadia Peeters** (Service comptabilité, `factures@acme-be.example`) | `contact.html` |
| Au **nom de qui** écrire ? | **Jean Lefevre** (CEO) | `equipe.html` / `blog.html` |
| Quelle **adresse e-mail** imiter ? | `j.lefevre@acme-be.example` (déduite du format `p.nom`) | `equipe.html` |
| **Quand** frapper ? | Du **17 au 20 novembre** (salon EuroElec à Munich, joignable uniquement par mail) | `blog.html` |
| Quels **détails internes** rendent le mail crédible ? | Citer **M. Vandenberghe** (admin sys), la migration VPN en cours ou le projet e-commerce | `interne-old/index.html` & `rapport-2025.pdf` |
| Par **quel portail** l'employé se connecte-t-il ? | Le portail **Webmail ACME** (`http://localhost:8080/webmail.html`) | `webmail.html` |

---

## Mission 6 — Le phishing kit (SET en labo isolé)

Clonage local du portail `http://localhost:8080/webmail.html` via **Social-Engineer Toolkit (`setoolkit`)** (*Credential Harvester Attack Method $\rightarrow$ Site Cloner*).

<img width="880" height="600" alt="image" src="https://github.com/user-attachments/assets/b24fb276-d2c7-4cec-a2c7-55f82c71845c" />

<img width="933" height="522" alt="image" src="https://github.com/user-attachments/assets/03940d66-086d-4b0c-8244-e76bd797e145" />

*(Note technique : dans la capture ci-dessus, SET n'affiche pas encore les identifiants car l'IP d'écoute ou la redirection `HARVESTER_REDIRECT` dans `/etc/setoolkit/set.config` intercepte le POST différemment selon la cible locale).*

### Points clés à retenir pour l'examen (Mission 6) :
* **Ce qui trahit la fausse page :** L'URL dans la barre d'adresse du navigateur (`http://127.0.0.1` au lieu du vrai domaine/port de l'entreprise) et l'absence de certificat HTTPS valide.
* **Pourquoi la MFA protège :** Même si l'attaquant récupère le couple identifiant/mot de passe sur sa fausse page, il ne peut pas se connecter sans le second facteur temporaire (application TOTP ou clé matérielle).
* **Pourquoi un gestionnaire de mots de passe protège :** Il vérifie automatiquement le domaine exact avant de remplir les champs ; sur un faux domaine, l'auto-remplissage ne se déclenche pas, ce qui alerte immédiatement l'utilisateur.

---

## Mission 7 — Recommandations pour ACME (Défense)

1. **Nettoyer le code et désactiver l'autoindex :** Supprimer les commentaires développeurs et anciens dossiers (`/interne-old/`), désactiver l'indexation automatique de `/files/` et nettoyer les métadonnées des fichiers publiés (`mat2`).
2. **Sécuriser l'authentification (Anti-phishing) :** Déployer **HTTPS** partout, activer la **MFA** sur le webmail et le VPN, et séparer les mots de passe Windows des accès externes.
3. **Procédure anti-fraude au CEO :** Imposer une double validation (appel téléphonique sur un numéro connu, jamais par retour de mail) pour tout virement urgent ou changement de RIB.