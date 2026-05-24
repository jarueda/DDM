# Distribución de la Media

## Esperanza Matemática de la Media Muestral

$$
\begin{aligned}
E(\bar{x}) &= E\left(\frac{1}{n}\sum_{i=1}^n x_i\right) = \frac{1}{n} E\left(\sum_{i=1}^n x_i\right) \\
&= \frac{1}{n} \sum_{i=1}^n E(x_i) = \frac{1}{n} \sum_{i=1}^n \mu = \frac{1}{n} (n \cdot \mu) = \mu
\end{aligned}
$$

Por lo tanto:
$$ E(\bar{x}) = \mu $$

A partir de que $E(\bar{x}) = \mu$, podemos decir que la media aritmética es un estimador **Insesgado** para la media poblacional $\mu$.

## Varianza del Promedio y Error Estándar

**Teorema:** La Varianza de la Media Muestral, $\bar{x}$, se define como:

$$ \text{Var}(\bar{x}) = \frac{\sigma^2}{n} $$

donde $\sigma^2$ es la varianza de la población y $n$ es el tamaño de la muestra.

**Demostración:**
$$
\begin{aligned}
\text{Var}(\bar{x}) &= \text{Var}\left(\frac{1}{n}\sum_{i=1}^n x_i\right) = \left(\frac{1}{n}\right)^2 \text{Var}\left(\sum_{i=1}^n x_i\right) \\
&= \left(\frac{1}{n}\right)^2 \sum_{i=1}^n \text{Var}(x_i) = \left(\frac{1}{n}\right)^2 (n \cdot \sigma^2) = \frac{\sigma^2}{n}
\end{aligned}
$$


## Error Estándar

**Definición:**

A la cantidad:
$$ \sigma_{\bar{x}} = \sqrt{\frac{\sigma^2}{n}} $$
Se la denomina **Error Estándar** o **Desviación de los promedios**.

El estimador muestral del Error Estándar será:

$$S_{\bar{x}} = \sqrt{\frac{S^2}{n}}=\frac{S}{\sqrt{n}}$$


## Distribución de la media para muestras grandes

Observe que si $X \sim N(\mu,\sigma^2)$, entonces, por las propiedades de la normal, $\bar{x}$ es una transformación lineal de $X$ y con esto,


$$\bar{x} \sim N\left(\mu, \frac{\sigma^2}{n}\right) $$

Y el estadístico estandarizado:
$$ Z \sim \frac{\bar{x} - \mu}{\sqrt{\frac{\sigma^2}{n}}} \approx N(0, 1) $$


### Caso Normal Exacto

**Ejemplo:** Distribución muestral de la media $\bar{x}$ con $X \sim N(\mu, \sigma^2)$.

Si $x_1, x_2, \ldots, x_n$ es una m.a. tomada de una población normal, $X \sim N(\mu, \sigma^2)$, entonces:
$$ \bar{x} \sim N\left(\mu, \frac{\sigma^2}{n}\right) $$

Además, la variable estandarizada:
$$ Z = \frac{\bar{x} - \mu}{\sqrt{\frac{\sigma^2}{n}}} \sim N(0, 1) $$

## Teorema del Límite Central (TLC)

Si $X$ es una v.a. que presenta distribución de probabilidades $f(x)$, tal que existen $E(x)$ y $Var(x)$. Entonces bajo ciertas condiciones, la media tiende a seguir una distribución normal, independientemente de la distribución original de las variables.

Si $x_1, x_2, \ldots, x_n$ es una m.a. tomada de una población con distribución $f(x;\theta)$, con:
$$ E(x) = \mu \quad \text{y} \quad \text{Var}(x) = \sigma_X^2 = \sigma^2 $$

Y definimos:
$$ \bar{x} = \frac{1}{n}\sum_{i=1}^n x_i \quad \text{y} \quad S^2 = \frac{\sum_{i=1}^n (x_i - \bar{x})^2}{n-1} $$

Entonces, para un tamaño de muestra $n$ suficientemente grande, la distribución muestral de la v.a. $\bar{x}$ es aproximadamente normal:
$$ \bar{x} \dot{\sim} N\left(\mu, \frac{\sigma^2}{n}\right) $$

Y el estadístico estandarizado:
$$ Z \dot{\sim} \frac{\bar{x} - \mu}{\sqrt{\frac{\sigma^2}{n}}} \approx N(0, 1) $$

Las condiciones bajo las cuales se presenta el mejor ajuste a la normal son:

1.  Simetría de $f(x)$ o parecido a la normal.

2.  Grandes tamaños de muestra.

#### Ejemplos de Aplicación del TLC

**Ejemplo 1: Rendimiento de Trigo**
Se estudia el rendimiento de trigo en 100 parcelas diferentes. El rendimiento en cada parcela sigue una distribución desconocida con media $\mu = 3$ toneladas/ha y desviación estándar $\sigma = 0.5$ toneladas/ha.

Queremos estimar la distribución del rendimiento promedio $\bar{X}$:
$$ \bar{x} \sim N\left(3, \frac{0.5^2}{100}\right) = N(3, 0.0025) = N(3, 0.05^2) $$

El rendimiento promedio seguirá aproximadamente una distribución normal con media 3 y desviación estándar (error estándar) 0.05.

**Pregunta:** ¿Cuál es la probabilidad de que el promedio de las 100 muestras sea inferior a 2.99?

Estandarizamos:
$$ Z = \frac{2.99 - 3}{0.05} = \frac{-0.01}{0.05} = -0.2 $$
Buscamos $P(Z < -0.2)$ en la tabla normal estándar.

**Ejemplo 2: Peso de la fruta**

El peso de una fruta sigue una distribución con $\mu = 150$ g y $\sigma = 20$ g. Muestra aleatoria de $n=64$ frutas.

Distribución del peso promedio $\bar{x}$:
$$ \bar{X} \sim N\left(150, \frac{20}{\sqrt{64}}\right) = N(150, 2.5) $$

El peso promedio seguirá aproximadamente una distribución normal con media 150 g y desviación estándar 2.5 g.

---





