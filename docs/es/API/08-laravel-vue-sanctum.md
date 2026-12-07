# 8. Laravel + Vue 3 + Sanctum

## Arquitectura

En Txurdigest, Laravel sirve la API en `http://localhost:8000` y Vue muestra la interfaz en `http://localhost:5173`. Son dos proyectos hermanos, `txurdigest-api` y `txurdigest-web`. Por ejemplo, la ruta `/students` de Vue muestra una tabla y `GET /api/students` de Laravel devuelve los datos de esa tabla.

## 1. Fortify gestiona el login

Fortify registra los endpoints de autenticación. Vue muestra el formulario y envía los datos a `POST /login`. Fortify valida las credenciales e inicia la sesión. Desde `txurdigest-api`, instala Sanctum y Fortify:

```powershell
php artisan install:api
composer require laravel/fortify
php artisan fortify:install
```

Para esta configuración, `config/fortify.php` deja el formulario a cargo de Vue y habilita el login y logout con el guard web:

```php
// config/fortify.php
'guard' => 'web',
'views' => false,
'features' => [],
```

Comprueba que `bootstrap/providers.php` registra `App\Providers\FortifyServiceProvider::class`. Con MySQL configurado, `php artisan migrate` crea las tablas que usan la aplicación y las sesiones.

## 2. Sanctum reconoce la sesión en la API

Sanctum admite la cookie de sesión para una SPA propia. Activa `statefulApi()` dentro del bloque `withMiddleware` existente de `bootstrap/app.php`:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->statefulApi();
})
```

En el `.env` de Laravel, configura la URL, la sesión local y el host de Vue con su puerto:

```dotenv
APP_URL=http://localhost:8000
SESSION_DRIVER=database
SESSION_DOMAIN=null
SESSION_PATH=/
SESSION_SECURE_COOKIE=false
SANCTUM_STATEFUL_DOMAINS=localhost:5173
```

En `SANCTUM_STATEFUL_DOMAINS` se escribe `localhost:5173`, sin esquema. Si falta esa entrada, el login puede responder correctamente y la API devolver `401`. Para la SPA de Txurdigest usamos cookies. Los tokens del tipo `Authorization: Bearer …` sirven para clientes que se autentican mediante tokens, por ejemplo una aplicación móvil. Cuando cambies el `.env` o estos archivos, `php artisan config:clear` elimina una posible configuración en caché.

## 3. CORS permite el origen de Vue

Los puertos distintos hacen que los dos sitios sean orígenes diferentes. CORS permite que el navegador de Vue lea las respuestas de Laravel y use credenciales en las rutas indicadas. Desde el backend, publica el archivo de configuración:

```powershell
php artisan config:publish cors
```

En el array de `config/cors.php`, ajusta las siguientes entradas. Incluye también `login` y `logout` porque Fortify registra ambas rutas fuera de `/api`:

```php
// config/cors.php
'paths' => ['api/*', 'sanctum/csrf-cookie', 'login', 'logout'],
'allowed_methods' => ['*'],
'allowed_origins' => ['http://localhost:5173'],
'allowed_headers' => ['*'],
'supports_credentials' => true,
```

## 4. Axios envía cookies y la cabecera CSRF

Axios es el cliente HTTP que usa Vue. Desde la carpeta común, la que contiene las dos carpetas hermanas, entra en el frontend antes de instalarlo:

```powershell
Set-Location .\txurdigest-web
npm.cmd install axios
```

En `txurdigest-web/.env.local`, indica la URL raíz del backend:

```dotenv
VITE_API_URL=http://localhost:8000
```

Crea el cliente compartido en `txurdigest-web/src/api.js`:

```js
import axios from 'axios'

export const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  withCredentials: true,
  withXSRFToken: true,
  headers: { Accept: 'application/json' },
})
```

`withCredentials` habilita las cookies en peticiones entre orígenes. `withXSRFToken` hace que Axios envíe la cabecera `X-XSRF-TOKEN`. La protección CSRF comprueba que las peticiones que cambian el estado se originan en un cliente que conoce ese valor. Por ejemplo, Vue pide primero la cookie CSRF y luego envía el formulario:

```js
await api.get('/sanctum/csrf-cookie')
await api.post('/login', { email, password })
```

## 5. Laravel protege el listado y Vue muestra el JSON

`auth:sanctum` exige una identidad autenticada para ejecutar la ruta. Por ejemplo, en `routes/api.php`:

```php
use App\Http\Controllers\Api\StudentController;

Route::get('/students', [StudentController::class, 'index'])
    ->middleware('auth:sanctum');
```

El controlador lee la tabla `students` y devuelve un array JSON con `id`, `name`, `email` y `city`. En Vue, `data` es el cuerpo de la respuesta de Axios:

```js
const { data } = await api.get('/api/students')
students.value = data
```

En `StudentsView.vue`, `v-for` crea una fila por alumno y `:key="student.id"` identifica cada fila. Si el controlador devuelve una colección de API Resources con su envoltorio predeterminado, el array estará en `data.data`. La guarda de Vue Router decide si muestra la pantalla. Laravel protege los datos de la API con su middleware.

## Guías paso a paso de Txurdigest

Las guías reúnen el montaje completo y el código de las pantallas. La primera va desde las herramientas de Windows hasta el login con cookies. La segunda cubre Vue Router, la portada, la redirección al listado, el endpoint, la tabla y el cierre de sesión.

- [Descargar las dos guías en Markdown (castellano)](../../downloads/txurdigest-guias.zip)
- [Descargar las dos guías en Markdown (euskera)](../../downloads/txurdigest-gidak-eu.zip)
- [Fortify](https://laravel.com/docs/13.x/fortify) · [Sanctum para SPA](https://laravel.com/docs/13.x/sanctum#spa-authentication) · [Protección CSRF](https://laravel.com/docs/13.x/csrf)
