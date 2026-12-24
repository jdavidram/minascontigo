# 🚀 Taller Práctico de Dashboards con **Google Workspace**

**Herramientas**: Google Drive, Google Forms, Google Sheets y Locker Studio

### 🎯 Proposito del taller

Capacitar a los participantes en el ciclo completo de la analítica de datos dentro del entorno de trabajo de **Google Workspace**: Desde la captura estructurada de información, pasando por su limpieza, transformación y consulta avanzada, hasta la construcción de tableros de control (dashboards) efectivos y accionables.

## Módulo 1: Introducción a **Google Workspace** con google sheets y google forms

**Objetivo:** Comprender la integración entre herramientas de **Google Workspace**, diseñar formularios libres de errores para recolectar datos limpios y dominar las operaciones esenciales en hojas de cálculo (Google sheets).

### El entorno de trabajo de Google Workspace para datos

Un dashboard eficiente no empieza en el gráfico, sino en cómo fluye la información.

* **Google Drive:** El repositorio central. Importancia de la estructura de carpetas compartidas y gestión de permisos (Lector, Comentador, Editor).

* **Google Forms:** La puerta de entrada de datos estructurados. Evita que los usuarios editen directamente las bases de datos.

* **Google Sheets:** El motor de almacenamiento, limpieza, transformación y cálculo.

* **Locker Studio:** La app de presentación visual e interactiva de datos.

> [!IMPORTANT]
> **Regla de oro:** Garbage In, Garbage Out (Basura entra, Basura sale). Si los datos se capturan mal en el origen, ningún gráfico podrá corregirlos después.

### Diseño de Google Forms orientado a datos

> [!TIP]
> Cuando creas un formulario pensando en analítica, debes restringir el texto libre tanto como sea posible.

#### Buenas practicas en Google Forms:

1. **Usa listas desplegables o opción múltiple para categorías:** (ej: Sede, Departamente, Municipio) en lugar de *"Respuesta corta"*, evitando errores ortográficos ("Medellín", "medellin", "Medellin ").

2. **Aplica validación de respuestas:** Exige que los campos numéricos sean números reales, los correos tengan formato válido y las fechas usen el selector de fecha.

3. **Configura preguntas obligatorias:** Evita celdas vacias en campos clave (ID, fecha, categoría principal).

4. **Vinculación con Google Sheets:** En la pestaña *Respuestas* $\to$ *Vincular con hoja de cálculo*, crea una hoja nueva. Esta pestaña se llamará por defecto *Respuestas de formulario 1*.

### Google sheets básico: Estructuras y funciones esenciales

#### Anatomía de una base de datos tabular

Para que Google Sheets y Locker Studio entiendan tus datos:

* **Fila 1:** Únicamente encabezados claros, únicos y sin celdas combinadas.

* **Fila 2 en adelante:** Un registro por fila (sin filas totales intermedias, ni filas en blanco).

* **Columnas:** Un mismo tipo de dato por columna (no mezclar texto y números en la misma columna).

#### Formatos y limpieza inicial

* **Tipos de datos:** Diferenciar entre *texto* (alineado a la izquierda por defecto), *número* y *fecha* (alineados a la derecha por defecto).

* **Validación de datos:** *Menú Datos* $\to$ *Validación de datos*, para crear listas desplegables en celdas.

* **Formato condicional:** Resaltar valores críticos automáticamente (ej: ventas inferiores a la meta, se marcan con rojo).

#### Funciones fundamentales

* **Operaciones matemáticas**

  * `=SUMA(rango)` ó `=SUM(range)`
  * `=PROMEDIO(rango)` ó `=AVERAGE(range)`
  * `=CONTAR(rango)` ó `=COUNT(range)`, para contar el número de datos númericos en el rango.
  * `=CONTAR(rango)` ó `=COUNT(range)`, para contar el número de celdas no vacías.

* **Lógica condicional**

  * `=SI(lógica, valor si la lógica es verdadera, valor si la lógica es falsa)` ó `=IF(lógica, valor si la lógica es verdadera, valor si la lógica es falsa)`
  * `=SUMAR.SI(rango de la suma, rango del criterio, criterio)` ó `=SUMIF(rango de la suma, rango del criterio, criterio)`
  * `=CONTAR.SI(rango para contar, criterio)` ó `=COUNTIF(rango para contar, criterio)`

### 🛠️ Práctica del Módulo 1

1. Crea una carpeta llamada *"Taller Locker Studio"* en Google Drive.

2. Diseñar un **Google Forms** de registro de ventas o incidencias con al menos: Fecha, Asesor (lista desplegable), Categoría (opción múltiple), Monto (número validado) y Estado. También se puede proponer otro Google Forms diferente, sin embargo debe contener como mínimo los siguientes tipos de datos: Fecha, Categoría, Número, Texto.

3. Ingresar 10 registros de prueba y vincular el formulario a una hoja de cálculo de **Google Sheets**.

4. Dentro del mismo archivo de **Google Sheets**, crea una nueva pestaña llamada *"Resumen Mod1"* y usar las formulas antes presentadas para obtener totales, promedios y cantidades para presentar.

## Módulo 2: Fórmulas avanzadas y SQL básico

**Objetivo:** Automatizar el cruce y consolidación de información, dominar fórmulas y utilizar el lenguaje SQL dentro de Google sheets para preparar tablas analíticas.

### Funciones de búsqueda y limpieza

#### Busqueda y limpieza

* `BUSCARX` (`XLOOKUP`): Reemplazo moderno de `BUSCARV`. Permite buscar hacia la izquierda o derecha y definir un mensaje si no encuentra el dato.

```excel-formula
=BUSCARX(valor buscado, rango de busqueda, rango de resultado, "No encontrado")
```

* `=ESPACIOS(celda)` (`=TRIM(celda)`): Elimina espacios extra al inicio, final o duplicados

* `=MAYUSC(celda)` / `=MINUSC(celda)` / `=NOMPROPIO(celda)`: Estandariza mayúsculas y minúsculas

#### El poder de `ARRAYFORMULA`

Cuando llegan respuestas desde Google Forms, las fórmulas normales no se arrastran solas a las filas nuevas. `ARRAYFORMULA` aplica una fórmula a toda una columna automaticamente.

* **Ejemplo:** Calcular el IVA (19%) de toda la columna H desde la fila 2

```excel-formula
=ARRAYFORMULA(IF(H2="","",H2*0.19))
```

### Introducción a SQL en Google sheets: La función `QUERY`

La función `QUERY` es la herramienta más potente de Google Sheets. Permite filtrar, agrupar, ordenar y calcular datos usando *Google Visualization API QUERY LANGUAGE* (muy similar a SQL).

#### Sintaxis general

```excel-formula
=QUERY(datos,consulta SQL,[Encabezados])
```

* **datos:** El rango de celdas (ej: *'Respuestas de formulario 1'!A1:F*)
* **consulta:** La instrucción escrita entre comillas dobles *" "*.
* **encabezados:** Número de filas de encabezado (usualmente *1*).

#### Cláusulas principales (en orden estricto de escritura)

1. `SELECT`: Elige qué columnas mostrar (`*` muestra todas). Las columnas se nombran por su letra (`A, B, C`) o como (`Col1, Col2, Col3`) si los datos vienen de otra fórmula.

2. `WHERE`: Filtra filas según condiciones (`=`, `>`, `<`, `contains`, `and`, `or`). **Nota**: Los textos van entre comillas simples *'Texto'*.

3. `GROUP BY`: Agrupa resultados para usar funciones como `SUM()`, `COUNT()`, `AVG()`, `MAX()`, `MIN()`.

4. `ORDER BY`: Ordena resultados (`ASC` ascendente, `DESC` descendente).

5. `LIMIT`: Limita la cantidad de filas devueltas (ideal para hacer un "Top 5")

6. `LABEL`: Renombra los encabezados de la tabla resultante.

#### Ejemplos prácticos de `QUERY`

* **Filtrar y ordenar:** Mostrar fecha (B), asesor (C) y monto (E) de ventas mayores a $ 100.000, ordenadas de mayor a menor.

```excel-formula
=QUERY(A1:F; "
SELECT B, C, E
WHERE E > 100000
ORDER BY E DESC
"; 1)
```

* **Agrupar y resumir (Tablas dinámicas):** Total vendido y número de ventas por cada asesor.

```excel-formula
=QUERY(A1:F; "
SELECT C, SUM(E), COUNT(E)
WHERE C IS NOT NULL
GROUP BY C
ORDER BY SUM(E) DESC
LABEL SUM(E) 'Total Ventas', COUNT(E) 'Cantidad'
"; 1)
```

* **Filtrar por texto parcial**

```excel-formula
=QUERY(A1:F; "
SELECT *
WHERE D contains 'Soporte'
"; 1)
```

### 🛠️ Práctica del Módulo 2

1. Crear una pestaña *"Catalogo"* con el nombre de cada asesor y su meta mensual o zona asignada.

2. En la pestaña de datos limpios, usar `ARRAYFORMULA` y `BUSCARX` para traer automáticamente la zona de cada asesor.

3. Crea una pestaña *"Tabla_Maestra_BI"* y construir 2 consultas con `QUERY`:

   * Una tabla resumen con las ventas totales y promedio por categoría.
   * Un top 3 de las ventas más altas registradas.

## Módulo 3: Reportes profesionales y visualización
