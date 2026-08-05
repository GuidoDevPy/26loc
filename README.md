# Mapa de Cobertura Electoral 2026

Proyecto full-stack para visualizar y administrar los locales (colegios, escuelas,
iglesias, etc.) usados como puntos de cobertura electoral en Asunción, con:

- 🗺️ **Mapa público** interactivo (Leaflet + clustering) con filtros por zona,
  local y búsqueda de texto, y exportación a imagen HD lista para imprimir.
- 🔐 **Panel de administración** con login (JWT) para crear, editar y eliminar
  locales sin tocar código.
- ⚙️ **API REST propia** (Node.js + Express) que sirve los datos desde un
  archivo JSON estructurado (sin base de datos externa que instalar).

## Estructura del proyecto

```
mapa-locales-2026/
├── backend/                 API REST (Node.js + Express)
│   ├── src/
│   │   ├── config/          Carga de variables de entorno
│   │   ├── controllers/     Manejadores de request/response
│   │   ├── routes/          Definición de endpoints
│   │   ├── services/        Lógica de negocio (locales, usuarios)
│   │   ├── middleware/      Auth JWT, manejo de errores
│   │   ├── utils/           Store JSON con escritura atómica
│   │   ├── data/            locales.json (datos) y users.json (admins, hasheados)
│   │   └── server.js        Punto de entrada
│   ├── scripts/
│   │   └── seedAdmin.js     Crea/resetea el usuario administrador
│   ├── .env.example         Plantilla de variables de entorno (sin secretos reales)
│   └── package.json
│
├── frontend/                 Cliente estático (sin build step)
│   ├── index.html             Mapa público
│   ├── admin.html              Panel de administración
│   ├── css/
│   └── js/
│       ├── config.js          URL base de la API
│       ├── api.js             Wrapper de fetch + manejo de token
│       ├── map.js             Lógica del mapa público
│       ├── auth.js            Login / sesión del panel admin
│       └── admin.js           CRUD de locales
│
└── README.md
```

## Requisitos

- Node.js 18 o superior
- Un navegador moderno (no requiere build step en el frontend)

## 1. Configurar y levantar el backend

```bash
cd backend
npm install

# Copiá la plantilla de entorno y completá tus propios valores
cp .env.example .env
```

Editá `.env` y generá un `JWT_SECRET` real:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Pegá ese valor en `JWT_SECRET` dentro de `.env`.

### Crear el usuario administrador

**No hay ninguna contraseña de administrador incluida en el proyecto.** La creás vos:

```bash
npm run seed:admin -- admin "TuClaveSegura#2026"
```

Esto guarda el usuario en `src/data/users.json` con la contraseña **hasheada**
(bcrypt), nunca en texto plano.

### Levantar el servidor

```bash
npm run dev      # con reinicio automático
# o
npm start        # modo normal
```

La API queda en `http://localhost:4000/api`. Probá que esté viva:

```bash
curl http://localhost:4000/api/health
```

## 2. Levantar el frontend

Es HTML/CSS/JS plano, sin build. Alcanza con servirlo como archivos estáticos.
Ejemplos:

```bash
cd frontend
npx serve .
# o simplemente abrí index.html con la extensión "Live Server" de tu editor
```

Abrí `http://localhost:3000` (o el puerto que indique tu servidor estático).

- **Mapa público:** `index.html`
- **Panel de administración:** `admin.html` → iniciá sesión con el usuario
  que creaste con `seed:admin`.

## Seguridad y credenciales

- Ninguna contraseña ni secreto real está en el código ni en git.
- `.env` y `src/data/users.json` están en `.gitignore`.
- Las contraseñas de administradores se guardan **hasheadas con bcrypt**.
- El login tiene *rate limiting* (máx. 20 intentos / 15 min) contra fuerza bruta.
- Los endpoints de escritura (`POST` / `PUT` / `DELETE` de `/api/locales`)
  requieren un token JWT válido; la lectura es pública porque el mapa la necesita.
- Antes de desplegar en producción: cambiá `CORS_ORIGIN` en `.env` al dominio
  real del frontend (no dejes `*`).

## API — Endpoints principales

| Método | Ruta                  | Auth | Descripción                          |
|--------|-----------------------|------|---------------------------------------|
| GET    | `/api/health`         | No   | Estado del servidor                   |
| POST   | `/api/auth/login`     | No   | Login, devuelve JWT                   |
| GET    | `/api/auth/me`        | Sí   | Datos del usuario logueado            |
| GET    | `/api/locales`        | No   | Lista de locales (filtros: `zona`, `categoria`, `search`) |
| GET    | `/api/locales/zonas`  | No   | Lista de zonas distritales únicas     |
| GET    | `/api/locales/:id`    | No   | Un local puntual                      |
| POST   | `/api/locales`        | Sí   | Crear local                           |
| PUT    | `/api/locales/:id`    | Sí   | Editar local                          |
| DELETE | `/api/locales/:id`    | Sí   | Eliminar local                        |

## Correcciones aplicadas respecto al archivo original

El archivo `mapalocales2026.html` original funcionaba, pero tenía estos problemas
que se corrigieron en esta versión:

1. **Datos hardcodeados en el HTML** → ahora viven en `backend/src/data/locales.json`
   y se sirven vía API, así se pueden editar sin tocar código ni redeployar el sitio.
2. **Sin forma de editar datos** → se agregó el panel `admin.html` con CRUD real.
3. **Inyección de HTML sin escapar** en popups y en el banner de exportación
   (nombres de locales/apoderados se insertaban directo en `innerHTML`) →
   se agregó `escapeHtml()` antes de insertar cualquier texto dinámico.
4. **`bounds.extend()` con coordenadas `NaN`** rompía el ajuste de zoom si algún
   registro tenía lat/lng inválido → ahora se valida y se ignoran esos puntos.
5. **Agrupamiento de marcadores superpuestos en la exportación HD** era
   inconsistente (un mismo punto podía calcularse en dos grupos distintos según
   el orden de iteración) → se reescribió con un set de índices ya procesados
   para que cada punto pertenezca a un único grupo.
6. **Sin manejo de errores de red** al exportar o cargar datos → se agregaron
   mensajes claros si la API falla.

## Próximos pasos sugeridos (opcional)

- Dockerizar el backend (`Dockerfile` + `docker-compose.yml`) para desplegarlo
  más fácil en un VPS.
- Migrar de `users.json`/`locales.json` a PostgreSQL si el equipo crece mucho
  o necesitás múltiples administradores con roles distintos.
- Agregar HTTPS (Let's Encrypt / Caddy) delante de la API en producción.
