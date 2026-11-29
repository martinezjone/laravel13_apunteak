# Irudi bat igo

TxurdiGesteko ikaslearen argazkia erabiliko dugu adibide gisa. Fitxategia disko publikoan gordeko dugu, eta datu-basean haren bide erlatiboa.

## Prestatu biltegiratzea

Sortu migrazio bat `students` taulan `photo_path` zutabea gehitzeko. Argazkia aukerakoa denez, zutabeak `null` onartuko du.

```bash
php artisan make:migration add_photo_path_to_students_table --table=students
```

- `up()`: `$table->string('photo_path')->nullable();`
- `down()`: `$table->dropColumn('photo_path');`

Gehitu `photo_path` `Student` modeloko `$fillable` zerrendara eta exekutatu komando hauek.

```bash
php artisan migrate
php artisan storage:link
```

`public` diskoak fitxategiak `storage/app/public` barruan gordetzen ditu. `storage:link` komandoak `public/storage` esteka sortzen du, irudiak nabigatzailetik eskuratu ahal izateko. `store()` deian diskoa berariaz adieraziko dugu, `config/filesystems.php` fitxategiko disko lehenetsia aldatu gabe. [Laravel · Public disk](https://laravel.com/docs/13.x/filesystem#the-public-disk)

## Bidali fitxategia formulariotik

Gehitu `enctype="multipart/form-data"` sortzeko eta editatzeko formularioen `<form>` etiketei. Gehitu `photo` eremua `resources/views/students/_form.blade.php` fitxategian.

```blade
<label for="photo">Argazkia (aukerakoa)</label>
<input type="file" id="photo" name="photo" accept="image/jpeg,image/png,image/webp">
@error('photo')
    <p class="error">{{ $message }}</p>
@enderror
```

`accept` atributuak formatuak iradokitzen ditu fitxategi-hautatzailean. Zerbitzarian, gehitu hurrengo araua `StudentController`-eko `store()` eta `update()` metodoetako balidazioari.

```php
'photo' => ['nullable', 'image', 'mimes:jpg,jpeg,png,webp', 'max:2048'],
```

## Gorde fitxategia eta haren bidea

`store()` metodoan, balidazioaren ondoren eta `return` aurretik, ordezkatu lehengo `Student::create($validated)` lerroa bloke honekin.

```php
unset($validated['photo']);

if ($request->hasFile('photo')) {
    $validated['photo_path'] = $request->file('photo')->store('students', 'public') ?: null;
}

Student::create($validated);
```

`hasFile('photo')` deiak argazkirik bidali den egiaztatzen du. `store('students', 'public')` deiak izena sortzen du, fitxategia `storage/app/public/students` karpetan gordetzen du eta bide erlatiboa itzultzen du, adibidez `students/abc123.jpg`. [Laravel · File uploads](https://laravel.com/docs/13.x/filesystem#file-uploads)

## Erakutsi argazkia

Ikaslearen fitxan, erakutsi irudia `photo_path` balioa dagoenean.

```blade
@if ($student->photo_path)
    <img src="{{ asset('storage/' . $student->photo_path) }}"
        alt="{{ $student->name }} ikaslearen argazkia" width="160">
@endif
```

Argazkia editatzean eta ikaslea ezabatzean jarraitu beharreko urratsak [Ikaslearen argazkia](../../CRUD/ikaslearen-argazkia.md) atalean daude.
