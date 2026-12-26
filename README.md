# 📐 Análisis Numérico — Fourier, Variable Compleja y Laplace

**Material de la cursada: de las señales al dominio de la frecuencia y la resolución de EDOs.**

Notebooks de Jupyter con el desarrollo completo de los ejercicios de la guía — cada resultado analítico verificado numéricamente (cuadratura, aritmética exacta, Parseval y residuos) — con figuras interactivas, animaciones de convergencia y una sección final de notas de validación con las tolerancias logradas.

![Python](https://img.shields.io/badge/Python_3.13-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-4D77CF?logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?logo=python&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/JupyterLab-F37626?logo=jupyter&logoColor=white)

---

## 📖 Resumen de la teoría

La cursada sigue un mismo hilo: **transformar una señal o un sistema a un dominio donde el problema se resuelve con álgebra, y volver del dominio transformado al original.**

1. **Análisis de Fourier (notebook 1)** — toda señal periódica se descompone en armónicos: series de Fourier con coeficientes de Euler, sumas parciales y convergencia (criterio de Dirichlet y fenómeno de Gibbs), identificación directa de coeficientes, síntesis desde espectros discretos y desarrollos de medio rango. Después se pasa a la transformada de Fourier en convención simétrica unitaria y sus propiedades operacionales (linealidad, escala, traslaciones, modulación, derivación). La calidad del ajuste se mide con el teorema de Parseval y la velocidad de decaimiento de los coeficientes (pendientes $N^{-1/2}$ y $N^{-3/2}$ en log-log).
2. **Variable compleja (notebook 2)** — el lenguaje que sostiene las dos transformadas: estructura algebraica y geométrica de $\mathbb{C}$ (forma binómica, polar, raíces $n$-ésimas), analiticidad y ecuaciones de Cauchy-Riemann, funciones armónicas y conjugadas, transformaciones del plano (lineales, inversión $1/z$, potencias $z^2$, conformidad) e integración sobre contornos: Cauchy-Goursat, fórmula integral de Cauchy, independencia del camino y teorema de los residuos.
3. **Transformada de Laplace (notebook 3)** — las EDO se vuelven ecuaciones algebraicas: transformada desde la integral de definición (escalón y pulso → impulso), teoremas del valor inicial y final con sus condiciones de validez, tabla de pares elementales, fracciones simples y respuesta temporal $y(t)$ de EDOs de segundo orden. Polos y ceros en el plano $s$ con su región de convergencia y estabilidad, y la superficie $|Y(s)|$ explorada de forma interactiva.

La regla de oro del repositorio: **ningún resultado se da por bueno sin verificación numérica** — cada forma cerrada se contrasta contra su propia integral (cuadratura trapecial), contra identidades exactas, contra el teorema de los residuos o contra la EDO que la generó, con errores del orden de $10^{-12}$ a $10^{-4}$ según el método.

---

## ✨ ¿Qué hay acá?

Cada notebook sigue la misma estructura: marco teórico, ejercicios con **Enunciado → Datos necesarios → Supuestos → Resolución → Lectura de las figuras**, y cierre con **Notas de validación** (tolerancias alcanzadas ejercicio por ejercicio).

| Notebook | Tema |
|---|---|
| `01-analisis-fourier.ipynb` | 🌊 Series y transformada de Fourier: espectros, Gibbs, Parseval y convergencia |
| `02-analisis-variable-compleja.ipynb` | 🌀 Planos complejos, Cauchy-Riemann, mapeos conformes e integración de contorno |
| `03-transformada-laplace.ipynb` | 📈 Laplace: resolución algebraica de EDOs, polos, estabilidad y valor inicial/final |

---

## 🚀 Puesta en marcha

Requisitos: **Python 3.11+** (el entorno del repo usa 3.13).

```bash
# 1. Crear y activar el entorno virtual
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux / macOS

# 2. Instalar dependencias
pip install -r requirements.txt

# 3. Abrir JupyterLab y ejecutar cualquier notebook
jupyter lab
```

Cada notebook es autocontenido: se ejecuta de arriba a abajo (*Run All*) y genera todas sus figuras, superficies interactivas y animaciones.

---

## 📌 Convenciones

- **Verificación numérica**: ninguna fórmula se da por buena sin contrastarla — cuadratura numérica contra la definición integral, aritmética compleja exacta, Parseval, residuos y verificación de la EDO original.
- **Tolerancias documentadas**: cada notebook termina con una sección *Notas de validación* que registra el error alcanzado en cada ejercicio (típicamente $<10^{-6}$, con identidades exactas a $10^{-12}$).
- **Figuras**: Matplotlib para estáticas, Plotly para superficies y síntesis interactivas, animaciones para convergencia de sumas parciales y del pulso al impulso.
- **Aritmética reproducible**: los períodos y coeficientes racionales se verifican con aritmética racional exacta (`fractions`), no con flotantes.