Tout d'abord afin de modifier les configurations du serveur mail, il vous faudra télécharger l'ensemble des fichiers de configuration ainsi que le Dockerfile.[Config](https://github.com/SaitamEPHEC/AdminReseau/blob/master/voip) <br/>
Toutes les configurations d'Asterisk se trouvent [ici](https://github.com/SaitamEPHEC/AdminReseau/tree/master/voip/config)

Une fois les fichiers de configurations modifiés, vous devrez reconstruire l'image en vous plaçant dans le répertoire contenant le Dockerfile et en lançant la commande : `sudo docker build -t saitam/voip:latest .`

Ensuite, vous devrez arrêter et supprimer le conteneur docker contenant les anciennes configurations, à l'aide des commandes : `sudo docker stop mail2` puis `sudo docker rm voip`

Enfin, depuis le répertoire contenant le fichier _docker-compose.yml_, lancez la commande `sudo docker-compose up -d` pour relancer le conteneur.