# 📊 ConnectaTel | Análisis y segmentación de clientes

## 📌 Descripción del proyecto

Proyecto académico desarrollado como parte del programa de formación en Análisis de Datos de TripleTen, enfocado en el análisis del comportamiento de los clientes de una empresa de telecomunicaciones.

El proyecto integra técnicas de limpieza, transformación, análisis exploratorio, visualización de datos y segmentación de clientes para identificar oportunidades comerciales y generar recomendaciones estratégicas.

## 🎯 Objetivo

Analizar los patrones de consumo de los clientes de ConnectaTel, identificar segmentos según su edad y nivel de uso, detectar valores atípicos y generar recomendaciones orientadas a mejorar la oferta comercial y la fidelización de clientes.

## 📁 Datasets utilizados

Los datos fueron proporcionados por TripleTen con fines académicos.

| Dataset | Descripción |
|---|---|
| plans | Información sobre los planes, tarifas y beneficios. |
| users | Información demográfica y contractual de 4.000 usuarios. |
| usage | 40.000 registros de consumo de llamadas y mensajes. |

## 🛠️ Herramientas y tecnologías

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- GitHub

## 🔍 Metodología

1. Carga y exploración inicial de los datos.
2. Identificación de valores nulos, sentinels y fechas inconsistentes.
3. Limpieza y transformación de datos.
4. Integración y agregación de información por usuario.
5. Análisis de estadísticas descriptivas.
6. Visualización de distribuciones mediante histogramas y boxplots.
7. Identificación y tratamiento de outliers mediante el método IQR.
8. Feature Engineering y segmentación de clientes.
9. Elaboración de conclusiones y recomendaciones de negocio.

## 📈 Principales hallazgos

| Indicador | Resultado |
|---|---:|
| Total de clientes | 4.000 |
| Registros originales de consumo | 40.000 |
| Clientes del plan Básico | 64.88% |
| Clientes del plan Premium | 35.13% |
| Clientes de uso medio | 73.5% aprox. |
| Clientes de bajo uso | 19.5% aprox. |
| Clientes de alto uso | 7% aprox. |
| Clientes de 30 años o más | 81% aprox. |
| Mediana de edad | 48 años |
| Promedio de mensajes | 5.52 |
| Promedio de llamadas | 4.48 |
| Promedio de minutos de llamada | 22.84 |

Los porcentajes de segmentación son aproximaciones obtenidas de las visualizaciones.

Se identificaron valores atípicos en las variables de consumo, los cuales se conservaron debido a que podrían representar comportamientos reales de los clientes.

Adicionalmente, se identificó un usuario sin información de consumo, clasificado como **Sin datos de uso** para preservar la integridad de la información.

## 💡 Recomendaciones de negocio

- Evaluar oportunidades de migración del plan Básico al Premium según el consumo mensual y los beneficios contratados.
- Diseñar planes flexibles orientados a los diferentes niveles de consumo.
- Desarrollar estrategias de fidelización para los clientes de uso medio.
- Personalizar promociones y campañas comerciales.
- Incorporar información sobre el consumo de datos móviles en futuros análisis.
- Fortalecer los controles de calidad de datos.

## 🚀 Cómo reproducir el análisis

1. Descargar el notebook `ConnectaTel_Customer_Analysis.ipynb`.
2. Disponer de los tres datasets originales proporcionados por TripleTen.
3. Abrir el notebook en Jupyter Notebook, Google Colab o Visual Studio Code.
4. Instalar las librerías necesarias:

   `pip install pandas numpy matplotlib seaborn`

5. Verificar y ajustar las rutas de los datasets según el entorno de ejecución.
6. Ejecutar las celdas del notebook en orden.

Los datasets originales son necesarios para reproducir completamente el análisis.

## 📂 Archivo del proyecto

[Consultar el notebook de análisis](./ConnectaTel_Customer_Analysis.ipynb)

## 👩‍💻 Autora

**Carolina Rodríguez**

Analista de Datos en formación | Experiencia en gestión operativa, administración y servicio al cliente.

Proyecto académico desarrollado en TripleTen.
