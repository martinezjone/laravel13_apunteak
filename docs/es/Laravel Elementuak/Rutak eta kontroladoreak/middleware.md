# Middleware

## ¿Qué es un middleware?

Un middleware es un filtro que se aplica a una solicitud (*request*) antes de que llegue al controlador —o a la respuesta (*response*) antes de enviarla—. Se usa sobre todo para comprobar si un usuario está autenticado, pero también para cualquier otra condición: un horario, un rol, una IP...

En el sistema de rutas podemos asignar un middleware a una ruta o a un grupo de rutas. Cuando llega la solicitud, el middleware puede decidir:

- **Dejarla pasar** (llegará con normalidad al controlador), o
- **Detenerla** y devolver otra respuesta (por ejemplo, redirigir a `login` o devolver un error 403).

## Los que trae Laravel por defecto: `auth` y `guest`

Los middlewares más conocidos que trae Laravel de serie son:

- **`auth`**: si el usuario no está autenticado (no ha iniciado sesión), impide el acceso a esa ruta y lo redirige al login.
- **`guest`**: hace lo contrario — si el usuario **ya** está autenticado, le impide acceder a esa ruta (por ejemplo, al formulario de login) y lo redirige a otra página.

Se usan así en una ruta:

```php
Route::get('/dashboard', [DashboardController::class, 'index'])
    ->middleware('auth');
```

## Crear un middleware propio

Se crea con Artisan:

```bash
php artisan make:middleware CheckIsSundayMiddleware
```

Esto crea el archivo `app/Http/Middleware/CheckIsSundayMiddleware.php`, con un único método `handle()`. Como ejemplo, montaremos uno que avise de que la aplicación está en mantenimiento los domingos:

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
            return response('Los domingos la aplicación está en mantenimiento.');
        }

        return $next($request);
    }
}
```

- **`$request`**: la solicitud entrante, la que llegaría al controlador de la ruta.
- **`$next`**: un *closure* que ejecuta el siguiente paso (otro middleware o, si no hay más, el propio controlador).
- **`return $next($request)`**: deja que la solicitud continúe. Si no escribimos esto (por ejemplo, devolvemos otra respuesta en su lugar), la solicitud **se detiene ahí**, y el controlador nunca llega a ejecutarse.

## Registrarlo y usarlo

Primero hay que darle un nombre en `bootstrap/app.php`, con el método `alias()`:

```php
use App\Http\Middleware\CheckIsSundayMiddleware;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->alias([
        'check.sunday' => CheckIsSundayMiddleware::class,
    ]);
})
```

Una vez le hemos dado ese nombre, podemos usarlo de tres formas:

**1. En una sola ruta**

```php
Route::get('/dashboard', [DashboardController::class, 'index'])
    ->middleware('check.sunday');
```

**2. En un grupo de rutas**

```php
Route::middleware('check.sunday')->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
    // otras rutas
});
```

**3. Desde un controlador**

Desde Laravel 11, un controlador puede implementar la interfaz `HasMiddleware` y definir un método estático `middleware()`, en lugar del antiguo `$this->middleware(...)` en el constructor:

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

!!! tip "Registrarlo globalmente"
    Si en vez de rutas concretas quisiéramos que un middleware se ejecutara en **todas** las solicitudes, usaríamos `append()` en `bootstrap/app.php`:

    ```php
    $middleware->append(CheckIsSundayMiddleware::class);
    ```

## Más ejemplos prácticos

Este apartado explica el funcionamiento general del middleware. Tienes un ejemplo práctico más detallado —un middleware que restringe el acceso según una ventana de fechas, en el proyecto TxurdiGest— en la práctica de CRUD [Ejemplo de middleware](../../CRUD/middleware-adibidea.md).

<https://laravel.com/framework/docs/13.x/middleware#defining-middleware>
