Aquí te dejo un manual de uso para la API junto con ejemplos de CURL para cada uno de los endpoints y un ejemplo de cómo se almacenaría un usuario en la API:

## Manual de Uso de la API

La API proporciona endpoints para manejar usuarios. Puedes realizar las siguientes operaciones:

### Obtener todos los usuarios

```bash
curl -X GET http://172.17.1.1:5000/api/usuarios
```

### Obtener un usuario por su ID

```bash
curl -X GET http://172.17.1.1:5000/api/usuarios/1
```

### Crear un nuevo usuario

```bash
curl -X POST -H "Content-Type: application/json" -d '{
    "id": 1,
    "FirstName": "Leanne",
    "LastName": "Graham",
    "username": "Bret",
    "email": "Sincere@april.biz",
    "address": {
        "street": "Kulas Light",
        "suite": "Apt. 556",
        "city": "Gwenborough",
        "zipcode": "92998-3874",
        "geo": {
            "lat": "-37.3159",
            "lng": "81.1496"
        }
    },
    "phone": ["1-770-736-8031 x56442", "1-770-736-8032"],
    "website": ["hildegard.org", "example.com"],
    "company": {
        "name": "Romaguera-Crona",
        "catchPhrase": "Multi-layered client-server neural-net",
        "bs": "harness real-time e-markets"
    }
}' http://172.17.1.1:5000/api/usuarios
```

### Actualizar un usuario existente por su ID

```bash
curl -X PUT -H "Content-Type: application/json" -d '{
    "id": 1,
    "FirstName": "Leanne Updated",
    "LastName": "Graham Updated",
    "username": "Bret Updated",
    "email": "Updated@april.biz",
    "address": {
        "street": "Kulas Light Updated",
        "suite": "Apt. 556 Updated",
        "city": "Gwenborough Updated",
        "zipcode": "92998-3874 Updated",
        "geo": {
            "lat": "-37.3159",
            "lng": "81.1496"
        }
    },
    "phone": ["1-770-736-8031 x56442 Updated", "1-770-736-8032 Updated"],
    "website": ["hildegard.org Updated", "example.com Updated"],
    "company": {
        "name": "Romaguera-Crona Updated",
        "catchPhrase": "Multi-layered client-server neural-net Updated",
        "bs": "harness real-time e-markets Updated"
    }
}' http://172.17.1.1:5000/api/usuarios/1
```

### Eliminar un usuario existente por su ID

```bash
curl -X DELETE http://172.17.1.1:5000/api/usuarios/1
```

### Ejemplo de Usuario

```json
{
    "id": 1,
    "FirstName": "Leanne",
    "LastName": "Graham",
    "username": "Bret",
    "email": "Sincere@april.biz",
    "address": {
        "street": "Kulas Light",
        "suite": "Apt. 556",
        "city": "Gwenborough",
        "zipcode": "92998-3874",
        "geo": {
            "lat": "-37.3159",
            "lng": "81.1496"
        }
    },
    "phone": ["1-770-736-8031 x56442", "1-770-736-8032"],
    "website": ["hildegard.org", "example.com"],
    "company": {
        "name": "Romaguera-Crona",
        "catchPhrase": "Multi-layered client-server neural-net",
        "bs": "harness real-time e-markets"
    }
}
```

Este es un ejemplo de cómo se almacena un usuario en la API. Puedes enviar una solicitud POST con estos datos para agregar un nuevo usuario a la base de datos.