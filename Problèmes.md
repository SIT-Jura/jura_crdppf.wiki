# Error : 2 matches found based on name: network crdppf_default is ambiguous
Cette erreur est apparu la 1ère fois, le 24.11.2024

![image](https://github.com/SIT-Jura/jura_crdppf/assets/2852688/ed6abfae-994e-4431-a0e7-9bf792e92531)

Pour la résoudre, se rendre dans le répertoire de l'instance principale
`cd cd /var/www/vhosts/sitj/private/jura_crdppf`

Lister les réseau docker avec la commande
`docker network ls`

Analyser cette liste, il doit y avoir un doublon du crdppf_default
les supprimer avec :

`docker network rm ID`

effectuer `./refresh`

le problème devrait être résolu

