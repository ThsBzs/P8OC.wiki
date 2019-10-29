## Langages et technologies utilisés

L'application est basée sur 3 langages frontend : HTML, CSS et JavaScript (qui représente la majeure partie du code).
En termes d'architecture, le système utilisé est le modèle MVC (Modèle, Vue, Contrôleur), qui permet de travailler sur des fichiers de taille réduite, travaillant de concert, avec une maintenance plus aisée de l'application. 

Le modèle MVC fonctionne comme suit:
 - Un fichier Modèle gère les éléments de données de l'application, le stockage dans le cache du navigateur.
 - Un fichier Vue prend en charge la partie affichage, le DOM et les éléments d'animation le cas échéant.
 - Un fichier Contrôleur qui sera en quelques sortes le chef d'orchestre de l'application, faisant la liaison entre  Modèle et Vue afin d'afficher correctement les éléments récupérés dans les bases de données.

Dans le cas de Todo-List, les fichiers sont organisés ainsi :  
 - `index.html` (page de base, appels de scripts et du CSS)
 - Pour la partie JavaScript : 
   * `app.js` est le fichier général faisant appel à tous les autres
   * `controller.js` gère la liaison 
   * `helpers.js`
   * `model.js`
   * `store.js`
   * `template.js`
   * `view.js`
