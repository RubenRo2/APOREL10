# Arquitectura y estructura del código — APOREL10

## 1. Descripción general

APOREL10 es una aplicación de escritorio desarrollada en Python que permite importar conjuntos de datos, seleccionar variables, preparar los datos, entrenar modelos de regresión lineal simple o múltiple, evaluar sus resultados, guardar y recuperar modelos y realizar predicciones.

El código sigue una estructura modular basada en la separación de responsabilidades. Por un lado, se encuentran los módulos de lógica, que implementan las operaciones sobre los datos y los modelos. Por otro, `gui.py` contiene la interfaz gráfica y coordina las llamadas a dichos módulos en función de las acciones del usuario.

La lógica no depende de la interfaz gráfica: recibe datos y parámetros mediante funciones, devuelve resultados y comunica los errores mediante excepciones. Esto permite reutilizar y probar las operaciones sin necesidad de iniciar la aplicación gráfica.

## 2. Estructura del paquete

```text
aporel10/src
        ├── __init__.py          # Inicialización y punto de entrada
        ├── gui.py               # Interfaz gráfica y coordinación de operaciones
        ├── data_loader.py       # Importación de conjuntos de datos
        ├── column_selector.py   # Validación de variables de entrada y salida
        ├── data_splitter.py     # Separación en entrenamiento y test
        ├── missing_values.py    # Detección y tratamiento de valores inexistentes
        ├── model.py             # Entrenamiento, evaluación y predicción
        ├── save_model.py        # Serialización y guardado de modelos
        └── load_model.py        # Recuperación y validación de modelos guardados
```

Esta estructura representa los módulos del paquete analizados; no incluye otros directorios o archivos del repositorio.

## 3. Módulos y responsabilidades

### 3.1. `__init__.py` — Inicialización

Define la versión del paquete mediante `importlib.metadata` y la función `main()`, que importa y ejecuta `ejecutar()` de `gui.py`. La importación se realiza dentro de la función para evitar cargar PySide6 al importar el paquete desde otros módulos o desde las pruebas.

### 3.2. `data_loader.py` — Importación de datos

Centraliza la lectura de archivos CSV, Excel (`.xlsx`, `.xls`) y SQLite (`.sqlite`, `.db`). Independientemente del formato, devuelve los datos como un `pandas.DataFrame`, proporcionando una representación común al resto de la aplicación.

- `cargar_datos(ruta)`: comprueba que el archivo exista, que no esté vacío y que su extensión sea compatible. Lee los datos y comprueba que contengan registros. En SQLite exige que exista exactamente una tabla de usuario.
- `ErrorImportacionDatos`: excepción que informa de problemas de acceso, formato o contenido.

La interfaz utiliza este módulo al seleccionar un archivo y muestra el `DataFrame` devuelto en una tabla.

### 3.3. `column_selector.py` — Validación de variables

Comprueba que las variables elegidas sean adecuadas para una regresión lineal simple o múltiple.

- `validar_seleccion(df, entradas, salida)`: exige al menos una entrada y una salida, verifica que la salida no esté incluida entre las entradas y comprueba que las columnas existan y tengan un tipo numérico.
- `ErrorSeleccionColumnas`: excepción asociada a selecciones inválidas.

El módulo no selecciona columnas gráficamente ni modifica el conjunto de datos. La selección se realiza en la GUI y se envía a la función para su validación.

### 3.4. `data_splitter.py` — Separación de datos

Divide el dataset en dos conjuntos: uno destinado al entrenamiento y otro a la evaluación del modelo.

- `separar_datos(datos, porcentaje_test=20, semilla=42)`: mezcla las filas de forma aleatoria y reproducible y devuelve dos `DataFrame`, primero entrenamiento y después test, sin solapamiento de filas entre ambos.
- `ErrorSeparacionDatos`: excepción para porcentajes, semillas o tamaños de conjunto inválidos.

Comprueba que el porcentaje esté entre 1 y 99, que la semilla sea un entero válido, que existan al menos cinco filas y que ninguno de los conjuntos resultantes quede vacío. La interfaz recoge el porcentaje y la semilla, pero la separación se realiza en este módulo.

### 3.5. `missing_values.py` — Preprocesado

Contiene las operaciones de detección, normalización y tratamiento de valores inexistentes en las columnas seleccionadas, incluyendo las entradas y la salida.

| Función | Responsabilidad |
| --- | --- |
| `detectar_valores_inexistentes()` | Cuenta los valores nulos y las cadenas vacías o formadas por espacios en cada columna. |
| `normalizar_columnas()` | Devuelve una copia con las columnas seleccionadas convertidas a valores numéricos de tipo `float`, interpretando los vacíos como `NaN`. Rechaza textos no numéricos. |
| `aplicar_preprocesado()` | Aplica la estrategia seleccionada y devuelve ambos conjuntos tratados y los recuentos de elementos afectados. |

Las estrategias disponibles son eliminar filas con valores inexistentes, rellenar con la media, rellenar con la mediana o rellenar con una constante numérica finita. La media y la mediana se calculan exclusivamente sobre entrenamiento y se aplican también a test, evitando utilizar información de test para calcular dichos valores.

El módulo trabaja sobre copias de los datos y utiliza `ErrorPreprocesado` para comunicar errores. La GUI presenta los recuentos, permite elegir la estrategia y actualiza los conjuntos cuando el tratamiento termina correctamente.

### 3.6. `model.py` — Modelos de regresión

Contiene la lógica matemática de la aplicación. Utiliza `LinearRegression` de scikit-learn tanto para regresión simple (una entrada) como múltiple (varias entradas), sin implementar dos estimadores distintos.

| Función | Responsabilidad |
| --- | --- |
| `entrenar_regresion_lineal()` | Valida los conjuntos, ajusta el estimador con entrenamiento, genera predicciones para ambos conjuntos y reúne los resultados. |
| `generar_formula()` | Construye la expresión textual de la regresión a partir de los coeficientes y el intercepto. |
| `calcular_metricas()` | Calcula el coeficiente de determinación (R²) y el error cuadrático medio (ECM). |
| `preparar_grafico()` | Prepara datos para una recta de regresión simple o una comparación entre valores reales y predichos. |
| `preparar_grafico_predichos()` | Prepara puntos reales y predichos de ambos conjuntos, los límites de la diagonal ideal y una línea de tendencia agrupada de test. |
| `preparar_grafico_variable()` | Calcula la recta correspondiente a una variable, manteniendo las restantes en sus medias de entrenamiento, sin reajustar el modelo. |
| `actualizar_descripcion()` | Actualiza el texto descriptivo asociado al modelo. |
| `interpretar_valores_prediccion()` | Convierte los textos introducidos en números. |
| `predecir_modelo()` | Valida los valores, respeta el orden original de las entradas y calcula una nueva predicción. |
| `formatear_prediccion()` | Genera el texto que se presenta al usuario con el resultado. |

El entrenamiento exige al menos dos filas por conjunto para calcular R², columnas numéricas y ausencia de nulos o valores no finitos. Los errores se comunican mediante `ErrorRegresion`.

El módulo prepara los datos de las gráficas, pero no dibuja figuras ni utiliza componentes de PySide6 o Matplotlib. El estimador entrenado puede utilizarse para predecir sin disponer del dataset original.

### 3.7. `save_model.py` — Guardado de modelos

Se encarga de la persistencia de los modelos mediante archivos Pickle (`.pkl`).

- `validar_extension()`: comprueba la ruta y añade la extensión `.pkl` si es necesario.
- `construir_contenido_modelo()`: construye el diccionario que se serializará, incluyendo el estimador, tipo de modelo, coeficientes, intercepto, variables, fórmula, métricas, descripción, versión del esquema y versiones del entorno (Python, scikit-learn, NumPy y pandas).
- `guardar_modelo()`: serializa el contenido y devuelve la ruta de guardado.

No guarda los datasets ni los datos utilizados para dibujar las gráficas. Si el modelo procede de un archivo previamente cargado, conserva los metadatos originales y sustituye únicamente la descripción. Los errores se comunican mediante `ErrorGuardarModelo`.

### 3.8. `load_model.py` — Recuperación de modelos

Realiza la operación inversa al guardado y adapta los datos recuperados al formato que espera la aplicación.

- `validar_contenido_modelo()`: verifica los campos obligatorios, la versión del esquema, las variables, las métricas, los coeficientes, el intercepto y su coherencia con el estimador.
- `cargar_modelo()`: deserializa el archivo, valida su contenido y devuelve un diccionario compatible con la información que utiliza la interfaz. Incluye los metadatos originales en `_contenido_guardado`.
- `ErrorCargarModelo`: excepción para archivos inaccesibles, incompletos o incompatibles.

Este módulo importa `EXTENSION_MODELO` y `VERSION_ESQUEMA` de `save_model.py` para compartir el formato de persistencia. Los archivos Pickle deben proceder de fuentes de confianza, ya que la deserialización puede ejecutar código antes de la validación del contenido.

## 4. Interfaz gráfica: `gui.py`

La interfaz está implementada mediante PySide6, con Matplotlib integrado para representar las gráficas. Además de mostrar información, gestiona el estado de la sesión y coordina las operaciones de la lógica.

### 4.1. Componentes principales

| Componente | Responsabilidad |
| --- | --- |
| `VentanaPrincipal` | Construye los paneles de la aplicación, mantiene el estado, conecta las señales de los widgets con las operaciones y muestra los resultados. |
| `SelectorColumnas` | Permite seleccionar múltiples variables de entrada o una única salida, y deshabilitar opciones incompatibles. |
| `ComboSinRueda` | Evita cambios accidentales de selección al desplazar la rueda del ratón sobre un desplegable. |
| `CanvasGrafica` | Integra las figuras de Matplotlib y gestiona el desplazamiento, zoom, redibujado y restauración de la vista. |
| `calcular_columnas()` | Calcula la distribución de las opciones de selección en una rejilla. |
| `ejecutar()` | Crea `QApplication`, abre la ventana principal e inicia el bucle de eventos. |

`VentanaPrincipal` organiza su inicialización en cuatro pasos: inicializar el estado, construir la interfaz, conectar las señales y aplicar los estilos. Los paneles de preprocesado y de modelos se construyen mediante métodos específicos.

### 4.2. Comunicación con los módulos de lógica

La comunicación se realiza mediante llamadas directas a funciones. Las señales de Qt se conectan a métodos de la ventana mediante `_conectar_señales()`. Estos métodos recogen los parámetros de los widgets, llaman a la lógica correspondiente y actualizan la interfaz con los resultados.

| Método de `VentanaPrincipal` | Función de lógica utilizada |
| --- | --- |
| `cargar_archivo()` | `data_loader.cargar_datos()` |
| `validar_variables()` | `column_selector.validar_seleccion()` |
| `separar()` | `data_splitter.separar_datos()` y `missing_values.normalizar_columnas()` |
| `actualizar_deteccion()` | `missing_values.detectar_valores_inexistentes()` |
| `aplicar_preprocesado_gui()` | `missing_values.aplicar_preprocesado()` |
| `crear_modelo_gui()` | `model.entrenar_regresion_lineal()` |
| `actualizar_grafico_modelo()` | `model.preparar_grafico_variable()` o reutiliza `grafico_predichos` |
| `realizar_prediccion_gui()` | `model.interpretar_valores_prediccion()`, `model.predecir_modelo()` y `model.formatear_prediccion()` |
| `guardar_descripcion()` | `model.actualizar_descripcion()` |
| `elegir_ruta_guardado()` / `guardar_modelo_gui()` | `save_model.validar_extension()` / `save_model.guardar_modelo()` |
| `cargar_modelo_gui()` | `load_model.cargar_modelo()` |

Cuando un módulo lanza una excepción específica, la interfaz puede capturarla con `try/except` y presentar el mensaje mediante `QMessageBox`. Así, las funciones de lógica no necesitan conocer los widgets ni generar mensajes gráficos directamente.

### 4.3. Estado de la aplicación

`VentanaPrincipal` mantiene, entre otros, los siguientes atributos:

| Atributo | Información almacenada |
| --- | --- |
| `datos`, `ruta_datos` | Dataset original y ruta del archivo. |
| `entradas`, `salida` | Variables validadas para el modelo. |
| `datos_entrenamiento`, `datos_test` | Conjuntos separados y, cuando procede, preprocesados. |
| `preprocesado`, `datos_listos_para_modelo` | Estrategia aplicada e indicador de ausencia de valores inexistentes. |
| `modelo`, `resultado_modelo` | Estimador entrenado o recuperado y resultados asociados. |
| `ruta_modelo`, `modelo_cargado`, `cambios_sin_guardar` | Información sobre la persistencia y el estado del modelo. |

El estado permite habilitar y deshabilitar operaciones según las etapas completadas. Si se cambia la selección de variables, `descartar_seleccion()` invalida la separación y el modelo; una nueva separación también descarta los resultados dependientes de la anterior. Al aplicar un preprocesado se invalida el modelo previo para evitar mostrar resultados correspondientes a otros datos.

## 5. Dependencias entre módulos

Las flechas representan dependencias de importación o llamadas directas, no la secuencia temporal de procesamiento.

```mermaid
flowchart TD
    INIT["__init__.py"] --> GUI["gui.py"]
    GUI --> DL["data_loader.py"]
    GUI --> CS["column_selector.py"]
    GUI --> DS["data_splitter.py"]
    GUI --> MV["missing_values.py"]
    GUI --> M["model.py"]
    GUI --> SM["save_model.py"]
    GUI --> LM["load_model.py"]
    LM -->|Constantes del formato| SM
```

La GUI es el punto de coordinación de los módulos. No existe una cadena de importaciones entre `data_loader.py`, `column_selector.py`, `data_splitter.py`, `missing_values.py` y `model.py`: los resultados de cada operación se almacenan en la ventana y se entregan a la siguiente cuando corresponde.

## 6. Flujo de ejecución

### 6.1. Creación de un modelo nuevo

```mermaid
flowchart TD
    A[Importar dataset] --> B[Seleccionar y validar variables]
    B --> C[Separar entrenamiento y test]
    C --> D[Normalizar columnas seleccionadas]
    D --> E[Detectar valores inexistentes]
    E --> F{Hay valores inexistentes?}
    F -->|Sí| G[Aplicar preprocesado]
    G --> E
    F -->|No| H[Entrenar modelo]
    H --> I[Mostrar fórmula, métricas y gráficas]
    I --> J[Realizar predicciones]
    I --> K[Guardar modelo .pkl]
```

El dataset original permanece almacenado en la GUI. La separación tiene lugar antes del preprocesado; el estimador se ajusta únicamente con entrenamiento y se evalúa tanto sobre entrenamiento como sobre test. La creación del modelo queda habilitada cuando se han validado las variables, existen ambos conjuntos y no quedan valores inexistentes detectados. La lógica de entrenamiento realiza sus propias comprobaciones adicionales.

### 6.2. Recuperación de un modelo

```mermaid
flowchart TD
    A[Seleccionar archivo .pkl] --> B[Deserializar y validar contenido]
    B --> C[Recuperar estimador y metadatos]
    C --> D[Mostrar fórmula, métricas y descripción]
    D --> E[Introducir valores y predecir]
    D --> F[Editar descripción y volver a guardar]
```

Al recuperar un modelo válido, la GUI descarta el dataset anterior y oculta las secciones que requieren datos originales. No se reentrena el estimador y no se reconstruyen las gráficas de entrenamiento y test, ya que esa información no se incluye en el archivo guardado.

## 7. Estructuras de intercambio de información

Los principales contratos entre módulos son los `DataFrame` de pandas y los diccionarios de resultados. El diccionario generado por `entrenar_regresion_lineal()` tiene la siguiente estructura conceptual:

```python
{
    "modelo": modelo_entrenado,
    "entradas": lista_de_variables,
    "salida": variable_objetivo,
    "formula": expresion_textual,
    "descripcion": "",
    "metricas": {
        "entrenamiento": {"r2": r2_train, "ecm": ecm_train},
        "test": {"r2": r2_test, "ecm": ecm_test},
    },
    "grafico": datos_grafico,
    "grafico_predichos": datos_grafico_predichos,
}
```

Este formato permite a la GUI acceder a la fórmula, las métricas y el estimador sin repetir los cálculos. También sirve como entrada a `guardar_modelo()` y `predecir_modelo()`. Al recuperar un modelo, `cargar_modelo()` devuelve los campos comunes, sin `grafico` ni `grafico_predichos`, y añade `_contenido_guardado` para conservar los metadatos originales en guardados posteriores.

En la representación gráfica, `model.py` calcula los valores y `gui.py`, mediante `dibujar_grafico_modelo()`, crea los ejes, dibuja los puntos y líneas y aplica los estilos. Actualmente la vista de valores reales frente a predichos dibuja los puntos y la diagonal ideal; aunque la lógica también prepara una tendencia agrupada, esta no se dibuja en la implementación actual. La vista por variable sí dibuja la recta condicional calculada por el modelo.

## 8. Dependencias externas principales

| Biblioteca | Uso |
| --- | --- |
| pandas | Lectura, representación, separación y tratamiento de datos. |
| NumPy | Operaciones numéricas, validaciones y preparación de gráficas. |
| scikit-learn | Entrenamiento de la regresión lineal, predicciones y métricas. |
| PySide6 | Ventanas, widgets, señales y eventos de la interfaz gráfica. |
| Matplotlib | Representación e interacción con las gráficas. |
| sqlite3 | Acceso a bases de datos SQLite. |
| pickle | Serialización y deserialización de modelos. |

## 9. Justificación de la organización

La separación de responsabilidades permite modificar la interfaz sin tener que reimplementar las operaciones de tratamiento de datos o regresión. De igual forma, es posible cambiar los algoritmos internos de un módulo manteniendo su contrato de entrada y salida, sin modificar los componentes gráficos que lo utilizan.

La independencia de la lógica respecto a PySide6 facilita las pruebas unitarias, la reutilización de las funciones y el mantenimiento del código. La utilización de excepciones propias permite localizar el origen de los errores y gestionar su presentación de forma diferenciada.

En conjunto, la arquitectura utiliza una capa de presentación que también actúa como coordinadora y un conjunto de módulos funcionales independientes de la interfaz, con una responsabilidad diferenciada para cada etapa del proceso.
