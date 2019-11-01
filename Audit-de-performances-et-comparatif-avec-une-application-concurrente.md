## Audit de performances

Afin de mesurer les performances de notre application (temps de chargement des scripts, temps d'attente avant de pouvoir interagir avec la page...), nous utilisons le service Lighthouse de Google. Celui-ci renvoie un rapport incluant les temps de chargement des scripts, des images, le niveau d'accessibilité, la qualité du référencement, les bonnes pratiques respectées ou non, ainsi qu'une note générale concernant la possibilité de maintenir facilement l'application à jour sur la durée.

Des pistes d'améliorations sont présentées dans le chapitre Analyse des métriques.

L'intégralité du rapport d'audit est joint au présent repo (dossier Audit).

***

### Résultats généraux

![Lighthouse](https://github.com/ThsBzs/P8OC/blob/master/Audit/img_audit/img_todoApp/generalDoc.PNG )

On constate d'emblée que notre application est très bien notée au niveau de la performance, beaucoup moins pour l'accessibilité. Ceci est dû aux couleurs utilisées, qui sont très peu contrastées, rendant la lecture compliquée pour les personnes souffrant de problèmes de vue. Par ailleurs, les éléments `<input>` ne disposent pas de placeholders, les ajouter permettrait aux logiciels de type screenreader de parcourir plus efficacement la page.

Concernant la performance générale, les faibles temps de chargement des scripts ainsi que l'absence d'appels à des services tiers permet de conserver une vitesse de rendu très élevée.

Pour la partie bonnes pratiques, le principal problème est lié à l'utilisation de requêtes HTTP non sécurisées. Cela rend notre application vulnérable au piratage durant l'utilisation.

Le référencement pourrait être amélioré avec l'ajout de balises `<meta name="viewport">` pour définir une taille d'affichage de départ.

La mesure Progressive Web App correspond à une synthèse des précédentes, et propose quelques recommandations pour l'amélioration continue de l'application. 

Un point important à noter est la bonne qualité du rendu sur mobile. 

***

### Analyse des métriques

Les métriques présentent une mesure, en millisecondes, des temps de chargement de l'application. Un rapport est ensuite généré, qui permet d'analyser précisément les éléments dont le chargement pèse le plus lourd sur l'utilisation générale.

![Métrique camembert](https://github.com/ThsBzs/P8OC/blob/master/Audit/img_audit/camembertMetric.PNG )

On le voit, le chargement global est très rapide. Idle correspond au temps nécessaire avant que la page ne soit totalement utilisable par le visiteur, c'est ici la partie la plus longue en raison des quelques éléments d'affichage pris en compte lors du rendu de la page par le script `View.js`. Pour le reste, comme évoqué précédemment, l'absence d'appel à des services tiers permet d'éviter de trop nombreux chargements ainsi qu'une attente de réponse desdits services potentiellement source d'erreur. 

Voici le rendu détaillé des métriques (une version agrandie est jointe au présent repo) : 

![Métrique global](https://github.com/ThsBzs/P8OC/blob/master/Audit/img_audit/globalMetric.PNG )

### Pistes d'amélioration techniques 

Après analyse de l'audit Lighthouse, certains éléments techniques permettraient de gagner encore quelques millisecondes de chargement, afin d'améliorer l'expérience utilisateur :
 - les images actuelles sont livrées au format `.SVG`. Utiliser un format plus adapté au web (WebP, JPEG XR ou JPEG 2000) serait plus judicieux. On peut par ailleurs envisager, si d'autres images sont ajoutées, l'utilisation de spritesheets. 
 - les scripts sont chargés dans leur version de travail. La minification permettrait de les alléger, ce qui constituerait un autre gain de temps. 
 - concernant le code lui-même, si l'architecture MVC et la POO sont parfaitement adaptées au projet, l'utilisation d'ES5 rend la lisibilité parfois compliquée, avec la multiplication des `Object.prototype.method()`.Basculer sur ES6 serait certes long mais permettrait une maintenance simplifiée et une clarté accrue du code.
 - les couleurs seraient à retravailler pour améliorer l'UX (expérience utilisateur) des personnes atteintes de troubles de la vue. 




 