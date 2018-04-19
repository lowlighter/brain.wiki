L'interface A-layer est la première interaction de l'utilisateur avec l'application. C'est par celle-ci que sont gérées la navigation entre les applications via un page d'accueil, et les communications WebSocket côté serveur de chaque applications.

## Page d'accueil

![alayer](https://github.com/lowlighter/brain/blob/master/miscelleanous/wiki/alayer.jpg)

La page d'accueil du client est disponible via le serveur local ou distant lancé au préalable, sur le port 3000. La page comporte deux sections distinctes

### Applications

Cette partie permet la navigation entre les applications de la plateforme. L'ajout d'application sur la plateforme se fait directement sur [le code client](https://github.com/lowlighter/brain/blob/2005511db8bb7ac7793364a0e4e67ee32cc73cd2/alayer/client/index.html#L11) pour un visuel. L'application peut être ajoutée sans être active en y ajoutant l'attribut *disable*.
Il est également nécessaire d'ajouter le chemin du dossier de l'application à [la liste des routes](https://github.com/lowlighter/brain/blob/67a864c4cac1ace653f44ba8bdeb2239c9d1891e/alayer/modules/server.js#L27) du serveur.

### Connectique

La connectique de la plateforme aux différents appareils est symbolisée par la présence, ou non, de certains personnages sur l'interface principale.

## Serveur

![alayer](https://github.com/lowlighter/brain/blob/master/miscelleanous/wiki/alayer.png)

