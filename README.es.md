[English](README.md) · **Español**

# Costos y requisitos de los préstamos personales en Argentina según entidad y tipo de cliente

*Análisis exploratorio de las ofertas de préstamos personales publicadas por el Banco Central de la República Argentina (BCRA).*
*Proyecto final de Introducción a la Ciencia de Datos (Universidad del Gran Rosario, 2026), aprobado.*

## Pregunta

¿Cómo varían el costo (TEA y CFT) y los requisitos de los préstamos personales según la entidad y el tipo de cliente?

Es una pregunta **descriptiva**: el objetivo es mostrar en qué se diferencian las ofertas, no probar causas.

## Datos

- **Fuente:** BCRA, dataset de ofertas de préstamos personales (`prestamos_crudo.csv`, 2.351 filas).
- **Columnas principales:**
  - **TEA:** tasa efectiva anual.
  - **CFT:** costo financiero total, que es la tasa más gastos e impuestos.
  - **Beneficiario:** el tipo de cliente.
  - **Condiciones:** plazo máximo, monto máximo, ingreso mínimo y edad máxima.

## Limpieza de datos (2.351 → 1.881 filas)

| Paso | Filas eliminadas |
|---|---|
| Duplicados | 98 |
| Que no están en pesos | 20 |
| Que no son de 2026 | 309 |
| Sin datos clave | 2 |
| TEA o CFT igual a 0 | 17 |
| CFT menor que la TEA (inconsistente) | 24 |

- Se eliminó la columna "Más información", que estaba casi toda vacía.
- Se creó la columna `TEA_extrema`, que marca los valores atípicos con la regla del IQR (límite Q3 + 1,5·IQR = 785 %). Marca 181 ofertas. No se borraron: quedan marcadas.

Resultado: `prestamos_limpio.csv`.

## Resultados principales

- **Las tasas son altas y asimétricas.** La TEA mediana es 183,9 % y el CFT mediano es 227,6 %. Algunas entidades llegan a valores extremos, con un máximo de 7.761 %. Por esa asimetría se usa la **mediana** y no el promedio.
- **El tipo de cliente importa.** La TEA mediana de cada tipo de cliente:

  | Tipo de cliente | TEA mediana |
  |---|---|
  | Cobra el sueldo en la entidad | 106,5 % |
  | Ya tiene cuenta en la entidad | 125,2 % |
  | Monotributistas | 151,8 % |
  | Empleados en relación de dependencia (privados) | 221,7 % |
  | Ofertas para todos los beneficiarios | 307,8 % |

- **A mayor plazo y mayor monto, menor tasa.** La correlación de Spearman con la TEA es −0,52 tanto para el plazo como para el monto.
- **TEA y CFT se mueven juntas.** Su correlación de Spearman es 0,97.

Los gráficos (histograma, boxplot por tipo de cliente y barras por plazo) están en el notebook y en `diapositivas.pdf`.

## Herramienta interactiva

`comparador.html` es un comparador de préstamos hecho con los datos limpios. **[Probalo online](https://tomasmerello21-code.github.io/prestamos-bcra-argentina/comparador.html).** Ingresás el monto, el plazo, la edad y el tipo de trabajo, y te muestra la oferta más barata de cada entidad, la cuota mensual (sistema francés) y dónde queda esa oferta respecto del mercado.

## Limitaciones

- Los datos muestran las tasas **máximas** que publica cada entidad, no lo que le darían a una persona en particular.
- Algunas ofertas (mutuales, cooperativas) probablemente exigen ser socio, y el dataset no lo indica.
- 13 ofertas tienen una TEA menor al 15 %, que seguramente es una tasa mensual cargada por error. El comparador las excluye.

## Herramientas

Python (pandas, matplotlib, seaborn) en Google Colab, más HTML y JavaScript para el comparador.

## Archivos

| Archivo | Qué es |
|---|---|
| `analisis.ipynb` | Notebook completo: limpieza, análisis exploratorio y gráficos |
| `prestamos_crudo.csv` | Dataset crudo |
| `prestamos_limpio.csv` | Dataset limpio |
| `comparador.html` | Comparador interactivo de préstamos |
| `diapositivas.pdf` | Diapositivas de la presentación |

---
Autor: Tomás Merello · Estudiante de Ciencia de Datos, UGR
