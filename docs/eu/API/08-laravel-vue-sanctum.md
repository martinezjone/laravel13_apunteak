# 8. Laravel + Vue 3 + Sanctum

## Arkitektura

Txurdigest-en, Laravel-ek APIa eskaintzen du `http://localhost:8000` helbidean eta Vue-k interfazea erakusten du `http://localhost:5173` helbidean. Bi proiektuak karpeta berean daude, `txurdigest-api` eta `txurdigest-web`. Adibidez, Vue-ren `/students` ibilbideak taula erakusten du eta Laravel-en `GET /api/students` endpoint-ak taulako datuak itzultzen ditu.

## 1. Fortify-k saio-hasiera kudeatzen du

Fortify-k autentifikazio-endpoint-ak erregistratzen ditu. Vue-k formularioa erakusten du eta datuak `POST /login` bidez bidaltzen ditu. Fortify-k kredentzialak balidatu eta saioa irekitzen du. `txurdigest-api` karpetatik, instalatu Sanctum eta Fortify:

```powershell
php artisan install:api
composer require laravel/fortify
php artisan fortify:install
```

Konfigurazio honetan, `config/fortify.php` fitxategiak formularioa Vue-ren esku uzten du eta `web` guard-a erabiltzen du saioa hasi eta ixteko:

```php
// config/fortify.php
'guard' => 'web',
'views' => false,
'features' => [],
```

`bootstrap/providers.php` fitxategian `App\Providers\FortifyServiceProvider::class` erregistratuta egon behar da. MySQL konfiguratuta dagoenean, `php artisan migrate` aginduak aplikazioaren eta saioen taulak sortzen ditu.

## 2. Sanctum-ek APIko saioa ezagutzen du

Sanctum-ek saio-cookiea erabil dezake gure SPA autentifikatzeko. Aktibatu `statefulApi()` `bootstrap/app.php` fitxategiko `withMiddleware` blokean:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->statefulApi();
})
```

Laravel-en `.env` fitxategian, konfiguratu URLa, tokiko saioa eta Vue-ren hosta eta ataka:

```dotenv
APP_URL=http://localhost:8000
SESSION_DRIVER=database
SESSION_DOMAIN=null
SESSION_PATH=/
SESSION_SECURE_COOKIE=false
SANCTUM_STATEFUL_DOMAINS=localhost:5173
```

`SANCTUM_STATEFUL_DOMAINS` aldagaian `localhost:5173` idazten da, eskemarik gabe. Sarrera hori falta bada, saio-hasierak ondo erantzun arren, APIak `401` itzul dezake. Txurdigest-eko SPAk cookieak erabiltzen ditu. `Authorization: Bearer …` motako tokenak token bidez autentifikatzen diren bezeroek erabil ditzakete, esaterako, mugikorretarako aplikazio batek. `.env` edo konfigurazio-fitxategiak aldatzean, `php artisan config:clear` aginduak cacheko konfigurazioa garbitzen du.

## 3. CORSek Vue-ren jatorria baimentzen du

Ataka desberdinak dituztenez, bi guneek jatorri desberdina dute. CORSek Vue-ren nabigatzaileari Laravel-en erantzunak irakurtzeko eta adierazitako ibilbideetan kredentzialak erabiltzeko baimena ematen dio. Backend-etik, argitaratu konfigurazio-fitxategia:

```powershell
php artisan config:publish cors
```

`config/cors.php` fitxategiko arrayan, egokitu sarrera hauek. Sartu `login` eta `logout` ere, Fortify-k bi ibilbideak `/api` aurrizkitik kanpo erregistratzen dituelako:

```php
// config/cors.php
'paths' => ['api/*', 'sanctum/csrf-cookie', 'login', 'logout'],
'allowed_methods' => ['*'],
'allowed_origins' => ['http://localhost:5173'],
'allowed_headers' => ['*'],
'supports_credentials' => true,
```

## 4. Axios-ek cookieak eta CSRF goiburua bidaltzen ditu

Axios Vue-k erabiltzen duen HTTP bezeroa da. Bi proiektuak dituen karpetatik, sartu frontend-eko karpetan instalatu aurretik:

```powershell
Set-Location .\txurdigest-web
npm.cmd install axios
```

`txurdigest-web/.env.local` fitxategian, adierazi backend-aren oinarrizko URLa:

```dotenv
VITE_API_URL=http://localhost:8000
```

Sortu HTTP bezero partekatua `txurdigest-web/src/api.js` fitxategian:

```js
import axios from 'axios'

export const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  withCredentials: true,
  withXSRFToken: true,
  headers: { Accept: 'application/json' },
})
```

`withCredentials` aukerak jatorri desberdinen arteko eskaeretan cookieak erabiltzea ahalbidetzen du. `withXSRFToken` aukerarekin, Axios-ek `X-XSRF-TOKEN` goiburua bidaltzen du. CSRF babesak egiaztatzen du egoera aldatzen duten eskaerak balio hori ezagutzen duen bezero batetik datozela. Adibidez, Vue-k CSRF cookiea eskatu eta gero bidaltzen du formularioa:

```js
await api.get('/sanctum/csrf-cookie')
await api.post('/login', { email, password })
```

## 5. Laravel-ek zerrenda babesten du eta Vue-k JSONa erakusten du

`auth:sanctum` middlewareak erabiltzailea autentifikatuta egotea eskatzen du ibilbidea exekutatzeko. Adibidez, `routes/api.php` fitxategian:

```php
use App\Http\Controllers\Api\StudentController;

Route::get('/students', [StudentController::class, 'index'])
    ->middleware('auth:sanctum');
```

Kontrolatzaileak `students` taula irakurtzen du eta `id`, `name`, `email` eta `city` eremuak dituen JSON array bat itzultzen du. Vue-n, `data` Axios-en erantzunaren gorputza da:

```js
const { data } = await api.get('/api/students')
students.value = data
```

`StudentsView.vue` fitxategian, `v-for` direktibak errenkada bat sortzen du ikasle bakoitzeko eta `:key="student.id"` atributuak errenkada bakoitza identifikatzen du. Kontrolatzaileak bilgarri lehenetsia duen API Resources bilduma bat itzultzen badu, arraya `data.data` barruan dago. Vue Router-en guardak pantaila erakutsi ala ez erabakitzen du. Laravel-ek APIko datuak middlewarearen bidez babesten ditu.

## Txurdigest-en urratsez urratseko gidak

Gidek konfigurazio osoa eta pantailen kodea biltzen dituzte. Lehenengoak Windows-eko tresnetatik cookie bidezko saio-hasierarainoko urratsak azaltzen ditu. Bigarrenak Vue Router, hasierako orria, zerrendarako birbideraketa, endpoint-a, taula eta saio-itxiera lantzen ditu.

- [Deskargatu bi gidak Markdown formatuan (euskaraz)](../../downloads/txurdigest-gidak-eu.zip)
- [Deskargatu bi gidak Markdown formatuan (gaztelaniaz)](../../downloads/txurdigest-guias.zip)
- [Fortify](https://laravel.com/docs/13.x/fortify) · [Sanctum SPA baterako](https://laravel.com/docs/13.x/sanctum#spa-authentication) · [CSRF babesa](https://laravel.com/docs/13.x/csrf)
