Pour le déploiement de l’application mobile, j’ai utilisé Expo, idéal pour fournir la version à déployer à Apple.

Cependant, les conditions d’Apple pour le déploiement de mon application considérée comme une application de réseaux sociaux, étaient nombreuses et m’ont demandé de changer un grand nombre d’éléments dans mon code, ainsi que d’ajouter certaines fonctionnalités complémentaires, ce qui rendu la tâche très longue.

Au niveau du déploiement serveur, j’ai utilisé un VPS fournit par OVH pour héberger mon infrastructure backend ainsi que ma base de données et de mon serveur Web.

Mais encore, au niveau de déploiement du serveur backend, j’ai décidé utiliser Nginx, c’est un service web open-source qui permet de facilement mettre en ligne une application avec des performances optimales.

Pour un déploiement rapide et efficace de mon application, j’ai choisi d’utiliser docker compose qui permet de déployer des images docker et aussi de créer des réseaux d’images. J’ai donc utilisé une image MySQL pour la base de données mais aussi une image Node.js et enfin une image Nginx pour les services coté backend. J’ai aussi utilisé une image Certbot pour obtenir la certification SSL.

Fonctionnalités ajoutées pour le déploiement :
- Filtrage des messages à caractère vulgaire
- Signalement de message
- Dialogue de permission au niveau l’utilisation des ressources du téléphone
- …