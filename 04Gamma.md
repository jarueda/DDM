

# Función de Distribución Gamma

Esta _familia de funciones de Densidad_ no corresponde propiamente a una distribución derivada del muestreo, pero en ella se encuentran varias distribuciones importantes para nuestro trabajo de Inferencia Estadística.

## Definition

La variable aleatoria continua $X$ tiene función de distribución Gamma, con parámetros $\alpha$ y $\beta$ si su función de densidad está dada por:


$$f(x;\alpha,\beta)=\frac{1}{\beta^\alpha \Gamma(\alpha)}  X^{\alpha-1} e^{-\frac{x}{\beta}} \\ \text{Para} \; x>0 ,\alpha>0,\beta>0$$

![](Distr-Gamma.png){width=90%}

Siendo $\Gamma(\alpha)$  _La función Gamma_ (que no es una función de probabilidad!) definida por:

$$\Gamma(\alpha)=\int_0^\infty X^{1-\alpha} e^{-x} dx, \\  \text{Para} x>0 ,\alpha>0$$

\textbf{La media y la varianza de la función de distribución Gamma}

Si $X$ es una v.a. que tiene f.d.p Gamma, entonces su valor esperado y su varianza  están dadas por:

$$E(x)=\alpha \cdot \beta $$
$$Var(x)=\alpha \cdot \beta^2$$


La familia de funciones Gamma es muy versátil. En función de sus parámetros, puede asumir diversas formas  y con esto, permite su empleo en la modelación de una gran variedad de fenómenos.  


## Función de distribución Exponencial

Si $\alpha=1$, la función recibe el nombre de _Función de distribución Exponencial_ y es usada para modelar tiempos de falla, tiempos de espera y en general, v.a. relacionadas con estudios de Confiabilidad. 
 

----------------------------------------------


## Función de distribución Ji-Cuadrado

Si  $\alpha=v/2$ y $\beta=2$, con $v$: un entero positivo, la función recibe el nombre de _Función de distribución Ji-Cuadrado_, $\chi^2$. El parámetro de la distribución, $v$ es un entero positivo que se denomina grados de libertad. 

La función de distribución tiene forma sesgada y, en la medida en que el parámetro, $v$, tiende a infinito, la distribución tiende a la normal.

![](Distr-chi.png){width=90%}

La función Ji-Cuadrado, $\chi^2$ juega un rol importante en la realización de Inferencias para el estadígrafo varianza muestral, $S^2$.

Si X tiene distribución Ji-Cuadrado  $X \sim \chi_v^2$, entonces 
$$E(X) = v \\ \text{}$$
_En la práctica,_ la distribución $\chi^2$ se presenta bajo la siguientes condiciones

Si se tiene una variable aleatoria normal estándar, $Z\sim \eta(0; 1)$, entonces cuando se hace $Z^2$, esta nueva variable tendrá una distribución Ji-Cuadrado, con $v = 1$ g.l.  

-------------------------------------------------------------

Más aún, si se tienen $Z_1, Z_2,…Z_k$ variables aleatorias $iid  \;Z_i \sim \eta(0; 1)$, entonces la suma de tales variables tendrá distribución Ji-Cuadrado con $k$ g.l. 

$$\sum_{i=1}^k Z_i^2 \sim \chi_k^2$$

_Uso de Tablas_ para estimar probabilidades en la distribución Ji-Cuadrado

En las aplicaciones relacionadas con la distribución se predetermina una probabilidad $\alpha$.  Si se define:  

$$S_x (x)=P(X>x)=\alpha$$
Como la función de Sobrevivencia de la función de distribución
$$S_x (x)=1-F(x)=\alpha$$

## Distribución $t-Student$

La distribución T de Student fue introducida por William Sealy Gosset bajo el seudónimo "Student" en 1908. Esta distribución surge en contextos donde se trabaja con muestras pequeñas y la varianza poblacional no es conocida. 

### Definition 

Si X es una v.a. que tiene como función de distribución

$$
f(x; \nu) = \frac{\Gamma\left(\frac{\nu + 1}{2}\right)}{\sqrt{\nu \pi} \Gamma\left(\frac{\nu}{2}\right)} \left(1 + \frac{x^2}{\nu}\right)^{-\frac{\nu + 1}{2}}
$$
	
Con: 
	
$-\infty < x < \infty$ 
		
$\Gamma(\alpha)$:  función Gamma,
	
$\nu$: entero positivo llamado grados de libertad.

Entonces decimos que X es una v.a. que tiene distribución t, $\nu$ grados de libertad. $x \sim t_{\nu}$


Específicamente, la distribución de t se origina a partir del estadístico de prueba utilizado para estimar la media de una población normal:

Sabiendo que $$\frac{\bar{x} - \mu}{\frac{\sigma}{\sqrt{n}}}  \sim Z$$
¿Cuál es la distribución del estadístico que usa la el estimador muestral? 

$$\frac{\bar{x} - \mu}{\frac{s}{\sqrt{n}}}$$

**Relación con la Distribución Normal**

A medida que el número de grados de libertad $\nu$ aumenta, la distribución T de Student se aproxima a la distribución normal estándar. Esto se debe a que para muestras grandes, la estimación de la varianza poblacional $\sigma^2$ se vuelve más precisa, lo que reduce la diferencia entre la T de Student y la normal. Formalmente, se tiene que:

$$
\lim_{\nu \to \infty} t_{\nu} \sim \eta(0,1)
$$

Esto implica que, para grandes muestras, el estadístico T sigue aproximadamente una distribución normal estándar.



La distribución T de Student también está relacionada con la distribución chi-cuadrado $\chi^2$. Si $Z$ es una variable aleatoria que sigue una distribución normal estándar $Z \sim N(0, 1)$ y $V$ es una variable que sigue una distribución chi-cuadrado con $\nu$ grados de libertad $V \sim \chi^2_{\nu}$, entonces la variable $T$ definida como:

$$
T = \frac{Z}{\sqrt{\frac{V}{\nu}}}
$$

sigue una distribución T de Student con $ \nu $ grados de libertad.

$$T =\frac{  \frac{\bar{x} - \mu}{\frac{\sigma}{\sqrt{n}}}}{\sqrt{\frac{  \frac{(n-1) \cdot S^2}{\sigma^2}}{n-1}}} $$
$$T=\frac{\frac{\bar{x} - \mu}{\frac{\sigma}{\sqrt{n}}}}{\sqrt{\frac{S^2}{\sigma^2}}} $$
$$T= \frac{\bar{x} - \mu}{\frac{S}{\sqrt n}} \sim t_{n-1}$$



_Teorema_

Sea X una m.a. tomada de una población normal $\sim \eta (\mu; \sigma^2)$ y sean $S^2$ y $\bar x$ la varianza y la media muestral, respectivamente.  Entonces la v.a.
$$\frac{\bar x - \mu}{\frac{S}{\sqrt{n}}} \sim t_{n-1}$$
Tine distribución t con $n-1$ g.l.


## Distribución de probabilidades $F$ de Snedecor

### Definición

Si $X$ es una v.a. que tiene como función de distribución dada por :

$$ f(x | m ,n)=\frac{\Gamma(\frac{m+n}{2})}{\Gamma(\frac{m}{2})\Gamma(\frac{n}{2})} \left ( \frac{m}{n}  \right )^{\frac{m}{2}} \frac{x^{\frac{m}{2}-1}}{\left [ 1+ x\frac{m}{n} \right]^{\frac{m+n}{2}}}$$

Para $0 < x < \infty$ y, 

$m:$ un entero positivo (grados de libertad del numerador)

$n:$ un entero positivo (grados de libertad del denominador)

Entonces decimos que $x$ tiene distribución $F_{m; n}$


_Teorema_

Sean $\chi_{(m)}^2$ y $\chi_{(n)}^2$ dos v.a. independientes, distribuídas $\chi_\nu^2$, cada una con grados de libertad $m$ y $n$ respectivamente.

Entonces, la v.a.

$$ F=\frac{\frac{\chi_m^2}{m}}{\frac{\chi_n^2}{n}} \sim F_{(m, n)}$$
tiene distribución F, con $\nu_1=m$ y $\nu_2=n$


_Nota 1_

Si la v.a. $t=\frac{Z}{\sqrt{\frac{\chi_\nu^2}{\nu}}}$ entonces,

$$ t^2=\frac{Z^2}{\frac{\chi_\nu^2}{\nu}}=\frac{\frac{\chi_{\nu=1}^2}{1}}{\frac{\chi_{\nu}^2}{\nu}}$$

$$t^2 \sim f_{(1; \nu)}$$

_Nota 2_

Sea $$F=\frac{\frac{\chi_m}{m}}{\frac{\chi_n}{n}} \sim f_{m, n}$$

Entonces, 

$$ F^*=\frac{\frac{\chi_n}{n}}{\frac{\chi_m}{m}} \sim f_{n, m}$$

Si $Y \sim f_{(m, n)}$ encontrar el valor de $Y$ tal que:

$P(F > Y)=0.95$

Si $P(F > Y)=0.95 \Longrightarrow  P(F < Y)=0.05$

$P(F < Y)=0.05$ 

$P(\frac{F}{FY} < \frac{Y}{FY})=0.05$ 

$P(\frac{1}{Y} < \frac{1}{F})=0.05$

$P(\frac{1}{Y} < F^* )=0.05$ 

$P(F^* >\frac{1}{Y} )=0.05$

$P(F^* < \frac{1}{Y})=0.95$ 


En general, para la función $f$ se tiene que:

$$
f_{1-\alpha (m; n)}=\frac{1}{f_{\alpha (n; m)}}
$$
