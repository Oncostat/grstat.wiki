# Liste des décisions de service

Ce wiki est une liste des décisions qu'il faudra présenter au service.
N'importe qui dans l'équipe peut modifier ce post.

## Calcul de la "best response" : gestion des égalités

Dans la fonction `calc_best_response()`
L'algorithme de calcul consiste à trouver la meilleure réponse (CR > PR > SD > PD) pour chaque patient, au cours du suivi.

En cas d'égalité entre 2 visites d'un même patient on peut : 
- prendre la 1ère visite (tri par `date`)
- prendre la visite avec la plus petite taille de lésions (tri par `sum`)

Dans quel ordre faut-il trier ?
- A: par `sum` puis par `date`
- B: par `date` directement
- C: A pour les Waterfall, B pour les tables ORR


## Calcul de la somme des lésions à la "best response"

Dans un waterfall plot, qu'est-ce qu'il faut mettre exactement en axe Y ?

--> Dans la fonction `calc_best_response()`, plutôt `cummin` ou `min` ?