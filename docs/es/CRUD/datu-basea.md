# TxurdiGest · Base de datos

Primero prepararemos la tabla `students` para hacer el CRUD de estudiantes en el siguiente apartado. Más adelante añadiremos los profesores, los módulos y las matrículas.

## Configurar MySQL

Inicia MySQL en MAMP y crea una base de datos vacía llamada `txurdigest` en phpMyAdmin. Adapta el archivo `.env` al puerto y a las credenciales de tu instalación.

```dotenv
APP_NAME=TxurdiGest
APP_LOCALE=eu
APP_FALLBACK_LOCALE=en

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=txurdigest
DB_USERNAME=root
DB_PASSWORD=root
```

## Migración

Una vez configurada la base de datos, podemos crear la migración con este comando.

```bash
php artisan make:migration create_students_table
```

También puedes crear el modelo y la migración juntos con la opción `-m`. Si ya has creado la migración con el comando anterior, usa `php artisan make:model Student` para crear solo el modelo.

```bash
php artisan make:model Student -m
```

### Migración create_students_table.php

Completa el archivo `database/migrations/…_create_students_table.php` con las columnas de la tabla `students`.

```php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('students', function (Blueprint $table) {
            $table->id();
            $table->string('name', 100);
            $table->string('email')->unique();
            $table->date('birth_date');
            $table->string('city', 100);
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('students');
    }
};
```

Ahora ejecuta la migración.

```bash
php artisan migrate
```

## Modelo Student

`app/Models/Student.php`

```php
    namespace App\Models;

    use Illuminate\Database\Eloquent\Factories\HasFactory;
    use Illuminate\Database\Eloquent\Model;

    class Student extends Model
    {
        use HasFactory;
        protected $fillable = ['name', 'email', 'birth_date' , 'city'];
    }
```

Eloquent vincula el modelo `Student` con la tabla `students`. La lista `$fillable` indica qué atributos se pueden asignar en bloque con `create()` y `update()`.

## Seeder y factory

Con el seeder insertaremos datos conocidos. Con la factory crearemos registros para probar el listado y la paginación.

```bash
php artisan make:seeder StudentSeeder
php artisan make:factory StudentFactory
```

### database/seeders/StudentSeeder.php

```php
namespace Database\Seeders;

use App\Models\Student;
use Illuminate\Database\Seeder;

class StudentSeeder extends Seeder
{

    public function run(): void
    {
        Student::create([
            'name' => 'Jon Bilbao',
            'email' => 'jon@example.test',
            'birth_date' => '2006-03-15',
            'city' => 'Bilbo',
        ]);

        Student::create([
            'name' => 'Ane Etxeberria',
            'email' => 'ane@example.test',
            'birth_date' => '2005-11-08',
            'city' => 'Basauri',
        ]);
    }
}
```

### database/factories/StudentFactory.php

```php

namespace Database\Factories;

use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Str;

class StudentFactory extends Factory
{
    public function definition(): array
    {
        return [
            'name' => fake()->name(),
            'email' => Str::uuid() . '@example.test',
            'birth_date' => fake()->dateTimeBetween('-30 years', '-18 years')->format('Y-m-d'),
            'city' => fake()->randomElement(['Bilbo', 'Basauri', 'Barakaldo', 'Getxo', 'Galdakao']),
        ];
    }
}
```

En `database/seeders/DatabaseSeeder.php`, sustituye el método `run()` inicial. Añade `use App\Models\Student;` y elimina la importación de `User`, que ya no se utiliza.

```php
public function run(): void
{
    $this->call(StudentSeeder::class);

    if (Student::count() < 20) {
        Student::factory()->count(20 - Student::count())->create();
    }
}
```

```bash
php artisan db:seed
```

[Laravel 13 · Migraciones](https://laravel.com/docs/13.x/migrations) · [Seeders](https://laravel.com/docs/13.x/seeding) · [Factories](https://laravel.com/docs/13.x/eloquent-factories)

 [Siguiente · CRUD de estudiantes](all-show-create-edit-delete-adibideekin.md)
