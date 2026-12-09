# TP7

## Exercice 1

Quelles machines se parlent ? Laquelle a commencé ?

La machine 172.16.0.8 qui contacte la machine 64.13.134.52

Que fait-elle ? Dites-le en une phrase, avec la preuve.

L'attaquant scanne les ports de la cible pour trouver les ports ouvert et étant une potentielle faille.

Combien de ports différents contacte-t-elle, et en combien de temps ?

1994 en 0.0618 sec

<img width="1494" height="447" alt="image" src="https://github.com/user-attachments/assets/185d79f5-5f3b-44a5-a7ee-36fdc75293d5" />

Lesquels répondent ? Que veut dire chaque réponse ?

<img width="1493" height="272" alt="image" src="https://github.com/user-attachments/assets/8dc21c6c-1b26-4aa5-886d-7254c5782dc9" />

* SYN, ACK : Port ouvert (le service écoute et accepte la connexion).
* RST, ACK : Port fermé (la machine est joignable mais aucun service n'écoute sur ce port).
* Aucune réponse : Port filtré (un pare-feu bloque silencieusement les paquets).

Côté ATT&CK : dans quelle tactique la rangez-vous ? Deux tactiques sont possibles pour ce
genre d'action : laquelle ici, et pourquoi ?

Reconnaissance et discovery

Sur https://d3fend.mitre.org, tapez votre technique dans le champ Offensive Lookup. Que propose
D3FEND ? Trouvez dans la matrice une parade qui l'aurait vu.

