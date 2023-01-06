[français](https://github.com/RealDoigt/raylib_misc/wiki/Installation-(fr.ca))
# Installation
Installer un projet raylib_misc n'est pas difficile, mais il existe plusieurs moyens de le faire.

## Sur Linux
### Avec REDSE
[REDSE](https://github.com/RealDoigt/raylib-d-setup-environment-script/blob/main/redse.sh) est l'installateur actuel de raylib_misc. Malheureusement, il est vieux et limité comme on va le voir très bientôt.

1. La première chose qu'il faut faire est de créer un dossier pour le projet et y mettre le script d'installation. 
2. Changer la [ligne 83](https://github.com/RealDoigt/raylib-d-setup-environment-script/blob/3887acf980983332721367c7e8310eb96185ece3/redse.sh#L83) de `dub add raylib-d` pour `dub add raylib-d@4.0.0`
3. Exécuter le script et selectionner l'option « y » quand la question "Use Doigt's raylib_misc utilities?" apparait.
4. [Télécharger](https://github.com/RealDoigt/raylib_misc/archive/refs/heads/main.zip) le code source de raylib_misc depuis Github. Il faudra mettre le fichier « lib » de l'archive zip dans le dossier source (et le renommer « raylib_misc »).

Malheureusement, le script ne configure pas le fichier .gitignore, donc il faut créer un fichier .gitignore à la racine du project avec le contenu suivant:
```.gitignore
source/raylib_misc/*
« nom du projet »
.dub
``` 
### Avec RMPI
RMPI est le nouveau script d'installation de raylib_misc. Il est beaucoup mieux que l'ancient, cependant il n'a pas été testé et la structure actuelle du projet n'est pas encore prête. Malgré tout, RMPI remplacera REDSE bientôt.

1. La première chose qu'il faut faire est de créer un dossier pour le projet. Ensuite il faut [télécharger](https://github.com/RealDoigt/RMPI/archive/refs/heads/main.zip) le script d'installation et l'y extraire.
    * S'il est nécessaire d'avoir le script de mise à jour, il faut aller le chercher directement sur le projet de [Alien-Hack](https://github.com/RealDoigt/Alien-Hack-D/blob/pr%C3%A9paration-pour-dub/data/update_rm.sh) pour l'instant.
    * Pour que le script fonctionne correctement, il faut que tous les fichiers du zip soient au niveau de la racine du projet et non dans leur propre dossier.
2. Exécuter le script.

### Manuellement
Ce guide assument que le lecteur dispose des connaissances techniques nécessaires au succès de cette méthode.

1. Créer un dossier pour le projet.
2. Exécuter la commande `dub init`, puis installer raylib-d 4.0.0 lors de son exécution
   * Alternativement, l'on peut exécuter la commande `dub add raylib-d@4.0.0` si l'on oubli de le faire durant l'initialisation.
3. [Télécharger](https://github.com/raysan5/raylib/releases/tag/4.0.0) les binaires de raylib (version 4.0.0) pour Linux.
4. Extraire le contenu de l'archive puis mettre les dossiers `lib` et `include` dans la racine du projet.
   * Bien entendu, si le but est d'avoir une compilation dynamique, il est préférable d'installer raylib normallement.
   * Dépendamment du besoin, il est possible qu'il soit nécessaire d'enlever les fichiers « .so » du dossier « lib » pour que le projet puisse compiler.
5. Modifier le fichier dub.json ou dub.sdl afin que la bibliothèque raylib soit bien linké.
6. [Télécharger](https://github.com/RealDoigt/raylib_misc/archive/refs/heads/main.zip) le code source de raylib_misc depuis github. Il faut mettre le dossier lib dans le dossier source du projet.
   * Alternativement, il est possible d'utiliser la commande `add-local` de dub.
7. Optionnellement, modifier le fichier .gitignore pour exclure le dossier de raylib_misc pourrait être une bonne idée si `add-local` n'a pas été utilisée pour installer la bibliothèque.

## Sur Windows
Attention: raylib_misc n'a jamais été testé sur Windows. Windows n'est pas une plateforme supportée. Pour avoir du support, il faut utiliser Linux.

### Utiliser les méthodes qui fonctionnent avec Linux
Un peu d'adaptation sera requis, mais il devrait théoriquement être possible de les utilisés avec WSL ou d'autres émulateurs unix tel que Cygwin et MSYS2.

### L'approche native
1. Installer raylib-d en suivant le [guide officiel (en anglais seulement)](https://github.com/schveiguy/raylib-d#installation).
2. [Télécharger](https://github.com/RealDoigt/raylib_misc/archive/refs/heads/main.zip) le code source de raylib_misc depuis Github. Il faudra mettre le fichier « lib » de l'archive zip dans le dossier source (et le renommer « raylib_misc »).

## Les autres systèmes d'exploitation
Attention: raylib_misc n'a jamais été testé sur d'autres systèmes d'exploitation. Linux est la seule plateforme supportée. Pour avoir du support, il faut utiliser Linux.

Avec un peu d'adaptation, la plupart des systèmes qui peux exécuter des scripts bash devraient pouvoir utiliser les deux premières méthodes discutés dans cet article. Dans REDSE, il faudra changer les lignes 65 et 69 à 71. Dans RMPI, c'est les lignes 54 et 58 à 64 qu'il faut changer. Si vous adapter RMPI à votre système, veuillez s'il-vous-plaît considérer faire un demande de fusion sur son répertoire.