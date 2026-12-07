# TP6 — Exploitation et post-exploitation : entrer, pivoter, monter root

Note : Les manipulations techniques, captures d'écran et analyses ont été réalisées par mes soins ; Gemini a été utilisé uniquement comme aide à la structuration et à la mise en forme rédactionnelle de ce rapport.(Excepté au moment ou ça coinçait, utilisé dans un but de troubleshooting).

## Mission 0 : Identification du service exposé

Le scan ciblé avec `nmap` sur `172.23.0.10` révèle deux ports ouverts : la console d'administration web (`8161`) et le protocole OpenWire (`61616`). L'accès à la console web confirme qu'il s'agit d'**Apache ActiveMQ 5.17.3**.

* **Vulnérabilité :** `CVE-2023-46604` (désérialisation non sécurisée dans OpenWire permettant une exécution de code à distance).
* **Criticité :** Score CVSS **10.0**, répertoriée dans le catalogue **CISA KEV** (activement exploitée par des ransomwares).

<img width="1701" height="684" alt="image" src="https://github.com/user-attachments/assets/f80eeebd-4cae-4428-9e96-21b3c4050cc0" />

<img width="623" height="369" alt="image" src="https://github.com/user-attachments/assets/5f0f2b59-0c10-463b-a4c7-d711598edccd" />

---

## Mission 1 : Accès initial sur ActiveMQ (RCE)

Exploitation de `CVE-2023-46604` via Metasploit (`exploit/multi/misc/apache_activemq_rce_cve_2023_46604`) avec un stager HTTP (`cmd/linux/http/x64/meterpreter/reverse_tcp`). La cible télécharge et exécute la charge utile, ouvrant une session Meterpreter directement avec les privilèges `root`.

<img width="441" height="160" alt="image" src="https://github.com/user-attachments/assets/53e354c5-b3c7-413c-a927-da3c47c4cb63" />

---

## Mission 2 : Pivot vers le réseau interne (`172.24.0.0/24`)

Le conteneur d'attaque n'a aucun accès direct au segment interne `172.24.0.0/24`, comme le confirme l'échec du `ping` vers `172.24.0.5`.

<img width="489" height="76" alt="image" src="https://github.com/user-attachments/assets/295cd530-5032-48a2-b997-6b85a381e7db" />

Le serveur ActiveMQ compromis étant connecté aux deux réseaux (*dual-homed*), l'ajout d'une route via `autoroute` dans Metasploit permet de relayer le trafic vers `172.24.0.0/24` à travers la Session 1. Le scan TCP révèle quatre services internes :
* `172.24.0.3:22` (SSH)
* `172.24.0.4:80` (HTTP)
* `172.24.0.5:3306` (MySQL)
* `172.24.0.6:8080` (Service de flag)

<img width="445" height="117" alt="image" src="https://github.com/user-attachments/assets/44e9e42a-86d5-4dae-a80c-678275f35e6b" />

---

## Mission 3 : Accès au serveur interne et énumération SUID

Connexion SSH sur `172.24.0.3` via le pivot avec les identifiants `jump` / `jump3r!`. L'énumération des binaires ayant le bit SUID actif (`find / -perm -4000 2>/dev/null`) met en évidence `/usr/bin/find`, qui possède anormalement les droits `root` à l'exécution.

<img width="536" height="337" alt="image" src="https://github.com/user-attachments/assets/3a7ffade-4233-4e4a-b83f-cf024436c8e7" />

---

## Mission 4 : Escalade de privilèges `root` et extraction de la base de données

Exploitation du bit SUID sur `/usr/bin/find` (méthode GTFOBins) avec l'option `-p` pour conserver l'EUID `root` (`euid=0(root)`), vérifiée par la lecture de `/etc/shadow`.

<img width="542" height="134" alt="image" src="https://github.com/user-attachments/assets/d608919d-8506-4616-a3f1-2f7b9e6d2cb9" />

Interrogation ensuite de la base de données interne `172.24.0.5` (`root` / `int3rnal`) via le module `auxiliary/admin/mysql/mysql_sql` pour extraire le premier flag dans la table `corpdb.secrets`.

<img width="627" height="296" alt="image" src="https://github.com/user-attachments/assets/db9836b6-36e4-4917-8cd3-0f3958efb436" />

---

## Mission 5 : Récupération du second flag interne

Depuis le shell `root` du serveur interne `172.24.0.3`, ouverture d'un socket TCP en Bash vers `172.24.0.6:8080` (`exec 3<>/dev/tcp/172.24.0.6/8080; cat <&3`) permettant de lire directement le second flag.

<img width="441" height="56" alt="image" src="https://github.com/user-attachments/assets/cb12291f-c36c-46ea-b46a-6304c5da1803" />

---

## Mission 6 : Défenses et risques résiduels

| Étape | Faille exploitée | Parade (en anglais) | Risque résiduel |
| :--- | :--- | :--- | :--- |
| **1. Service exposé** | ActiveMQ 5.17.3 vulnérable à `CVE-2023-46604` exposé sur le réseau. | **Patch Management & Attack Surface Reduction** (mise à jour $\ge$ 5.17.6, restriction d'accès aux ports `61616` et `8161`). | Exploitation d'une faille *zero-day* avant la publication ou le déploiement du correctif. |
| **2. Pivot interne** | Serveur *dual-homed* sans filtrage entre la DMZ et le réseau interne. | **Network Segmentation** (pare-feu avec politique *Deny by Default* entre les deux zones). | Abus d'un flux légitime autorisé (ex. attaque ciblant uniquement le port `3306` si celui-ci doit rester ouvert). |
| **3. Accès SSH** | Mot de passe faible (`jump3r!`) et authentification par mot de passe active. | **Strong Authentication & MFA** (clés SSH obligatoires, MFA, bastion dédié, `fail2ban`). | Vol d'une clé privée SSH ou détournement de session depuis le poste d'un administrateur compromis. |
| **4. Escalade root** | Bit SUID activé par erreur sur `/usr/bin/find`. | **Least Privilege & SUID Auditing** (retrait du bit SUID inutilisé avec `chmod u-s` et audit régulier). | Escalade locale via un autre vecteur (faille noyau, tâche `cron` mal configurée ou mauvaise règle `sudo`). |