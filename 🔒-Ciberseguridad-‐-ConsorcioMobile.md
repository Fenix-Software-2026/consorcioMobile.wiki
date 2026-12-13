<html>
<body>
<!--StartFragment--><h1><span>🔒 Ciberseguridad – ConsorcioMobile</span></h1><h2><span>1. Objetivo</span></h2><p><span>Esta sección documenta las medidas de seguridad implementadas en ConsorcioMobile, los controles aplicados para proteger la información de los usuarios y las pruebas realizadas para verificar el comportamiento seguro del backend.</span></p><p><span>El objetivo es proteger la confidencialidad, integridad y disponibilidad de la información, restringiendo el acceso a los recursos según la autenticación y los permisos de cada usuario.</span></p><h2><span>2. Plan de seguridad</span></h2><p><span>Se elaboró un Plan de Seguridad para identificar riesgos, analizar vulnerabilidades y definir medidas preventivas y correctivas.</span></p><p><span>📄 </span><a href="https://docs.google.com/document/d/1AuuH7fy_7drxG3xANCfItAe9BFqHdnx0/edit?usp=sharing"><strong><span>Consultar Plan de Seguridad del Proyecto Integrador</span></strong></a></p><p><span>El documento contempla:</span></p><ul><li><p><span>Clasificación de la información.</span></p></li><li><p><span>Principios de confidencialidad, integridad y disponibilidad.</span></p></li><li><p><span>Análisis de vulnerabilidades del backend.</span></p></li><li><p><span>Identificación de riesgos según OWASP.</span></p></li><li><p><span>Medidas de mitigación.</span></p></li><li><p><span>Autenticación mediante JWT y control de permisos.</span></p></li><li><p><span>Planificación de auditorías periódicas.</span></p></li></ul><h2><span>3. Controles de seguridad implementados</span></h2>
Control | Descripción
-- | --
Autenticación JWT | Verificación de identidad para acceder a los recursos protegidos.
Control de roles | Diferenciación de permisos entre administradores y residentes.
Protección de reclamos | Los residentes solo pueden consultar los reclamos correspondientes a su unidad.
Validación del backend | Verificación de los datos recibidos por la API.
Protección de credenciales | Uso de variables de entorno para configuraciones sensibles.
Logs de seguridad | Registro de eventos relevantes de autenticación y acciones sensibles.
Restricción de operaciones | Control de las acciones permitidas según el rol del usuario.

<p><span>Los resultados se documentan en los registros de testing del proyecto.</span></p><h3><span>4.3 Análisis automatizado con OWASP ZAP</span></h3><p><span>Se ejecutó un análisis automatizado mediante OWASP ZAP sobre el entorno de producción.</span></p><p><span>El análisis se realizó sin proporcionar credenciales de autenticación, por lo que su alcance quedó limitado a los recursos accesibles sin iniciar sesión y a las pruebas que la herramienta pudo ejecutar en esas condiciones.</span></p><p><span>Según el reporte obtenido, no se identificaron vulnerabilidades clasificadas como altas, medias o bajas dentro del alcance analizado.</span></p><p><span>📄 </span><a href="https://github.com/user-attachments/files/33644399/ConsorcioApp-ZAP-Report-.pdf"><strong><span>Consultar reporte de OWASP ZAP</span></strong></a></p><p><strong><span>Limitación:</span></strong><span> este análisis no representa una evaluación completa de los endpoints protegidos ni de las operaciones disponibles para administradores y residentes. Para ampliar la cobertura, sería necesario realizar pruebas autenticadas con credenciales de prueba y revisar los permisos de cada rol.</span></p><h2><span>5. Evidencia audiovisual</span></h2><p><span>Se registró una demostración de las correcciones realizadas a partir de las devoluciones recibidas durante el sprint.</span></p><p><span>🎥 </span><a href="https://drive.google.com/drive/folders/1-w6lIuWGUBChFaYHbpYoCY91phRgKnr8?usp=sharing"><strong><span>Video demostrativo – Correcciones de Ciberseguridad</span></strong></a></p><h2><span>6. Planificación de auditorías</span></h2><p><span>Se propone realizar revisiones periódicas y rotativas entre los integrantes del equipo.</span></p><p><span>Las auditorías contemplarán:</span></p><ul><li><p><span>Autenticación y validación de tokens.</span></p></li><li><p><span>Permisos de administradores y residentes.</span></p></li><li><p><span>Protección de datos y acceso a recursos.</span></p></li><li><p><span>Configuración del entorno y protección de credenciales.</span></p></li><li><p><span>Dependencias y vulnerabilidades conocidas.</span></p></li><li><p><span>Registros de seguridad y acciones administrativas.</span></p></li></ul><p><span>Cada revisión deberá documentar responsable, fecha, pruebas ejecutadas, resultados y acciones correctivas.</span></p><h2><span>7. Mejora continua</span></h2><p><span>La seguridad del proyecto se considera un proceso continuo. Ante cada modificación relevante del backend, de los permisos o de la autenticación, se deberán repetir las pruebas correspondientes.</span></p><p><span>Los hallazgos detectados se registrarán como incidencias en el repositorio, asignando responsables y verificando posteriormente las correcciones.</span></p><!--EndFragment-->
</body>
</html># 🔒 Ciberseguridad – ConsorcioMobile

## 1. Objetivo

Esta sección documenta las medidas de seguridad implementadas en ConsorcioMobile, los controles aplicados para proteger la información de los usuarios y las pruebas realizadas para verificar el comportamiento seguro del backend.

El objetivo es proteger la confidencialidad, integridad y disponibilidad de la información, restringiendo el acceso a los recursos según la autenticación y los permisos de cada usuario.

## 2. Plan de seguridad

Se elaboró un Plan de Seguridad para identificar riesgos, analizar vulnerabilidades y definir medidas preventivas y correctivas.

📄 **[[Consultar Plan de Seguridad del Proyecto Integrador](https://docs.google.com/document/d/1AuuH7fy_7drxG3xANCfItAe9BFqHdnx0/edit?usp=sharing)](https://docs.google.com/document/d/1AuuH7fy_7drxG3xANCfItAe9BFqHdnx0/edit?usp=sharing)**

El documento contempla:

- Clasificación de la información.
- Principios de confidencialidad, integridad y disponibilidad.
- Análisis de vulnerabilidades del backend.
- Identificación de riesgos según OWASP.
- Medidas de mitigación.
- Autenticación mediante JWT y control de permisos.
- Planificación de auditorías periódicas.

## 3. Controles de seguridad implementados

| Control | Descripción |
|---|---|
| Autenticación JWT | Verificación de identidad para acceder a los recursos protegidos. |
| Control de roles | Diferenciación de permisos entre administradores y residentes. |
| Protección de reclamos | Los residentes solo pueden consultar los reclamos correspondientes a su unidad. |
| Validación del backend | Verificación de los datos recibidos por la API. |
| Protección de credenciales | Uso de variables de entorno para configuraciones sensibles. |
| Logs de seguridad | Registro de eventos relevantes de autenticación y acciones sensibles. |
| Restricción de operaciones | Control de las acciones permitidas según el rol del usuario. |

## 4. Evidencias de seguridad

### 4.1 Registro de eventos y logs de seguridad

Se implementó un mecanismo de registro de eventos de seguridad en el backend para facilitar el seguimiento de actividades relevantes y detectar posibles comportamientos anómalos.

Se registran eventos como:

- Inicios de sesión exitosos y fallidos.
- Intentos de acceso no autorizado.
- Operaciones sensibles realizadas por usuarios.
- Cambios relevantes en los recursos del sistema.

**Evidencia:**

<img width="350" height="200" alt="LOGS-Comunicados" src="https://github.com/user-attachments/assets/cc7f0c87-4b36-41bb-a43f-c0d7aef70df4" />

<img width="350" height="200" alt="LOGS-LOGIN" src="https://github.com/user-attachments/assets/e6c48aa3-361e-44e9-b0ba-ccc37aefa3a9" />

<img width="350" height="200" alt="LOG-reclamo_Creado" src="https://github.com/user-attachments/assets/03835eff-cf3e-4b48-bf5d-3011b1729d94" />

<img width="350" height="200" alt="LOG-LoginExitoso" src="https://github.com/user-attachments/assets/f733878c-e5f9-4c2a-8405-ae04b8af75c3" />

<img width="828" height="280" alt="LOG-CambioContraseña" src="https://github.com/user-attachments/assets/5f601d49-2e8b-48a6-a80a-890967bbaaa3" />



Las capturas deben mostrar el tipo de evento registrado y su resultado, sin exponer contraseñas, tokens, direcciones de correo personales ni otros datos sensibles.

### 4.2 Pruebas de autenticación y autorización

Se realizaron pruebas para verificar que la API respete los permisos establecidos.

| Escenario | Resultado esperado |
|---|---|
| Acceso sin autenticación | HTTP 401 |
| Residente consulta un reclamo ajeno | HTTP 404 |
| Administrador intenta crear un reclamo | HTTP 403 |
| Residente intenta modificar el estado de un reclamo | HTTP 403 |
| Administrador consulta los reclamos | HTTP 200 |

Los resultados se documentan en los registros de testing del proyecto.

### 4.3 Análisis automatizado con OWASP ZAP

Se ejecutó un análisis automatizado mediante OWASP ZAP sobre el entorno de producción.

El análisis se realizó sin proporcionar credenciales de autenticación, por lo que su alcance quedó limitado a los recursos accesibles sin iniciar sesión y a las pruebas que la herramienta pudo ejecutar en esas condiciones.

Según el reporte obtenido, no se identificaron vulnerabilidades clasificadas como altas, medias o bajas dentro del alcance analizado.

📄 **[[Consultar reporte de OWASP ZAP](https://github.com/user-attachments/files/33644399/ConsorcioApp-ZAP-Report-.pdf)](https://github.com/user-attachments/files/33644399/ConsorcioApp-ZAP-Report-.pdf)**

**Limitación:** este análisis no representa una evaluación completa de los endpoints protegidos ni de las operaciones disponibles para administradores y residentes. Para ampliar la cobertura, sería necesario realizar pruebas autenticadas con credenciales de prueba y revisar los permisos de cada rol.

## 5. Evidencia audiovisual

Se registró una demostración de las correcciones realizadas a partir de las devoluciones recibidas durante el sprint.

🎥 **[[Video demostrativo – Correcciones de Ciberseguridad](https://drive.google.com/drive/folders/1-w6lIuWGUBChFaYHbpYoCY91phRgKnr8?usp=sharing)](https://drive.google.com/drive/folders/1-w6lIuWGUBChFaYHbpYoCY91phRgKnr8?usp=sharing)**

## 6. Planificación de auditorías

Se propone realizar revisiones periódicas y rotativas entre los integrantes del equipo.

Las auditorías contemplarán:

- Autenticación y validación de tokens.
- Permisos de administradores y residentes.
- Protección de datos y acceso a recursos.
- Configuración del entorno y protección de credenciales.
- Dependencias y vulnerabilidades conocidas.
- Registros de seguridad y acciones administrativas.

Cada revisión deberá documentar responsable, fecha, pruebas ejecutadas, resultados y acciones correctivas.

## 7. Mejora continua

La seguridad del proyecto se considera un proceso continuo. Ante cada modificación relevante del backend, de los permisos o de la autenticación, se deberán repetir las pruebas correspondientes.

Los hallazgos detectados se registrarán como incidencias en el repositorio, asignando responsables y verificando posteriormente las correcciones.