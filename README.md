# ProyectoTituloDuoc
# Sistema web de generación y gestión de sinópticos - Sede Puerto Montt

Proyecto de Título (APT), carrera Ingeniería en Informática, Duoc UC sede Puerto Montt.

Reemplaza la macro de Excel que hasta ahora se usaba para armar los sinópticos de cada semestre (lenta, no editable en paralelo y sin control de choques) por un sistema web con base de datos relacional centralizada, generación automática de horarios y edición manual con arrastre.

## Equipo

- Ignacio Ojeda
- Gonzalo Gallardo
- Sebastián Navarro
- 
## Funcionalidades principales

- Generación automática de sinópticos respetando disponibilidad docente, choques de profesor/sala y horas semanales de cada asignatura.
- Editor manual: agregar, editar, mover (arrastrar y soltar) y eliminar bloques.
- Gestión de disponibilidad docente (carga por Excel, ajustes manuales con motivo y medio de acuerdo, portal para que el propio docente suba su disponibilidad).
- Galerías de sinópticos y de salas, con ocupación en tiempo real.
- Exportación a PDF y Excel por sinóptico, y reporte Excel global ("sábana") para coordinación y administración.
- Bitácora de cambios (quién hizo qué, cuándo y por qué) y auditoría de inicios de sesión.
- Roles: docente, coordinador y administrador, cada uno con su propio alcance.

## Stack

- Backend: Python 3, FastAPI, SQLAlchemy, Pydantic, pandas (lectura de Excel), openpyxl (generación de Excel), ReportLab (PDF).
- Base de datos: PostgreSQL (Supabase).
- Frontend: React + Vite, axios.
- Infraestructura: Docker Compose para desarrollo local; desplegado en Azure Container Apps para pruebas.

## Seguridad

- Sesión en cookie `HttpOnly` + `Secure` (prefijo `__Host-`), nunca en `localStorage`.
- Token CSRF obligatorio en toda petición que modifica datos (`X-CSRF-Token`).
- Verificación de cabecera `Origin` en escrituras, como defensa adicional.
- Hash de contraseñas con bcrypt, validación de contraseñas débiles y bloqueo temporal
  tras 5 intentos fallidos de inicio de sesión.
- Autorización por rol en cada endpoint, más autoría de sinópticos (un coordinador solo
  edita los que creó, salvo el administrador).
- Validación de archivos Excel subidos (extensión, tamaño máximo y firma real del
  contenido, no solo el nombre).
- `/docs`, `/redoc` y `/openapi.json` desactivados en producción.
- Probado contra 18 casos de pentesting (CSRF, autorización, IDOR, fuerza bruta, archivos
  maliciosos, entre otros) sin hallazgos críticos.

## Requisitos previos

- Python 3.11+
- Node.js 18+
- Una base de datos PostgreSQL (se usó Supabase)
- Docker y Docker Compose (opcional, para levantar todo junto)

## Configuración

Crea un archivo `.env` en la carpeta del backend a partir de `.env.example`, con al menos:

```
DB_USER=
DB_PASSWORD=
DB_HOST=
DB_PORT=5432
DB_NAME=

SECRET_KEY=            # mínimo 32 caracteres
ACCESS_TOKEN_MINUTES=60

APP_ENV=development    # "production" desactiva /docs y activa cabeceras estrictas
CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173

COOKIE_NAME=__Host-sesion
COOKIE_DOMAIN=
COOKIE_SECURE=true
COOKIE_SAMESITE=lax
PERMITIR_BEARER=false

COORDINADOR_EDITA_SOLO_LO_SUYO=true
```

En el frontend, si el backend no corre en el mismo origen, define `VITE_API_URL` apuntando
a la URL del backend (si no se define, usa el mismo host desde el que se abrió la página).

## Cómo correrlo en local

### Backend

```bash
cd "Fase 2/Evidencias Proyecto"
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux/Mac
pip install -r requirements.txt
uvicorn main:app --reload
```

Al levantarse crea las tablas que falten automáticamente. La API queda en
`http://localhost:8000/api`.

### Frontend

```bash
cd "Fase 2/Evidencias Proyecto/frontend"
npm install
npm run dev
```

Queda disponible en `http://localhost:5173`.

### Con Docker Compose

```bash
docker compose up --build
```

## Pruebas

- **Carga:** scripts de Locust (carpeta de pruebas) contra los endpoints de generación,
  consulta y descarga de reportes.
- **Seguridad:** script en Python (`requests`) que valida CSRF, Origin, autorización por
  rol, autoría de sinópticos, validación de archivos y bloqueo de cuentas.

## Despliegue

Desplegado como contenedores separados (frontend y backend) en Azure Container Apps.
La base de datos (Supabase) queda fuera de los contenedores.

## Notas

- La base de datos es compartida por el equipo: cualquier cambio de esquema (tablas,
  restricciones) se avisa antes de aplicarlo.
- Proyecto desarrollado con fines académicos para la asignatura de Portafolio de Título.
