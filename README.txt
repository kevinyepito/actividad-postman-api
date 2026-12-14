# Actividad: pruebas HTTP con Postman y JSON Server

## Contenido
- `db.json`: 10 recursos con 3 registros iniciales cada uno.
- `colecciones/`: 10 colecciones Postman, cada una con 6 solicitudes (GET, GET por ID, POST, PUT, PATCH y DELETE).

## Ejecutar la API
Se recomienda usar Node.js y JSON Server 0.17.4 para que los IDs numéricos de este ejercicio se comporten de forma predecible.

1. Abre una terminal en la carpeta donde está `db.json`.
2. Ejecuta:
   `npx json-server@0.17.4 --watch db.json --port 3000`
3. Mantén esa terminal abierta. La API queda disponible en `http://localhost:3000`.

## Importar en Postman
1. Abre Postman y selecciona **Import**.
2. Importa los 10 archivos JSON de la carpeta `colecciones`.
3. Cada colección incluye la variable `baseUrl` con el valor `http://localhost:3000`.
4. Si prefieres una variable global, puedes crearla en un Environment y ajustar las solicitudes para usarla.

## Orden recomendado de ejecución por colección
1. Listar todos (GET).
2. Buscar por ID (GET /1).
3. Crear (POST con ID 4).
4. Listar todos o consultar `/recurso/4` para comprobar el POST.
5. Reemplazar (PUT /1).
6. Buscar por ID /1 para comprobar el PUT.
7. Actualizar parcialmente (PATCH /1).
8. Buscar por ID /1 para comprobar el PATCH.
9. Eliminar (DELETE /4).
10. Consultar `/recurso/4` para comprobar que fue eliminado (debe responder 404).

Las seis solicitudes obligatorias están guardadas en cada colección. Las consultas adicionales de verificación se pueden ejecutar temporalmente desde Postman sin guardarlas, para conservar exactamente seis solicitudes por colección.

## Estados esperados
- GET exitoso: 200 OK.
- POST exitoso: 201 Created.
- PUT exitoso: 200 OK.
- PATCH exitoso: 200 OK.
- DELETE exitoso en JSON Server 0.17.4: 200 OK.
- GET de un ID inexistente: 404 Not Found.

## Importante
Los registros iniciales usan IDs 1, 2 y 3. POST crea el ID 4, PUT y PATCH modifican el ID 1, y DELETE elimina el ID 4. Así se conservan los registros iniciales para repetir las pruebas. Si vuelves a ejecutar POST sin ejecutar DELETE antes, puede producirse un conflicto por el ID 4.
