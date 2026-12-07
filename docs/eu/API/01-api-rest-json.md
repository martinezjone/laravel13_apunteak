# 1. API REST eta JSON

## Zer da API bat?

**API** batek aplikazioen arteko komunikazioa ahalbidetzen du. Gure kasuan, Laravel-ek datuak eskaintzen ditu eta Vue-k erabiltzaileari erakusten dizkio.

![Vue-ren eskaera Laravel-en barrena eta JSON erantzuna nabigatzailera](../../images/api-txurdigest-fluxua.png)

Vue-k `GET /api/students` eskaera bidaltzen du saio-cookiearekin. CORS konfigurazioak Vue-ren jatorria baimentzen du eta Sanctum-ek saioa egiaztatzen du. Laravel-ek MySQL kontsultatu, JSON erantzuna bidali eta Vue-k ikasleen taula osatzen du. Aurretik, Vue-k CSRF cookiea eskatzen du eta Fortify-k saioa irekitzen du.

## JSON formatua

JSON testu-formatu bat da. Objektuak `{}` artean eta zerrendak `[]` artean adierazten dira.

```json
{
  "id": 1,
  "izena": "Dantza tailerra",
  "plazak": 20,
  "aktiboa": true
}
```

!!! warning "Kontuan izan"
    JSONen gakoak eta testuak komatxo bikoitzen artean idazten dira. `true`, `false`, `null` eta zenbakiak ez dira komatxo artean jartzen.

## HTTP metodoak

| Metodoa | Helburua | Adibidea |
|---|---|---|
| GET | Baliabideak irakurri | `GET /api/jarduerak` |
| POST | Baliabide berria sortu | `POST /api/jarduerak` |
| GET | Baliabide bat irakurri | `GET /api/jarduerak/1` |
| PUT/PATCH | Baliabidea eguneratu | `PUT /api/jarduerak/1` |
| DELETE | Baliabidea ezabatu | `DELETE /api/jarduerak/1` |

## Ohiko egoera-kodeak

| Kodea | Esanahia |
|---|---|
| 200 | Eskaera ondo burutu da |
| 201 | Baliabidea sortu da |
| 204 | Erantzunak ez du edukirik |
| 401 | Erabiltzailea ez dago autentifikatuta |
| 403 | Erabiltzaileak ez du baimenik |
| 404 | Baliabidea ez da aurkitu |
| 422 | Balidazioak huts egin du |
| 500 | Zerbitzariaren errorea |

Adibidez, `GET /api/students` eskaerak `200 OK` eta ikasleen JSON zerrenda itzul ditzake. Saioa behar duen ibilbide batean, saiorik gabeko eskaerak `401 Unauthorized` jasotzen du.
