## Audit de performances

Afin de mesurer les performances de notre application (temps de chargement des scripts, temps d'attente avant de pouvoir interagir avec la page...), nous utilisons le service Lighthouse de Google. Celui-ci renvoie un rapport incluant les temps de chargement des scripts, des images, le niveau d'accessibilité, la qualité du référencement, les bonnes pratiques respectées ou non, ainsi qu'une note générale concernant la possibilité de maintenir facilement l'application à jour sur la durée.

### Résultats généraux
 P8OC/

![Lighthouse](https://github.com/ThsBzs/P8OC/blob/master/Audit/img_audit/img_todoApp/generalDoc.PNG )

On constate d'emblée que notre application est très bien notée au niveau de la performance, beaucoup moins pour l'accessibilité. Ceci est dû aux couleurs utilisées, qui sont très peu contrastées, rendant la lecture compliquée pour les personnes souffrant de problèmes de vue. Par ailleurs, les éléments `<input>` ne disposent pas de placeholders, les ajouter permettrait aux logiciels de type screenreader de parcourir plus efficacement la page.

Concernant la performance générale, les faibles temps de chargement des scripts ainsi que l'absence d'appels à des services tiers permet de conserver une vitesse de rendu très élevée.

Pour la partie bonnes pratiques, le principal problème est lié à l'utilisation de requêtes HTTP non sécurisées. Cela rend notre application vulnérable au piratage durant l'utilisation.



 