# Middleware

## Zer da middleware bat?

Middleware bat eskaera bati (*request*) kontroladorera iritsi aurretik —edo erantzuna (*response*) bidali aurretik— aplikatzen zaion iragazki bat da. Erabiltzaile bat egiaztatuta dagoen ala ez begiratzeko erabiltzen da gehienetan, baina baita beste edozer baldintza egiaztatzeko ere: ordutegi bat, rol bat, IP bat...

Bideratze-sisteman ibilbide bati edo ibilbide-talde bati middleware bat eslei diezaiokegu. Eskaera iristen denean, middlewareak erabaki dezake:

- Eskaera **aurrera bidaltzea** (kontroladorera iritsiko da normaltasunez), edo
- Eskaera **geldiaraztea** eta beste erantzun bat ematea (adibidez, `login`-era birbideratu edo 403 errorea itzuli).

## Laravelek lehenetsitakoak: `auth` eta `guest`

Laravelek berak dakartzan middleware ezagunenak hauek dira:

- **`auth`**: erabiltzailea egiaztatuta (logeatuta) ez badago, ibilbide horretara sartzea eragotzi eta login-era birbideratzen du.
- **`guest`**: alderantzizkoa egiten du — erabiltzailea **jada** egiaztatuta badago, ibilbide horretara (adibidez, login formulariora) sartzea eragotzi eta beste orri batera birbideratzen du.

Ibilbide batean honela erabiltzen dira:

```php
Route::get('/dashboard', [DashboardController::class, 'index'])
    ->middleware('auth');
```

## Middleware propio bat sortu

Artisanekin sortzen da:

```bash
php artisan make:middleware CheckIsSundayMiddleware
```

Honek `app/Http/Middleware/CheckIsSundayMiddleware.php` fitxategia sortzen du, `handle()` metodo bakarrarekin. Adibide gisa, igandeetan aplikazioa mantentze-lanetan dagoela adieraziko duen middleware bat osatuko dugu:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class CheckIsSundayMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        if (now()->isSunday()) {
            return response('Igandeetan aplikazioa mantentze-lanetan dago.');
        }

        return $next($request);
    }
}
```

- **`$request`**: sarrerako eskaera, ibilbideko kontroladoreari helaraziko litzaiokeena.
- **`$next`**: hurrengo urratsa (beste middleware bat edo, ez badago gehiago, kontroladorea bera) exekutatzen duen *closure* bat.
- **`return $next($request)`**: eskaerari aurrera jarraitzen uzten dio. Hau idazten ez badugu (adibidez, beste erantzun bat itzultzen badugu), eskaera **gelditzen da hor**, eta kontroladorea inoiz ez da exekutatuko.

## Erregistratu eta erabili

Lehenik, izen bat eman behar diogu `bootstrap/app.php` fitxategian, `alias()` metodoarekin:

```php
use App\Http\Middleware\CheckIsSundayMiddleware;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->alias([
        'check.sunday' => CheckIsSundayMiddleware::class,
    ]);
})
```

Izen hori eman ondoren, hiru modutan erabil dezakegu:

**1. Ibilbide bakarrean**

```php
Route::get('/dashboard', [DashboardController::class, 'index'])
    ->middleware('check.sunday');
```

**2. Ibilbide-multzo batean**

```php
Route::middleware('check.sunday')->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
    // beste ibilbide batzuk
});
```

**3. Kontroladore batetik**

Laravel 11tik aurrera, kontroladoreak `HasMiddleware` interfazea inplementatu dezake eta `middleware()` metodo estatiko bat definitu, eraikitzailean `$this->middleware(...)` jartzen zuen aurreko sistemaren ordez:

```php
use Illuminate\Routing\Controllers\HasMiddleware;
use Illuminate\Routing\Controllers\Middleware;

class DashboardController extends Controller implements HasMiddleware
{
    public static function middleware(): array
    {
        return [
            new Middleware('check.sunday', only: ['index']),
        ];
    }
}
```

!!! tip "Globalki erregistratu"
    Ibilbide zehatzetan jarri beharrean, middleware bat **eskaera guztietan** exekutatu nahi izanez gero, `append()` erabiliko genuke `bootstrap/app.php`-n:

    ```php
    $middleware->append(CheckIsSundayMiddleware::class);
    ```

## Adibide praktiko gehiago

Atal honek middleware-aren funtzionamendu orokorra azaltzen du. Adibide praktiko xehatu bat —sarbidea data-leiho baten arabera mugatzen duen middleware bat, TxurdiGest proiektuan— CRUD praktikako [Middleware adibidea](../../CRUD/middleware-adibidea.md) atalean duzu.

<https://laravel.com/framework/docs/13.x/middleware#defining-middleware>
