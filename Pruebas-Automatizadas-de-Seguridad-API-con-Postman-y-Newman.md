Esta sección documenta las **pruebas automatizadas de integración y seguridad de la API REST** ejecutadas mediante **Postman** y **Newman CLI**, verificando el control de acceso público y privado, la emisión de tokens JWT y el aislamiento de datos por usuario sin intervención manual.

| Dato | Valor |
| :--- | :--- |
| Herramienta | Postman + Newman CLI + `newman-reporter-htmlextra` (Node.js) |
| Tipo de prueba | Automatizada de API REST / Seguridad (corre en la PC; **teléfono móvil físico NO requerido**) |
| ID automatización | `AUT-API-SEC-01` (casos `TC-SEC-PUB-01`, `TC-SEC-PUB-02`, `TC-SEC-04`, `TC-SEC-05`) |
| Colección y Entorno | `Postman/FlorApp_Security_Collection.json`<br>`Postman/FlorApp_Local_Environment.json` |
| Reporte HTML generado | `Postman/Reporte_Seguridad_API.html` |
| Backend evaluado | Django REST Framework (`http://127.0.0.1:8000` / `0.0.0.0:8000`) |
| Responsables | Darío Bosque / Kiara Fernandez / Ignacio Bentivoglio |

---

## 1. ¿Qué es Newman y qué evalúa esta suite?

**Newman** es el ejecutor oficial de línea de comandos (CLI) para colecciones de Postman. Permite correr de forma secuencial y repetible una batería de peticiones HTTP con scripts de validación (`pm.test(...)`) y exportar reportes visuales en formato HTML.

En **FlorApp**, esta suite certifica que las políticas de ciberseguridad (`POL-SEC-02` y `POL-SEC-03`) funcionen correctamente en tiempo de ejecución sobre el servidor Django:
- Encadena peticiones dinámicamente capturando el token `access` emitido en `/api/token/` dentro de la variable de entorno `{{access_token}}`.
- Valida códigos de estado HTTP (`200 OK`, `401 Unauthorized`), estructura JSON y aislamiento de recursos por docente autenticado.

---

## 2. Datos de prueba y entorno configurados (`FlorApp_Local_Environment.json`)

| Variable de entorno | Valor de prueba | Uso en la colección |
| :--- | :--- | :--- |
| `base_url` | `http://127.0.0.1:8000` | Dirección raíz del servidor local de Django REST Framework |
| `email_docente` | `profe@gmail.com` | Credencial de usuario con rol **Docente** cargado en fixtures |
| `password_docente` | `123456` | Contraseña válida del usuario de prueba |
| `access_token` | *(Dinámico en ejecución)* | Se completa automáticamente tras ejecutar `POST /api/token/` |

---

## 3. Escenarios y aserciones automatizadas (`FlorApp_Security_Collection.json`)

| Orden | Petición HTTP | Cabecera Auth | Caso QA / Política | Verificaciones (`pm.test`) | Resultado esperado |
| :---: | :--- | :---: | :--- | :--- | :---: |
| **1** | `GET {{base_url}}/api/flora/especies/` | Sin token | `TC-SEC-PUB-02`<br>(`POL-SEC-03`) | Verifica respuesta `200 OK`, formato JSON válido y disponibilidad del catálogo público para visitantes. | **PASSED** (`200 OK`) |
| **2** | `GET {{base_url}}/api/usuarios/` | Sin token | `TC-SEC-PUB-01`<br>(`POL-SEC-03`) | Verifica que el endpoint privado rechace peticiones anónimas devolviendo `401 Unauthorized` y detalle de credenciales no provistas. | **PASSED** (`401 Unauthorized`) |
| **3** | `POST {{base_url}}/api/token/` | Sin token (Body JSON) | `TC-SEC-04`<br>(`POL-SEC-02`) | Envía `profe@gmail.com` / `123456`, verifica `200 OK`, presencia de propiedades `access` y `refresh`, y guarda `access_token` en el entorno. | **PASSED** (`200 OK`) |
| **4** | `GET {{base_url}}/api/flora/especies/mis-especies/` | `Bearer {{access_token}}` | `TC-SEC-05`<br>(`POL-SEC-02`) | Verifica acceso autorizado `200 OK` y comprueba que el servidor retorne únicamente las fichas pertenecientes al docente autenticado. | **PASSED** (`200 OK`) |

---

## 4. Configuración previa

1. **Instalación de Newman y el generador de reportes HTML (solo la primera vez):**
   ```cmd
   npm install -g newman newman-reporter-htmlextra
   ```
2. **Servidor Django activo con datos de prueba:**
   En una terminal separada dentro de `E:\ispc\mobile\practica_final_regular\FlorAppMovilBack\moduloweb\1ADevelopers\backend`:
   ```cmd
   env\Scripts\activate
   python manage.py runserver 0.0.0.0:8000
   ```
   *(Verificar que `127.0.0.1` y la IP local estén habilitados en `ALLOWED_HOSTS` dentro de `.env`).*

---

## 5. Ejecutar las pruebas y abrir el reporte HTML

### Requisitos previos
- **Teléfono móvil físico:** **NO REQUERIDO** (corre desde la PC contra el backend local).
- **Backend Django:** **OBLIGATORIO** encendido en `0.0.0.0:8000` con el usuario `profe@gmail.com` registrado.

### Desde la terminal CMD (Windows — raíz de `FlorAppMovil`)
```cmd
cd E:\ispc\mobile\practica_final_regular\FlorAppMovil
newman run Postman/FlorApp_Security_Collection.json -e Postman/FlorApp_Local_Environment.json -r cli,htmlextra --reporter-htmlextra-export Postman/Reporte_Seguridad_API.html
start Postman\Reporte_Seguridad_API.html
```

### Desde PowerShell (Windows — raíz de `FlorAppMovil`)
> **Nota:** En PowerShell el parámetro `-r "cli,htmlextra"` debe ir entre comillas para evitar que la coma sea interpretada como arreglo de argumentos.

```powershell
cd E:\ispc\mobile\practica_final_regular\FlorAppMovil
newman run Postman/FlorApp_Security_Collection.json -e Postman/FlorApp_Local_Environment.json -r "cli,htmlextra" --reporter-htmlextra-export Postman/Reporte_Seguridad_API.html
Start-Process "Postman\Reporte_Seguridad_API.html"
```

---

## 6. Resultado de la ejecución

| Fecha / Etapa | Ambiente | Iteraciones / Requests | Aserciones | Resultado |
| :--- | :--- | :---: | :---: | :---: |
| **Diciembre 2026** (Cierre Final) | Windows 10 – Node.js / Newman CLI – Backend Django local (`0.0.0.0:8000`) | 1 iteración / 4 requests | 100 % aprobadas (`0` fallos) | ✅ **PASSED** (`Postman/Reporte_Seguridad_API.html` exportado) |

---

## 7. Problemas frecuentes y soluciones

| Síntoma | Causa probable y solución |
| :--- | :--- |
| `ECONNREFUSED 127.0.0.1:8000` | El servidor Django no está encendido. Ejecutar `python manage.py runserver 0.0.0.0:8000` en el entorno virtual del backend. |
| `400 Bad Request` (`DisallowedHost`) | La IP o host configurado en `base_url` no figura en `ALLOWED_HOSTS` del archivo `.env` de Django. Agregarlo sin espacios y reiniciar el servidor. |
| Fallo en el paso 3 (`POST /api/token/`) y cascada de `401` en el paso 4 | El usuario `profe@gmail.com` con clave `123456` no existe en la base de datos local o está inactivo. Cargar los fixtures o crear el usuario docente antes de correr Newman. |
| Error `htmlextra reporter could not be found` | Falta instalar el plugin de reportes HTML. Ejecutar `npm install -g newman-reporter-htmlextra`. |