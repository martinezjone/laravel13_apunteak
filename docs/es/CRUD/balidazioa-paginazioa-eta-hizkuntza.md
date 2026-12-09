# TxurdiGest · Paginación, validación, idioma e imágenes

## Consultas de estudiantes con Eloquent

Incluiremos algunos ejemplos para trabajar con Eloquent. La tabla `students` tiene las columnas `birth_date` y `city`. Calcularemos la edad a partir de la fecha de nacimiento y utilizaremos `city` para buscar por municipio.

```php
use App\Models\Student;

// Obtener todos los estudiantes ordenados por nombre.
$students = Student::orderBy('name')->get();

// Obtener todos los estudiantes ordenados por nombre, en orden descendente.
$students = Student::orderBy('name', 'desc')->get();

// Obtener únicamente el nombre y la fecha de nacimiento de todos los estudiantes.
$students = Student::select('name', 'birth_date')->get();

// Obtener los estudiantes de Bilbao.
$students = Student::where('city', 'Bilbo')->get();

// Obtener los estudiantes de Bilbao o Basauri.
$students = Student::where('city', 'Bilbo')
    ->orWhere('city', 'Basauri')
    ->get();

// Obtener los estudiantes cuyo nombre contiene «Jon».
$students = Student::where('name', 'like', '%Jon%')->get();

// Obtener el primer estudiante que cumple la misma condición, ordenado por ID.
// Si no existe ninguno, el método first() devuelve null.
$student = Student::where('city', 'Basauri')
    ->orderBy('id')
    ->first();

// Contar el número de estudiantes.
$studentCount = Student::count();

// Obtener los primeros 10 estudiantes, ordenados por ID.
$students = Student::orderBy('id')->limit(10)->get();
```

## Paginación

En el método `StudentController::index()`, sustituye la consulta `Student::all()`. Ordenaremos los estudiantes por nombre y mostraremos como máximo diez por página.

```php
public function index()
{
    $students = Student::orderBy('name')->paginate(10);

    return view('students.index', compact('students'));
}
```

Utiliza la vista existente `resources/views/students/index.blade.php`. El bucle de la lista mostrará los estudiantes de la página actual. Añade esta llamada debajo de la lista para crear los enlaces entre páginas.

```blade
{{ $students->links() }}
```

Abre `/students` y prueba el enlace a la segunda página. Para que aparezcan los enlaces debe haber más de diez estudiantes.

### Estilos de paginación

La llamada `links()` crea los enlaces. Las vistas predeterminadas de Laravel utilizan clases de Tailwind para definir su aspecto. En el ejercicio podemos añadir los estilos básicos al archivo `public/css/app.css`, que ya cargamos. Para ello, envuelve la llamada en un elemento con la clase `students-pagination`.

```blade
<div class="students-pagination">
    {{ $students->links() }}
</div>
```

Añade este CSS para separar la lista de los enlaces y ajustar el tamaño de las flechas.

```css
.students-pagination {
    margin-top: 1rem;
}

.students-pagination svg {
    width: 1rem;
    height: 1rem;
    vertical-align: middle;
}
```

## Validación

Ya tenemos preparados los formularios para crear y editar estudiantes. Ahora comprobaremos en el servidor los datos enviados antes de guardarlos en la base de datos.

### 1. Validar un estudiante nuevo

En el archivo `app/Http/Controllers/StudentController.php`, sustituye el método `store()`. Introduce las reglas de validación en el array que pasamos a la llamada `$request->validate()`. Cada clave debe coincidir con el atributo `name` de un campo del formulario.

```php
public function store(Request $request)
{
    $validated = $request->validate([
        'name' => ['required', 'string', 'max:100'],
        'email' => ['required', 'email', 'max:255', 'unique:students,email'],
        'birth_date' => ['required', 'date'],
        'city' => ['required', 'string', 'max:100'],
    ]);

    Student::create($validated);

    return to_route('students.index');
}
```

| Campo | Qué se valida |
| --- | --- |
| `name` | Texto obligatorio, de 100 caracteres como máximo. |
| `email` | Dirección de correo válida y única en la tabla correspondiente. Al editar, se debe aceptar la dirección del registro actual. |
| `birth_date` | Fecha válida obligatoria. |
| `city` | Texto obligatorio, de 100 caracteres como máximo. |

Si la validación es correcta, el método `validate()` devuelve el array con los datos validados y lo pasamos a `create()`. Si falla, Laravel devuelve al usuario al formulario, con los mensajes de error y los valores enviados guardados en la sesión. En ese caso no se ejecuta la llamada `create()`.

### 2. Validar el estudiante editado

Añade `use Illuminate\Validation\Rule;` entre las importaciones del controlador. Después, sustituye el método `update()`.

```php
public function update(Request $request, Student $student)
{
    $validated = $request->validate([
        'name' => ['required', 'string', 'max:100'],
        'email' => [
            'required',
            'email',
            'max:255',
            Rule::unique('students', 'email')->ignore($student),
        ],
        'birth_date' => ['required', 'date'],
        'city' => ['required', 'string', 'max:100'],
    ]);

    $student->update($validated);

    return to_route('students.show', $student)->with('status', 'Estudiante guardado.');
}
```

La llamada `ignore($student)` excluye al estudiante que estamos editando al comprobar que el correo electrónico sea único. De este modo, el estudiante puede mantener su propia dirección y, si utiliza la dirección de otro estudiante, la validación fallará.

### 3. Mostrar los mensajes de error en el formulario

Las vistas de creación y edición comparten `resources/views/students/_form.blade.php`. Puedes elegir una de estas dos formas para mostrar los errores.

**Campo por campo.** Añade el bloque `@error` debajo del campo correspondiente. Por ejemplo, en el campo `email`, coloca este bloque después de la etiqueta `<input>`.

```blade
@error('email')
    <p class="error" role="alert">{{ $message }}</p>
@enderror
```

Repite el bloque en los demás campos, sustituyendo `email` por `name`, `birth_date` o `city`.

**Todos los errores en una lista.** Coloca este bloque al principio de `_form.blade.php`, antes del primer campo.

```blade
@if ($errors->any())
    <ul class="error" role="alert">
        @foreach ($errors->all() as $error)
            <li>{{ $error }}</li>
        @endforeach
    </ul>
@endif
```

La llamada `old('email', $student->email ?? '')` de la vista recupera la dirección del último envío. Al abrir el formulario por primera vez, muestra la dirección del estudiante al editar y queda vacía al crear uno nuevo.

## Validación (FormRequest)

Lo que recomienda Laravel, y lo más habitual en la práctica, es usar clases `FormRequest`, sobre todo cuando hay muchas reglas o se repiten entre `store()` y `update()`. En un formulario sencillo y puntual, el `$request->validate()` directo del apartado anterior también es válido.

### 1. Crear las clases FormRequest

Desde la terminal, ejecuta estos dos comandos en la raíz del proyecto.

```bash
php artisan make:request StoreStudentRequest
php artisan make:request UpdateStudentRequest
```

Los comandos crean los archivos `app/Http/Requests/StoreStudentRequest.php` y `UpdateStudentRequest.php`.

### 2. Trasladar las reglas

En la clase `StoreStudentRequest`, coloca las mismas reglas que teníamos en el método `store()`.

```php
namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class StoreStudentRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'name' => ['required', 'string', 'max:100'],
            'email' => ['required', 'email', 'max:255', 'unique:students,email'],
            'birth_date' => ['required', 'date'],
            'city' => ['required', 'string', 'max:100'],
        ];
    }
}
```

El método `authorize()` controla si el usuario tiene permiso para hacer la petición. Los permisos suelen gestionarse con Policies, por eso aquí devolveremos siempre `true`.

En la clase `UpdateStudentRequest`, utiliza `Rule::unique()->ignore()` para excluir al estudiante que estamos editando. En este caso no disponemos del parámetro `Student $student` del controlador, así que obtendremos el ID del estudiante desde la ruta con `$this->route()`.

```php
namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class UpdateStudentRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'name' => ['required', 'string', 'max:100'],
            'email' => [
                'required',
                'email',
                'max:255',
                Rule::unique('students', 'email')->ignore($this->route('student')),
            ],
            'birth_date' => ['required', 'date'],
            'city' => ['required', 'string', 'max:100'],
        ];
    }
}
```

### 3. Simplificar el controlador

En `StudentController.php`, importa las dos clases nuevas y cambia el parámetro de los métodos `store()` y `update()`. Laravel ejecuta la validación automáticamente antes de llamar al método del controlador.

```php
use App\Http\Requests\StoreStudentRequest;
use App\Http\Requests\UpdateStudentRequest;

public function store(StoreStudentRequest $request)
{
    Student::create($request->validated());

    return to_route('students.index');
}

public function update(UpdateStudentRequest $request, Student $student)
{
    $student->update($request->validated());

    return to_route('students.show', $student)->with('status', 'Estudiante guardado.');
}
```

El método `validated()` devuelve el mismo array de datos validados que antes devolvía `$request->validate()`. Si la validación falla, Laravel devuelve al usuario al formulario igual que en el apartado anterior; el código Blade para mostrar los errores no cambia.

### 4. Mensajes y atributos en la propia clase (opcional)

Si necesitas un mensaje o un atributo especial solo para una petición concreta, añade los métodos `messages()` o `attributes()` en la propia clase `FormRequest`.

```php
public function messages(): array
{
    return [
        'email.unique' => 'Esa dirección de correo ya está registrada.',
    ];
}
```

En este proyecto, los nombres de los campos ya están centralizados en la sección `attributes` del archivo `lang/eu/validation.php`, válidos para todos los idiomas; por eso no es necesario añadir el método `attributes()` en cada FormRequest.

## Idioma

### Mensajes de validación en euskera

Al probar el formulario, los mensajes de validación aparecerán en inglés de forma predeterminada. Utilizaremos Laravel-Lang para instalar las traducciones al euskera de los mensajes de Laravel. [Laravel-Lang · Idiomas disponibles](https://laravel-lang.com/available-locales)

**1. Instalar las traducciones.** Ejecuta este comando en la raíz del proyecto.

```bash
composer require --dev laravel-lang/lang
php artisan lang:add eu
```

El comando `lang:add eu` crea la carpeta `lang/eu`, incluido el archivo `validation.php`. Si también quieres editar los archivos en inglés, puedes utilizar `php artisan lang:publish`. [Laravel-Lang · Instalar traducciones](https://laravel-lang.com/translations)

**2. Elegir el idioma de la aplicación.** Cambia estos valores en el archivo `.env`.

```dotenv
APP_LOCALE=eu
APP_FALLBACK_LOCALE=en
```

Si quieres utilizar el español como idioma alternativo, ejecuta `php artisan lang:add es` y establece `APP_FALLBACK_LOCALE=es`. Si la configuración está almacenada en caché, ejecuta `php artisan config:clear`. [Laravel · Configuración del idioma](https://laravel.com/docs/13.x/localization#configuring-the-locale)

**3. Personalizar los nombres de los campos.** En el archivo `lang/eu/validation.php`, añade estos nombres en euskera dentro de la sección `attributes` que ya existe.

```php
'attributes' => [
    'name' => 'izen-abizenak',
    'email' => 'helbide elektronikoa',
    'birth_date' => 'jaiotze-data',
    'city' => 'udalerria',
],
```

Si el mensaje contiene `:attribute`, Laravel colocará el nombre correspondiente en su lugar. Prueba el formulario de nuevo con una dirección de correo electrónico que ya hayas utilizado. Para traducir textos escritos directamente en las plantillas Blade, utiliza las claves de traducción de la siguiente sección.

### Pasar los textos de la interfaz al archivo de traducciones

En lugar de escribir directamente «Guardar» como texto de interfaz, usaremos una clave de traducción. Las claves se escribirán en inglés. Para empezar, añade `lang/eu/ui.php`:

```php
<?php

return [
    'home' => 'Hasiera',
    'students' => 'Ikasleak',
    'teachers' => 'Irakasleak',
    'modules' => 'Moduluak',
    'save' => 'Gorde',
    'cancel' => 'Utzi',
    'student_saved' => 'Ikaslea gorde da.',
];
```

En el archivo `lang/es/ui.php`, utiliza las mismas claves:

```php
<?php

return [
    'home' => 'Inicio',
    'students' => 'Alumnado',
    'teachers' => 'Profesorado',
    'modules' => 'Módulos',
    'save' => 'Guardar',
    'cancel' => 'Cancelar',
    'student_saved' => 'Se ha guardado el registro del alumno.',
];
```

Por ejemplo, sustituye el botón por `<button type="submit">{{ __('ui.save') }}</button>`. Al guardar el estudiante, utiliza `->with('status', __('ui.student_saved'))`. Prueba la traducción desde Tinker sin cambiar permanentemente la configuración:

```php
__('ui.save', [], 'eu');
__('ui.save', [], 'es');
```

En clase, pasa los textos de navegación y los títulos a sus claves correspondientes. El archivo en castellano es un ejemplo para añadir un segundo idioma. El idioma predeterminado de la interfaz del ejercicio es el euskera.



[Laravel 13 · Paginación](https://laravel.com/docs/13.x/pagination) · [Validación](https://laravel.com/docs/13.x/validation) · [FormRequest](https://laravel.com/docs/13.x/validation#form-request-validation) · [Idioma](https://laravel.com/docs/13.x/localization)

[Anterior · Relación N:M y matrículas](erlazioak-n-m.md)
