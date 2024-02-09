Aquí tienes un ejemplo de cómo puedes usar `curl` en Postman para interactuar con la API:

1. **Crear un nuevo dato:**

```bash
curl -X POST \\
  <http://localhost:5000/api/datos> \\
  -H 'Content-Type: application/json' \\
  -d '{
    "contenido": "Nuevo dato"
}'

```

1. **Obtener todos los datos almacenados:**

```bash
curl -X GET \\
  <http://localhost:5000/api/datos>

```

1. **Obtener un dato específico por su ID:**

```bash
curl -X GET \\
  <http://localhost:5000/api/datos/{id}>

```

Reemplaza `{id}` con el ID del dato que deseas obtener.

1. **Actualizar un dato existente:**

```bash
curl -X PUT \\
  <http://localhost:5000/api/datos/{id}> \\
  -H 'Content-Type: application/json' \\
  -d '{
    "contenido": "Dato actualizado"
}'

```

Reemplaza `{id}` con el ID del dato que deseas actualizar.

1. **Eliminar un dato existente:**

```bash
curl -X DELETE \\
  <http://localhost:5000/api/datos/{id}>

```

Reemplaza `{id}` con el ID del dato que deseas eliminar.

Puedes copiar y pegar estos comandos directamente en el área de "Body" de Postman y ejecutarlos para interactuar con tu API. Asegúrate de reemplazar `localhost:5000` con la URL de tu servidor si no estás ejecutando la API localmente.