# TxurdiGest · Paginazioa, balidazioa, hizkuntza eta irudiak

## Ikasleen kontsultak Eloquentekin

Eloquentekin egiteko adibide batzuk jarriko ditugu. `students` taulak `birth_date` eta `city` zutabeak ditu. Adina jaiotze-datatik kalkulatuko dugu, eta udalerriaren arabera bilatzeko `city` erabiliko dugu.

```php
use App\Models\Student;

// Ikasle guztiak izenaren arabera ordenatu.
$students = Student::orderBy('name')->get();

// Ikasle guztiak izenaren arabera ordenatu, orden desc.
$students = Student::orderBy('name', 'desc')->get();

// Ikasle guztien izena eta jaiotze-data bakarrik eskuratu.
$students = Student::select('name', 'birth_date')->get();

// Bilboko ikasleak eskuratu.
$students = Student::where('city', 'Bilbo')->get();

// Bilboko edo Basauriko ikasleak eskuratu.
$students = Student::where('city', 'Bilbo')
    ->orWhere('city', 'Basauri')
    ->get();

// Izenean «Jon» duten ikasleak eskuratu.
$students = Student::where('name', 'like', '%Jon%')->get();

// Baldintza bera betetzen duen lehen ikaslea eskuratu, IDaren arabera.
// Bat ere ez badago, first() metodoak null itzultzen du.
$student = Student::where('city', 'Basauri')
    ->orderBy('id')
    ->first();

// Ikasle kopurua zenbatu.
$studentCount = Student::count();

// Lehen 10 ikasleak eskuratu, IDaren arabera.
$students = Student::orderBy('id')->limit(10)->get();
```

## Paginazioa

`StudentController::index()` metodoan, ordezkatu `Student::all()` kontsulta. Ikasleak izenaren arabera ordenatuko ditugu, orriko gehienez hamar erakusteko.

```php
public function index()
{
    $students = Student::orderBy('name')->paginate(10);

    return view('students.index', compact('students'));
}
```

Erabili lehendik dugun `resources/views/students/index.blade.php` bista. Zerrendako begiztak oraingo orriko ikasleak erakutsiko ditu. Gehitu dei hau zerrendaren azpian, orrien arteko estekak sortzeko.

```blade
{{ $students->links() }}
```

Ireki `/students` eta probatu bigarren orriko esteka. Estekak agertzeko, hamar ikasle baino gehiago egon behar dira.

### Paginazioaren estiloak

`links()` deiak estekak sortzen ditu. Laravelen bista lehenetsiak Tailwind klaseak erabiltzen ditu itxura emateko. Ariketan, oinarrizko estiloak lehendik kargatzen dugun `public/css/app.css` fitxategian gehi ditzakegu. Horretarako, bildu deia `students-pagination` klasea duen elementu batean.

```blade
<div class="students-pagination">
    {{ $students->links() }}
</div>
```

Gehitu CSS hau zerrendaren eta esteken artean tartea uzteko eta gezien tamaina doitzeko.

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

## Balidazioa

Ikasleak sortzeko eta editatzeko formularioak prest ditugu. Orain, zerbitzarian egiaztatuko ditugu bidalitako datuak, datu-basean gorde aurretik.

### 1. Ikasle berria balidatu

`app/Http/Controllers/StudentController.php` fitxategian, ordezkatu `store()` metodoa. Jarri balidazio-arauak `$request->validate()` deiari pasatzen diogun arrayan. Gako bakoitzak formularioko eremu baten `name` atributuarekin bat egin behar du.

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

| Eremua | Zer egiaztatzen da |
| --- | --- |
| `name` | Derrigorrezko testua, 100 karaktere gehienez. |
| `email` | Helbide elektroniko balioduna eta dagokion taulan bakarra. Edizioan, uneko erregistroaren helbidea onartu behar da. |
| `birth_date` | Derrigorrezko data balioduna. |
| `city` | Derrigorrezko testua, 100 karaktere gehienez. |

Balidazioa ondo badoa, `validate()` metodoak balidatutako datuen arraya itzultzen du eta `create()` deiari pasatzen diogu. Huts egiten badu, Laravelek formulariora itzultzen du erabiltzailea, errore-mezuak eta bidalitako balioak saioan gordeta. Kasu horretan, `create()` deia ez da exekutatzen.

### 2. Editatutako ikaslea balidatu

Gehitu `use Illuminate\Validation\Rule;` kontroladoreko inportazioen artean. Ondoren, ordezkatu `update()` metodoa.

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

    return to_route('students.show', $student)->with('status', 'Ikaslea gorde da.');
}
```

`ignore($student)` deiak editatzen ari garen ikaslea baztertzen du emailaren bakartasuna egiaztatzean. Horrela, ikasleak bere helbidea mantendu dezake, eta beste ikasle baten helbidea erabiltzen badu, balidazioak huts egingo du.

### 3. Errore-mezuak formularioan erakutsi

Sortzeko eta editatzeko bistek `resources/views/students/_form.blade.php` partekatzen dute. Aukeratu erroreak erakusteko bi modu hauetako bat.

**Eremuz eremu.** Gehitu `@error` blokea dagokion sarreraren azpian. Adibidez, `email` eremuan, jarri bloke hau `<input>` etiketaren ondoren.

```blade
@error('email')
    <p class="error" role="alert">{{ $message }}</p>
@enderror
```

Errepikatu blokea gainerako eremuetan, `email` gakoaren ordez `name`, `birth_date` edo `city` erabilita.

**Errore guztiak zerrenda batean.** Jarri bloke hau `_form.blade.php` fitxategiaren hasieran, lehen eremuaren aurretik.

```blade
@if ($errors->any())
    <ul class="error" role="alert">
        @foreach ($errors->all() as $error)
            <li>{{ $error }}</li>
        @endforeach
    </ul>
@endif
```

Bistako `old('email', $student->email ?? '')` deiak azken bidalketako helbidea berreskuratzen du. Formularioa lehen aldiz irekitzean, ikaslearen helbidea erakusten du edizioan, eta hutsik uzten du ikasle berria sortzean.

## Balidazioa (FormRequest)

Laravelek gomendatzen duen eta praktikan gehien erabiltzen den modua `FormRequest` klaseak erabiltzea da, batez ere balidazio-arauak ugariak direnean edo `store()` eta `update()` artean errepikatzen direnean. Formulario sinple eta bakanetan, aurreko ataleko `$request->validate()` zuzena ere baliozkoa da.

### 1. FormRequest klaseak sortu

Terminaletik, exekutatu bi komando hauek proiektuaren erroan.

```bash
php artisan make:request StoreStudentRequest
php artisan make:request UpdateStudentRequest
```

Komandoek `app/Http/Requests/StoreStudentRequest.php` eta `UpdateStudentRequest.php` fitxategiak sortzen dituzte.

### 2. Arauak eraman

`StoreStudentRequest` klasean, jarri `store()` metodoan genituen arau berberak.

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

`authorize()` metodoak erabiltzaileak eskaera egiteko baimena duen ala ez kontrolatzen du. Baimenak normalean Policy bidez kudeatzen dira, horregatik hemen `true` itzuliko dugu beti.

`UpdateStudentRequest` klasean, erabili `Rule::unique()->ignore()` editatzen ari garen ikaslea baztertzeko. Kasu honetan ez dugu kontroladorearen `Student $student` parametrorik eskuragarri, beraz ikaslearen IDa ibilbidetik eskuratuko dugu `$this->route()` bidez.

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

### 3. Kontroladorea sinplifikatu

`StudentController.php` fitxategian, inportatu bi klase berriak eta aldatu `store()` eta `update()` metodoen parametroa. Laravelek automatikoki exekutatzen du balidazioa, kontroladorearen metodoa deitu aurretik.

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

    return to_route('students.show', $student)->with('status', 'Ikaslea gorde da.');
}
```

`validated()` metodoak balidatutako datuen array bera itzultzen du, lehen `$request->validate()` deiak itzultzen zuena bezala. Balidazioak huts egiten badu, Laravelek erabiltzailea formulariora itzultzen du, aurreko atalean bezala; errore-mezuak erakusteko Bladeko kodea ez da aldatu behar.

### 4. Mezuak eta atributuak klasean bertan (aukerakoa)

Eskaera jakin baterako soilik mezu edo atributu bereziren bat behar baduzu, gehitu `messages()` edo `attributes()` metodoak `FormRequest` klasean bertan.

```php
public function messages(): array
{
    return [
        'email.unique' => 'Helbide elektroniko hori jadanik erregistratuta dago.',
    ];
}
```

Proiektu honetan eremuen izenak jada `lang/eu/validation.php` fitxategiko `attributes` atalean zentralizatuta ditugu, hizkuntza guztietarako balio dutenak; horregatik ez da `attributes()` metodoa gehitu behar FormRequest bakoitzean.

## Hizkuntza

### Balidazio-mezuak euskaraz

Formularioa probatzean, balidazio-mezuak ingelesez agertuko dira lehenetsita. Laravel-Lang erabiliko dugu Laravelen mezuen euskarazko itzulpenak instalatzeko. [Laravel-Lang · Hizkuntzak](https://laravel-lang.com/available-locales)

**1. Instalatu itzulpenak.** Exekutatu proiektuaren erroan.

```bash
composer require --dev laravel-lang/lang
php artisan lang:add eu
```

`lang:add eu` komandoak `lang/eu` karpeta sortzen du, `validation.php` fitxategia barne. Ingelesezko fitxategiak ere editatu nahi badituzu, `php artisan lang:publish` erabil dezakezu. [Laravel-Lang · Itzulpenak instalatu](https://laravel-lang.com/translations)

**2. Aukeratu aplikazioaren hizkuntza.** Aldatu balio hauek `.env` fitxategian.

```dotenv
APP_LOCALE=eu
APP_FALLBACK_LOCALE=en
```

Gaztelania ordezko hizkuntza gisa erabili nahi baduzu, exekutatu `php artisan lang:add es` eta jarri `APP_FALLBACK_LOCALE=es`. Konfigurazioa cachean badago, exekutatu `php artisan config:clear`. [Laravel · Hizkuntzaren konfigurazioa](https://laravel.com/docs/13.x/localization#configuring-the-locale)

**3. Pertsonalizatu eremuen izenak.** `lang/eu/validation.php` fitxategian, gehitu izen hauek lehendik dagoen `attributes` atalera.

```php
'attributes' => [
    'name' => 'izen-abizenak',
    'email' => 'helbide elektronikoa',
    'birth_date' => 'jaiotze-data',
    'city' => 'udalerria',
],
```

Mezuak `:attribute` badu, Laravelek dagokion izena jarriko du haren lekuan. Probatu berriro formularioa lehendik erabilitako helbide elektroniko batekin. Blade txantiloietan zuzenean idatzitako testuak itzultzeko, erabili hurrengo ataleko itzulpen-gakoak.

### Interfazeko testuak itzulpen-fitxategira eraman

Interfazeko testu gisa zuzenean idatzitako «Gorde» hitza itzulpen-gako batekin ordezkatuko dugu. Gakoak ingelesez idatziko ditugu. Hasteko, gehitu `lang/eu/ui.php`:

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

`lang/es/ui.php` fitxategian, gako berak erabili:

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

Ordezkatu, adibidez, botoia `<button type="submit">{{ __('ui.save') }}</button>` kodearekin. Ikaslea gordetzean, erabili `->with('status', __('ui.student_saved'))`. Probatu itzulpena Tinkerren, konfigurazio iraunkorra aldatu gabe:

```php
__('ui.save', [], 'eu');
__('ui.save', [], 'es');
```

Gelan, eraman nabigazioko testuak eta izenburuak dagozkien gakoetara. Gaztelaniazko fitxategia bigarren hizkuntza gehitzeko adibidea da. Ariketaren interfazearen lehenetsitako hizkuntza euskara da.



[Laravel 13 · Paginazioa](https://laravel.com/docs/13.x/pagination) · [Balidazioa](https://laravel.com/docs/13.x/validation) · [FormRequest](https://laravel.com/docs/13.x/validation#form-request-validation) · [Hizkuntza](https://laravel.com/docs/13.x/localization) 

[Aurrekoa · N:M erlazioa eta matrikulak](erlazioak-n-m.md)
