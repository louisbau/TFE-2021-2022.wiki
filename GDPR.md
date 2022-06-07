Cette partie est une partie très importante car mon application utilise des informations personnelles des utilisateurs mais doit aussi répondre directement aux grands nombres de recommandations que les plateformes mobiles exigent.

## 1. Quelles sont les données personnelles recueillies :
Au niveau du projet, les données recueillies sont les suivantes :
- Adresse électronique
- Nom (prénom)
- Mots de passe

Ces données sont nécessaires pour identifier un utilisateur dans l’application mobile.
Cependant d’autre données sont aussi recueillies comme les messages envoyés ainsi que des images et des messages audios.


## 2. Quelles sont les actions prises pour traiter ces données

Dans ce projet, j’ai utilisé un algorithme de chiffrement et de salage (salt) réalisé par le module Bcrypt pour sécuriser les données sensibles des utilisateurs. Pour l’instant, je ne chiffre que les mots de passe. (Raison identifiant de l’école).
Deuxièmement, dans le cadre de l’application, j’ai aussi mis en place une méthode de cryptage et encryptage des données au niveau des communications entre les utilisateurs.

Pour la réalisation de ce projet, j’ai dû informer et faire valider par l’utilisateur des conditions générales ainsi que la politique de confidentialité qui a été élaborée pour l’application mobile.

Vous trouverez ci joint :
- Les conditions générales : https://opentalkapp.org/
- Politique de confidentialité : https://www.freeprivacypolicy.com/live/53c30b9e-a0ab-4e3f-a9d0-3553e70a1925


Ces fichiers sont nécessaires pour répondre à la recommandation de Apple qui était la suivante :
“Require that users agree to terms (EULA) and these terms must make it clear that there is no tolerance for objectionable content or abusive users”6