# 🎬 Manimations — Análisis Lírico de Mac Miller

Animaciones generadas con **Manim (Python)** para visualizar un análisis de **minería de texto** sobre las letras de los álbumes de **Mac Miller**. Este proyecto transforma conceptos de **NLP y Data Science** en videos animados estilo 3Blue1Brown.

## ✨ Escenas

| Escena | Descripción |
|--------|-------------|
| **Intro** | Presentación del análisis lírico |
| **CasoDeEstudio** | Comparación visual de los álbumes *Circles* y *Swimming* |
| **ImportarTexto** | Carga de datos desde CSV con R |
| **Tokenizacion** | Separación del texto en palabras (tokens) |
| **NormalizacionTexto** | Limpieza y normalización del texto |
| **NubesPalabras** | Visualización de palabras más frecuentes |
| **AnalisisSentimiento** | Análisis de emociones en las letras |
| **Agrupamiento** | Clustering de canciones por similitud |
| **Skipgrams** | Análisis de contexto y co-ocurrencia de palabras |
| **TokensMasFrecuentes** | Gráfico de barras con los tokens más repetidos |
| **LineExample** | Ejemplos de líneas representativas |

## 🛠️ Stack Tecnológico

| Tecnología | Propósito |
|------------|-----------|
| **Python 3.13+** | Lenguaje principal |
| **Manim 0.19+** | Motor de animación matemática |
| **R** | Procesamiento de datos (scripts referenciados) |
| **NLP** | Tokenización, sentimiento, skipgrams |

## 🚀 Instalación

### Requisitos

- Python 3.13 o superior
- [UV](https://docs.astral.sh/uv/) (gestor de paquetes)

### Pasos

1. **Clonar el repositorio**
   \\\ash
   git clone https://github.com/MoroLitZ/manimations.git
   cd manimations
   \\\

2. **Crear entorno virtual e instalar dependencias**
   \\\ash
   uv sync
   \\\

3. **Renderizar una escena**
   \\\ash
   uv run manim main.py Intro
   \\\

   Para calidad 4K:
   \\\ash
   uv run manim -qh main.py Intro
   \\\

## 🎥 Ejemplo

Cada escena genera un video animado explicando paso a paso el proceso de análisis. Los videos se almacenan en la carpeta \media/videos/\.

## 📄 Licencia

Este proyecto está bajo la licencia MIT.
