Welcome to the R-seaux-2-synth-se wiki!


RAPPEL: à quoi sert un router?

Un router sert à faire transiter des paquets de données d'une interface réseau vers une autre.

Avantage du routage RIP par rapport au routage statique:

-dynamique (les routeurs apprennent les routes automatiquement)  ==> statique dans le cas d'un routage statique (logique)

-s'adapte aux changements(détecte les changements de topologie dans le réseau, met à jour les tables de routages en conséquence) ==> si il y a une nouvelle route, l'admin réseau doit l'encoder sur tout les router dans le cas d'un routage statique.

-échange d'infos de routage entre les différents routeurs ==> aucun échange entre les routeurs dans le cas d'un routage statique.

exemple de routage statique : 
R1(config)#ip route 192.168.30.0 255.255.255.0 192.168.20.254

exemple en routage RIP : 
R1(config)# router rip
R1(config-router)#network 192.168.30.0
R1(config-router)#network 192.168.20.0


Si on utilise des sous-réseaux de tailles différentes, il faut utiliser rip version 2.

R1(config)#router rip
R1(config-router)#version 2


On peut également rajouter la passive-interface dans la configuration du router qui indique à celui-ci qu'il ne faut pas envoyer les tables de routages sur les tables où ce n'est pas nécéssaire (sur pc1 par exemple).

R1(config-router)#passive-interface G0/0



