# GLocation | Gestor de proyectos — prueba técnica

Aplicación full-stack desarrollada como prueba técnica para registrar proyectos, consultar su distribución por estado y generar un resumen de sus descripciones con la API de Gemini. El repositorio separa frontend, API y PostgreSQL en servicios de Docker Compose.

## Vista previa

![Vista de escritorio de GLocation](evidencias-visuales/desktop/Captura%20de%20pantalla%202025-10-20%20020509.png)

El repositorio incluye más [capturas de escritorio](evidencias-visuales/desktop/) y [capturas móviles](evidencias-visuales/movil/).

## Funcionalidades

- Crear, listar, editar y eliminar proyectos con nombre, descripción, estado y fechas.
- Consultar gráficos de cantidad de proyectos por estado.
- Solicitar un resumen de las descripciones a Gemini desde la sección de análisis.
- Explorar la documentación de la API en Swagger UI.

## Tecnologías y estructura

- **Frontend:** React 19, TypeScript, Vite 7, Chakra UI y Recharts.
- **Backend:** Node.js, Express 5, Sequelize y `@google/genai`.
- **Datos y entorno:** PostgreSQL 15, Docker y Docker Compose.

```text
frontend/src/            Vistas, formularios, gráficos y análisis
backend/src/routes/      Rutas HTTP de proyectos y analítica
backend/src/controllers/ Lógica de los endpoints
backend/src/models/      Modelo de proyecto en Sequelize
docker-compose.yml       API, frontend y base de datos
evidencias-visuales/     Capturas de la interfaz
```

## Ejecutar en local

Necesitas Docker con el plugin Compose y una clave de la API de Gemini para el módulo de análisis. **No incluyas claves reales en el repositorio.**

```bash
git clone https://github.com/JuanGMoreno/glocation-repo.git
cd glocation-repo
```

El archivo `docker-compose.yml` requiere `backend/.env`, que no está versionado. Créalo con valores compatibles con la base de datos de desarrollo definida en Compose:

```env
DB_HOST=db
DB_NAME=prueba-tecnica
DB_USER=postgres
DB_PASSWORD=admin
GOOGLE_API_KEY=tu_clave_de_desarrollo
```

Estos valores de PostgreSQL corresponden **solo al entorno local de ejemplo**. Ajusta las credenciales antes de cualquier despliegue real. La aplicación usa `GOOGLE_API_KEY` en el servidor mediante el SDK de Google; nunca debe exponerse en el frontend.

```bash
docker compose up --build
```

- Interfaz: [http://localhost:5173](http://localhost:5173)
- API: [http://localhost:3000/proyectos](http://localhost:3000/proyectos)
- Swagger UI: [http://localhost:3000/api-docs](http://localhost:3000/api-docs)

La interfaz consume la API en `localhost:3000`; esta configuración está orientada a ejecución local. No hay una demo pública asociada a este repositorio.

## Endpoints principales

| Método | Ruta | Uso |
| --- | --- | --- |
| `GET` | `/proyectos` | Lista los proyectos |
| `POST` | `/proyectos` | Crea un proyecto |
| `PUT` | `/proyectos/:id` | Actualiza un proyecto |
| `DELETE` | `/proyectos/:id` | Elimina un proyecto |
| `GET` | `/graficos` | Devuelve cantidades por estado |
| `GET` | `/analisis` | Resume descripciones con Gemini |

La ruta de análisis requiere proyectos guardados y una clave válida de Google; si no hay proyectos, responde con un error de recurso no encontrado.
