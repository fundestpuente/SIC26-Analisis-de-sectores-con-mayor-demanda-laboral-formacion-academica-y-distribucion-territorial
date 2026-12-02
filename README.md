# Análisis de sectores con mayor demanda laboral, formación académica y distribución territorial en Ecuador  
**EcuaJobs: qué trabajos se ofrecen en LinkedIn, dónde y con qué estudios**

**Curso:** Samsung Innovation Campus – Módulo de Python (Ecuador 2026)  
**Sección:** EC-A


---

## 👥 Integrantes del Grupo
- Augusto Salazar
- Miguel Benavides
- Sebastián Cuchala
- Diego Morales
- Jesse Correa

---

## 📝 Descripción del Proyecto

### Planteamiento

En Ecuador casi todos tienen trabajo, pero pocos tienen un empleo adecuado: en mayo de 2026 el desempleo fue de 3,1 % y el empleo adecuado, de 36,6 % ([INEC, ENEMDU, mayo de 2026](https://www.ecuadorencifras.gob.ec/institucional/ecuador-registra-86-mil-personas-menos-en-situacion-de-desempleo-en-mayo-de-2026-frente-a-mayo-de-2025/)). Quien busca empleo o está por elegir una carrera decide con poca información: no sabe en qué provincias se publican las ofertas, qué sectores contratan ni qué estudios se piden. Las ofertas publicadas en internet contienen esa información, pero están dispersas, repetidas y mezcladas con ofertas de otros países.

### Objetivo general

Saber qué trabajos se ofrecen en Ecuador, dónde y con qué estudios, a partir de las ofertas de empleo publicadas en LinkedIn entre diciembre de 2025 y mayo de 2026.

### Objetivos específicos

1. Reunir y revisar las ofertas publicadas (Etapa 1).
2. Limpiar los datos: quitar las ofertas repetidas, las de otros países y las que no son fiables (Etapa 2).
3. Ordenar cada oferta por tipo de cargo, nivel de estudios, área de estudios, provincia y región (Etapa 3).
4. Contar las ofertas por sector, territorio y formación (Etapa 4).
5. Mostrar los resultados en gráficas y en un mapa (Etapa 5).

### Resultados

De las 4535 publicaciones del dataset quedan **3957 ofertas** después de la limpieza: se quitaron 406 filas repetidas, 112 ofertas de otros países y 60 que figuraban a nombre de una empresa que no era la que publicaba.

| Pregunta | Resultado |
|---|---|
| ¿Dónde están las ofertas? | Pichincha (43,7 %) y Guayas (33,4 %) reúnen el 77,2 % de las ofertas con provincia identificada. Por ciudad: Quito 41,2 % y Guayaquil 29,6 %. |
| ¿Qué sectores publican más? | Manufactura e Industria (18,9 %), Comercio y Retail (15,6 %) y Tecnología (12,4 %), entre las ofertas con sector conocido. |
| ¿Qué tipo de cargo se ofrece más? | Ventas y comercial: 24,0 % de las ofertas. |
| ¿Qué estudios se piden? | El 55,3 % de las ofertas menciona un nivel de estudios. Entre ellas, el 60,1 % nombra un título de tercer nivel, el 24,5 % bachillerato, el 10,8 % un posgrado y el 4,6 % un título técnico o tecnológico. |
| ¿Se publica el sueldo? | Solo en 118 de las 3957 ofertas (3,0 %). Por eso el sueldo no se analiza. |

Los porcentajes de sector, cargo, territorio y estudios se calculan sin contar las ofertas remotas repetidas en varias ciudades (quedan 3732 ofertas).

![Mapa de ofertas por provincia](figuras/g3_mapa_provincias.png)

![Sectores con más ofertas](figuras/g1_sectores.png)

### Qué hay que tener en cuenta al leer los resultados

- Son ofertas publicadas en LinkedIn, no todo el empleo del país.
- El período va del 1 de diciembre de 2025 al 14 de mayo de 2026; diciembre y mayo no están completos.
- El sector es el de la empresa que publica la oferta, no el del puesto.
- El nivel y el área de estudios se extraen del texto de cada oferta con reglas de palabras clave. El nivel es el más alto que la oferta menciona, no siempre el que exige.
- En las ofertas remotas, la provincia indica dónde se publicó la oferta, no dónde se trabaja.

---

## 📊 Fuente de los Datos

El proyecto usa el dataset **Jobs in Ecuador** (jobEcuador), publicado por Fidel Zambrano en Mendeley Data.

- **Archivo:** `dataset.csv`, copia sin modificaciones del archivo publicado (4535 filas y 28 columnas).
- **Contenido:** publicaciones de empleo de LinkedIn para Ecuador, recogidas entre diciembre de 2025 y mayo de 2026 según el autor.
- **Enlace:** https://data.mendeley.com/datasets/hzvxzy5453/1
- **Licencia:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**Cita:** F. Zambrano, "Jobs in Ecuador," Mendeley Data, V1, 2026, doi: [10.17632/hzvxzy5453.1](https://doi.org/10.17632/hzvxzy5453.1).

El mapa usa los límites de provincias de **geoBoundaries** (Ecuador, nivel ADM1), en el archivo `provincias_ecuador.geojson`. Licencia: [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Enlace: https://www.geoboundaries.org

---

## ⚙️ Instrucciones de Instalación y Ejecución

### Requisitos
- **Python 3** (probado con Python 3.15)
- **Librerías:** incluidas en `requirements.txt` (`pandas`, `numpy`, `matplotlib`, `geopandas` y `notebook`)
- **Jupyter Notebook** o **VS Code** con la extensión de Jupyter

---

### 🪜 Pasos de Ejecución

1. **Clonar el repositorio y entrar en la carpeta del proyecto:**
   ```bash
   git clone https://github.com/fundestpuente/SIC26-Analisis-de-sectores-con-mayor-demanda-laboral-formacion-academica-y-distribucion-territorial.git
   cd SIC26-Analisis-de-sectores-con-mayor-demanda-laboral-formacion-academica-y-distribucion-territorial
   ```

2. **Instalar dependencias:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Abrir el notebook principal y ejecutar todas las celdas en orden:**
   ```bash
   jupyter notebook main.ipynb
   ```
   o directamente desde VS Code con la extensión de Jupyter.

`dataset.csv` y `provincias_ecuador.geojson` deben estar en la misma carpeta que `main.ipynb`. En Google Colab hay que subir esos dos archivos a la carpeta de trabajo e instalar `geopandas` si no está disponible.

Al ejecutarlo, el cuaderno vuelve a crear las imágenes de `figuras/` y guarda el archivo `dataset_transformado.csv` con los datos ya transformados.

---

## 📂 Estructura del Código
```
SIC26-Analisis-de-sectores-con-mayor-demanda-laboral-formacion-academica-y-distribucion-territorial/
│
├── main.ipynb                  # Notebook principal, con las cinco etapas
├── dataset.csv                 # Datos originales (Jobs in Ecuador)
├── provincias_ecuador.geojson  # Límites de provincias para el mapa
│
├── figuras/                    # Gráficas que genera el notebook
│   ├── g1_sectores.png
│   ├── g2_familias_cargo.png
│   ├── g3_mapa_provincias.png
│   ├── g4_provincias.png
│   ├── g5_nivel_instruccion.png
│   ├── g6_areas_estudio.png
│   ├── g7_formacion_superior_sector.png
│   ├── g8_sector_region.png
│   └── g9_cargos_tiempo.png
│
├── requirements.txt            # Dependencias del entorno
├── .gitignore
└── README.md
```

El notebook está organizado en cinco etapas:

| Etapa | Qué hace |
|---|---|
| 1. Extracción, carga y observación | Carga `dataset.csv` y revisa su estructura, sus tipos y sus valores faltantes |
| 2. Limpieza | Quita duplicados, ofertas de otros países y ofertas no fiables; deja `df_limpio` con 3957 filas |
| 3. Normalización y transformación | Crea las variables de cargo, estudios, territorio y sector |
| 4. Estadísticas y análisis | Calcula los conteos y porcentajes que responden las preguntas del proyecto |
| 5. Visualización | Dibuja las nueve gráficas y las guarda en `figuras/` |

---

## ✅ Herramientas Implementadas
- **Lenguaje:** Python 3
- **Librerías principales:** `pandas, numpy, matplotlib, geopandas`
- **Otras herramientas:** `Jupyter Notebook / VS Code, Google Colab, Git + GitHub`

---

## 🌱 Impacto del Proyecto

La información ordenada de las ofertas le sirve a tres grupos:

- **Quien busca trabajo:** saber en qué provincias y sectores se publican las ofertas.
- **Universidades e institutos:** ver qué niveles y áreas de estudio mencionan las empresas.
- **Empresas:** entender dónde y cómo publican las demás.

El siguiente paso es seguir las ofertas mes a mes para ver hacia dónde se mueven.
