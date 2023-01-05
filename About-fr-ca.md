# À propos de raylib_misc
raylib_misc est un adaptateur orienté objet, une couche d'abstraction et une bibliothèque d'utilitaires divers qui peut être utilisé comme un quasi-remplacement de raylib-d. Bien qu'on ait toujours besoin de raylib-d, car raylib_misc l'utilise à l'interne, il n'est pas nécessaire de l'utiliser la majorité du temps.

## Buts du projet
Le but du projet est de rendre plus facile le développement de jeux utilisant la bibliothèque raylib en introduisant des outils d'utilité générale. Le projet n'a pas vraiment de plan; les fonctionnalités sont ajoutées au fur et à mesure que les besoins augmentent.

Dans un futur lointain, raylib_misc utilisera draylib au lieu de raylib-d à l'interne. Cela entraînera des changements structurels importants.

## Exemples
Il n'y a pas beaucoup de projets qui utilisent cette bibliothèque. Pour l'instant, il n'y a que [Alien-Hack](https://github.com/RealDoigt/Alien-Hack-D), qui est un projet de jeu pour la Steam Deck en cours de développement. 

## Outils
Il y a quelques scripts shell très utiles pour l'installation et la mise à jour de raylib_misc afin de rendre l'expérience plus agréable: 
* [REDSE](https://github.com/RealDoigt/raylib-d-setup-environment-script/blob/main/redse.sh) est le script d'installation pour Linux. Il peut aussi servir pour installer un projet raylib-d normal. Il sera bientôt obsolète. Il n'est déjà plus recommandé d'utiliser ce script pour installer un projet normal sauf dans le cas où l'installateur officiel ne fonctionne pas. Dans un tel cas, il est possible que l'utilisateur soit forcé de modifier le script pour qu'il ait chercher les binaires de raylib qui sont plus récents or modifier la version fournie à la commande dub pour raylib-d 4.0.0.
* [RMPI](https://github.com/RealDoigt/RMPI) est le nouvel installateur. Il fait un peu plus de choses que l'installateur original. C'est ce script qui sera mis à jours dans le futur. 
* update_rm.sh est un script shell qui met à jour raylib_misc et permet de tester les différentes branche de la bibliothèque. Le script est automatiquement installé par RMPI.