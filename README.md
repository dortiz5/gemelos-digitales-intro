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
