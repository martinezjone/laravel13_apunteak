# TxurdiGest · Ejemplo de middleware

En este apartado ponemos en práctica, dentro de TxurdiGest, la explicación general de middleware que viste en [Middleware](../Laravel%20Elementuak/Rutak%20eta%20kontroladoreak/middleware.md).

Situación: el profesorado solo puede editar las notas del alumnado durante los **primeros 5 días del mes**. Esto no es una validación —no comprueba el valor de la nota, que esté entre `0` y `10`, por ejemplo—, sino algo que controla **cuándo** se puede acceder a esa acción. Por eso le corresponde a un middleware, y no a la llamada `validate()` del controlador.

## 1. Crear el middleware

```bash
php artisan make:middleware RestrictGradeEditingMiddleware
```

## 2. Escribir la condición en el método `handle()`

En `app/Http/Middleware/RestrictGradeEditingMiddleware.php`:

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

`now()->format('j')` devuelve el número del día del mes (1-31, sin ceros). Si estamos después del día 5, detenemos la solicitud y volvemos a la pantalla `students.grades.edit` con un mensaje `status`. El método `EnrollmentController::updateGrade()` **nunca llega a ejecutarse** fuera de esos días.

## 3. Darle nombre en `bootstrap/app.php`

```php
use App\Http\Middleware\RestrictGradeEditingMiddleware;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->alias([
        'grade.window' => RestrictGradeEditingMiddleware::class,
    ]);
})
```

## 4. Aplicarlo a la ruta de guardar la nota

En `routes/web.php`, lo aplicamos solo a `students.grades.update`, sin afectar a la matrícula ni a otras acciones:

```php
Route::put('/students/{student}/modules/{module}/grade', [EnrollmentController::class, 'updateGrade'])
    ->name('students.grades.update')
    ->middleware('grade.window');
```


[Anterior · Imagen del estudiante](ikaslearen-argazkia.md)
