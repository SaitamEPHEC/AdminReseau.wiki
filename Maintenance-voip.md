Pour l'ajout d'un troisième comptable par exemple, il faut : <br/>
-modifier le fichiers user.conf qui se trouve dans le dossier conf (ici) <br/>
-rajouter ces lignes (en modifiant bien évidement avec les informations du nouveau comptable) <br/>
 [comptable3] (template)<br/>
 username = comptable3<br/>
 Callerid = "comptable3" <203><br/>
 Secret = secret<br/>
 Mailbox = 203<br/>
 context = Compta<br/>

Une fois les fichiers de configurations modifiés, vous devrez reconstruire l'image en vous plaçant dans le répertoire contenant le Dockerfile et en lançant la commande : `sudo docker build -t saitam/voip:latest .`

Ensuite, vous devrez arrêter et supprimer le conteneur docker contenant les anciennes configurations, à l'aide des commandes : `sudo docker stop voip` puis `sudo docker rm voip`

Enfin, depuis le répertoire contenant le fichier _docker-compose.yml_, lancez la commande `sudo docker-compose up -d` pour relancer le conteneur.
