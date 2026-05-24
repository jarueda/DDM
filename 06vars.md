# Varianzas 


## Distribución muestral de una función de $S^2$

**Teorema:** Sea $x_1, \ldots, x_n$ una m.a. de una población normal $N(\mu, \sigma^2)$. 

Sea $S^2$ la varianza muestral. Entonces:

$$ \frac{(n-1)S^2}{\sigma^2} \sim \chi^2_{n-1} $$

Tiene una distribución Chi-cuadrado con $n-1$ grados de libertad.


Siendo la distribución $\chi^2_{\nu}$



*Relación con la Normal:* Si $Z \sim N(0,1)$, entonces $Z^2 \sim \chi^2_1$. 

Si sumamos $k$ variables aleatorias _iid_ $Z \sim N(0,1)$, $Z_i^2$, la suma sigue $\chi^2_k$.

$$\sum_{i=1}^k Z_i^2 \sim \chi^2_{k}$$

## Distribución muestral del Cociente de Varianzas
**En poblaciones normales**

Sean $X_1$ una m.a. de $N(\mu_1, \sigma_1^2)$ de tamaño $n_1$ y $X_2$ una m.a. independiente con  $N(\mu_2, \sigma_2^2)$ de tamaño $n_2$. 

Sean $S_1^2$ y $S_2^2$ las varianzas muestrales.

El estadístico:
$$ F = \frac{S_1^2 / \sigma_1^2}{S_2^2 / \sigma_2^2} = \frac{S_1^2 \sigma_2^2}{S_2^2 \sigma_1^2} \sim F_{n_1-1, n_2-1} $$

En particular, si suponemos $\sigma_1^2 = \sigma_2^2$:
$$ \frac{S_1^2}{S_2^2} \sim F_{n_1-1, n_2-1} $$

**Definición Formal de Distribución F:**
Sean $\chi_m^2$ y $\chi_n^2$ dos v.a. independientes Chi-cuadrado con $m$ y $n$ grados de libertad respectivamente. La variable:
$$ F = \frac{\chi_m^2 / m}{\chi_n^2 / n} \sim F_{m, n} $$
