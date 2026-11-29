# Proyecto final: gestión de préstamos

!!! abstract "Qué vas a conseguir"
    Una aplicación Laravel completa en la que los usuarios **piden prestados** artículos de un catálogo y el administrador lo gestiona todo. Es el proyecto de la 2ª evaluación y sirve para demostrar lo que has aprendido en los temas 3 a 11.

    - **Abre:** viernes 29/01 · **Cierra:** lunes 15/02 a las 09:00.
    - **Defensa oral:** 15 y 17/02, junto con el test de Laravel.

## 1. La idea

Todo el grupo hace **la misma aplicación** (mismas tablas, mismas reglas y mismos requisitos), pero **cada uno elige qué se presta**:

| Ejemplo de temática | Categorías | Artículos |
|---|---|---|
| Biblioteca | Novela, Cómic, Ensayo, Infantil | Libros |
| Material deportivo | Balones, Raquetas, Fitness, Acuáticos | Material |
| Taller | Eléctricas, Manuales, Medición, Jardín | Herramientas |
| Videojuegos | Aventura, Deportes, Estrategia, Party | Juegos |
| Aula de informática | Portátiles, Tabletas, Cámaras, Cables | Equipos |

Elige la tuya y **cambia los nombres** de tablas, modelos y vistas para que encajen (por ejemplo `libros` en lugar de `articulos`). En este enunciado se usan los nombres genéricos `categorias`, `articulos` y `prestamos`.

!!! info "¿Qué tiene de nuevo respecto a la tienda?"
    En la tienda solo había un CRUD. Aquí los registros **tienen dueño** (cada préstamo es de un usuario), **cambian de estado** (activo, devuelto, vencido) y hay **reglas** que la aplicación tiene que hacer cumplir: no prestar lo que no hay, no pasarse del límite de préstamos, no ver los préstamos de otro.

## 2. Las tablas

```mermaid
erDiagram
    USERS ||--o{ PRESTAMOS : "pide"
    CATEGORIAS ||--o{ ARTICULOS : "agrupa"
    ARTICULOS ||--o{ PRESTAMOS : "se presta en"
    USERS {
        bigint id PK
        string name
        string email
        string role "user | admin"
    }
    CATEGORIAS {
        bigint id PK
        string nombre "único"
    }
    ARTICULOS {
        bigint id PK
        bigint categoria_id FK
        string titulo
        text descripcion
        int ejemplares "cuántas unidades tiene"
    }
    PRESTAMOS {
        bigint id PK
        bigint user_id FK
        bigint articulo_id FK
        date fecha_prestamo
        date fecha_devolucion_prevista
        datetime devuelto_en "null mientras no se devuelve"
    }
```

Puedes añadir campos propios (autor, marca, plataforma…), pero **no quitar** ninguno de los de la tabla.

Tres conceptos que vas a usar todo el rato:

| Concepto | Cómo se sabe |
|---|---|
| Préstamo **activo** | `devuelto_en` es `null` |
| Préstamo **vencido** | está activo y `fecha_devolucion_prevista` es anterior a hoy |
| Ejemplares **disponibles** de un artículo | `ejemplares` menos el número de préstamos activos de ese artículo |

## 3. Quién puede hacer qué

| Acción | Visitante | Usuario | Admin |
|---|:-:|:-:|:-:|
| Ver el catálogo, filtrar por categoría y ver el detalle de un artículo (con los disponibles) | ✅ | ✅ | ✅ |
| Pedir un préstamo | | ✅ | ✅ |
| Ver «Mis préstamos» y devolver uno suyo | | ✅ | ✅ |
| Ver o devolver un préstamo **de otro usuario** | | ❌ 403 | ✅ |
| CRUD de categorías y de artículos | | ❌ 403 | ✅ |
| Ver todos los préstamos y los vencidos | | ❌ 403 | ✅ |

## 4. Reglas de negocio

La aplicación (y la API) tienen que hacer cumplir estas reglas. Si alguna no se cumple, se vuelve atrás con un **mensaje de error** claro, nunca con un error 500.

1. La **fecha de devolución prevista** es obligatoria, posterior a hoy y como mucho **30 días** después.
2. No se presta un artículo que no tiene **ejemplares disponibles**.
3. Un usuario no puede tener más de **3 préstamos activos**.
4. No se borra una **categoría que tiene artículos**.
5. Al devolver un préstamo se guarda la fecha y hora en `devuelto_en`; un préstamo ya devuelto no se puede devolver otra vez.

!!! tip "Pistas"
    - Regla 1: en el Form Request, `after:today` y `before_or_equal:` con la fecha de dentro de 30 días (`now()->addDays(30)->toDateString()`).
    - Reglas 2 y 3: compruébalas en el `store()` **antes** de crear el préstamo, contando con la relación, por ejemplo `$articulo->prestamos()->whereNull('devuelto_en')->count()`.
    - Regla 4: `$categoria->articulos()->exists()` antes de borrar.
    - Propietario: como el `EsAdmin` del tema 11, con `abort(403)` cuando el préstamo no es del usuario y el usuario no es admin.

## 5. Fases de trabajo

Haz **al menos un commit por fase**, con un mensaje que diga qué has hecho. Se revisa el historial de commits.

### Fase 0 · Proyecto nuevo, Breeze y repositorio

- Crea un **proyecto Laravel nuevo** con el entorno Docker del [tema 2](../tema-02-frameworks-laravel/2-2-configuracion-del-entorno-de-trabajo-con-docker.md) y una base de datos MySQL propia.
- **Instala Breeze ahora**, antes de escribir nada tuyo ([tema 11](../tema-11-login-roles/11-1-login-y-roles.md)). Breeze sobrescribe `routes/web.php` y los layouts; si lo instalas al principio, no pierdes trabajo.
- Crea el repositorio en GitHub y sube el primer commit.

!!! success "Comprueba"
    Puedes registrarte, iniciar sesión y cerrarla en `http://localhost:8080`.

### Fase 1 · Diseño (tema 3)

- Un **layout** propio con la temática que has elegido.
- **Partials**: menú, pie y mensajes flash.
- Al menos **un componente** propio (por ejemplo, la tarjeta de un artículo).

### Fase 2 · Migraciones y modelos (temas 4 y 5.2)

- Migraciones de `categorias`, `articulos` y `prestamos`, con **claves foráneas** (`foreignId(...)->constrained(...)`), y la migración que añade `role` a `users`.
- Modelos `Categoria`, `Articulo` y `Prestamo` con `$fillable` y las relaciones:

| Modelo | Relaciones |
|---|---|
| `Categoria` | `hasMany(Articulo::class)` |
| `Articulo` | `belongsTo(Categoria::class)` y `hasMany(Prestamo::class)` |
| `Prestamo` | `belongsTo(User::class)` y `belongsTo(Articulo::class)` |
| `User` | `hasMany(Prestamo::class)` y el método `isAdmin()` |

### Fase 3 · Datos de prueba (tema 9)

Factories y seeders para tener, con un solo `php artisan migrate:fresh --seed`:

- 1 administrador y 3 usuarios con email y contraseña conocidos (van en el README).
- 4 categorías **de tu temática** (no texto aleatorio).
- Al menos 20 artículos repartidos entre las categorías.
- Unos 30 préstamos: algunos **devueltos**, algunos **activos** y algunos **vencidos**. Para forzar un caso concreto, pasa los valores a `create([...])`.

### Fase 4 · Catálogo público (temas 5 y 6)

- Listado de artículos con su categoría, usando `with('categoria')` para no repetir consultas.
- Filtro por categoría.
- Detalle de un artículo con los **ejemplares disponibles**.

### Fase 5 · Gestión del admin (temas 6, 7 y 11)

- CRUD completo de **categorías** y de **artículos** con `Route::resource`.
- **Form Requests** con mensajes en español; `old()` y `@error` en los formularios; mensajes flash al crear, editar y borrar.
- Middleware `admin` para que solo el administrador entre; los botones de gestión solo se ven si eres admin.
- Regla 4 (no borrar categorías con artículos).

### Fase 6 · Préstamos

- Desde el detalle de un artículo, un formulario para **pedirlo** (solo con sesión iniciada) con la fecha de devolución prevista.
- **Mis préstamos**: los del usuario, separados en activos y devueltos, con los vencidos resaltados y un botón **Devolver**.
- **Todos los préstamos** (solo admin), con un filtro de vencidos.
- Reglas 1, 2, 3 y 5, y la comprobación de propietario (403).

### Fase 7 · API REST con Sanctum (tema 8)

Sigue el ejemplo de notas de la lección [8.2](../tema-08-api-rest/8-2-apis-con-sanctum-introduccion-a-laravel.md):

| Método | Ruta | Acceso | Qué hace |
|---|---|---|---|
| POST | `/api/login` | público | devuelve un token |
| GET | `/api/categorias` | público | lista las categorías |
| GET | `/api/articulos` | público | lista los artículos con su categoría y sus disponibles |
| GET | `/api/articulos/{articulo}` | público | detalle de un artículo |
| GET | `/api/me` | token | el usuario del token |
| POST | `/api/logout` | token | borra el token |
| GET | `/api/prestamos` | token | **solo** los préstamos del usuario del token |
| POST | `/api/prestamos` | token | pide un préstamo (mismas reglas que en la web) |
| GET | `/api/prestamos/{prestamo}` | token | detalle; 403 si no es suyo |
| PATCH | `/api/prestamos/{prestamo}/devolver` | token | lo marca como devuelto |

- Respuestas con **API Resources** (`ArticuloResource`, `PrestamoResource`…).
- Códigos correctos: 200, 201 al crear, 401 sin token, 403 si no es suyo, 404 si no existe, 422 si falla la validación o una regla.
- Un archivo **`prestamos.rest`** (REST Client) que pruebe todas las rutas de la tabla, también los casos de error.

### Fase 8 · README

El `README.md` del repositorio debe tener:

1. **Descripción** de tu temática y de lo que hace la aplicación.
2. **Tecnologías** usadas.
3. **Instalación con Docker** paso a paso, desde clonar hasta `migrate:fresh --seed`.
4. **Usuarios de prueba** (admin y usuarios) con su contraseña.
5. **Tabla de pruebas de la API**: cada petición del `prestamos.rest`, el código esperado y el obtenido.
6. **Capturas** de las pantallas principales.

### Voluntario · Despliegue en Render (tema 10)

Despliega la aplicación como en la [actividad 10](../tema-10-despliegue/10-5-actividad-del-tema-10-introduccion-a-laravel.md) y pon el enlace en el README. Cuenta como **mejora de nota**.

## 6. Entrega

En la tarea de Aules «Proyecto final: tu tienda en Laravel», entrega el **enlace a tu repositorio de GitHub**. Lo que se corrige es lo que haya en el repositorio a la hora de cierre.

!!! warning "Antes de entregar"
    - Clona tu repositorio en otra carpeta y sigue tu propio README: si no arranca, el profesorado tampoco podrá arrancarlo.
    - No subas el archivo `.env` (sí el `.env.example`).
    - Comprueba que `migrate:fresh --seed` funciona desde cero.

## 7. Defensa oral

El 15 o el 17/02 enseñarás tu aplicación funcionando y responderás preguntas sobre **tu propio código**: por qué una relación es `hasMany` o `belongsTo`, dónde compruebas una regla, qué hace un middleware, qué devuelve la API en cada caso… Si no sabes explicar una parte, esa parte no cuenta.

## 8. Cómo se evalúa

El proyecto se califica **sobre 10** con esta guía de evaluación (es la misma que verás en Aules):

| Criterio | Fase | Puntos |
|---|---|---|
| Entorno, repositorio y commits por fase | 0 | 0,5 |
| Diseño: layout, partials y componentes | 1 | 0,8 |
| Migraciones, modelos y relaciones | 2 | 1,2 |
| Datos de prueba: factories y seeders | 3 | 0,8 |
| Catálogo público | 4 | 0,8 |
| Gestión del administrador (CRUD, validaciones, middleware, regla 4) | 5 | 1,4 |
| Préstamos y reglas de negocio (reglas 1, 2, 3, 5 y propietario) | 6 | 1,5 |
| API REST con Sanctum y `prestamos.rest` | 7 | 1,5 |
| README | 8 | 0,5 |
| Defensa oral | — | 1 |
| **Total** | | **10** |

- Lo que no sepas explicar en la defensa no cuenta, aunque funcione.
- Una regla que acaba en un error 500 en lugar de un mensaje cuenta como no hecha.
- **Render (voluntario):** hasta **1 punto más** como mejora de nota. Se suma a la nota del proyecto, que como máximo queda en 10.
