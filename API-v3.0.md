>
---

# Manual de Uso de la API de Usuarios

Esta API permite gestionar información de usuarios, como nombres, direcciones de correo electrónico, direcciones físicas, números de teléfono, sitios web y detalles de la empresa.

## Obtener todos los usuarios

### Método: GET
- **URL**: `/api/usuarios`
- **Descripción**: Devuelve todos los usuarios almacenados.
- **Ejemplo de uso con CURL**:
  ```bash
  curl -X GET http://172.17.1.1:5000/api/usuarios
  ```

## Obtener un usuario por su nombre de usuario

### Método: GET
- **URL**: `/api/usuarios/<username>`
- **Descripción**: Devuelve un usuario específico buscado por su nombre de usuario.
- **Ejemplo de uso con CURL**:
  ```bash
  curl -X GET http://172.17.1.1:5000/api/usuarios/Bret
  ```

## Crear un nuevo usuario

### Método: POST
- **URL**: `/api/usuarios`
- **Descripción**: Crea un nuevo usuario con la información proporcionada en el cuerpo de la solicitud.
- **Ejemplo de uso con CURL**:
  ```bash
  curl -X POST -H "Content-Type: application/json" -d '{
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
      "phone": "1-770-736-8031 x56442",
      "website": "hildegard.org",
      "company": {
          "name": "Romaguera-Crona",
          "catchPhrase": "Multi-layered client-server neural-net",
          "bs": "harness real-time e-markets"
      }
  }' http://172.17.1.1:5000/api/usuarios
  ```

## Actualizar un usuario existente

### Método: PUT
- **URL**: `/api/usuarios/<username>`
- **Descripción**: Actualiza la información de un usuario existente identificado por su nombre de usuario.
- **Ejemplo de uso con CURL**:
  ```bash
  curl -X PUT -H "Content-Type: application/json" -d '{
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
      "phone": "1-770-736-8031 x56442",
      "website": "hildegard.org",
      "company": {
          "name": "Romaguera-Crona",
          "catchPhrase": "Multi-layered client-server neural-net",
          "bs": "harness real-time e-markets"
      }
  }' http://172.17.1.1:5000/api/usuarios/Bret
  ```

## Eliminar un usuario existente

### Método: DELETE
- **URL**: `/api/usuarios/<username>`
- **Descripción**: Elimina un usuario existente identificado por su nombre de usuario.
- **Ejemplo de uso con CURL**:
  ```bash
  curl -X DELETE http://172.17.1.1:5000/api/usuarios/Bret
  ```

---

<