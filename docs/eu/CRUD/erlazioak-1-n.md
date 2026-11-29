# TxurdiGest · 1:N erlazioa

Gogoratu TxurdiGest aplikazioaren datu basea zelan dagoen diseinatuta

![TxurdiGest-en entitate-erlazio diagrama](../../images/TxurdiGest_ER_eguneratua.png)

Irakasle batek hainbat modulu izan ditzake. Modulu bakoitzak irakasle bat behar du. Horregatik, `teacher_id` kanpo-gakoa `modules` taulan jarriko dugu.

Erlazioa sortzeko, teacher eta modules migrazioak, eta modeloaj sortu behar ditugu.

## 1. Irakasleen migrazioa (Teacher), modeloa, kontroladorea eta ibilbideak

Ikasleekin egindako urrats berak erabiliko ditugu. Oraingoz, prestatu egitura eta utzi bistak gerorako.

```bash
php artisan make:model Teacher -m
php artisan make:controller TeacherController --model=Teacher --resource
```

1. Osatu `teachers` taularen migrazioa. Gehitu `id`, `name` (100 karaktere gehienez), `email` (bakarra) eta denbora-markak.
2. Gehitu `name` eta `email` `Teacher` modeloko `$fillable` zerrendara.
3. Inportatu `TeacherController` `routes/web.php` fitxategiaren hasieran eta erregistratu baliabidearen ibilbideak.

```php
Route::resource('teachers', TeacherController::class);
```

## 2. Moduluen migrazioa eta kanpo-gakoa (Module)

Sortu `Module` modeloa eta haren migrazioa irakasleen migrazioaren ondoren, `modules.teacher_id` zutabeak `teachers.id` erreferentziatuko duelako.

```bash
php artisan make:model Module -m
```

Moduluen migrazioan, osatu `up()` eta `down()` metodoak.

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

`foreignId('teacher_id')` deiak zutabea sortzen du. `constrained()` deiak `teachers.id` zutabeari lotzen dio, Laravel-ek `teacher_id` izenetik taula ondorioztatzen duelako.

| Aukera | Zer gertatzen da irakaslea ezabatzean? |
| --- | --- |
| `restrictOnDelete()` | Datu-baseak ezabatzea eragozten du irakasleak esleitutako moduluren bat badu. |
| `cascadeOnDelete()` | Irakaslea eta hari esleitutako modulu guztiak ezabatzen dira. |
| `nullOnDelete()` | Irakaslea ezabatzen da, moduluak mantentzen dira eta haien `teacher_id` balioa `null` bihurtzen da. Erabili `->nullable()` `->constrained()` baino lehen. |
| `noActionOnDelete()` | Datu-baseak ezabatzea eragozten du kanpo-gakoa egiaztatzen denean moduluren batek oraindik irakasleari erreferentzia egiten badio. |

TxurdiGesten `restrictOnDelete()` erabiltzen dugu. Modulu bakoitzak irakasle bat behar duenez, irakaslea ezabatu aurretik esleitu haren moduluak beste irakasle bati.

[Laravel · Kanpo-gakoak](https://laravel.com/docs/13.x/migrations#foreign-key-constraints)

```bash
php artisan migrate
```

## 3. Erlazioa bi modeloetan definitu

`app/Models/Module.php` fitxategian, gehitu `name`, `code` eta `teacher_id` `$fillable` zerrendara. Gehitu metodo hau `Module` klasearen barruan.

```php
public function teacher()
{
    return $this->belongsTo(Teacher::class);
}
```

`app/Models/Teacher.php` fitxategian, gehitu metodo hau `Teacher` klasearen barruan.

```php
public function modules()
{
    return $this->hasMany(Module::class);
}
```

`$module->teacher` propietateak irakasle bat ematen du. `$teacher->modules` propietateak irakasle horri esleitutako moduluen bilduma ematen du, hutsik egon daitekeena.

## 4. Prestatu irakasleen eta moduluen CRUDa

Sortu moduluen kontroladorea.

```bash
php artisan make:controller ModuleController --model=Module --resource
```

Inportatu `ModuleController` `routes/web.php` fitxategiaren hasieran eta gehitu haren ibilbideak.

```php
Route::resource('modules', ModuleController::class);
```

Orain sortu beharko duzue Teacher eta Modul-ren CRUD osoak.

Irakasleen formularioan erabili `name` eta `email`. Moduluen formularioan, `name` eta `code` eremuez gain, erabili `teacher_id` izeneko `<select>` bat.

`ModuleController`-eko `create()` eta `edit()` metodoetatik pasatu irakasleen zerrenda bistara. Aukera bakoitzean erakutsi irakaslearen izena eta bidali haren IDa. Edizioan, utzi esleitutako irakaslea hautatuta.

## 5. Erakutsi erlazionatutako datuak fitxetan

### Modulu guztien zerrenda euren irakaslearekin

Ikasleen zerrendan bezala, `index()` metodoan moduluak bakarrik eskuratu ditzakegu.

```php
public function index()
{
    $modules = Module::orderBy('name')->get();

    return view('modules.index', compact('modules'));
}
```

Bistako begiztak `$module->teacher->name` erabiltzen duenean, Eloquentek irakaslea kargatzen du modulu bakoitzerako. Adibidez, 10 modulu badaude, kontsulta bat egingo du moduluak eskuratzeko eta beste 10 irakasleak banan-banan eskuratzeko. Horri **N+1 kontsulten arazoa** esaten zaio.

`ModuleController::index()` metodoan, erabili `with('teacher')` modulu guztien irakasleak batera kargatzeko. Horrela, bistak irakaslearen izena erakuts dezake modulu bakoitzeko beste kontsulta bat egin gabe.

```php
public function index()
{
    $modules = Module::with('teacher')->orderBy('name')->get();

    return view('modules.index', compact('modules'));
}
```

`resources/views/modules/index.blade.php` fitxategian, gehitu irakaslearen izena lehendik duzun `@foreach ($modules as $module)` begiztaren barruan.

```blade
{{ $module->teacher->name }}
```

### Moduluaren fitxan, irakaslea

`ModuleController::show()` metodoak modulua pasatzen dio bistari. Bistak `$module->teacher` lehen aldiz erabiltzen duenean, Eloquentek dagokion irakaslea kargatuko du.

```php
public function show(Module $module)
{
    return view('modules.show', compact('module'));
}
```

`resources/views/modules/show.blade.php` fitxategian, gehitu irakaslearen izena eta haren fitxarako esteka.

```blade
<p>
    Irakaslea:
    <a href="{{ route('teachers.show', $module->teacher) }}">
        {{ $module->teacher->name }}
    </a>
</p>
```

### Irakaslearen fitxan, haren modulu guztiak

`resources/views/teachers/show.blade.php` fitxategian, gehitu zerrenda hau.

```blade
<h2>Esleitutako moduluak</h2>
<ul>
    @forelse ($teacher->modules as $module)
        <li><a href="{{ route('modules.show', $module) }}">{{ $module->name }}</a></li>
    @empty
        <li>Irakasleak ez du modulurik esleituta.</li>
    @endforelse
</ul>
```
[Laravel 13 · Eloquent erlazioak](https://laravel.com/docs/13.x/eloquent-relationships)

[Aurrekoa · Ikasleen CRUDa](all-show-create-edit-delete-adibideekin.md) | [Hurrengoa · N:M erlazioa eta matrikulak](erlazioak-n-m.md)
