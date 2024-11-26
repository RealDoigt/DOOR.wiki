[english](https://github.com/RealDoigt/DOOR/wiki/Installation)
# Installation
Installer un projet DOOR n'est pas difficile, mais il existe plusieurs moyens de le faire.

## Les autres systèmes d'exploitation
Attention: DOOR n'a jamais été testé sur d'autres systèmes d'exploitation. Linux est la seule plateforme supportée. Pour avoir du support, il faut utiliser Linux.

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
6. [Télécharger](https://github.com/RealDoigt/DOOR/archive/refs/heads/main.zip) le code source de DOOR depuis github. Il faut mettre le dossier lib dans le dossier source du projet.
   * Alternativement, il est possible d'utiliser la commande `add-local` de dub.
7. Optionnellement, modifier le fichier .gitignore pour exclure le dossier de DOOR pourrait être une bonne idée si `add-local` n'a pas été utilisée pour installer la bibliothèque.

### L'approche native
1. Installer raylib-d en suivant le [guide officiel (en anglais seulement)](https://github.com/schveiguy/raylib-d#installation).
2. Installer DOOR avec dub (`dub add door`).