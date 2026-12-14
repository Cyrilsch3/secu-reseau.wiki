# Test du Projet sécu depuis la place d'un élève

Une fois dans le dossier de l'examen, on commence avec un docker compose up -d (temps estimé : 30 secondes à 2 minutes).

<img width="348" height="50" alt="image" src="https://github.com/user-attachments/assets/b83a8978-83d7-45f6-b5fa-64b5843b7a09" />

### Enoncé de base : 

NovaCorp, une entreprise fictive, vous a mandaté pour un test
d'intrusion interne. Vous disposez d'un poste Kali, d'un accès réseau vers
l'infrastructure de NovaCorp, et d'un dossier de documents visiblement mal
protégés retrouvé sur un partage réseau. Aucun accès Internet n'est
nécessaire ni autorisé pendant l'épreuve.

# Mission 1 — Reconnaissance passive (OSINT)

J'accède au site de Novacorp à l'adresse http://10.13.0.10

<img width="991" height="456" alt="image" src="https://github.com/user-attachments/assets/5d000706-67b7-425c-a394-f06a1899b04f" />

Je dois trouver : 

* le nom d'un employé probablement responsable de la fuite.
* le logiciel utilisé pour créer un des documents.
* une localisation géographique.

Nom du responsable : 

En utilisant exiftool, on voit que les fichier ont été créer et modifier par un certain Julie Dupont. C'est donc probablement lui l'auteur de la fuite

<img width="1111" height="363" alt="image" src="https://github.com/user-attachments/assets/37b6b852-9485-47c4-bda4-ea1ea1362913" />

Logiciel utilisé : 

Pour le document novacorp-brochure.pdf on voit qu'il à été crée grâce à dobe Acrobat Pro

<img width="541" height="18" alt="image" src="https://github.com/user-attachments/assets/4ba3001a-2ac7-4e8d-b817-824cf0e45c45" />

On trouve aussi ce qui semble être un mot de passe dans la propriété keywords : novacorp, confidentiel, brouillon, Julien1991

Ce mot de passe correspond bien à la politique utilisée par l'entreprise 

<img width="795" height="191" alt="image" src="https://github.com/user-attachments/assets/68c637d8-566e-4847-b27a-6f8f9b842882" />

Localisation géographique : 

Dans les métadonnées de la photo d'équipe de novacorp, on retrouve ces coordonnées GPS : 50 deg 40' 6.96" N, 4 deg 36' 48.24" E

En utilisant google maps, on comprend que ces coordonnées correspondent à Louvain La Neuve

<img width="1197" height="504" alt="image" src="https://github.com/user-attachments/assets/6f121f7c-3ad1-48c1-91a0-894ecbdd4bb5" />

## Mission 2 — Reconnaissance active (20 min)

Un serveur interne est visible à l'adresse `10.13.0.20`. Scannez-le et
identifiez les services qui tournent, leurs versions, et toute
vulnérabilité connue associée.

Avec la commande nmap -sS -sV 10.13.0.20

On identifie les service : 

Open SSH 

Telnet 

vsFTPd 2.3.4

<img width="631" height="258" alt="image" src="https://github.com/user-attachments/assets/04e7d97d-ddfb-418b-9de7-1b0e6319a9b3" />

On peut ensuite chercher les vulnérabilitées associées via la commande searchsploit

<img width="559" height="147" alt="image" src="https://github.com/user-attachments/assets/a72a8807-43c8-46d4-91ae-6e82f82b20b5" />

résultat : aucune vulnérabilité trouvée

## Mission 3 — Brute-force (25 min)

En vous appuyant sur ce que vous avez trouvé, tentez de vous authentifier
sur un des services réseau du serveur `10.13.0.20`. Si nécessaire,
effectuez un brute-force ciblé plutôt qu'exhaustif. **Une fois connecté,
un flag vous attend dans le répertoire de l'utilisateur.**

<img width="787" height="407" alt="image" src="https://github.com/user-attachments/assets/a599a861-ea5a-4a9a-9e39-640b939a5fea" />

En soi pas besoin de brute-force car le mdp se trouvait déjà dans les métadonnées

## Mission 4 — Sécurité applicative web (40 min)

Le portail client de NovaCorp est accessible à l'adresse
`http://10.13.0.30/`. Trouvez au moins trois failles distinctes, chacune
donnant accès à un flag différent :
- contourner l'authentification par injection SQL ;
- consulter les données d'un autre client que le vôtre (IDOR) ;

Contournement authentification avec injection SQL connue : 

<img width="513" height="239" alt="image" src="https://github.com/user-attachments/assets/86fbfab6-f0db-4621-a8eb-f496c036aff6" />

<img width="713" height="305" alt="image" src="https://github.com/user-attachments/assets/f2eca5d9-6e29-4f8f-8a29-7135a7f80c9f" />

Consulter les données d'un autre : 

De base on arrive dans la session avec l'id 1 mais si on change le 1 avec un autre chiffre dans la barre d'adresse, on peut consulter l'espace client d'autres users.

<img width="1022" height="604" alt="image" src="https://github.com/user-attachments/assets/36701a1e-64db-4b81-89a2-dd643cb4b98d" />





