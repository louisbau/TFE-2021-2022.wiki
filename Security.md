- Une attaque DDOs 

Une attaque DDoS vise à rendre un serveur, un service ou une infrastructure indisponible. L'attaque peut prendre différentes formes : une saturation de la bande passante du serveur pour le rendre injoignable, un épuisement des ressources système de la machine, l'empêchant ainsi de répondre au trafic légitime.

L’attaque DOS peut également devenir une attaque DDOS (Distributed Denial of Service) si le pirate utilise un réseau zombie.

- Une attaque (brute force) sur le mot de passe

Les attaques par brute force consistent à trouver un mot de passe ou une clé en testant successivement toutes les combinaisons possibles. Cette méthode est en général considérée comme la plus simple concevable. Elle permet de casser tout mot de passe en un temps fini indépendamment de la protection utilisée, mais le temps augmente avec la longueur du mot de passe.

- Une attaque sur un port non utilisé

Durant la configuration du serveur, nous utilisons différents services qui nécessitent l'utilisation de ports spécifiques pour leurs utilisations. Les ports qui n'ont pas utilités devront être fermés afin d'éviter des attaques sur ces ports non utiliser.

- Usurpation d’identité 

L'usurpation d'identité est un type de cyberattaque qui emploie de diverses manières la falsification d'identité (spoof). C'est pour cela que nous utilisons toute connexion à notre Serveur en SSH pour notre confidentialité, intégrité et authentification.

- SQL Injections : 

Type de stratégie que les pirates peuvent utiliser pour s'approprier les codes du site web d'une victime. Le but étant d'injecter le codes SQL de la victime dans son propre flux de données, ils modifient donc les demandes SQL. Ils ne peuvent pas avoir l'accès direct à la base de données mais ils peuvent faire des requêtes sur le serveur web et serveur va donc faire des requêtes à la base de données. C'est grâce çà cela qu'ils peuvent communiquer de mauvaises informations au serveur web et au serveur SQL, pour enfin obtenir des informations depuis la base de données.
#### *Quelles sont les mesures mise en place ?*
- FireWall
- Changement de mots de passe
- Sécurisation de la base de données

Pour ce qui est de la sécurisation de la base de données nous avons tout d'abord créer un USER qui ne possède que les doits dont il a besoin et pour cela nous avons effectués les commandes suivantes.

- Securisation des mots de passe 

Pour la sécurité des mots de passe nous utilisons le module bcrypt de NodeJS afin de hasher nos mots de passe dans la base de données 

- SSL

Pour la génération de notre certificat SSL nous avons utilisés Let’s Encrypt qui permet de le faire gratuitement et facilement grâce à son logiciel Certbot qui automatise la plupart des étapes requises.

- Modifier le port d’écoute par défaut du service SSH

L’une des premières actions à effectuer sur votre serveur est de configurer le service SSH en changeant le port d’écoute. Il est défini sur le port 22 par défaut. Par conséquent, les tentatives de piratage de serveurs par des robots cibleront ce port. La modification de ce paramètre à l’aide d’un autre port est une mesure simple pour renforcer la protection de votre serveur contre les attaques automatisées.

- Utilisation de Fail2Ban

Fail2ban bloque les adresses IP appartenant à des hôtes qui tentent de casser la sécurité du système, pendant une période configurable (mise en quarantaine).

Il lit les logs de divers services (SSH, Apache, FTP…) à la recherche d'erreurs d'authentification répétées et ajoute une règle iptables pour bannir l'adresse IP de la source.

Il permet de ralentir les attaques par force brute, ainsi que les attaques par déni de service.

