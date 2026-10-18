Video demo de funcionamiento general de la aplicación[Carpeta Drive APPS Moviles](https://drive.google.com/drive/folders/1X_hRW24M0sVChZ18WrmMFjItljCBryjW?usp=sharing)

🔑 Credenciales de Prueba
Residente: residentePrueba1 / Contraseña (Ve solo sus reclamos).

Admin: AdminConsor / Contraseña (Ve todo y gestiona).

📡 Endpoints (Módulo Reclamos)
POST /api/reclamos/ ➔ Crea un reclamo.

GET /api/reclamos/ ➔ Lista reclamos (El residente solo ve los suyos; el admin ve todos).

GET /api/reclamos/{id}/ ➔ Detalle de un reclamo por ID (Valida que el residente solo pueda ver el suyo).

PATCH /api/reclamos/{id}/ ➔ Borrado Administrativo: No se usa DELETE. El admin cambia el estado a "Archivado" conservando el historial.