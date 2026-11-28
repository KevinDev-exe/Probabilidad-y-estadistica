# 📊 Proyecto Final — Probabilidad y Estadística

Limpieza y análisis de una **base de datos de clientes de restaurantes (EE. UU.)**: se parte de datos sucios, con duplicados, valores incoherentes y vacíos, y se llega a una base limpia lista para el análisis estadístico.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

**Integrantes:** Kevin Yamid Agreda Pianda · Santiago

## 🔄 Proceso (en el notebook)

**I. Reconocimiento de datos**
1. Importación de librerías (pandas, NumPy, Matplotlib, Seaborn)
2. Lectura del archivo de clientes
3. Verificación de la información del dataset

**II. Limpieza de datos**
1. Gestión de duplicados
2. Categorización para encontrar datos incoherentes
3. Transformación de datos negativos e incoherentes en vacíos
4. Comprobación con estadística base
5. Análisis de sensibilidad de variables cuantitativas
6. Reemplazo de vacíos por media o moda según la variable
7. Comprobación de datos completos
8. Análisis de sensibilidad de variables cualitativas
9. Relleno de correos con NA y eliminación de columnas innecesarias
10. Verificación final de la base limpia
11. Guardado de la base final

## 📁 Estructura

```
Probabilidad-y-estadistica/
├── Data-Sucia/              # base_datos_restaurantes_USA_v2.csv (original)
├── Data-Limpia/             # clientes_final.csv (resultado)
├── Notebook-Probabilidad/   # Notebook.ipynb con todo el proceso
├── Análisis-de-datos/       # Informe del análisis
└── Recursos/                # Enunciado y rúbrica
```

## ▶️ Cómo abrirlo

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Notebook-Probabilidad/Notebook.ipynb
```

---

Trabajo universitario de **Probabilidad y Estadística**
