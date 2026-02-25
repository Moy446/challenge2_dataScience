# Challenge 2 Telecom X — Análisis de Churn

Este proyecto contiene un análisis exploratorio de evasión de clientes (**Churn**) en una empresa de telecomunicaciones usando Python en Jupyter Notebook.

El notebook principal es:

- `challenge_2_telecom.ipynb`

## Objetivo

Analizar variables de clientes (contrato, cargos, antigüedad, servicios, etc.) para identificar patrones asociados al abandono del servicio y proponer acciones de retención.

## Requisitos

- Python 3.10 o superior
- pip
- Jupyter Notebook o VS Code con extensión Jupyter
- Conexión a internet (el dataset se descarga desde una URL pública)

## Dependencias

El notebook utiliza estas librerías:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`

Instalación rápida:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

## Instalación (recomendada con entorno virtual)

### Windows (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install pandas numpy matplotlib seaborn jupyter
```

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install pandas numpy matplotlib seaborn jupyter
```

## Cómo ejecutar el proyecto

### Opción 1: En VS Code (recomendada)

1. Abre la carpeta del proyecto en VS Code.
2. Abre `challenge_2_telecom.ipynb`.
3. Selecciona el kernel de Python del entorno virtual (`.venv`).
4. Ejecuta las celdas en orden (Run All o una por una).


## Flujo del notebook

1. **Extracción**: carga del dataset JSON desde GitHub.
2. **Transformación**:
	- normalización de columnas anidadas (`customer`, `phone`, `internet`, `account`),
	- tratamiento de incoherencias y valores faltantes,
	- conversión y codificación de variables categóricas.
3. **Carga y análisis**:
	- estadísticas descriptivas,
	- visualizaciones de churn por variables clave,
	- revisión de correlaciones.
4. **Informe**: conclusiones y recomendaciones de negocio.

## Autoría

Proyecto desarrollado como parte del Challenge 2 de análisis de datos (Telecom X / Churn) Hecho por Moises Otero.
