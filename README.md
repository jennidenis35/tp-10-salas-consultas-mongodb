# Trabajo Práctico 10 – Consultas de reservas de salas con MongoDB

## Introducción

En este trabajo práctico continué desarrollando el sistema de reservas de salas de estudio realizado en los trabajos anteriores.

En esta etapa amplié la API REST incorporando consultas avanzadas sobre los documentos almacenados en MongoDB Atlas. Para ello implementé el filtrado por sala, el ordenamiento de resultados, la paginación y la selección de campos.

El objetivo fue permitir consultas más específicas y organizadas, manteniendo las operaciones CRUD, las vistas HTML y la persistencia de los datos.

## Herramientas utilizadas

Para realizar el trabajo utilicé:

- Visual Studio Code para escribir y organizar el código.
- Node.js para ejecutar la aplicación.
- Express para gestionar las rutas y solicitudes HTTP.
- MongoDB Atlas para almacenar las reservas.
- Mongoose para definir el modelo y realizar consultas.
- Postman para probar los endpoints de la API.
- Prettier y ESLint para revisar el código.

## Organización del proyecto

Tomé como base el trabajo práctico anterior y creé una nueva carpeta llamada `tp-10-salas-consultas-mongodb`, para conservar los trabajos anteriores sin modificaciones.

La estructura principal del proyecto es la siguiente:


tp-10-salas-consultas-mongodb/
├── evidencias/
├── public/
├── views/
├── src/
│   ├── config/
│   │   ├── entorno.js
│   │   └── base-datos.js
│   ├── modelos/
│   │   └── reserva.js
│   ├── controladores/
│   │   ├── reservas.js
│   │   └── api-reservas.js
│   ├── middleware/
│   │   ├── reservas.js
│   │   └── solicitudes.js
│   ├── rutas/
│   │   ├── reservas.js
│   │   └── api-reservas.js
│   ├── servicios/
│   │   └── reservas.js
│   ├── app.js
│   └── index.js
├── scripts/
├── .env.example
├── .gitignore
├── eslint.config.js
├── package.json
├── package-lock.json
└── README.md


## Instalación y configuración

Primero instalé las dependencias del proyecto mediante:


npm ci


Luego configuré la conexión con MongoDB Atlas utilizando un archivo `.env`.

La estructura de las variables de entorno es:


PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb+srv://USUARIO:CLAVE@HOST/reservas_salas_u10?retryWrites=true&w=majority


Los datos reales de conexión se guardan de forma privada y no se suben a GitHub.

La base de datos utilizada es `reservas_salas_u10` y la colección es `reservas`.

Para iniciar la aplicación utilicé:


npm start


## Modelo de reservas

En el archivo `src/modelos/reserva.js` definí el modelo de las reservas utilizando Mongoose.

Los campos son:

- **estudiante:** nombre de quien realiza la reserva.
- **email:** correo electrónico.
- **sala:** sala seleccionada.
- **fecha:** fecha de la reserva.
- **turno:** turno seleccionado.
- **personas:** cantidad de personas.
- **estado:** situación de la reserva.

El campo `estado` permite los valores `pendiente` y `confirmada`, y tiene como valor predeterminado `pendiente`.

También incorporé validaciones para controlar los datos obligatorios, las salas y turnos permitidos y la cantidad de personas, que debe ser un número entero entre 1 y 6.

## Conexión con MongoDB Atlas

La conexión se realiza mediante los archivos ubicados en `src/config/`.

La aplicación establece la conexión con MongoDB Atlas antes de iniciar el servidor HTTP. De esta manera, comienza a recibir solicitudes solamente cuando la base de datos está disponible.

Para comprobar la conexión utilicé:


npm run db:check


La conexión se realizó correctamente con la base de datos `reservas_salas_u10`, sin crear reservas durante la comprobación.

## Persistencia y organización de los datos

El almacenamiento de las reservas se realiza mediante el servicio ubicado en `src/servicios/reservas.js`.

Este servicio permite:

- Crear reservas.
- Listar todas las reservas para las vistas HTML.
- Consultar reservas aplicando filtros.
- Ordenar los resultados.
- Contar las reservas que cumplen una condición.
- Aplicar paginación.
- Buscar una reserva por su identificador.
- Modificar y eliminar reservas.

### Relación entre salas y reservas

En este trabajo mantuve el campo `sala` directamente dentro de cada documento de reserva, sin crear una colección independiente de salas.

Esta decisión se debe a que el sistema utiliza un conjunto reducido y definido de salas, y solamente necesita almacenar el nombre de la sala seleccionada en cada reserva.

Por lo tanto, utilizar el campo directamente permite consultar y filtrar las reservas de manera sencilla, sin necesidad de realizar consultas adicionales a otra colección ni establecer referencias entre documentos.

## API REST y operaciones CRUD

Mantuve las operaciones CRUD implementadas en el trabajo anterior.

Las rutas se encuentran en `src/rutas/api-reservas.js` y utilizan las funciones del controlador ubicado en `src/controladores/api-reservas.js`.

Los endpoints implementados son:

| Método | Endpoint | Función |
|---|---|---|
| GET | `/api/reservas` | Consultar reservas con filtros, ordenamiento y paginación. |
| GET | `/api/reservas/:id` | Consultar una reserva por ID. |
| POST | `/api/reservas` | Crear una reserva. |
| PUT | `/api/reservas/:id` | Reemplazar los datos de una reserva. |
| PATCH | `/api/reservas/:id` | Modificar parcialmente una reserva. |
| DELETE | `/api/reservas/:id` | Eliminar una reserva. |

## Filtrado por sala

Incorporé el filtrado por sala mediante el parámetro `sala`.

Ejemplo:


GET /api/reservas?sala=Sala%20Norte


El sistema utiliza una coincidencia exacta con el nombre de la sala, después de eliminar los espacios al comienzo y al final.

Si la sala existe, devuelve las reservas correspondientes. Si no existen reservas para esa sala, devuelve una lista vacía con estado `200 OK`.

También se validan los parámetros vacíos o repetidos.

## Ordenamiento de resultados

Incorporé tres criterios de ordenamiento mediante el parámetro `orden`:

| Valor | Criterio |
|---|---|
| `estudiante` | Orden alfabético por nombre del estudiante. |
| `personas-asc` | Cantidad de personas de menor a mayor. |
| `personas-desc` | Cantidad de personas de mayor a menor. |

Ejemplo:


GET /api/reservas?orden=personas-asc


Cuando no se especifica el parámetro, se utiliza el orden por estudiante.

También incorporé el identificador `_id` como criterio secundario ascendente para mantener un orden estable cuando existen valores iguales.

El criterio de ordenamiento se selecciona mediante una correspondencia definida en el servicio, evitando utilizar directamente valores de ordenamiento enviados por el cliente.

## Paginación

Incorporé la paginación para limitar la cantidad de reservas devueltas en cada consulta.

Se utilizan dos parámetros:

- **pagina:** indica el número de página solicitada.
- **limite:** indica la cantidad máxima de reservas por página.

Los valores predeterminados son:

- Página: 1.
- Límite: 2 reservas.

Ejemplo:

GET /api/reservas?pagina=1&limite=2


Para implementar esta funcionalidad utilicé:

- `countDocuments()` para contar las reservas que cumplen el filtro.
- `skip()` para saltear los registros de páginas anteriores.
- `limit()` para establecer la cantidad máxima de resultados.
- `sort()` para conservar el ordenamiento seleccionado.

La respuesta de la API incluye los siguientes datos:


{
  "datos": [],
  "pagina": 1,
  "limite": 2,
  "total": 6,
  "paginas": 3
}


El campo `datos` contiene las reservas de la página solicitada. `total` informa la cantidad total de registros que cumplen el filtro y `paginas` indica la cantidad total de páginas disponibles.

Si se solicita una página sin registros, la API devuelve una lista vacía y mantiene el total de resultados y la cantidad de páginas.

## Selección de campos

Para evitar devolver información innecesaria, incorporé una selección de los campos que se muestran en las consultas de la API.

Los campos devueltos son:

- `estudiante`
- `email`
- `sala`
- `fecha`
- `turno`
- `personas`
- `estado`

El identificador de MongoDB se conserva internamente para transformarlo en el campo público `id`.

De esta manera, la respuesta no expone los campos internos `_id` ni `__v`.

La selección de campos se establece en el servicio y no se permite que el cliente modifique la proyección mediante un parámetro de consulta.

## Validaciones de las consultas

Incorporé validaciones para controlar los parámetros recibidos por la API.

Los controles principales son:

- Aceptar solamente los parámetros `sala`, `orden`, `pagina` y `limite`.
- Rechazar parámetros desconocidos.
- Rechazar parámetros repetidos.
- Comprobar que el parámetro `sala` no esté vacío.
- Aceptar únicamente los criterios de ordenamiento permitidos.
- Validar que `pagina` sea un número entero entre 1 y 1000.
- Validar que `limite` sea un número entero entre 1 y 20.

Cuando los parámetros no cumplen las condiciones establecidas, el servidor responde con `400 Bad Request` y un mensaje que explica el motivo del rechazo.

## Funcionamiento de las vistas HTML

Mantuve las vistas HTML del sistema sin incorporarles el formato de paginación de la API.

El listado web continúa mostrando las reservas mediante tarjetas, con sus datos principales y enlaces para acceder al detalle de cada solicitud.

La función `listar` del servicio se mantiene separada de `consultar`, permitiendo que las vistas HTML sigan recibiendo el listado de reservas en formato de arreglo.

## Estado del servicio

También mantuve la ruta `/estado`, que permite comprobar el funcionamiento del servidor y consultar la cantidad general de reservas almacenadas.

La ruta utiliza la función `contar()` del servicio, sin aplicar los filtros ni la paginación de la API.

De esta manera, se puede verificar el estado de la aplicación y el total de reservas independientemente de las consultas realizadas.

## Actualización y eliminación de reservas

Se conservaron las operaciones de actualización y eliminación del trabajo anterior.

### Actualización mediante PUT

Utilicé el método HTTP `PUT` para reemplazar los datos editables de una reserva existente.

La solicitud debe incluir todos los campos requeridos, incluyendo el estado. Si falta algún campo obligatorio o los datos no son válidos, el servidor responde con `400 Bad Request`.

### Actualización parcial mediante PATCH

Utilicé el método HTTP `PATCH` para modificar solamente algunos datos de una reserva.

Se permite actualizar:

- La cantidad de personas.
- El estado de la reserva.

También se permite enviar ambos campos juntos.

El sistema rechaza los campos no permitidos, los cuerpos vacíos y los valores inválidos.

### Eliminación mediante DELETE

Utilicé el método HTTP `DELETE` para eliminar una reserva mediante su identificador de MongoDB.

Cuando la reserva existe y se elimina correctamente, el servidor responde con `204 No Content`.

Si se intenta modificar, consultar o eliminar una reserva inexistente, responde con `404 Not Found`.

## Pruebas con Postman

Utilicé Postman para comprobar el funcionamiento de las consultas y las operaciones de la API.

Realicé pruebas de:

1. Consultar todas las reservas mediante GET.
2. Filtrar las reservas por sala.
3. Consultar una sala sin reservas y comprobar la respuesta vacía.
4. Ordenar las reservas alfabéticamente por estudiante.
5. Ordenar las reservas por cantidad de personas de manera ascendente.
6. Ordenar las reservas por cantidad de personas de manera descendente.
7. Consultar la primera página con dos registros.
8. Consultar la segunda y tercera página.
9. Solicitar una página sin resultados y comprobar la respuesta vacía.
10. Rechazar una página igual a cero.
11. Rechazar una página decimal.
12. Rechazar un límite superior a 20.
13. Rechazar parámetros repetidos.
14. Rechazar parámetros desconocidos, como `select`.
15. Combinar el filtro por sala, el ordenamiento y la paginación.
16. Comprobar la transformación del identificador y la selección de campos.
17. Consultar la ruta `/estado` y verificar el total de reservas.

También comprobé que las operaciones CRUD y las vistas HTML continuaran funcionando.

## Persistencia de las reservas

Las reservas se almacenan de forma permanente en MongoDB Atlas.

Las consultas realizadas mediante la API y las vistas HTML utilizan los documentos almacenados en la misma colección.

La paginación y el ordenamiento no modifican los registros, sino que organizan la forma en que se consultan y presentan los resultados.

## Revisión del código

Para mantener el código organizado y detectar posibles errores utilicé Prettier y ESLint.

Ejecuté:


npm run check


La verificación confirmó que los archivos cumplen con el formato establecido y que ESLint no informó errores.

## Conclusión

Con este trabajo amplié el sistema de reservas incorporando consultas avanzadas a una API REST conectada con MongoDB Atlas.

Implementé el filtrado por sala, distintos criterios de ordenamiento, paginación y selección de campos, manteniendo las operaciones CRUD y las vistas HTML existentes.

También trabajé con validaciones de parámetros, respuestas HTTP, consultas mediante Mongoose y pruebas utilizando Postman.

Las pruebas permitieron comprobar que las consultas devuelven los resultados esperados, que los parámetros inválidos son rechazados y que la aplicación mantiene el funcionamiento de las operaciones anteriores.

Este trabajo me permitió profundizar mis conocimientos sobre consultas a bases de datos MongoDB, organización de servicios y controladores, y desarrollo de API REST.

## Evidencias

Se incorporan capturas de pantalla como evidencia del desarrollo y las pruebas realizadas:

1. Conexión con MongoDB Atlas y base de datos `reservas_salas_u10`.
2. Documentos almacenados en la colección `reservas`.
3. Inicio correcto del servidor.
4. Listado de reservas desde la página web.
5. Consulta general mediante GET.
6. Filtrado por sala.
7. Consulta de una sala sin resultados.
8. Ordenamiento ascendente.
9. Ordenamiento descendente.
10. Primera página de resultados.
11. Segunda y tercera página.
12. Página sin resultados.
13. Validación de página igual a cero.
14. Validación de página decimal.
15. Validación de límite superior a 20.
16. Validación de parámetros repetidos.
17. Rechazo de parámetros desconocidos.
18. Consulta combinada con filtro, ordenamiento y paginación.
19. Consulta de la ruta `/estado`.
20. Funcionamiento de las vistas HTML.
21. Verificación final de Prettier y ESLint.