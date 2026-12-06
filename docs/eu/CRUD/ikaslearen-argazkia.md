# TxurdiGest · Ikaslearen argazkia

Ikaslea sortzean edo editatzean, aukeran argazki bat igoko dugu. Fitxategia Laravelen `public` diskoan gordeko dugu, eta datu-basean haren bide erlatiboa bakarrik gordeko dugu, adibidez `students/abc123.jpg`.

## 1. Prestatu datu-basea eta disko publikoa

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

Gehitu `photo_path` `Student` modeloko `$fillable` zerrendara. Argazkirik gabeko ikasleen balioa `null` izango da.

```bash
php artisan migrate
php artisan storage:link
```

Lehenetsitako konfigurazioarekin, fitxategiak `storage/app/public/students` karpetan gordeko dira. `storage:link` komandoak `public/storage` esteka sortzen du, nabigatzaileak fitxategia `/storage/students/...` helbidetik eskuratu ahal izateko. Erabili probako irudiak, URL hori publikoa baita. 

[Laravel · Public disk](https://laravel.com/docs/13.x/filesystem#the-public-disk)

## 2. Gehitu argazki-eremua formularioetan

Gehitu `enctype="multipart/form-data"` ikaslea sortzeko eta editatzeko bistetako `<form>` etiketei. Adibidez, sortzeko bistan:

```blade
<form method="POST" action="{{ route('students.store') }}" enctype="multipart/form-data">
```

`resources/views/students/_form.blade.php` fitxategian, gehitu argazki-eremua:

```blade
<label for="photo">Argazkia (aukerakoa)</label>
<input type="file" id="photo" name="photo" accept="image/jpeg,image/png,image/webp">
@error('photo')
    <p class="error">{{ $message }}</p>
@enderror
```

`accept` atributuak fitxategi-hautatzaileari formatua iradokitzen dio. Zerbitzarian ere balidatuko dugu fitxategia.

## 3. Gorde argazkia ikaslea sortzean

`StudentController`-eko `store()` eta `update()` metodoetan, gehitu arau hau lehendik dagoen `$request->validate([...])` arrayari. Gehienezko tamaina 2 MB da.

```php
'photo' => ['nullable', File::image()->max(2 * 1024)],
```

!!! info "`File::image()` balidazio-eraikitzailea"
    Laravel 13k `Illuminate\Validation\Rules\File` klasea eskaintzen du balidazio-arauak modu irakurgarriagoan idazteko. `'image', 'mimes:jpg,jpeg,png,webp', 'max:2048'` bezalako kate-arauekin baliokidea da, baina argiagoa. Bi moduak baliozkoak dira; honakoa Laravelek azken bertsioetan bultzatzen duen estiloa da.

Gehitu `use Illuminate\Support\Facades\Storage;` eta `use Illuminate\Validation\Rules\File;` kontroladoreko inportazioetan. `store()` metodoan, balidazioaren ondoren eta `return` aurretik, ordezkatu `Student::create($validated)` dei hutsa bloke honekin:

```php
unset($validated['photo']);

if ($request->hasFile('photo')) {
    $validated['photo_path'] = $request->file('photo')->store('students', 'public') ?: null;
}

Student::create($validated);
```

`store('students', 'public')` deiak izen bakarra sortzen du eta bide erlatiboa itzultzen du. `photo` formularioko fitxategia da, eta `photo_path` datu-basean gordeko dugun bidea. [Laravel · File uploads](https://laravel.com/docs/13.x/filesystem#file-uploads)

## 4. Erakutsi argazkia ikaslearen fitxan

`resources/views/students/show.blade.php` fitxategian, gehitu:

```blade
@if ($student->photo_path)
    <img src="{{ asset('storage/' . $student->photo_path) }}"
        alt="{{ $student->name }} ikaslearen argazkia" width="160">
@endif
```

!!! warning "MAMPekin karpeta anitzeko instalazioak"
    `Storage::disk('public')->url(...)` aukera "garbiagoa" dirudi (diskoaren konfigurazioa abstraitzen baitu), baina balio hori `APP_URL` ingurune-aldagaian oinarritzen da zuzenean, eskaera egiten ari den helbidean oinarritu gabe. MAMPen ohikoa den bezala proiektua `htdocs` barruko azpikarpeta batean baduzu VirtualHost propiorik gabe (adibidez `http://localhost/2026-27/.../public/...`), `Storage::url()`-ek sortutako helbideak ez du azpikarpeta hori kontuan hartuko eta irudia ez da agertuko (404). `asset('storage/...')` erabiltzen badugu, berriz, uneko eskaeraren helbidera egokitzen da automatikoki, eta horregatik da aukera seguruagoa konfigurazio honetan.

## 5. Ordezkatu edo garbitu argazkia

`update()` metodoan, ordezkatu `$student->update($validated)` dei hutsa bloke honekin. Argazki berririk hautatu ezean, lehengoa mantenduko da. Argazki berria badago, gorde lehenik haren bidea eta gero ezabatu aurreko fitxategia.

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

`destroy()` metodoan, hartu bidea ikaslea ezabatu aurretik, eta ezabatu fitxategia ondoren:

```php
$photoPath = $student->photo_path;
$student->delete();

if ($photoPath) {
    Storage::disk('public')->delete($photoPath);
}
```

[Aurrekoa · N:M erlazioa eta matrikulak](erlazioak-n-m.md) | [Hurrengoa · Middleware adibidea](middleware-adibidea.md)
