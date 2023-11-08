- Data : 




- Algo : D'abord, on effectue une sélection de variables pour une réduction de dimension. Pour cela, on se base sur les critères AIC | BIC. On entraîne ensuite notre modèle de régression ordinale sur ces nouvelles variables et on enregistre les paramètres du modèle dans un format pickle pour une utilisation ultérieure.
Selon les erreurs obtenues, on adopte finalement le modèle de base (prenant toutes les variables) qui sera principalement utilisé par les producteurs.

https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression
https://en.wikipedia.org/wiki/Ordinal_regression
https://www.statsmodels.org/dev/examples/notebooks/generated/ordinal_regression.html#Logit-ordinal-regression
https://www.statsmodels.org/stable/generated/statsmodels.miscmodels.ordinal_model.OrderedModel.html

- Interfaces :

* V1_formulaire -> Mise en place d'un formulaire avec 3 entrées + nom du produit 
* V2_formulaire -> Formulaire d'entrée avec les variables sélectionnées / Lien VBA - Python / Création du dashboard pour la partie résultat 
* V3_formulaire -> Fusion des 3 étapes de la V2, lien créer entre l'entrée, l'envoie sur python et le retours sur VBA de notre réponse, puis de la sortie sur le dashboard, avec création d'un historique. 
* V4_formulaire -> Catégorie consommateur & producteur créé 
* V5_formulaire -> Ajout sécurité et finition 
