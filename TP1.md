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



