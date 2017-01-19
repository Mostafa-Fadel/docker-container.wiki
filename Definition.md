# Qu’est que Docker?
Vous pouvez penser Docker comme étant un gestionnaire de conteneurs pour les systèmes d'exploitation basés sur UNIX. Donc, fondamentalement, il vous permet de créer des nombreux environnements isolés sur un seul noyau. Docker permet d'embarquer une application dans un container virtuel qui pourra s'exécuter sur n'importe quel serveur. D'abord optimisé pour Linux, il l'est désormais pour Windows Server.

Docker propose une manière pour construire un container auto suffisant et léger, qui peut être installé sur différentes cibles de manière identique.

Deux notions de base pour docker : image et conteneur:

Image : c’est la base ou on construire notre conteneur (comme classe en java)

Un conteneur : (c’est comme un objet ou instance de cet image): est une enveloppe virtuelle qui permet de packager les applications avec tous les éléments dont elle a besoin pour fonctionner : fichiers source, RunTime librairies, outils et fichiers. Ils sont packagés dans un ensemble cohérent et prêt à être déployé sur un quel serveur et son OS.

Contrairement à la virtualisation de serveurs et à une machine virtuelle, le conteneur n’intègre pas d’OS, il s’appuie directement sur le système d’exploitation du serveur sur lequel il est déployé.

## Histoire du docker :

Docker a été développé par Solomon Hykes pour un projet interne de dotCloud, une société proposant une plate-forme en tant que service, avec les contributions d'Andrea Luzzardi et Francois-Xavier Bourlet, également employés de dotCloud. Docker est une évolution basée sur les technologies propriétaires de dotCloud, elles-mêmes construites sur des projets open source.

Docker a été distribué en tant que projet open source à partir de mars 2013.

Au 18 novembre 2013, le projet a été mis en favoris plus de 7300 fois sur GitHub (14e projet le plus populaire), avec plus de 900 forks et 200 contributeurs.

Au 9 mai 2014, le projet a été mis en favoris plus de 11000 fois sur GitHub, avec plus de 1900 forks et 420 contributeurs.

En octobre 2015, le projet a été mis en favoris plus de 25000 fois sur GitHub, avec plus de 6 500 forks et 1 100 contributeurs.

En septembre 2016, le projet a été mis en favoris plus de 3 000 fois sur GitHub, avec plus de 10 000 forks et 1 400 contributeurs.

