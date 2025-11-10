# Troubleshooting 1 - Admins et réseaux
**JUNION Benjamin (HE202482)**

**10 Novembre 2025**

## Bug Report
Depuis peu, les employés et la direction de WoodyToys se plaignent de ne plus pouvoir consulter Internet.
Les utilisateurs sont sous Linux Ubuntu 
Les utilisateurs (autant employés que directions) n'ont pas accès à Internet lorsqu'ils s'y rendent (par google, safari, ...)

## Collecte de symptômes 
* On sait qu'un informaticien est venu manipulé le serveur DHCP et que le problème est apparu depuis.
* On lance tous les appareils et on lance le service dhcp. Celui ci est sensé se lancer et attribuer les adresses ip dans le range des configs aux périphériques du réseaux. On tape la commande **dhcpd -d **
<img width="811" height="580" alt="image" src="https://github.com/user-attachments/assets/0ddc0690-35ef-4cf8-ac84-15f42cdf414a" />
2 demandes d'adresses IP sont émises et 2 adresses IP sont données ce qui est cohérent avec le nombre d'appareil sur le réseau (PC Direction et PC employés)

* On vérifie l'adressage IP du serveur dhcp avec la commande **ifconfig**
<img width="793" height="416" alt="image" src="https://github.com/user-attachments/assets/3a1d72a8-fbe1-4c73-8e37-e5ce1dd603ae" />

* On vérifie la configuration gateway des pc pour savoir si l'on peut sortir du réseau de la bonne manière. Les gateways sont sensés être l'adresse ip du routeur du réseau (192.168.0.254). On utilise la commande **iproute**
<img width="822" height="98" alt="image" src="https://github.com/user-attachments/assets/79ca98a4-d6bb-42b8-a23d-d80621a89af9" />
L'adresse de la gateway est bonne

* On tente un **ping **depuis le pc de la direction. D'après le problème initial, nous ne sommes pas sensés recevoir de réponse.
<img width="717" height="242" alt="image" src="https://github.com/user-attachments/assets/a8d55f1d-49f1-4a7c-b6f6-0053dceff70d" />
Lorsqu'on ping à l'extérieur du réseau, nous recevons des reponses, ce qui indique que nous avons bel et bien Internet. Le problème vient donc d'autre part.

* On tente maintenant un **ping **vers **www.google.com**
<img width="605" height="74" alt="image" src="https://github.com/user-attachments/assets/e3933199-bbc7-46f3-aa35-01dc36dadfe7" />
Nous n'avons pas de réponses depuis le ping avec une adresse complète. Le problème viendrait donc plutot du résolveur DNS

## Identification et description du problème

Le bug vient donc que lorsqu'on tape une adresse DNS plutôt qu'une adresse ip. Dans ce cas une des théories les plus probable est que le lien entre le résolveur et le serveur DHCP n'est pas correcte (puisque c'est après avoir touché au serveur dhcp que cela ne fonctionne plus, le lien depuis dhcp est peut-être erroné. 

## Proposition de solution 

Si on se rends sur le serveur DHCP afin de vérifier la config, on se rends vers le fichier de configuration (**cd /etc/dhcp/**) et on entre dedans (**nano dhcpd.conf**) pour le vérifier :
<img width="799" height="571" alt="image" src="https://github.com/user-attachments/assets/14b2c03c-f587-46d0-8604-8aea2b7f06d5" />


On vérifie l'adressage IP du serveur DNS :  
<img width="767" height="444" alt="image" src="https://github.com/user-attachments/assets/3fe45004-da58-41fe-afa6-a857e827e391" />

L'adressage renseigné dans le fichier de configuration n'est pas la bonne. L'adresse ip est sensé être 192.168.0.2 dans le fichier de configuration et l'adresse renseigné est 192.168.0.1.

Le solution serait de changer dans le fichier de configuration l'adresse du serveur DNS.

