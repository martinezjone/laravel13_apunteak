# TxurdiGest · Imagen del estudiante

Al crear o editar un estudiante, podremos subir una foto de forma opcional. Guardaremos el archivo en el disco `public` de Laravel y en la base de datos almacenaremos únicamente su ruta relativa, por ejemplo, `students/abc123.jpg`.

## 1. Preparar la base de datos y el disco público

```bash
php artisan make:migration add_photo_path_to_students_table --table=students
```

```php
public function up()
{
    Schema::table('students', function (Blueprint $table) {
        $table->string('photo_path')->nullable();
    });
}

public function down()
{
    Schema::table('students', function (Blueprint $table) {
        $table->dropColumn('photo_path');
    });
}
```

Añade `photo_path` a la lista `$fillable` del modelo `Student`. El valor será `null` para los estudiantes que no tengan foto.

```bash
php artisan migrate
php artisan storage:link
```

Con la configuración predeterminada, los archivos se guardarán en la carpeta `storage/app/public/students`. El comando `storage:link` crea el enlace `public/storage`, para que el navegador pueda acceder al archivo desde la URL `/storage/students/...`. Usa imágenes de prueba, ya que esa URL es pública.

[Laravel · Disco público](https://laravel.com/docs/13.x/filesystem#the-public-disk)

## 2. Añadir el campo de foto a los formularios

Añade `enctype="multipart/form-data"` a la etiqueta `<form>` de las vistas para crear y editar estudiantes. Por ejemplo, en la vista de creación:

```blade
<form method="POST" action="{{ route('students.store') }}" enctype="multipart/form-data">
```

En el archivo `resources/views/students/_form.blade.php`, añade el campo de foto:

```blade
<label for="photo">Foto (opcional)</label>
<input type="file" id="photo" name="photo" accept="image/jpeg,image/png,image/webp">
@error('photo')
    <p class="error">{{ $message }}</p>
@enderror
```

El atributo `accept` sugiere un formato al selector de archivos. También validaremos el archivo en el servidor.

## 3. Guardar la foto al crear un estudiante

En los métodos `store()` y `update()` de `StudentController`, añade esta regla al array `$request->validate([...])` existente. El tamaño máximo es de 2 MB.

```php
'photo' => ['nullable', File::image()->max(2 * 1024)],
```

!!! info "El builder de validación `File::image()`"
    Laravel 13 ofrece la clase `Illuminate\Validation\Rules\File` para escribir reglas de validación de forma más legible. Es equivalente a las reglas con strings `'image', 'mimes:jpg,jpeg,png,webp', 'max:2048'`, pero más clara. Ambas formas son válidas; esta es el estilo que Laravel promueve en sus últimas versiones.

Añade `use Illuminate\Support\Facades\Storage;` y `use Illuminate\Validation\Rules\File;` a las importaciones del controlador. En el método `store()`, después de la validación y antes de `return`, sustituye la llamada simple a `Student::create($validated)` por este bloque:

```php
unset($validated['photo']);

if ($request->hasFile('photo')) {
    $validated['photo_path'] = $request->file('photo')->store('students', 'public') ?: null;
}

Student::create($validated);
```

La llamada `store('students', 'public')` genera un nombre único y devuelve la ruta relativa. `photo` es el archivo del formulario y `photo_path`, la ruta que guardaremos en la base de datos. [Laravel · Subida de archivos](https://laravel.com/docs/13.x/filesystem#file-uploads)

## 4. Mostrar la foto en la ficha del estudiante

En el archivo `resources/views/students/show.blade.php`, añade:

```blade
@if ($student->photo_path)
    <img src="{{ asset('storage/' . $student->photo_path) }}"
        alt="Imagen del estudiante {{ $student->name }}" width="160">
@endif
```

!!! warning "Instalaciones en subcarpetas con MAMP"
    `Storage::disk('public')->url(...)` parece la opción "más limpia" (abstrae la configuración del disco), pero ese valor se construye directamente a partir de la variable de entorno `APP_URL`, sin tener en cuenta la URL real de la petición. Si tu proyecto está en una subcarpeta de `htdocs` sin un VirtualHost propio, como suele pasar con MAMP (por ejemplo `http://localhost/2026-27/.../public/...`), la URL que genera `Storage::url()` no incluirá esa subcarpeta y la imagen no se mostrará (404). Usando `asset('storage/...')`, en cambio, la URL se adapta automáticamente a la petición actual, por lo que es la opción más segura en esta configuración.

## 5. Sustituir o eliminar la foto

En el método `update()`, sustituye la llamada simple a `$student->update($validated)` por este bloque. Si no se selecciona una foto nueva, se conservará la anterior. Si hay una foto nueva, guarda primero su ruta y después elimina el archivo anterior.

```php
$previousPhotoPath = $student->photo_path;
unset($validated['photo']);

$photoPath = null;

if ($request->hasFile('photo')) {
    $photoPath = $request->file('photo')->store('students', 'public');
    $validated['photo_path'] = $photoPath ?: $previousPhotoPath;
}

$student->update($validated);

if ($photoPath && $previousPhotoPath) {
    Storage::disk('public')->delete($previousPhotoPath);
}
```

En el método `destroy()`, guarda la ruta antes de eliminar al estudiante y borra el archivo después:

```php
$photoPath = $student->photo_path;
$student->delete();

if ($photoPath) {
    Storage::disk('public')->delete($photoPath);
}
```

[Anterior · Relación N:M y matrículas](erlazioak-n-m.md) | [Siguiente · Ejemplo de middleware](middleware-adibidea.md)
