# BackendContactos

API REST de contactos creada con **Node.js, Express, TypeScript, Prisma y PostgreSQL**. Permite consultar, crear, actualizar y eliminar contactos, incluyendo campos para imagen en Base64 y coordenadas.

Esta guía está destinada a quien recibe la carpeta `BackendContactos_copia` y necesita instalarla en su propia computadora.

## 1. Requisitos previos

- Node.js y npm
- PostgreSQL instalado y funcionando
- pgAdmin 4 (recomendado para crear la base de datos)
- Visual Studio Code (o editor equivalente)
- Postman (para probar la API)

## 2. Archivos que debe recibir

```text
BackendContactos_copia/
├── prisma/
│   ├── migrations/          # Incluye todos sus archivos
│   └── schema.prisma
├── src/
│   ├── controllers/
│   │   └── controller.ts
│   ├── database/
│   │   └── prisma.ts
│   ├── routes/
│   │   └── routes.ts
│   └── server.ts
├── package.json
├── package-lock.json
├── .env.example
└── README.md
```

También deben incluirse otros archivos de configuración que use el proyecto original, si los hubiera. No se necesita `prisma.config.ts` si el proyecto no lo tiene.

**No enviar:** `node_modules/`, el archivo `.env` con credenciales reales ni carpetas auxiliares del editor que no sean necesarias.

## 3. Abrir el proyecto e instalar dependencias

1. Descomprimir el ZIP recibido.
2. Abrir `BackendContactos_copia` en VS Code (**File > Open Folder**).
3. Abrir **Terminal > New Terminal**.
4. Comprobar que la terminal esté en la carpeta que contiene `package.json`.
5. Ejecutar:

```bash
npm install
```

Esto descarga las dependencias y crea `node_modules` automáticamente.

## 4. Crear la base de datos en PostgreSQL

1. Abrir pgAdmin 4 y conectarse al servidor PostgreSQL local.
2. Hacer clic derecho en **Databases > Create > Database**.
3. Escribir el nombre `contactosdb` y guardar.

Alternativamente, desde una sesión SQL conectada a PostgreSQL:

```sql
CREATE DATABASE contactosdb;
```

**No es necesario crear las tablas manualmente:** se aplicarán las migraciones de Prisma incluidas en el proyecto.

## 5. Configurar la conexión `.env`

En la raíz del proyecto, copiar `.env.example` y renombrar la copia como `.env`. Si no se incluyó `.env.example`, crearlo con este contenido de ejemplo:

```env
DATABASE_URL="postgresql://postgres:TU_PASSWORD@localhost:5432/contactosdb"
```

Sustituir:

- `postgres`: usuario de PostgreSQL (si es diferente).
- `TU_PASSWORD`: contraseña de PostgreSQL de **esta computadora**.
- `localhost`: dirección del servidor de base de datos.
- `5432`: puerto configurado en PostgreSQL.
- `contactosdb`: nombre de la base de datos creada.

El nombre de la base de datos en la URL **debe coincidir** con el nombre creado en PostgreSQL. Si la contraseña contiene caracteres especiales como `@`, `#` o `/`, deben codificarse correctamente para una URL.

Verificar que `prisma/schema.prisma` use esta conexión, normalmente mediante `env("DATABASE_URL")`, y conservar cualquier configuración adicional que el proyecto original requiera.

**Seguridad:** no enviar contraseñas reales ni subir `.env` a Git; agregar `.env` a `.gitignore`.

## 6. Crear las tablas y generar Prisma Client

Con PostgreSQL iniciado y `.env` guardado, ejecutar:

```bash
npx prisma migrate deploy
```

Esto aplica las migraciones existentes en `prisma/migrations`.

Luego ejecutar:

```bash
npx prisma generate
```

Esto genera el cliente de Prisma para el código del backend.

## 7. Ejecutar el backend

En la terminal de VS Code:

```bash
npm run dev
```

El script `dev` del `package.json` ejecuta:

```text
tsx watch src/server.ts
```

Según `src/server.ts`, el servidor escucha en el **puerto 3000** y muestra:

```text
Servidor corriendo en puerto 3000
```

Mantener la terminal abierta durante las pruebas. Para detener el servidor, presionar **Ctrl + C**.

## 8. Probar el backend en Postman

Crear una colección llamada **BackendContactos**.

**URL base:** `http://localhost:3000/contactos`

Las rutas reales, según `routes.ts` y `server.ts`, son:

| Acción | Método | URL |
|---|---|---|
| Listar contactos | GET | `http://localhost:3000/contactos` |
| Obtener contacto por ID | GET | `http://localhost:3000/contactos/1` |
| Crear contacto | POST | `http://localhost:3000/contactos` |
| Actualizar contacto | PUT | `http://localhost:3000/contactos/1` |
| Eliminar contacto | DELETE | `http://localhost:3000/contactos/1` |

Reemplazar `1` por el ID real cuando corresponda. El ID se obtiene al crear un contacto o al consultar la lista; no es necesario enviarlo en el cuerpo de POST.

### 8.1 GET: consultar todos los contactos

- Método: **GET**
- URL: `http://localhost:3000/contactos`
- Presionar **Send**.

El controlador devuelve la lista de contactos en JSON.

### 8.2 POST: crear un contacto

- Método: **POST**
- URL: `http://localhost:3000/contactos`
- En Postman, abrir **Body > raw > JSON**.
- Pegar este **ejemplo de prueba**:

```json
{
  "nombre": "Ana Pérez",
  "celular": "0991234567",
  "fotoBase64": null,
  "latitud": -2.22,
  "longitud": -80.91
}
```

- Presionar **Send**.

El controlador lee exactamente estos campos: `nombre`, `celular`, `fotoBase64`, `latitud` y `longitud`. Si la creación funciona, responde con **HTTP 201** y el contacto creado.

**Importante:** los tipos, campos obligatorios y posibilidad de usar `null` dependen de `prisma/schema.prisma`, que no se ha incluido en esta guía. Si `fotoBase64` no admite `null`, sustituirlo por una cadena Base64 válida según el modelo. Si las coordenadas tienen otros tipos o restricciones, ajustar el ejemplo al esquema.

### 8.3 GET: consultar un contacto por ID

- Método: **GET**
- URL: `http://localhost:3000/contactos/1`
- Sustituir `1` por un ID existente y presionar **Send**.

Si no existe, el controlador responde **HTTP 404**:

```json
{
  "mensaje": "Contacto no encontrado"
}
```

### 8.4 PUT: actualizar un contacto

- Método: **PUT**
- URL: `http://localhost:3000/contactos/1`
- Sustituir `1` por un ID existente.
- En **Body > raw > JSON**, usar por ejemplo:

```json
{
  "nombre": "Ana Pérez Actualizada",
  "celular": "0987654321",
  "fotoBase64": null,
  "latitud": -2.22,
  "longitud": -80.91
}
```

- Presionar **Send**.

El controlador envía esos cinco campos a Prisma y, si todo funciona, devuelve el contacto actualizado. Aplican las mismas consideraciones de tipos y valores `null` que en POST.

### 8.5 DELETE: eliminar un contacto

- Método: **DELETE**
- URL: `http://localhost:3000/contactos/1`
- Sustituir `1` por un ID existente y presionar **Send**.

Si se elimina correctamente, el controlador devuelve:

```json
{
  "mensaje": "Contacto eliminado correctamente"
}
```

### 8.6 Orden recomendado para las pruebas

1. **GET** para comprobar la conexión.
2. **POST** para crear un contacto de prueba.
3. Copiar el `id` devuelto por POST.
4. **GET /:id** con ese ID.
5. **PUT /:id** con ese ID.
6. **DELETE /:id** con ese ID.
7. **GET** para comprobar el resultado final.

**Nota:** Postman no crea controladores. Los controladores ya existen en `src/controllers/controller.ts`. Postman solamente envía peticiones a la API.

## 9. Respuestas y errores conocidos

Según `controller.ts`:

| Operación | Respuesta en caso de éxito | Respuesta en caso de error |
|---|---|---|
| GET todos | JSON con la lista | 500: `Error al obtener los contactos` |
| GET por ID | JSON con el contacto | 404: `Contacto no encontrado`; 500: `Error al buscar contacto` |
| POST | 201 y contacto creado | 500: `Error al crear contacto` |
| PUT | JSON con contacto actualizado | 500: `Error al actualizar contacto` |
| DELETE | Mensaje de eliminación | 500: `Error al eliminar contacto` |

El controlador actual captura errores generales con HTTP 500 en POST, PUT y DELETE. Por ejemplo, intentar actualizar o eliminar un ID inexistente puede producir ese error, no necesariamente un 404.

## 10. Solución de problemas

- **`npm run dev` falla:** comprobar que se ejecutó `npm install`, que la terminal está en la carpeta de `package.json` y que existe el script `dev`.
- **Error de conexión a PostgreSQL:** comprobar que PostgreSQL está iniciado y revisar usuario, contraseña, puerto y nombre de la base de datos en `.env`.
- **Tablas inexistentes:** ejecutar `npx prisma migrate deploy` y verificar que `prisma/migrations` está completa.
- **Prisma Client no generado:** ejecutar `npx prisma generate`.
- **Postman no conecta:** dejar `npm run dev` ejecutándose y verificar `http://localhost:3000`.
- **404 en una ruta:** revisar método, ruta `/contactos` e ID. Un GET de ID inexistente devuelve 404 por diseño.
- **Error 500 al crear o actualizar:** revisar los campos y tipos de `prisma/schema.prisma`, la conexión y la salida de la terminal del servidor.
- **Puerto 3000 ocupado:** cerrar el proceso que lo usa o cambiar el puerto en `src/server.ts` y actualizar las URLs de Postman.

## 11. Resumen rápido de instalación

1. Abrir `BackendContactos_copia` en VS Code.
2. Ejecutar `npm install`.
3. Crear la base de datos `contactos` en PostgreSQL.
4. Crear y configurar `.env` con la contraseña local.
5. Ejecutar `npx prisma migrate deploy`.
6. Ejecutar `npx prisma generate`.
7. Ejecutar `npm run dev`.
8. Probar `http://localhost:3000/contactos` en Postman.

¡Listo! El backend queda preparado para probar sus operaciones de contactos.
