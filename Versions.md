# pyramid_oereb
Mise à jour dans le fichier : `/jura_crdppf/setup.py`
* Version pyramid_oereb :
 [https://github.com/openoereb/pyramid_oereb/tags](https://github.com/openoereb/pyramid_oereb/tags)

# pyramid_client
Mise à jour dans le fichier : `/jura_crdppf/client/setup.py`
* Version pyramid_client :
  [https://pypi.org/project/oereb-client/#history](https://pypi.org/project/oereb-client/#history)

### Version de test
* Version de test pyramid_client :
  [https://test.pypi.org/project/oereb-client/#history](https://test.pypi.org/project/oereb-client/#history)

Pour l'utiliser la version de test, il faut pouvoir accéder à test.pypi.org de manière explicite, car normalement se sont les versions officielles qui sont utilisées.

En principe, les lignes correspondantes à cette activation sont commentées dans le code et il suffit de les réactiver.

Pour connaitre les endroits à modifier, faire :

`git grep test.pypi.org`

**Ne pas oublier de remettre les valeurs de base après les tests**

# pyramid_oereb_mfp
Mise à jour dans les fichiers : `/jura_crdppf/print/print-apps/oereb`
* Version pyramid_oereb_mfp :
[https://github.com/openoereb/pyramid_oereb_mfp/tags](https://github.com/openoereb/pyramid_oereb_mfp/tags)

# Python
Il faut modifier la première ligne du Makefile, et utiliser le numéro de la version la plus récente du python qui est disponible sur le serveur.

# Monitoring
Lien permettant de vérifier l'état du pyramid_oereb des cantons : 
[https://monitoring.oereb.services/](https://monitoring.oereb.services/)