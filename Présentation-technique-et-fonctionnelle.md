## Langages et technologies utilisés

L'application est basée sur 3 langages frontend : HTML, CSS et JavaScript (qui représente la majeure partie du code).
En termes d'architecture, le système utilisé est le modèle MVC (Modèle, Vue, Contrôleur), qui permet de travailler sur des fichiers de taille réduite, travaillant de concert, avec une maintenance plus aisée de l'application. 

Par ailleurs, l'ensemble des scripts JS est programmé en orienté Objet.

Le modèle MVC fonctionne comme suit:
 - Un fichier Modèle gère les éléments de données de l'application.
 - Un fichier Vue prend en charge la partie affichage, le DOM et les éléments d'animation le cas échéant.
 - Un fichier Contrôleur qui sera en quelque sorte le chef d'orchestre de l'application, faisant la liaison entre  Modèle et Vue afin d'afficher correctement les éléments récupérés dans les bases de données.

Dans le cas de Todo-List, les fichiers sont organisés comme suit :  
 - `index.html` (page de base, appels de scripts et du CSS)
 - Pour la partie JavaScript : 
   * `app.js` est le fichier général faisant appel à tous les autres
   * `controller.js` gère la liaison `model` - `view`
   * `helpers.js` est un script d'assistance pour la création de querySelectors spécifiques à l'application
   * `model.js` définit la gestion des données (ajout, suppression) dans le navigateur
   * `store.js` gère le stockage des données dans le cache du navigateur, afin que `model` puisse "travailler"
   * `template.js` est un modèle-type d'élément `<li>` à afficher par `view`. Il gère par ailleurs les saisies douteuses  (équivalent d'htmlspecialchars)
   * `view.js` réagit aux interactions de l'utilisateur sur le DOM en affichant, déplaçant, masquant les éléments concernés.


***

## Fonctionnement général

Lors du lancement, les scripts sont appelés par ordre d'utilisation : 
`helpers`, `store`, `model`, `template`, `view`, `controller`, et enfin `app`.

![scripts](https://github.com/ThsBzs/P8OC/blob/master/Audit/img_audit/scripts.PNG)

Cet ordre permet de préparer et sécuriser le stockage des données (`helpers`, `store`, `model`), puis de gérer la partie visible par l'utilisateur (`template`, `view`, `controller`) avant d'enfin renvoyer le tout de manière visible avec `app`.

A l'ouverture, l'application affiche une liste vide, mais quelques explications : 

![front](https://github.com/ThsBzs/P8OC/blob/master/Audit/img_audit/front.PNG)

L'interaction avec l'utilisateur est immédiatement possible. 

Lors du clic dans la barre affichant "What needs to be done ?", l'application attend une saisie. Lorsqu'elle est effectuée (via la touche entrée ou dès le changement de focus dans la page), la nouvelle tâche est mise en forme et affichée sous la barre de saisie. 

Pour valider une tâche, il suffit de cliquer sur la gauche de celle-ci. Elle est ensuite barrée et grisée. Pour la supprimer, le survol affiche sur la droite une croix cliquable. Enfin, pour la modification, un double-clic sur la tâche concernée suffit.

***

## Fonctionnement technique

De manière générale, les interactions de l'utilisateur avec l'application sont gérées par deux éléments principaux : 
 - `View.render()` contrôle l'affichage en fonction d'un certain nombre d'éléments passés en paramètres (filtre, Todo supprimé...)
 - `Controller.js` comporte plusieurs méthodes faisant appel à `View.render()`, associé à certaines fonctions issues du `model` : `Controller.addItem()`, `Controller.removeItem()`, `Controller.editItem()`...

### A l'ouverture de l'application
Une fois les scripts chargés, `app.js` instancie un `Todo`. Celui-ci appelle `storage.js` qui va créer en local (dans le cache du navigateur) une base de données nommée `todos-vanillajs`. La BDD est ensuite utilisée par `model.js`.

Le modèle de Todo (tâche) est ensuite généré par `template.js`, pour être utilisé par `view.js` si nécessaire.

### Création d'un nouveau Todo
`controller.js` appelle, via la méthode `addItem()`, `model.js` pour enregistrer dans `storage` (initialisé par `store.js`) le nouveau Todo. Puis, `view.js` vide la barre de saisie et affiche le nouveau Todo, en utilisant le modèle fourni par `template.js`.

### Suppression d'un Todo
`model.js` va effacer de `storage` l'élément dont l'ID correspond à celui sur lequel l'utilisateur a cliqué. ensuite, `view.js` recharge l'affichage pour supprimer le Todo. 

### Modification d'un Todo
Il est possible de modifier une tâche par un simple double-clic sur celle-ci. Dans ce cas, `controller` appelle `model.read()` pour récupérer l'ID du Todo concerné. Celui-ci est ensuite remplacé par une barre de saisie via `view.render()`, et la modification est possible. Lorsqu'elle est terminée, l'item est enregistré et l'affichage rechargé.

### Gestion des filtres
Todo-List permet à l'utilisateur de filtrer l'affichage des Todos en fonction d'un filtre `completed` (boolean). Lorsque celui-ci est modifié, une classe CSS est ajoutée au Todo concerné.

Il est possible de gérer l'affichage des Todos : tous, en cours, complétés. Cette fonction est gérée par `controller.js` via `showAll()`, `showActive()` et `showCompleted()`. Ces trois fonctions font ensuite appel à `model.js` et `view.js` pour renvoyer et afficher seulement les Todos répondant au filtre choisi. Par défaut, le filtre (appelé `route` dans le `controller`) est `all` (tous).


***

## Élément corrigés lors de la reprise du projet

Trois éléments posaient problème et ont été modifiés : 
  - Une faute de frappe (`adddItem`) dans le fichier `controller.js` empêchait l'ajout d'une nouvelle tâche
  - Un `console.log()` dans le même `controller.js`affichait lors de la suppression d'un élément l'ID de celui-ci. Cet affichage a été retiré.
  - Enfin, dans le fichier `store.js`, une correction a été apportée lors de la création de l'ID d'un nouvel élément. En effet, la méthode de création d'ID (choix aléatoire d'un nombre) laissait la possibilité d'attribuer un ID identique à deux tâches distinctes. L'ID est à présent calculé avec un timestamp (`Date.now()`), ce qui permet de s'assurer de ne jamais rencontrer deux ID identiques.

***

## Tests unitaires

Les tests ont été complétés pour vérifier le bon fonctionnement de l'application. Ils sont accessibles dans le fichier `ControllerSpecs.js`, leurs résultats sont consultables via `SpecRunner.html`.

