Pour la réalisation de mon application, j’ai dû mettre en place une sécurisation importante dans le cadre d’un projet open source où la transparence du code augmente les risques.

## Je vais donc commencer par lister les attaques possibles au niveau du projet.

### SQL Injections :
Est une attaque qui exploite les failles de sécurité des applications. Le but étant de modifier la requête SQL afin d’obtenir ou de modifier des données dans la base de données. Ces requêtes vont permettre aux pirates d’avoir accès à un grand nombre d’informations sensibles telles que des mots de passe ou des informations personnelles. Ils peuvent aussi compromettre les informations de la base de données et donc impacter les sites web.


### Une attaque DDOs (Distributed Denial of Service)
Ce type d’attaque vise à rendre des infrastructures réseau indisponibles. Elle consiste en l’envoi d’un nombre important de requêtes, elle peut prendre différentes formes :
▪ Une attaque qui vise l’épuisement des ressources système du service, ce qui rend le service incapable de répondre aux requêtes ;
▪ Une attaque qui vise l’indisponibilité du service en saturant sa bande passante ;
- Une attaque brute force (sur le mot de passe).
Les attaques par brute force consistent à trouver un mot de passe ou une clé en testant successivement toutes les combinaisons possibles. Cette méthode est fortement utilisée car elle est relativement simple et accessible. La durée de cette attaque dépend de la longueur du mot de passe ainsi que sa complicité (majuscule, caractère spéciaux, …).
### Usurpation d’identité ou le spoofing
L'usurpation d'identité est un type de cyberattaque qui emploie de diverses manières la falsification d'identité (spoof). Les informations principales usurpées sont les suivantes : les adresses électroniques, les numéros de téléphone et les adresses IP. Toutes ces informations peuvent être utilisées comme moyen d’accès à un service.
### Une attaque sur un port non utilisé ouvert
Un service dans une infrastructure réseau possède une multitude de ports nécessaires à la communication, la plupart de ces ports sont ouverts par default, ce qui offre une plus grande surface d’attaque et de vulnérabilité sur ce service. De plus, des commandes spécifiques acceptent leur visualisation depuis l’extérieur ce qui permet aux pirates d’espionner et d’analyse le réseau.
19

## Quelles sont les mesures mises en place pour diminuer ces risques d’attaque ?

### Firewall :
L’utilisation d’un firewall en IPv6 qui permet le contrôle du trafic entrant et sortant du serveur. Je l’ai configuré pour qu’il n’accepte que les informations provenant des ports utilisés (ssh, Nginx, base de données)

### Changement de mots de passe :
J’ai effectué le changement des mots de passe de tous les services possédant un mot de passe par défaut (root, debian, OVH, …)

### Sécurisation de la base de données :
Pour ce qui est de la sécurisation de la base de données, j’ai fait en sorte que la base de données ne soit accessible que par un seul service spécifique qui est lui-même sécurisé au niveau des appels qu’il peut effectuer.

### Au niveau du chiffrement des informations personnelles :
Pour la sécurité des mots de passe, j’ai utilisé le module Bcrypt combiné avec du salt qui permet un chiffrement du mot de passe.
Au niveau des échanges entre les utilisateurs, j’ai donné la possibilité aux utilisateurs de communiquer grâce à un système END 2 END encryption pour protéger les communications de bout en bout. Pour ce faire, j’ai utilisé le module crypto.js, qui se trouve au niveau de mon application mobile. Le fonctionnement de ce système fonctionne de la façon suivante : 


![image](https://user-images.githubusercontent.com/64044016/172312943-84de53f2-911c-4939-937e-e1c5d8cfd679.png)

Utilisation de HTTPS et donc obtention d’un certificat SSL :
Pour la génération du certificat SSL, j’ai utilisé Let’s Encrypt pour obtenir un certificat SSL. A cet effet, j’ai utilisé Certbot qui me permet de récupérer un certificat valide.

### Modifier le port d’écoute par défaut du service SSH :
La première action effectuée a été de modifier le SSH par défaut sur le VPS OVH. Il est défini sur le port 22 par défaut. Par conséquent, cette modification évite les attaques par défaut des pirates et rend la sécurisation du serveur beaucoup plus importante. C’est une modification simple et efficace qui devrait être effectuée par défaut.

### Utilisation et l’installation de Fail2Ban
Fail2ban bloque les adresses IP qui effectuent des actions de connexion répétées infructueuses et procède à des bannissements avec des règles définies. Il ralentit les attaques par force brute, ainsi que les attaques par déni de service.

## Grâce à ces mesures prises, j’ai pu constater que je solutionnais plusieurs vulnérabilités de la liste des OWAPS5 :

1) A01_2021-Broken Access Control
2) A02_2021-Cryptographic_Failures
3) A03_2021-Injection
4) A07_2021-Identification_and_Authentication_Failures

