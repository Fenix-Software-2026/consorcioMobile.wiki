

# 🚀 Navegación del Proyecto

## 📋 Gestión del Sprint
---
* [🎯 Sprint Planning]() — *Objetivos y compromisos*


**Participantes:** Product Owner, Scrum Master y equipo completo.

**Notas**

**Objetivos y Compromisos por Módulo**

*  Módulo Login: Dejar listo el flujo de autenticación seguro mediante JWT. 

*  Módulo Comunicados: Permitir a la administración crear y difundir avisos al consorcio. 

*  Módulo Reclamos: Lograr que los residentes registren sus quejas y la administración las gestione.

*  Módulo Perfil: Permitir a los usuarios modificar y visualizar sus datos personales.

*  Módulo Contactarnos: Habilitar los canales directos de soporte en la app.

*  Revisión del Backlog: Analizamos los requisitos funcionales de nuestra App de Consorcio (Login, Reclamos, Comunicados, Perfil, etc.).

* Estimación: Calculamos el esfuerzo de cada tarea para no sobrecargarnos.

* Compromiso: Cada integrante se adueña de las tareas de su módulo.

---
* [🌅 Daily Scrum]() — *Sincronización diaria e impedimentos*

**Sprint 1*

2026-09-06 16:49 GMT-3 | Daily

**Participantes:**

- Equipo completo
- Scrum Master

**Notas**
* Equipo de Desarrollo y Módulos Asignados: Cada integrante revisa el avance diario según su módulo específico:

* Nahuel Cufre: Módulo Login (RF03, RF04).

* Gerardo Catalas: Módulo Contactarnos (RF13).

* Gastón Alonso: Módulo Perfil de Usuario (RF12).

* Joaquín Romero & Nicolás Calmucci: Módulo Dashboard / Residente (RF11).

* Iván Moreno: Módulo Comunicados (RF09, RF10).

* Verónica Vargas: Módulo Reclamos (RF05, RF06, RF07, RF08).

* Identificación de impedimentos: Se detectan bloqueos técnicos relacionados con el entorno de desarrollo Android (compatibilidad con compileSdk 34, uso de vistas XML en lugar de Compose, manejo de tokens JWT provistos por el backend Django/DRF, y validaciones de unicidad de email o de unidades funcionales 1 a 1).

---

**Sprint 2**

2026-10-06 15:49 GMT-3 | Daily

**Participantes:**

- Equipo completo
- Docente: Mario
- Scrum Master

**Notas:**

- Se realizó una videollamada de consulta con el profesor Mario para revisar específicamente el funcionamiento del **registro de usuarios** dentro del proyecto.
- Se mostró la aplicación web levantada para revisar las diferentes funcionalidades implementadas y comprender la **lógica del negocio**.
- El profesor Mario propuso diferentes alternativas para llevar a cabo el registro de usuarios.
- Se destacó la importancia de dejar explícitamente documentado en el **README** cómo se realiza el registro. En caso de que el usuario sea registrado previamente por un administrador, se debe aclarar este funcionamiento.
- Se recomendó realizar una **evidencia en formato video** que permita demostrar el funcionamiento del registro desde la web, ya que el registro forma parte de los requisitos de la cátedra relacionados con el CRUD y debe quedar claramente evidenciado.
- Se propuso agregar un **apartado específico para los docentes que realizan la corrección**, donde se incluyan todas las indicaciones necesarias para instalar, configurar y ejecutar la aplicación.
- En el README se debe explicar **cómo utilizar la aplicación**, buscando comunicar el funcionamiento de la misma de una manera similar a cómo se presentaría o vendería el producto a un cliente.
- Se remarcó que el objetivo principal es **informar, comunicar y evidenciar** de qué manera se encuentra implementada la funcionalidad de registro dentro del proyecto.
- El profesor mostró un ejemplo de README, tomando como referencia inicialmente el **flujo de navegación de la aplicación** y posteriormente incorporando la información específica relacionada con el proyecto.
- Se realizó una revisión general de las diferentes vistas de la aplicación y se brindaron sugerencias sobre posibles mejoras y funcionalidades a considerar.
- Entre las sugerencias mencionadas se encuentra la posibilidad de implementar la funcionalidad de **recuperación de contraseña**.
- También se recomendó evaluar el manejo de la **sesión desde el backend**, evitando almacenar información innecesaria en el teléfono y permitiendo mantener los datos actualizados.


**Tareas / puntos a considerar:**

- Documentar claramente en el README cómo funciona el registro de usuarios.
- Generar evidencia en video del funcionamiento del registro desde la aplicación web.
- Crear un apartado del README destinado a los docentes/correctores, con instrucciones para ejecutar y utilizar la aplicación.
- Documentar el flujo de navegación y uso general de la aplicación.
- Evaluar la implementación de recuperación de contraseña.
- Revisar el manejo de sesiones desde el backend para mantener la información actualizada y reducir el almacenamiento de datos en el dispositivo.


---
* [👁️ Sprint Review](Sprint-Review) — *Demostración y feedback de producto*

2026-10-06 15:49 GMT-3 | Review

**Participantes:**

- Equipo completo
- Scrum Master

**Notas:**

**Demostración y feedback de producto:**

* Demostración de Funcionalidades (App Android Nativa): Se presenta a los evaluadores el funcionamiento de la app desarrollada en Java (JDK 17) conectada a la API REST (Django + MySQL):

* Inicio de sesión con autenticación JWT y control de acceso por roles (Administrador vs. Residente).

* Pantallas del Administrador: alta de residentes vinculados a una unidad funcional (piso y departamento) (RF02), publicación de comunicados urgentes o regulares (RF09), y gestión y actualización de estados de reclamos (Pendiente ➔ En Proceso ➔ Resuelto ➔ Archivado) (RF08).

* Pantallas del Residente: dashboard simplificado, creación de reclamos con categoría y descripción (RF05), visualización de comunicados en el feed (RF10), cambio de contraseña en el perfil (RF12) y pantalla estática de contacto (RF13).

* Feedback: Se evalúa el cumplimiento de los Requerimientos No Funcionales de usabilidad (RNF02, RNF04) y compatibilidad (RNF01), asegurando una interfaz intuitiva para usuarios sin conocimientos técnicos previos.
---

* [🔄 Sprint Retrospective](Sprint-Retrospective) — *Planes de acción y mejora continua*

2026-10-13 15:49 GMT-3 | Retro

**Participantes:**

- Equipo completo
- Scrum Master

**Notas:**

**Planes de acción y mejora continua:**

* Evaluación del proceso: El equipo analiza el trabajo realizado sobre el repositorio nuevo dedicado exclusivamente al cliente Android (manteniendo separado el frontend web en Angular del repositorio original).

* Planes de acción: Se definen mejoras en la organización del código Java, manejo de errores de red en las peticiones HTTP al backend, y la correcta aplicación del hashing de contraseñas y la trazabilidad de auditoría en acciones críticas (RNF03, RNF05).
---






