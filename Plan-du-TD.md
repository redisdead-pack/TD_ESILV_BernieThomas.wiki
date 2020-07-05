# Intro :
* Choix d'un dataset : tirage au sort ou au choix des élèves
* Architecture d'un modèle de probabilité de défaut : différence entre la différenciation et la quantification
 

# Analyse descriptive des datasets:
* Etude univariée de quelques variables (2/3 variables)
* Analyse de corrélation : construction d'une heatmap
 

# Feature selection :
* Quelles sont les variables les plus discriminantes ?
* Pourquoi veut on avoir un minimum de corrélation intra modèle ?
* Pratique : comment trouver la meilleure combinaison de variables pour un modèle ?
* Feature engineering : construction d'une ou deux variables supplémentaires
 

# Ajustement du modèle de différenciation :
* Discrétisation : avantage et inconvénients
* Discrétisation d'une variable pour l'exercice
* Ajustement d'un logit
* Proposer un autre modèle : boosting / random forest

# Comparaison de performances :
* Accuracy ratio / ROC et lien entre les deux
* Définition d'un cut-off /classes de risque dans la pratique
* Sur la base d'un cut off : comparaison des matrices de confusion et notion de coût de mauvais classement

# Quantification :
* Créer une série temporelle de taux de défaut, classes de risque prédéfinies
* Calcul de la long run average
* Calcul d'une marge d'estimation
* Introduire une marge de tendance : une classe doit avoir un taux de défaut croissant pour l'exercice. Expliquer le danger de se limiter à moyenne
 

# S'il reste du temps :
* En face de chaque classe : mettre un montant d'encours
* Convexité du RWA en fonction de la PD
* Réflexion sur l'optimisation du RWA et la différence du raisonnement par effectif ou par encours