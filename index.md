--- 
title: "Modelos de Probabilidad para Estadígrafos"
author: "J.A. Rueda-Restrepo"
date: "2026-05-24"
site: bookdown::bookdown_site
documentclass: book
bibliography: [book.bib, packages.bib]
# url: your book url like https://bookdown.org/yihui/bookdown
# cover-image: path to the social sharing image like images/cover.jpg
description: |
  Solo con unas pocas distribuciones de probabiliadd es posible modelar muchos proceso en las ciencias agrarias.
  A excepción del modelo Hipergeométrico, los modelos se basen en ensayos beroulli independientes.
biblio-style: apalike
csl: chicago-fullnote-bibliography.csl
---



# Distribuciones Derivadas del Muestreo

**Facultad de Ciencias Agrarias – Medellín**  
*Fecha: 24 de mayo de 2026*

El muestreo es un proceso fundamental mediante el cual se selecciona una parte representativa de la población para hacer inferencias que se extienden a la población. 

Las distribuciones derivadas del muestreo son esenciales para hacer inferencias (eficientes y precisas) sobre los parámetros de la población. La comprensión de las condiciones bajo las cuales se ha desarrollado la distribución del estadístico, y los postulados subyacentes, permite realizar análisis robustos y fundamentados.

## Concepto

Las distribuciones derivadas del muestreo representan la distribución de probabilidad de un estadístico calculado a partir de múltiples muestras aleatorias de una población.

### Fundamentales

*   **Teorema del Límite Central (TLC)**
    *   Garantiza convergencia a distribución normal.
    *   Independiente de la distribución original.
    *   Requiere tamaño muestral suficiente.
*   **Principio de Consistencia**
    *   El estimador converge al valor verdadero.
    *   La precisión aumenta con el tamaño muestral.

## Definiciones

### Variable Aleatoria (v.a.)

Una variable aleatoria es una regla de asociación entre un espacio muestral y el conjunto de los números reales. Es un ente matemático que representa una característica de una población y tiene asociados un **Espacio Muestral** y una **Función de Probabilidad**.

Más formalmente, una variable aleatoria es una función que asigna a cada resultado en un **espacio muestral** un valor numérico, permitiendo así el análisis probabilístico. Esta asignación se realiza mediante una **función de probabilidad** (para variables discretas) o una **función de densidad de probabilidad** (para variables continuas), que describe la distribución de probabilidad de los posibles valores de la variable aleatoria.


![](var-aleat.png){width=90%}

> Observe el flujo desde el *Espacio Muestral ($\Omega$)* a la *Variable Aleatoria 

($X: \Omega \to \mathbb{R}$)*, la cual a su vez, define la *Función de Probabilidad ($P(X=x)$).

A las variables aleatorias las denotamos por letra mayúscula ($X$) y a sus realizaciones con letra minúscula ($x$). Este es el sentido de expresiones como $P(X=x)$.

###  Muestra Aleatoria (m.a.)

Una muestra aleatoria es un subconjunto de elementos extraído de una población, en la que cada elemento de la población tiene una probabilidad conocida y positiva de ser seleccionado.

Sea $X_1, X_2, \dots, X_n$ un conjunto de $n$ variables aleatorias independientes e idénticamente distribuidas (i.i.d.), cada una de ellas con distribución $f(x | \theta)$. Al conjunto de variables aleatorias $\{X_1, X_2, \dots, X_n\}$ se denomina una **muestra aleatoria de tamaño $n$**.

### Distribución derivada del Muestreo

Sea $X_1, X_2, \ldots, X_n$ una m.a. de tamaño $n$ tomada de una población con distribución de probabilidad $f(x|\theta)$, donde $\theta$ es un parámetro desconocido.

Sea $T = T(X_1, X_2, \ldots, X_n)$ un estadístico. La distribución de probabilidad de $T$, notada como $g(t|\theta)$, se denomina **distribución derivada del muestreo** o **distribución muestral** del estadístico $T$.

La forma de $g(t|\theta)$ depende de:

1.  La distribución de la población $f(x|\theta)$.

2.  El tamaño de la muestra $n$.

3.  La forma funcional del estadístico $T$.

###  Estadístico o Estadígrafo

Sean $x_1, x_2, \cdots, x_n$ un conjunto de v.a. idéntica e independientemente distribuidas ($x_i \overset{iid}{\sim} f(x; \theta)$), una muestra aleatoria (m.a.) con función de probabilidad $f(x)$.

Un **Estadístico** es una función de $x_1, x_2, \cdots, x_n$ tal que **no contiene ni involucra parámetros desconocidos**.

Al muestrear una población se acostumbra obtener estadígrafos que ayuden a caracterizarla.

Un estadístico es una función de los datos de la muestra que se utiliza para estimar algún parámetro de la población y que no contiene cantidades o parámetros desconocidos. 

**Ejemplos incluyen**:

*   La media muestral ($\bar{x}$)

*   La varianza muestral ($s^2$)

*   La proporción muestral ($\hat{p}$)

Si es posible suponer la realización de un **muestreo continuado**, se obtiene una nueva población compuesta por los estadígrafos calculados.

![](DDerivada-del-muestreo.png){width=90%}

> Para obtener la distribución derivada del muestreo es necesario realizar un número indeterminado de veces el experimento aleatorio. La población original es muestreada generando una m.a., y de cada una se obtiene una estimación. Si este muestreo se repite un "gran número de veces", se obtiene una nueva población.


## Código R para Simulación

Como asistente de IA, sugiero utilizar el siguiente código en R para verificar empíricamente el Teorema del Límite Central y visualizar las distribuciones derivadas descritas anteriormente.

```r
# Simulación del Teorema del Límite Central
set.seed(2026) # Reproducibilidad

# Parámetros de la población (ej. Exponencial para mostrar no-normalidad original)
lambda <- 0.5
pop_size <- 100000
population <- rexp(pop_size, rate = lambda)

# Parámetros del muestreo
n_sample <- 30 # Tamaño de muestra
n_sim <- 5000  # Número de muestras simuladas

# Generar medias muestrales
sample_means <- replicate(n_sim, mean(sample(population, n_sample)))

# Visualización
par(mfrow = c(1, 2))

# 1. Distribución de la Población Original
hist(population, breaks = 50, col = "lightblue", main = "Población Original (Exponencial)", 
     xlab = "Valor", prob = TRUE)
curve(dexp(x, rate = lambda), add = TRUE, col = "red", lwd = 2)

# 2. Distribución Muestral de la Media
hist(sample_means, breaks = 50, col = "lightgreen", main = paste("Distribución de Medias (n=", n_sample, ")"), 
     xlab = "Media Muestral", prob = TRUE)

# Superponer la Normal teórica según TLC
mu_pop <- 1/lambda
sigma_pop <- 1/lambda
se <- sigma_pop / sqrt(n_sample)
curve(dnorm(x, mean = mu_pop, sd = se), add = TRUE, col = "darkblue", lwd = 2)

legend("topright", legend = c("Hist. Simulado", "Normal Teórica (TLC)"), 
       col = c("lightgreen", "darkblue"), lwd = 2, fill = c("lightgreen", NA), border = NA)
```

