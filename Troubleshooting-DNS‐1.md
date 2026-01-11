# Troubleshooting DNS
* Auteur(s) : Ethan Scherlippens
* Date : 26 novembre 2025 -- 27 novembre 2025
* Usage des IAG : Aucun.
* Exercice 1

## 1. Bug Report

* Description du système sur lequel le bug s'est produit.
<img width="886" height="704" alt="image" src="https://github.com/user-attachments/assets/ce99fa8e-20f4-4d73-b809-e9c3190671c2" />

* Le bug observé : le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise.

<img width="622" height="132" alt="image" src="https://github.com/user-attachments/assets/b9ff2df7-ff64-447a-a9b1-d692d6701ee5" />


## 2. Collecte des symptômes

Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres.
Indiquez quel serait le résultat que vous obtiendriez en situation normale (= output attendu).
Donnez l'output obtenu (screenshot ou output textuel selon les circonstances).
Indiquez ce que vous déduisez de cet output (comparaison output attendu/output obtenu + analyse).
### Connectivité réseau

Pour vérifier la connectivité Internet, on effectue un ping vers un hôte distant.

=> _Résultat attendu_ : Réception de messages ICMP Echo Reply.

=> _Résultat obtenu_ : La machine distante (IP 8.8.8.8) a bien répondu aux sondes Ping, cfr ci-dessous.

<img width="559" height="151" alt="image" src="https://github.com/user-attachments/assets/2cb7cc0d-741c-47fd-974f-02e0a9864478" />

**Conclusion : le poste directeur dispose bien d'une connectivité IP.**

### Couche transport

On vérifie ici que le serveur DHCP écoute bien sur le bon port(67).

<img width="998" height="110" alt="image" src="https://github.com/user-attachments/assets/f8176c22-ebaa-4eec-8922-6f259a6c4f91" />

Ce qui est bien le cas ici car _Local Address_ vaut bien 0.0.0.0:67 en UDP toujours.

<img width="1092" height="241" alt="image" src="https://github.com/user-attachments/assets/2dd3e5b3-713f-4e92-bc8b-605ed77c0667" />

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
<img width="592" height="128" alt="image" src="https://github.com/user-attachments/assets/e1112273-f517-4ea8-b0bf-49ae39d9560e" />

Dans cette capture d'écran on peut voir que la connexion a été refusée sur le port 53 donc le problème a de plus en plus de chances d'être du DNS.

<img width="791" height="419" alt="image" src="https://github.com/user-attachments/assets/c5d16a7b-e619-4222-8174-684e741b3274" />

### Ici on peut voir qu'il y a un problème de résolution de nom donc problème du côté DNS.

<img width="557" height="68" alt="image" src="https://github.com/user-attachments/assets/b2d14b9a-a791-443e-bae8-cd081060940e" />
<img width="1317" height="201" alt="image" src="https://github.com/user-attachments/assets/d1551814-f6fb-456d-88cf-1105d6600057" />

Si on essaye d'interroger le résolveur on peut voir que il y a un problème de récursion sur celui ci.

<img width="718" height="191" alt="image" src="https://github.com/user-attachments/assets/ba9a3f87-3de6-461e-b3f6-ebb512414203" />

Voilà donc sûrement la cause principale du problème.


## 3. Identification et description du problème

* La connectivité réseau et le fonctionnement au niveau de la couche transport sont corrects : le problème est à la couche applicative.

* Il y a un problème évident de DNS.

* Mais après j'ai plus pensé que c'était la récursion qui posais problème.

Donc pour moi le bug est qu'il y a un problème de récursion dans le fichier de configuration du serveur DNS.
Ici, le lien entre l'indice observé et l'hypothèse est assez évident. Même si je ne l'avais pas vu aux premiers abords.

<img width="495" height="292" alt="image" src="https://github.com/user-attachments/assets/b7484bfb-0593-44f3-b0aa-30ae67dc7899" />
Il manque l'adresse IP du réseau 192.168.0.0/24.

## 4. Proposition de solution

Le problème peut simplement se régler en ajoutant l'adresse ip du réseau 192.168.0.0/24 dans le _Allow-recursion_.
<img width="639" height="485" alt="image" src="https://github.com/user-attachments/assets/6459b377-27db-4f11-9cba-5d0987b8c149" />

Validez votre résolution :
* dig google.com @192.168.0.2
* ping google.com
<img width="773" height="632" alt="image" src="https://github.com/user-attachments/assets/37793b15-a7e4-4e20-954b-dbaa851ca017" />

