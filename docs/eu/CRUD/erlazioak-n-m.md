# TxurdiGest · N:M erlazioa eta matrikulak

Ikasle batek hainbat modulu egin ditzake, eta modulu bakoitzean hainbat ikasle egon daitezke. Lotura bakoitza `module_student` tarteko taulako errenkada bat da.

## 1. Sortu matrikulen tarteko taula

Laravelen konbentzioaren arabera, tarteko taula (`pivot` taula) izendatzeko, hartu bi modeloen izenak singularrean eta letra xehez, ordenatu alfabetikoki eta elkartu azpimarra batekin. `Module` eta `Student` modeloetan, `module` doa lehenengo eta `student` bigarren. Horregatik, taularen izena `module_student` da.

Migrazioa izendatzeko, jarri taularen izena `create_` eta `_table` artean. Kasu honetan, `create_module_student_table`.

```bash
php artisan make:migration create_module_student_table
```

Migrazioaren metodoak:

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

`module_id` eta `student_id` batera dira gako nagusia. Horrela, ikasle bera ezin da modulu berean bi aldiz matrikulatu.

Ikasle edo modulu bat ezabatzean, `cascadeOnDelete()` aukerak haren matrikula-errenkadak kentzen ditu. Beste aldeko erregistro nagusiak gordetzen dira.

Exekutatu `php artisan migrate`.

## 2. Definitu erlazioa bi modeloetan

Gehitu `modules()` metodoa `app/Models/Student.php` fitxategian.

```php
public function modules()
{
    return $this->belongsToMany(Module::class);
}
```

Gehitu `students()` metodoa `app/Models/Module.php` fitxategian.

```php
public function students()
{
    return $this->belongsToMany(Student::class);
}
```

## 3. Matrikulatu ikasleak moduluetan

`StudentController` ikaslearen datuak kudeatzeko erabiltzen dugu. Matrikulek beren formularioa eta ibilbideak dituztenez, `EnrollmentController` erabiliko dugu ikaslearen eta moduluen arteko loturak kudeatzeko. `edit()` metodoak formularioa erakusten du, eta `update()` metodoak aukeratutako moduluen zerrenda gordetzen du.

```bash
php artisan make:controller EnrollmentController
```

Gehitu inportazioa eta bi ibilbideak `routes/web.php` fitxategian:

```php
use App\Http\Controllers\EnrollmentController;

Route::get('/students/{student}/enrollments/edit', [EnrollmentController::class, 'edit'])
    ->name('students.enrollments.edit');

Route::put('/students/{student}/enrollments', [EnrollmentController::class, 'update'])
    ->name('students.enrollments.update');
```

Ikasleen zerrendatik abiatuko gara. `resources/views/students/index.blade.php` fitxategian, gehitu esteka hau ikasle bakoitzaren ekintzen ondoan, begiztaren barruan.

```blade
<a href="{{ route('students.enrollments.edit', $student) }}">Matrikulak editatu</a>
```

Estekak ikasle horren matrikula-formularioa irekitzen du. Erakutsi modulu bakoitza laukitxo batekin, eta markatu ikaslea dagoeneko matrikulatuta dagoen moduluak. Horrela, formulario berean matrikulak gehitu eta kendu daitezke.

`app/Http/Controllers/EnrollmentController.php` fitxategian, `edit()` metodoak modulu guztiak eta ikasleak aukeratuta dituen moduluen IDak pasatzen dizkio bistari. `update()` metodoak `sync()` bidez matrikulak eguneratzen ditu eta ikaslearen fitxara itzultzen da.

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

        return to_route('students.show', $student)->with('status', 'Matrikulak gorde dira.');
    }
}
```

`pluck('modules.id')` deiak ikasleari lotutako moduluen IDak bakarrik eskuratzen ditu. `all()` deiak bilduma array bihurtzen du (adibidez, `[2, 5]`). Bistak array hori erabiltzen du dagoeneko esleituta dauden moduluen laukitxoak markatzeko.

`module_id[]` izeneko laukitxoek hautatutako moduluen IDak bidaltzen dituzte. Ikaslea ibilbidetik dator, `Student $student` parametroaren bidez. Laukitxo guztiak desmarkatzean, eskaerak ez du `module_id` bidaltzen. Orduan, `input('module_id', [])` deiak array hutsa ematen du eta `sync([])` deiak ikaslearen matrikula guztiak kentzen ditu.

`resources/views/enrollments/edit.blade.php`

```blade
@extends('layouts.app')

@section('title', 'Matrikulak editatu')

@section('content')
    <h1>{{ $student->name }} · Matrikulak editatu</h1>

    <form method="POST" action="{{ route('students.enrollments.update', $student) }}">
        @csrf
        @method('PUT')

        <fieldset>
            <legend>Moduluak</legend>
            @forelse ($modules as $module)
                <label for="module_id_{{ $module->id }}">
                    <input type="checkbox" id="module_id_{{ $module->id }}" name="module_id[]"
                        value="{{ $module->id }}" @checked(in_array($module->id, $enrolledModuleIds))>
                    {{ $module->code }} · {{ $module->name }}
                </label>
            @empty
                <p>Ez dago modulurik. Sortu modulu bat lehenik.</p>
            @endforelse
        </fieldset>

        <button type="submit">Gorde</button>
        <a href="{{ route('students.show', $student) }}">Utzi</a>
    </form>
@endsection
```

### Matrikulak kudeatzeko metodoak

Metodo hauek `$student->modules()` erlazioan erabiltzen dira. Formularioak `sync()` erabiltzen du, hautatutako moduluen zerrenda osoa jasotzen duelako.

`sync()` metodoak zerrenda hori ikaslearen uneko matrikulekin alderatzen du. Falta diren loturak gehitzen ditu (`attach`), zerrendan agertzen ez direnak kentzen ditu (`detach`) eta bietan daudenak mantentzen ditu. Adibidez, ikaslea 2. eta 5. moduluetan matrikulatuta badago, `sync([5, 8])` deiak 2. moduluko matrikula kendu, 5.ekoa mantendu eta 8.ekoa gehitzen du.

| Metodoa | Eragina |
| --- | --- |
| `attach($moduleId)` | Ikaslea adierazitako moduluan matrikulatu. Lotura lehendik badago, datu-baseak txertaketa baztertzen du. |
| `detach($moduleId)` | Ikaslearen eta adierazitako moduluaren arteko lotura kendu. |
| `sync([$moduleId, $otherModuleId])` | Ikaslea zerrendako moduluetan matrikulatuta utzi eta gainerako matrikulak kendu. |
| `syncWithoutDetaching([$moduleId])` | Moduluaren matrikula gehitu falta bada, lehendik dituenak mantenduta. |

### Probako matrikulak seeder batekin

Sortu `EnrollmentSeeder` komando honekin.

```bash
php artisan make:seeder EnrollmentSeeder
```

`database/seeders/EnrollmentSeeder.php` fitxategian, inportatu `App\Models\Module` eta `App\Models\Student`, eta osatu `run()` metodoa. Adibideak aurretik sortutako Jon eta Ane ikasleak eta `DWS` eta `DWC` moduluak erabiltzen ditu.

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

Exekutatu `php artisan db:seed --class=EnrollmentSeeder` matrikula horiek oraindik sortu gabe daudenean. `attach()` deiari ikasle-IDen arraya pasatzen diogu modulutik abiatuta. Seederra berriz exekutatu nahi baduzu, erabili `syncWithoutDetaching()` `attach()`-en ordez dauden loturak mantentzeko eta bikoizketak saihesteko.

## 4. Erakutsi matrikulak bi fitxetan

Gehitu moduluen zerrenda `resources/views/students/show.blade.php` fitxategian.

```blade
<h2>Matrikulatutako moduluak</h2>
<ul>
    @forelse ($student->modules as $module)
        <li><a href="{{ route('modules.show', $module) }}">{{ $module->name }}</a></li>
    @empty
        <li>Ikaslea ez dago inongo modulutan matrikulatuta.</li>
    @endforelse
</ul>
```

Gehitu ikasleen zerrenda `resources/views/modules/show.blade.php` fitxategian.

```blade
<h2>Matrikulatutako ikasleak</h2>
<ul>
    @forelse ($module->students as $student)
        <li><a href="{{ route('students.show', $student) }}">{{ $student->name }}</a></li>
    @empty
        <li>Ez dago matrikulatutako ikaslerik.</li>
    @endforelse
</ul>
```

## Gehitu nota tarteko taulan

Orain arte, `module_student` tarteko taulak ikaslea eta modulua lotzen zituen. Orain `grade` zutabea gehituko diogu, matrikula bakoitzaren nota gordetzeko. Ikasle berak nota desberdina izan dezake modulu bakoitzean. Zutabeak `null` onartuko du, nota oraindik jarri gabe egon daitekeelako.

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

!!! tip "Zutabea leku jakin batean jarri"
    Goiko migrazioan `grade` zutabea taularen bukaeran sortzen da modu lehenetsian. Beste eremu jakin baten ondoren jarri nahi bada (adibidez, `student_id`-ren atzetik), `after()` metodoa gehitu behar da:

    ```php
    $table->unsignedTinyInteger('grade')->nullable()->after('student_id');
    ```

    Kontuan izan `after()` MySQL/MariaDB motorrarekin bakarrik funtzionatzen duela. SQLite edo PostgreSQL erabiliz gero, zutabearen posizio fisikoa ez da aintzat hartzen, baina ez du errorerik ematen.

Exekutatu `php artisan migrate`. Gehitu `->withPivot('grade')` bi `belongsToMany()` deien bukaeran. Lehendik dauden matrikulek `null` izango dute nota-eremuan.

Adibidez, `app/Models/Student.php` fitxategian, `modules()` metodoa honela geratuko da.

```php
public function modules()
{
    return $this->belongsToMany(Module::class)
        ->withPivot('grade');
}
```

Egin aldaketa bera `Module` modeloko `students()` metodoan. `withPivot()`-i esker, ikaslearen moduluen begiztan `$module->pivot->grade` erabil dezakegu nota irakurtzeko. Matrikula mantentzen bada, `sync()` deiak haren nota gordetzen du. Matrikula kentzean, nota ere ezabatzen da.

### Gelako praktika · Ikaslearen noten pantaila

1. Gehitu **Notak** esteka ikaslearen fitxan. Estekak ikasle horren noten pantaila irekiko du.
2. Prestatu ibilbidea, kontroladorearen metodoa eta Blade bista. Erakutsi ikaslearen izena eta, matrikula bakoitzeko, moduluaren izena eta nota. Nota `null` bada, erakutsi «Kalifikatu gabe». `0` baliozko nota da.
3. Pantailatik nota editatzeko, prestatu formularioa eta gordetzeko metodoa. Egiaztatu modulua ikasleari esleituta dagoela, balidatu nota 0 eta 10 arteko zenbaki oso gisa eta erabili `updateExistingPivot()` dagoeneko existitzen den matrikularen nota eguneratzeko.

### Urratsez urratseko ebazpena · Ikaslearen noten pantaila

Abiapuntua `module_student` taulari `grade` zutabea gehitzen dion migrazioa eta `withPivot('grade')` duten erlazioak dira. Nota matrikula bakoitzari dagokio. Adibidez, ikasle berak nota desberdinak izan ditzake bi modulutan.

#### 1. Ibilbideak gehitu

`routes/web.php` fitxategian, matrikulen ibilbideen ondoan, gehitu `GET` ibilbidea pantaila irekitzeko eta `PUT` ibilbidea nota bat gordetzeko. Erabili lehendik dagoen `App\Http\Controllers\EnrollmentController` inportazioa.

```php
Route::get('/students/{student}/grades', [EnrollmentController::class, 'editGrades'])
    ->name('students.grades.edit');

Route::put('/students/{student}/modules/{module}/grade', [EnrollmentController::class, 'updateGrade'])
    ->name('students.grades.update');
```

Lehen ibilbideak ikaslea jasotzen du. Bigarrenak modulua ere jasotzen du, ikaslearen eta moduluaren bikoteak matrikula identifikatzen duelako. Laravel-ek bi parametroei dagozkien modeloak kargatzen ditu. Gero kontroladoreak matrikula existitzen dela egiaztatzen du.

#### 2. Pantaila ikaslearen fitxatik estekatu

`resources/views/students/show.blade.php` fitxategian, gehitu esteka lehendik dauden ekintzen ondoan:

```blade
<a href="{{ route('students.grades.edit', $student) }}">Notak</a>
```

Adibidez, 7 identifikadorea duen ikaslearentzat, `route()` funtzioak `/students/7/grades` helbidea sortzen du.

#### 3. Bista kontroladoretik ireki

`app/Http/Controllers/EnrollmentController.php` fitxategian, gehitu metodo hau:

```php
public function editGrades(Student $student)
{
    return view('enrollments.grades', compact('student'));
}
```

`compact('student')` deiak ikaslea Blade bistari pasatzen dio. Bistak `$student->modules` bilduma zeharkatzen du eta matrikula bakoitzaren nota `$module->pivot->grade` bidez irakurtzen du.

#### 4. Blade bista sortu

Sortu `resources/views/enrollments/grades.blade.php` fitxategia. Matrikula bakoitzak bere formularioa eta **Gorde** botoia ditu.

```blade
@extends('layouts.app')

@section('title', 'Notak')

@section('content')
    <h1>{{ $student->name }} · Notak</h1>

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
                {{ $module->pivot->grade ?? 'Kalifikatu gabe' }}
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

            <button type="submit">Gorde</button>
        </form>
    @empty
        <p>Ikaslea ez dago inongo modulutan matrikulatuta.</p>
    @endforelse

    <p>
        <a href="{{ route('students.show', $student) }}">Itzuli fitxara</a>
    </p>
@endsection
```

- `?? 'Kalifikatu gabe'` adierazpenak testu hori erakusten du nota `null` denean. Nota `0` bada, `0` erakusten du.
- `@csrf` direktibak formularioko tokena gehitzen du eta `@method('PUT')` direktibari esker Laravel-ek eskaera `PUT` gisa tratatzen du.
- Eremu bakoitzak bere matrikulan gordetako nota erakusten du. Eremu guztiek `grade` izena dutenez, modulua bereizi gabe `old('grade')` erabiliz gero, errore baten ondoren balio bera ager liteke errenkada guztietan.

#### 5. Nota balidatu eta eguneratu

`EnrollmentController.php` fitxategian, egiaztatu inportazioak eta gehitu falta direnak bakarrik:

```php
use App\Models\Module;
use App\Models\Student;
use Illuminate\Http\Request;
```

Ondoren, gehitu nota gordetzeko metodoa:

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
        ->with('status', 'Nota gorde da.');
}
```

1. Kontsulta `$student->modules()` erlaziotik abiatzen da. Modulua existitzen bada baina ikaslea bertan matrikulatuta ez badago, `firstOrFail()` deiak `404` erantzuna ematen du.
2. `present` arauak eskaeran `grade` eremua egotea eskatzen du. `nullable` arauak eremua hutsik uztea eta kalifikazioa kentzea ahalbidetzen du. Balioa badago, `0` eta `10` arteko zenbaki osoa izan behar du.
3. `updateExistingPivot()` metodoak `module_student` taulan lehendik dagoen errenkadako nota eguneratzen du. Birbideraketak noten pantaila berriz irekitzen du eta baieztapen-mezua erakusten du.

Adibidez, `0` gordetzean zero bat agertzen da, eremua hustean «Kalifikatu gabe» agertzen da eta `11` bidaltzean balidazio-errorea gertatzen da. Azken kasuan, aurreko nota mantentzen da.

[Laravel 13 · N:M erlazioak](https://laravel.com/docs/13.x/eloquent-relationships#many-to-many)

[Aurrekoa · 1:N erlazioa](erlazioak-1-n.md) | [Hurrengoa · Ikaslearen argazkia](ikaslearen-argazkia.md)
