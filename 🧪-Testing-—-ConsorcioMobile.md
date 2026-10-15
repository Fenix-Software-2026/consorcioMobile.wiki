# 🧪 Testing — ConsorcioMobile

En esta sección se encuentra la documentación correspondiente a las pruebas realizadas sobre **ConsorcioMobile**: diseño y registro de los casos de prueba, estrategia de automatización, procedimiento de ejecución, resultados obtenidos y hallazgos de accesibilidad, siguiendo la estructura definida para el proyecto.

> **Punto de entrada único a la documentación de calidad** del proyecto.

**Equipo:** Fenix Software · **Repositorio:** [Fenix-Software-2026/consorcioMobile](https://github.com/Fenix-Software-2026/consorcioMobile) · **Milestone:** [Sprint 02](https://github.com/Fenix-Software-2026/consorcioMobile/milestones/Sprint%2002)

---

## 1. 🎯 Estrategia de automatización

### 1.1 Pirámide de pruebas

| Capa | Código | Qué se prueba en el proyecto | Herramienta | Mínimo requerido | Cobertura |
|---|---|---|---|---|---|
| Unitaria local (JVM) | `AUT-UNIT-01 … 04` | ViewModels, validadores, mappers y repositorios con dependencias simuladas | JUnit + Mockito · `src/test` | 15 tests | **23 tests** ✅ |
| Integración de red | `AUT-NET-01 … 03` | Consumo de la API: parseo, manejo de errores HTTP y respuestas del servidor, sin red real | MockWebServer (OkHttp) + Retrofit · `src/test` | 5 tests | **7 tests** ✅ |
| API externa (caja negra) | `AUT-API-01 … 03` | Contrato de los endpoints que consume la app | Postman + Newman | 1 colección | **1 colección** ✅ |
| UI instrumentada | `AUT-UI-01 … 03` | Flujos críticos de negocio dentro de la app | Espresso + Screen Objects · `src/androidTest` | 3 flujos críticos | **4 tests en 3 pantallas** ✅ |
| Sistema | `AUT-SYS` | Permisos, notificaciones o interacción con otras aplicaciones | UI Automator | 1 flujo, si la app lo requiere | No aplica ¹ ✅ |
| E2E caja negra | `AUT-E2E-01` | APK instalado tal como lo recibe el usuario | Appium Inspector | Deseable | Opcional |
| Accesibilidad | `ACC-01 … 05` | Pautas de Android y criterios WCAG 2.2 AA en todas las pantallas principales | Accessibility Test Framework + Scanner + TalkBack | Todas las pantallas principales | **3 suites** ✅ |

**Total de tests automatizados: 34** — 30 en capa JVM (23 unitarios + 7 de integración de red) y 4 instrumentados.

> ¹ *ConsorcioMobile no solicita permisos de sistema ni interactúa con otras aplicaciones. La justificación de esta capa está documentada en la Planilla de Test Cases, columnas **¿Automatizable?** y **Justificación**.*

### 1.2 Qué se automatizó y por qué

La decisión sigue el checklist del Plan de Pruebas: **ejecución repetitiva**, **resultado determinista** y **costo de automatizar menor que el de ejecutar manualmente N veces**.

| Capa | Qué se automatizó | Por qué |
|---|---|---|
| Unitaria (JVM) | Formateo de fechas, mapeo Gson de los modelos, validadores de datos y ViewModels con dependencias simuladas | Lógica pura y determinista: se ejecuta en milisegundos, sin dispositivo ni red |
| Integración de red | Contrato de los endpoints de Comunicados y Reclamos (GET, POST, DELETE) y respuestas 200 / 401 / 500 | MockWebServer elimina la dependencia de la red real y permite simular fallos de forma repetible |
| API externa (caja negra) | Flujo de autenticación con validación de status, contrato del cuerpo, `Content-Type` y tiempo de respuesta (SLA < 800 ms) | El contrato se verifica desde afuera, contra el servidor publicado, sin conocer la implementación |
| UI instrumentada | Pantallas principales de Perfil de Usuario y Comunicados, con `AccessibilityChecks` activado en cada ejecución | Detecta regresiones funcionales y de accesibilidad en cada corrida |
| Accesibilidad | Contraste, áreas táctiles ≥ 48 dp, etiquetas de vistas, encabezados y regiones vivas | Criterios objetivos y verificables de forma automática |

### 1.3 Qué no se automatizó y por qué

| Tipo de prueba | Justificación de la decisión |
|---|---|
| Pruebas exploratorias y de usabilidad | Evaluación humana de un solo uso con resultado no determinista — no cumplen el checklist de decisión |
| Pruebas manuales de interfaz de bajo riesgo | El costo de automatizar es mayor que el de ejecutarlas manualmente una única vez |
| Flujo de sistema con UI Automator | La app no solicita permisos ni interactúa con otras aplicaciones — justificado en la Planilla de Test Cases |
| Flujo E2E con Appium | Complemento **deseable** según el Plan de Pruebas; el ciclo completo queda cubierto capa por capa |

---

## 2. ▶️ Cómo ejecutar las pruebas

### 2.1 Requisitos previos

| Requisito | Versión |
|---|---|
| JDK | 17 |
| Android SDK | `compileSdk 33` · `targetSdk 33` · `minSdk 24` |
| Android Studio | Estable (Electric Fox o superior) |
| Emulador o dispositivo físico | API level 24 (Android 7.0) o superior |
| Node.js + Newman | Node 18+ y `npm install -g newman` |
| Backend Django | `127.0.0.1:8000` o API publicada |

### 2.2 Configuración de `local.properties` (sin secretos)

`local.properties` **no se versiona** y nunca debe contener credenciales. La única configuración necesaria es:

```properties
# local.properties — no se commitea
sdk.dir=C\:\\Users\\<usuario>\\AppData\\Local\\Android\\Sdk
API_BASE_URL=http://127.0.0.1:8000/
```

`API_BASE_URL` apunta por defecto al backend local. Las credenciales de acceso y el endpoint público se obtienen de la página **[Credenciales Provisorias](https://github.com/Fenix-Software-2026/consorcioMobile/wiki/Credenciales-Provisorias)** y se ingresan en la app al iniciar sesión: **no se guardan en el repositorio**.

### 2.3 Comandos de Gradle

```bash
# Tests unitarios locales y de integración de red (capa JVM)
./gradlew testDebugUnitTest

# Tests instrumentados: UI y accesibilidad (requiere emulador o dispositivo conectado)
./gradlew connectedDebugAndroidTest

# Análisis estático de calidad
./gradlew lintDebug
```

> En Windows, usá `.\gradlew` en lugar de `./gradlew`.

### 2.4 Comandos de Newman (API en caja negra)

```bash
# Instalación única
npm install -g newman

# Ejecución de la colección de pruebas de API
npx newman run tests/api/login_collection.json
```

### 2.5 Entorno de pruebas

Cuando los tests instrumentados necesiten el backend local, levantá el servidor y publicalo en el dispositivo:

```bash
# Terminal 1 — backend Django
python manage.py runserver 0.0.0.0:8000

# Terminal 2 — túnel hacia el dispositivo o emulador
adb reverse tcp:8000 tcp:8000
```

---

## 3. 📈 Resultados

### 3.1 Resumen de la última ejecución

| Métrica | Resultado |
|---|---|
| Casos de prueba en la Planilla | **41** |
| Casos con resultado **PASS** | **34 — 83 %** |
| Meta definida en el Plan de Pruebas | ≥ 80 % de PASS |
| **Estado de la meta** | ✅ **Cumplida** |
| Tests automatizados en el repositorio | **34** (30 JVM + 4 instrumentados) |

### 3.2 Reportes y evidencias

| Evidencia | Enlace |
|---|---|
| Capturas, salidas de tests y evidencias de ejecución | [Carpeta de evidencias (Drive)](https://drive.google.com/drive/folders/1CbCsYRj5InKljengy2Gpy0T0I4qdnMcJ?usp=sharing) |
| Reporte de tests unitarios y de red (HTML) | `app/build/reports/tests/testDebugUnitTest/index.html` |
| Reporte de tests instrumentados (HTML) | `app/build/reports/androidTests/connected/debug/index.html` |
| Reporte de análisis estático — Lint (HTML) | `app/build/reports/lint-results-debug.html` |

Los reportes HTML se regeneran en cada corrida ejecutando los comandos de la sección 2.3.

---

## 4. ♿ Accesibilidad

### 4.1 Enfoque

Las pautas de accesibilidad de Android y los criterios **WCAG 2.2 AA** se verifican en tres niveles complementarios:

| Nivel | Herramienta | Cobertura |
|---|---|---|
| Automático | Accessibility Test Framework (`espresso-accessibility`) con `AccessibilityChecks` | Todas las pantallas instrumentadas, activado en cada ejecución de la suite |
| Automático | Accessibility Scanner | Auditoría de contraste, tamaños táctiles y jerarquía de vistas |
| Manual | TalkBack | Recorrido con lector de pantalla y anuncio de cambios dinámicos |

### 4.2 Hallazgos reportados

| Issue | Código | Descripción | Pantalla | Estado |
|---|---|---|---|---|
| [#82](https://github.com/Fenix-Software-2026/consorcioMobile/issues/82) | `ACC-01 … ACC-13` | Hallazgos de accesibilidad en el módulo Comunicados | Comunicados (residente y administrador) | 🔵 Abierto |
| [#69](https://github.com/Fenix-Software-2026/consorcioMobile/issues/69) | `ACC-01` | Sugerencia de contraste y área táctil en Mi Perfil | Perfil de Usuario | 🟢 Cerrado |
| [#66](https://github.com/Fenix-Software-2026/consorcioMobile/issues/66) | `ACC-02` | Bajo contraste en el número de reclamos activos | Dashboard Residente | 🔵 Abierto |

Cada hallazgo se reporta con la etiqueta **`accesibilidad`**, indicando la pauta incumplida (criterio WCAG o pauta de Android), la severidad, la pantalla y la evidencia.



## 5. 🔗 Documentación de gestión

### 📄 Plan de Pruebas
[Ver Plan de Pruebas](https://docs.google.com/document/d/1QtoGjFb_0oR1Atorv6cA0-4nTGqrfZT7oI3_OsTdjjI/edit?usp=sharing)

### 📊 Planilla de Test Cases
[Ver Planilla de Test Cases](https://docs.google.com/spreadsheets/d/14Bi7okIsEzivrnn5_JF3R5wQPkPLw92A/edit?usp=sharing&ouid=109868399550126916518&rtpof=true&sd=true)

Incluye la clasificación por **Tipo de testing**, **Capa**, **¿Automatizable?**, **Justificación**, **Herramienta** e **ID del test automatizado**.

### 🗺️ Matriz de Trazabilidad de Requisitos
[Ver Matriz de Trazabilidad](https://docs.google.com/spreadsheets/d/14Bi7okIsEzivrnn5_JF3R5wQPkPLw92A/edit?usp=sharing&ouid=109868399550126916518&rtpof=true&sd=true) — hoja **Matriz de Trazabilidad**: Historia de Usuario → Caso de prueba → Test automatizado (`Clase#método`) → Resultado de la última ejecución → Bug asociado.

### 📋 Tablero Kanban
[Ver Tablero](https://github.com/orgs/Fenix-Software-2026/projects/2)

Columnas: **Product Backlog → To Do → In Progress → Testing (QA) → Done**. Cada bug queda asignado a un integrante y su estado en el tablero refleja el avance real de la corrección y la verificación.

### 🐞 Reporte de Bugs

| ID | Módulo | Título | Reporte |
|---|---|---|---|
| BUG-ALT-01 | Alta de Residentes | Email duplicado en alta de residentes | [Ver reporte](https://docs.google.com/document/d/1RmhNqFNWR_ovwVlz_oX2iJQfsHPlE79ziwd0pAppUnE/edit?usp=sharing) |
| BUG-PER-01 | Perfil de Usuario | Mensaje engañoso: el usuario no puede cambiar su contraseña y no sabe por qué; sin pérdida de datos | [Ver reporte](https://docs.google.com/document/d/1zyxbAHOVLPeVITZxu0rh962dehSFY4FQ2jNIvqp8Ij8/edit?usp=sharing) |
| `ACC-01 … ACC-13` | Comunicados | Hallazgos de accesibilidad en el módulo Comunicados | [Issue #82](https://github.com/Fenix-Software-2026/consorcioMobile/issues/82) |

---

*Página mantenida por el equipo de **Fenix Software**.*