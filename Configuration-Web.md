Tout d'abord afin de modifier les configurations du serveur web ou de chacun des sites web, il vous faudra télécharger l'ensemble des fichiers de configuration ainsi que les fichers .js et .html contenus dans les dossiers :

[site web vitrine](https://github.com/SaitamEPHEC/AdminReseau/blob/master/web/web_vitrine)

[site web b2b](https://github.com/SaitamEPHEC/AdminReseau/blob/master/web/web_b2b)

[site web intranet](https://github.com/SaitamEPHEC/AdminReseau/blob/master/web/web_intra)


Une fois les fichiers de configurations modifiés, vous devrez reconstruire l'image en vous plaçant dans le répertoire contenant le Dockerfile et en lançant la commande : sudo docker build -t saitam/voip:latest .

Ensuite, vous devrez arrêter et supprimer le conteneur docker contenant les anciennes configurations, à l'aide des commandes : sudo docker stop voip puis sudo docker rm voip

Enfin, depuis le répertoire contenant le fichier docker-compose.yml, lancez la commande sudo docker-compose up -d pour relancer le conteneur.