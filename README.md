# 🚀 Prefect Learning Labs

[![Prefect](https://img.shields.io/badge/Prefect-2.0+-blue.svg)](https://www.prefect.io/)
[![Python](https://img.shields.io/badge/Python-3.8+-yellow.svg)](https://www.python.org/)
[![Polars](https://img.shields.io/badge/Polars-Fast__DataFrames-red.svg)](https://pola.rs/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Una colección de ejercicios prácticos que documentan mi journey de aprendizaje con Prefect, desde conceptos fundamentales hasta técnicas avanzadas de orchestration con procesamiento eficiente de datos.

## 📚 Mi Progreso de Aprendizaje

Este repositorio muestra mi evolución desde los conceptos básicos de Prefect hasta la implementación de pipelines ETL complejos con procesamiento lazy y optimización de memoria.

## 🏗️ Estructura del Repositorio

### 🔰 **01 - Conceptos Fundamentales**

| Ejercicio                   | Descripción                       | Habilidades Practicadas          |
|-----------------------------|-----------------------------------|----------------------------------|
| **`calcular-promedio`**     | Cálculo básico de promedios       | Tasks, Flows, parámetros         | 
| **`filtrar-numeros-pares`** | Filtrado y procesamiento de datos | TOML config, logging, type hints |
| **`reintentos`**            | Mecanismos de resiliencia         | Retry mechanisms, error handling |

### ⚡ **02 - Conceptos Intermedios**

| Ejercicio                       | Descripción                     | Tecnologías Integradas            |
|---------------------------------|---------------------------------|-----------------------------------|
| **`filtrar-agregaciones-lazy`** | ETL con filtrado y agregaciones | Polars LazyFrame, streaming       |
| **`join-lazy`**                 | Unión optimizada de datasets    | Joins eficientes, dataclasses     |
| **`normalizacion-lazy`**        | Normalización con Min-Max       | Normalización, procesamiento lazy |

## 🎯 Habilidades y Tecnologías Dominadas

### 🐍 **Python & Buenas Prácticas**
```python
# Type hints profesionales
def extract_data(self) -> Union[pl.LazyFrame, List[pl.LazyFrame]]:

# Manejo robusto de errores
@task(retries=3, retry_delay_seconds=5)

# Logging estructurado
logger.info(f'Se procesaron {count} registros exitosamente')
```

### 🔄 **Prefect & Workflow Orchestration**

- Tasks y Flows modulares y reutilizables
- Retry mechanisms con configuración granular
- Parameter validation y type checking
- Flow naming y organización profesional
- Dependency management entre tasks

### 📊 **Polars & Procesamiento Eficiente**

- LazyFrame para procesamiento optimizado
- Streaming processing para datasets grandes
- Agregaciones complejas con sintaxis expresiva
- Joins optimizados con diferentes estrategias
- Normalización de datos (Min-Max, Standard)

### ⚙️ **Configuración & DevOps**

- Configuración con TOML para flexibilidad
- Logging profesional con rotación de archivos
- Manejo de paths con pathlib
- Validación de archivos y formatos
- Error handling comprehensivo

## 🚀 Ejemplos de Código

### 🔰 **Concepto Fundamental: Tasks con Retry**

```python
@task(retries=3, retry_delay_seconds=5)
def procesar_datos(self, datos: Dict[str, Any]) -> pl.LazyFrame:
    """
    Task con mecanismo de reintentos automáticos
    para manejar fallos temporales
    """
    if not datos:
        logger.error('No hay datos para procesar')
        raise ValueError('No hay datos para procesar')
    
    return pl.scan_csv(datos['input_path'])
```

### ⚡ **Concepto Intermedio: ETL Lazy con Agregaciones**

```python
def data_filter(self, df: pl.LazyFrame) -> pl.LazyFrame:
    """
    Pipeline lazy con filtrado y agregaciones
    optimizado para grandes volúmenes de datos
    """
    df_lazy = (
        df
        .filter(pl.col('age') > 30)
        .group_by('city')
        .agg(pl.sum('age').alias('total_age'))
    )
    logger.info('ETL lazy ejecutado exitosamente')
    return df_lazy
```

## 📦 Instalación y Uso

### **Requisitos**

```bash 
# requirements.txt
prefect>=2.0.0
polars>=0.19.0
pydantic>=2.0.0
tomli>=2.0.0

```

### **Ejecutar un Ejercicio**
```bash 
# Clonar el repositorio
git clone https://github.com/sm7ss/prefect-learning-labs.git
cd prefect-learning-labs

# Instalar dependencias
pip install -r requirements.txt

# Ejecutar pipeline de números pares
cd 01-fundamental-concepts/filtrar-numeros-pares
python -c "
from NumerosPares import FiltrarPares
pipeline = FiltrarPares('config.toml')
pipeline.Pipeline(archivo_salida='resultado.toml', ordenar=True)
"
```

## 🛠 Tecnologías Utilizadas

| Tecnología  | Versión  | Propósito                     |
|-------------|----------|-------------------------------|
| **Prefect** | 2.0+	 |Orchestration de workflows     |
| **Polars**  | 0.19+	 | Procesamiento rápido de datos |
| **Python**  | 3.8+	 | Lenguaje base con type hint   |
| **TOML**	  |  -	     | Configuración legible         |
| **Logging** | Standard |Monitoreo y debugging          |

## 📈 Casos de Uso Implementados

### 📊 **Procesamiento de Datos**

- Filtrado y transformación de datasets
- Agregaciones por múltiples dimensiones
- Normalización y estandarización

### 🔄 **ETL Optimizados**

- Pipelines con evaluación perezosa
- Joins entre múltiples fuentes de datos
- Procesamiento streaming para big data

### ⚙️ **Configuración Profesional**

- Parámetros configurables por entorno
- Validación de configuraciones
- Manejo centralizado de settings

## 🔍 Aprendizajes Clave Documentados

### **1. Arquitectura de Pipelines**

- Diseño modular y mantenible
- Separación de responsabilidades
- Reutilización de componentes

### **2. Manejo de Errores**

- Estrategias de retry automático
- Logging estructurado y informativo
- Validación proactiva de datos

### **3. Optimización de Rendimiento**

- Uso de LazyFrames para procesamiento eficiente
- Streaming para datasets grandes
- Agregaciones optimizadas en memoria

## 🤝 Contribución

¡Este es un repositorio de aprendizaje! Si tienes sugerencias para mejorar los ejercicios o agregar nuevos conceptos:

1. Fork el proyecto
2. Crea una rama para tu feature (git checkout -b feature/nueva-caracteristica)
3. Commit tus cambios (git commit -m 'Agregar nueva característica')
4. Push a la rama (git push origin feature/nueva-caracteristica)
5. Abre un Pull Request

## 👩‍💻 Sobre Mi Journey

Este repositorio documenta mi progreso en el dominio de Prefect y engineering de datos moderno. Cada ejercicio representa horas de práctica, experimentación y refinamiento de habilidades técnicas.

¿Preguntas o sugerencias? ¡No dudes en abrir un issue!