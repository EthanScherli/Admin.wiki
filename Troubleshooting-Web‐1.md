# Troubleshooting Web
* Auteur(s) : Ethan Scherlippens
* Date : 11 janvier 2026 -- 15 janvier 2026
* Usage des IAG : Aucun.
* Exercice 1

## 1. Bug Report

* Description du système sur lequel le bug s'est produit.

* Le bug observé : L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée par un stagiaire.  Le serveur gère deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab.  Actuellement, l'adresse blog.woodytoys.lab affiche le site web principal au lieu du blog lui-même! . Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?

* Le bug est reproductible en utilisant la simulation GNS3 fournie. Pour cela :

  * Démarrer le logiciel GNS3 la VM fournie, en s'assurant que cette dernière dispose d'une connectivité Internet.
  * Démarrer les deux postes clients et les deux serveurs.
  * Sur le serveur DHCP : lancer la commande "dhcpd -d" dans le répertoire /etc/dhcp/.
  * Sur le résolveur DNS : lancer la commande "named -g" dans le répertoire /etc/bind/.
  * Sur le SOA : lancer la commande "named"
  * Sur le www : Lancer la commande apache2ctl start


Voici le schéma représentant l'infrastructure analysée, avec son adressage IP :
<img width="859" height="675" alt="image" src="https://github.com/user-attachments/assets/84840205-51f7-431f-8bbf-bf2fa324f870" />

* Pour mettre en évidence le bug, ouvrir une console sur le poste "direction" et ouvrir les deux pages concernées via les commandes 
links "http://www.woodytoys.lab" et links "http://blog.woodytoys.lab" : le blog renvoie vers la page principale et non le blog lui même

links "http://www.woodytoys.lab"

<img width="782" height="441" alt="image" src="https://github.com/user-attachments/assets/d1344f79-5ca8-4c7f-882a-1c4ece013133" />

links "http://blog.woodytoys.lab"

<img width="785" height="401" alt="image" src="https://github.com/user-attachments/assets/acfc94a0-d9a2-4202-9ebe-b9bb0b7ff484" />


## 2. Collecte des symptômes

Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres.
Indiquez quel serait le résultat que vous obtiendriez en situation normale (= output attendu).
Donnez l'output obtenu (screenshot ou output textuel selon les circonstances).
Indiquez ce que vous déduisez de cet output (comparaison output attendu/output obtenu + analyse).
### Connectivité réseau

Pour vérifier la connectivité Internet, on effectue un ping vers un hôte distant.

<img width="597" height="136" alt="image" src="https://github.com/user-attachments/assets/9abcabde-2edb-4131-adc8-f124bebc26c6" />

=> _Résultat attendu_ : Réception de messages ICMP Echo Reply.

=> _Résultat obtenu_ : La machine distante (IP 8.8.8.8) a bien répondu aux sondes Ping, cfr ci-dessous.


**Conclusion : le poste directeur dispose bien d'une connectivité IP.**

### Couche transport

On vérifie ici que le serveur DHCP écoute bien sur le bon port(67).

<img width="1006" height="154" alt="image" src="https://github.com/user-attachments/assets/074cb272-be10-4232-b0e0-6d4ab2da769a" />

Ce qui est bien le cas ici car _Local Address_ vaut bien 0.0.0.0:67 en UDP toujours.

<img width="798" height="322" alt="image" src="https://github.com/user-attachments/assets/6891ff67-359f-4690-bdd0-4afabb517c36" />

On peut même vérifier que le serveur DHCP a bien donné une adresse au poste Directeur cfr ci-dessus.

**Conclusion tout semble bien aller sur la couche transport.**


Liste des outils :

* Wireshark,
* netstat,
* ping,
* ip a,
* links,
* apache2,
* affichage de fichiers systèmes

### Couche Applicative

Tout les pings fonctionnent donc il n'y a pas de problèmes de noms.

<img width="809" height="242" alt="image" src="https://github.com/user-attachments/assets/f3e05a8e-7798-408a-b36f-eab6524d8ad5" />
 
**Il n'y a pas de problème de DNS**

Http / Apache

<img width="1648" height="781" alt="image" src="https://github.com/user-attachments/assets/f3275945-afc1-4766-b4f4-8c5364575c83" />

La capture Wireshark montre que la connexion TCP vers le port 80 est établie mais on obtient jamais de réponse valide

C'est donc probablement un problème avec Apache/http. J'ai donc vérifié les VirtualHosts avec la commande apache2ctl -S

<img width="1015" height="361" alt="image" src="https://github.com/user-attachments/assets/abd0b3ce-a975-4630-b5a8-e85655f8892f" />

On peut voir que blog.woodytoys.lab est configuré sur le mauvais port (8000 au lieu de 80).
C'est donc ca notre problème


## 3. Identification et description du problème

* La connectivité réseau et le fonctionnement au niveau de la couche transport sont corrects : le problème est à la couche applicative.

* Il y a un problème de numéro de ports pour blog.woodytoys.lab

Ici, le lien entre l'indice observé et l'hypothèse est assez évident. Il y a un problème de configuration dans les ports HTTP 

Comme en HTTP le port de base est le 80 à chaque fois que l'on essaye d'atteindre blog.woodytoys.lab on retombe sur www.woodytoys.lab qui est sur le bon port HTTP

<img width="1192" height="289" alt="image" src="https://github.com/user-attachments/assets/a2ad8019-a083-4842-94a9-6683f279db94" />

Ici on a le port de www.woodytoys.lab où l'on peut voir qu'il est bien configuré.

<img width="1180" height="295" alt="image" src="https://github.com/user-attachments/assets/316dbf86-5a9c-4c9b-8dc0-89ed2dd72795" />

Et ici on peut voir l'erreur le port HTTP n'est pas le bon (8000 à la place de 80).


## 4. Proposition de solution

Le problème peut simplement se régler en changeant le port dans le fichier de configuration de blog.woodytoys.lab (/etc/apache2/sites-enabled)

<img width="1177" height="294" alt="image" src="https://github.com/user-attachments/assets/555930f6-6075-4b07-8485-2dbda4050b8c" />

Ensuite plus qu'a redémarrer le serveur web.

Validez votre résolution :
* links http://blog.woodytoys.lab

<img width="805" height="573" alt="image" src="https://github.com/user-attachments/assets/2e1daab8-f678-47cb-be9d-74e953502380" />



