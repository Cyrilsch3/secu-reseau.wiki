# Mission 1 — Cartographier et justifier ses observations

Note : Les manipulations techniques, captures d'écran et analyses ont été réalisées par mes soins ; Gemini a été utilisé uniquement comme aide à la structuration et à la mise en forme rédactionnelle de ce rapport.(Excepté au moment ou ça coinçait, utilisé dans un but de troubleshooting).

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

## 2a — Service SMB (172.22.0.13) : Fuite d'informations
* **Preuve :** `smbclient` montre que l'invité lit `policy.txt` (révélant le compte `adminservice`) et l'utilisateur `jdoe` lit `staff_roster.txt` (indiquant l'emplacement d'un mot de passe dans MySQL).

* **Condition :** Accès invité (partage public) et compte fourni (partage staff).
* **Risque :** Découverte de l'infrastructure (Reconnaissance) facilitant une attaque ciblée.
* **Recommandation :** Restreindre l'accès aux documents internes et ne jamais documenter l'emplacement des secrets.

## 2b — Service MySQL (172.22.0.12) : Secret en clair et données RH
* **Preuve :** La table `system_config` contient le mot de passe `BaK-2024-c0ld!` en clair. La table `salaries` expose les salaires et IBAN des employés.
* **Condition :** Accès administrateur (`root`) fourni.
* **Risque :** Fuite de données critiques et compromission d'autres services (Credential Access).
* **Recommandation :** Hacher les mots de passe (ex: bcrypt) et isoler les bases de données RH des configurations techniques.

### 2c — Service SNMP (172.22.0.14) : Profilage matériel
* **Preuve :** `snmpwalk` révèle la version exacte de l'OS (`Cisco IOS 15.7(3)M3`) et le contact (`noc@enum.lab`).
* **Condition :** Secret partagé trivial (community `public`).
* **Risque :** Ciblage de vulnérabilités (CVE) spécifiques à l'OS et ingénierie sociale (Discovery).
* **Recommandation :** Modifier la community `public`, filtrer les IP de management (ACL) et migrer vers SNMPv3 pour le chiffrement.

### 2d — Analyse de traces réseau (tshark)
* **Preuve :** La lecture du fichier PCAP prouve que la *community* SNMP (`public`) transite en texte clair sur le réseau. Le balayage TCP furtif (port 445) est également visible.
* **Condition :** Pouvoir écouter le trafic sur le segment réseau (accès direct ou interception passive).
* **Risque :** Vol de secrets d'authentification (Credential Access). Un observateur qui n'a pas vu le terminal peut lire le mot de passe simplement en écoutant le réseau.
* **Recommandation :** Rallonger le mot de passe est inutile sans chiffrement. Il est impératif de migrer vers SNMPv3 pour chiffrer les échanges. *(Note : Le PCAP montre les paquets, mais ne permet pas de prouver qu'un IDS a déclenché une alerte).*

# Mission 3 — Une version, une CVE, une preuve

## Exploitation de la CVE-2021-41773 (Apache HTTP Server 2.4.49)
* **Preuve :** L'envoi d'une requête HTTP modifiée via `curl --path-as-is` ciblant le répertoire `/icons/` avec l'encodage `.%2e` a permis de réaliser un saut de répertoire (Path Traversal) et d'afficher le contenu du fichier système `/etc/passwd`.
* **Condition :** Le serveur doit exécuter la version vulnérable d'Apache (2.4.49). Le répertoire ciblé (ici `/icons/`) doit exister sous forme d'Alias et posséder la directive `Require all granted`.
* **Risque :** Accès non autorisé aux fichiers du système d'exploitation (Local File Inclusion / Path Traversal). Un attaquant peut lire des fichiers de configuration, des mots de passe hachés (comme `/etc/shadow` sous certaines conditions) ou le code source de l'application.
* **Recommandation :** Mettre à jour le serveur Apache vers une version corrigée (2.4.51 ou supérieure) et s'assurer que la directive `Require all denied` est appliquée par défaut sur le système de fichiers pour appliquer le principe de moindre privilège.

# Mission 4 — Extension : Backdoor vsftpd 2.3.4
* **Différence avec la Mission 3 :** La faille Apache (Path Traversal) de la M3 limitait l'attaquant à la **lecture de fichiers** avec les droits restreints du serveur web. La backdoor vsftpd de la M4 offre un **shell interactif complet** avec les privilèges administrateur (`root`), c'est-à-dire l'exécution de commandes arbitraires.
* **Risque et Impact :** L'accès root total permet de prendre le contrôle absolu de la machine : installation de malwares/ransomwares, effacement des traces (logs), vol de secrets, et utilisation de la machine compromise comme point de rebond (mouvement latéral) pour attaquer le reste du réseau interne.
* **Protection ciblée :** Cette faille historique provient d'un code source légitime ayant été discrètement compromis. La vérification de l'intégrité des paquets (contrôle des signatures ou des empreintes cryptographiques comme le SHA-256) avant installation aurait empêché son déploiement. Sur le plan réseau, un pare-feu bloquant les connexions entrantes sur des ports non standard (comme le 6200 ouvert par la backdoor) aurait bloqué l'accès au shell.



