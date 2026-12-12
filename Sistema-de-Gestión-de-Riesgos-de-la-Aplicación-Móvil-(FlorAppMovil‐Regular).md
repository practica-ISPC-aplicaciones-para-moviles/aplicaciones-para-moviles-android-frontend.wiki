# Sistema de Gestión de Riesgos de la Aplicación Móvil (FlorAppMovil)

Este documento define la estructura de gobierno de ciberseguridad, monitoreo, auditoría y asignación de responsabilidades para mantener la confidencialidad, integridad y disponibilidad del ecosistema FlorApp (Android + Django REST Framework).

---

## 1. Actualización de las Políticas de Seguridad

Las políticas definidas en el Sprint 1 se actualizan formalmente en función de las implementaciones técnicas reales efectuadas y verificadas por el equipo antes del cierre de producción.

| ID Política | Política de Seguridad | Frecuencia de Revisión | Responsable(s) | Mecanismo de Control / Auditoría |
| :--- | :--- | :--- | :--- | :--- |
| **POL-SEC-01** | **Gestión de Credenciales y Secretos:** Prohibido el *hardcodeo* de claves, `SECRET_KEY` o IPs fijas. Manejo vía variables de entorno (`.env` en Django y `local.properties` en Android excluidos en `.gitignore`). | En cada Pull Request | Eric Heredia / Kiara Fernandez / Darío Bosque | Revisión de código (*Code Review*) antes de mergear a `develop` y validación de `os.getenv()`. *(Casos asociados: `TC-SEC-04`)* |
| **POL-SEC-02** | **Autenticación Fuerte vía JWT:** Expiración de *Access Tokens* y *Refresh Tokens*. Almacenamiento cifrado en cliente mediante `EncryptedSharedPreferences` (`AES256_GCM` / `AES256_SIV`). | Por Sprint | Carlos Balbastro / Darío Bosque | Auditoría de peticiones HTTP con tokens vencidos o manipulados y pruebas de ciclo de vida de sesión. *(Casos asociados: `TC-LOG-01`, `TC-LOG-02`, `TC-SEC-04`, `TC-SEC-05`, `TC-SEC-06`, `TC-SEC-07`, `AUT-ESP-01`)* |
| **POL-SEC-03** | **Políticas Globales de Permisos y Endpoints:** Denegación por defecto (`IsAuthenticated` global en DRF), permitiendo canales públicos controlados (`AllowAny`) solo para login, registro, contacto público y la galería general de flora. | Por Release | Ignacio Bentivoglio / Florencia Lorenzati / Darío Bosque | Validación automatizada de accesos públicos/privados mediante Newman CLI y `APITestCase`. *(Casos asociados: `TC-SEC-PUB-01`, `TC-SEC-PUB-02`, `TC-SEC-ROL-01`, `TC-SEC-ROL-02`, `AUT-BACK-01`)* |
| **POL-SEC-04** | **Protección de Datos y Anti-IDOR:** Validación estricta de propiedad sobre los recursos (`obj.usuario == request.user` o rol Administrador). Un docente no puede modificar ni eliminar recursos de terceros. | Por Sprint | Florencia Lorenzati / Darío Bosque | Verificación de permisos por ID de objeto mediante pruebas con Postman, Newman y `APITestCase`. *(Casos asociados: `TC-SEC-01`, `TC-SEC-02`, `AUT-BACK-01`)* |
| **POL-SEC-05** | **Almacenamiento Seguro de Claves:** Hash nativo de Django (`PBKDF2`). Prohibido guardar o transmitir contraseñas en texto plano. | Por Release | Darío Bosque | Verificación de hashes en tablas de base de datos, validación con `check_password` y eliminación de vistas residuales sin cifrado. *(Casos asociados: `TC-LOG-02`)* |
| **POL-SEC-06** | **Registros de Auditoría:** Monitoreo estructurado de intentos de acceso denegado (`401`/`403`) y fallos de autenticación en `security.log` con marca de tiempo e IP (`REMOTE_ADDR`). | Semanal o antes de cada entrega | Eric Heredia / Darío Bosque | Inspección de `security.log` (excluido de Git) verificando trazabilidad sin exponer credenciales. *(Casos asociados: `TC-LOG-02`, `TC-SEC-05`, `AUT-BACK-01`)* |
| **POL-SEC-07** | **Seguridad de Tráfico de Red y Carga Multimedia:** Tráfico HTTPS obligatorio en producción (`cleartextTrafficPermitted="false"`) y validación de integridad, peso (`<= 5 MB`) y firma real de imágenes con `Pillow` y `uuid4`. | Por Release | Darío Bosque / Eric Heredia | Verificación de `network_security_config.xml` por variantes (`debug`/`main`) y pruebas `multipart/form-data` en `/api/flora/imagenes/subir/`. *(Casos asociados: `TC-SEC-IMG-01`)* |

---

## 2. Interrelación: Requerimientos de Usuario vs. Buenas Prácticas de Ciberseguridad

### A. Requerimientos Explícitos del Usuario (Visibles)
- **Ingreso y Registro de Usuario:** Formulario visible para acceder a la cuenta.
- **Cierre de Sesión:** Botón o modal de confirmación para salir de la aplicación de forma segura.
- **Modo Invitado:** Opción para explorar el catálogo público de flora sin autenticarse inmediatamente.

### B. Políticas de Ciberseguridad Transparentes al Usuario (Buenas Prácticas Profesionales)
- **Limpieza de Tokens al Cerrar Sesión:** La app elimina las credenciales locales de `EncryptedSharedPreferences` mediante `.remove()` y `.commit()` en `SessionManager.cerrarSesion()` al confirmar el cierre de sesión, previniendo accesos no autorizados en el dispositivo físico.
- **Hash No Reversible de Claves:** El sistema aplica `PBKDF2` y `check_password` de Django de forma transparente para que las contraseñas permanezcan cifradas e ilegibles en la base de datos.
- **Control Global de Permisos (Anti-IDOR):** El backend valida en cada petición HTTP que el usuario autenticado sea el dueño legítimo del recurso antes de devolver o modificar información.

---

## 3. Interrelación Ciberseguridad y Proyecto

Las medidas de seguridad implementadas protegen directamente los requerimientos funcionales del sistema bajo estándares profesionales (OWASP Mobile & API Security):

- **Requerimiento (Gestión y Edición de Fichas de Plantas / REQNF-05):** Protegido mediante la política **POL-SEC-04 (Anti-IDOR)** y validado mediante los casos de prueba `TC-SEC-01`, `TC-SEC-02` y `AUT-BACK-01`.
  - *Implementación real:* El backend valida mediante `_obtener_especie_permitida` y los controles de propiedad en `EspecieDetalle` e `ImagenEspecieDetalle` que el ID del usuario autenticado corresponda al dueño legítimo del recurso (o tenga rol Administrador) antes de entregar datos o permitir `PUT` / `DELETE`, respondiendo con `403 Forbidden` y registrando el evento en `security.log`. *(Para mayor detalle técnico, ver el informe completo de [Blindaje de Endpoints, Autenticación JWT y Control de Acceso IDOR](https://docs.google.com/document/d/1JX-QbNFHlXS3Ru_AYajgagr94iS68Xlg_lRLdXmDo08/edit?tab=t.0#heading=h.qg6z41l1mc0j)).*
- **Requerimiento (Configuración y Despliegue del Servidor y Cliente Móvil):** Protegido mediante la política **POL-SEC-01 (Gestión de Secretos)** y validado con `TC-SEC-04`.
  - *Implementación real:* Lectura obligatoria de `SECRET_KEY`, credenciales de base de datos y modo `DEBUG` mediante `os.getenv()` en `settings.py`, e inyección dinámica de la URL del servidor en Android desde `local.properties` mediante `BuildConfig.BASE_URL`.

---

## 4. Interrelación Ciberseguridad y Programación

### Fundamentación técnica de autenticación, autorización y control de acceso (JWT & Anti-IDOR)

1. **Protocolo y Librería:** Se implementó `djangorestframework-simplejwt` sobre Django REST Framework mediante un serializador personalizado (`CustomTokenObtainPairSerializer`) para procesar credenciales por correo electrónico (`email`) y contraseña contra el modelo de usuario propio, acompañado de una clase de autenticación adaptada (`CustomJWTAuthentication`) para decodificar con seguridad el `user_id`.
2. **Ciclo de Vida del Token:**
   - El cliente Android envía credenciales (`email` y `password`) al endpoint `POST /api/token/`.
   - El backend valida la clave mediante hashes `PBKDF2` y responde el par de tokens: *Access Token* (corta duración enviado en cabecera `Authorization: Bearer <token>`) y *Refresh Token*.
3. **Persistencia Cifrada en el Cliente Mobile:** El *Access Token*, el *Refresh Token*, el `usuario_id` y el `rol_id` se almacenan cifrados en el dispositivo mediante `EncryptedSharedPreferences` (`FlorAppPrefsSeguro`), utilizando una `MasterKey` bajo el esquema `AES256_GCM` (cifrado de claves `AES256_SIV` y de valores `AES256_GCM`) en `SessionManager.java`.
4. **Mitigación de Vulnerabilidades IDOR y Escalada de Privilegios:** Se incorporó el método auxiliar `_obtener_especie_permitida` y verificaciones de autoría en las vistas de detalle del backend, complementado con el blindaje de serializadores de usuarios y la limpieza de la pila de navegación (`finish()`) en `SplashActivity`, `IngresoActivity` y `LoginActivity`.

*(Nota complementaria: Para la validación estricta y blindaje contra la escalada de privilegios en los serializers de usuarios, consultar el informe específico de [Prevención de Escalada de Privilegios y Blindaje de Serializers de Usuarios](https://docs.google.com/document/d/1JX-QbNFHlXS3Ru_AYajgagr94iS68Xlg_lRLdXmDo08/edit?tab=t.4pf8k8gk1m4r)).*

### Actualización de Controles Técnicos Implementados (Cierre de Auditoría)

| Control / Archivo | Vulnerabilidad / Riesgo Mitigado | Implementación Técnica Verificada |
| :--- | :--- | :--- |
| **Almacenamiento Cifrado de Tokens (`SessionManager.java`)** | Exposición de JWT en texto plano dentro de preferencias locales del dispositivo. | Reemplazo de `SharedPreferences` estándar por `EncryptedSharedPreferences` utilizando `MasterKey` (`AES256_GCM`), cifrado de claves (`AES256_SIV`) y de valores (`AES256_GCM`), con borrado explícito mediante `.remove()` y `.commit()` en `cerrarSesion()`. |
| **Política Global de Permisos (`settings.py` y `flora/views.py`)** | Acceso anónimo a listados sensibles y puerta trasera en `MisEspeciesListar` por parámetro `usuario_id`. | Directiva global `IsAuthenticated` en `REST_FRAMEWORK`; eliminación de `authentication_classes = []` y `permission_classes = []` en `MisEspeciesListar`, filtrando estrictamente por `request.user`; y eliminación de la vista residual `LoginView`. |
| **Control de Modo Debug y Secretos (`floraCbapp/settings.py`)** | Exposición de trazas internas (`DEBUG = True`) y `SECRET_KEY` en el repositorio. | Carga obligatoria de `SECRET_KEY` desde `.env` mediante `os.getenv()` (lanzando `ImproperlyConfigured` si falta) y `DEBUG = os.getenv('DEBUG', 'False') == 'True'`. |
| **Seguridad de Tráfico de Red (`network_security_config.xml`)** | Tráfico HTTP en texto plano habilitado en compilaciones de producción. | Separación por variantes: `app/src/debug/res/xml/network_security_config.xml` habilita tráfico HTTP local únicamente en compilaciones `debug` para pruebas con dispositivo físico, mientras `app/src/main/res/xml/network_security_config.xml` establece `cleartextTrafficPermitted="false"` exigiendo HTTPS en producción. |
| **Logs de Seguridad (`settings.py`, `usuarios/views.py`, `flora/views.py`)** | Falta de trazabilidad ante ataques de fuerza bruta o intentos de acceso no autorizado. | Configuración de logger `security` en UTF-8 escribiendo en `security.log` (ignorado en `.gitignore`) con marca de tiempo, nivel de severidad, usuario/recurso e IP origen (`REMOTE_ADDR`) ante respuestas `401` y `403`. |
| **Carga Segura de Imágenes (`flora/views.py` — `SubirImagenEspecie`)** | Subida de archivos maliciosos o exceso de almacenamiento en servidor (OWASP A04 / A05). | Vista protegida con `IsAuthenticated` y `MultiPartParser` que valida peso máximo de `5 MB`, verifica firma real de imagen (`JPG`, `PNG`, `WEBP`) mediante `PIL.Image.verify()` y renombra con `uuid4` dentro de `media/` (excluido en `.gitignore`). |

---

## 5. Autorización según Perfiles y Permisos

- Se implementó un control de acceso estricto basado en roles (**Administrador** vs. **Docente**) y autoría sobre recursos.
- Se comprobó mediante pruebas cruzadas (Postman, Newman CLI y `APITestCase`) que un usuario con rol **Docente** (`profe@gmail.com`) solo puede consultar y gestionar sus propias fichas en `/api/flora/especies/mis-especies/`, sin acceso al listado administrativo de `/api/usuarios/` ni capacidad de modificar o eliminar especies de otros docentes (`403 Forbidden`).
- En el cliente Android (`ABMUsuariosActivity`), los roles se gestionan mediante `ROL_ID` enviado por `Intent.putExtra()` y validado contra los permisos otorgados por el token JWT en el servidor.

---

## 6. Integración Segura con la Aplicación Móvil

- La aplicación móvil nativa en Android (`RetrofitClient.java` y `FlorAppApi.java`) se comunica con el backend enviando de forma dinámica el token de acceso en las cabeceras de cada petición HTTP protegida (`@Header("Authorization") String token` con formato `Bearer <access_token>`).
- La dirección del servidor se resuelve en tiempo de compilación desde `local.properties` (`BuildConfig.BASE_URL`), permitiendo alternar entre la red local Wi-Fi (`0.0.0.0:8000` en variante `debug`) y el servidor productivo (`HTTPS` en variante `release`) sin exponer parámetros de infraestructura en el código fuente.
- Las credenciales locales se conservan cifradas en el dispositivo mediante `EncryptedSharedPreferences` (`AES256_GCM`), garantizando que `SessionManager.cerrarSesion()` elimine explícitamente cada clave con `.remove()` y `.commit()` y cierre la pila de actividades con `finish()`.

---

## 7. Interrelación Ciberseguridad y Testing (Casos de Prueba y Suites Automatizadas)

Conforme a la matriz oficial de QA del proyecto (`QA Test Cases`) y a las suites automatizadas ejecutadas sobre el servidor y la app móvil, se planificaron, diseñaron y verificaron los siguientes casos de prueba en materia de ciberseguridad:

### 7.1. Casos de Prueba Funcionales y de Seguridad (Manuales y API)

- **TC-SEC-01 (Validación de bloqueo contra modificación IDOR - Método PUT / BUG-SEC-01) — [Pull Request #94](https://github.com/1Adevelopers/moduloweb/pull/94):**
  - *Política relacionada:* POL-SEC-04.
  - *Descripción:* Comprueba que al intentar modificar registros o la propiedad de plantas de otros usuarios cambiando el ID en solicitudes `PUT`, el sistema bloquee la acción.
  - *Diseñado por:* M. Florencia Lorenzati.
  - *Ejecutado por:* Ignacio Bentivoglio, M. Florencia Lorenzati y Darío Bosque.
  - *Resultado:* Bug inicial: permitía modificar fichas ajenas y reasignar propiedad cambiando el ID en la URL. Fix (PR #94 + cierre `EspecieDetalle`): validación estricta en backend con `_obtener_especie_permitida` (retorna `403 Forbidden`) y manejo de errores en frontend. Re-ejecutado con éxito.
  - *Estado Final:* **Pass**.

- **TC-SEC-02 (Validación de bloqueo contra lectura IDOR en URL - Método GET / BUG-SEC-02) — [Pull Request #94](https://github.com/1Adevelopers/moduloweb/pull/94):**
  - *Política relacionada:* POL-SEC-04.
  - *Descripción:* Comprueba que al cambiar el parámetro numérico en la barra de direcciones para acceder a fichas privadas de otros usuarios, el sistema bloquee la visualización y retorne acceso denegado.
  - *Diseñado por:* Ignacio Bentivoglio.
  - *Ejecutado por:* M. Florencia Lorenzati.
  - *Resultado:* Bug inicial: permitía visualizar datos confidenciales de fichas ajenas alterando el ID en la URL. Fix (PR #94): protección con `auth.guard.ts`, parámetro `es_edicion=true` en servicio y limpieza de interfaz con `this.form.reset()`. Re-ejecutado con éxito.
  - *Estado Final:* **Pass**.

- **TC-SEC-PUB-01 (Verificación de denegación de acceso anónimo en endpoints protegidos):**
  - *Política relacionada:* POL-SEC-03.
  - *Descripción:* Comprueba que el backend de Django rechaza de inmediato cualquier intento de modificación (`POST`, `PUT`, `DELETE`) o acceso a rutas privadas (`/api/usuarios/`, `/api/flora/especies/mis-especies/`) sin token JWT, respondiendo con `401 Unauthorized`.
  - *Diseñado por:* M. Florencia Lorenzati.
  - *Ejecutado por:* Ignacio Bentivoglio y Darío Bosque (Postman + Newman CLI).
  - *Resultado:* **PASSED** (El servidor detecta la ausencia de cabecera `Authorization: Bearer`, bloquea la petición y devuelve `401 Unauthorized`).

- **TC-SEC-PUB-02 (Verificación de disponibilidad en endpoints públicos esenciales):**
  - *Política relacionada:* POL-SEC-03.
  - *Descripción:* Comprueba que los recursos públicos esenciales (`GET /api/flora/especies/`, `POST /api/token/`, registro y `POST /api/interacciones/`) permanezcan accesibles para usuarios anónimos o visitantes.
  - *Diseñado por:* M. Florencia Lorenzati.
  - *Ejecutado por:* Ignacio Bentivoglio y Darío Bosque (Postman + Newman CLI).
  - *Resultado:* **PASSED** (El sistema permite el acceso respondiendo con código HTTP `200 OK` / `201 Created`).

- **TC-SEC-ROL-01 (Prevención de Escalada de Privilegios mediante PUT en Serializers de Usuarios):**
  - *Política relacionada:* POL-SEC-03 / POL-SEC-04.
  - *Descripción:* Verificar que un usuario con rol no administrador (Docente) no pueda elevar sus privilegios a Administrador alterando el JSON del campo `rol` en petición `PUT` hacia la API de usuarios.
  - *Diseñado por:* Ignacio Bentivoglio.
  - *Ejecutado por:* M. Florencia Lorenzati.
  - *Resultado:* **PASSED** (El servidor procesa la solicitud manteniendo el rol asignado por defecto sin permitir escalada).

- **TC-SEC-ROL-02 (Asignación Controlada de Roles por Administrador):**
  - *Política relacionada:* POL-SEC-03.
  - *Descripción:* Verificar que únicamente un usuario con rol Administrador (`admin@gmail.com`) pueda asignar o modificar el rol de un usuario Docente en la API de usuarios.
  - *Diseñado por:* Ignacio Bentivoglio.
  - *Ejecutado por:* M. Florencia Lorenzati.
  - *Resultado:* **PASSED** (El servidor valida permisos administrativos y actualiza el rol correctamente).

- **TC-SEC-04 (Validación de emisión de Token JWT y ciclo de vida de acceso):**
  - *Política relacionada:* POL-SEC-01 / POL-SEC-02.
  - *Descripción:* Comprueba que `POST /api/token/` procese credenciales válidas (`profe@gmail.com` / `123456`) y emita el par de tokens (`access` y `refresh`) con tiempos de expiración configurados desde variables de entorno.
  - *Diseñado por:* Carlos Balbastro.
  - *Ejecutado por:* Kiara Fernandez y Darío Bosque.
  - *Resultado:* **PASSED** (El servidor responde con `200 OK` y devuelve el objeto JSON con `access` y `refresh`).

- **TC-SEC-05 (Validación de rechazo de acceso no autorizado en endpoints protegidos GET/PUT):**
  - *Política relacionada:* POL-SEC-02 / POL-SEC-06.
  - *Descripción:* Comprueba que el backend bloquee cualquier intento de lectura o modificación sin un token JWT válido o vigente y registre el incidente en `security.log`.
  - *Diseñado por:* Eric Heredia.
  - *Ejecutado por:* Kiara Fernandez y Darío Bosque.
  - *Resultado:* **PASSED** (El backend deniega el acceso con `401 Unauthorized` y registra fecha, hora e IP en `security.log`).

- **TC-SEC-06 (Integración del cliente Android en lectura y actualización con JWT):**
  - *Política relacionada:* POL-SEC-02.
  - *Descripción:* Comprueba que la app Android inyecte el token `Bearer` recuperado de `EncryptedSharedPreferences` en las cabeceras HTTP de Retrofit (`obtenerMisEspecies`, CRUD de fichas y perfil) y procese la respuesta del servidor.
  - *Diseñado por:* Darío Bosque.
  - *Ejecutado por:* Kiara Fernandez y Darío Bosque.
  - *Resultado:* **PASSED** (La solicitud viaja autenticada con `Authorization: Bearer`, el servidor responde `200 OK` y la interfaz refleja los datos reales).

- **TC-SEC-07 (Validación de cierre de sesión seguro y purga de credenciales locales):**
  - *Política relacionada:* POL-SEC-02.
  - *Descripción:* Cierre de sesión local mediante `SessionManager.cerrarSesion()`, redirección a `IngresoActivity` y bloqueo de navegación hacia atrás con `finish()`.
  - *Diseñado por:* Kiara Fernandez.
  - *Ejecutado por:* Kiara Fernandez y Darío Bosque (`AUT-ESP-01`).
  - *Resultado:* **PASSED** (La app elimina los tokens de `EncryptedSharedPreferences`, redirige a `IngresoActivity` y bloquea el retorno con el botón Atrás del dispositivo).

- **TC-SEC-IMG-01 (Validación de carga autenticada e integridad de imágenes multimedia):**
  - *Política relacionada:* POL-SEC-07.
  - *Descripción:* Comprueba que `POST /api/flora/imagenes/subir/` rechace peticiones anónimas (`401`), bloquee archivos mayores a 5 MB o con cabecera adulterada (`400 Bad Request` vía `PIL.Image.verify()`), y acepte imágenes válidas (`JPG`, `PNG`, `WEBP`) renombradas con `uuid4` (`201 Created`).
  - *Diseñado y ejecutado por:* Darío Bosque.
  - *Resultado:* **PASSED** (Validación estricta de tamaño, formato real de imagen y ruta segura generada).

### 7.2. Suites Automatizadas de Ciberseguridad Ejecutadas en Cierre

| Suite / Herramienta | Archivo / Colección | Alcance de Seguridad Verificado | Ejecutor | Resultado |
| :--- | :--- | :--- | :--- | :--- |
| **Newman CLI + `htmlextra`** | `Postman/FlorApp_Security_Collection.json` + `FlorApp_Local_Environment.json` | 4 escenarios automatizados: acceso público `200 OK` en `/api/flora/especies/`, bloqueo anónimo `401` en `/api/usuarios/`, emisión JWT en `/api/token/` con `profe@gmail.com` y acceso autorizado `200 OK` en `/api/flora/especies/mis-especies/`. | Darío Bosque | **PASSED** (`0` aserciones fallidas, reporte HTML exportado) |
| **Django `APITestCase` (`AUT-BACK-01`)** | `usuarios/tests.py`, `flora/tests.py`, `interacciones/tests.py` | Emisión y rechazo JWT (`200` / `400-401`), bloqueo anónimo `401` en rutas privadas y bloqueo Anti-IDOR `403 Forbidden` ante `PUT`/`DELETE` de un docente sobre especies de otro docente. | Darío Bosque | **PASSED** (`OK` en base de datos aislada de pruebas) |
| **Espresso + Screen Object (`AUT-ESP-01`)** | `LoginFlujoCriticoTest.java` | Flujo E2E en teléfono físico Samsung Galaxy J7 Pro: login con `profe@gmail.com` / `123456`, persistencia cifrada de sesión, cierre de sesión en modal y purga de credenciales retornando a `IngresoActivity`. | Eric Heredia / Darío Bosque | **PASSED** (`100 %` aprobado, `0` fallos) |

---

## 8. Trazabilidad de Pull Requests, Issues y Commits (Evidencias de Autoría)

- **[Pull Request #88](https://github.com/1Adevelopers/moduloweb/pull/88):** Implementación de protección en serializadores y prevención de escalada de privilegios frente a modificación de roles por métodos `PUT`. *(Ignacio Martín Bentivoglio)*.
- **[Pull Request #90](https://github.com/1Adevelopers/moduloweb/pull/90/commits):** Implementación de autenticación JWT, serializador personalizado (`CustomTokenObtainPairSerializer`), permisos granulares y guards iniciales en frontend. *(María Florencia Lorenzati)*.
- **[Pull Request #94](https://github.com/1Adevelopers/moduloweb/pull/94/commits):** Corrección y blindaje integral contra la vulnerabilidad IDOR (`_obtener_especie_permitida` en backend + validación de edición y limpieza de formulario en frontend). *(María Florencia Lorenzati)*.
- **Cierre Integral Final Regular (`practica-ISPC-aplicaciones-para-moviles` — Milestone `Entrega Final Regular - v1.0.0`):**
  - *Backend (`aplicaciones-para-moviles-django-backend` — Issues `#4`, `#5`, `#6`):* Blindaje global `IsAuthenticated` en `settings.py` y `views.py`, logging de auditoría UTF-8 en `security.log`, control de autoría en `EspecieDetalle` e `ImagenEspecieDetalle`, carga segura de imágenes con `Pillow` y `uuid4` (`SubirImagenEspecie`), y suite automatizada `APITestCase` en `usuarios`, `flora` e `interacciones`. *(Darío Bosque — `@dariodev18`)*.
  - *Móvil (`aplicaciones-para-moviles-android-frontend` — Issues `#13` a `#20`):* Gestión de sesión cifrada con `EncryptedSharedPreferences` (`AES256_GCM`) en `SessionManager.java`, limpieza de pila de actividades con `finish()`, inyección dinámica de `BASE_URL` desde `local.properties`, configuración de `network_security_config.xml` por variantes (`debug`/`main`), firma corregida de `FlorAppApi.obtenerMisEspecies` y ejecución de suites Newman CLI y Espresso (`AUT-ESP-01` / `AUT-ESP-02`). *(Darío Bosque — `@dariodev18` / Eric Heredia)*.