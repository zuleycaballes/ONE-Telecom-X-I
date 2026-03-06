# Análisis de Evasión de Clientes (Churn) – Telecom X

## Descripción del Proyecto

Este proyecto tiene como objetivo analizar la evasión de clientes (**churn**) en Telecom X utilizando técnicas de **análisis exploratorio de datos**. La 
cancelación de clientes representa un problema importante para las empresas de telecomunicaciones, ya que implica pérdida de ingresos y reducción en la base de 
usuarios.

El propósito de este análisis es identificar patrones en los datos que permitan comprender qué factores están asociados con la cancelación del servicio. A partir de 
estos hallazgos, es posible generar insights que ayuden a mejorar las estrategias de **retención de clientes**.

El análisis fue realizado utilizando **Python**, junto con las bibliotecas **Pandas, Matplotlib y Seaborn**, dentro de un **Jupyter Notebook**.

---

## Contenido

- [Descripción del Proyecto](#descripción-del-proyecto)
- [Dataset](#dataset)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Ejemplos de Gráficos e Insights](#ejemplos-de-gráficos-e-insights)
- [Cómo Ejecutar el Proyecto](#cómo-ejecutar-el-proyecto)
- [Tecnologías Utilizadas](#tecnologías-utilizadas)
- [Autor](#autor)

---

## Dataset

El dataset utilizado contiene información sobre clientes de Telecom X, incluyendo variables demográficas, tipo de servicio contratado y estado de evasión del cliente.

Algunas de las variables más relevantes incluyen:

- Tipo de contrato
- Método de pago
- Tiempo como cliente
- Cargos mensuales
- Servicio de internet
- Estado de churn

Estos datos fueron utilizados para explorar patrones que puedan explicar por qué algunos clientes deciden cancelar el servicio.

---

## Estructura del Proyecto

El proyecto está organizado de la siguiente manera:

```
ONE-Telecom-X-I
│
├── TelecomX_Analisis.ipynb   # Notebook con todo el análisis
└── README.md                 # Documentación del proyecto
```


El notebook contiene las siguientes secciones principales:

- Importación de datos
- Limpieza y tratamiento de datos
- Transformación de variables
- Análisis exploratorio de datos
- Visualizaciones de churn
- Análisis de correlación
- Conclusiones y recomendaciones

---

## Ejemplos de Gráficos e Insights

Durante el análisis se generaron diferentes visualizaciones para identificar patrones de evasión en los clientes.

Algunos de los insights obtenidos incluyen:

- Los clientes con contratos **Month-to-month** presentan una mayor probabilidad de cancelar el servicio.
- Los clientes que utilizan **Electronic check** como método de pago muestran mayores tasas de evasión.
- Los clientes que cancelan el servicio tienden a tener **menos tiempo con la empresa**.
- Los **cargos mensuales más altos** pueden estar asociados con una mayor probabilidad de churn.

Estos resultados ayudan a comprender qué factores influyen en la cancelación del servicio.

---

## Cómo Ejecutar el Proyecto

Para ejecutar el análisis en tu entorno local:

### 1. Instalar dependencias

```bash
pip install pandas matplotlib seaborn
```

### 2. Abrir el notebook

Abrir el archivo 

`TelecomX_Analisis.ipynb`

y ejecutar las celdas en orden.

---

## Tecnologías Utilizadas

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Autor

Proyecto realizado por **Zuleyca Guadalupe Balles Soto**.
Estudiante de Ingeniería en Tecnologías Computacionales.
