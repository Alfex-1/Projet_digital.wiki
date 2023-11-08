- Data : 




- Algo : D'abord, on effectue une sélection de variables pour une réduction de dimension. Pour cela, on se base sur les critères AIC | BIC. On entraîne ensuite notre modèle de régression ordinale sur ces nouvelles variables et on enregistre les paramètres du modèle dans un format pickle pour une utilisation ultérieure.
Selon les erreurs obtenues, on adopte finalement le modèle de base (prenant toutes les variables) qui sera principalement utilisé par les producteurs.

https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression
https://en.wikipedia.org/wiki/Ordinal_regression
https://www.statsmodels.org/dev/examples/notebooks/generated/ordinal_regression.html#Logit-ordinal-regression
https://www.statsmodels.org/stable/generated/statsmodels.miscmodels.ordinal_model.OrderedModel.html

- Interfaces :

* V1_formulaire -> Mise en place d'un formulaire avec 4 entrées composés de textBox et de label permettant d'entrer le nom du produit et 3 valeurs au choix, avec bouton de validation et fermeture du formulaire. 

* V2_formulaire -> Formulaire d'entrée avec les variables sélectionnées / Lien VBA - Python / Création du dashboard pour la partie résultat.
On reprend ici le principe de TextBox et label qu'on renomme selon le nom des variables, par exemple la variable énergie aura le label : label_energie et la textBox suivante : TextBox_energie. L'intérêt est de comprendre l'utilisation de ces variables dans le code VBA. Ensuite lors du traitement, on range les valeurs des textBox à la fois dans un historique et en même dans des variables types numériques qui seront envoyés sur Python. Après sur python, on recevra donc une réponse, objectif prévu pour la V3. 

* V3_formulaire -> Fusion des 3 étapes de la V2, lien créer entre l'entrée, l'envoie sur python et le retours sur VBA de notre réponse, puis de la sortie sur le dashboard, avec création d'un historique. 
L'idée reste basé sur le principe de la V2 pour les variables en VBA, nous avons commencé à rajouter une sécurité pour vérifier la valeur d'une entrée. En effet, Python n'accepte que le format "0.0" et non "0,0" sinon ça ne marche pas. Donc, pour l'instant, seul la variable énergie est vérifié donc si on rentre une valeur incorrecte, alors un MesssageBox nous alerte et nous devons resaisir une nouvelle valeur sous le bon format. Cette idée sera appliqué sur l'ensemble des variables quand nous serons au sprint 5. 
La structure du code VBA a été revu pour présenter chaque étape du formulaire, une première partie sur la mise en place du calcul du nutri-score avec le lien python (envoie & réponse), et une seconde partie sur les mises en forme du circulaire (sécurité concernant la nature de la valeur entrée par exempele). 

* V4_formulaire -> Catégorie consommateur & producteur créé 
* V5_formulaire -> Ajout sécurité et finition 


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
* Effectue la prédiction
* Recode le label correspondant à la valeur prédicte
* Enfin le label est retourné par l'api
5. Les données au format JSON sont envoyées à cette API Python pour effectuer la prédiction.
6. L'API Python renvoie une réponse au format JSON contenant la valeur prédite du Nutriscore.
7. Une fonction appelée "jsonconverter" est utilisée pour interpréter le format JSON retourné et extraire la valeur du Nutriscore prédit.

### Configuration Requise
- Microsoft Excel
- Reference VBA project Microsoft scripting Runtime
