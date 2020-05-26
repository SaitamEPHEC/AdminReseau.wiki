Tout d'abord afin de modifier les configurations du serveur DNS Externe, il vous faudra télécharger l'ensemble des fichiers de configuration ainsi que le Dockerfile se trouvant ici : [Configs](https://github.com/SaitamEPHEC/AdminReseau/tree/master/dns/soa-externe)

Pour modifier les déclarations de zones, vous devrez modifier le fichier [named.conf.local](https://github.com/SaitamEPHEC/AdminReseau/blob/master/dns/soa-externe/named.conf.local) 

Pour modifier les fichiers de zone, modifiez le fichier [db.wt1-8.ephec-ti.be](https://github.com/SaitamEPHEC/AdminReseau/blob/master/dns/soa-externe/zones/db.wt1-8.ephec-ti.be)

Une fois les fichiers de configurations modifiés, vous devrez reconstruire l'image en vous plaçant dans le répertoire contenant le Dockerfile et en lançant la commande : `sudo docker build -t saitam/soa_externe:latest .`

Ensuite, vous devrez arrêter et supprimer le conteneur docker contenant les anciennes configurations, à l'aide des commandes : 'sudo docker stop soa_externe' puis 'sudo docker rm soa_externe'

Enfin, depuis le répertoire contenant le fichier _docker-compose.yml_, lancez la commande `sudo docker-compose up -d` pour relancer le conteneur.


