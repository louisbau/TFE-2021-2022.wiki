
## Technologies utilisées
Pour ce TFE, les technologies utilisées sont les suivantes :

Au niveau du développement mobile, j’ai utilisé le langage de programmation React Native en combinaison avec Expo, principalement développé sur IOS avec un simulateur.

Au niveau de la base de données, j’ai utilisé MySQL mais j’aurais très bien pu utiliser une autre base de données relationnelle. Cette base de données est créée et gérée grâce à Sequelize et Docker.

Au niveau serveur, j’ai utilisé Node Js avec Express comme langage backend et un ORM, Sequelize pour gérer la base de données. De plus, j’utilise nginx comme serveur web pour effectuer mes requêtes HTTPS et accéder à mon server Node JS depuis mon application mobile. Enfin, j’utilise un VPS de chez OVH ainsi qu’un nom domaine lié à un DNNSEC.

## *Justification du choix d’une application mobile* 
Les raisons du l’utilisation d’une application mobile pour mon projet, sont les suivantes :

- Tous les étudiants ne possèdent pas un ordinateur personnel, cependant la situation inverse existe aussi et c’est pour cela que j’ai choisis de choisir React Native qui pourrais permettre au projet d’etre déployer sur le web
- Il me semblait aussi important pour moi de créer un projet open source sur une application mobile, ce qui n’est pas très répondue.
- Je voulais aussi développer mes compétences de développement au niveau des langage liée au plateforme mobile et donc renforcer mes compétences en tant que développeur full stack
- L’application mobile touche plus le publique cible du projet
- …
### *Justification du choix d’utilisé React Native*  

Pour la réalisation de l’application mobile, j’ai choisi d’utilisé le Framework de Facebook, React Native car il possède de nombreuse qualité qui sont parfaitement adapté au projet que j’ai réalisé. Cette un langage Cross-Plateforme, tant utilisable sur iOS que Android, ce qui permet un gain de temps de développement. Noté aussi que react native peut aussi être disponible sur le web. React Native est un Framework très performant et donc parfait pour une application mobile qui demande pas mal de ressource. C’est aussi un projet open source et donc tout à fait en accord avec le projet en lui-même.  


### *Justification du choix d’utilisé Node Js*

Ensuite au niveau de la gestion des appels et de la base de données, j’ai choisi d’utilisé le langage de programmation, Node Js pour la partie backend. C’est un langage performant qui permet la mise en place et la gestion de nombreuse base données garce a des outils tel que Sequelize (ORM), qui va permettre aux clients intéressés de choisir la base de données adéquats sans faire énormément de modification au niveau du code 

En ce qui concerne le backend du site web nous avons décidé d'utiliser le nodeJS car nous connaissons tous le langage javascript et donc la prise en main de NodeJs sera très simplifiée. De plus, NodeJs est très efficace en ce qui concerne le traitement de nombreuses requêtes simultanée et les gères très efficacement.

Tout cela est due à sa conception asynchrone qui permet d'éviter les attentes et d'ainsi lancer plusieurs requêtes en parallèles.

Finalement, nous pouvons considérer que cette technologie est "fiable" car elle est utilisée par des géants du web tels que Netflix, Uber, Ebay ou encore la Nasa.

A changer cette merde 


### *Justification du choix d’utilisé MySQL*

Enfin j’ai décidé d’utiliser pour ce projet une base de données relationnelle, Mysql, qui est un service en partie open source (ce documenté), qui est facile à mettre en place et qui utilise SQL. Néanmoins, les clients potentiels sont libre d’utilisé d’autre base de données peut être plus adéquats à leur situation (ce qui est possible grâce à Sequelize). Il m’a aussi sembler plus adéquats d’utiliser une base de données relationnelles ou mise en place de relation entre les donner est primordiale

### *Justification du choix d’utilisé NGINX*

Mais encore, au niveau de déploiement du server backend, j’ai décidé utiliser Nginx, c’est un service web open-source qui permet de facilement mettre en ligne une application avec des performance optimal.

### *Justification du choix d’utilisé EXPO*

C’est un Framework qui permet de créer des applications natives sur Android et IOS à l’aide de React (qui se base sur du javascript). Il permet donc un développement multiplateforme et rapide pour la création d’une application mobile. Ce Framework open source a été créer et développer par Facebook en 2015. C’est un langage fortement utilisé. 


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

