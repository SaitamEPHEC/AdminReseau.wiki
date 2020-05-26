À l'aide de la commande `dig`, il est possible de monitorer le service DNS interne. 

Exemple : si l'on veut tester qu'un utilisateur (ex : administration) puisse accéder au site web interne (erp.intranet), nous accéderons au terminal de l'utilisateur avec la commande `sudo docker exec -it administration /bin/bash` puis nous taperons la commande : `dig erp.intranet`

Si nous obtenu une réponse et que c'est la réponse souhaitée, nous pouvons considérer que la configuration est bonne concernant ce qui a été testé. 