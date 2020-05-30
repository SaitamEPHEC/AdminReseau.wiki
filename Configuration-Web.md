Tout d'abord afin de modifier les configurations du serveur web ou de chacun des sites web, il vous faudra télécharger l'ensemble des fichiers de configuration ainsi que les fichers .js et .html contenus dans les dossiers :

[site web vitrine](https://github.com/SaitamEPHEC/AdminReseau/blob/master/web/web_vitrine)

[site web b2b](https://github.com/SaitamEPHEC/AdminReseau/blob/master/web/web_b2b)

[site web intranet](https://github.com/SaitamEPHEC/AdminReseau/blob/master/web/web_intra)

Vous pouvez également changer les paramètres du reverse proxy en changeant le contenu du fichier de configuration que vous avez créé en copiant celui-ci :
[nginx conf](https://github.com/SaitamEPHEC/AdminReseau/blob/master/web/reverse_proxy/config_reverse_proxy.txt)

Et finalement vous pouvez changer les ports des différents services et autres en modifiant le [docker-compose.yml](https://github.com/SaitamEPHEC/AdminReseau/blob/master/web/docker-compose.yml)

Une fois les fichiers de configurations modifiés, vous devrez reconstruire l'image en vous plaçant dans le répertoire contenant le Dockerfile et en lançant la commande : `sudo docker build -t saitam/web_vitrine:latest .` ou `sudo docker build -t saitam/web_b2b:latest` et finalement `sudo docker build -t saitam/web_intra:latest`

Ensuite, vous devrez arrêter et supprimer docker-compose contenant les anciennes configurations, à l'aide des commandes : `sudo docker rmi -f $(sudo docker images -a -q)`

Enfin, depuis le répertoire contenant le fichier docker-compose.yml, lancez la commande `sudo docker-compose up -d` pour relancer le conteneur.