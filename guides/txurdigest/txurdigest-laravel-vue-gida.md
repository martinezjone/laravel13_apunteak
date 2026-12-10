# Txurdigest hutsetik Laravel 13rekin eta Vue-rekin

Windows, PowerShell eta MAMPeko MySQL erabiliko ditugu. Amaieran, Vue-tik saioa hasi, autentifikatutako erabiltzailea kontsultatu, orria berriz kargatzean saioa mantendu eta nabigatzailetik saioa itxi ahal izango duzu.

~~~text
txurdigest/
├── txurdigest-api/   Laravel, APIa http://localhost:8000
└── txurdigest-web/   Vue, interfazea http://localhost:5173
~~~

Bi proiektuak karpeta berean daude. Jatorrizko muntaketan, karpeta horren izena `txurdigestapi` da. Barruko bi karpeten izenak erabiliko ditugu komandoetan. Laravel-ekin hasiko gara Vue pantaila idazten dugunerako APIa erabilgarri izateko. MAMPek MySQL eskaintzen du eta Artisan-ek Laravel zerbitzatzen du bere atakan.

## 1. Tresnak egiaztatu

Ireki PowerShell eta exekutatu:

~~~powershell
php -v
php --ini
php -m
composer --version
git --version
node -v
npm.cmd -v
~~~

| Tresna | Zer egiaztatu |
|---|---|
| PHP | Laravel 13k PHP 8.3 edo berriagoa behar du. PHP bat baino gehiago baduzu, `Get-Command php` komandoak PowerShell-ek zein erabiltzen duen erakusten du. |
| PHP hedapenak | `pdo_mysql` behar duzu MySQLerako eta `curl` Laravel instalatzailerako. |
| Composer | Falta bada, instalatu Windows-erako bertsioa eta aukeratu kontsolan erabiliko duzun PHPa. |
| Git | Biltegia hasieratu nahi baduzu, instalatu Git. |
| Node.js eta npm | Gida honetan Node 26 erabiltzen dugu. `npm.cmd` komandoak npm exekutatzen du PowerShell-en. |

[Laravel-en eskakizunak](https://laravel.com/docs/13.x/deployment#server-requirements) · [Composer Windows-en](https://getcomposer.org/doc/00-intro.md#installation-windows) · [Git Windows-en](https://git-scm.com/install/windows)

### cURL falta bada

`laravel new` komandoak `Call to undefined function ... curl_init()` ematen badu, exekutatu `php --ini` eta ireki **Loaded Configuration File** atalean agertzen den fitxategia. MAMPen muntaketa honetan `C:\MAMP\bin\php\php8.3.1\php.ini` zen. Bilatu `;extension=curl`, kendu hasierako puntu eta koma eta gorde.

~~~powershell
php --ri curl
~~~

`cURL support => enabled` agertzen denean, exekutatu berriz `laravel new`. Composer-en abisuak ikusteko, erabili `composer global audit`.

### Node falta bada edo zaharregia bada

`npm create vue@latest` komandoak Vue proiektuak sortzeko `create-vue` laguntzailea abiarazten du. Instalatu Node bereizita. `EBADENGINE` abisuak adierazten du Node bertsioa paketearen eskakizunetatik kanpo dagoela. Muntaketa honetan, Node 22.17.1 laguntzaileak eskatzen zuen gutxieneko bertsiotik behera zegoen.

[Windows-erako instalatzaile ofiziala](https://nodejs.org/en/download) erabil dezakezu. Instalatu ondoren, ireki PowerShell berriro eta egiaztatu `node -v` eta `npm.cmd -v`. PowerShell-etik Node bertsioak kudeatzeko, instalatu **fnm**:

~~~powershell
winget install --id Schniz.fnm --exact
~~~

Itxi eta ireki PowerShell berriro, `PATH` berria karga dezan. VS Code-ren terminal integratua erabiltzen baduzu, berrabiarazi VS Code. Ondoren:

~~~powershell
fnm --version
fnm env --shell powershell | Out-String | Invoke-Expression
fnm install 26
fnm default 26
fnm use default
node -v
npm.cmd -v
~~~

### Node automatikoki aktibatu PowerShell irekitzean

Sortu PowerShell profila falta bada, eta ireki editatzeko:

~~~powershell
if (-not (Test-Path -LiteralPath $PROFILE.CurrentUserAllHosts)) {
    New-Item -ItemType File -Path $PROFILE.CurrentUserAllHosts -Force | Out-Null
}
notepad $PROFILE.CurrentUserAllHosts
~~~

Gehitu lerro hauek behin bakarrik fitxategiaren amaieran:

~~~powershell
fnm env --shell powershell | Out-String | Invoke-Expression
fnm use default
~~~

Gorde, ireki beste leiho bat eta egiaztatu `node -v` komandoak `v26.x.x` erakusten duela. Aurreko bertsioa agertzen bada, begiratu `fnm --version`, `fnm default` eta `Get-Command node`.

[Vue-ren hasierako gida](https://vuejs.org/guide/quick-start.html) · [fnm PowerShell-en](https://github.com/Schniz/fnm#powershell)

## 2. Laravel APIa sortu

Proiektuak gordetzen dituzun karpetatik, sortu `txurdigest` karpeta komuna eta sartu bertan. Lehendik baduzu, sartu zuzenean.

~~~powershell
New-Item -ItemType Directory -Path txurdigest
Set-Location txurdigest
composer global require laravel/installer
laravel --version
~~~

Instalatu ondoren `laravel` komandoa ez badabil, exekutatu `composer global config bin-dir --absolute`, gehitu itzulitako karpeta Windows-eko erabiltzailearen `Path` aldagaian eta ireki terminal berria. Instalatzailea lehendik baduzu, `laravel --version` komandoarekin has zaitezke.

~~~powershell
laravel new txurdigest-api
~~~

### Starter kit aukerak

| Aukera | Zer prestatzen du |
|---|---|
| **None** | Laravel oinarria. Hau aukeratuko dugu Vue aparte sortzeko. |
| **React** | Laravel barruko React interfazea, Inertia erabilita. |
| **Svelte** | Laravel barruko Svelte interfazea, Inertia erabilita. |
| **Vue** | Laravel barruko Vue interfazea, Inertia eta Laravel-en ibilbideak erabilita. |
| **Livewire** | Livewire osagaiak, PHP eta Blade dituen interfazea. |

Kit bat aukeratuz gero, instalatzaileak autentifikazio-hornitzailea galde dezake. Laravel-en autentifikazioa, WorkOS edo autentifikazioaren hasierako kodea sortu gabe jarraitzea aukera daitezke. **None** aukeratuta, Fortify gero instalatuko dugu.

| Instalatzailearen galdera | Txurdigest-erako aukera |
|---|---|
| Testen frameworka | **Pest**. PHPUnit-en gainean dabil eta testak funtzioen bidez idazten dira. PHPUnit-ek klaseak eta metodoak erabiltzen ditu normalean. |
| Laravel Boost | **No**. Programazio-laguntzaileentzako aukera da. `[yes]` agertzen bada, idatzi `no` Enter sakatu aurretik. |
| Datu-basea | **MySQL**, MAMP erabiliko dugulako. |
| Migrazioak orain | **No**, galdetzen badu. Lehenik datu-basea konfiguratuko dugu. |
| Git hasieratu | Aukerakoa. Biltegia nahi baduzu, erabili `laravel new txurdigest-api --git` hasieratik. |
| npm instalatu eta konpilatu | **No**. Interfazearen mendekotasunak Vue proiektuan instalatuko ditugu. |

Sartu backend-ean eta egiaztatu Laravel-en bertsioa **13.x** dela:

~~~powershell
Set-Location txurdigest-api
php artisan --version
~~~

[Laravel instalatu](https://laravel.com/docs/13.x/installation) · [Starter kit-ak](https://laravel.com/docs/13.x/starter-kits)

## 3. Datu-basea sortu eta .env prestatu

Abiarazi MySQL MAMPen eta sortu `txurdigest_api` datu-base hutsa phpMyAdmin-en edo zure ohiko MySQL bezeroan. Ireki `txurdigest-api/.env`. Mantendu `APP_KEY`. Hutsik badago, exekutatu `php artisan key:generate`.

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

Egokitu MySQLen ataka, erabiltzailea eta pasahitza zure MAMPera. Aldagai bakoitzak sarrera aktibo bakarra behar du. Erabili `localhost` nabigatzaileko bi URLetan. `DB_HOST`, berriz, PHPren eta MySQLen arteko konexioarena da eta `127.0.0.1` izan daiteke.

Gehitu `SANCTUM_STATEFUL_DOMAINS=localhost:5173`, hasierako fitxategian agertzen ez bada ere. Horrela, Sanctum-ek Vue-ren jatorritik datozen eskaeretan Laravel-en saioa erabil dezake. Balioak hosta eta ataka ditu, `http://` gabe.

## 4. Sanctum eta Fortify instalatu

Fortify-k saioa hasteko eta ixteko endpoint-ak ematen ditu. Sanctum-ek erabiltzailea identifikatzen du APIko ibilbide babestuetan. Gure SPAk nabigatzailearen saio-cookiea erabiltzen du. `Bearer` eskema token bidezko autentifikazioan erabiltzen da. Breeze-k autentifikaziorako hasierako kodea sor dezake. Gida honetan Fortify-k betetzen du eginkizun hori.

`txurdigest-api` karpetatik:

~~~powershell
php artisan install:api
composer require laravel/fortify
php artisan fortify:install
~~~

`install:api` komandoak migratu nahi duzun galdetzen badu, erantzun **No**. 6. urratsean egingo ditugu migrazio guztiak.

`bootstrap/app.php` fitxategian, gehitu `statefulApi()` lehendik dagoen `withMiddleware` blokean:

~~~php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->statefulApi();
})
~~~

`withRouting` atalean `api: __DIR__.'/../routes/api.php'` egon behar da. Begiratu `bootstrap/providers.php` fitxategian `App\Providers\FortifyServiceProvider::class` erregistratuta dagoela eta, falta bada, gehitu. `config/fortify.php` fitxategiko arrayan, egokitu balio hauek:

~~~php
'guard' => 'web',
'views' => false,
'features' => [],
~~~

Vue-k formularioa erakutsiko du eta Fortify-k saioa hasi eta itxiko du. Lehen erabiltzailea Tinker bidez sortuko dugu.

[Sanctum SPA baterako](https://laravel.com/docs/13.x/sanctum#spa-authentication) · [Fortify](https://laravel.com/docs/13.x/fortify)

## 5. Vue-ren eskaerak baimendu CORS bidez

Bi zerbitzariek `localhost` erabiltzen dute, baina ataka bakoitzak jatorri desberdina sortzen du. Baimendu `http://localhost:5173` jatorriko eskaerak cookieekin. Backend-etik, argitaratu konfigurazioa:

~~~powershell
php artisan config:publish cors
~~~

Komandoak `config/cors.php` fitxategia sortzen du balio lehenetsiekin. **Ireki `txurdigest-api/config/cors.php`, ordeztu eduki osoa hurrengo blokearekin eta gorde.**

`return` bloke aktiboan, `allowed_origins` aukerak `http://localhost:5173` izan behar du eta `supports_credentials` aukerak `true` balioa. `//` ikurrekin hasten diren lerroak iruzkinak dira. Jatorriaren balioa `['*']` bada, nabigatzaileak kredentzialak daramatzaten Axios eskaerak blokeatzen ditu.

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

Sartu `login` eta `logout` bideak, Fortify-k API aurrizkitik kanpo erregistratzen dituelako.

## 6. Migratu, ibilbideak begiratu eta erabiltzailea sortu

~~~powershell
php artisan config:clear
php artisan migrate
php artisan route:list
~~~

Bilatu `GET /sanctum/csrf-cookie`, `POST /login`, `POST /logout` eta `GET /api/user`. Azkena falta bada, gehitu hurrengo kodea `routes/api.php` fitxategian, lehendik dauden importak bikoiztu gabe. Laravel-ek `/api` aurrizkia automatikoki eransten du.

~~~php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;

Route::get('/user', function (Request $request) {
    return $request->user();
})->middleware('auth:sanctum');
~~~

Exekutatu `php artisan tinker` eta sortu tokiko probarako erabiltzailea. Erabili kredentzial hauek garapenean soilik:

~~~php
\App\Models\User::create([
    'name' => 'Probako erabiltzailea',
    'email' => 'prueba@example.test',
    'password' => \Illuminate\Support\Facades\Hash::make('TxurdiLocal2026!'),
]);
~~~

Idatzi `exit` eta abiarazi Laravel. Utzi terminala irekita:

~~~powershell
php artisan serve --host=localhost --port=8000
~~~

Beste terminal batetik, egin eskaera hau:

~~~powershell
curl.exe -i -H "Accept: application/json" http://localhost:8000/api/user
~~~

Espero den emaitza **401 Unauthorized** da, eskaerak saiorik ez duelako. Helbidea `localhost` da, amaieran `s` gabe.

## 7. Vue proiektua sortu

Beste terminal batean, joan `txurdigest-api` daukan karpeta komunera. Backend-ean bazaude, erabili `Set-Location ..`.

~~~powershell
node -v
npm.cmd create vue@latest
~~~

`create-vue` deskargatzeko baimena eskatzen badu, erantzun `y`. Proiektuaren izena **txurdigest-web** da. Erabili JavaScript eta utzi TypeScript, Router, Pinia eta test aukerak desaktibatuta. Adibide-edukia kentzeko aukera agertzen bada, marka dezakezu.

~~~powershell
Set-Location txurdigest-web
npm.cmd install
npm.cmd install axios
~~~

## 8. Axios eta Vue-ren lehen pantaila prestatu

Sortu `txurdigest-web/.env.local`:

~~~dotenv
VITE_API_URL=http://localhost:8000
~~~

Sortu `txurdigest-web/src/api.js`:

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

`withCredentials` aukerak cookieak gaitzen ditu jatorri desberdinen arteko eskaeretan. `withXSRFToken` aukerak CSRF goiburua bidaltzen du. Oinarrizko URLak backend-aren erroa adierazten du, `/login` eta `/api/user` bideak erabiliko ditugulako.

Utzi `src/main.js` honela:

~~~js
import { createApp } from 'vue'
import App from './App.vue'

createApp(App).mount('#app')
~~~

Ordeztu `src/App.vue` fitxategiaren edukia osagai honekin:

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
      error.value = 'Ezin izan da saioa kontsultatu.'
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
    error.value = requestError.response?.data?.message ?? 'Ezin izan da saioa hasi.'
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
    error.value = requestError.response?.data?.message ?? 'Ezin izan da saioa itxi.'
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
      <p>Saioa hasita: {{ user.name }} ({{ user.email }}).</p>
      <button type="button" :disabled="busy" @click="logout">
        Saioa itxi
      </button>
    </section>

    <form v-else @submit.prevent="login">
      <p>
        <label for="email">Helbide elektronikoa</label>
        <input id="email" v-model="email" type="email" autocomplete="username" required>
      </p>
      <p>
        <label for="password">Pasahitza</label>
        <input
          id="password"
          v-model="password"
          type="password"
          autocomplete="current-password"
          required
        >
      </p>
      <button type="submit" :disabled="busy">Saioa hasi</button>
    </form>
  </main>
</template>
~~~

`ref()`-ek balio erreaktiboa sortzen du. `v-model`-ek formularioaren eremua aldagaiari lotzen dio. `@submit.prevent`-ek saio-hasiera exekutatzen du orria berriz kargatu gabe. `onMounted()`-ek saioa kontsultatzen du pantaila irekitzean. Formularioa bidaltzean, Vue-k CSRF cookiea eskatzen du, kredentzialak bidaltzen ditu eta saioa baieztatzeko erabiltzailea kontsultatzen du.

## 9. Vue abiarazi eta saioa egiaztatu

MySQL eta Laravel martxan daudela, `txurdigest-web` karpetatik exekutatu:

~~~powershell
npm.cmd run dev -- --host localhost --port 5173 --strictPort
~~~

Ireki **http://localhost:5173/** eta begiratu nabigatzailearen **Sarea** fitxan.

| Ekintza | Espero den emaitza |
|---|---|
| Vue saiorik gabe ireki | `GET /api/user` eskaerak `401` ematen du eta formularioa agertzen da. |
| `prueba@example.test` eta `TxurdiLocal2026!` erabilita sartu | CSRF eskaerak `204` ematen du. Loginak eta `GET /api/user` eskaerak `200` ematen dute. Erabiltzailearen izena agertzen da. |
| Orria berriz kargatu | `GET /api/user` eskaerak `200` ematen jarraitzen du eta izena ikus daiteke. |
| Saioa itxi eta orria berriz kargatu | Formularioa agertzen da eta `GET /api/user` eskaerak `401` ematen du. |

## 10. Proiektua beste egun batean ireki

VS Code-n ireki karpeta komuna eta sortu bi terminal **+** botoiarekin. Proiektu bakoitza leiho batean nahi baduzu, karpeta komunetik erabili `code -n .\txurdigest-web`.

1. Abiarazi MySQL MAMPen.
2. Lehen terminalean, sartu `txurdigest-api` karpetan eta exekutatu `php artisan serve --host=localhost --port=8000`.
3. Bigarren terminalean, sartu `txurdigest-web` karpetan eta exekutatu `npm.cmd run dev -- --host localhost --port 5173 --strictPort`.
4. Ireki `http://localhost:5173/` eta utzi bi terminalak irekita. Vite martxan dagoela `.env.local` aldatzen baduzu, gelditu `Ctrl+C` bidez eta abiarazi berriz.

## Ohiko arazoak

| Sintoma | Zer begiratu |
|---|---|
| `fnm` ez da ezagutzen | Berrireki PowerShell edo berrabiarazi VS Code, `PATH` berria kargatzeko. |
| `EBADENGINE` create-vue abiaraztean | Alderatu `node -v`-k erakutsitako bertsioa abisuaren eskakizunekin. |
| `curl_init()` falta da | Gaitu `extension=curl` `php --ini`-k adierazitako fitxategian. |
| Migrazio-errorea | Begiratu MySQL martxan dagoela, datu-basea existitzen dela eta ataka eta kredentzialak zuzenak direla. |
| npm-ren `ENOENT` eta `package.json` karpeta komunean bilatzen du | Sartu `txurdigest-web` karpetan. Erabili `Get-Location` eta `Test-Path package.json`. |
| `419` saioa hastean | Egin lehenik `/sanctum/csrf-cookie` eskaera eta begiratu nabigatzaileak `X-XSRF-TOKEN` bidaltzen duela. Erabili `localhost` bi URLetan. |
| CORS errorea | Egiaztatu `http://localhost:5173` jatorria, lau ibilbideak eta `supports_credentials`. |
| Loginak `200` eman arren, `/api/user`-ek `401` ematen du | Egiaztatu `SANCTUM_STATEFUL_DOMAINS=localhost:5173` eta `statefulApi()`. Exekutatu `php artisan config:clear` eta saiatu berriz. |
| `422` saioa hastean | Irakurri JSON erantzuna eta egiaztatu helbide elektronikoa eta pasahitza. |
