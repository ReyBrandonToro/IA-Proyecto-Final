# IA Proyecto Final - Machine Learning Transacciones Financieras

## Descripción General

Aplicación web desarrollada con Streamlit que integra tres modelos de Machine Learning pre-entrenados para análisis y predicción de transacciones financieras. La aplicación permite:

- **Predecir montos totales** (Regresión)
- **Clasificar el nivel de transacciones** en categorías (Bajo, Medio, Alto)
- **Segmentar transacciones** mediante clustering
- **Visualizar cuadernos Jupyter** con el análisis y desarrollo de cada modelo

## Dataset

**Fuente**: [Datos Abiertos Colombia - Transacciones a través de los canales de distribución](https://www.datos.gov.co/Econom-a-y-Finanzas/Transacciones-a-trav-s-de-los-canales-de-distribuc/996e-ntid)

**Descripción**: Dataset de transacciones financieras con información sobre:
- Tipo de entidad bancaria
- Código de entidad
- Sub-cuenta
- Canal de distribución (Unidad de Captura)
- Concepto de la transacción
- Monto total (TOTAL)

## Estructura del Proyecto

```
IA-Proyecto-Final/
├── app.py                          # Aplicación principal Streamlit
├── requirements.txt                # Dependencias del proyecto
├── README.md                       # Este archivo
├── .gitignore                      # Configuración de Git
│
├── Modules/                        # Módulos de Python
│   ├── __init__.py
│   ├── clasificacion.py            # Módulo de clasificación
│   ├── clustering.py               # Módulo de clustering
│   └── regresion.py                # Módulo de regresión
│
├── Models/                         # Modelos pre-entrenados
│   ├── regresion/
│   │   ├── modelo_regresion_lineal.pkl
│   │   ├── modelo_arbol_decision.pkl
│   │   ├── modelo_random_forest.pkl
│   │   ├── modelo_knn.pkl
│   │   ├── modelo_svr.pkl
│   │   ├── escalador.pkl
│   │   └── columnas_modelo.pkl
│   ├── clasificacion/
│   │   ├── modelo_clasificacion_transacciones.joblib
│   │   └── label_encoder.joblib
│   └── clustering/
│       ├── kmeans_model.joblib
│       ├── pca_model.joblib
│       ├── scaler.joblib
│       └── model_columns.joblib
│
└── Notebooks/                      # Cuadernos Jupyter (visualización)
    ├── Proyecto final Regresion.ipynb
    ├── Proyecto final clasificación.ipynb
    └── Proyecto final clustering.ipynb
```

## Módulos del Proyecto

### 1. Módulo de Regresión

**Objetivo**: Predecir el monto total (TOTAL) de una transacción

**Modelos disponibles**:
- Regresión Lineal
- Árbol de Decisión
- Random Forest
- K-Nearest Neighbors (KNN)
- Support Vector Regression (SVR)

**Variables de entrada**:
- TIPOENTIDAD (selector)
- CODIGOENTIDAD (selector)
- SUBCUENTA (numérico)
- NOMBRE_UNIDAD_DE_CAPTURA (selector)
- CONCEPTO (selector)

**Salida**: Predicción del monto TOTAL formateado con separadores de miles

### 2. Módulo de Clasificación

**Objetivo**: Clasificar el nivel de una transacción

**Clases de salida**:
- **Bajo**: Transacciones de bajo volumen
- **Medio**: Transacciones de volumen medio
- **Alto**: Transacciones de alto volumen

**Variables de entrada**: Idénticas al módulo de regresión

**Salida**: Categoría de nivel (Bajo, Medio, Alto)

### 3. Módulo de Clustering

**Objetivo**: Segmentar transacciones en grupos con características similares

**Algoritmo**: K-Means con reducción de dimensionalidad (PCA)

**Variables de entrada**: Idénticas al módulo de regresión (sin variable objetivo)

**Salida**: Número de clúster asignado (0, 1, 2, ...)

## Requisitos Técnicos

- Python 3.8+
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- Joblib
- Matplotlib
- Seaborn

Ver `requirements.txt` para versiones específicas.

## Instalación y Configuración

### 1. Clonar el repositorio

```bash
git clone <repository-url>
cd IA-Proyecto-Final
```

### 2. Crear entorno virtual (recomendado)

```bash
# En Windows
python -m venv venv
venv\Scripts\activate

# En macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Instalar dependencias

```bash
pip install -r requirements.txt
```

## Uso de la Aplicación

### Ejecutar la aplicación

```bash
streamlit run app.py
```

La aplicación se abrirá en `http://localhost:8501`

### Flujo de uso

1. **Seleccionar módulo** desde la barra lateral:
   - Regresión
   - Clasificación
   - Clustering

2. **Ingresar datos**:
   - Completar el formulario con los valores de entrada
   - Los selectores muestran las opciones disponibles en los datos originales

3. **Realizar predicción/segmentación**:
   - Hacer clic en el botón "Predecir"
   - Ver resultados formateados

4. **Visualizar cuadernos**:
   - Opción para ver el notebook original de cada modelo

## Preprocesamiento de Datos

Todos los modelos aplican el mismo preprocesamiento:

1. **One-Hot Encoding**: Conversión de variables categóricas a numéricas
2. **Escalado**: Normalización usando StandardScaler (regresión/clustering) o según el modelo
3. **Reducción de dimensionalidad**: PCA solo para clustering

Los archivos de configuración del preprocesamiento se encuentran en cada carpeta de modelos:
- `columnas_modelo.pkl`: Columnas generadas en el one-hot encoding
- `escalador.pkl`: Escalador entrenado
- `pca_model.joblib`: Modelo PCA (solo clustering)

## Manejo de Errores

La aplicación incluye:
- Validación de existencia de archivos de modelos
- Mensajes claros en caso de archivos faltantes
- Validación de datos de entrada
- Manejo de excepciones en predicciones

## Características Técnicas

- **Arquitectura modular**: Código desacoplado y reutilizable
- **Gestión de caché**: Streamlit cache para optimizar carga de modelos
- **Interfaz amigable**: Formularios dinámicos según el módulo
- **Visualización de datos**: Opciones para explorar cuadernos originales

## Notas Importantes

- Los modelos **no se reentrenan** en la aplicación
- Los cuadernos Jupyter se muestran como **visualización de solo lectura**
- Todos los datos de entrada deben corresponder a valores presentes en el dataset original
- La aplicación maneja automáticamente el preprocesamiento requerido

## Autor

Proyecto Final de Machine Learning - [Tu nombre/equipo]

## Licencia

[Especificar licencia]

---

Para más información sobre los modelos específicos, consulta los cuadernos Jupyter en la carpeta `Notebooks/`.
