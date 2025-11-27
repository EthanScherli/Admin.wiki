# Troubleshooting DNS
* Auteur(s) : Ethan Scherlippens
* Date : 26 novembre 2025
* Usage des IAG : Aucun.

## 1. Bug Report

* Description du système sur lequel le bug s'est produit 
<img width="886" height="704" alt="image" src="https://github.com/user-attachments/assets/ce99fa8e-20f4-4d73-b809-e9c3190671c2" />

* Le bug observé : le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise.

<img width="622" height="132" alt="image" src="https://github.com/user-attachments/assets/b9ff2df7-ff64-447a-a9b1-d692d6701ee5" />


## 2. Collecte des symptômes

Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres
Indiquez quel serait le résultat que vous obtiendriez en situation normale (= output attendu)
Donnez l'output obtenu (screenshot ou output textuel selon les circonstances)
Indiquez ce que vous déduisez de cet output (comparaison output attendu/output obtenu + analyse)
### Connectivité réseau

Pour vérifier la connectivité Internet, on effectue un ping vers un hôte distant.

=> _Résultat attendu_ : Réception de messages ICMP Echo Reply.

=> _Résultat obtenu_ : La machine distante (IP 8.8.8.8) a bien répondu aux sondes Ping, cfr ci-dessous.

<img width="559" height="151" alt="image" src="https://github.com/user-attachments/assets/2cb7cc0d-741c-47fd-974f-02e0a9864478" />

**Conclusion : le poste directeur dispose bien d'une connectivité IP.**

### Couche transport

On vérifie ici que le serveur DHCP ecoute bien sur le bon port(67)

<img width="998" height="110" alt="image" src="https://github.com/user-attachments/assets/f8176c22-ebaa-4eec-8922-6f259a6c4f91" />

Ce qui est bien le cas ici car _Local Address_ vaut bien 0.0.0.0:67 en UDP toujours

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

On peut voir une erreur de nom donc on peut soupconner que le problème le serveur DNS de ce labo 
qui sert aussi de résolveur DNS
<img width="592" height="128" alt="image" src="https://github.com/user-attachments/assets/e1112273-f517-4ea8-b0bf-49ae39d9560e" />

Dans cette capture d'écran on peut voir que la connexion a été refusée sur le port 53 donc le problème a de plus en plus de chances d'être du DNS

<img width="791" height="419" alt="image" src="https://github.com/user-attachments/assets/c5d16a7b-e619-4222-8174-684e741b3274" />

On peut aussi voir sur celui ci que la connexion est refusée
<img width="2270" height="430" alt="image" src="https://github.com/user-attachments/assets/105ab748-257f-4062-a016-d189a7c149b1" />



## 3. Identification et description du problème

* La connectivité réseau et le fonctionnement au niveau de la couche transport sont correct : le problème est à la couche applicative.

Mon "bug" est la disparition du chocolat de l'armoire à friandise alors qu'il y avait une tablette complète une heure plus tôt.
J'investigue et récolte un indice : mon fils a du chocolat sur le visage
Hypothèse : mon fils a mangé le chocolat.
Ici, le lien entre l'indice observé et l'hypothèse est assez évident.
Votre hypothèse devrait vous indiquer une erreur probable dans les configurations. Allez à présent vérifier dans les fichiers de configuration si elle est correcte.
## 4. Proposition de solution

Une fois le problème identifié, il faut le corriger.

Expliquez les changements effectués pour rétablir l'état attendu du système.
Validez votre résolution :
donnez les commandes à utiliser pour prouver que le bug est résolu.
montrer une preuve (screenshot) que c'est bien le cas
