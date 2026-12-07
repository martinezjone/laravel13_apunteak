# Txurdigest · Hasierako orritik ikasleen zerrendara

[Laravel eta Vue gidaren](txurdigest-laravel-vue-gida.md) bigarren zatia. Fortify, Sanctum eta saio-cookieak dituen formularioa prest dugu. Orain hasierako orria eta saio-hasierako pantaila bereiziko ditugu. Saioa hasi ondoren, MySQLeko ikasleak erakutsi eta zerrendatik saioa ixteko aukera gehituko dugu.

## 1. Proiektua abiarazi eta Vue Router instalatu

Abiarazi MySQL MAMPen. Lehen terminalean, `txurdigest-api` karpetatik, exekutatu:

~~~powershell
php artisan serve --host=localhost --port=8000
~~~

Bigarren terminalean, joan `txurdigest-api` eta `txurdigest-web` dituen **karpeta komunera**. Jatorrizko muntaketan `txurdigestapi` du izena. Bertatik sartu frontend-era:

~~~powershell
Set-Location .\txurdigest-web
Get-Location
~~~

`Get-Location` komandoak erakutsitako bideak `txurdigest-web` karpetan amaitu behar du. Dagoeneko bertan bazaude, nahikoa da kokapena egiaztatzea. Instalatu Vue Router bertan:

~~~powershell
npm.cmd install vue-router
npm.cmd ls vue-router --depth=0
~~~

Zerrendan `vue-router` agertu behar da `txurdigest-web` azpian. Karpeta komunean instalatuz gero, npm-k `package.json`, `package-lock.json` eta `node_modules` sor ditzake bertan. Instalatu barruko `txurdigest-web` karpetan eta egiaztatu mendekotasuna kanpoko hiru elementuak kendu aurretik.

Terminal berean abiarazi Vite:

~~~powershell
npm.cmd run dev -- --host localhost --port 5173 --strictPort
~~~

Ireki `http://localhost:5173/` eta utzi bi terminalak irekita. Vite martxan bazegoen, beste terminal batean instala dezakezu mendekotasuna, betiere `txurdigest-web` karpetan. Gero berrabiarazi Vite.

Vue Router-ek URL bakoitzean **zein pantaila erakutsi** erabakitzen du. Laravel-ek, berriz, HTTP eskaera iristean **zer kode exekutatu** erabakitzen du. `http://localhost:5173/login` helbideak formularioa erakusten du eta `POST http://localhost:8000/login` eskaerak kredentzialak Fortify-ri bidaltzen dizkio.

## 2. Saio-hasiera bere ikuspegira eraman

Sortu `src/views` karpeta `txurdigest-web` barruan. Kopiatu `src/App.vue` fitxategiaren eduki osoa `src/views/LoginView.vue` fitxategira, jatorrizkoa aldatu aurretik. Kopian aldatu Axios-en importa:

~~~js
import { api } from '../api'
~~~

`../api` bideak `views` karpetatik `src` karpetara igotzen du. Mantendu formularioa, `loadUser()`, `onMounted()`, `login()` eta saioa ixteko kodea.

## 3. Hasierako orria sortu eta ibilbideak erregistratu

Sortu `src/views/HomeView.vue`:

~~~vue
<template>
  <main>
    <h1>Txurdigest</h1>
    <p>Ikastetxeko ikasleen kudeaketa.</p>
    <RouterLink to="/login">Saioa hasi</RouterLink>
  </main>
</template>
~~~

`RouterLink`-ek ikuspegia aldatzen du aplikazio osoa berriz kargatu gabe. Sortu `src/router.js`:

~~~js
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from './views/HomeView.vue'
import LoginView from './views/LoginView.vue'

export const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', component: HomeView },
    { path: '/login', component: LoginView },
  ],
})
~~~

`createWebHistory()` aukerak `/login` bezalako URLak erabiltzea ahalbidetzen du. `src/main.js` fitxategian, erregistratu routerra `.use(router)` bidez:

~~~js
import './assets/main.css'

import { createApp } from 'vue'
import App from './App.vue'
import { router } from './router'

createApp(App).use(router).mount('#app')
~~~

Mantendu estiloen importa fitxategia baduzu. Loginaren kopia eginda dagoenean, ordeztu `src/App.vue` fitxategiaren edukia:

~~~vue
<template>
  <RouterView />
</template>
~~~

`RouterView`-n bistaratuko da uneko URLari dagokion osagaia. Ireki hasierako orria, sakatu **Saioa hasi** eta begiratu URLa `/login` bihurtzen den. Sartu lehen gidako erabiltzailearekin. Izena eta saioa ixteko botoia ikusi behar dira.

## 4. Ikasleen ikuspegia sortu eta saioa hasi ondoren bertara joan

Sortu behin-behineko `src/views/StudentsView.vue`:

~~~vue
<template>
  <main>
    <h1>Ikasleak</h1>
  </main>
</template>
~~~

`src/router.js` fitxategian, gehitu importa eta ibilbidea `routes` arrayan:

~~~js
import StudentsView from './views/StudentsView.vue'
~~~

~~~js
{ path: '/students', component: StudentsView },
~~~

`LoginView.vue` fitxategiko `<script setup>` blokean, gehitu importa goian eta sortu `router` aldagaia:

~~~js
import { useRouter } from 'vue-router'

const router = useRouter()
~~~

`login()` funtzioan, `try` blokearen amaieran, utzi lerro hauek:

~~~js
password.value = ''
await loadUser()
await router.replace('/students')
~~~

Lehenik CSRF cookiea eskatzen da eta `POST /login` exekutatzen da. `loadUser()` funtzioak `GET /api/user` bidez baieztatzen du saioa. `router.replace()` metodoak saio-hasierako sarrera `/students` ibilbidearekin ordezten du nabigazio-historian.

Nahi baduzu, `onMounted()` blokeko `await loadUser()` lerroaren ondoren ere gehi dezakezu birbideraketa. Horrela, saioa lehenagotik irekita duen erabiltzailea zerrendara joango da `/login` irekitzean. Formularioa bidaltzean funtzionatzeko, birbideraketak **`login()` barruan** egon behar du.

Ireki ezkutuko leiho bat eta hasi saioa. URLak `/students` izan behar du eta **Ikasleak** izenburua agertu behar da.

## 5. Saioa eskatu /students ireki aurretik

`src/router.js` fitxategian, inportatu HTTP bezeroa:

~~~js
import { api } from './api'
~~~

Ordeztu `/students` ibilbidearen sarrera aurrekoa kode honekin:

~~~js
{
  path: '/students',
  component: StudentsView,
  beforeEnter: async () => {
    try {
      await api.get('/api/user')
    } catch (error) {
      if (error.response?.status === 401) {
        return '/login'
      }

      throw error
    }
  },
},
~~~

`beforeEnter` guarda ikuspegia erakutsi aurretik exekutatzen da. Saioa baliozkoa bada, nabigazioak aurrera egiten du. Laravel-ek `401` itzultzen badu, Vue-k `/login` irekitzen du. Beste erroreak kontsolan ikusiko dituzu, adibidez, Laravel itzalita badago.

Berriz kargatu `/students` saioa irekita. Ondoren, ireki helbide bera saiorik gabeko ezkutuko leiho batean. Bigarren kasuan, `/login` agertuko da. Ibilbide pribatu gehiago daudenean, `router.beforeEach()` guarda orokorra eta `meta.requiresAuth` erabil daitezke. APIaren datuak Laravel-en `auth:sanctum` middlewareak babesten ditu.

## 6. Eredua, taula eta probako datuak sortu

`txurdigest-api` karpetatik:

~~~powershell
php artisan make:model Student -mf
~~~

`-m` aukerak migrazioa eta `-f` aukerak faktoria sortzen ditu. `database/migrations/..._create_students_table.php` fitxategian, utzi `up()` metodoko taularen sorrera honela. Mantendu sortutako `down()` metodoa.

~~~php
Schema::create('students', function (Blueprint $table) {
    $table->id();
    $table->string('name', 100);
    $table->string('email')->unique();
    $table->date('birth_date');
    $table->string('city', 100);
    $table->timestamps();
});
~~~

`app/Models/Student.php` fitxategian, klaseak `Illuminate\Database\Eloquent\Factories\HasFactory` inportatu eta `HasFactory` trait-a erabili behar du. Horrela erabil daiteke `Student::factory()`.

`database/factories/StudentFactory.php` fitxategian, utzi `definition()` metodoa honela:

~~~php
public function definition(): array
{
    return [
        'name' => fake()->name(),
        'email' => fake()->unique()->safeEmail(),
        'birth_date' => fake()->dateTimeBetween('-30 years', '-18 years')->format('Y-m-d'),
        'city' => fake()->randomElement(['Bilbo', 'Basauri', 'Barakaldo', 'Getxo', 'Galdakao']),
    ];
}
~~~

Aplikatu migrazioa eta ireki Tinker:

~~~powershell
php artisan migrate
php artisan tinker
~~~

Tinker barruan, exekutatu:

~~~php
\App\Models\Student::factory()->count(5)->create();
\App\Models\Student::count();
~~~

Taula hutsik bazegoen, bigarren instrukzioak **5** eman behar du. Lehenengoak beste bost ikasle sortzen ditu exekutatzen den bakoitzean. Idatzi `exit` irteteko.

## 7. GET /api/students endpoint-a sortu

Backend-etik:

~~~powershell
php artisan make:controller Api/StudentController
~~~

`app/Http/Controllers/Api/StudentController.php` fitxategian:

~~~php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Student;
use Illuminate\Http\JsonResponse;

class StudentController extends Controller
{
    public function index(): JsonResponse
    {
        $students = Student::query()
            ->orderBy('name')
            ->orderBy('id')
            ->get(['id', 'name', 'email', 'city']);

        return response()->json($students);
    }
}
~~~

`Api` karpeta JSONa itzultzen duten kontrolatzaileak antolatzeko konbentzioa da. Karpeta horrek klasearen namespace-a zehazten du. Laravel-ek `routes/api.php` erregistratzean gehitzen du URLaren `/api` aurrizkia.

`get()` argumenturik gabe erabiliz gero, Eloquent-ek zutabe guztiak irakurri eta ereduaren atributu ikusgarriak serializatzen ditu. Hemen taulak behar dituen zutabeak aukeratu ditugu. `id` eremuak errenkada identifikatzen du, pantailan erakutsi gabe. API Resource bat erabil daiteke JSON erantzunaren egitura zehazteko.

`routes/api.php` fitxategian, gehitu importa beste importen ondoan:

~~~php
use App\Http\Controllers\Api\StudentController;
~~~

`/user` ibilbidearen azpian gehitu:

~~~php
Route::get('/students', [StudentController::class, 'index'])
    ->middleware('auth:sanctum');
~~~

Egiaztatu `GET|HEAD api/students` erregistratuta dagoela:

~~~powershell
php artisan route:list --path=api/students
~~~

Laravel martxan dela, probatu saiorik gabe PowerShell-etik:

~~~powershell
curl.exe -i -H "Accept: application/json" http://localhost:8000/api/students
~~~

`401 Unauthorized` eman behar du. Ondoren, hasi saioa Vue-n eta exekutatu hau nabigatzailearen kontsolan, `http://localhost:5173/students` irekita:

~~~js
const { api } = await import('/src/api.js')
const { data } = await api.get('/api/students')
console.table(data)
~~~

Axios bezeroak nabigatzailearen saio-cookiea erabiltzen du. Bost ikasleak kontsolan agertzen badira, endpoint-a taularako prest dago.

## 8. Ikasleak Vue-n erakutsi

`src/views/StudentsView.vue` fitxategian, ordeztu behin-behineko ikuspegia osagai honekin. Mantendu `<script setup>` bloke bakarra eta `<template>` bloke bakarra:

~~~vue
<script setup>
import { onMounted, ref } from 'vue'
import { api } from '../api'

const students = ref([])
const loading = ref(true)
const error = ref('')

async function loadStudents() {
  try {
    const { data } = await api.get('/api/students')
    students.value = data
  } catch (requestError) {
    error.value = requestError.response?.status === 401
      ? 'Saioa iraungi da. Hasi berriz saioa.'
      : 'Ezin izan da ikasleen zerrenda kargatu.'
  } finally {
    loading.value = false
  }
}

onMounted(loadStudents)
</script>

<template>
  <main>
    <h1>Ikasleak</h1>

    <p v-if="loading">Ikasleak kargatzen…</p>
    <p v-else-if="error" role="alert">{{ error }}</p>
    <p v-else-if="students.length === 0">Ez dago ikaslerik oraindik.</p>

    <table v-else>
      <thead>
        <tr>
          <th scope="col">Izena</th>
          <th scope="col">Helbide elektronikoa</th>
          <th scope="col">Hiria</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="student in students" :key="student.id">
          <td>{{ student.name }}</td>
          <td>{{ student.email }}</td>
          <td>{{ student.city }}</td>
        </tr>
      </tbody>
    </table>
  </main>
</template>
~~~

`onMounted(loadStudents)`-ek eskaera egiten du pantaila irekitzean. `students.value` aldatzean Vue-k ikuspegia eguneratzen du. `v-for`-ek ikasle bakoitzeko errenkada bat sortzen du eta `:key="student.id"` atributuak errenkada identifikatzen du. Baldintzek kargatze-mezua, errorea, zerrenda hutsa edo taula erakusten dute. Saioa irekita, `/students` ibilbidean izenaren arabera ordenatutako bost errenkada ikusiko dituzu.

## 9. Saioa ixteko botoia gehitu

`StudentsView.vue` fitxategian, gehitu `useRouter` beste importen ondoan. Erabili lehendik dauden `ref` eta `api` importak:

~~~js
import { useRouter } from 'vue-router'
~~~

`<script setup>` blokean, gehitu egoera eta funtzioa:

~~~js
const router = useRouter()
const loggingOut = ref(false)
const logoutError = ref('')

async function logout() {
  loggingOut.value = true
  logoutError.value = ''

  try {
    await api.post('/logout')
    await router.replace('/')
  } catch {
    logoutError.value = 'Ezin izan da saioa itxi. Saiatu berriz.'
  } finally {
    loggingOut.value = false
  }
}
~~~

`<template>` blokean, gehitu hurrengo kodea izenburuaren azpian, `v-if="loading"` baldintza baino lehen:

~~~vue
<button type="button" :disabled="loggingOut" @click="logout">
  {{ loggingOut ? 'Saioa ixten…' : 'Saioa itxi' }}
</button>

<p v-if="logoutError" role="alert">{{ logoutError }}</p>
~~~

`POST /logout` eskaerak Fortify-ri Laravel-eko saioa ixteko eskatzen dio. Eskaera ondo amaitzean Vue hasierako orrira itzultzen da. Bitartean botoia desgaituta dago, eskaera birritan ez bidaltzeko.

## 10. Ibilbide osoa egiaztatu

| Ekintza | Espero den emaitza |
|---|---|
| Ireki `/` eta sakatu **Saioa hasi** | `/login` irekitzen da. |
| Sartu probako erabiltzailearekin | Vue-k saioa egiaztatu eta `/students` irekitzen du. |
| Ireki edo berriz kargatu `/students` saioa irekita | Bost ikasleak agertzen dira eta `GET /api/students` eskaerak `200` ematen du. |
| Sakatu **Saioa itxi** | `POST /logout` ondo amaitu eta Vue `/` helbidera doa. |
| Idatzi berriz `/students` | Guardak `/api/user` kontsultatzen du eta `401` jasotzean `/login` irekitzen du. |
| Eskatu `/api/students` PowerShell-etik cookierik gabe | Laravel-ek `401` itzultzen du. |
