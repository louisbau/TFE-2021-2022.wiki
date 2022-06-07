
## Technologies utilisées
Pour ce TFE, les technologies utilisées sont les suivantes :

Au niveau du développement mobile, j’ai utilisé le langage de programmation React Native en combinaison avec Expo, principalement développé sur IOS avec un simulateur.

Au niveau de la base de données, j’ai utilisé MySQL mais j’aurais très bien pu utiliser une autre base de données relationnelle. Cette base de données est créée et gérée grâce à Sequelize et Docker.

Au niveau serveur, j’ai utilisé Node Js avec Express comme langage backend et un ORM, Sequelize pour gérer la base de données. De plus, j’utilise nginx comme serveur web pour effectuer mes requêtes HTTPS et accéder à mon server Node JS depuis mon application mobile. Enfin, j’utilise un VPS de chez OVH ainsi qu’un nom domaine lié à un DNNSEC.

## *Justification du choix d’une application mobile* 

J’ai retenu le choix d’une application mobile pour mon projet car :
- L’application mobile peut s’installer sur un téléphone mais aussi être consultée via une page web ;
- L’application mobile touche plus le public cible du projet ;
- Je voulais aussi développer mes compétences de développement au niveau des langages liés aux plateformes mobile et donc renforcer mes compétences en tant que développeur full stack ;
- Il me semblait aussi important de créer un projet open source sur une application mobile, ce qui n’est pas très répandu.

### *Justification du choix d’utilisé React Native*  

Pour la réalisation de l’application mobile, j’ai choisi d’utiliser le Framework de Facebook, React Native car il possède de nombreuses qualités qui sont parfaitement adaptées au projet que j’ai réalisé. C’est un langage Cross-Plateforme, tant utilisable sur iOS que Android, ce qui permet un gain de temps de développement. A noter aussi que React Native peut aussi être disponible sur le web. React Native est un Framework très performant et donc parfait pour une application mobile qui demande beaucoup de ressources. C’est aussi un projet open source et donc tout à fait en accord avec le projet en lui-même.

J’ai associé à l’utilisation de React Native, le langage de programmation Typescript qui améliore et sécurise la production du code, il s’agit d’une syntaxe plus stricte que le React Native. 


### *Justification du choix d’utilisé Node Js*

Au niveau de la gestion des appels et de la base de données, j’ai choisi d’utiliser le langage de programmation Node Js pour la partie backend. C’est un langage performant de mise en place et de gestion de nombreuses bases données grâce à des outils tel que Sequelize (un ORM), qui va permettre aux clients intéressés de choisir la base de données adéquate sans faire trop de modifications au niveau du code.

Node.js est très efficace en ce qui concerne le traitement de nombreuses requêtes simultanées et les gère de manière optimale, c’est un des acteurs majeurs du marché. En plus, Node.js permet l’utilisation d’Express qui rend plus efficace et flexible les applications web et mobile.

L’API de mon projet est divisée en 10 routes principales qui correspondent chacune à une table de la base de données qui est gérée et générée grâce à Sequelize.

A changer cette merde 


### *Justification du choix d’utilisé MySQL*

J’ai choisi d’utiliser pour ce projet une base de données relationnelles, Mysql, qui est un service en partie open source, qui est facile à mettre en place et qui utilise SQL.

Néanmoins, les clients potentiels sont libres d’utiliser d’autres bases de données correspondant peut être plus à leur situation (ce qui est possible grâce à Sequelize).

Il m’a aussi semblé plus approprié d’utiliser une base de données relationnelles ou la mise en place de relation entre les données est primordiale.
De plus, l’outil Workbensh de MySQL permet une visualisation efficace des données et la rédaction de pré requêtes SQL.

### *Justification du choix d’utilisé NGINX*

Mais encore, au niveau de déploiement du server backend, j’ai décidé utiliser Nginx, c’est un service web open-source qui permet de facilement mettre en ligne une application avec des performance optimal.

### *Justification du choix d’utilisé EXPO*

Expo est un Framework qui permet de concevoir des projets natifs sur IOS et Android à l’aide de React Native. Il offre donc un développement multiplateforme et rapide pour la création d’une application mobile. Ce Framework open source a été créé et développé par Facebook en 2015. C’est un langage fortement utilisé. Il permet émulation d’appareil mobile ainsi qu’un déploiement efficace sur les plateformes mobile.


### Justification du choix d’utiliser GitHub :

Les deux acteurs majeurs d’hébergement et de gestion de code source sont GitLab et GitHub.

J’ai choisi de travailler avec GitHub qui est la solution la plus connue du marché, choisie par le plus grand nombre d’utilisateurs surtout pour les projets open source. En outre, la masse de développeurs sur la plateforme apporte un enrichissement permanent de celle-ci.

GitHub a un meilleur référentiel au niveau des projets et est considérée comme la plateforme la plus performante et la plus stable.

### Justification du choix d’utiliser Postman :

« Cette interface graphique est utilisée par de nombreux développeurs. Elle facilite la construction de nos requêtes. C’est donc l’outil idéal pour tester des API sans devoir utiliser de code. »

### *Liste des outils, langages et modules utilisés*

Liste des outils et langages 

- Postman, 
  - Afin de réaliser et visualiser les requêtes API ainsi quand faire leur documentation
- Workbench
  - Outil permettant la création et la visualisation des tables de la base de données
- Typescript
  - TypeScript est un langage de programmation libre et open source développé par Microsoft qui a pour but d'améliorer et de sécuriser la production de code JavaScript (https://fr.wikipedia.org/wiki/TypeScript)
- TestFligth
  - Pour effectuer les testing de mon application par moi même et par d’autre beta testeur 

Liste module : 

React native navigation, expo-secureStore, Jest, bcrypt, Socket IO, Express et d’autre

