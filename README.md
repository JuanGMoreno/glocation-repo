# GLocation Prueba Técnica

Proyecto de prueba técnica para GLocation. Proyecto dockerizado que incluye **frontend**, **backend** y **base de datos PostgreSQL**.

---

## 📂 Estructura del Proyecto

```
glocation-prueba/
├─ backend/
│  ├─ src/
│  ├─ package.json
│  └─ Dockerfile
├─ frontend/
│  ├─ src/
│  ├─ package.json
│  └─ Dockerfile
├─ docker-compose.yml
└─ README.md
```

---

## ⚡ Tecnologías Usadas

- **Frontend:** React + VIte + Chakra UI
- **Backend:** Node.js + Express  
- **Base de Datos:** PostgreSQL  
- **Contenerización:** Docker + Docker Compose  
- **ORM:** Sequelize  

---

## 🚀 Instalación y Ejecución

1. Clonar el repositorio:

```bash
git clone https://github.com/JuanGMoreno/glocation-repo.git
cd glocation-prueba
```

2. Construir y levantar los contenedores:

```bash
docker-compose up --build
```

3. Acceder a la aplicación:

- **Frontend:** `http://localhost:5173`  
- **Backend:** `http://localhost:3000` (API REST)

---

## 📝 Decisiones Técnicas

- Se utilizó **Docker Compose** para levantar todos los servicios con un solo comando (`frontend`, `backend` y `PostgreSQL`).  
- Se implementó **reintento de conexión** en Sequelize para evitar errores si la base de datos tarda en iniciar.  
- La base de datos se inicializa automáticamente con la creación de la tabla `proyectos` si no existe.  
- **Frontend y Backend separados en contenedores**, permitiendo escalabilidad y facilidad de mantenimiento.  
- Se utilizó **React con Chakra UI** en el frontend para acelerar el desarrollo de interfaces, aprovechando sus componentes preconstruidos y diseño responsivo.  
- Se eligió **Express.js** en el backend por su simplicidad, flexibilidad y amplia adopción en la comunidad, facilitando la creación de APIs REST eficientes.

---

## 📡 Ejemplos de Peticiones/Respuestas a la API

### Obtener todos los proyectos

**Endpoint:** `GET /proyectos`  
**Descripción:** Obtiene la lista de todos los proyectos registrados en la base de datos.

**Ejemplo de petición:**

```http
GET http://localhost:3000/proyectos
```

**Ejemplo de respuesta:**

```json
[
  {
    "id": 1,
    "nombre": "Proyecto Prueba",
    "descripcion": "Descripción del proyecto",
    "estado": "activo",
    "fecha_inicio": "2025-10-20T00:00:00.000Z",
    "fecha_fin": "2025-12-31T00:00:00.000Z"
  },
  {
    "id": 2,
    "nombre": "Otro Proyecto",
    "descripcion": "Descripción de otro proyecto",
    "estado": "inactivo",
    "fecha_inicio": "2025-01-01T00:00:00.000Z",
    "fecha_fin": "2025-06-30T00:00:00.000Z"
  }
]
```

---

### Crear un nuevo proyecto

**Endpoint:** `POST /proyectos`  
**Descripción:** Crea un nuevo proyecto en la base de datos.

**Ejemplo de petición:**

```http
POST http://localhost:3000/proyectos
Content-Type: application/json

{
  "nombre": "Proyecto de  administracion de empresas",
  "descripcion": "En este proyecto se plantea el desarrollo de un menu para un restaurante buscando mejorar la visibildiad digital y la experiecia de los usuarios",
  "estado": "bloqueo",
  "fecha_inicio": "2025-10-18",
  "fecha_fin": "2025-11-05"
}
```

**Ejemplo de respuesta:**

```json
{
  "message": "Proyecto creado exitosamente",
  "project": {
    "id": 2,
    "nombre": "Proyecto de  administracion de empresas",
    "descripcion": "En este proyecto se plantea el desarrollo de un menu para un restaurante buscando mejorar la visibildiad digital y la experiecia de los usuarios",
    "estado": "bloqueo",
    "fecha_inicio": "2025-10-18T00:00:00.000Z",
    "fecha_fin": "2025-11-05T00:00:00.000Z"
  }
}
```

---

## 🖼️ Evidencias visuales

**Interfaz Desktop:**

![Desktop](ruta/a/captura-desktop.png)

**Interfaz Móvil:**

![Móvil](ruta/a/captura-movil.png)
