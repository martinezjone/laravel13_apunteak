# Txurdigest desde cero con Laravel 13 y Vue

Guía para Windows, PowerShell y MySQL de MAMP. Al terminar podrás iniciar sesión desde Vue, consultar el usuario autenticado, mantener la sesión al recargar y cerrarla desde el navegador.

~~~text
txurdigest/
├── txurdigest-api/   Laravel, API en http://localhost:8000
└── txurdigest-web/   Vue, interfaz en http://localhost:5173
~~~

En el montaje original la carpeta común se llama `txurdigestapi`. Puedes conservar ese nombre si ya tienes los proyectos. Los nombres de las dos carpetas interiores son los que importan para seguir los comandos.

Puedes empezar por cualquiera de los dos proyectos. Aquí empezamos por Laravel para disponer de una API real antes de escribir la primera pantalla de Vue. MAMP aporta MySQL y Artisan sirve el backend en su propio puerto, sin pasar por una subcarpeta de Apache.

## 1. Comprobar las herramientas

Abre PowerShell y ejecuta estos comandos:

~~~powershell
php -v
php --ini
php -m
composer --version
git --version
node -v
npm.cmd -v
~~~

| Herramienta | Qué comprobar |
|---|---|
| PHP | Laravel 13 requiere PHP 8.3 o superior. MAMP 8.3.1 funcionó en el montaje. Si tienes varios PHP, `Get-Command php` muestra el que usa PowerShell. |
| Extensiones de PHP | Comprueba `pdo_mysql` para MySQL y `curl` para el instalador. |
| Composer | Si falta, instala Composer para Windows y selecciona el PHP que uses en consola. |
| Git | Instálalo si vas a inicializar un repositorio. |
| Node.js y npm | Para este recorrido usamos Node 26 con npm. `npm.cmd` permite invocar npm directamente desde PowerShell. |

[Requisitos de Laravel](https://laravel.com/docs/13.x/deployment#server-requirements) · [Composer para Windows](https://getcomposer.org/doc/00-intro.md#installation-windows) · [Git para Windows](https://git-scm.com/install/windows)

### Si falta cURL

Si `laravel new` termina con `Call to undefined function ... curl_init()`, ejecuta `php --ini` y abre el archivo que indica **Loaded Configuration File**. En el montaje con MAMP fue `C:\MAMP\bin\php\php8.3.1\php.ini`. Busca `;extension=curl`, quita el punto y coma inicial y guarda.

~~~powershell
php --ri curl
~~~

Cuando muestre `cURL support => enabled`, puedes repetir `laravel new`. Los avisos de seguridad de Composer corresponden a sus dependencias y se consultan con `composer global audit`.

### Si falta Node o la versión es demasiado antigua

`npm create vue@latest` descarga y ejecuta **create-vue**, el asistente de Vue. Node se instala por separado. El aviso `EBADENGINE` indica que la versión de Node activa queda fuera del rango que pide el paquete. En el montaje, Node 22.17.1 quedó por debajo del mínimo señalado por el asistente.

Puedes instalar Node desde el [instalador oficial de Windows](https://nodejs.org/en/download) o usar **fnm** si quieres gestionar versiones desde PowerShell. Si usas el instalador oficial, cierra y vuelve a abrir PowerShell y verifica `node -v` y `npm.cmd -v`. Para reproducir el recorrido con fnm:

~~~powershell
winget install --id Schniz.fnm --exact
~~~

Cierra PowerShell y abre una ventana nueva para recoger el cambio en `PATH`. Si usas la terminal integrada, reinicia VS Code. Después ejecuta:

~~~powershell
fnm --version
fnm env --shell powershell | Out-String | Invoke-Expression
fnm install 26
fnm default 26
fnm use default
node -v
npm.cmd -v
~~~

### Activar Node automáticamente al abrir PowerShell

Crea el perfil si todavía no existe y ábrelo:

~~~powershell
if (-not (Test-Path -LiteralPath $PROFILE.CurrentUserAllHosts)) {
    New-Item -ItemType File -Path $PROFILE.CurrentUserAllHosts -Force | Out-Null
}
notepad $PROFILE.CurrentUserAllHosts
~~~

Añade estas líneas una sola vez al final del archivo:

~~~powershell
fnm env --shell powershell | Out-String | Invoke-Expression
fnm use default
~~~

Guarda y abre otra ventana. `node -v` debe mostrar `v26.x.x`. Si sigue apareciendo la versión anterior, comprueba `fnm --version`, `fnm default` y `Get-Command node` en esa ventana.

[Inicio rápido de Vue](https://vuejs.org/guide/quick-start.html) · [Configuración de fnm para PowerShell](https://github.com/Schniz/fnm#powershell)

## 2. Crear la API con el instalador de Laravel

Desde la carpeta donde guardas tus proyectos, crea la carpeta común y entra en ella. Si ya existe, entra directamente.

~~~powershell
New-Item -ItemType Directory -Path txurdigest
Set-Location txurdigest
composer global require laravel/installer
laravel --version
~~~

Si `laravel` no se reconoce después de instalarlo, ejecuta `composer global config bin-dir --absolute`, añade la ruta devuelta al `Path` de usuario de Windows y abre una terminal nueva. Si ya tenías el instalador, puedes empezar por `laravel --version`.

~~~powershell
laravel new txurdigest-api
~~~

### Opciones de starter kit

| Opción | Qué prepara |
|---|---|
| **None** | Laravel base. Es la opción de Txurdigest porque crearemos Vue como proyecto separado. |
| **React** | Interfaz React dentro de Laravel, con Inertia. |
| **Svelte** | Interfaz Svelte dentro de Laravel, con Inertia. |
| **Vue** | Interfaz Vue dentro de Laravel, con Inertia y rutas gestionadas por Laravel. |
| **Livewire** | Interfaz integrada con componentes Livewire, PHP y Blade. |

Con un kit, el instalador puede preguntar por el proveedor de autenticación. La versión usada en el montaje ofrece la autenticación integrada de Laravel, WorkOS o la opción de omitir el código inicial de autenticación. Con **None** instalaremos Fortify después.

### Otras preguntas del instalador

| Pregunta | Elección para Txurdigest |
|---|---|
| Framework de pruebas | **Pest**. Se apoya en PHPUnit y permite escribir pruebas con funciones. PHPUnit también sirve y usa habitualmente clases y métodos. |
| Laravel Boost | **No**. Es una ayuda opcional para asistentes de programación. Si aparece `[yes]`, escribe `no` antes de pulsar Enter. |
| Base de datos | **MySQL**, porque usaremos MAMP. |
| Ejecutar las migraciones ahora | **No**, si pregunta. Primero configuraremos la base de datos. |
| Inicializar Git | **Sí**, si aparece y quieres un repositorio para el backend. El instalador también admite `laravel new txurdigest-api --git` desde el principio. |
| Instalar dependencias de npm y compilar | **No**. Instalaremos las dependencias de la interfaz en el proyecto Vue. |

Entra en el proyecto y comprueba la versión:

~~~powershell
Set-Location txurdigest-api
php artisan --version
~~~

Debe mostrar Laravel **13.x**. [Instalación](https://laravel.com/docs/13.x/installation) · [Starter kits](https://laravel.com/docs/13.x/starter-kits)

## 3. Crear la base de datos y preparar el .env

Arranca MySQL en MAMP y crea una base vacía llamada `txurdigest_api` desde phpMyAdmin o tu cliente MySQL habitual. Abre `txurdigest-api/.env`. Conserva `APP_KEY` y ajusta las entradas siguientes. Si `APP_KEY` está vacío, ejecuta `php artisan key:generate`.

~~~dotenv
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=txurdigest_api
DB_USERNAME=root
DB_PASSWORD=root

SESSION_DRIVER=database
SESSION_DOMAIN=null
SESSION_PATH=/
SESSION_SECURE_COOKIE=false

SANCTUM_STATEFUL_DOMAINS=localhost:5173
~~~

El puerto, usuario y contraseña de MySQL son ejemplos. Usa los de tu MAMP. Si comentaste o añadiste entradas, comprueba que al final haya un solo valor activo por variable. Mantén `localhost` en ambas URLs del navegador. `DB_HOST` corresponde a la conexión de PHP con MySQL y puede ser `127.0.0.1`.

**Añade `SANCTUM_STATEFUL_DOMAINS` aunque no aparezca en el archivo generado.** Va sin el esquema `http://`. Esta línea indica a Sanctum que las peticiones del frontend en el puerto `5173` pueden usar la sesión de Laravel.

## 4. Instalar Sanctum y Fortify

**Fortify** ofrece los endpoints de inicio y cierre de sesión. **Sanctum** identifica al usuario cuando Vue llama a una ruta protegida. En este proyecto la sesión viaja mediante una cookie del navegador. El esquema HTTP Bearer se usa cuando se envía un token. Breeze es otra forma de obtener código inicial para el login y el registro, tareas que aquí cubre Fortify.

Ejecuta estos comandos desde `txurdigest-api`:

~~~powershell
php artisan install:api
composer require laravel/fortify
php artisan fortify:install
~~~

Si `install:api` ofrece migrar, elige **No** y migra en el paso 6.

En `bootstrap/app.php`, añade la llamada dentro del bloque `withMiddleware` existente. Deja un solo bloque `withMiddleware` y conserva las demás opciones del archivo:

~~~php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->statefulApi();
})
~~~

En el mismo archivo, `withRouting` debe incluir `api: __DIR__.'/../routes/api.php'`. Revisa que `bootstrap/providers.php` enumere `App\Providers\FortifyServiceProvider::class` y añádelo si falta.

En `config/fortify.php`, cambia estos valores dentro del array existente:

~~~php
'guard' => 'web',
'views' => false,
'features' => [],
~~~

Con esto Vue pone el formulario y Fortify gestiona login y logout. Para la primera prueba crearemos un usuario con Tinker.

[Sanctum para SPA](https://laravel.com/docs/13.x/sanctum#spa-authentication) · [Fortify](https://laravel.com/docs/13.x/fortify)

## 5. Permitir las peticiones del frontend con CORS

Aunque ambos servidores usen `localhost`, el puerto forma parte del origen. Configura Laravel para que acepte peticiones con cookies desde `http://localhost:5173`.

~~~powershell
php artisan config:publish cors
~~~

El comando solo crea `config/cors.php` con los valores predeterminados. **Abre el archivo en `txurdigest-api/config/cors.php`, sustituye todo su contenido por el bloque siguiente y guarda.**

En el bloque `return` activo, `allowed_origins` debe contener `http://localhost:5173` y `supports_credentials` debe ser `true`. Si ves otro bloque con líneas que empiezan por `//`, esas líneas son comentarios. Con el origen comodín `['*']`, el navegador bloquea las peticiones de Axios que llevan credenciales.

~~~php
<?php

return [
    'paths' => ['api/*', 'sanctum/csrf-cookie', 'login', 'logout'],
    'allowed_methods' => ['*'],
    'allowed_origins' => ['http://localhost:5173'],
    'allowed_origins_patterns' => [],
    'allowed_headers' => ['*'],
    'exposed_headers' => [],
    'max_age' => 0,
    'supports_credentials' => true,
];
~~~

Incluye `login` y `logout` porque Fortify registra esas rutas en la raíz del backend.

## 6. Migrar, comprobar las rutas y crear el usuario local

~~~powershell
php artisan config:clear
php artisan migrate
php artisan route:list
~~~

Comprueba que aparecen `GET /sanctum/csrf-cookie`, `POST /login`, `POST /logout` y `GET /api/user`. Si falta esta última, añade lo siguiente a `routes/api.php`, con un único `<?php` al inicio y sin duplicar imports. Laravel añade el prefijo `/api` automáticamente.

~~~php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;

Route::get('/user', function (Request $request) {
    return $request->user();
})->middleware('auth:sanctum');
~~~

Ejecuta `php artisan tinker` y pega esta instrucción. Usa estas credenciales solo para la prueba local:

~~~php
\App\Models\User::create([
    'name' => 'Usuario de prueba',
    'email' => 'prueba@example.test',
    'password' => \Illuminate\Support\Facades\Hash::make('TxurdiLocal2026!'),
]);
~~~

Escribe `exit` y arranca Laravel. Deja esta terminal abierta:

~~~powershell
php artisan serve --host=localhost --port=8000
~~~

En otra terminal, comprueba que Laravel responde:

~~~powershell
curl.exe -i -H "Accept: application/json" http://localhost:8000/api/user
~~~

Esperamos **401 Unauthorized** porque esta petición se hace sin iniciar sesión. La URL del backend es `http://localhost:8000`, sin una `s` al final de `localhost`.

## 7. Crear el frontend con Vue

Desde otra terminal, entra en la carpeta común que contiene `txurdigest-api`. Si estás dentro del backend, ejecuta primero `Set-Location ..`.

~~~powershell
node -v
npm.cmd create vue@latest
~~~

Si npm pide permiso para descargar `create-vue`, responde `y`. Escribe **txurdigest-web** como nombre. Para esta primera pantalla usa JavaScript y deja desactivadas las opciones adicionales como TypeScript, Router, Pinia y las opciones de pruebas. Si aparece la opción de omitir el contenido de ejemplo, puedes marcarla.

~~~powershell
Set-Location txurdigest-web
npm.cmd install
npm.cmd install axios
~~~

## 8. Configurar Axios y la pantalla de Vue

Crea `txurdigest-web/.env.local`:

~~~dotenv
VITE_API_URL=http://localhost:8000
~~~

Crea `txurdigest-web/src/api.js`:

~~~js
import axios from 'axios'

export const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  withCredentials: true,
  withXSRFToken: true,
  headers: {
    Accept: 'application/json',
  },
})
~~~

`withCredentials` permite usar las cookies en peticiones entre los dos orígenes. `withXSRFToken` hace que Axios envíe el valor de `XSRF-TOKEN` en la cabecera que Laravel valida. La URL base apunta a la raíz del backend porque `/login` y `/api/user` tienen prefijos distintos.

Deja `src/main.js` así:

~~~js
import { createApp } from 'vue'
import App from './App.vue'

createApp(App).mount('#app')
~~~

Sustituye `src/App.vue` por este componente:

~~~vue
<script setup>
import { onMounted, ref } from 'vue'
import { api } from './api'

const email = ref('')
const password = ref('')
const user = ref(null)
const error = ref('')
const busy = ref(true)

async function loadUser() {
  const { data } = await api.get('/api/user')
  user.value = data
}

onMounted(async () => {
  try {
    await loadUser()
  } catch (requestError) {
    if (requestError.response?.status !== 401) {
      error.value = 'No se pudo consultar la sesión.'
    }
  } finally {
    busy.value = false
  }
})

async function login() {
  busy.value = true
  error.value = ''

  try {
    await api.get('/sanctum/csrf-cookie')
    await api.post('/login', {
      email: email.value,
      password: password.value,
    })
    password.value = ''
    await loadUser()
  } catch (requestError) {
    error.value = requestError.response?.data?.message ?? 'No se pudo iniciar sesión.'
  } finally {
    busy.value = false
  }
}

async function logout() {
  busy.value = true
  error.value = ''

  try {
    await api.post('/logout')
    user.value = null
  } catch (requestError) {
    error.value = requestError.response?.data?.message ?? 'No se pudo cerrar sesión.'
  } finally {
    busy.value = false
  }
}
</script>

<template>
  <main>
    <h1>Txurdigest</h1>
    <p v-if="error" role="alert">{{ error }}</p>

    <section v-if="user">
      <p>Sesión iniciada como {{ user.name }} ({{ user.email }}).</p>
      <button type="button" :disabled="busy" @click="logout">
        Cerrar sesión
      </button>
    </section>

    <form v-else @submit.prevent="login">
      <p>
        <label for="email">Correo</label>
        <input id="email" v-model="email" type="email" autocomplete="username" required>
      </p>
      <p>
        <label for="password">Contraseña</label>
        <input
          id="password"
          v-model="password"
          type="password"
          autocomplete="current-password"
          required
        >
      </p>
      <button type="submit" :disabled="busy">Iniciar sesión</button>
    </form>
  </main>
</template>
~~~

`ref()` guarda valores reactivos. `v-model` vincula cada campo con su variable. `@submit.prevent` ejecuta el login sin recargar la página. `onMounted()` consulta la sesión al abrir o recargar Vue. La primera llamada del formulario obtiene la cookie CSRF, la segunda inicia la sesión y la tercera recupera el usuario.

## 9. Arrancar Vue y verificar el inicio de sesión

Con MySQL y Laravel en marcha, ejecuta desde `txurdigest-web`:

~~~powershell
npm.cmd run dev -- --host localhost --port 5173 --strictPort
~~~

Abre **http://localhost:5173/** y, en las herramientas del navegador, selecciona **Red**.

| Prueba | Resultado esperado |
|---|---|
| Abrir Vue sin sesión | `GET /api/user` devuelve `401` y aparece el formulario. |
| Iniciar sesión con `prueba@example.test` y `TxurdiLocal2026!` | CSRF devuelve `204`, el login `200` y `GET /api/user` `200`. Aparece «Usuario de prueba». |
| Recargar la página | `GET /api/user` sigue en `200` y ves el nombre. |
| Cerrar sesión y recargar | Vuelve el formulario y `GET /api/user` devuelve `401`. |

## 10. Volver a abrir el proyecto otro día

En VS Code puedes abrir la carpeta común y crear dos terminales con **+**. Si prefieres una ventana por proyecto, desde la carpeta común usa `code -n .\txurdigest-web` para abrir Vue en otra ventana y conservar la terminal de Laravel.

1. Arranca MySQL en MAMP.
2. En la primera terminal, entra en `txurdigest-api` y ejecuta `php artisan serve --host=localhost --port=8000`.
3. En la segunda, entra en `txurdigest-web` y ejecuta `npm.cmd run dev -- --host localhost --port 5173 --strictPort`.
4. Abre `http://localhost:5173/` y conserva las dos terminales abiertas. Si editas `.env.local` con Vite en marcha, reinícialo con `Ctrl+C` y vuelve a ejecutar el comando.

## Errores que puedes reconocer

| Síntoma | Qué revisar |
|---|---|
| `fnm` no se reconoce después de instalarlo | Cierra y abre PowerShell o reinicia VS Code para que recoja el cambio de `PATH`. |
| `EBADENGINE` al lanzar create-vue | Comprueba la versión activa con `node -v` y compárala con el rango del aviso. |
| `curl_init()` no existe | Habilita `extension=curl` en el archivo que indique `php --ini`. |
| Error al migrar | Revisa que MAMP tenga MySQL activo, que la base exista y que coincidan puerto y credenciales. |
| npm da `ENOENT` y busca `package.json` en la carpeta común | Entra en `txurdigest-web`. Comprueba con `Get-Location` y `Test-Path package.json`. |
| `419` en `POST /login` | Comprueba que antes se llamó a `/sanctum/csrf-cookie` y que el navegador envía `X-XSRF-TOKEN`. Usa `localhost` en ambas URLs. |
| Error de CORS | Revisa que el origen sea exactamente `http://localhost:5173`, que CORS incluya las cuatro rutas y que acepte credenciales. |
| El login responde `200` y luego `/api/user` devuelve `401` | Revisa primero `SANCTUM_STATEFUL_DOMAINS=localhost:5173` y `statefulApi()`. Ejecuta `php artisan config:clear` y vuelve a probar. Esta fue la causa del fallo en Txurdigest. |
| `422` en el login | Lee la respuesta JSON de `POST /login` y comprueba correo y contraseña. |
