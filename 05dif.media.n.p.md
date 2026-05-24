
# Distribución de la Diferencia de Medias II


## Varianzas Desconocidas o Muestras Pequeñas

*   **Homocedasticidad ($\sigma_1^2 = \sigma_2^2 = \sigma^2$):**
    
    Se estima la varianza común pooled ($S_p^2$):
    $$ S_p^2 = \frac{(n_1-1)S_1^2 + (n_2-1)S_2^2}{n_1 + n_2 - 2} $$
    
    El estadístico sigue una t de Student:
    $$ T = \frac{(\bar{x}_1 - \bar{x}_2) - (\mu_1 - \mu_2)}{S_p \sqrt{\frac{1}{n_1} + \frac{1}{n_2}}} \sim t_{n_1+n_2-2} $$

*   **Heterocedasticidad ($\sigma_1^2 \neq \sigma_2^2$):**
    
    Se utiliza la **aproximación de Satterthwaite** para los grados de libertad ($\nu$):
    $$ \nu = \frac{\left[\frac{S_1^2}{n_1} + \frac{S_2^2}{n_2}\right]^2}{\frac{\left(\frac{S_1^2}{n_1}\right)^2}{n_1-1} + \frac{\left(\frac{S_2^2}{n_2}\right)^2}{n_2-1}} $$
    
    El estadístico sigue aproximadamente una $t_\nu$.
