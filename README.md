# Analizador de CV con IA

Aplicación que analiza un CV en PDF con Google Gemini y devuelve un resumen estructurado (nombre, email, habilidades principales y resumen de perfil). La gracia del proyecto: el mismo análisis se puede hacer con **dos motores distintos** y comparar el resultado.

- **Motor Node.js**: ruta de API de Next.js (`src/app/api/clima/route.ts?engine=node`) que envía el PDF a Gemini 2.5 Flash.
- **Motor Python**: microservicio FastAPI (`backend_python/`, endpoint `POST /analizar`) que sube el PDF a Gemini y devuelve el análisis.

Ambos motores guardan el resultado en Supabase (tabla `cv_analizados`, con el motor usado) y aplican reintentos con *exponential backoff* y jitter cuando Gemini devuelve error. La app incluye además un endpoint de ejemplo (`GET /api/clima`) que consulta el tiempo en Barcelona con Gemini y lo registra en Supabase (tabla `consultas_clima`).

## Stack

- **Frontend y API**: Next.js 16, React 19, TypeScript, Tailwind CSS 4, pnpm
- **Microservicio**: Python 3.11, FastAPI, Uvicorn, Google Generative AI
- **Datos**: Supabase (Postgres)
- **Infraestructura**: Docker y Docker Compose (dos servicios: `app` y `python_app`)

## Cómo ejecutarlo

### Con Docker Compose (recomendado)

Requisitos: Docker con Compose.

1. Crea un archivo `.env.local` en la raíz a partir de `.example.env.local` y rellena tus claves:

   ```
   GEMINI_API_KEY=
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_ANON_KEY=
   SUPABASE_SERVICE_ROLE_KEY=
   ```

2. Levanta los dos servicios:

   ```bash
   docker compose up --build
   ```

3. Abre la app en <http://localhost:3000>. La API Python queda en <http://localhost:8000> y su documentación interactiva en <http://localhost:8000/docs>.

### Solo el frontend, sin Docker

```bash
pnpm install
pnpm dev
```

Ten en cuenta que el motor Python espera encontrar el microservicio en el host `python_app:8000`, que es el nombre del servicio dentro de Docker Compose; fuera de Compose, ese motor no responderá salvo que ajustes la URL.

## Scripts disponibles

| Comando | Qué hace |
|---|---|
| `pnpm dev` | Servidor de desarrollo de Next.js |
| `pnpm build` | Build de producción |
| `pnpm start` | Sirve el build de producción |
| `pnpm lint` | ESLint |

## Estructura

```
src/app/page.tsx            Interfaz: subir el PDF y elegir motor
src/app/api/clima/route.ts  API: GET clima y POST análisis (engine=node|python)
src/lib/supabase.ts         Cliente de Supabase
backend_python/main.py      Microservicio FastAPI: POST /analizar
backend_python/             Dockerfile y requirements del microservicio
docker-compose.yml          Servicios app (3000) y python_app (8000)
count_tokens.py             Utilidad para contar tokens de documentos .docx
```

## Estado y limitaciones

Proyecto personal en evolución. Pendiente: autenticación y límite de uso en los endpoints, validación del JSON que devuelve Gemini contra un esquema, y tests automatizados. No lo uses tal cual en producción con claves reales sin añadir esas protecciones.
