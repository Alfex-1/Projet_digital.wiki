### Sprint 2

Afin d’informer au mieux les consommateurs qui utiliseront notre application, il est essentiel de réaliser un Dashboard final. C’est une étape importante puisque ce Dashboard est ce qui permet de rendre visible nos résultats auprès des clients. Nous avons alors débuter la réflexion sur les informations que nous voulions voir apparaître après calcul du nutri-score. La chose la plus évidente était de faire apparaître de manière simple et précise le résultat de notre algorithme de prévision. Pour cela, nous avons décidé de réaliser un graphique de type « jauge ». Cette représentation est adaptée puisqu’elle permet une visualisation instantanée du résultat et est facile de compréhension.  

Pour créer ce graphique dans Excel, nous avons fusionné deux types de graphiques. Tout d'abord, nous avons utilisé un graphique de type "Anneau" pour représenter les différentes catégories. Chaque couleur de l'anneau est associée à une lettre, par exemple, le vert foncé correspond à la lettre A, et le rouge à la lettre E. Ensuite, pour réaliser le curseur, nous avons créé un graphique circulaire qui affiche seulement une petite portion du cercle. En fonction de la lettre obtenue, nous avons ajusté les valeurs du graphique circulaire pour déplacer la partie visible du cercle vers la couleur associée au résultat.

![Capture d’écran 2023-10-26 à 10 30 40](https://github.com/Alfex-1/Projet_digital/assets/147915783/32c3e7bd-8a47-451f-be99-4a33131276c9)

### Sprint 3

Pour ce sprint, nous avons voulu réaliser un premier prototype de ce à quoi ressemblera le tableau de bord final.


![Capture d’écran 2023-11-08 à 19 17 13](https://github.com/Alfex-1/Projet_digital/assets/147915783/59d913c3-0d0d-4d51-abf6-c01b5ff13794)
 

Éléments composant le dashboard :
* **Nutri-score :** Graphique ‘jauge’ réalisé pour le sprint 2. Le résultat est accompagné d’un commentaire encourageant le consommateur à continuer si on a un bon nutri-score. Si au contraire on obtient un mauvais score, le commentaire invitera le consommateur à consommer avec modération.
* **Classes :** Graphique circulaire affichant les pourcentages d’appartenance aux classes ‘A,B,C,D,E’. Un tel graphique a pour but de mettre en avant si le résultat obtenue est nette ou non. Dans l’exemple ci-dessus, il y a 80% de chance que le résultat soit A. Nous sommes donc quasiment persuadé du résultat que nous avançons. En revanche, il se peut que nous ayons des résultats serrés comme 53% pour A contre 47% pour B. Le résultat affiché sera A mais le client sera informé qu’il existe des chances que nous nous trompons et que ce produit peut être B. 
* **Classement :** Top 3 des nutriments expliquant le plus le nutri-score. Ce classement permet de savoir quels nutriments influencent le plus le résultat. Ainsi, le consommateur sait ce qu’il doit limiter ou non pour améliorer son score. Le classement affiché dans l’exemple n’est pas réelle, nous n’avons pas encore cherché ce résultat.
* **Sucre/Sel :** Donne l’équivalent du taux de sucre et de sel en une unité visuelle. Dans cette exemple nous avons sucre et sel car ce sont les deux premiers de notre classement précédent. Nous verrons à changer les nutriments mis en avant selon notre classement réelle.

