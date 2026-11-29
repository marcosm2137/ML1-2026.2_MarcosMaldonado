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

<style>
/* ==========================================================
   FIUNA · SIR Machine Learning project — visual theme
   Self-contained so the page works with GitHub Pages/Jekyll.
   ========================================================== */
:root {
  --sir-ink: #17243b;
  --sir-muted: #607089;
  --sir-navy: #10233f;
  --sir-blue: #2563eb;
  --sir-cyan: #22c7c7;
  --sir-coral: #ff786b;
  --sir-surface: #ffffff;
  --sir-page: #f3f6fb;
  --sir-border: #e3eaf3;
  --sir-shadow: 0 14px 38px rgba(20, 42, 74, .08);
}

html { scroll-behavior: smooth; }
body {
  background: var(--sir-page) !important;
  color: var(--sir-ink) !important;
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont,
               "Segoe UI", sans-serif !important;
  line-height: 1.75;
}
.main-content, .markdown-body, .page-content, main {
  color: var(--sir-ink);
  font-family: inherit;
  line-height: 1.75;
}
.main-content {
  max-width: 1120px !important;
  padding: 2.25rem clamp(1rem, 3vw, 2.5rem) 4rem !important;
  margin: 0 auto !important;
}
.markdown-body {
  max-width: 1120px !important;
  padding: 2rem clamp(1rem, 3vw, 2.5rem) 4rem !important;
  margin: 0 auto !important;
  background: transparent !important;
}

.project-hero {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  margin: 0 0 1.6rem;
  padding: clamp(2rem, 5vw, 4rem);
  border: 1px solid rgba(255,255,255,.16);
  border-radius: 26px;
  color: #fff;
  background:
    radial-gradient(circle at 88% 12%, rgba(34,199,199,.26), transparent 27%),
    radial-gradient(circle at 8% 100%, rgba(37,99,235,.30), transparent 34%),
    linear-gradient(130deg, #0b1930 0%, #132c4d 55%, #164b66 100%);
  box-shadow: 0 22px 55px rgba(13, 34, 62, .20);
}
.project-hero::after {
  content: "";
  position: absolute;
  z-index: -1;
  width: 330px;
  height: 330px;
  right: -120px;
  bottom: -205px;
  border: 1px solid rgba(255,255,255,.17);
  border-radius: 50%;
  box-shadow: 0 0 0 30px rgba(255,255,255,.025),
              0 0 0 65px rgba(255,255,255,.02);
}
.project-hero .eyebrow {
  display: inline-flex;
  align-items: center;
  gap: .55rem;
  margin: 0 0 1.15rem;
  color: #a8f4ed;
  font-size: .75rem;
  font-weight: 800;
  letter-spacing: .13em;
  text-transform: uppercase;
}
.project-hero .eyebrow-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--sir-cyan);
  box-shadow: 0 0 0 5px rgba(34,199,199,.13);
}
.project-hero h1 {
  max-width: 850px;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  color: #fff !important;
  background: transparent !important;
  font-size: clamp(2.1rem, 5vw, 3.6rem) !important;
  font-weight: 850 !important;
  letter-spacing: -.045em;
  line-height: 1.08 !important;
}
.project-hero h1 span {
  display: block;
  color: #7fe4dc;
}
.project-hero .hero-subtitle {
  max-width: 760px;
  margin: 1.1rem 0 1.4rem;
  color: #d7e5f2;
  font-size: clamp(1rem, 2vw, 1.18rem);
}
.project-hero .hero-tags {
  display: flex;
  flex-wrap: wrap;
  gap: .55rem;
  margin: 0 0 1.8rem;
}
.project-hero .hero-tags span {
  padding: .35rem .75rem;
  border: 1px solid rgba(255,255,255,.19);
  border-radius: 999px;
  color: #eef8ff;
  background: rgba(255,255,255,.08);
  font-size: .78rem;
  font-weight: 650;
}
.project-hero .hero-meta {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: .75rem;
  max-width: 850px;
  margin: 0 0 1.5rem;
}
.project-hero .hero-meta div {
  padding: .8rem .95rem;
  border: 1px solid rgba(255,255,255,.13);
  border-radius: 13px;
  background: rgba(255,255,255,.065);
}
.project-hero .hero-meta small {
  display: block;
  margin-bottom: .18rem;
  color: #9eb9cf;
  font-size: .65rem;
  font-weight: 800;
  letter-spacing: .1em;
  text-transform: uppercase;
}
.project-hero .hero-meta strong {
  color: #fff;
  font-size: .91rem;
  font-weight: 700;
}
.project-hero .hero-links {
  display: flex;
  flex-wrap: wrap;
  gap: .7rem;
}
.project-hero .hero-links a {
  display: inline-flex;
  align-items: center;
  gap: .45rem;
  padding: .72rem 1rem;
  border: 1px solid rgba(255,255,255,.26);
  border-radius: 11px;
  color: #fff !important;
  background: rgba(255,255,255,.09);
  font-size: .87rem;
  font-weight: 750;
  text-decoration: none !important;
  transition: transform .18s ease, background .18s ease, border-color .18s ease;
}
.project-hero .hero-links a.primary {
  border-color: #7fe4dc;
  color: #09263b !important;
  background: #7fe4dc;
}
.project-hero .hero-links a:hover {
  transform: translateY(-2px);
  background: rgba(255,255,255,.17);
}
.project-hero .hero-links a.primary:hover { background: #a2f4ed; }

.quick-stats {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: .85rem;
  margin: 0 0 2.5rem;
}
.quick-stats .stat-card {
  padding: 1.05rem 1.15rem;
  border: 1px solid var(--sir-border);
  border-radius: 16px;
  background: var(--sir-surface);
  box-shadow: 0 7px 22px rgba(20,42,74,.045);
}
.quick-stats strong {
  display: block;
  color: var(--sir-navy);
  font-size: clamp(1.45rem, 3vw, 2rem);
  font-weight: 850;
  letter-spacing: -.04em;
  line-height: 1.2;
}
.quick-stats span {
  display: block;
  margin-top: .32rem;
  color: var(--sir-muted);
  font-size: .78rem;
  font-weight: 650;
}

.main-content h2, .markdown-body h2, h2 {
  margin: 3rem 0 1.1rem !important;
  padding: .9rem 1rem .9rem 1.15rem !important;
  border: 1px solid var(--sir-border) !important;
  border-left: 5px solid var(--sir-cyan) !important;
  border-radius: 0 14px 14px 0;
  color: var(--sir-navy) !important;
  background: linear-gradient(100deg, #fff 0%, #f8fbff 100%) !important;
  box-shadow: 0 5px 18px rgba(20,42,74,.035);
  font-size: clamp(1.35rem, 2.5vw, 1.75rem) !important;
  font-weight: 820 !important;
  letter-spacing: -.025em;
  line-height: 1.3 !important;
}
h3 {
  margin: 2rem 0 .8rem !important;
  padding-bottom: .45rem;
  border-bottom: 1px solid var(--sir-border);
  color: #1c4264 !important;
  font-size: 1.16rem !important;
  font-weight: 780 !important;
  letter-spacing: -.015em;
}
h4 { color: #245b73 !important; font-weight: 750 !important; }
p, li { color: #33445b; }
p { margin: .8rem 0 1rem; }
li { margin: .28rem 0; }
li::marker { color: #159caa; font-weight: 800; }
strong { color: #172f4b; }

/* Tables */
table {
  display: block;
  width: 100%;
  max-width: 100%;
  margin: 1.2rem 0 1.8rem;
  overflow-x: auto;
  border: 1px solid var(--sir-border) !important;
  border-collapse: separate !important;
  border-spacing: 0;
  border-radius: 14px;
  background: #fff;
  box-shadow: 0 8px 25px rgba(20,42,74,.055);
  font-size: .91rem;
}
thead { background: #122b49; }
th {
  padding: .82rem .9rem !important;
  border: 0 !important;
  color: #fff !important;
  background: #122b49 !important;
  font-size: .8rem;
  font-weight: 750;
  letter-spacing: .015em;
  text-align: left;
  white-space: nowrap;
}
td {
  padding: .72rem .9rem !important;
  border: 0 !important;
  border-bottom: 1px solid #edf1f6 !important;
  color: #31445c;
  vertical-align: middle;
  white-space: nowrap;
}
tbody tr:nth-child(even) { background: #f6f9fc; }
tbody tr:hover { background: #eaf7f7; }
tbody tr:last-child td { border-bottom: 0 !important; }

/* Images and captions */
p > img, img {
  display: block;
  max-width: 100%;
  height: auto;
  margin: 1.2rem auto;
  padding: .45rem;
  border: 1px solid var(--sir-border);
  border-radius: 17px;
  background: #fff;
  box-shadow: var(--sir-shadow);
}
p:has(> img) { margin: 1.6rem 0 .4rem; }

blockquote {
  margin: 1.2rem 0;
  padding: .85rem 1.15rem;
  border-left: 4px solid var(--sir-cyan) !important;
  border-radius: 0 12px 12px 0;
  color: #34516b;
  background: #eaf7f7;
}
blockquote p:last-child { margin-bottom: 0; }
hr {
  height: 1px;
  margin: 2.5rem 0;
  border: 0;
  background: linear-gradient(90deg, transparent, #cbd8e6, transparent);
}
a { color: #176f9b; text-decoration-thickness: 1px; text-underline-offset: 3px; }
a:hover { color: #0b8790; }
code {
  padding: .13rem .38rem;
  border: 1px solid #dce8f0;
  border-radius: 6px;
  color: #17566f !important;
  background: #edf5f8 !important;
  font-size: .88em;
}
pre {
  padding: 1rem 1.15rem !important;
  border: 1px solid #203e5d !important;
  border-radius: 13px !important;
  color: #e5f2ff !important;
  background: #10233f !important;
  box-shadow: var(--sir-shadow);
}
pre code { padding: 0; border: 0; color: inherit !important; background: transparent !important; }
mjx-container[display="true"] { max-width: 100%; overflow-x: auto; overflow-y: hidden; padding: .25rem 0; }

@media (max-width: 760px) {
  .main-content, .markdown-body { padding: 1rem .85rem 2.5rem !important; }
  .project-hero { padding: 1.65rem 1.25rem; border-radius: 19px; }
  .project-hero .hero-meta { grid-template-columns: 1fr 1fr; }
  .quick-stats { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: .6rem; }
  h2 { margin-top: 2.2rem !important; }
  table { font-size: .82rem; }
  th, td { padding: .62rem .7rem !important; }
}
@media (max-width: 420px) {
  .project-hero .hero-meta { grid-template-columns: 1fr; }
  .project-hero .hero-links a { width: 100%; justify-content: center; }
}
@media print {
  body { background: #fff !important; }
  .project-hero { color: #fff !important; box-shadow: none; break-inside: avoid; }
  .quick-stats .stat-card, table, img { box-shadow: none; }
  h2, h3 { break-after: avoid; }
}
</style>

<header class="project-hero">
  <div class="eyebrow"><span class="eyebrow-dot"></span> Proyecto semestral · Machine Learning I (23433)</div>
  <h1>Descubrimiento de Sistemas Dinámicos Continuos <span>mediante Machine Learning</span></h1>
  <p class="hero-subtitle">Aprendizaje de campos vectoriales continuos para estudiar y pronosticar la dinámica epidemiológica SIR de Chile durante 2020–2021.</p>
  <div class="hero-tags">
    <span>COVID-19 · Chile</span>
    <span>Modelo SIR</span>
    <span>Ridge &amp; KRR RBF</span>
    <span>Integración RK4</span>
  </div>
  <div class="hero-meta">
    <div><small>Institución</small><strong>Facultad de Ingeniería · UNA</strong></div>
    <div><small>Carrera</small><strong>Ingeniería Electrónica</strong></div>
    <div><small>Periodo académico</small><strong>2026.2</strong></div>
    <div><small>Asignatura</small><strong>Machine Learning I</strong></div>
    <div><small>Integrante</small><strong>Marcos Maldonado</strong></div>
    <div><small>Perfil</small><strong>@marcosm2137</strong></div>
  </div>
  <div class="hero-links">
    <a class="primary" href="https://github.com/marcosm2137/ML1-2026.2_MarcosMaldonado" target="_blank" rel="noopener">Ver repositorio <span aria-hidden="true">↗</span></a>
    <a href="https://github.com/marcosm2137/ML1-2026.2_MarcosMaldonado/blob/main/ProyectoFinal/proyectoFinal_ML.ipynb" target="_blank" rel="noopener">Abrir notebook <span aria-hidden="true">↗</span></a>
  </div>
</header>

<div class="quick-stats">
  <div class="stat-card"><strong>455</strong><span>observaciones diarias</span></div>
  <div class="stat-card"><strong>3</strong><span>compartimentos SIR</span></div>
  <div class="stat-card"><strong>80 / 20</strong><span>partición entrenamiento / prueba</span></div>
  <div class="stat-card"><strong>3 días</strong><span>horizonte de pronóstico documentado</span></div>
</div>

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

![Pronósticos SIR fuera de muestra](img/resultados_2d.png?v=20261128-2)

**Figura 2. Pronósticos móviles a tres días para los compartimentos S, I y R.** Se muestran las observaciones originales y suavizadas, las predicciones de Ridge y KRR RBF, la persistencia y el límite entre entrenamiento y prueba. Cada punto pronosticado corresponde a un origen real distinto; la secuencia de puntos no es una única trayectoria libre integrada desde marzo hasta mayo.

### 5.5 Reconstrucción en el espacio de fases SIR

![Pronósticos en el espacio de estados tridimensional](img/resultados_3d.png?v=20261128-2)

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
