# Backend de la agenda telefónica

Ejercicios 3.1 a 3.18 del curso Full Stack Open de la Universidad de Helsinki ([fullstackopen.com/es](https://fullstackopen.com/es)). Es un servidor hecho con Node.js y Express que guarda la lista de personas de la agenda en MongoDB Atlas, usando Mongoose.

La aplicación está publicada en [https://phonebook-backend-willy.onrender.com](https://phonebook-backend-willy.onrender.com).

## Rutas

- `GET /api/persons`: devuelve todas las personas.
- `GET /api/persons/:id`: devuelve una persona, o 404 si no existe.
- `DELETE /api/persons/:id`: borra una persona y responde 204.
- `POST /api/persons`: crea una persona. Responde 400 si falta el nombre o el número.
- `PUT /api/persons/:id`: cambia el número de una persona y devuelve la versión actualizada.
- `GET /info`: muestra cuántas personas hay y la fecha de la petición.

Además sirve la interfaz de la agenda (la carpeta `dist`, construida desde el frontend de la Parte 2), así que en `http://localhost:3001` se ve la aplicación completa. Acepta peticiones desde otros orígenes gracias a `cors`.

Si el id no tiene el formato de MongoDB, las rutas responden 400 con `malformatted id`.

Cada petición queda registrada en la terminal con `morgan`, y en las de tipo POST también se ve el cuerpo.

## Cómo arrancarlo

Crea un archivo `.env` en esta carpeta con dos líneas: `MONGODB_URI=` seguido de la dirección de tu base de datos de Atlas, y `PORT=3001`. Ese archivo no se sube a Git.

Ejecuta `npm install` y después:

- `npm run dev` para trabajar: reinicia el servidor cada vez que guardas un cambio.
- `npm start` para arrancarlo normal. En un servicio de hosting usa el puerto de la variable de entorno `PORT`.
- `npm run build:ui` para construir el frontend y copiarlo a `dist`. Supone que el frontend está en `../FullStackOpen/part2/phonebook`.
- `npm run deploy:full` para construir el frontend, hacer commit y subirlo a GitHub de una vez.

Con `node mongo.js tu_contraseña` puedes listar la agenda desde la terminal, y con `node mongo.js tu_contraseña "Nombre" número` agregar una persona.

La aplicación abre en `http://localhost:3001` y los datos están en `http://localhost:3001/api/persons`. En la carpeta `requests` hay archivos `.rest` para probar las rutas con la extensión REST Client de VS Code.
