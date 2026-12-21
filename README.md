# Esperanza de vida, natalidad y crecimiento de la población en Europa (1950-2023)

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/adrian-garrote/esperanza-vida-europa/blob/main/esperanza_vida_europa.ipynb)

¿Cómo ha evolucionado la esperanza de vida en Europa entre 1950 y 2023, y se asocia con la natalidad y con el crecimiento de la población?

Proceso ETL completo y análisis exploratorio en Python, con 49 países europeos y 74 años de datos.

![Evolución de la esperanza de vida en Europa](img/evolucion_esperanza_vida.png)

## Resultados principales

- La esperanza de vida media de los países europeos pasó de 63,4 años en 1950 a 80,4 en 2023.
- Entre 2019 y 2021, con la COVID-19, 46 de los 49 países perdieron esperanza de vida (1,3 años de media).
- En 2023, 8 países seguían por debajo de su nivel de 2019.
- En 2023, la esperanza de vida se asocia de forma moderada con el crecimiento de la población desde 1950 (Spearman +0,62) y no se asocia con la natalidad (−0,01). En 1950 esa relación con la natalidad era fuerte y negativa (−0,70).

Las medias son de países, sin ponderar por población. Las asociaciones encontradas no implican causalidad.

## Proceso

1. **Extracción:** cuatro tablas CSV leídas desde su URL (población, esperanza de vida, natalidad y regiones de la ONU).
2. **Limpieza:** eliminación de agregados (continentes, grupos de renta), tipos de datos y control de nulos, duplicados y atípicos.
3. **Unión:** cruce con las regiones de la ONU, validado con `validate` e `indicator`. Tabla final de 3.626 filas (49 países × 74 años).
4. **Análisis:** estadística descriptiva, evolución por décadas, correlación de Spearman y comparación antes y después de la COVID-19.
5. **Visualización:** ocho gráficos con Matplotlib y Seaborn.

## Contenido

| Archivo | Descripción |
|---|---|
| `esperanza_vida_europa.ipynb` | Cuaderno con el código, los resultados y su interpretación |
| `informe.pdf` | Informe con las conclusiones |
| `img/` | Gráficos usados en esta página |

## Cómo ejecutarlo

Pulsa el botón de Colab de arriba y elige **Entorno de ejecución > Ejecutar todo**. Los datos se descargan solos.

En local necesitas Python 3 y estas librerías:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

## Datos

- **Población, esperanza de vida y natalidad:** ONU, World Population Prospects 2024 (CC BY 3.0 IGO), procesados por [Our World in Data](https://ourworldindata.org) (CC BY).
- **Regiones:** clasificación M49 de la ONU, a través de Our World in Data.

Datos descargados el 9 de diciembre de 2026.

## Autor

Adrián Garrote. Trabajo realizado en el Máster en Data Science de la Universidad Camilo José Cela (asignatura Preparación y transformación de datos, 2026).
