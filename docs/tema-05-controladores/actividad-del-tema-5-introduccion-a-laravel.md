# Práctica: Controladores y Rutas con la tabla `employees`

## Objetivo de la actividad

![Actividad en el aula virtual](../assets/beteta/comun/tarea.png)

Ampliar el circuito MVC trabajando con la tabla `employees` creada en el Tema 4. Implementarás **rutas** y un **controlador** que devuelvan listados ordenados y filtrados, y mostrarás los datos en una **vista Blade** mediante una tabla HTML con columnas homogéneas.

Al finalizar, serás capaz de:

- Definir rutas que invocan métodos de un controlador.
- Devolver listados ordenados por diferentes criterios.
- Aplicar filtros sobre consultas de Eloquent.
- Presentar los datos en una vista con una tabla HTML clara y consistente.

---

## Requisitos previos

1. **Base de datos**: acceso a la base `laravel` (la que creaste en el tema 4 y tienes en `DB_DATABASE` del `.env`).

2. **Tabla `employees`** creada mediante migraciones (del Tema 4) con la siguiente estructura:

| Campo | Tipo | Restricciones |
|---|---|---|
| `emp_id` | `integer` | Clave primaria, no autoincremental, no nulo |
| `emp_firstname` | `string(100)` | No nulo |
| `emp_lastname` | `string(100)` | No nulo |
| `emp_birth_date` | `date` | No nulo |
| `emp_hire_date` | `date` | No nulo |
| `salary` | `float` | No nulo (como en la actividad del tema 4) |
| `created_at` | `timestamp` | Automático |
| `updated_at` | `timestamp` | Automático |

1. **Modelo `Employee`** configurado y operativo (tabla, clave primaria, tipos y asignación masiva coherentes con la estructura anterior).

2. **Datos de prueba**: Carga de datos de prueba: importa el anexo SQL.

    **info:** "Importar datos de prueba"

    > Lo más rápido es utilizar alguna extensión para vsCode como "SQLTools" o "MySQL" para conectarte a la base de datos y ejecutar el script SQL que se proporciona al final de esta actividad.

    ![Extensiones para VSCode](../assets/beteta/T05/img02.png)

Datos de prueba: En los recursos de esta actividad hay un fichero [`employees.sql`](../assets/beteta/T05/employees.sql) con 100 empleados ficticios para importar en la tabla `employees`.

!!! tip "Importarlo desde la terminal, sin extensiones"

    Guarda `employees.sql` en la carpeta `docker/scripts/` de tu proyecto (dentro del contenedor de MySQL es `/scripts`) y ejecuta:

    ```bash
    docker compose exec mysql sh -c "mysql -ualumno -palumno laravel < /scripts/employees.sql"
    ```

    Para comprobarlo: `docker compose exec mysql mysql -ualumno -palumno laravel -e "SELECT COUNT(*) FROM employees;"` debe devolver `100`.

---

## Instrucciones paso a paso

### 1. Crear el controlador `EmployeeController`

Crea un controlador para centralizar la lógica de consulta de empleados. Dentro de él implementarás, como mínimo, los métodos que devuelvan colecciones de empleados según los criterios indicados más abajo. Cada método debe:

- Obtener los empleados aplicando el **criterio de ordenación o filtrado** correspondiente.
- Enviar el resultado a una **vista Blade** común (ver punto 3) mediante una variable llamada exactamente `employees`.

Métodos a implementar:

1. **Listado por ID ascendente** Nombre sugerido del método: `byId`. Comportamiento: devuelve todos los empleados ordenados por `emp_id` de menor a mayor.

2. **Listado por apellidos y nombre** Nombre sugerido del método: `byLastName`. Comportamiento: devuelve todos los empleados ordenados por `emp_lastname` (ascendente) y, en caso de empate, por `emp_firstname` (ascendente).

3. **Subconjunto por letra inicial de apellido** Nombre sugerido del método: `lastNameStartsWith`. Comportamiento: devuelve solo los empleados cuyo `emp_lastname` **empiece por la letra “A”**, ordenados por `emp_lastname` y `emp_firstname` (ascendente). **Nota**: en este tema el valor “A” es fijo. Las rutas con parámetros dinámicos se verán más adelante.

4. **Subconjunto por año de nacimiento** Nombre sugerido del método: `bornIn`. Comportamiento: devuelve solo los empleados **nacidos en el año 1990**, ordenados por `emp_lastname` y `emp_firstname` (ascendente). **Nota**: el año “1990” es fijo en esta práctica (los parámetros dinámicos se verán más adelante).

Todos los métodos devolverán la misma vista (ver punto 3) y **no** deben repetir lógica de presentación en el controlador.

---

### 2. Definir las rutas

Declara rutas **GET** que apunten a los métodos anteriores. Usa exactamente estas URL para homogeneizar correcciones:

| Ruta | Método del controlador | Descripción |
|---|---|---|
| `/employees/by-id` | `byId` | Listado ordenado por `emp_id` ascendente. |
| `/employees/by-lastname` | `byLastName` | Listado ordenado por apellidos y nombre. |
| `/employees/filter-letter` | `lastNameStartsWith` | Subconjunto: apellidos que empiezan por “A”. |
| `/employees/filter-year` | `bornIn` | Subconjunto: nacidos en el año 1990. |

Requisitos de las rutas:

- Todas deben retornar **la misma vista** con la variable `employees`.
- Usa **nombres de ruta** coherentes para cada una (por ejemplo, `employees.byId`, `employees.byLastName`, `employees.starts`, `employees.born`).

---

### 3. Crear la vista `employees/index.blade.php`

Crea una vista única para los cuatro casos. Esta vista debe:

1. Mostrar un **título** claro del listado.

2. Si no hay registros en `employees`, mostrar un **mensaje**: “No hay empleados que cumplan el criterio.”

3. En caso contrario, presentar una **tabla HTML** con las siguientes columnas y en este orden exacto:

| Columna mostrada | Procede del campo |
|---|---|
| **ID** | `emp_id` |
| **Apellidos** | `emp_lastname` |
| **Nombre** | `emp_firstname` |
| **Edad** | calculada a partir de `emp_birth_date` |
| **Fecha de contratación** | `emp_hire_date` formateada en `YYYY-MM-DD` |

1. Mostrar, sobre la tabla o como “caption”, el **total de registros** del listado.

Notas de presentación:

- La **Edad** debe calcularse a partir de la fecha de nacimiento. Puedes calcularla en el controlador o en la vista, pero debe mostrarse como número entero de años.
- La **Fecha de contratación** debe mostrarse en formato `YYYY-MM-DD`.
- Usa una **tabla legible**: cabecera con títulos, filas con celdas alineadas, y un estilo simple pero claro. No es necesario usar CSS avanzado.

---

## Comprobaciones

Verifica manualmente que:

1. **/employees/by-id** Muestra todos los registros ordenados por ID ascendente y las 5 columnas requeridas.

2. **/employees/by-lastname** Muestra todos los registros ordenados por apellidos y, en empates, por nombre. Se ven las 5 columnas.

3. **/employees/filter-letter** Muestra solo apellidos que empiezan por **A**. Ordenación por apellidos y nombre.

4. **/employees/filter-year** Muestra únicamente los empleados nacidos en **1990**. Ordenación por apellidos y nombre.

5. En todos los casos:

6. Se muestra el **total** de registros listados.

7. Si no hay coincidencias, aparece el **mensaje** de “No hay empleados que cumplan el criterio.”

---

## Entrega

Sube a la plataforma:

1. **Capturas de pantalla** de cada ruta funcionando:

2. `/employees/by-id`

3. `/employees/by-lastname`

4. `/employees/filter-letter`

5. `/employees/filter-year`

6. **Listado de rutas** definido (solo nombres y URIs, sin código fuente).

7. **Descripción breve** de cómo calculas la **Edad** y cómo **formateas** la **Fecha de contratación** (dos o tres líneas).

8. **Evidencia de datos cargados**: captura del total de filas o vista parcial de la tabla `employees` en tu gestor de BD.

---

## Calificación

Esta actividad se califica como **Hecho / No hecho**. Está **hecha** si cumple todos estos puntos:

- **Controlador creado**: implementa los métodos solicitados con la lógica de ordenación/filtrado.
- **Rutas definidas**: las cuatro rutas existen y funcionan con las URLs indicadas.
- **Ordenaciones correctas**: listado por ID y por apellidos/nombre cumplen el criterio.
- **Subconjuntos correctos**: filtros por inicial “A” y por año 1990 devuelven resultados coherentes.
- **Vista y presentación**: tabla con 5 columnas correctas, total visible y manejo de vacío adecuado.
- **Claridad global**: entrega ordenada, capturas legibles y sin ambigüedades.

Si falta alguno, la actividad queda como **No hecho**.

---
