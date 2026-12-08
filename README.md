# Backend de la agenda telefónica

Ejercicios 3.1 a 3.8 del curso Full Stack Open de la Universidad de Helsinki ([fullstackopen.com/es](https://fullstackopen.com/es)). Es un servidor hecho con Node.js y Express que guarda en memoria la lista de personas de la agenda.

## Rutas

- `GET /api/persons`: devuelve todas las personas.
- `GET /api/persons/:id`: devuelve una persona, o 404 si no existe.
- `DELETE /api/persons/:id`: borra una persona y responde 204.
- `POST /api/persons`: crea una persona. Responde 400 si falta el nombre o el número, o si el nombre ya existe.
- `GET /info`: muestra cuántas personas hay y la fecha de la petición.

Cada petición queda registrada en la terminal con `morgan`, y en las de tipo POST también se ve el cuerpo.

## Cómo arrancarlo

Ejecuta `npm install` y después:

- `npm run dev` para trabajar: reinicia el servidor cada vez que guardas un cambio.
- `npm start` para arrancarlo normal.

Abre en `http://localhost:3001/api/persons`. En la carpeta `requests` hay archivos `.rest` para probar las rutas con la extensión REST Client de VS Code.
