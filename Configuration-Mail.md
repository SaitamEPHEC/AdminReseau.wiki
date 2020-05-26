Tout d'abord afin de modifier les configurations du serveur mail, il vous faudra télécharger l'ensemble des fichiers de configuration ainsi que le Dockerfile.[Config](https://github.com/SaitamEPHEC/AdminReseau/blob/master/mail2) <br/>
Les configurations de Squirrelmail se trouvent [ici](https://github.com/SaitamEPHEC/AdminReseau/blob/master/mail2/config.php) <br/>
Les configurations de Postfix se trouvent [ici](https://github.com/SaitamEPHEC/AdminReseau/blob/master/mail2/main.cf)

Une fois les fichiers de configurations modifiés, vous devrez reconstruire l'image en vous plaçant dans le répertoire contenant le Dockerfile et en lançant la commande : `sudo docker build -t saitam/mail2:latest .`

Ensuite, vous devrez arrêter et supprimer le conteneur docker contenant les anciennes configurations, à l'aide des commandes : `sudo docker stop mail2` puis `sudo docker rm mail2`

Enfin, depuis le répertoire contenant le fichier _docker-compose.yml_, lancez la commande `sudo docker-compose up -d` pour relancer le conteneur.