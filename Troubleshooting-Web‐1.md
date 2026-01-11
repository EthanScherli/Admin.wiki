# Troubleshooting Web
* Auteur(s) : Ethan Scherlippens
* Date : 11 janvier 2026 -- 15 janvier 2026
* Usage des IAG : Aucun.
* Exercice 1

## 1. Bug Report

* Description du système sur lequel le bug s'est produit.

* Le bug observé : le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise.



## 2. Collecte des symptômes

Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres.
Indiquez quel serait le résultat que vous obtiendriez en situation normale (= output attendu).
Donnez l'output obtenu (screenshot ou output textuel selon les circonstances).
Indiquez ce que vous déduisez de cet output (comparaison output attendu/output obtenu + analyse).
### Connectivité réseau

Pour vérifier la connectivité Internet, on effectue un ping vers un hôte distant.

=> _Résultat attendu_ : Réception de messages ICMP Echo Reply.

=> _Résultat obtenu_ : La machine distante (IP 8.8.8.8) a bien répondu aux sondes Ping, cfr ci-dessous.


**Conclusion : le poste directeur dispose bien d'une connectivité IP.**

### Couche transport

On vérifie ici que le serveur DHCP écoute bien sur le bon port(67).


Ce qui est bien le cas ici car _Local Address_ vaut bien 0.0.0.0:67 en UDP toujours.


On peut même vérifier que le serveur DHCP a bien donné une adresse au poste Directeur cfr ci-dessus.

**Conclusion tout semble bien aller sur la couche transport.**


Liste des outils :

* Wireshark,
* netstat,
* ping,
* traceroute,
* ip a,
* dig/nslookup,
* affichage de fichiers systèmes

### Couche Applicative

On peut voir une erreur de nom donc on peut soupçonner que le problème est le serveur DNS de ce labo 
qui sert aussi de résolveur DNS.

Dans cette capture d'écran on peut voir que la connexion a été refusée sur le port 53 donc le problème a de plus en plus de chances d'être du DNS.


### Ici on peut voir qu'il y a un problème de résolution de nom donc problème du côté DNS.


Si on essaye d'interroger le résolveur on peut voir que il y a un problème de récursion sur celui ci.



Voilà donc sûrement la cause principale du problème.


## 3. Identification et description du problème

* La connectivité réseau et le fonctionnement au niveau de la couche transport sont corrects : le problème est à la couche applicative.

* Il y a un problème évident de DNS.

* Mais après j'ai plus pensé que c'était la récursion qui posais problème.

Donc pour moi le bug est qu'il y a un problème de récursion dans le fichier de configuration du serveur DNS.
Ici, le lien entre l'indice observé et l'hypothèse est assez évident. Même si je ne l'avais pas vu aux premiers abords.


Il manque l'adresse IP du réseau 192.168.0.0/24.

## 4. Proposition de solution

Le problème peut simplement se régler en ajoutant l'adresse ip du réseau 192.168.0.0/24 dans le _Allow-recursion_.


Validez votre résolution :
* dig google.com @192.168.0.2
* ping google.com

