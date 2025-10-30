# Ordre du jour

https://oncostat.github.io/grstat/reference/index.html

### Prochaine réunion

* Présentation de grstat
* Présentation des AE
  * [`ae_table_grade()`](https://oncostat.github.io/grstat/reference/ae_table_grade.html) et soc
  * Graphiques : butterfly, barplots
* Présentation du BOR
  * `calc_best_response()`
  * `ORR_table()` (à renommer ? `BOR_table()` ?
  * Graphique : `waterfall_plot()`
* Checks RECIST
* Nouveau projet : [`gr_new_project()`](https://oncostat.github.io/grstat/reference/gr_new_project.html)
* Rapport standard : [`gr_officer_template()`](https://oncostat.github.io/grstat/reference/gr_officer_template.html)

### Réunion future

* [`boin_plot()`](https://oncostat.github.io/grstat/reference/boin_plot.html)
* `swimmerplot_recist()`
* [`survfit_stack()`](https://oncostat.github.io/grstat/reference/survfit_stack.html)`

# Points de décision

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

## Calcul de la confirmed best response 

For CR & PR confirmation of response had to be demonstrated with an assessment 4 weeks or later from the initial response. 
As stated in the protocol: «For equivocal findings of progression (e.g., very small and uncertain new lesions; cystic changes or necrosis in existing lesions), treatment may continue until the next scheduled assessment». 
Therefore, some patients had a response after a progressive disease response, in that case best response was examined before and after PD. 
Scans conducted after initiating new anti-cancer therapy were not included in the ORR analyses.

## AE GRADE table

je pense qu il serait important de ne pas compter les AE avant enrolment c a dire AESGO!=1, voir date < date_enroll, ou meme first date of administration . qu en pensez vous??