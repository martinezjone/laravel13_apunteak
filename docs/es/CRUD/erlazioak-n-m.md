# TxurdiGest · Relación N:M y matrículas

Un estudiante puede cursar varios módulos y en cada módulo puede haber varios estudiantes. Cada relación es una fila de la tabla intermedia `module_student`.

## 1. Crear la tabla intermedia de matrículas

Según la convención de Laravel, para nombrar una tabla intermedia (tabla `pivot`), se toman los nombres de ambos modelos en singular y en minúsculas, se ordenan alfabéticamente y se unen con un guion bajo. Para los modelos `Module` y `Student`, `module` va primero y `student` después. Por eso, el nombre de la tabla es `module_student`.

Para nombrar la migración, coloca el nombre de la tabla entre `create_` y `_table`. En este caso, `create_module_student_table`.

```bash
php artisan make:migration create_module_student_table
```

Métodos de la migración:

```php
public function up()
{
    Schema::create('module_student', function (Blueprint $table) {
        $table->foreignId('module_id')->constrained()->cascadeOnDelete();
        $table->foreignId('student_id')->constrained()->cascadeOnDelete();
        $table->primary(['module_id', 'student_id']);
    });
}

public function down()
{
    Schema::dropIfExists('module_student');
}
```

`module_id` y `student_id` forman conjuntamente la clave primaria. Así, un estudiante no puede matricularse dos veces en el mismo módulo.

Al eliminar un estudiante o un módulo, la opción `cascadeOnDelete()` elimina sus filas de matrícula. Los registros principales del otro lado se conservan.

Ejecuta `php artisan migrate`.

## 2. Definir la relación en ambos modelos

Añade el método `modules()` en el archivo `app/Models/Student.php`.

```php
public function modules()
{
    return $this->belongsToMany(Module::class);
}
```

Añade el método `students()` en el archivo `app/Models/Module.php`.

```php
public function students()
{
    return $this->belongsToMany(Student::class);
}
```

## 3. Matricular estudiantes en módulos

Usamos `StudentController` para gestionar los datos del estudiante. Como las matrículas tienen su propio formulario y rutas, usaremos `EnrollmentController` para gestionar las relaciones entre estudiantes y módulos. El método `edit()` muestra el formulario y el método `update()` guarda la lista de módulos seleccionados.

```bash
php artisan make:controller EnrollmentController
```

Añade la importación y las dos rutas en el archivo `routes/web.php`:

```php
use App\Http\Controllers\EnrollmentController;

Route::get('/students/{student}/enrollments/edit', [EnrollmentController::class, 'edit'])
    ->name('students.enrollments.edit');

Route::put('/students/{student}/enrollments', [EnrollmentController::class, 'update'])
    ->name('students.enrollments.update');
```

Partiremos de la lista de estudiantes. En el archivo `resources/views/students/index.blade.php`, añade este enlace junto a las acciones de cada estudiante, dentro del bucle.

```blade
<a href="{{ route('students.enrollments.edit', $student) }}">Editar matrículas</a>
```

El enlace abre el formulario de matrículas de ese estudiante. Muestra cada módulo con una casilla y marca los módulos en los que ya está matriculado. Así, se pueden añadir y quitar matrículas desde el mismo formulario.

En el archivo `app/Http/Controllers/EnrollmentController.php`, el método `edit()` pasa a la vista todos los módulos y los ID de los módulos seleccionados por el estudiante. El método `update()` actualiza las matrículas mediante `sync()` y vuelve a la ficha del estudiante.

```php
<?php

namespace App\Http\Controllers;

use App\Models\Module;
use App\Models\Student;
use Illuminate\Http\Request;

class EnrollmentController extends Controller
{
    public function edit(Student $student)
    {
        $modules = Module::orderBy('name')->get();
        $enrolledModuleIds = $student->modules()->pluck('modules.id')->all();

        return view('enrollments.edit', compact('student', 'modules', 'enrolledModuleIds'));
    }

    public function update(Request $request, Student $student)
    {
        $student->modules()->sync($request->input('module_id', []));

        return to_route('students.show', $student)->with('status', 'Matrículas guardadas.');
    }
}
```

La llamada `pluck('modules.id')` obtiene únicamente los ID de los módulos asociados al estudiante. La llamada `all()` convierte la colección en un array (por ejemplo, `[2, 5]`). La vista usa ese array para marcar las casillas de los módulos que ya están asignados.

Las casillas con el nombre `module_id[]` envían los ID de los módulos seleccionados. El estudiante se obtiene de la ruta, mediante el parámetro `Student $student`. Si se desmarcan todas las casillas, la petición no envía `module_id`. En ese caso, `input('module_id', [])` devuelve un array vacío y `sync([])` elimina todas las matrículas del estudiante.

`resources/views/enrollments/edit.blade.php`

```blade
@extends('layouts.app')

@section('title', 'Editar matrículas')

@section('content')
    <h1>{{ $student->name }} · Editar matrículas</h1>

    <form method="POST" action="{{ route('students.enrollments.update', $student) }}">
        @csrf
        @method('PUT')

        <fieldset>
            <legend>Módulos</legend>
            @forelse ($modules as $module)
                <label for="module_id_{{ $module->id }}">
                    <input type="checkbox" id="module_id_{{ $module->id }}" name="module_id[]"
                        value="{{ $module->id }}" @checked(in_array($module->id, $enrolledModuleIds))>
                    {{ $module->code }} · {{ $module->name }}
                </label>
            @empty
                <p>No hay módulos. Crea primero un módulo.</p>
            @endforelse
        </fieldset>

        <button type="submit">Guardar</button>
        <a href="{{ route('students.show', $student) }}">Cancelar</a>
    </form>
@endsection
```

### Métodos para gestionar matrículas

Estos métodos se usan en la relación `$student->modules()`. El formulario usa `sync()` porque recibe la lista completa de los módulos seleccionados.

El método `sync()` compara esa lista con las matrículas actuales del estudiante. Añade las relaciones que faltan (`attach`), elimina las que no aparecen en la lista (`detach`) y mantiene las que están en ambas. Por ejemplo, si el estudiante está matriculado en los módulos 2 y 5, la llamada `sync([5, 8])` elimina la matrícula del módulo 2, mantiene la del módulo 5 y añade la del módulo 8.

| Método | Efecto |
| --- | --- |
| `attach($moduleId)` | Matricula al estudiante en el módulo indicado. Si la relación ya existe, la base de datos rechaza la inserción. |
| `detach($moduleId)` | Elimina la relación entre el estudiante y el módulo indicado. |
| `sync([$moduleId, $otherModuleId])` | Deja al estudiante matriculado en los módulos de la lista y elimina las demás matrículas. |
| `syncWithoutDetaching([$moduleId])` | Añade la matrícula del módulo si falta, conservando las que ya tiene. |

### Matrículas de prueba con un seeder

Crea `EnrollmentSeeder` con este comando.

```bash
php artisan make:seeder EnrollmentSeeder
```

En el archivo `database/seeders/EnrollmentSeeder.php`, importa `App\Models\Module` y `App\Models\Student`, y completa el método `run()`. El ejemplo usa los estudiantes Jon y Ane y los módulos `DWS` y `DWC`, creados previamente.

```php
public function run()
{
    $jon = Student::where('email', 'jon@example.test')->firstOrFail();
    $ane = Student::where('email', 'ane@example.test')->firstOrFail();
    $dws = Module::where('code', 'DWS')->firstOrFail();
    $dwc = Module::where('code', 'DWC')->firstOrFail();

    $dws->students()->attach([$jon->id, $ane->id]);
    $dwc->students()->attach([$jon->id]);
}
```

Ejecuta `php artisan db:seed --class=EnrollmentSeeder` cuando aún no se hayan creado esas matrículas. Pasamos un array de ID de estudiantes a la llamada `attach()` del módulo. Si quieres volver a ejecutar el seeder, usa `syncWithoutDetaching()` en lugar de `attach()` para conservar las relaciones existentes y evitar duplicados.

## 4. Mostrar las matrículas en ambas fichas

Añade la lista de módulos en el archivo `resources/views/students/show.blade.php`.

```blade
<h2>Módulos en los que está matriculado</h2>
<ul>
    @forelse ($student->modules as $module)
        <li><a href="{{ route('modules.show', $module) }}">{{ $module->name }}</a></li>
    @empty
        <li>El estudiante no está matriculado en ningún módulo.</li>
    @endforelse
</ul>
```

Añade la lista de estudiantes en el archivo `resources/views/modules/show.blade.php`.

```blade
<h2>Estudiantes matriculados</h2>
<ul>
    @forelse ($module->students as $student)
        <li><a href="{{ route('students.show', $student) }}">{{ $student->name }}</a></li>
    @empty
        <li>No hay estudiantes matriculados.</li>
    @endforelse
</ul>
```

## Añadir una nota a la tabla intermedia

Hasta ahora, la tabla intermedia `module_student` relacionaba al estudiante con el módulo. Ahora añadiremos la columna `grade` para guardar la nota de cada matrícula. Un mismo estudiante puede tener una nota distinta en cada módulo. La columna aceptará `null` porque es posible que todavía no se haya asignado una nota.

```bash
php artisan make:migration add_grade_to_module_student_table --table=module_student
```

```php
public function up()
{
    Schema::table('module_student', function (Blueprint $table) {
        $table->unsignedTinyInteger('grade')->nullable();
    });
}

public function down()
{
    Schema::table('module_student', function (Blueprint $table) {
        $table->dropColumn('grade');
    });
}
```

!!! tip "Colocar la columna en una posición concreta"
    En la migración anterior, la columna `grade` se crea al final de la tabla por defecto. Si se quiere colocar justo después de un campo concreto (por ejemplo, detrás de `student_id`), hay que añadir el método `after()`:

    ```php
    $table->unsignedTinyInteger('grade')->nullable()->after('student_id');
    ```

    Ten en cuenta que `after()` solo funciona con el motor MySQL/MariaDB. Si se usa SQLite o PostgreSQL, la posición física de la columna se ignora, pero no da error.

Ejecuta `php artisan migrate`. Añade `->withPivot('grade')` al final de las dos llamadas a `belongsToMany()`. Las matrículas existentes tendrán `null` en el campo de la nota.

Por ejemplo, en el archivo `app/Models/Student.php`, el método `modules()` quedará así:

```php
public function modules()
{
    return $this->belongsToMany(Module::class)
        ->withPivot('grade');
}
```

Haz el mismo cambio en el método `students()` del modelo `Module`. Gracias a `withPivot()`, podemos usar `$module->pivot->grade` para leer la nota en el bucle de módulos del estudiante. Si se mantiene la matrícula, la llamada a `sync()` conserva su nota. Al eliminar la matrícula, también se borra la nota.

### Práctica en clase · Pantalla de notas del estudiante

1. Añade un enlace **Notas** en la ficha del estudiante. El enlace abrirá la pantalla de notas de ese estudiante.
2. Prepara la ruta, el método del controlador y la vista Blade. Muestra el nombre del estudiante y, para cada matrícula, el nombre del módulo y la nota. Si la nota es `null`, muestra «Sin calificar». `0` es una nota válida.
3. Para editar la nota desde la pantalla, prepara un formulario y un método para guardarla. Comprueba que el módulo está asignado al estudiante, valida la nota como un número entero entre 0 y 10 y usa `updateExistingPivot()` para actualizar la nota de una matrícula existente.

### Solución paso a paso · Pantalla de notas

Partimos de la migración que añade `grade` a `module_student` y de las relaciones con `withPivot('grade')`. La nota pertenece a cada matrícula. Por ejemplo, dos módulos del mismo estudiante pueden tener notas distintas.

#### 1. Añadir las rutas

En `routes/web.php`, junto a las rutas de matrículas, añade un `GET` para abrir la pantalla y un `PUT` para guardar una nota. Reutiliza el import de `App\Http\Controllers\EnrollmentController`.

```php
Route::get('/students/{student}/grades', [EnrollmentController::class, 'editGrades'])
    ->name('students.grades.edit');

Route::put('/students/{student}/modules/{module}/grade', [EnrollmentController::class, 'updateGrade'])
    ->name('students.grades.update');
```

La primera ruta recibe al estudiante. La segunda recibe también el módulo porque el par estudiante y módulo identifica la matrícula. Laravel resuelve ambos parámetros como modelos. El controlador comprueba después que existe la matrícula.

#### 2. Enlazar la pantalla desde la ficha

En `resources/views/students/show.blade.php`, añade el enlace junto a las acciones existentes:

```blade
<a href="{{ route('students.grades.edit', $student) }}">Notas</a>
```

Por ejemplo, para el estudiante 7, `route()` genera `/students/7/grades`.

#### 3. Abrir la vista desde el controlador

En `app/Http/Controllers/EnrollmentController.php`, añade este método:

```php
public function editGrades(Student $student)
{
    return view('enrollments.grades', compact('student'));
}
```

`compact('student')` pasa el estudiante a Blade. La vista recorre `$student->modules` y lee la nota de cada matrícula mediante `$module->pivot->grade`.

#### 4. Crear la vista Blade

Crea `resources/views/enrollments/grades.blade.php`. Cada matrícula tiene su formulario y su propio botón **Guardar**.

```blade
@extends('layouts.app')

@section('title', 'Notas')

@section('content')
    <h1>{{ $student->name }} · Notas</h1>

    @if (session('status'))
        <p class="status">{{ session('status') }}</p>
    @endif

    @if ($errors->any())
        <ul class="error" role="alert">
            @foreach ($errors->all() as $error)
                <li>{{ $error }}</li>
            @endforeach
        </ul>
    @endif

    @forelse ($student->modules as $module)
        <form method="POST" action="{{ route('students.grades.update', [$student, $module]) }}">
            @csrf
            @method('PUT')

            <label for="grade_{{ $module->id }}">
                {{ $module->code }} · {{ $module->name }} ·
                {{ $module->pivot->grade ?? 'Sin calificar' }}
            </label>

            <input
                type="number"
                id="grade_{{ $module->id }}"
                name="grade"
                min="0"
                max="10"
                step="1"
                value="{{ $module->pivot->grade }}"
            >

            <button type="submit">Guardar</button>
        </form>
    @empty
        <p>El estudiante no está matriculado en ningún módulo.</p>
    @endforelse

    <p>
        <a href="{{ route('students.show', $student) }}">Volver a la ficha</a>
    </p>
@endsection
```

- `?? 'Sin calificar'` usa ese texto cuando la nota es `null`. Una nota de `0` se muestra como `0`.
- `@csrf` incluye el token del formulario y `@method('PUT')` permite que Laravel trate el envío como `PUT`.
- Cada campo muestra el valor guardado de su matrícula. Como todos se llaman `grade`, usar `old('grade')` sin distinguir el módulo podría mostrar el mismo valor en todas las filas tras un error.

#### 5. Validar y actualizar la nota

En `EnrollmentController.php`, comprueba los imports y añade solo los que falten:

```php
use App\Models\Module;
use App\Models\Student;
use Illuminate\Http\Request;
```

Después, añade el método que guarda una nota:

```php
public function updateGrade(Request $request, Student $student, Module $module)
{
    $student->modules()
        ->where('modules.id', $module->id)
        ->firstOrFail();

    $validated = $request->validate([
        'grade' => ['present', 'nullable', 'integer', 'min:0', 'max:10'],
    ]);

    $student->modules()->updateExistingPivot($module->id, [
        'grade' => $validated['grade'],
    ]);

    return to_route('students.grades.edit', $student)
        ->with('status', 'Se ha guardado la nota.');
}
```

1. La consulta parte de `$student->modules()`. Si el módulo existe pero el estudiante no está matriculado en él, `firstOrFail()` devuelve un `404`.
2. `present` exige que la petición incluya el campo `grade`. `nullable` permite dejarlo vacío y quitar la calificación. Si hay un valor, debe ser un entero del `0` al `10`.
3. `updateExistingPivot()` actualiza la nota en la fila existente de `module_student`. La redirección vuelve a la pantalla de notas y muestra el mensaje de confirmación.

Por ejemplo, guardar `0` muestra un cero, vaciar el campo muestra «Sin calificar» y enviar `11` provoca un error de validación. En ese último caso se conserva la nota anterior.

[Laravel 13 · Relaciones N:M](https://laravel.com/docs/13.x/eloquent-relationships#many-to-many)

[Anterior · Relación 1:N](erlazioak-1-n.md) | [Siguiente · Imagen del estudiante](ikaslearen-argazkia.md)
