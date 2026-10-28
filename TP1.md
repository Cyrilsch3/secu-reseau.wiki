# Mission 0 — Lancer la cible ACME

J'ai bien accès à la vitrine ACME

<img width="1710" height="893" alt="image" src="https://github.com/user-attachments/assets/cb5c13b1-e341-42eb-9c13-02889049d687" />

# Mission 1 — La vitrine 

D'après ce que l'on voit sur la page equipe (http://localhost:8080/equipe.html) : 

Les personnes dans l'équipe sont : 

* Jean Lefevre - CEO
* Sophie Maes - Responsable IT - s.maes@acme-be.example
* Karim Haddad - Developpeur - k.haddad@acme-be.example

Les formats des mails se font de la manière suivante : premiere lettre du prenom, point, nom, @acme-be.example

Dans le code source de la page d'accueil http://localhost:8080/blog.html, on voit une phrase cachée : _"TODO (KH) retirer avant prod : ancienne sauvegarde dans /interne-old/ . flag ACME{html_source_oublie}"_

On peut donc accéder à cette page via l'url http://localhost:8080/interne-old/index.html

<img width="895" height="377" alt="image" src="https://github.com/user-attachments/assets/a9b43ddd-f55c-46ca-9e46-61a0722a446f" />

On voit ici un flag ACME{robots_cache_le_backup} ainsi que d'autres informations très utile comme le fait que le portail webmail et le VPN utilise le même couple identifiant/mot de passe que la session windows

On découvre aussi une nouvelle personne qui est M. Vandenberghe, l'administrateur système.

On à ensuite accès à une nouvelle page qui est la page d'accès au webmail : http://localhost:8080/webmail.html

<img width="446" height="390" alt="image" src="https://github.com/user-attachments/assets/287fa727-640a-4e45-b7d1-afd4431b7db4" />

Dans le code source de cette page, on voit que les identifiants et mots de passes sont transmis en clair et que HTTPS et MFA est prévu après la migration VPN.

D'après ce que l'on voit sur la page blog (http://localhost:8080/blog.html) : 

_"Notre CEO Jean Lefevre representera ACME au salon EuroElec de Munich du 17 au 20 novembre. Il sera joignable uniquement par e-mail pendant cette periode."_

On sait donc que du 17 au 20 novembre, le CEO sera absent et joignable uniquement par mail.

D'après ce que l'on voit sur la page contact (http://localhost:8080/contact.html) : 

Les questions générale se font sur le mail : communication@acme-be.example

Les factures fournisseurs sont géré par le service comptabilité géré par Nadia Peeters. L'email correspondant est factures@acme-be.example et les emails sont traité chaque vendredi.

# Mission 2 — Les fichiers parlent

Sur la page d'accueil, on va dans la médiateque pour avoir accès à l'index des différents fichier du site (http://localhost:8080/files/) : 

**http://localhost:8080/files/equipe-2024.jpg : **

Une photo du plan d'équipe sur laquelle on voit le SSID du WIFI invité qui est ACME-GUEST

On à aussi un flag (le mdp du wifi) qui est ACME{zoom_sur_le_post_it}

**http://localhost:8080/files/logo.png**

Rien d'intéressant

**http://localhost:8080/files/notes.txt**

Une note qui dit : _"TODO (MV) : desactiver l'autoindex de /files/, sinon tout ce dossier reste public."_. Ce qui est actuellement le cas, ce dossier est en public.

Un jeton de demo en base64 : QUNNRXtiYXNlNjRfZmFjaWxlX2FfbGlyZX0=

**procedure-vpn.docx** est un dossier que l'on ne peut pas ouvrir.

**http://localhost:8080/files/qr.png** est le QR code d'accès au wifi 

**http://localhost:8080/files/rapport-2025.pdf** nous dit que le CA est en hausse, qu'un site e-commerce est en préparation et que le contact presse est  communication@acme-be.example

**http://localhost:8080/files/siege.jpg** est une photo du siège de l'entreprise

# Mission 3 — Les fichiers qui mentent 

## Commande file :

On obtient certaine info. On sait que certaine photo on été prise avec un iphone 13, que l'entreprise utilise Microsoft Word 2007+ et on obtient des description pour les photos.

## Commande binwalk

On sait que logo.png contient un fichier compressé qui s'appel secret.txt

<img width="628" height="221" alt="image" src="https://github.com/user-attachments/assets/df355715-60e8-4fa4-b951-70f72a8cea25" />

procedure-vpn.docx contient beaucoup de fichier compressé.

## Commande unzip

On extrait les fichier caché via dans logo.png et procedure-vpn.docx. On obtient de nouveau fichier et on peut enfin lire le fichier secret.txt qui contient un flag : "_Flag cache dans le fichier : ACME{binwalk_zip_planque}_"

On voit aussi un nouveau flag dans word/document.xml qui se trouvait dans procedure-vpn.docx : "_Jeton de suivi : ACME{docx_chemin_interne}_"

On à aussi le nom d'un user qui ne fait pas partie de l'équipe affichée sur le site web : C:\Users\m.vandenberghe

## Commande base64 -d

Permet de décoder la chaine en base64 trouvée à la mission 2.

La commande est base64 -d QUNNRXtiYXNlNjRfZmFjaWxlX2FfbGlyZX0= ce qui nous donne ACME{base64_facile_a_lire} (n'a pas fonctionné pour moi donc j'ai utilisé un décodeur en ligne)

<img width="834" height="488" alt="image" src="https://github.com/user-attachments/assets/3dfa8078-d9f7-47eb-8902-a9dc0eaa782a" />

## Commande zbarimg

Pour décoder des QR code.
 
On décode l'image qr.png ce qui nous donne un nouveau flag : QR-Code:WIFI:S:ACME-Guest;T:WPA;P:ACME{qr_code_scanne}

# Mission 4 — L'entreprise vue des sources publiques en ligne

### Whois ephec.be

ephec.be à été enregistré le lundi 19 janvier 1998 par le registar BELNET

<img width="574" height="397" alt="image" src="https://github.com/user-attachments/assets/1f559564-e02a-402e-9f8a-845baa5fba19" />

### dig ephec.be MX +short

0 ephec-be.mail.protection.outlook.com.

### dig ephec.be TXT +short

<img width="621" height="177" alt="image" src="https://github.com/user-attachments/assets/56f1230c-057d-4072-8739-2b49f7e28a68" />

On sait que l'ephec utilise Outlook et Adobe

### Sous domaine intéressant de ephec.be sur le site https://crt.sh/?q=ephec.be

* vpn.ephec.be
* vpn-lln.ephec.be
* mail.ephec.be
* moodleadmin.ephec.be
* devweb.ephec.be
* old-inginious.ephec.be

### Scan spiderfoot

On remarque qu'un scan spiderfoot sur un nom de domaine est extrêmement révélateur. Il permet de regrouper toute les informations trouvée dans la mission  4 via les divers outils, tout ça en un seul endroit.

<img width="1171" height="578" alt="image" src="https://github.com/user-attachments/assets/5f8b22dc-da06-4e81-8b1c-dee5bb94c65c" />
<img width="934" height="534" alt="image" src="https://github.com/user-attachments/assets/d9e4ab76-3f2b-44a7-8c04-14156be73e36" />

# Mission 5 — Le profil de la cible (Synthèse)

### Personnel de l'entreprise

* Jean Lefevre - CEO - j.lefevre@acme-be.example
* Sophie Maes - Responsable IT - s.maes@acme-be.example
* Karim Haddad - Developpeur - k.haddad@acme-be.example
* M. Vandenberghe - Administrateur système - m.vandenberghe@acme-be.example
* Nadia Peeters - Service Comptabilité - factures@acme-be.example

| Question du fraudeur | Votre réponse | Source |
| :--- | :--- | :--- |
| **Qui** dois-je convaincre de faire un virement ? | Nadia Peeters Qui gère le service comptabilité (factures@acme-be.example)|http://localhost:8080/contact.html |
| Au **nom de qui** vais-je écrire ? | Jean Lefevre - CEO | http://localhost:8080/blog.html |
| Quelle **adresse e-mail** vais-je imiter ? (déduite, pas publiée) | j.lefevre@acme-be.example | http://localhost:8080/blog.html |
| **Quand** frapper ? | Du 17 au 20 novembre, quand le CEO sera absent et joignable uniquement par mail | http://localhost:8080/blog.html |
| Quels **détails internes** rendront mon message crédible ? (au moins 2) | Parler de M. Vandenberghe qui n'est pas mentionné sur le site. Indiquer aussi qu'il a donner le feu vert pour modifier les id et mdp des sessions windows qui sont identique à l'authentification du VPN |http://localhost:8080/interne-old/index.html |
| Par **quel portail** l'employé se connecte-t-il ? |Sur le webmail ACME |http://localhost:8080/webmail.html |

### Récapitulatif des flags : 

* Dans code source interne-old : ACME{html_source_oublie}
* Dans oage interne-old : ACME{robots_cache_le_backup}
* Sur la phot equipe-2024.jpg, sur le post-it : ACME{zoom_sur_le_post_it}
* Dans fichier caché du logo : ACME{binwalk_zip_planque}
* Dans document.xml : ACME{docx_chemin_interne}
* Décodage base64 : ACME{base64_facile_a_lire}
* Dans QR code wifi : ACME{qr_code_scanne}

# Mission 6 — Le phishing kit : SET en labo isolé

La page http://localhost:8080/webmail.html  est cloné sur mon localhost 

<img width="880" height="600" alt="image" src="https://github.com/user-attachments/assets/b24fb276-d2c7-4cec-a2c7-55f82c71845c" />

Mon terminal set n'affiche malheureusement rien quand j'appuie sur "Se connecter"

<img width="933" height="522" alt="image" src="https://github.com/user-attachments/assets/03940d66-086d-4b0c-8244-e76bd797e145" />








