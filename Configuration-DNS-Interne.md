Tout d'abord afin de modifier les configurations du résolveur, du soa interne ou les configurations réseaux des utilisateurs, il vous faudra télécharger l'ensemble des fichiers de configuration ainsi que les Dockerfiles se trouvant ici : [Configs](https://github.com/SaitamEPHEC/AdminReseau/tree/master/dns/interne)

Pour modifier les configurations du résolveur, modifiez [les fichiers de config du résolveur ](https://github.com/SaitamEPHEC/AdminReseau/tree/master/dns/interne/resolveur)

Pour modifier les configurations du soa interne, modifiez [les fichiers de config du soa interne](https://github.com/SaitamEPHEC/AdminReseau/tree/master/dns/interne/soa-interne)

Pour modifier les configurations réseaux des utilisateurs, modifiez [les fichiers de config network](https://github.com/SaitamEPHEC/AdminReseau/tree/master/dns/interne/network)

Une fois les fichiers de configurations modifiés, vous devrez reconstruire les images des services modifiés en vous plaçant dans le répertoire contenant le Dockerfile en question et en lançant la commande correspondant aux services modifiés : 
résolveur : `sudo docker build -t saitam/resolveur:latest .`
soa interne : `sudo docker build -t saitam/soa_interne:latest .`
utilisateur administration : `sudo docker build -t saitam/administration:latest .`
utilisateur direction : `sudo docker build -t saitam/direction:latest .`
utilisateur atelier : `sudo docker build -t saitam/atelier:latest .`

Ensuite, vous devrez arrêter et supprimer les conteneurs dockers contenant les anciennes configurations, à l'aide des commandes suivantes correspondants aux services modifiés : 
résolveur : `sudo docker stop resolveur` puis `sudo docker rm resolveur`
soa interne : `sudo docker stop soa_interne` puis `sudo docker rm soa_interne`
utilisateur administration : `sudo docker stop administration` puis `sudo docker rm administration`
utilisateur direction : `sudo docker stop direction` puis `sudo docker rm direction`
utilisateur atelier : `sudo docker stop atelier` puis `sudo docker rm atelier`

Enfin, depuis le répertoire contenant le fichier _docker-compose.yml_ ([celui-ci](https://github.com/SaitamEPHEC/AdminReseau/blob/master/dns/interne/docker-compose.yml), lancez la commande correspondant au conteneur que vous voulez redémarrer : 
résolveur : `sudo docker-compose up -d resolveur`
soa interne : `sudo docker-compose up -d soa_interne`
utilisateur administration : `sudo docker-compose up -d administration`
utilisateur direction : `sudo docker-compose up -d direction`
utilisateur atelier : `sudo docker-compose up -d atelier`