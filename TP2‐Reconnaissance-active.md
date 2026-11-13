# Mission 1 — Cartographier et justifier ses observations
## 1a — Qui répond ?

**sudo nmap -sn 172.21.0.0/24**

172.21.0.10 : MAC Address: C2:F7:C8:9D:C5:8D (Unknown)

172.21.0.11 : MAC Address: FA:CF:25:A2:E7:65 (Unknown)

172.21.0.13 : MAC Address: 22:0A:37:A9:6C:3E (Unknown)

172.21.0.14 : MAC Address: 6E:F5:54:1E:2E:3B (Unknown)

Nmap scan report for 172.21.0.1 : Host is up.

Nmap done: 256 IP addresses (5 hosts up) scanned in 3.05 seconds


**sudo nmap -sn 172.22.0.0/24**

172.22.0.12 : MAC Address: 12:E2:8B:06:61:C3 (Unknown)

172.22.0.13 : MAC Address: B6:4F:75:B3:6D:62 (Unknown)

172.22.0.14 : MAC Address: A6:C4:94:C4:92:B5 (Unknown)

Nmap scan report for 172.22.0.1 : Host is up.

Nmap done: 256 IP addresses (4 hosts up) scanned in 3.02 seconds

## 1b — Quels ports, quels services ?

**nmap -sV -oN ~/tp2-traces/scan-dmz.txt 172.21.0.10,11,13,14**

On voit que sur 172.21.0.10, on à un port ouvert : 80/tcp open  http    Apache httpd 2.4.69 ((Unix))

Sur 172.21.0.11 : 22/tcp open  ssh    OpenSSH 8.9p1 Ubuntu 3ubuntu0.18 (Ubuntu Linux; protocol 2.0)

Sur 172.21.0.13 : 6379/tcp open  redis   Redis key-value store 7.4.11

**nmap -sV -oN ~/tp2-traces/scan-lan.txt 172.22.0.12,13,14**

Sur 172.22.0.12 : 3306/tcp open  mysql   MySQL 8.0.43

Sur 172.22.0.13 : 139/tcp open  netbios-ssn Samba smbd 4 et 445/tcp open  netbios-ssn Samba smbd 4

Sur 172.22.0.14 : 161/udp open  snmp    SNMPv1 server; SNMP Laboratories (formerly 'pysnmp') SNMPv3 server (public) / Service Info: Host: enum-edge-router-01

## 1c — Comparer deux façons de scanner

Le scan SYN (-sS) nécessite sudo

Le scan CONNECT (-sTà n'a pas besoin de sudo

## 1d — Un script pour une question précise

Sur le serveur Web (172.21.0.10) : Le script par défaut a révélé Potentially risky methods: TRACE

Sur le serveur Redis (172.21.0.13) : Le script ciblé redis-info a retourné un bloc de données système complet. Ceci constitue une preuve de vulnérabilité majeure démontrant que la base de données est accessible sans aucune authentification.


#  Mission 2 — Faire parler les services

## 2a — Service SMB (172.22.0.13) : Fuite d'informations internes
* **Preuve :** La commande `smbclient //172.22.0.13/public -U '%' -N` a permis de lire le fichier `policy.txt` révélant le compte de service `adminservice`. Ensuite, l'accès au partage `staff` avec un compte standard a permis de lire le fichier `staff_roster.txt`, qui indique précisément où est stocké le mot de passe de ce compte de sauvegarde (table MySQL `system_config`).
* **Condition d'accès :** Accès anonyme (invité) pour le partage public, et accès authentifié légitime (compte fourni `jdoe`) pour le partage staff.
* **Risque :** Fuite d'informations critiques d'infrastructure (Credential Access / Discovery). Un simple employé ou un visiteur peut cartographier l'infrastructure technique et préparer une attaque ciblée.
* **Recommandation :** Appliquer une politique stricte sur la classification des documents. Ne jamais écrire l'emplacement des mots de passe dans des fichiers textes ou mémos accessibles aux utilisateurs standards.

## 2b — Service MySQL (172.22.0.12) : Stockage de secret en clair et données RH
* **Preuve :** La requête `SELECT * FROM system_config;` sur la base `employees` a permis d'extraire en clair le mot de passe de sauvegarde : `BaK-2024-c0ld!`. De plus, la requête `SELECT * FROM salaries;` a exposé des données métier très sensibles (salaires annuels et coordonnées bancaires IBAN des employés).
* **Condition d'accès :** Authentification réussie avec le compte d'administration fourni (`root`). *Note : cela prouve la mauvaise pratique de stockage, mais ne démontre pas qu'un invité non authentifié pourrait lire ces tables depuis le réseau.*
* **Risque :** Si la base de données est compromise, l'attaquant obtient directement un mot de passe valide pour un autre service critique (mouvement latéral potentiel vers le serveur de sauvegarde) et accède à des données hautement confidentielles (fuite de données personnelles et financières).
* **Recommandation :** Ne jamais stocker de mots de passe en clair dans une base de données. Utiliser un algorithme de hachage fort (ex: Argon2 ou bcrypt) avec un sel, ou déléguer la gestion des secrets d'infrastructure à un outil dédié (Vault). Séparer les bases de données RH des configurations techniques.




