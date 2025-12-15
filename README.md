# Backend — Todo-List

Este README describe cómo ejecutar y desplegar el backend del proyecto Todo-List.

Requisitos
- Python 3.8+
- pip

Instalación (Windows PowerShell)
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Ejecución local
```powershell
# activar el entorno si no está activo
.\.venv\Scripts\Activate.ps1
# ejecutar la app (ajusta según tu framework)
python app.py
```

Variables de entorno
- Si usas `.env`, copia `.env.example` a `.env` y modifica según sea necesario.
- (Opcional) `DATABASE_URL` para usar otra BD que no sea SQLite.

Estructura relevante
- `app.py` — punto de entrada / servidor
- `db.py` — funciones de acceso a la base de datos
- `requirements.txt` — dependencias
- `script.sql` — script SQL (puede usarse para inicializar la BD)

Endpoints (ejemplo)
- `GET /api/tasks` — obtener todas las tareas
- `POST /api/tasks` — crear tarea
- `PUT /api/tasks/<id>` — actualizar tarea
- `DELETE /api/tasks/<id>` — eliminar tarea
- `GET /api/health` — salud del servicio

Despliegue
- Render / Heroku / Railway: sube la carpeta `backend`, configura el `start` o `command` (por ejemplo `gunicorn app:app` o `python app.py`) y variables de entorno.
- Asegúrate de exponer el puerto correcto (usualmente `PORT` proporcionado por la plataforma).

CORS
- Si vas a consumir la API desde el frontend en otro dominio, verifica que CORS esté habilitado en `app.py`.

Base de datos (SQLite)
- Por defecto se crea un archivo `tasks.db` en `backend/` (según la implementación actual).
- Si quieres usar otra BD, configura `DATABASE_URL` y adapta `db.py`.

Soporte
- Si quieres, puedo:
  - Añadir un `Procfile` o configuración específica para Heroku/Render.
  - Crear un archivo `.env.example` con las variables necesarias.
  - Automatizar la inicialización de la BD (`script.sql`) desde `app.py`.

---
Generado automáticamente. Puedo adaptar el contenido si necesitas más información específica del framework/infra.