# Introducción a los gemelos digitales

*David Ortiz-Puerta, Ph.D.* — Escuela de Ingeniería Civil Biomédica, Universidad de Valparaíso

Material de una clase introductoria sobre gemelos digitales: qué son, en qué se diferencian de una simulación o de un sistema de monitoreo y qué herramientas se necesitan para construirlos.

Un gemelo digital es una representación computacional de un sistema físico específico, que se actualiza con los datos de ese sistema, cuantifica su incertidumbre, predice cómo evolucionará y apoya decisiones sobre él. La clase presenta los cuatro elementos que lo componen (modelo, datos, asimilación y decisión), revisa los fundamentos de cuantificación de incertidumbre, asimilación de datos y decisión bajo incertidumbre, y discute ejemplos en ingeniería y medicina. Termina con una práctica en Python.

## Contenidos

- De la simulación al gemelo: modelo en espacio de estados con errores de modelo y de medición.
- Los cuatro ingredientes y el ciclo del gemelo digital.
- Modelo, sombra y gemelo: ejercicio de clasificación con casos de ingeniería y medicina.
- Cuantificación de incertidumbre: incertidumbre aleatoria y epistémica, propagación y calibración bayesiana.
- Asimilación de datos: estado aumentado con los parámetros, filtro de Kalman, predicción y corrección.
- Decisión bajo incertidumbre: recompensa esperada estimada por Monte Carlo.
- Ejemplos: gemelos en aeroespacial, obras civiles, energía, clima y medicina, y el corazón virtual para planificar ablaciones (OPTIMA).
- Práctica: gemelo digital de un oscilador masa-resorte-amortiguador cuya rigidez se degrada con el uso. El gemelo estima $\ln k$ con un filtro de Kalman extendido, predice si la rigidez bajará del umbral crítico y decide cuándo hacer mantención.

## Material

<center>

| Actividad | Link |
| ------------- | --------- |
| Presentación: introducción a los gemelos digitales | [Link](https://github.com/dortiz5/gemelos-digitales-intro/blob/main/Gemelos_digitales_intro.pdf) |
| Práctica: gemelo digital de un oscilador que se degrada | [![Práctica](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dortiz5/gemelos-digitales-intro/blob/main/Gemelo_oscilador.ipynb) |

</center>

En el notebook no hay que programar. Se cambian parámetros (ruido de medición, variabilidad permitida a los parámetros, costo de falla) y se analiza cómo cambian la estimación y la decisión. Para guardar tus cambios en Colab, usa `Archivo → Guardar una copia en Drive`.

La animación de la diapositiva 2 solo se reproduce en Adobe Acrobat Reader. En el navegador o en GitHub se ve como imagen fija.

## Referencias

1. Boyle, P. M. *et al.* Computationally guided personalized targeted ablation of persistent atrial fibrillation. *Nature Biomedical Engineering* 3(11):870–879, 2019. [doi:10.1038/s41551-019-0437-9](https://doi.org/10.1038/s41551-019-0437-9)
2. Evensen, G. *Data Assimilation: The Ensemble Kalman Filter*. 2.ª ed. Springer, 2009. [doi:10.1007/978-3-642-03711-5](https://doi.org/10.1007/978-3-642-03711-5)
3. Grieves, M. y Vickers, J. Digital Twin: Mitigating unpredictable, undesirable emergent behavior in complex systems. En *Transdisciplinary Perspectives on Complex Systems*, Springer, 85–113, 2017. [doi:10.1007/978-3-319-38756-7_4](https://doi.org/10.1007/978-3-319-38756-7_4)
4. Kapteyn, M. G., Pretorius, J. V. R. y Willcox, K. E. A probabilistic graphical model foundation for enabling predictive digital twins at scale. *Nature Computational Science* 1:337–347, 2021. [doi:10.1038/s43588-021-00069-0](https://doi.org/10.1038/s43588-021-00069-0)
5. Kritzinger, W. *et al.* Digital Twin in manufacturing: A categorical literature review and classification. *IFAC-PapersOnLine* 51(11):1016–1022, 2018. [doi:10.1016/j.ifacol.2018.08.474](https://doi.org/10.1016/j.ifacol.2018.08.474)
6. National Academies of Sciences, Engineering, and Medicine. *Foundational Research Gaps and Future Directions for Digital Twins*. National Academies Press, 2024. [doi:10.17226/26894](https://doi.org/10.17226/26894)
7. Niederer, S. A. *et al.* Scaling digital twins from the artisanal to the industrial. *Nature Computational Science* 1:313–320, 2021. [doi:10.1038/s43588-021-00072-5](https://doi.org/10.1038/s43588-021-00072-5)
8. Peherstorfer, B., Willcox, K. y Gunzburger, M. Survey of multifidelity methods in uncertainty propagation, inference, and optimization. *SIAM Review* 60(3):550–591, 2018. [doi:10.1137/16M1082469](https://doi.org/10.1137/16M1082469)
9. Smith, R. C. *Uncertainty Quantification: Theory, Implementation, and Applications*. SIAM, 2014. [doi:10.1137/1.9781611973228](https://doi.org/10.1137/1.9781611973228)
10. Tuegel, E. J. *et al.* Reengineering aircraft structural life prediction using a digital twin. *International Journal of Aerospace Engineering* 2011:154798, 2011. [doi:10.1155/2011/154798](https://doi.org/10.1155/2011/154798)
11. Wright, L. y Davidson, S. How to tell the difference between a model and a digital twin. *Advanced Modeling and Simulation in Engineering Sciences* 7:13, 2020. [doi:10.1186/s40323-020-00147-4](https://doi.org/10.1186/s40323-020-00147-4)
