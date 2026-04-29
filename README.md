# RUTS Hidalgo — Diagnóstico y Línea Base de Clasificación

Establece el primer diagnóstico cuantitativo del Registro Único de Trámites y Servicios (RUTS) del estado de Hidalgo y fija las métricas de línea base para la tarea de clasificación automática de trámites por categoría temática.

---

## Contenido del repositorio

```
01_diagnostico_y_linea_base.ipynb   # Análisis completo — ejecutar en orden
data/                               # Caché local (generada al correr el notebook)
.env                                
.gitignore
```

---

## Qué hace el notebook

| Sección | Descripción |
|---------|-------------|
| 1. Diagnóstico de estatus | Distribución del universo completo (~9 200 trámites) por estatus: Publicado, Caducado, Histórico, Nuevo |
| 2. Carga del corpus | Extracción de los trámites `Publicado` (~2 211 registros) desde MongoDB; caché en parquet para reejecuciones rápidas |
| 3. Cobertura de campos | Mapa de calor del porcentaje de valores vacíos por campo (nombre, descripción, requisitos, etc.) desagregado por estatus |
| 4. Longitud y duplicados | Distribución de longitud textual (descripción, requisitos) y detección de nombres duplicados |
| 5. Distribución de categorías | Frecuencia de las 13 categorías presentes en el corpus Publicado |
| 6. Camino A — TF-IDF completo | Clasificador sobre las 13 categorías (≥2 muestras); evidencia del impacto del desbalance |
| 7. Camino B — TF-IDF línea base | **Clasificador oficial** sobre las 7 categorías con ≥80 muestras |
| 8. Camino C — Embeddings | Alternativa con `paraphrase-multilingual-MiniLM-L12-v2`; comparativa F1 por categoría contra TF-IDF |

---

## Métricas de línea base

Corpus: 1 922 trámites Publicados con categoría válida y ≥80 muestras · 7 clases · split 80/20 estratificado · `random_state=42`

| Modelo | Accuracy | Macro F1 |
|--------|:--------:|:--------:|
| TF-IDF + Regresión Logística (Camino B) | **0.71** | **0.62** |
| Embeddings multilingüe + Regresión Logística (Camino C) | 0.65 | 0.61 |

TF-IDF supera a los embeddings de propósito general porque el vocabulario administrativo del RUTS (nombres de dependencias, tipos de trámite, requisitos formales) aporta señal discriminativa directa que los modelos preentrenados tienden a colapsar entre categorías con terminología superpuesta (Social/Población, Obras/Finanzas).

---

## Requisitos

```
python >= 3.10
pymongo
pandas
numpy
scikit-learn
nltk
sentence-transformers
matplotlib
seaborn
python-dotenv
pyarrow          # lectura/escritura parquet
```

Instalar con:

```bash
pip install pymongo pandas numpy scikit-learn nltk sentence-transformers \
            matplotlib seaborn python-dotenv pyarrow
```

---

## Configuración

Crea un archivo `.env` en la raíz del proyecto con la cadena de conexión a MongoDB:

```
MONGO_URI=mongodb://usuario:contraseña@host:27017/
```

---

## Ejecución

```bash
jupyter notebook 01_diagnostico_y_linea_base.ipynb
```

Ejecutar las celdas en orden. La primera vez que la sección de carga corre sin caché local, descarga el corpus desde MongoDB y lo guarda en `data/ruts_tramites_publicados.parquet`; las ejecuciones siguientes lo leen directamente de disco.

---

## Notas metodológicas

- **Categorías excluidas de la línea base oficial:** Agropecuario (40), Turismo (30), Comunicación (55), Ambiente (62), Cultura (41), Justicia (42). Todas tienen menos de 80 muestras, insuficientes para un split estratificado confiable. El Camino A las incluye como referencia del impacto del desbalance.
- **Campo `categoria`:** se almacena como lista de objetos embebidos; la función `extraer_categoria` toma el primer elemento y extrae la clave `categoria`. 19 trámites Publicados carecen de categoría válida y quedan fuera del corpus de clasificación.
- **Texto de entrada:** concatenación de `nombre + descripcion + requisitos + observaciones` para cada trámite.
