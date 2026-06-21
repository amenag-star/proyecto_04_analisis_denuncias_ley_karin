# Proyecto 04: Análisis de Denuncias Ley Karin en Chile

## Descripción del proyecto

Este proyecto analiza información pública relacionada con denuncias asociadas a la Ley Karin en Chile, utilizando herramientas de Data Science para transformar reportes oficiales en bases estructuradas, indicadores y visualizaciones.

El análisis se enfoca en denuncias ingresadas ante la Dirección del Trabajo desde la entrada en vigencia de la Ley Karin, considerando información publicada en informes oficiales con cortes a diciembre de 2024 y junio de 2025.

El objetivo es aportar una mirada analítica desde la prevención de riesgos, la salud ocupacional, la gestión laboral y los riesgos psicosociales.

---

## Contexto

La Ley Karin fortalece la prevención, investigación y sanción del acoso laboral, acoso sexual y violencia en el trabajo.

Desde una mirada preventiva, esta normativa se relaciona directamente con la gestión de riesgos psicosociales, la actualización de protocolos internos, la existencia de canales de denuncia, la investigación oportuna y la adopción de medidas de resguardo.

Este proyecto busca demostrar cómo la información pública contenida en informes institucionales puede transformarse en indicadores útiles para apoyar la toma de decisiones.

---

## Objetivo general

Analizar denuncias asociadas a Ley Karin en Chile mediante herramientas de Data Science, utilizando fuentes oficiales para construir indicadores descriptivos sobre volumen de denuncias, clasificación, canales de ingreso, sexo denunciante, materias denunciadas, fiscalizaciones y sanciones.

---

## Objetivos específicos

* Identificar fuentes oficiales relacionadas con denuncias Ley Karin.
* Extraer texto desde informes PDF.
* Buscar palabras clave relevantes dentro de los documentos.
* Identificar páginas con cifras útiles para análisis.
* Reconstruir manualmente tablas estructuradas desde reportes oficiales.
* Exportar bases procesadas en formato CSV.
* Generar visualizaciones descriptivas.
* Elaborar una interpretación preventiva y ejecutiva de los resultados.

---

## Fuentes de información

Las fuentes utilizadas corresponden principalmente a informes oficiales de la Dirección del Trabajo.

También se considera como fuente complementaria la información pública de SUSESO relacionada con Ley Karin, riesgos psicosociales y medidas de resguardo.

Los documentos originales en PDF no se incluyen directamente en el repositorio, pero el proyecto conserva una estructura para registrar las fuentes revisadas.

---

## Estructura del proyecto

```text
proyecto_04_analisis_denuncias_ley_karin/
│
├── data/
│   ├── raw/
│   │   └── README.md
│   └── processed/
│
├── docs/
│
├── notebooks/
│   └── 01_analisis_denuncias_ley_karin.ipynb
│
├── outputs/
│   ├── graficos/
│   └── reportes/
│
├── .gitignore
├── README.md
└── requirements.txt
```

---

## Herramientas utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Jupyter Notebook
* pypdf
* Git / GitHub

---

## Metodología

El desarrollo del proyecto siguió las siguientes etapas:

1. Creación de estructura del proyecto.
2. Inventario de documentos oficiales disponibles.
3. Lectura de archivos PDF mediante Python.
4. Extracción de texto por página.
5. Búsqueda de palabras clave.
6. Identificación de páginas relevantes.
7. Reconstrucción de tablas estructuradas.
8. Exportación de reportes en CSV.
9. Generación de gráficos.
10. Interpretación preventiva y ejecutiva.

---

## Indicadores analizados

El proyecto considera indicadores como:

* Solicitudes o denuncias recibidas.
* Denuncias clasificadas o preclasificadas como Ley Karin.
* Denuncias no clasificadas como Ley Karin.
* Denuncias pendientes de clasificación.
* Denuncias en tramitación.
* Investigaciones terminadas.
* Vulneraciones constatadas y no constatadas.
* Canales de ingreso.
* Sexo de la persona denunciante.
* Materias denunciadas.
* Fiscalizaciones realizadas.
* Fiscalizaciones con multas.
* Materias sancionadas.
* Monto recaudado por multas.

---

## Resultados principales

### Corte diciembre 2024

Al corte del 31 de diciembre de 2024, la Dirección del Trabajo registró:

* 21.864 solicitudes de denuncias.
* 9.151 solicitudes clasificadas como Ley Karin.
* 7.679 solicitudes no clasificadas como Ley Karin.
* 5.034 solicitudes pendientes de clasificación.
* 3.804 denuncias en etapa de tramitación.
* 326 fiscalizaciones relacionadas con Ley Karin.
* 228 fiscalizaciones con multas.
* 323 materias sancionadas.
* $707.012.346 recaudados por multas.

En relación con el sexo de las personas denunciantes en denuncias ingresadas a tramitación, las mujeres representaron el 67,8% de los casos.

---

### Corte junio 2025

Al corte del 30 de junio de 2025, la Dirección del Trabajo registró:

* 44.212 denuncias recibidas.
* 18.367 denuncias preclasificadas como Ley Karin.
* 17.980 denuncias no clasificadas como Ley Karin.
* 7.865 denuncias pendientes de preclasificación.
* 7.798 denuncias en tramitación.
* 3.513 investigaciones terminadas.
* 747 vulneraciones constatadas.
* 2.766 vulneraciones no constatadas.

Respecto de las denuncias aprobadas jurídicamente:

* Mujeres: 5.176 casos, equivalentes al 66,4%.
* Hombres: 2.449 casos, equivalentes al 31,4%.
* No declarado: 173 casos, equivalentes al 2,2%.

Respecto de las materias denunciadas:

* Acoso laboral: 6.820 casos, equivalentes al 87,5%.
* Acoso sexual: 476 casos, equivalentes al 6,1%.
* Violencia en el trabajo: 502 casos, equivalentes al 6,4%.

En materia de fiscalización:

* 2.117 fiscalizaciones realizadas.
* 933 fiscalizaciones con multas.
* 993 materias sancionadas.
* $2.256.341.284 recaudados por multas.

---

## Hallazgos principales

Los principales hallazgos del análisis son:

* La Ley Karin generó una alta demanda institucional desde su entrada en vigencia.
* Solo una parte de las denuncias ingresadas es finalmente clasificada o preclasificada como Ley Karin.
* La proporción de denuncias Ley Karin se mantiene cercana al 42% en los cortes analizados.
* Las mujeres concentran la mayor proporción de denuncias aprobadas jurídicamente.
* El acoso laboral es la materia predominante dentro de las denuncias aprobadas jurídicamente.
* Los canales web y presencial concentran la mayor cantidad de denuncias recibidas.
* La Dirección del Trabajo registra fiscalizaciones, multas y materias sancionadas asociadas al cumplimiento de la normativa.
* La información pública disponible permite construir indicadores útiles, aunque requiere trabajo de extracción y estructuración.

---

## Visualizaciones generadas

El proyecto genera gráficos como:

* Clasificación de solicitudes Ley Karin.
* Evolución mensual de denuncias por canal de ingreso.
* Total de denuncias por canal.
* Denuncias por sexo.
* Materias denunciadas.
* Fiscalizaciones y sanciones.
* Monto recaudado por multas.
* Comparación entre cortes oficiales.
* Indicadores seleccionados Ley Karin.

Los gráficos se exportan en:

```text
outputs/graficos/
```

---

## Reportes generados

Las bases estructuradas y reportes CSV se exportan en:

```text
outputs/reportes/
```

Entre los archivos generados se incluyen:

* Inventario de fuentes documentales.
* Texto extraído desde PDF.
* Búsqueda de palabras clave.
* Páginas relevantes.
* Resumen de solicitudes Ley Karin.
* Etapas de tramitación.
* Denuncias por sexo.
* Materias denunciadas.
* Canales de ingreso.
* Fiscalizaciones y multas.
* Hallazgos principales.
* Inventario final de archivos generados.

---

## Limitaciones del análisis

Este proyecto presenta algunas limitaciones:

* Los datos fueron reconstruidos desde informes oficiales en PDF.
* No se contó con una base abierta de registros individuales.
* Los cortes analizados son acumulados y no equivalen a años calendario completos.
* Algunas cifras pueden variar entre informes por criterios metodológicos o fechas de corte.
* El análisis es descriptivo y no permite establecer causalidad.
* No se dispone de todas las variables deseables, como región, rubro, comuna, ocupación o tamaño de empresa para todas las dimensiones.

---

## Conclusión

El análisis de denuncias asociadas a Ley Karin muestra una alta demanda institucional desde la entrada en vigencia de la normativa.

Entre agosto de 2024 y junio de 2025, la Dirección del Trabajo recibió más de 44 mil denuncias asociadas a Ley Karin. De ellas, el 42% fue preclasificado bajo este marco.

Desde la mirada de prevención de riesgos y salud ocupacional, los resultados refuerzan la importancia de fortalecer la gestión de riesgos psicosociales, los protocolos internos, los canales de denuncia, la capacitación y la investigación oportuna en las organizaciones.

Este proyecto demuestra cómo herramientas de Data Science pueden transformar información pública institucional en indicadores útiles para la gestión preventiva, laboral y organizacional.

---

## Próximos pasos

Como continuidad del proyecto, se propone:

* Incorporar nuevos informes oficiales.
* Buscar bases abiertas complementarias.
* Analizar variables por región, sector económico o tamaño de empresa si están disponibles.
* Construir un dashboard interactivo en Tableau, Power BI o Streamlit.
* Automatizar la extracción de tablas desde PDF.
* Incorporar medidas de resguardo reportadas por SUSESO.
* Analizar evolución de sanciones y fiscalizaciones.
* Comparar con indicadores de riesgos psicosociales y salud laboral.
