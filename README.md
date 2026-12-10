# APOREL10

Aplicación de escritorio con interfaz gráfica orientada al análisis y modelado de datos mediante regresión lineal (simple y múltiple).

El sistema permite importar conjuntos de datos desde diversas fuentes (archivos CSV, Excel y bases de datos SQLite), entrenar y visualizar los modelos resultantes, exportarlos e importarlos para su posterior reutilización, y generar predicciones a partir de nuevas entradas.

## Funcionalidades (versión 1.0.0)

La aplicación permite cargar y preparar datos, crear y evaluar modelos de
regresión lineal, guardarlos, recuperarlos y utilizarlos para realizar
predicciones.

1. **Cargar datos** desde archivos CSV (`.csv`), Excel (`.xlsx`, `.xls`) o SQLite (`.sqlite`, `.db`) y verlos en una tabla.
2. **Formato archivos** La primera fila de los archivos CSV y Excel debe contener los nombres de las columnas. En SQLite, 
   la  base de datos debe contener una única tabla.
3. **Seleccionar columnas**: una o varias columnas de entrada y una de salida (numéricas).
4. **Separar los datos** en entrenamiento y test, eligiendo el porcentaje de test y la semilla.
5. **Preprocesar** los valores inexistentes: eliminar filas o rellenar con la media, la mediana o un valor constante.
6. **Crear y evaluar el modelo** de regresión lineal (simple o múltiple) con los datos de entrenamiento:
   - **Fórmula** del modelo con sus coeficientes.
   - **Métricas** R² y ECM (error cuadrático medio) sobre los conjuntos de entrenamiento y test.
   - **Gráfico** del modelo, con dos visualizaciones: *Regresión por variable* (eligiendo la variable de entrada que se representa) y *Reales vs. predichos*. Se puede mover arrastrando, hacer zoom con la rueda del ratón y volver a la *Vista inicial*.
   - **Descripción** del modelo, editable por el usuario.
7. **Guardar modelos** en archivos Pickle (`.pkl`), incluyendo el modelo
   entrenado, sus coeficientes, fórmula, variables de entrada y salida,
   métricas, descripción e información del entorno de ejecución.
   No se almacenan los conjuntos de datos originales ni los gráficos.
8. **Cargar modelos** guardados previamente, recuperando el modelo
   entrenado y sus metadatos sin necesidad de disponer del dataset
   original ni volver a entrenarlo. Se valida la compatibilidad del
   archivo y la integridad de su contenido.
9. **Realizar predicciones** utilizando un modelo recién entrenado o
   cargado desde un archivo. El usuario introduce un valor numérico
   para cada variable de entrada y la aplicación calcula y muestra
   el valor predicho de la variable de salida.

> **Nota:** solo deben cargarse archivos `.pkl` de fuentes de confianza,
> ya que la deserialización mediante Pickle puede ejecutar código.

## Requisitos previos

Es necesario tener instalado el gestor de paquetes y proyectos **uv**:

- **Windows (PowerShell):**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

- **Linux / macOS (curl):**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

- **Linux (sin curl):**

```bash
wget -qO- https://astral.sh/uv/install.sh | sh
```

## Cómo empezar

Para clonar y ejecutar el proyecto en local:

```bash
git clone https://github.com/RubenRo2/APOREL10.git
cd APOREL10
git switch dev
uv sync
uv run aporel10
```

### Desde una release

Descarga el **Source code (zip)** de la release en la página [Releases](https://github.com/RubenRo2/APOREL10/releases), descomprímelo y, dentro de la carpeta:

```bash
uv sync
uv run aporel10
```

## Gestión de datos

Los datasets de prueba (CSV, Excel, bases de datos SQLite), modelos guardados y archivos generados no se suben al repositorio.
Deben almacenarse localmente dentro de la carpeta `data/` (excluida mediante `.gitignore`). Consulta `CONTRIBUTING.md` para más información sobre el flujo de trabajo y las normas del equipo.

## Seguridad al cargar modelos

La aplicación guarda los modelos entrenados y sus metadatos en archivos `.pkl` mediante Pickle.

**ADVERTENCIA:** abrir un archivo `.pkl` con `pickle.load()` puede ejecutar código arbitrario durante la carga.

**Carga únicamente modelos creados por esta aplicación o procedentes de una fuente conocida y confiable.** No abras archivos `.pkl` descargados de Internet ni enviados por terceros desconocidos.

La extensión del archivo y las comprobaciones realizadas después de la carga no garantizan su seguridad.

Además, se recomienda utilizar versiones compatibles de Python, `scikit-learn` y otras dependencias. Cargar modelos creados con versiones diferentes de `scikit-learn` no está oficialmente garantizado.

Consulta [la investigación sobre persistencia](docs/persistencia_modelos.md) para conocer la comparación de formatos y las pruebas realizadas.