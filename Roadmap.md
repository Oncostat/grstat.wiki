# Flow chart

```mermaid
graph LR

%% Nouvelles features
subgraph "Nouvelles features"
  issue57["<a href='https://github.com/Oncostat/grstat/issues/57'>#57 Génération de listes de <br>randomisation par bloc</a>"]
  issue47["<a href='https://github.com/Oncostat/grstat/issues/47'>#47 Améliorer la <br>description des AE</a>"]
  issue64["<a href='https://github.com/Oncostat/grstat/issues/64'>#64 Génération de <br>templates officer</a>"]
  issue45["<a href='https://github.com/Oncostat/grstat/issues/45'>#45 Implémenter des <br>Forest Plots</a>"]
  issue39["<a href='https://github.com/Oncostat/grstat/issues/39'>#39 Fonction swimerplot <br>RECIST</a>"]
  issue28["<a href='https://github.com/Oncostat/grstat/issues/28'>#28 Standardisation des <br>sorties de modeles</a>"]
  issue25["<a href='https://github.com/Oncostat/grstat/issues/25'>#25 Data-checking <br>fiche RECIST</a>"]
end

%% Améliorations
subgraph "Améliorations de features"
  issue53["<a href='https://github.com/Oncostat/grstat/issues/53'>#53 Alternative pour <br>ae_table_soc()</a>"]
  issue12["<a href='https://github.com/Oncostat/grstat/issues/12'>#12 Ajouter une colonne <br>'différence' à ae_table_grade()</a>"]
  issue20["<a href='https://github.com/Oncostat/grstat/issues/20'>#20 Améliorer les <br>butterfly plots</a>"]
end

%% Data
subgraph "Data"
  issue48["<a href='https://github.com/Oncostat/grstat/issues/48'>#48 grstat_example() <br>RECIST</a>"]
  issue61["<a href='https://github.com/Oncostat/grstat/issues/61'>#61 grstat_example() <br>FU</a>"]
end

%% Documentation
subgraph "Documentation"
  issue60["<a href='https://github.com/Oncostat/grstat/issues/60'>#60 Création d'un manuel <br>pour l'utilisation de R <br>en Recherche Clinique</a>"]
  issue58["<a href='https://github.com/Oncostat/grstat/issues/58'>#58 Vignette : Calcul des <br>ORR </a>"]
  issue65["<a href='https://github.com/Oncostat/grstat/issues/65'>#65 Vignette : Calcul des <br>DOR, PFS and OS </a>"]
  issue40["<a href='https://github.com/Oncostat/grstat/issues/40'>#40 Vignette : description <br>des AE</a>"]
  issue49["<a href='https://github.com/Oncostat/grstat/issues/49'>#49 Faire un logo</a>"]
end

%% Validation
subgraph "Validation"
  issue46["<a href='https://github.com/Oncostat/grstat/issues/46'>#46 Validation AE: SAS vs R <br>sur simulations</a>"]
  issue9["<a href='https://github.com/Oncostat/grstat/issues/9' >#9 Test: compatibilité <br>macros SAS</a>"]
  issue19["<a href='https://github.com/Oncostat/grstat/issues/19'>#19 Valider les <br>Waterfall plots</a>"]
end


%% Issues dépendantes des tables RECIST
issue48 --> issue39
issue48 --> issue45
issue48 --> issue58
issue48 --> issue65
issue48 --> issue19

%% Issues dépendantes des tables FU
issue61 --> issue65
issue61 --> issue39
issue61 --> issue65


```


# Liste des issues

## Nouvelles features
- [#57 Génération de listes de randomisation par bloc](https://github.com/Oncostat/grstat/issues/57)
- [#47 Améliorer la description des AE](https://github.com/Oncostat/grstat/issues/47)
- [#64 Génération de templates officer](https://github.com/Oncostat/grstat/issues/64)
- [#53 Alternative pour ae_table_soc()](https://github.com/Oncostat/grstat/issues/53)
- [#45 Implémenter des Forest Plots](https://github.com/Oncostat/grstat/issues/45)
- [#39 Fonction swimerplot RECIST](https://github.com/Oncostat/grstat/issues/39)
- [#28 Standardisation des sorties de modeles](https://github.com/Oncostat/grstat/issues/28)
- [#25 Data-checking fiche RECIST](https://github.com/Oncostat/grstat/issues/25)

## Améliorations de features existantes
- [#53 Alternative pour `ae_table_soc()`](https://github.com/Oncostat/grstat/issues/53)
- [#12 Ajouter une colonne "différence" à ae_table_grade()](https://github.com/Oncostat/grstat/issues/12)
- [#20 Améliorer les butterfly plots](https://github.com/Oncostat/grstat/issues/20)

## Data
- [#48 Ajouter table RECIST dans `grstat_example()`](https://github.com/Oncostat/grstat/issues/48)
- [#61 Ajouter table FU dans `grstat_example()`](https://github.com/Oncostat/grstat/issues/61)

## Documentation
- [#60 Création d'un manuel pour l'utilisation de R en Recherche Clinique](https://github.com/Oncostat/grstat/issues/60)
- [#58 Calcul des ORR & DOR](https://github.com/Oncostat/grstat/issues/58)
- [#49 Faire un logo](https://github.com/Oncostat/grstat/issues/49)
- [#40 Faire une vignette AE](https://github.com/Oncostat/grstat/issues/40)

## Validation
- [#46 Faire un programme SAS indépendant d'appel de macro AE](https://github.com/Oncostat/grstat/issues/46)
- [#9 Test: compatibilité macros SAS](https://github.com/Oncostat/grstat/issues/9)
- [#19 Valider les Waterfall plots](https://github.com/Oncostat/grstat/issues/19)










