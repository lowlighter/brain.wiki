L'interface A-layer est la première interaction de l'utilisateur avec l'application. C'est par celle-ci que sont gérées la navigation entre les applications via un page d'accueil, et les communications WebSocket côté serveur de chaque applications.

## Page d'accueil

![alayer](https://github.com/lowlighter/brain/blob/master/miscelleanous/wiki/alayer.jpg)

La page d'accueil du client est disponible via le serveur local ou distant lancé au préalable, sur le port 3000. La page comporte deux sections distinctes

### Applications

Cette partie permet la navigation entre les applications de la plateforme. L'ajout d'application sur la plateforme se fait directement sur [le code client] pour un visuel. L'application peut être ajoutée sans être active en y ajoutant l'attribut *disable*.
Il est également nécessaire d'ajouter le chemin du dossier de l'application à [la liste des routes] du serveur.

### Connectique

## Serveur

![alayer](https://github.com/lowlighter/brain/blob/master/miscelleanous/wiki/alayer.png)

