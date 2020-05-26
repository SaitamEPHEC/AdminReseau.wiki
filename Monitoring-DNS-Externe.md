À l'aide de la commande `dig`, il est possible de monitorer le service DNS externe. 

Exemple : si l'on veut tester que le fichier de zone est bien configuré pour faire correspondre l'adresse de notre site web vitrine (_www.wt1-8.ephec-ti.be_) avec l'adresse du VPS sur lequel se trouve notre serveur web (_51.178.40.70_), nous taperons la commande : `dig www.wt1-8.ephec-ti.be`

Si nous obtenu une réponse et que c'est la réponse souhaitée, nous pouvons considérer que la configuration est bonne concernant ce qui a été testé. 