## Fonctions validées

- [`ae_table_grade()`](https://oncostat.github.io/grstat/reference/ae_table_grade.html)
    - First version (Dan, init)
- [`ae_table_soc()`](https://oncostat.github.io/grstat/reference/ae_table_soc.html)
    - First version (Dan, init)
    - Amélioration: Grouper les grades (Ikram, https://github.com/Oncostat/grstat/pull/73)
- [`as_flextable(*<ae_table_soc>*)`](https://oncostat.github.io/grstat/reference/ae_table_soc.html)
    - First version (Dan, init)
- [`ae_plot_grade()`](https://oncostat.github.io/grstat/reference/ae_plot_grade.html)
    - First version (Dan, init)
- [`butterfly_plot()`](https://oncostat.github.io/grstat/reference/butterfly_plot.html)
    - First version (Dan, init)

## Fonctions non-validables

- [`gr_new_project()`](https://oncostat.github.io/grstat/reference/gr_new_project.html)
    - First version (Dan, **2024/11** https://github.com/Oncostat/grstat/pull/30 )
- [`grstat_example()`](https://oncostat.github.io/grstat/reference/grstat_example.html)
    - First version (Dan, init) : tables `enrolres` et `ae`
    - Amélioration (Dan, **2025/03**) : amélioration de `ae` (https://github.com/Oncostat/grstat/pull/50 & https://github.com/Oncostat/grstat/pull/54)
    - Amélioration (Alexis, **2025/04**) : ajout de `recist` (https://github.com/Oncostat/grstat/pull/62)

## Fonctions non-validées, exportées

- [`ae_plot_grade_sum()`](https://oncostat.github.io/grstat/reference/ae_plot_grade_sum.html)
    - First version (Dan, init)
- [`waterfall_plot()`](https://oncostat.github.io/grstat/reference/waterfall_plot.html)
    - First version (Dan, init)
    - Séparation de `calc_best_response()` (https://github.com/Oncostat/grstat/pull/71)


## Fonctions en developpement

- Standardisation modèles de Cox
    - First version (Aldéric, https://github.com/Oncostat/grstat/pull/44)
- Liste de randomisation (https://github.com/Oncostat/grstat/pull/70)
    - First version (Dan): implémentation, quelques tests
    - Improvements (Antho): TODO (imaginer d’autres tests plus concrets)
- Templates `officer` de rapport GR
    - First version (Dan,  https://github.com/Oncostat/grstat/pull/72)
- Checks RECIST standardisés
    - First version (Dan, https://github.com/Oncostat/grstat/pull/63 )

## Vignettes de package

- Adverse Events - Macros SAS (Dan, **2025/01**, [commit](https://github.com/Oncostat/grstat/commit/9e716bd2554035846349b545eac88782c9295b6f))
- Adverse Events (Livia, https://github.com/Oncostat/grstat/pull/59)

## Vignettes de tuto (book)

- Kaplan Meier (Livia, **2025/03**, https://github.com/Oncostat/grstat/pull/41 )
- ORR (Alexis, https://github.com/Oncostat/grstat/pull/67)