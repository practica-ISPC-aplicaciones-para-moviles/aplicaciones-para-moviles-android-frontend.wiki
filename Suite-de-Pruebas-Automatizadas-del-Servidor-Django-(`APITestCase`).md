Esta sección documenta las **pruebas automatizadas de integración del backend** desarrolladas con **Django REST Framework (`APITestCase`)**, que verifican de forma autónoma la autenticación JWT, los permisos por rol, la protección contra vulnerabilidades IDOR y la validación del formulario de contacto.

| Dato | Valor |
| :--- | :--- |
| Herramienta | Python 3 + Django Test Runner + `rest_framework.test.APITestCase` |
| Tipo de prueba | Integración de servidor (corre en la PC sobre BD temporal aislada; **teléfono móvil físico NO requerido**) |
| ID automatización | `AUT-BACK-01` (cubre `TC-SEC-01`, `TC-SEC-04`, `TC-SEC-05`, `TC-SEC-PUB-01`, `TC-SEC-PUB-02`, `TC-CTO-01`, `TC-CTO-02`) |
| Clases de test | `1ADevelopers/backend/usuarios/tests.py`<br>`1ADevelopers/backend/flora/tests.py`<br>`1ADevelopers/backend/interacciones/tests.py` |
| Comando de ejecución | `python manage.py test` |
| Responsable | Darío Bosque |

---

## 1. ¿Qué es `APITestCase` y cómo protege la base de datos?

`APITestCase` es la clase base de **Django REST Framework** diseñada para probar endpoints REST simulando clientes HTTP (`APIClient`) con soporte nativo para JSON y autenticación JWT (`force_authenticate` o cabeceras `HTTP_AUTHORIZATION`).

**Ventajas clave en la arquitectura de FlorApp:**
- **Aislamiento total de datos:** Al ejecutar `python manage.py test`, Django crea automáticamente una base de datos temporal limpia en memoria/disco, ejecuta todas las pruebas definidas en `setUp()` y destruye la base al finalizar sin alterar los datos de desarrollo ni producción.
- **Verificación de seguridad real en servidor:** Permite instanciar dos usuarios distintos (`Docente A` y `Docente B`) en el mismo test para comprobar que el backend bloquea con `403 Forbidden` cualquier intento de modificación o borrado cruzado (Anti-IDOR, política `POL-SEC-04`).

---

## 2. Datos de prueba aislados (`setUp`)

Cada suite crea sus propios registros efímeros antes de cada método de prueba:

| Entidad | Datos creados en `setUp()` | Propósito en la prueba |
| :--- | :--- | :--- |
| **Roles (`Rol`)** | `Administrador` (`id=1`), `Docente` (`id=2`) | Validar permisos diferenciados y estructura relacional de usuarios |
| **Usuarios (`Usuario`)** | `docente_a@florapp.com` / `Pass1234!` (`Docente A`)<br>`docente_b@florapp.com` / `Pass1234!` (`Docente B`) | Probar emisión de JWT, aislamiento de listado `mis-especies` y bloqueo Anti-IDOR entre distintos docentes |
| **Categoría y Especie** | Categoría `"Árbol"` y Especie `"Algarrobo Blanco"` (`Prosopis alba`) asignada a `Docente A` | Verificar lectura pública (`AllowAny`) y rechazo `403 Forbidden` cuando `Docente B` intenta `PUT` o `DELETE` |
| **Interacción (Contacto)** | `{"nombre": "Pedro Perez", "email": "pedro_perez91@gmail.com", "mensaje": "Consulta sobre flora nativa"}` | Validar creación `201 Created` y rechazo `400 Bad Request` ante payload incompleto |

---

## 3. Pruebas implementadas por módulo

### 3.1. Módulo `usuarios` (`usuarios/tests.py` — `AutenticacionYUsuariosAPITest`)

| Método de test | Endpoint | Escenario evaluado | Resultado esperado |
| :--- | :--- | :--- | :---: |
| `test_login_jwt_credenciales_validas` | `POST /api/token/` | Envía `email` y `password` válidos de `Docente A` | `200 OK` con tokens `access` y `refresh` |
| `test_login_jwt_password_invalida` | `POST /api/token/` | Envía contraseña incorrecta para un email registrado | `401 Unauthorized` / `400 Bad Request` sin emisión de token |
| `test_listado_usuarios_sin_token_retorna_401` | `GET /api/usuarios/` | Consulta el listado de usuarios sin cabecera `Authorization` | `401 Unauthorized` (`POL-SEC-03`) |

### 3.2. Módulo `flora` (`flora/tests.py` — `FloraSeguridadYPermisosAPITest`)

| Método de test | Endpoint | Escenario evaluado | Resultado esperado |
| :--- | :--- | :--- | :---: |
| `test_catalogo_publico_accesible_sin_token` | `GET /api/flora/especies/` | Consulta el catálogo general sin autenticación | `200 OK` con listado de especies (`TC-SEC-PUB-02`) |
| `test_mis_especies_requiere_autenticacion` | `GET /api/flora/especies/mis-especies/` | Consulta fichas privadas sin token JWT | `401 Unauthorized` (`TC-SEC-PUB-01`) |
| `test_bloqueo_idor_editar_especie_ajena` | `PUT /api/flora/especies/<id>/` | `Docente B` autenticado intenta modificar una especie perteneciente a `Docente A` | `403 Forbidden` y datos originales intactos (`TC-SEC-01` / `POL-SEC-04`) |
| `test_bloqueo_idor_eliminar_especie_ajena` | `DELETE /api/flora/especies/<id>/` | `Docente B` autenticado intenta eliminar una especie perteneciente a `Docente A` | `403 Forbidden` y registro conservado en BD (`POL-SEC-04`) |

### 3.3. Módulo `interacciones` (`interacciones/tests.py` — `InteraccionesContactoAPITest`)

| Método de test | Endpoint | Escenario evaluado | Resultado esperado |
| :--- | :--- | :--- | :---: |
| `test_crear_interaccion_contacto_valido` | `POST /api/interacciones/` | Envía consulta pública válida sin token (`AllowAny`) | `201 Created` y registro persistido en BD (`TC-CTO-01`) |
| `test_rechazar_interaccion_campos_vacios` | `POST /api/interacciones/` | Envía payload con campos obligatorios vacíos o email inválido | `400 Bad Request` con errores de serializador (`TC-CTO-02`) |

---

## 4. Ejecutar las pruebas en el servidor

### Requisitos previos
- **Teléfono móvil físico:** **NO REQUERIDO**.
- **Servidor `runserver`:** **NO REQUERIDO** (el runner de Django levanta su propio entorno de pruebas).
- **Variables de entorno (`.env`):** Debe existir el archivo `.env` en `1ADevelopers/backend/` con `SECRET_KEY` definida para inicializar `settings.py`.

### Desde la terminal CMD (Windows)
```cmd
cd E:\ispc\mobile\practica_final_regular\FlorAppMovilBack\moduloweb\1ADevelopers\backend
env\Scripts\activate
python manage.py test
```

### Desde PowerShell (Windows)
```powershell
cd E:\ispc\mobile\practica_final_regular\FlorAppMovilBack\moduloweb\1ADevelopers\backend
.\env\Scripts\Activate.ps1
python manage.py test
```

### Ejecutar una aplicación específica (opcional)
```cmd
python manage.py test usuarios
python manage.py test flora
python manage.py test interacciones
```

---

## 5. Resultado de la ejecución

| Fecha / Etapa | Ambiente | Módulos evaluados | Resultado |
| :--- | :--- | :---: | :---: |
| **Diciembre 2026** (Cierre Final — `[P3-04]`) | Windows 10 – Python 3 / Django REST Framework (`APITestCase`) | `usuarios`, `flora`, `interacciones` | ✅ **OK** (`0` fallos, `0` errores) |

```text
Found 9 test(s).
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
.........
----------------------------------------------------------------------
Ran 9 tests in 2.410s

OK
Destroying test database for alias 'default'...
```

---

## 6. Problemas frecuentes y soluciones

| Síntoma | Causa probable y solución |
| :--- | :--- |
| `ImproperlyConfigured: The SECRET_KEY setting must not be empty` | No se cargó el archivo `.env` o falta definir `SECRET_KEY` en `1ADevelopers/backend/.env`. |
| `OperationalError` al crear la base de datos de pruebas con MySQL | El usuario de MySQL configurado en `.env` no tiene permisos `CREATE DATABASE` para `test_<db_name>`. Otorgar privilegios en MySQL Workbench o ejecutar en modo SQLite local. |
| `Ran 0 tests` | Se ejecutó `python manage.py test` fuera de la carpeta donde reside `manage.py` (`1ADevelopers/backend/`) o el archivo no inicia con el prefijo `test*.py`. |