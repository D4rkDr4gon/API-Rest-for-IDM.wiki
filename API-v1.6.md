# Manual de Uso de la API

## Descripción
Este manual proporciona instrucciones para interactuar con la API RESTful desarrollada con Flask. La API permite realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) en una lista de datos.

## Base URL
La URL base para acceder a la API es: `http://localhost:5000/api/datos`

## Métodos HTTP Soportados
- GET: Para obtener datos.
- POST: Para crear nuevos datos.
- PUT: Para actualizar datos existentes.
- DELETE: Para eliminar datos.

## Formato de Datos
La API acepta y devuelve datos en formato JSON.

### Estructura de Datos
```json
{
    "id": "string",
    "contenido": "string"
}
```

## Endpoints

### Obtener Todos los Datos
```
GET /api/datos
```
#### Ejemplo cURL:
```bash
curl -X GET http://localhost:5000/api/datos
```

### Obtener un Dato por su ID
```
GET /api/datos/{id}
```
#### Ejemplo cURL:
```bash
curl -X GET http://localhost:5000/api/datos/1
```

### Crear un Nuevo Dato
```
POST /api/datos
```
#### Parámetros:
- `contenido` (string): Contenido del dato.
#### Ejemplo cURL:
```bash
curl -X POST -H "Content-Type: application/json" -d '{"contenido": "Nuevo dato"}' http://localhost:5000/api/datos
```

### Actualizar un Dato Existente
```
PUT /api/datos/{id}
```
#### Parámetros:
- `contenido` (string): Nuevo contenido del dato.
#### Ejemplo cURL:
```bash
curl -X PUT -H "Content-Type: application/json" -d '{"contenido": "Contenido actualizado"}' http://localhost:5000/api/datos/1
```

### Eliminar un Dato Existente
```
DELETE /api/datos/{id}
```
#### Ejemplo cURL:
```bash
curl -X DELETE http://localhost:5000/api/datos/1
```

## Pruebas en Postman
Puedes utilizar Postman para realizar pruebas más avanzadas de la API. A continuación, se muestra cómo configurar las solicitudes en Postman:

1. Abre Postman.
2. Selecciona el método HTTP deseado (GET, POST, PUT, DELETE).
3. Ingresa la URL correspondiente al endpoint deseado.
4. Configura los encabezados si es necesario (por ejemplo, para el tipo de contenido).
5. Si es una solicitud POST o PUT, ingresa los datos en formato JSON en el cuerpo de la solicitud.
6. Haz clic en el botón "Enviar" para realizar la solicitud.
