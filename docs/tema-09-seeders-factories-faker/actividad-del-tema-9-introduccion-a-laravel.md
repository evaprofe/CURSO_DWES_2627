# Práctica: Generación de Datos Aleatorios con Factory, Seeder y Faker

## Objetivo de la actividad

El objetivo de esta práctica es que el alumno aprenda a **automatizar la creación de datos en la base de datos** mediante el uso de **factories, seeders y Faker** en Laravel.

Al finalizar la actividad, el alumno será capaz de:

- Crear migraciones y modelos para poblar tablas con datos realistas.
- Configurar una **factory** para generar datos de prueba automáticos.
- Crear un **seeder** que utilice la factory para insertar múltiples registros.
- Utilizar **Faker** para generar nombres, correos, textos y números aleatorios.
- Ejecutar seeders desde Artisan y verificar los resultados en la base de datos.

---

## Instrucciones paso a paso

!!! info "Trabajamos sobre la tabla `employees` del tema 4"

    En el curso original esta actividad creaba un modelo `Employee` y una tabla `employees` nuevos, con otros campos. Como en nuestro proyecto **ya existen** (actividades 4 y 5), `make:model Employee` fallaría y las dos tablas chocarían. Por eso aquí generamos datos para la tabla `employees` que ya tienes: `emp_id`, `emp_firstname`, `emp_lastname`, `emp_birth_date`, `emp_hire_date` y `salary`.

    Recuerda que los comandos de Artisan se ejecutan dentro del contenedor: `docker compose exec php php artisan ...`.

### 1. Faker en castellano

Faker genera los datos en inglés salvo que le indiques otro idioma. En el archivo `.env` cambia:

```text
APP_FAKER_LOCALE=es_ES
```

Así los nombres y apellidos serán españoles (Lucía, Martínez…).

---

### 2. Preparar el modelo `Employee` para usar factories

Abre `app/Models/Employee.php` y añade el *trait* `HasFactory`. El resto del modelo (tabla, clave primaria, `$fillable`, etc.) se queda como en el tema 4:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Employee extends Model
{
    use HasFactory;

    // ... propiedades del tema 4: $table, $primaryKey, $incrementing, $keyType, $fillable, $casts
}
```

---

### 3. Crear la Factory

1. Crea una **factory** asociada al modelo `Employee`:

    ```bash
    php artisan make:factory EmployeeFactory --model=Employee
    ```

2. Abre `database/factories/EmployeeFactory.php` y define los datos que generará **Faker**:

    ```php
    public function definition(): array
    {
        // La clave no es autoincremental: la damos nosotros.
        // Empezamos en el mayor emp_id que ya hay en la tabla + 1 (y como mínimo en 1000),
        // así nunca se repite aunque ejecutes el seeder varias veces.
        static $siguienteId = null;
        $siguienteId ??= max(1000, (int) Employee::max('emp_id') + 1);

        return [
            'emp_id' => $siguienteId++,
            'emp_firstname' => fake()->firstName(),
            'emp_lastname' => fake()->lastName() . ' ' . fake()->lastName(),
            'emp_birth_date' => fake()->dateTimeBetween('-60 years', '-20 years'),
            'emp_hire_date' => fake()->dateTimeBetween('-15 years', 'now'),
            'salary' => fake()->randomFloat(2, 20000, 60000),
        ];
    }
    ```

**Explicación rápida**:

- `fake()` devuelve el generador de Faker (equivale a `$this->faker`).
- `static $siguienteId`: una variable que conserva su valor entre llamada y llamada; cada empleado recibe el siguiente número. Necesitas `use App\Models\Employee;` al principio del archivo.
- ¿Por qué no `fake()->unique()->numberBetween(...)`? Porque `unique()` solo evita repetidos **dentro de la misma ejecución**: la segunda vez que lanzas el seeder puede volver a sacar un número que ya está en la tabla y falla con «Duplicate entry … for key 'employees.PRIMARY'».
- `firstName()` y `lastName()`: nombres y apellidos reales del idioma elegido.
- `dateTimeBetween()`: una fecha aleatoria entre dos momentos.
- `randomFloat(2, min, max)`: un número con 2 decimales entre los valores dados.

---

### 4. Crear el Seeder

1. Crea un seeder específico para empleados:

    ```bash
    php artisan make:seeder EmployeeSeeder
    ```

2. Abre `database/seeders/EmployeeSeeder.php` y añade:

    ```php
    use App\Models\Employee;

    public function run(): void
    {
        Employee::factory()->count(100)->create();
    }
    ```

Esto generará **100 registros aleatorios** usando la factory.

---

### 5. Registrar el seeder en `DatabaseSeeder`

Abre `database/seeders/DatabaseSeeder.php`. Laravel ya trae ahí la creación de un usuario de prueba (`test@example.com`). Déjalo así y añade la llamada a tu seeder:

```php
public function run(): void
{
    User::firstOrCreate(
        ['email' => 'test@example.com'],
        ['name' => 'Test User', 'password' => bcrypt('password')]
    );

    $this->call(EmployeeSeeder::class);
}
```

!!! warning "¿Por qué `firstOrCreate`?"

    El email de `users` es único. Con el `User::factory()->create(...)` que trae Laravel, la segunda vez que ejecutes `db:seed` fallaría con «Duplicate entry 'test@example.com'». `firstOrCreate` solo lo crea si no existe.

---

### 6. Ejecutar los seeders

1. Ejecuta solo el seeder de empleados:

    ```bash
    php artisan db:seed --class=EmployeeSeeder
    ```

2. O todos los seeders registrados en `DatabaseSeeder`:

    ```bash
    php artisan db:seed
    ```

3. Comprueba que se han añadido 100 empleados. Si tenías los 101 de las actividades 4 y 5, ahora habrá 201:

    ```bash
    docker compose exec mysql mysql -ualumno -palumno laravel -e "SELECT COUNT(*) FROM employees;"
    ```

    También puedes verlos en `/employees/by-id`, la página de la actividad 5.

---

### 7. (Opcional) Reiniciar las migraciones y seeders

```bash
php artisan migrate:fresh --seed
```

Esto **borra todas las tablas**, las vuelve a crear y ejecuta `DatabaseSeeder`. Ojo: perderás también los productos que hayas creado y los empleados importados de `employees.sql` (puedes volver a importarlos como en la actividad 5).

---

## Entrega

- Captura del código del modelo, factory y seeder.
- Captura de la tabla `employees` (o de `/employees/by-id`) mostrando al menos 10 registros generados.
- Evidencia de ejecución del comando `php artisan db:seed`.

---

## Calificación

Esta actividad se califica como **Hecho / No hecho**. Está **hecha** si cumple todos estos puntos:

- **Modelo `Employee` preparado**: añade `HasFactory` y conserva la configuración del tema 4.
- **Factory funcional y coherente**: genera todos los campos de `employees`, con `emp_id` único y datos realistas en castellano.
- **Seeder funcional**: crea 100 empleados y está registrado en `DatabaseSeeder.php` sin romper el usuario de prueba.
- **Verificación y ejecución**: evidencia de `php artisan db:seed` y de los datos en la base de datos o en el listado.

Si falta alguno, la actividad queda como **No hecho**.
