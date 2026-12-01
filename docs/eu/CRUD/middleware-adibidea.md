# TxurdiGest · Middleware adibidea

Atal honetan middlewareen azalpen orokorra ([Middleware](../Laravel%20Elementuak/Rutak%20eta%20kontroladoreak/middleware.md)) praktikan jarriko dugu TxurdiGest proiektuan.

Egoera: irakasleek ikasleen notak hilabeteko **lehen 5 egunetan bakarrik** editatu ahal izan behar dituzte. Hau ez da balidazio bat —ez du notaren balioa egiaztatzen, `0` eta `10` artean dagoela, adibidez—, baizik eta **noiz** sar daitekeen ekintza horretara kontrolatzen duen zerbait. Horregatik dagokio middleware bati, eta ez kontroladoreko `validate()` deiari.

## 1. Sortu middleware-a

```bash
php artisan make:middleware RestrictGradeEditingMiddleware
```

## 2. Idatzi baldintza `handle()` metodoan

`app/Http/Middleware/RestrictGradeEditingMiddleware.php` fitxategian:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class RestrictGradeEditingMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        $day = (int) now()->format('j');

        if ($day > 5) {
            return redirect()->back()->with('status', 'Notak hilabeteko lehen 5 egunetan bakarrik editatu daitezke.');
        }

        return $next($request);
    }
}
```

`now()->format('j')` hilabeteko egunaren zenbakia itzultzen du (1-31, zeroik gabe). 5. eguna baino geroago bagaude, eskaera gelditu eta `students.grades.edit` pantailara itzuliko gara `status` mezu batekin. `EnrollmentController::updateGrade()` metodoa **ez da inoiz exekutatuko** egun horietatik kanpo.

## 3. Eman izena `bootstrap/app.php`-n

```php
use App\Http\Middleware\RestrictGradeEditingMiddleware;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->alias([
        'grade.window' => RestrictGradeEditingMiddleware::class,
    ]);
})
```

## 4. Ezarri nota gordetzeko ibilbidean

`routes/web.php` fitxategian, `students.grades.update` ibilbidean bakarrik ezarriko dugu, matrikula edo bestelako ekintzei eragin gabe:

```php
Route::put('/students/{student}/modules/{module}/grade', [EnrollmentController::class, 'updateGrade'])
    ->name('students.grades.update')
    ->middleware('grade.window');
```

[Aurrekoa · Ikaslearen argazkia](ikaslearen-argazkia.md)
