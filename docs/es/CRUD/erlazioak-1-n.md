# TxurdiGest · Relación 1:N

Recuerda cómo está diseñada la base de datos de la aplicación TxurdiGest.

![Diagrama entidad-relación de TxurdiGest](../../images/TxurdiGest_ER_eguneratua.png)

Un profesor puede tener varios módulos. Cada módulo necesita un profesor. Por eso, colocaremos la clave externa `teacher_id` en la tabla `modules`.

Para crear la relación, tenemos que crear las migraciones de `teachers` y `modules`, y sus modelos.

## 1. Migración de profesores (Teacher), modelo, controlador y rutas

Usaremos los mismos pasos que seguimos con los estudiantes. Por ahora, prepara la estructura y deja las vistas para más adelante.

```bash
php artisan make:model Teacher -m
php artisan make:controller TeacherController --model=Teacher --resource
```

1. Completa la migración de la tabla `teachers`. Añade `id`, `name` (máximo 100 caracteres), `email` (único) y las marcas de tiempo.
2. Añade `name` y `email` a la lista `$fillable` del modelo `Teacher`.
3. Importa `TeacherController` al principio de `routes/web.php` y registra las rutas del recurso.

```php
Route::resource('teachers', TeacherController::class);
```

## 2. Migración de módulos y clave externa (Module)

Crea el modelo `Module` y su migración después de la migración de profesores, porque la columna `modules.teacher_id` hará referencia a `teachers.id`.

```bash
php artisan make:model Module -m
```

En la migración de módulos, completa los métodos `up()` y `down()`.

```php
public function up()
{
    Schema::create('modules', function (Blueprint $table) {
        $table->id();
        $table->string('name', 100);
        $table->string('code', 20)->unique();
        $table->foreignId('teacher_id')->constrained()->restrictOnDelete();
        $table->timestamps();
    });
}

public function down()
{
    Schema::dropIfExists('modules');
}
```

La llamada `foreignId('teacher_id')` crea la columna. La llamada `constrained()` la vincula con la columna `teachers.id`, porque Laravel deduce la tabla a partir del nombre `teacher_id`.

| Opción | ¿Qué ocurre al eliminar al profesor? |
| --- | --- |
| `restrictOnDelete()` | La base de datos impide la eliminación si el profesor tiene algún módulo asignado. |
| `cascadeOnDelete()` | Se eliminan el profesor y todos los módulos que tiene asignados. |
| `nullOnDelete()` | Se elimina el profesor, se conservan los módulos y el valor de `teacher_id` pasa a ser `null`. Usa `->nullable()` antes de `->constrained()`. |
| `noActionOnDelete()` | La base de datos impide la eliminación cuando comprueba la clave externa si algún módulo todavía hace referencia al profesor. |

En TxurdiGest usamos `restrictOnDelete()`. Como cada módulo necesita un profesor, antes de eliminar a un profesor asigna sus módulos a otro.

[Laravel · Claves externas](https://laravel.com/docs/13.x/migrations#foreign-key-constraints)

```bash
php artisan migrate
```

## 3. Definir la relación en ambos modelos

En el archivo `app/Models/Module.php`, añade `name`, `code` y `teacher_id` a la lista `$fillable`. Añade este método dentro de la clase `Module`.

```php
public function teacher()
{
    return $this->belongsTo(Teacher::class);
}
```

En el archivo `app/Models/Teacher.php`, añade este método dentro de la clase `Teacher`.

```php
public function modules()
{
    return $this->hasMany(Module::class);
}
```

La propiedad `$module->teacher` devuelve un profesor. La propiedad `$teacher->modules` devuelve la colección de módulos asignados a ese profesor; puede estar vacía.

## 4. Preparar los CRUD de profesores y módulos

Crea el controlador de módulos.

```bash
php artisan make:controller ModuleController --model=Module --resource
```

Importa `ModuleController` al principio de `routes/web.php` y añade sus rutas.

```php
Route::resource('modules', ModuleController::class);
```

Ahora debéis crear los CRUD completos de `Teacher` y `Module`.

En el formulario de profesores, usa `name` y `email`. En el formulario de módulos, además de los campos `name` y `code`, usa un `<select>` llamado `teacher_id`.

Pasa la lista de profesores a la vista desde los métodos `create()` y `edit()` de `ModuleController`. Muestra el nombre del profesor en cada opción y envía su ID. En el formulario de edición, deja seleccionado el profesor asignado.

## 5. Mostrar los datos relacionados en las fichas

### Lista de todos los módulos con sus profesores

Al igual que en la lista de estudiantes, en el método `index()` podemos obtener únicamente los módulos.

```php
public function index()
{
    $modules = Module::orderBy('name')->get();

    return view('modules.index', compact('modules'));
}
```

Cuando el bucle de la vista usa `$module->teacher->name`, Eloquent carga el profesor de cada módulo. Por ejemplo, si hay 10 módulos, hará una consulta para obtener los módulos y otras 10 consultas para obtener los profesores uno por uno. Esto se conoce como el **problema de las consultas N+1**.

En el método `ModuleController::index()`, usa `with('teacher')` para cargar de una vez los profesores de todos los módulos. Así, la vista puede mostrar el nombre del profesor de cada módulo sin hacer otra consulta por cada uno.

```php
public function index()
{
    $modules = Module::with('teacher')->orderBy('name')->get();

    return view('modules.index', compact('modules'));
}
```

En el archivo `resources/views/modules/index.blade.php`, añade el nombre del profesor dentro del bucle `@foreach ($modules as $module)` que ya tienes.

```blade
{{ $module->teacher->name }}
```

### El profesor en la ficha del módulo

El método `ModuleController::show()` pasa el módulo a la vista. Cuando la vista usa `$module->teacher` por primera vez, Eloquent cargará el profesor correspondiente.

```php
public function show(Module $module)
{
    return view('modules.show', compact('module'));
}
```

En el archivo `resources/views/modules/show.blade.php`, añade el nombre del profesor y un enlace a su ficha.

```blade
<p>
    Profesor:
    <a href="{{ route('teachers.show', $module->teacher) }}">
        {{ $module->teacher->name }}
    </a>
</p>
```

### Todos los módulos del profesor en su ficha

En el archivo `resources/views/teachers/show.blade.php`, añade esta lista.

```blade
<h2>Módulos asignados</h2>
<ul>
    @forelse ($teacher->modules as $module)
        <li><a href="{{ route('modules.show', $module) }}">{{ $module->name }}</a></li>
    @empty
        <li>El profesor no tiene ningún módulo asignado.</li>
    @endforelse
</ul>
```

[Laravel 13 · Relaciones Eloquent](https://laravel.com/docs/13.x/eloquent-relationships)

[Anterior · CRUD de estudiantes](all-show-create-edit-delete-adibideekin.md) | [Siguiente · Relación N:M y matrículas](erlazioak-n-m.md)
