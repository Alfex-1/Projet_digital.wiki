- Data : 




- Algo : D'abord, on effectue une sélection de variables pour une réduction de dimension. Pour cela, on se base sur les critères AIC | BIC. On entraîne ensuite notre modèle de régression ordinale sur ces nouvelles variables et on enregistre les paramètres du modèle dans un format pickle pour une utilisation ultérieure.
Selon les erreurs obtenues, on adopte finalement le modèle de base (prenant toutes les variables) qui sera principalement utilisé par les producteurs.

https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression
https://en.wikipedia.org/wiki/Ordinal_regression
https://www.statsmodels.org/dev/examples/notebooks/generated/ordinal_regression.html#Logit-ordinal-regression
https://www.statsmodels.org/stable/generated/statsmodels.miscmodels.ordinal_model.OrderedModel.html


## Régression Logistique Ordinale et Probit Ordonnée

La régression logistique ordinale ou probit ordonnée vise à modéliser une variable avec J valeurs alternatives ordonnées en fonction de variables explicatives. Dans ce cadre, l'ordre des valeurs revêt une importance cruciale, mais les écarts entre ces valeurs ne sont pas pris en compte. La différence fondamentale entre le modèle logit et le modèle probit réside dans les fonctions symétriques et sigmoïdes utilisées pour lier les probabilités *p* aux variables explicatives. Le modèle logit utilise la fonction logistique, tandis que le modèle probit repose sur la fonction de répartition de la loi normale standard.

### Résolution et Algorithmes Itératifs

La résolution de la régression logistique ou probit nécessite des algorithmes itératifs tels que Newton-Raphson, le gradient conjugué ou la méthode de Basin-hopping, étant donné l'absence de solution analytique.

### Comparaison des Modèles Logit et Probit

Une comparaison entre les modèles logit et probit met en évidence deux limitations de l'approche probit par rapport au modèle logit : une base théorique complexe et une hypothèse de normalité souvent trop contraignante dans les applications économétriques.

### Maximisation de la Log-Vraisemblance

Lors de la maximisation de la log-vraisemblance, les algorithmes itératifs convergent vers l'estimateur du maximum de vraisemblance, éliminant le risque de convergence vers un maximum local. Cependant, des problèmes peuvent survenir lorsque les modalités de *Y* sont parfaitement séparées selon les valeurs de *X*. Si les données sont complètement ou quasi-complètement séparées, l'estimateur du maximum de vraisemblance n'existe pas. Dans la plupart des cas concrets, les données ne sont généralement pas séparées, justifiant l'utilisation d'algorithmes itératifs pour converger vers l'estimateur du maximum de vraisemblance.

### Implémentation des Modèles

Nous avons implémenté un modèle logit ordonné en utilisant l'algorithme itératif de Basin-hopping, étant le seul à converger vers les vraies valeurs des paramètres, bien que son coût en temps de calcul soit significatif. Pour surmonter cette contrainte, nous avons exploré une alternative pour la sélection de variables. Nous avons opté pour un modèle probit obtenu avec l'algorithme itératif de Broyden-Fletcher-Goldfarb-Shanno, présentant des paramètres similaires à notre modèle de base. Bien que ce modèle n'ait pas convergé, il a fourni des indicateurs AIC et BIC du modèle. Nous avons ensuite procédé à une sélection de variables par recherche backward pour minimiser les critères AIC et BIC. Enfin, pour les deux modèles obtenus selon chaque critère, nous avons évalué l'erreur théorique de classification par validation croisée k-fold avec k=5.


- Interfaces :

* V1_formulaire -> Mise en place d'un formulaire avec 4 entrées composés de textBox et de label permettant d'entrer le nom du produit et 3 valeurs au choix, avec bouton de validation et fermeture du formulaire. 

* V2_formulaire -> Formulaire d'entrée avec les variables sélectionnées / Lien VBA - Python / Création du dashboard pour la partie résultat.
On reprend ici le principe de TextBox et label qu'on renomme selon le nom des variables, par exemple la variable énergie aura le label : label_energie et la textBox suivante : TextBox_energie. L'intérêt est de comprendre l'utilisation de ces variables dans le code VBA. Ensuite lors du traitement, on range les valeurs des textBox à la fois dans un historique et en même dans des variables types numériques qui seront envoyés sur Python. Après sur python, on recevra donc une réponse, objectif prévu pour la V3. 

* V3_formulaire -> Fusion des 3 étapes de la V2, lien créer entre l'entrée, l'envoie sur python et le retours sur VBA de notre réponse, puis de la sortie sur le dashboard, avec création d'un historique. 
L'idée reste basé sur le principe de la V2 pour les variables en VBA, nous avons commencé à rajouter une sécurité pour vérifier la valeur d'une entrée. En effet, Python n'accepte que le format "0.0" et non "0,0" sinon ça ne marche pas. Donc, pour l'instant, seul la variable énergie est vérifié donc si on rentre une valeur incorrecte, alors un MesssageBox nous alerte et nous devons resaisir une nouvelle valeur sous le bon format. Cette idée sera appliqué sur l'ensemble des variables quand nous serons au sprint 5. 
La structure du code VBA a été revu pour présenter chaque étape du formulaire, une première partie sur la mise en place du calcul du nutri-score avec le lien python (envoie & réponse), et une seconde partie sur les mises en forme du circulaire (sécurité concernant la nature de la valeur entrée par exempele). 

* V4_formulaire -> Création des deux catégories, Producteur et Consommateur, qui seront chacune reliées à leur algorithme de prédiction, car ce n’est pas le même nombre de variables qui est demandé. De ce fait, nous avons créé deux options de boutons qui nous permettent de griser les variables inutiles dans le cas du consommateur (ici « insérer nb VA »). Nous en avons profité pour créer une ComboBox qui sera notre onglet historique. Lors de la sélection du choix entre nos deux options, cela récupérera l’historique associé à l’option, donc le nom du produit, ainsi que pour remplir les variables du formulaire à partir des variables de l’historique du produit en question. L’intérêt de l’historique permettra d’éviter les doublons. Nous avons ajouté une sécurité concernant le remplissage des variables du formulaire. En effet, le bouton « calculer Nutri-Score » ne sera actif que lorsque toutes les variables seront entrées dans le formulaire. Pour terminer cette étape, nous avons codé le formulaire de sorte qu’il puisse s’adapter à tout type d’écran numérique. 

* V5_formulaire -> Nous avons revu la mise en forme des dashboards finaux et de la page d'accueil, notamment en établissant un lien entre les dashboards et les historiques. Ainsi, nous pouvons réafficher les résultats dans nos dashboards à partir de l'historique sans avoir besoin de relancer notre formulaire. Nous avons principalement enrichi notre feuille Excel "Traitement", qui récupère toutes les informations nécessaires au bon déroulement des dashboards.
Dans la partie VBA, nous avons traduit l'ensemble de nos commentaires français en anglais. Nous avons également ajouté quelques sécurités, telles que l'empêchement de l'utilisateur de saisir des valeurs sans avoir coché la case consommateur ou producteur. La vérification des valeurs des entrées, par exemple, supprimer automatiquement un caractère ou nombre négatif, car nous attendons des valeurs numériques positive au format "0,0". Ainsi, si le format suivant "0,0" est saisi, notre code le met à jour avec le format "0.0", le seul format numérique accepté en langage Python. Cela nous a permis d'éviter d'afficher des messages box à chaque case, car nous trouvons ce principe très barbant pour l'utilisateur. Avec notre code, les entrées et corrections sont plus fluides. De plus, nous avons traité les cas des doublons, en effet, si un nom de produit existe déjà, alors l'utilisateur à le choix entre le "modifier" ou avoir une "nouvelle version" du produit, ce qui permettra d'éviter le cas de "doublon" dans nos historiques. Nous avons aussi revu le format en "0.000000" pour éviter que nos valeurs soient arrondies lorsqu'on les récupères depuis l'historique (exemple : empêcher que 0,005 s'arrondisse à 0,0 ce qui nous amène ici avec notre sécurité à avoir 0,005000 qui ne changera rien au traitement en python avec des zéros rajoutés).


## Présentation du process de la liaison VBA-PYTHON
Nous souhaitons intégrer VBA (Visual Basic for Applications) et Python pour automatiser la prédiction du Nutriscore à partir de données saisies par les utilisateurs dans un formulaire Excel. L'objectif est de fournir une solution permettant d'évaluer et d'afficher le Nutriscore en temps réel en se basant sur un modèle de prédiction Python.

### Fonctionnement 
La relation python vba s'effectue selon le processus suivant :

1. Les utilisateurs saisissent des données dans un formulaire Excel.
2. Les données saisies sont stockées dans des variables VBA pour une manipulation ultérieure.
3. Ces variables VBA sont utilisées pour créer une structure de données JSON (format {"clé": valeur}).
4. Une API Python a été développée pour réaliser la prédiction du Nutriscore. Cette API est hébergée à l'adresse http://kpcarlos.pythonanywhere.com/test/.
* Le script de l'API décharge les deux modèles python contenus dans le pickle
* Puis récupère les données issus de la requête recue
* Effectue la prédiction des probabilité d'appartenance à chaque groupe
* Enfin ces probabiltés sont stocké dans des variables et mis au format json pour être retourné à Excel par l'api
5. Les données au format JSON sont envoyées à cette API Python pour effectuer la prédiction.
6. L'API Python renvoie une réponse au format JSON contenant les probabilité d'appartenance à chaque groupe de Nutriscore.
7. Une fonction appelée "jsonconverter" est utilisée pour interpréter le format JSON retourné et extraire la valeur du Nutriscore prédit.

L'API  est structurée de manière à être réutilisable pour d'autres projets . Pour garantir son bon fonctionnement, chaque requête doit respecter une structure spécifique, avec tous les arguments correctement renseignés. Dans cette structure, l'argument clé est "C", qui permet de définir le type de modèle à utiliser. Plus précisément, une valeur de "C" égale à 10 indique que le modèle consommateur doit être appliqué. En revanche, toute autre valeur de "C" signifie que le modèle producteur sera utilisé.

### Configuration Requise
- Microsoft Excel
- Reference VBA project Microsoft scripting Runtime
