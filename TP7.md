# TP7 — Défendre : détection réseau et matrice MITRE D3FEND

Note : Les manipulations techniques, captures d'écran et analyses ont été réalisées par mes soins ; Gemini a été utilisé uniquement comme aide à la structuration et à la mise en forme rédactionnelle de ce rapport.(Excepté au moment ou ça coinçait, utilisé dans un but de troubleshooting).

## Exercice 1 — Analyse d'une capture réseau

### Quelles machines se parlent ? Laquelle a commencé ?
La machine `172.16.0.8` initie la communication en contactant la machine `64.13.134.52`.

### Que fait-elle ? Dites-le en une phrase, avec la preuve.
L'attaquant effectue un **scan de ports TCP (SYN scan)** sur la cible pour identifier les services exposés, comme le prouve la rafale de paquets `TCP [SYN]` envoyés successivement vers une multitude de ports différents depuis `172.16.0.8`.

### Combien de ports différents contacte-t-elle, et en combien de temps ?
Elle contacte **1 994 ports** différents en **0,0618 seconde**.

<img width="1494" height="447" alt="image" src="https://github.com/user-attachments/assets/185d79f5-5f3b-44a5-a7ee-36fdc75293d5" />

### Lesquels répondent ? Que veut dire chaque réponse ?

<img width="1493" height="272" alt="image" src="https://github.com/user-attachments/assets/8dc21c6c-1b26-4aa5-886d-7254c5782dc9" />

* **`SYN, ACK` :** **Port ouvert** (le service écoute et accepte la connexion).
* **`RST, ACK` :** **Port fermé** (la machine est joignable mais aucun service n'écoute sur ce port).
* **Aucune réponse :** **Port filtré** (un pare-feu bloque silencieusement les paquets).

### Côté ATT&CK : dans quelle tactique la rangez-vous ? Deux tactiques sont possibles pour ce genre d'action : laquelle ici, et pourquoi ?
Les deux tactiques possibles sont **Reconnaissance (`TA0043` — *Active Scanning*)** et **Discovery (`TA0007` — *Network Service Discovery*)**.  
Ici, la source est une adresse IP privée interne (`172.16.0.8`) qui scanne une adresse IP publique externe (`64.13.134.52`) en préparation d'une attaque : il s'agit donc de **Reconnaissance (`TA0043`)** (le scan part de l'extérieur du réseau cible avant toute compromission, contrairement à *Discovery* qui s'effectue une fois déjà entré dans le réseau interne de la victime).

### Sur https://d3fend.mitre.org, tapez votre technique dans le champ Offensive Lookup. Que propose D3FEND ? Trouvez dans la matrice une parade qui l'aurait vu.
En recherchant la technique de scan (`T1595` / `T1046`) dans *Offensive Lookup*, D3FEND propose dans la tactique **Detect** des parades comme **Network Traffic Community Deviation** ou **Protocol Metadata Anomaly Detection**, capables de repérer l'anomalie statistique d'une rafale de paquets `SYN` vers des centaines de ports en quelques millisecondes.

---

## Mission 2 — Choisissez les parades d'un incident réel (Colonial Pipeline)

**Contexte :** En mai 2021, le groupe ransomware DarkSide compromet Colonial Pipeline en entrant par un compte VPN inactif (sans MFA) à l'aide d'un mot de passe compromis, avant de chiffrer l'informatique de gestion.

### Étape 1 — 4 parades D3FEND choisies (avant consultation de MITRE)

| Parade D3FEND | Tactique D3FEND | Étape de l'attaque cassée |
| :--- | :--- | :--- |
| **Multi-factor Authentication (`D3-MFA`)** | **Harden** | **Accès initial (VPN) :** Rend le mot de passe compromis inutilisable seul pour se connecter au VPN. |
| **Credential Hardening / Désactivation des comptes dormants** | **Harden** | **Accès initial (Compte orphelin) :** Supprime ou désactive les comptes VPN inutilisés avant qu'ils ne soient exploités. |
| **Network Traffic Filtering / Network Isolation (`D3-NTF` / `D3-NI`)** | **Isolate** | **Propagation latérale :** Cloisonne le réseau VPN, l'informatique de gestion (IT) et le réseau industriel (OT) pour stopper la propagation du ransomware. |
| **File Integrity Monitoring / Backup (`D3-FIM` / `D3-B`)** | **Detect** / **Restore** | **Impact (Chiffrement) :** Détecte le chiffrement massif des fichiers ou permet de restaurer les systèmes sans payer de rançon. |

* **Parade qui, à elle seule, aurait bloqué l'entrée :** **Multi-factor Authentication (`D3-MFA`, tactique *Harden*)**. Même avec un mot de passe valide dérobé sur un vieux compte VPN, l'attaquant n'aurait pas disposé du second facteur et aurait été bloqué dès la passerelle VPN.

### Étape 2 — Comparaison avec le graphe officiel MITRE (`Colonial Pipeline Incident`)

<img width="326" height="680" alt="image" src="https://github.com/user-attachments/assets/e9f99018-d0d3-499c-8571-cd9c24ec7d41" />

* **Analyse du graphe MITRE :** On retrouve les étapes d'accès initial en rose (`T1078` *Password Compromise*, `T1090` *Multi-hop Proxy*, `T1133` *External Remote Services*) ciblant l'artefact **VPN** pour atteindre l'**IT Network**.
* **Ce que MITRE met en avant :** La tactique **Model** avec **Network Node Inventory** (cartographier les points d'entrée exposés comme le serveur VPN) ainsi que la détection réseau (**Administrative Network Activity Analysis**, tactique **Detect**).
* **Limite de D3FEND constatée :** D3FEND relie automatiquement les défenses aux artefacts techniques (`VPN`, `IT Network`), mais affiche sur le même plan un simple inventaire (`Network Node Inventory`, qui ne bloque pas l'attaque) et une mesure bloquante comme la MFA ou le filtrage réseau, sans hiérarchiser leur priorité.

---

*Note : Les manipulations techniques, analyses Wireshark et captures d'écran ont été réalisées par mes soins ; Gemini a été utilisé uniquement comme aide à la structuration et à la mise en forme rédactionnelle de ce rapport.*