
# Distribución de la Diferencia de Medias I

## Varianzas Poblacionales Conocidas (o muestras grandes)

Si se tienen dos m.a. independientes de tamaños $n_1$ y $n_2$, provenientes de dos poblaciones normales (o grandes muestras) con medias $\mu_1, \mu_2$ y varianzas $\sigma_1^2, \sigma_2^2$:

La distribución de $\bar{x}_1 - \bar{x}_2$ será normal:
$$ \bar{x}_1 - \bar{x}_2 \; \dot \sim \; N\left(\mu_{\bar{x}_1 - \bar{x}_2}, \sigma_{\bar{x}_1 - \bar{x}_2}^2\right) $$

Donde:
$$ \mu_{\bar{x}_1 - \bar{x}_2} = \mu_1 - \mu_2 $$
$$ \sigma_{\bar{x}_1 - \bar{x}_2}^2 = \frac{\sigma_1^2}{n_1} + \frac{\sigma_2^2}{n_2} $$

El estadístico estandarizado:
$$ Z = \frac{(\bar{x}_1 - \bar{x}_2) - (\mu_1 - \mu_2)}{\sqrt{\frac{\sigma_1^2}{n_1} + \frac{\sigma_2^2}{n_2}}} \; \dot \sim N(0, 1) $$


La calidad de la aproximación dependerá de:

- Que la $f(x)$ sea simétrica o parecida a la Distribución normal

- Un gran tamaño de muestra.

- Que $f(x) = N(\mu, \sigma^2)$

--------------------------------------------------
