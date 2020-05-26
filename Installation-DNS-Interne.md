1. Téléchargez le fichier [docker-compose.yml](https://github.com/SaitamEPHEC/AdminReseau/blob/master/dns/interne/docker-compose.yml)

2. Dans le répertoire où se trouve votre fichier docker-compose.yml, lancez les commandes suivantes : <br/> 
   Pour lancer le soa interne : `$ docker-compose up -d soa` <br/> 
   Pour lancer le résolveur interne : `$ docker-compose up -d resolveur` <br/> 
   Pour lancer un conteneur simulant un utilisateur du réseau (administrateur, directeur ou ouvrier de l'atelier) : 
   * `$ docker-compose up -d administration`
   * `$ docker-compose up -d direction`
   * `$ docker-compose up -d atelier`