# 1. API REST y JSON

## ¿Qué es una API?

Una **API** permite la comunicación entre aplicaciones. En nuestro caso, Laravel ofrece los datos y Vue se los muestra al usuario.

![Recorrido de la petición de Vue por Laravel y de la respuesta JSON al navegador](../../images/api-txurdigest-flujo-es.png)

Vue envía `GET /api/students` con la cookie de sesión. La configuración de CORS permite el origen de Vue y Sanctum comprueba la sesión. Laravel consulta MySQL y devuelve JSON para que Vue construya la tabla. Antes de este recorrido, Vue pide la cookie CSRF y Fortify inicia la sesión.

## Formato JSON

JSON es un formato de texto. Los objetos se representan entre `{}` y las listas entre `[]`.

```json
{
  "id": 1,
  "izena": "Dantza tailerra",
  "plazak": 20,
  "aktiboa": true
}
```

!!! warning "Ten en cuenta"
    En JSON, las claves y los textos se escriben entre comillas dobles. `true`, `false`, `null` y los números no se escriben entre comillas.

## Métodos HTTP

| Método | Objetivo | Ejemplo |
|---|---|---|
| GET | Leer recursos | `GET /api/jarduerak` |
| POST | Crear un recurso nuevo | `POST /api/jarduerak` |
| GET | Leer un recurso | `GET /api/jarduerak/1` |
| PUT/PATCH | Actualizar el recurso | `PUT /api/jarduerak/1` |
| DELETE | Eliminar el recurso | `DELETE /api/jarduerak/1` |

## Códigos de estado habituales

| Código | Significado |
|---|---|
| 200 | La solicitud se ha completado correctamente |
| 201 | Se ha creado el recurso |
| 204 | La respuesta no tiene contenido |
| 401 | El usuario no está autenticado |
| 403 | El usuario no tiene permiso |
| 404 | No se ha encontrado el recurso |
| 422 | La validación ha fallado |
| 500 | Error del servidor |

Por ejemplo, `GET /api/students` puede devolver `200 OK` y una lista JSON de alumnos. Si la ruta requiere sesión, una petición sin sesión recibe `401 Unauthorized`.
