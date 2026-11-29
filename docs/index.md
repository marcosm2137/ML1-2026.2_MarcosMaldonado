---
layout: default
title: Descubrimiento de Sistemas Dinámicos Continuos (Epidemiología SIR)
---

<script>
window.MathJax = {
  tex: {
    inlineMath: [['\\(', '\\)'], ['$', '$']],
    displayMath: [['\\[', '\\]'], ['$$', '$$']],
    processEscapes: true
  },
  options: {
    skipHtmlTags: ['script', 'noscript', 'style', 'textarea', 'pre', 'code']
  }
};
</script>
<script defer id="MathJax-script" src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

# Descubrimiento de Sistemas Dinámicos Continuos mediante Machine Learning

## Caso de estudio: dinámica epidemiológica SIR de Chile (2020–2021)

**Proyecto semestral — Machine Learning I (23433)**  

**Institución:** Facultad de Ingeniería, Universidad Nacional de Asunción (FIUNA)  

**Carrera:** Ingeniería Electrónica  

**Periodo académico:** 2026.2  

**Integrante:** Marcos Maldonado — [@marcosm2137](https://github.com/marcosm2137)

**Enlaces del proyecto:**

- [Repositorio fuente en GitHub](https://github.com/marcosm2137/ML1-2026.2_MarcosMaldonado)
- [Notebook del proyecto](https://github.com/marcosm2137/ML1-2026.2_MarcosMaldonado/blob/main/ProyectoFinal/proyectoFinal_ML.ipynb)

---

## 1. Definición del problema y objetivos

### Contexto

El modelado de epidemias suele realizarse mediante sistemas de ecuaciones diferenciales ordinarias (EDO) compartimentales. Uno de los enfoques clásicos es el modelo SIR, que divide a la población en tres grupos:

- **Susceptibles (S):** personas que aún pueden contraer la enfermedad.
- **Infectados (I):** personas que se encuentran activamente infectadas, aproximadas a partir de los registros de casos.
- **Removidos (R):** personas recuperadas o fallecidas.

Los modelos epidemiológicos tradicionales suelen definir explícitamente parámetros como las tasas de transmisión y recuperación. En este proyecto se adopta un enfoque basado en datos (*data-driven*): en lugar de imponer una forma paramétrica clásica, se utilizan algoritmos de Machine Learning para aproximar el campo vectorial de un sistema dinámico continuo a partir de observaciones históricas.

### Pregunta de investigación

¿Es posible aprender un campo vectorial continuo a partir de observaciones epidemiológicas históricas y utilizarlo para pronosticar la evolución de un sistema SIR, comparando un modelo lineal Ridge con Kernel Ridge Regression utilizando un kernel de base radial (RBF)?

### Objetivo general

Desarrollar y evaluar un procedimiento de aprendizaje automático capaz de aproximar la dinámica continua de la epidemia de COVID-19 en Chile y generar pronósticos fuera de muestra mediante integración numérica.

### Objetivos específicos

1. Construir las variables SIR a partir de las series históricas de casos confirmados, recuperados y fallecidos.
2. Realizar un análisis exploratorio de los datos y estudiar sus relaciones temporales y geométricas.
3. Estimar las derivadas del sistema mediante diferencias finitas hacia adelante.
4. Entrenar y optimizar modelos Ridge y Kernel Ridge Regression con kernel RBF.
5. Integrar los campos vectoriales aprendidos mediante Runge-Kutta de cuarto orden (RK4).
6. Comparar los pronósticos con un modelo de persistencia utilizando métricas de error por compartimento.

---

## 2. Conjunto de datos y preprocesamiento

### Fuente y tamaño

Se utilizan las series temporales históricas del repositorio COVID-19 del Center for Systems Science and Engineering (CSSE) de la Universidad Johns Hopkins (JHU). El conjunto corresponde a Chile y contiene **455 observaciones diarias**, desde el **3 de marzo de 2020 hasta el 31 de mayo de 2021**.

Se utilizan tres series numéricas acumuladas:

- Casos confirmados.
- Casos recuperados.
- Fallecimientos.

No se utilizan variables categóricas como entradas de los modelos. La fecha funciona como índice temporal y permite respetar el orden cronológico de las observaciones.

Para construir el sistema SIR se considera una población constante de:

$$
N = 19.370.624
$$

Este valor corresponde a la estimación de población total de Chile para 2020 publicada por el Banco Mundial (indicador `SP.POP.TOTL`).

### Construcción de los compartimentos

A partir de los conteos acumulados se construyen las siguientes variables:

$$
S(t) = N - \operatorname{Confirmados}(t)
$$

$$
I(t) = \operatorname{Confirmados}(t)
- \operatorname{Recuperados}(t)
- \operatorname{Fallecidos}(t)
$$

$$
R(t) = \operatorname{Recuperados}(t)
+ \operatorname{Fallecidos}(t)
$$

Por construcción:

$$
S(t)+I(t)+R(t)=N
$$

La variable de infectados representa una aproximación contable de los casos activos y no necesariamente el número real de personas infecciosas en cada fecha.

### Preprocesamiento y partición

Se aplica una media móvil retrospectiva de siete días (`center=False`) para reducir parte de la variabilidad de los reportes diarios. Al ser causal, el suavizado utiliza únicamente observaciones pasadas y actuales.

El experimento utiliza una partición cronológica 80/20:

| Conjunto | Periodo | Observaciones |
|---|---|---:|
| Entrenamiento | 2020-03-03 a 2021-03-01 | 364 |
| Prueba | 2021-03-02 a 2021-05-31 | 91 |
| Total | 2020-03-03 a 2021-05-31 | 455 |

A partir de los 364 estados suavizados de entrenamiento se construyen **363 transiciones** para estimar las derivadas. El conjunto de prueba no participa en el escalado, la validación cruzada, la selección de hiperparámetros ni el ajuste final.

---

## 3. Análisis exploratorio de datos (EDA)

El análisis exploratorio permite examinar la evolución temporal de los compartimentos, las relaciones entre variables y la geometría del sistema en el espacio de fases.

![Análisis exploratorio del sistema SIR](img/eda_sir.png)

**Figura 1. Análisis exploratorio del sistema SIR.** Se presentan la evolución temporal de los compartimentos, la matriz de correlación y la representación del espacio de fases entre susceptibles e infectados.

La identidad de conservación poblacional introduce una dependencia algebraica entre S, I y R. Por ello, las correlaciones observadas no deben interpretarse como relaciones causales ni como observaciones independientes. Las diferencias de escala entre los compartimentos también justifican el uso de estandarización dentro de los modelos de aprendizaje.

---

## 4. Metodología y modelado

### 4.1 Formulación del sistema dinámico

Se considera el vector de estado:

$$
\mathbf{x}(t) =
\begin{bmatrix}
S(t)\\
I(t)\\
R(t)
\end{bmatrix}
$$

El objetivo es aproximar un sistema autónomo de ecuaciones diferenciales:

$$
\dot{\mathbf{x}} = f(\mathbf{x})
$$

En esta formulación, el tiempo no se incluye como variable de entrada: el campo vectorial se aprende a partir del estado actual completo \((S,I,R)\).

### 4.2 Estimación de derivadas

Las derivadas se aproximan mediante diferencias finitas hacia adelante entre estados suavizados consecutivos:

$$
\dot{\mathbf{x}}_i \approx
\frac{\mathbf{x}_{i+1,\mathrm{smooth}}-\mathbf{x}_{i,\mathrm{smooth}}}
{t_{i+1}-t_i}
$$

Cada ejemplo supervisado utiliza el estado inicial de una transición como entrada y la derivada aproximada durante el intervalo siguiente como objetivo. Se estiman dos derivadas independientes:

$$
\dot I=f_I(S,I,R),
\qquad
\dot R=f_R(S,I,R)
$$

La derivada del compartimento susceptible se reconstruye mediante conservación poblacional:

$$
\dot S=-\dot I-\dot R
$$

### 4.3 Algoritmos evaluados

**Ridge Regression**

Se utiliza como modelo lineal regularizado. Minimiza el error cuadrático incorporando una penalización L2 sobre los coeficientes:

$$
J(W)=\|Y-XW\|_2^2+\alpha\|W\|_2^2
$$

**Kernel Ridge Regression (RBF)**

Se utiliza para representar relaciones no lineales en el campo vectorial mediante el kernel gaussiano:

$$
k(\mathbf{x}_i,\mathbf{x}_j)=
\exp\left(-\gamma\|\mathbf{x}_i-\mathbf{x}_j\|^2\right)
$$

El parámetro \(\alpha\) controla la regularización y \(\gamma\) determina la escala de influencia del kernel.

### 4.4 Validación y selección de hiperparámetros

Se emplea validación cruzada cronológica con cinco particiones (`TimeSeriesSplit`) y una separación de siete observaciones (`gap=7`). No se mezclan aleatoriamente las observaciones.

El escalado de las entradas y de los objetivos se incorpora dentro de `Pipeline` y `TransformedTargetRegressor`. De este modo, cada partición ajusta sus propios escaladores y se evita utilizar información de validación durante el preprocesamiento.

`GridSearchCV` selecciona por separado los hiperparámetros de Ridge y KRR para las derivadas de infectados ($dI/dt$) y recuperados ($dR/dt$). El criterio principal es el error cuadrático medio (`neg_mean_squared_error`); el R² se conserva como métrica complementaria.

Los hiperparámetros seleccionados en la ejecución incluida son:

| Modelo | Objetivo | Hiperparámetros seleccionados |
|---|---|---|
| Ridge | $dI/dt$ | $\alpha=3162.2777$ |
| Ridge | $dR/dt$ | $\alpha=1000$ |
| KRR RBF | $dI/dt$ | $\alpha=10,\ \gamma=0.13895$ |
| KRR RBF | $dR/dt$ | $\alpha=0.1,\ \gamma=0.06105$ |

La validación de las derivadas produjo los siguientes resultados:

| Modelo | Objetivo | RMSE CV (personas/día) | R² CV |
|---|---|---:|---:|
| Ridge | $dI/dt$ | 1.071,546 | -0.690 |
| Ridge | $dR/dt$ | 2.192,583 | -7.445 |
| KRR RBF | $dI/dt$ | 1.055,422 | -0.234 |
| KRR RBF | $dR/dt$ | 2.255,260 | -2.603 |

Estos valores corresponden a la validación de las derivadas, no a la evaluación de los estados SIR pronosticados. Los R² negativos indican que la generalización de las derivadas entre particiones temporales es limitada.

### 4.5 Integración numérica y conservación

Los campos vectoriales aprendidos se integran mediante el método clásico de Runge-Kutta de cuarto orden (RK4), utilizando cinco subpasos por día. La condición:

$$
\dot S+\dot I+\dot R=0
$$

garantiza la conservación de la población total durante la integración, salvo pequeños errores numéricos de punto flotante.

### 4.6 Protocolo de pronóstico móvil

La evaluación utiliza pronósticos móviles con horizonte configurable mediante `HORIZON_DAYS`. **La ejecución guardada en el notebook utilizado para esta versión de la página corresponde a `HORIZON_DAYS = 3`.** Para cada fecha objetivo \(t\), se toma como condición inicial el estado SIR suavizado realmente observado en \(t-3\), y se integra el campo vectorial aprendido mediante RK4 hasta \(t\). Las observaciones intermedias no se utilizan durante esa integración.

Cada objetivo del bloque de prueba tiene su propio origen real. Cuando el origen cae dentro del período de prueba, corresponde a una observación anterior a la fecha objetivo, disponible en un esquema de actualización móvil. Por tanto, este procedimiento **no es un pronóstico recursivo de 91 días desde una única condición inicial**.

La persistencia se calcula desde el mismo origen: predice para cada fecha objetivo el estado observado tres días antes. Así, los modelos y el baseline se comparan en las mismas fechas y con el mismo horizonte.

---

## 5. Resultados y evaluación fuera de muestra

La evaluación principal compara los pronósticos móviles a tres días con las observaciones suavizadas causalmente del período de prueba. Como análisis de sensibilidad, los mismos pronósticos se comparan también con los conteos diarios originales sin suavizar.

Las métricas se calculan por compartimento:

- **RMSE:** raíz del error cuadrático medio.
- **MAE:** error absoluto medio.
- **R²:** coeficiente de determinación.
- **WAPE:** error porcentual absoluto ponderado.

### 5.1 Métricas sobre la serie suavizada

| Compartimento | Modelo | RMSE (personas) | MAE (personas) | R² | WAPE (%) |
|---|---|---:|---:|---:|---:|
| S | Ridge | 8.241,688 | 7.961,579 | 0.997 | 0.044 |
| S | KRR RBF | 4.637,918 | 4.212,928 | 0.999 | 0.023 |
| S | Persistencia | 18.043,544 | 17.844,399 | 0.988 | 0.098 |
| I | Ridge | 1.409,594 | 1.270,381 | 0.941 | 3.315 |
| I | KRR RBF | 1.317,161 | 1.199,103 | 0.948 | 3.129 |
| I | Persistencia | 1.410,141 | 1.273,232 | 0.941 | 3.322 |
| R | Ridge | 7.645,080 | 7.247,022 | 0.998 | 0.693 |
| R | KRR RBF | 4.499,412 | 3.812,036 | 0.999 | 0.365 |
| R | Persistencia | 17.466,489 | 17.182,074 | 0.988 | 1.643 |

En la serie suavizada, KRR obtuvo el menor RMSE y MAE en los tres compartimentos. Para infectados, la diferencia respecto a persistencia es más pequeña que en S y R: el MAE de KRR fue de 1.199 personas, frente a 1.273 de persistencia.

### 5.2 Sensibilidad ante los datos diarios sin suavizar

| Compartimento | Modelo | RMSE (personas) | MAE (personas) | R² | WAPE (%) |
|---|---|---:|---:|---:|---:|
| S | Ridge | 26.521,546 | 26.070,593 | 0.974 | 0.143 |
| S | KRR RBF | 22.754,103 | 22.321,942 | 0.981 | 0.122 |
| S | Persistencia | 18.534,473 | 18.193,813 | 0.987 | 0.100 |
| I | Ridge | 3.272,190 | 2.855,174 | 0.655 | 7.317 |
| I | KRR RBF | 3.182,972 | 2.781,861 | 0.673 | 7.129 |
| I | Persistencia | 3.186,948 | 2.716,473 | 0.673 | 6.961 |
| R | Ridge | 25.259,151 | 24.660,213 | 0.976 | 2.320 |
| R | KRR RBF | 21.772,842 | 21.141,687 | 0.982 | 1.989 |
| R | Persistencia | 17.801,847 | 17.485,341 | 0.988 | 1.645 |

En los datos diarios originales, KRR presenta un RMSE ligeramente menor que persistencia para infectados, aunque su MAE es algo mayor. En los compartimentos S y R, persistencia obtiene menores errores absolutos. Por ello, la ventaja de KRR depende del compartimento y de si la evaluación utiliza la serie suavizada o los registros diarios originales.

### 5.3 Skill score respecto a persistencia

El skill score se calcula como $1-\mathrm{SSE}_{modelo}/\mathrm{SSE}_{persistencia}$. Un valor positivo indica menor error cuadrático que persistencia; uno negativo indica que el modelo no supera ese baseline.

| Serie evaluada | Compartimento | Ridge | KRR RBF |
|---|---|---:|---:|
| Suavizada | S | 0.791 | 0.934 |
| Suavizada | I | 0.001 | 0.128 |
| Suavizada | R | 0.808 | 0.934 |
| Diaria sin suavizar | S | -1.048 | -0.507 |
| Diaria sin suavizar | I | -0.054 | 0.003 |
| Diaria sin suavizar | R | -1.013 | -0.496 |

La comparación refuerza la importancia de utilizar siempre el baseline del mismo horizonte y del mismo tipo de objetivo. En particular, para infectados sin suavizar, KRR apenas mejora el error cuadrático de persistencia.

### 5.4 Pronósticos temporales

![Pronósticos SIR fuera de muestra](img/resultados_2d.png)

**Figura 2. Pronósticos móviles a tres días para los compartimentos S, I y R.** Se muestran las observaciones originales y suavizadas, las predicciones de Ridge y KRR RBF, la persistencia y el límite entre entrenamiento y prueba. Cada punto pronosticado corresponde a un origen real distinto; la secuencia de puntos no es una única trayectoria libre integrada desde marzo hasta mayo.

### 5.5 Reconstrucción en el espacio de fases SIR

![Pronósticos en el espacio de estados tridimensional](img/resultados_3d.png)

**Figura 3. Espacio de fases SIR.** La trayectoria observada se conecta temporalmente; los extremos de pronósticos móviles de Ridge y KRR se representan como puntos, ya que cada uno parte de una condición inicial observada diferente.

---

## 6. Análisis del pico de infectados y diagnósticos numéricos

### 6.1 Máximo de la secuencia de pronósticos móviles

El máximo observado de infectados suavizados durante el período de prueba fue de aproximadamente **44.994 personas**, registrado el **17 de abril de 2021**. En la secuencia de pronósticos móviles a tres días, los máximos de Ridge y KRR aparecen el **20 de abril de 2021**:

| Serie | Fecha del máximo | Infectados (personas) | Diferencia respecto al máximo observado |
|---|---|---:|---:|
| Observado | 2021-04-17 | 44.993,71 | 0 días |
| Ridge lineal | 2021-04-20 | 44.922,87 | +3 días |
| KRR RBF | 2021-04-20 | 45.126,48 | +3 días |
| Persistencia | 2021-04-20 | 44.993,71 | +3 días |

La diferencia de tres días debe interpretarse con cuidado. La tabla resume una secuencia de pronósticos móviles a tres días, no una trayectoria pronosticada desde una única condición inicial ni una estimación independiente del pico epidémico futuro. En particular, la propia persistencia utiliza el estado observado tres días antes, por lo que un desplazamiento temporal de ese orden es esperable en esta comparación.

### 6.2 Error absoluto diario de infectados

La siguiente figura muestra el error absoluto de las predicciones de infectados para cada fecha objetivo del conjunto de prueba. Permite observar en qué momentos Ridge y KRR se acercan o se alejan más de la serie suavizada.

![Error absoluto diario de infectados](img/error_diario_infectados.png)

**Figura 4. Error absoluto diario de infectados.** Se compara el error de Ridge y KRR RBF a lo largo del período de prueba.

### 6.3 Vista ampliada del período de prueba

La siguiente figura amplía una ventana de 30 días centrada en el máximo observado de infectados del bloque de prueba (17 de abril de 2021). La ventana se utiliza para facilitar la inspección visual; no interviene en el entrenamiento ni en la selección de hiperparámetros.

![Vista ampliada de pronósticos móviles](img/resultados_zoom.png)

**Figura 5. Vista ampliada de los compartimentos S, I y R.** Se comparan las observaciones suavizadas, Ridge, KRR RBF y persistencia durante la ventana del 2 de abril al 1 de mayo de 2021.

### 6.4 Análisis de errores

El residuo se define como **predicción − observado**. Por tanto, un residuo positivo indica sobreestimación y uno negativo indica subestimación. Además de RMSE y MAE, el notebook calcula sesgo medio, mediana y percentil 90 del error absoluto, sMAPE y errores diarios por compartimento.

![Análisis detallado de errores](img/analisis_errores.png)

**Figura 6. Diagnóstico de errores sobre la serie suavizada.** Se muestran los residuos a lo largo del tiempo, sus distribuciones y la relación entre el residuo y el valor observado para cada compartimento.

Los errores diarios también se exportan para su inspección fuera del notebook: [descargar tabla de errores diarios](img/errores_diarios_prueba.csv).

### 6.5 Conservación, positividad y finitud

La conservación poblacional se impone algebraicamente durante la construcción del campo vectorial:

$$
\dot S=-\dot I-\dot R
$$

En la ejecución guardada, ambos modelos produjeron estados finitos y no negativos durante el horizonte evaluado. El error máximo de conservación fue del orden de $10^{-8}$ personas, atribuible a la precisión numérica de punto flotante.

| Modelo | Mínimo S | Mínimo I | Mínimo R | Estados no negativos |
|---|---:|---:|---:|---|
| Ridge lineal | 18.018.854,967 | 22.331,622 | 795.198,954 | Sí |
| KRR RBF | 18.018.500,786 | 22.675,332 | 797.575,663 | Sí |

La conservación se impone por construcción. La no negatividad se comprueba como diagnóstico y no se fuerza mediante recorte.

---

## 7. Discusión y limitaciones

En la evaluación sobre la serie suavizada, KRR RBF obtuvo los menores RMSE y MAE en los tres compartimentos y superó a persistencia en error cuadrático. Sin embargo, la mejora para infectados es moderada. En la comparación con los datos diarios originales, KRR no supera de forma consistente a persistencia, especialmente en S y R.

También es importante distinguir la validación de derivadas de la evaluación de estados: los R² de validación cruzada de $dI/dt$ y $dR/dt$ fueron negativos, mientras que los R² de las predicciones de estados en el bloque de prueba fueron positivos. Son métricas calculadas sobre objetivos distintos y no deben interpretarse como si midieran lo mismo.

Entre las principales limitaciones se encuentran:

- **Aproximación de infectados activos:** la expresión $I=\text{Confirmados}-\text{Recuperados}-\text{Fallecidos}$ es una construcción contable a partir de registros históricos y no necesariamente refleja la cantidad real de personas infecciosas.
- **Dinámica autónoma:** el campo vectorial supone que un mismo estado SIR produce siempre las mismas derivadas. No incorpora explícitamente cambios temporales en políticas sanitarias, movilidad, vacunación o variantes.
- **Calidad de los registros:** las revisiones administrativas y los cambios en los criterios de notificación pueden producir discontinuidades y ruido en las series.
- **Suavizado:** la media móvil causal reduce parte de la variabilidad diaria, pero también puede atenuar o desplazar cambios bruscos.
- **Horizonte de evaluación:** los resultados corresponden a una única partición cronológica de 91 fechas objetivo y al horizonte de tres días configurado en la ejecución presentada. No garantizan el mismo desempeño en otros períodos u horizontes.
- **Incertidumbre:** el procedimiento genera pronósticos deterministas y no proporciona intervalos de predicción ni cuantifica explícitamente la incertidumbre.

Además, el cumplimiento de la conservación poblacional es una restricción algebraica impuesta por construcción. No demuestra que el sistema aprendido represente todos los mecanismos epidemiológicos de un modelo SIR mecanístico.

---

## 8. Conclusiones

En la ejecución documentada, Kernel Ridge Regression con kernel RBF obtuvo el mejor desempeño en la evaluación de pronósticos móviles a tres días sobre las series suavizadas, con los menores RMSE y MAE en los tres compartimentos. La mejora frente a persistencia fue más clara en susceptibles y removidos, mientras que para infectados fue más acotada.

Al comparar los mismos pronósticos con los datos diarios originales sin suavizar, la ventaja de KRR deja de ser uniforme: su desempeño para infectados es muy cercano al de persistencia, y persistencia obtiene menores errores en los compartimentos S y R. Por ello, las conclusiones dependen del objetivo de evaluación y deben considerar conjuntamente RMSE, MAE, R², WAPE y skill score.

La integración mediante RK4 generó estados numéricamente finitos, conservó la población total y no produjo valores negativos en los compartimentos durante el horizonte evaluado. No obstante, los resultados corresponden a una evaluación móvil: cada pronóstico utiliza una observación real como condición inicial tres días antes de su fecha objetivo. No representan una proyección autónoma de 91 días desde el último día de entrenamiento.

En conjunto, los resultados muestran que KRR RBF es una alternativa no lineal prometedora para aproximar este campo vectorial SIR, aunque su capacidad predictiva depende del compartimento, del suavizado y del horizonte utilizado. El procedimiento debe interpretarse como una aproximación experimental y no como una herramienta epidemiológica operacional ni como una estimación causal de parámetros.

### Trabajo futuro

Como posibles extensiones se proponen:

- Incorporar variables exógenas, como movilidad, vacunación e intervenciones sanitarias.
- Evaluar campos vectoriales no autónomos que permitan representar cambios temporales en la dinámica.
- Comparar diferentes métodos de suavizado y estimación de derivadas.
- Evaluar múltiples ventanas cronológicas de entrenamiento y prueba.
- Incorporar métodos para cuantificar la incertidumbre de los pronósticos.

---

## 9. Referencias

1. Kermack, W. O., & McKendrick, A. G. (1927). A contribution to the mathematical theory of epidemics. *Proceedings of the Royal Society A: Mathematical, Physical and Engineering Sciences, 115*(772), 700–721. https://doi.org/10.1098/rspa.1927.0118
2. Johns Hopkins University, Center for Systems Science and Engineering (JHU CSSE). (s. f.). *COVID-19 Data Repository*. GitHub. https://github.com/CSSEGISandData/COVID-19
3. Dong, E., Du, H., & Gardner, L. (2020). An interactive web-based dashboard to track COVID-19 in real time. *The Lancet Infectious Diseases, 20*(5), 533–534. https://doi.org/10.1016/S1473-3099(20)30120-1
4. World Bank. (s. f.). *Population, total (SP.POP.TOTL): Chile*. World Development Indicators. https://data.worldbank.org/indicator/SP.POP.TOTL?locations=CL
5. García, P. (2022). Modeling systems with machine learning based differential equations. *Chaos, Solitons & Fractals, 165*, Article 112872. https://doi.org/10.1016/j.chaos.2022.112872
6. Hoerl, A. E., & Kennard, R. W. (1970). Ridge regression: Biased estimation for nonorthogonal problems. *Technometrics, 12*(1), 55–67. https://doi.org/10.1080/00401706.1970.10488634
7. Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, V., & Duchesnay, É. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830. https://www.jmlr.org/papers/v12/pedregosa11a.html
