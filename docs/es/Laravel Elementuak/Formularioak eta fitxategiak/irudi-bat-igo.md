# Subir una imagen

Usaremos la foto de un estudiante de TxurdiGest como ejemplo. Guardaremos el archivo en el disco público y su ruta relativa en la base de datos.

## Preparar el almacenamiento

Crea una migración para añadir `photo_path` a la tabla `students`. La foto es opcional, por eso la columna admite `null`.

```bash
php artisan make:migration add_photo_path_to_students_table --table=students
```

- `up()`: `$table->string('photo_path')->nullable();`
- `down()`: `$table->dropColumn('photo_path');`

Añade `photo_path` a `$fillable` en el modelo `Student` y ejecuta estos comandos.

```bash
php artisan migrate
php artisan storage:link
```

El disco `public` guarda los archivos en `storage/app/public`. `storage:link` crea el enlace `public/storage` para acceder a las imágenes desde el navegador. Indicaremos el disco en la llamada a `store()` sin cambiar el disco predeterminado de `config/filesystems.php`. [Laravel · Public disk](https://laravel.com/docs/13.x/filesystem#the-public-disk)

## Enviar el archivo desde el formulario

Añade `enctype="multipart/form-data"` a las etiquetas `<form>` para crear y editar estudiantes. Añade el campo `photo` en `resources/views/students/_form.blade.php`.

```blade
<label for="photo">Foto (opcional)</label>
<input type="file" id="photo" name="photo" accept="image/jpeg,image/png,image/webp">
@error('photo')
    <p class="error">{{ $message }}</p>
@enderror
```

El atributo `accept` indica los formatos al selector de archivos. En el servidor, añade esta regla a la validación de `store()` y `update()` en `StudentController`.

```php
'photo' => ['nullable', 'image', 'mimes:jpg,jpeg,png,webp', 'max:2048'],
```

## Guardar el archivo y su ruta

En `store()`, después de la validación y antes del `return`, sustituye la línea anterior `Student::create($validated)` por este bloque.

```php
unset($validated['photo']);

if ($request->hasFile('photo')) {
    $validated['photo_path'] = $request->file('photo')->store('students', 'public') ?: null;
}

Student::create($validated);
```

`hasFile('photo')` comprueba si se ha enviado una foto. `store('students', 'public')` genera el nombre, guarda el archivo en `storage/app/public/students` y devuelve una ruta relativa, por ejemplo `students/abc123.jpg`. [Laravel · File uploads](https://laravel.com/docs/13.x/filesystem#file-uploads)

## Mostrar la foto

En la ficha del estudiante, muestra la imagen cuando haya un valor en `photo_path`.

```blade
@if ($student->photo_path)
    <img src="{{ asset('storage/' . $student->photo_path) }}"
        alt="Foto de {{ $student->name }}" width="160">
@endif
```

Consulta [Imagen del estudiante](../../CRUD/ikaslearen-argazkia.md) para los pasos de sustitución y borrado de archivos.
