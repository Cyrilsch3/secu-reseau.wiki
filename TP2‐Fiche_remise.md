# TP2 — Fiche de surface d'attaque d'ACME

Note : Les manipulations techniques, captures d'écran et analyses ont été réalisées par mes soins ; Gemini a été utilisé uniquement comme aide à la structuration et à la mise en forme rédactionnelle de ce rapport.(Excepté au moment ou ça coinçait, utilisé dans un but de troubleshooting).

Nom / identifiant : **Schweicher Cyril / HE134050**

Date : **14 Novembre 2026**

Position d'observation : Kali, hôte des deux réseaux Docker du labo.

## Carte observée

| IP | Ports et protocoles testés | Services / versions identifiées | Limites / vérifications restantes |
|---|---|---|---|
| 172.21.0.10 | TCP 8080 (HTTP) | Apache HTTP Server 2.4.49 | Vulnérabilité Path Traversal (CVE-2021-41773) confirmée. |
| 172.21.0.11 | TCP 22 (SSH) | SSH (version exacte à confirmer) | Pas de test d'authentification ou de bruteforce réalisé. |
| 172.21.0.13 | TCP 6379 | Redis | Base de données clé-valeur accessible (script nmap redis-info). |
| 172.22.0.12 | TCP 3306 | MySQL / MariaDB 8.0.43 | Connecté via compte root fourni. Test d'accès anonyme non réalisé. |
| 172.22.0.13 | TCP 445 (SMB) | Samba / NetBIOS | Partage public en lecture (anonyme) et staff authentifié (jdoe). |
| 172.22.0.14 | UDP 161 (SNMP) | Cisco IOS 15.7(3)M3 (Routeur) | Profil matériel extrait via SNMPv2c. Pas de test d'écriture. |
| 172.19.0.2 | TCP 21 (FTP), TCP 6200 | vsftpd 2.3.4 | Backdoor confirmée (accès shell root sur le port 6200). |

Les adresses 172.21.0.1 et 172.22.0.1 sont les passerelles et sont exclues de cette liste de cibles.

## Constat 1

- **Observation et preuve :** Stockage d'un mot de passe de sauvegarde en clair et de données RH sensibles (salaires, IBAN). Preuve via les requêtes `SELECT * FROM system_config;` et `SELECT * FROM salaries;`.
- **Condition d'accès :** Accès authentifié à la base de données avec le compte administrateur fourni par l'énoncé (`root:enumR0ot`).
- **Risque / information réellement accessible :** Compromission de secrets d'infrastructure (`BaK-2024-c0ld!`) permettant un mouvement latéral, et fuite de données personnelles et financières critiques (salaires, comptes bancaires).
- **Ce que la preuve ne démontre pas :** La preuve ne démontre pas qu'un visiteur externe ou non authentifié peut lire ces tables directement depuis le réseau, puisque l'accès s'est fait avec un compte légitime à privilèges.
- **Protection proposée et vérification attendue :** Remplacer le mot de passe en clair par un hachage.

## Constat 2

- **Observation et preuve :** Vulnérabilité Path Traversal sur le serveur web. Preuve via la commande `curl -sS --path-as-is 'http://172.21.0.10:8080/icons/.%2e/.%2e/.%2e/.%2e/etc/passwd'` qui affiche le contenu du fichier système.

<img width="630" height="389" alt="image" src="https://github.com/user-attachments/assets/7261ca54-3d02-4a41-b0a5-c92d19a27062" />


- **Condition d'accès :** Requête HTTP modifiée envoyée sur un répertoire spécifique configuré en `Alias` (ici `/icons/`) avec des droits d'accès ouverts sur un serveur Apache 2.4.49.
- **Risque / information réellement accessible :** Lecture non autorisée de fichiers locaux du système (Local File Inclusion), permettant d'extraire la liste des utilisateurs système, des configurations internes ou du code source.
- **Ce que la preuve ne démontre pas :** La preuve démontre la lecture de fichiers, mais pas l'exécution de code à distance (RCE) ni l'obtention d'un shell interactif (contrairement à la cible vsftpd de la mission 4).
- **Protection proposée et vérification attendue :** Mettre à jour Apache vers une version supérieure (ex: 2.4.51). Vérifier que l'application web fonctionne toujours correctement (non-régression) et s'assurer que la directive par défaut `Require all denied` est appliquée à la racine du système de fichiers.

## Synthèse

La priorité absolue est de patcher le serveur Apache (CVE-2021-41773) et la backdoor vsftpd, car elles exposent le système à une compromission directe depuis le réseau. Immédiatement après, il faut sécuriser le mot de passe en clair dans MySQL pour bloquer toute escalade de privilèges en cas d'intrusion initiale.

## Traces conservées

- **Sorties Nmap :** Résultats des balayages `-sn` (découverte), `-sV` (versions) et des scripts NSE (`redis-info`, `http-methods`).
- **PCAP et paquet commenté :** Fichier `reseau.pcapng`. Le filtre `tshark -Y snmp` a prouvé que la *community string* `public` transite en texte clair.
- **Preuve pour Moodle :**

<img width="642" height="808" alt="image" src="https://github.com/user-attachments/assets/89da667a-2154-4940-90ce-aac034ee3349" />

<img width="468" height="219" alt="image" src="https://github.com/user-attachments/assets/db7a2991-652c-44b0-82e6-678950a1e78b" />


