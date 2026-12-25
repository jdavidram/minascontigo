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

**Objetivo:** Aprender a utilizar el gráfico adecuado según la naturaleza del dato, estructurar visualmente un tablero ejecutivo y construir un dashboard interactivo en Looker Studio.

### Arquitectura de un dashboard: ¿Qué gráfico usar según el dato?

Un buen dashboard responde preguntas de negocio en menos de 20 segundos. Antes de abrir Locker Studio, define qué quieres comunicar:

| Tipo de análisis / dato      | ¿Qué quieres mostrar?                                   | Gráfico recomendado                                                            | ¿Qué evitar?                                   |
| ---------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------ | ---------------------------------------------- |
| Indicador clave único        | Un número total, porcentaje o variación vs meta         | Tarjeta de resultados (Scorecard)                                              | Gráficos circulares para un solo dato          |
| Evolución en el tiempo       | Tendencias diarias, semanales o mensuales               | Gráfico de líneas o áreas                                                      | Gráficos de torta para series de tiempo        |
| Comparación entre categorías | Ranking de asesores productos o sedes                   | Gráfico de barras horizontales (si hay muchas categorías) o verticales         | Barras 3D o con demasiados colores sin sentido |
| Composición / proporción     | Participación de cada parte sobre un 100%               | Gráfico circular (Torta) o de anillo (máximo 4-5 categorias) o barras apiladas | Tortas con 10 o más segmentos ilegibles        |
| Detalle granular             | Registros específicos, facturas o listas de seguimiento | Tabla con barras o mapas de calor                                              | Tablas gigantes sin filtros                    |

#### Reglas de diseño visual (Layout)

* **Lectura en "Z" o en "F":** Coloca los KPIs (tarjetas de resumen) en la parte superior, los gráficos de tendencia y comparación en el centro y las tablas de detalle en la parte inferior.

* **Regla de los 3 colores:** Usa 1 color principal (marca), 1 color de acento (para resaltar lo importante) y tonos neutros (grises/blancos) para el resto.

* **Menos es más:** Si un gráfico no ayuda a tomar una decisión, eliminalo.

### Funcionamiento de Locker Studio

1. Conexión a fuentes de datos

   * Ingresar a lookerstudio.google.com

   * Crear -> Informe -> Seleccionar conector **Hojas de cálculo de Google**

   * Seleccionar el archivo y la pestaña limpia (ej: *"Database"*)

> [!IMPORTANT]
> Verificar que los tipos de campo estén bien detectados (*Fecha* como fecha, *Monto* como número o moneda, *Ciudad* como categoría o geográfico)

2. Dimensiones vs métricas

   * **Dimensiones (verde):** Son las categorias o atributos por los cuales agrupas los datos (ej: Fecha, Asesor, Categoria, Estado).

   * **Métricas (azul):** Son los valores numéricos que se miden o calculan (ej: Suma de monto, recuento de registros, promedio).

3. **Campos calculados:** Permiten crear fórmulas dentro de Looker Studio sin tocar Google Sheets.

   * Ir a Recurso -> Gestionar las fuentes de datos añadidas -> Editar -> Añadir un campo.

   * **Ej: (Ticket promedio):** 'SUM(Monto) / COUNT(ID_venta)'

4. Interactividad para el usuario final

   * **Control de filtro por periodo:** Permite al usuario elegir rangos de fechas (Ej: "Este mes", "Últimos 30 días").

   * **Listas desplegables (controles):** Permiten filtrar todo el dashboard por Asesor, Sede o Categoría.

   * **Filtros cruzados:** Activar la opción *Aplicar filtro cruzado* en los gráficos para que al hacer click en una barra, todo el tablero se filtre automáticamente.

5. Publicación y actualización

   * **Frecuencia de actualización:** Por defecto, Looker Studio actualiza los datos de Google Sheets cada 15 minutos, pero se puede forzar con el botón *Actualizar datos* ($\circlearrowright$).

   * **Compartir:** Configurar permisos de visualización mediante enlace o programar en envío automático por correo electrónico en formato PDF (Programar entrega).

### 🛠️ Proyecto final del taller

Conectar la hoja trabajada en los modulos 1 y 2 a **Looker Studio** y construir un dashboard de 1 página que incluya:

1. **Encabezado:** Título del tablero, logotipo o ícono, control de filtro por *Fecha* y filtro desplegable por *Categoría*.

2. **Fila superior (KPIs):** 3 tarjetas de resultados (Total ventas, Cantidad de operaciones, Ticket promedio).

3. **Fila central (Análisis visual):**

   * Un gráfico de líneas mostrando la evolución de ventas por fecha.

   * Un gráfico de barras horizontales comparando el rendimiento por Asesor.

4. **Fila inferior (Detalle):** Una tabla interactiva con los registros filtrables y formato condicional en la columna de monto.

## ✅ Checklist de verificación antes de entregar un dashboard

* [ ] ¿Los datos de origen provienen de una pestaña limpia y sin celdas combinadas?

* [ ] ¿Todas las fechas y números tienen el formato correcto en Looker Studio?

* [ ] ¿Los títulos de cada gráfico explican claramente qué se está viendo?

* [ ] ¿Los filtros de fecha y categoría afectan correctamente a todos los gráficos?

* [ ] ¿El tablero se entiende sin necesidad de que alguien lo explique verbalmente?
