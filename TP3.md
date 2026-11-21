1a

<img width="637" height="78" alt="image" src="https://github.com/user-attachments/assets/ed4bda4b-e5c2-47e6-a53b-ae4e76666f89" />

1b 

<img width="667" height="254" alt="image" src="https://github.com/user-attachments/assets/cee2e1f8-eadb-49da-b396-1385d9ac9f11" />

1c

<img width="637" height="239" alt="image" src="https://github.com/user-attachments/assets/d707bdf1-54ad-4650-be6e-47d0ce78e048" />

On voit bien que l'on voit identifiant et mot de passe en clair sur wireshark

<img width="649" height="305" alt="image" src="https://github.com/user-attachments/assets/bb99a56b-9aeb-4c28-a3f6-5e35bd63d74b" />

ex2 :
 
dig 

<img width="579" height="390" alt="image" src="https://github.com/user-attachments/assets/8e7d5edf-d28f-4b39-b080-80226b25c97f" />

cache dns 

<img width="627" height="176" alt="image" src="https://github.com/user-attachments/assets/b4c369c8-77a4-4329-b976-d6d6fc3a953c" />

ex 3 

capture 1 

<img width="608" height="395" alt="image" src="https://github.com/user-attachments/assets/40c431cf-3ce3-4042-97d3-1bbe822e9a63" />

# TP3 — Attaques Réseau et Contre-mesures (SEED Labs)

Ce dépôt présente les résultats, observations et analyses techniques des trois travaux pratiques réalisés dans un environnement isolé Docker (`10.9.0.0/24`) sur Kali Linux.

---

## Exercice 1 : Empoisonnement de cache ARP (ARP Spoofing) et Attaque MITM

### 1. Validation des vecteurs d'injection ARP (Tasks 1A, 1B et 1C)

L'objectif consiste à associer l'adresse IP d'une machine cible à l'adresse MAC de l'attaquant dans le cache ARP de la victime en forgeant des trames Ethernet/ARP via Scapy.

* **Task 1A — ARP Request (`op=1`) :** Diffusion d'une requête ARP usurpant l'adresse source de la cible. Les hôtes mettent à jour leur table ARP lors du traitement de la requête.

<img width="637" height="78" alt="Task 1A - ARP Request" src="https://github.com/user-attachments/assets/ed4bda4b-e5c2-47e6-a53b-ae4e76666f89" />

* **Task 1B — ARP Reply (`op=2`) :** Envoi d'une réponse ARP forgée en unicast sans requête préalable. La pile réseau met à jour l'entrée correspondante dans la table ARP.

<img width="667" height="254" alt="Task 1B - ARP Reply" src="https://github.com/user-attachments/assets/cee2e1f8-eadb-49da-b396-1385d9ac9f11" />

* **Task 1C — Gratuitous ARP :** Diffusion d'un paquet ARP annonçant un changement d'adresse matérielle (`psrc == pdst`, destination broadcast `ff:ff:ff:ff:ff:ff`). L'entrée est mise à jour si elle est déjà présente dans le cache.

<img width="637" height="239" alt="Task 1C - Gratuitous ARP" src="https://github.com/user-attachments/assets/d707bdf1-54ad-4650-be6e-47d0ce78e048" />

### 2. Interception de trafic (Man-in-the-Middle) sur Telnet (Task 2)

En empoisonnant simultanément les caches ARP du client et du serveur tout en activant le routage IP (`net.ipv4.ip_forward=1`), l'attaquant se positionne en coupure sur le flux réseau.

Le protocole **Telnet** transmettant l'intégralité des données sans chiffrement, l'analyse de la capture réseau sous Wireshark permet de reconstituer le flux TCP et de lire les identifiants ainsi que le mot de passe en clair :

<img width="649" height="305" alt="Interception Telnet en clair sur Wireshark" src="https://github.com/user-attachments/assets/bb99a56b-9aeb-4c28-a3f6-5e35bd63d74b" />

### 3. Contre-mesures
* **Chiffrement des communications :** Remplacer Telnet par **SSH** pour garantir la confidentialité et l'intégrité des échanges.
* **Sécurisation de la couche liaison (L2) :** Activer le **Dynamic ARP Inspection (DAI)** associé au **DHCP Snooping** sur les commutateurs administrables afin de rejeter les trames ARP incohérentes, ou utiliser des entrées ARP statiques sur les équipements critiques.

---

## Exercice 2 : Empoisonnement de cache DNS (DNS Cache Poisoning)

### 1. Mécanisme de l'attaque

Lorsqu'un client interroge le résolveur DNS local (`10.9.0.53`) pour un domaine non présent en cache (`www.example.net`), le serveur émet une requête récursive vers les serveurs faisant autorité. En sniffant le trafic sur le réseau local, l'attaquant intercepte la requête sortante (récupérant l'ID de transaction et le port source UDP) et injecte une réponse DNS forgée avant l'arrivée de la réponse légitime.

### 2. Résultats obtenus

* **Réponse reçue par le client (`dig www.example.net`) :** Le client reçoit l'adresse IP falsifiée (`10.0.2.5`) dans la section `ANSWER`, ainsi que des enregistrements d'autorité (`ns1.example.net`, `ns2.example.net`) et des *glue records* (`1.2.3.4`, `5.6.7.8`) dans la section `ADDITIONAL` avec un TTL élevé (`259200` secondes).

<img width="579" height="390" alt="Résultat dig www.example.net empoisonné" src="https://github.com/user-attachments/assets/8e7d5edf-d28f-4b39-b080-80226b25c97f" />

* **Inspection du cache du serveur DNS local (`rndc dumpdb -cache`) :** Le vidage de la base de cache du serveur BIND confirme la persistance des entrées injectées, affectant l'ensemble des utilisateurs interrogeant ce résolveur.

<img width="627" height="176" alt="Dump du cache DNS local" src="https://github.com/user-attachments/assets/b4c369c8-77a4-4329-b976-d6d6fc3a953c" />

### 3. Contre-mesures
* **DNSSEC (DNS Security Extensions) :** Signature cryptographique des enregistrements DNS permettant au résolveur de vérifier l'authenticité et l'intégrité des réponses reçues.
* **Randomisation des ports sources (RFC 5452) :** Utilisation de ports UDP sources aléatoires en plus de l'ID de transaction sur 16 bits afin d'augmenter l'entropie face aux attaques hors chemin (*off-path*).

---

## Exercice 3 : Déni de service par inondation SYN (SYN Flood)

### 1. Analyse de la vulnérabilité et saturation de la file d'attente

Lors de l'établissement d'une connexion TCP (*Three-Way Handshake*), la réception d'un segment `SYN` amène le serveur à allouer une structure mémoire dans sa file d'attente des connexions semi-ouvertes (`SYN_RECV`) en attendant le `ACK` final du client.

En générant un flux continu de paquets `SYN` avec des adresses IP sources usurpées et aléatoires vers le port `23` (Telnet) de la victime (`10.9.0.5`), le serveur envoie des `SYN-ACK` vers des hôtes inexistants ou muets, maintenant les entrées dans l'état `SYN_RECV` jusqu'à expiration du délai d'attente (*timeout*) :

<img width="608" height="395" alt="Saturation des connexions SYN_RECV sur la victime" src="https://github.com/user-attachments/assets/40c431cf-3ce3-4042-97d3-1bbe822e9a63" />

> **Note technique d'observation :** Sur cet environnement virtualisé, le débit d'envoi d'un processus Python/Scapy en espace utilisateur plafonne la file à environ 13 à 21 entrées simultanées en état `SYN_RECV` (visibles ci-dessus via `netstat -tn`). Une fois la capacité du *backlog* atteinte sur un serveur exposé, toute nouvelle tentative de connexion légitime reste bloquée en attente de réponse jusqu'au dépassement du délai (`Connection timed out`).

### 2. Contre-mesure : les SYN Cookies (`net.ipv4.tcp_syncookies=1`)

* **Principe de fonctionnement :** Lorsque les **SYN cookies** sont activés dans le noyau Linux, le serveur n'alloue **aucune ressource mémoire** dans la file `SYN_RECV` à la réception d'un paquet `SYN`. À la place, il encode les paramètres essentiels de la session (taille maximale de segment MSS, compteur temporel et condensat cryptographique calculé à partir des adresses IP et ports source/destination) directement dans le numéro de séquence initial (`ISN`) du segment `SYN-ACK` renvoyé au client.
* **Validation :** Un client légitime répond avec un segment `ACK` contenant `ISN + 1`. Le serveur recalcule alors le condensat à partir du numéro d'acquittement reçu, valide l'authenticité de la demande et instancie la connexion complète sans avoir subi de saturation mémoire préalable.

