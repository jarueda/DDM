
# Proporción Binomial

## Distribución muestal para la proporción de éxitos en la binomial

Para modelos binomiales, estimamos el parámetro $p$ (probabilidad de éxito).
Sea $X$ el número de éxitos en $n$ ensayos. El estimador es:
$$ \hat{p} = \frac{X}{n} $$

**Propiedades:**

1.  **Insesgamiento:** $E(\hat{p}) = p$

2.  **Varianza:** $\text{Var}(\hat{p}) = \frac{pq}{n}$ donde $q=1-p$.

Por el Teorema del Límite Central, para $n$ grande:
$$ \hat{p} \dot{\sim} N\left(p, \frac{pq}{n}\right) $$


## Distribución muestal para la diferencia de $P_1-P_2$


**Diferencia de Proporciones:**

$$ (\hat{p}_1 - \hat{p}_2) \dot{\sim} N\left(p_1 - p_2, \frac{p_1 q_1}{n_1} + \frac{p_2 q_2}{n_2}\right) $$

El estadístico estandarizado:

$$ Z = \frac{(\hat{p}_1 - \hat{p}_2) - (p_1 - p_2)}{\sqrt{\frac{p_1 q_1}{n_1} + \frac{p_2 q_2}{n_2}}} \dot{\sim} N(0, 1) $$
Cuando se supone (Bajo la hipótesis Nula) que $P_1=P_2$, el estadístico toma la forma:

$$ Z = \frac{(\hat{p}_1 - \hat{p}_2) }{\sqrt{\frac{p_1 q_1}{n_1} + \frac{p_2 q_2}{n_2}}} \dot{\sim} N(0, 1) $$
---
