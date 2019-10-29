## Langages et technologies utilisés

L'application est basée sur 3 langages frontend : HTML, CSS et JavaScript (qui représente la majeure partie du code).
En termes d'architecture, le système utilisé est le modèle MVC (Modèle, Vue, Contrôleur), qui permet de travailler sur des fichiers de taille réduite, travaillant de concert, avec une maintenance plus aisée de l'application. 

Le modèle MVC fonctionne comme suit:
 - Un fichier Modèle gère les éléments de données de l'application.
 - Un fichier Vue prend en charge la partie affichage, le DOM et les éléments d'animation le cas échéant.
 - Un fichier Contrôleur qui sera en quelques sortes le chef d'orchestre de l'application, faisant la liaison entre  Modèle et Vue afin d'afficher correctement les éléments récupérés dans les bases de données.

Dans le cas de Todo-List, les fichiers sont organisés ainsi :  
 - `index.html` (page de base, appels de scripts et du CSS)
 - Pour la partie JavaScript : 
   * `app.js` est le fichier général faisant appel à tous les autres
   * `controller.js` gère la liaison `model` - `view`
   * `helpers.js` est un script d'assistance pour la création de querySelectors spécifiques à l'application
   * `model.js` définit la gestion des données (ajout, suppression) dans le navigateur
   * `store.js` gère le stockage des données dans le cache du navigateur, afin que `model` puisse "travailler"
   * `template.js` est un modèle-type d'élément à afficher par `view`. Il gère par ailleurs les saisies douteuses  (équivalent d'htmlspecialchars)
   * `view.js` réagit aux interactions de l'utilisateur sur le DOM en affichant, déplaçant, masquant les éléments concernés.


***

## Fonctionnement de l'application

Lors du lancement, les scripts sont appelés par ordre d'utilisation : 
`helpers`, `store`, `model`, `template`, `view`, `controller`, et enfin `app`.

Cet ordre permet de préparer et sécuriser le stockage des données (`helpers`, `store`, `model`), puis de gérer la partie visible par l'utilisateur (`template`, `view`, `controller`) avant d'enfin renvoyer le tout de manière visible avec `app`.

A l'ouverture, l'application affiche une liste vide, mais quelques explications : 

![front](https://github.com/ThsBzs/P8OC/blob/master/Audit/img_audit/front.PNG)

L'interaction avec l'utilisateur est immédiatement possible. 

Lors du clic dans la barre affichant "What needs to be done ?", l'application attend une saisie. Lorsqu'elle est effectuée (via la touche entrée ou dès le changement de scope dans la page), la nouvelle tâche est mise en forme et affichée sous la barre de saisie. 

Pour valider une tâche, il suffit de cliquer sur la gauche de celle-ci. Elle est ensuite barrée et grisée. Pour la supprimer, le survol affiche sur la droite une croix cliquable. Enfin, pour la modification, un double-clic sur la tâche concernée suffit.

***

## Élément corrigés lors de la reprise du projet

Trois éléments posaient problème et ont été modifiés : 
  - Une faute de frappe (`adddItem`) dans le fichier `controller.js` empêchait l'ajout d'une nouvelle tâche
  - Un `console.log()` dans le même `controller.js`affichait lors de la suppression d'un élément l'ID de celui-ci. Cet affichage a été retiré.
  - Enfin, dans le fichier `store.js`, une correction a été apportée lors de la création de l'ID d'un nouvel élément. En effet, la méthode de création d'ID (choix aléatoire d'un nombre) laissait la possibilité d'attribuer un ID identique à deux tâches distinctes. L'ID est à présent calculé avec un timestamp, ce qui permet de s'assurer de ne jamais rencontrer deux ID identiques.

***

## Tests unitaires

Les tests ont été complétés pour vérifier le bon fonctionnement de l'application. Ils sont accessibles dans le fichier `ControllerSpecs.js`, leurs résultats sont consultables via `SpecRunner.html`.

