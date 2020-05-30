1. Téléchargez le fichier [docker-compose.yml](https://github.com/SaitamEPHEC/AdminReseau/blob/master/web/docker-compose.yml)

2. Nous utilisons un reverse proxy pour faire le redirection vers les domaines de nos sites, vous devrez donc installer nginx sur votre machine en utilisant la commande : `sudo apt install nginx`

3. Il vous faudra ensuite télécharger le fichier [nginx_conf](https://github.com/SaitamEPHEC/AdminReseau/blob/master/web/reverse_proxy/config_reverse_proxy.txt)
et copier son contenu dans votre configuration nginx

4. Dans le répertoire où se trouve votre fichier docker-compose.yml, lancez la commande la suivante : `$ docker-compose up -d`