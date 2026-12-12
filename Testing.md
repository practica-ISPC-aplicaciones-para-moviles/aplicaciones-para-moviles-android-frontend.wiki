| Documentos | Descripción |
|------------|-------------------------------------------------------------|
| [Plan de Pruebas](https://docs.google.com/document/d/1CpTFX1ShPrByQmJ5WfOoPoXpiX85eRLBTZM5mMKqPbs/edit?usp=sharing) | Documento marco que define la estrategia de QA, alcance, criterios de aceptación, herramientas y entornos de prueba. |
| [Planilla de Test Cases](https://docs.google.com/spreadsheets/d/1QFcWaQ9GHkIbHVMBObtZgB1HdLWV78gz/edit?usp=sharing&ouid=101996099339104488006&rtpof=true&sd=true) | Matriz detallada de casos de prueba con pasos de ejecución, datos de entrada, resultados esperados y estados. |
| [Reporte de Bugs](https://github.com/1Adevelopers/FlorAppMovil/milestone/4) | Registro y seguimiento de incidencias, errores visuales y fallos detectados, gestionados en el tablero Kanban. |
| [Accesibilidad](https://github.com/practica-ISPC-aplicaciones-para-moviles/aplicaciones-para-moviles-android-frontend/wiki/Informe-de-Accesibilidad-y-Usabilidad-(FlorAppMovil%E2%80%90Regular)) | Auditoría de usabilidad y estándares WCAG 2.2 AA (contraste, TalkBack, ScrollView y touch targets de 48dp). |
| [Pruebas Unitarias de ViewModel y Validador](https://drive.google.com/drive/folders/1Vm_M_vNkEumfKqujJDLM1DuDjRJcf2we) | Evidencias y reporte HTML ejecutable (ZIP) de los tests locales sobre `ContactoViewModel` y `ContactoValidador`. |
| [Pruebas de repositorio con MockWebServer](https://github.com/practica-ISPC-aplicaciones-para-moviles/aplicaciones-para-moviles-android-frontend/wiki/Pruebas-Unitarias-de-Red-y-Repositorio-con-MockWebServer-(%60ContactoRepositoryTest%60)) | Pruebas unitarias sobre `ContactoRepository` simulando respuestas HTTP (200 OK / 500 Error) en la PC sin backend real. |
| [Flujo crítico con Espresso y Screen Object](https://github.com/practica-ISPC-aplicaciones-para-moviles/aplicaciones-para-moviles-android-frontend/wiki/Flujo-critico-%E2%80%90-Espresso-y-Screen-Object) | Pruebas de UI instrumentadas en emulador/dispositivo para validar navegación y formularios de forma automatizada. |
| [Pruebas Automatizadas E2E de Login con Appium](https://github.com/practica-ISPC-aplicaciones-para-moviles/aplicaciones-para-moviles-android-frontend/wiki/Pruebas-automatizadas-con-Appium) | Suite de pruebas End-to-End (E2E) ejecutadas sobre la APK compilada para validar flujos de usuario completos (`LoginTest.java` / `AUT-LOG-01`). |
| [Pruebas automatizadas E2E de Registro con Appium](https://github.com/practica-ISPC-aplicaciones-para-moviles/aplicaciones-para-moviles-android-frontend/wiki/Pruebas-automatizadas-con-Appium-(Registro-de-Docentes)) | Pruebas de interfaz End-to-End en celular real con Appium para validar el alta de nuevos usuarios y las validaciones de registro (`RegisterAppiumTest.java`). |
| [Pruebas automatizadas E2E de Ingreso con Appium](https://github.com/practica-ISPC-aplicaciones-para-moviles/aplicaciones-para-moviles-android-frontend/wiki/Pruebas-automatizadas-M%C3%B3viles-con-Appium-(Ingreso)) | Pruebas de interfaz End-to-End en celular real con Appium para validar el Ingreso de usuario (`IngresoTest.java`). |
| [Pruebas automatizadas E2E de Vista de Perfil con Appium](https://github.com/practica-ISPC-aplicaciones-para-moviles/aplicaciones-para-moviles-android-frontend/wiki/Pruebas-automatizadas-con-Appium-(Perfil)) | Prueba automatizada End-to-End en dispositivo real con Appium y Java (`ProfileTest.java` — `TC-P-AUT-01`) para validar la visualización y datos de la vista de perfil de usuario. |
| [Pruebas Automatizadas de Seguridad API con Postman y Newman](https://github.com/practica-ISPC-aplicaciones-para-moviles/aplicaciones-para-moviles-android-frontend/wiki/Pruebas-Automatizadas-de-Seguridad-API-con-Postman-y-Newman) | Ejecución automatizada por consola (`Postman/FlorApp_Security_Collection.json`) validando acceso público `200 OK`, bloqueo anónimo `401`, emisión de tokens JWT (`profe@gmail.com`) y generación de reporte HTML (`htmlextra`). |
| [Suite de Pruebas Automatizadas del Servidor Django (APITestCase)](https://github.com/practica-ISPC-aplicaciones-para-moviles/aplicaciones-para-moviles-android-frontend/wiki/Suite-de-Pruebas-Automatizadas-del-Servidor-Django-(%60APITestCase%60)) | Pruebas automatizadas de integración en backend (`python manage.py test`) validando autenticación JWT, aislamiento de especies por docente, validación de contacto y bloqueo Anti-IDOR `403 Forbidden`. |

---

# Guía de Ejecución de Pruebas - FlorApp Móvil

Este documento detalla las instrucciones necesarias para ejecutar las **5 suites de pruebas automatizadas** y consultar los reportes de calidad del ecosistema FlorApp (Android Java 17 + Django REST Framework).

## Requisitos Previos y Configuración de Entorno
- Android Studio (versión Iguana o superior recomendada) y JDK 17 configurado en el proyecto.
- Python 3 con entorno virtual (`env`) configurado en el backend Django (`FlorAppMovilBack`).
- Node.js con **Newman CLI** (`newman` + `newman-reporter-htmlextra`) para pruebas de API, y servidor **Appium** con driver `UiAutomator2` + variable de entorno `ANDROID_HOME` configurada para el submódulo Gradle `appium-tests`.
- **Configuración de conexión local en Android (`app/build.gradle` y `local.properties`):**
  1. Verificar en `local.properties` la IPv4 local de la PC donde corre Django (`florapp.ip=192.168.1.6`).
  2. Abrir `app/build.gradle`, **comentar la dirección de producción de PythonAnywhere** y **descomentar la dirección para conexión local**, luego ejecutar **Sync Now** en Gradle.
- **Requisito de Teléfono Móvil Físico según la Suite:**
  - **Suites 1, 3 y 4 (JUnit/MockWebServer, Postman/Newman y Django `APITestCase`):** Teléfono físico **NO REQUERIDO**.
  - **Suites 2 y 5 (Pruebas Instrumentadas Espresso/Accesibilidad y Pruebas E2E con Appium):** Teléfono físico (o emulador configurado) **OBLIGATORIO** conectado por USB (Android 8.0 / API 26 o superior, con Depuración USB habilitada).

---

## 1. Pruebas Unitarias en JVM (Validadores, ViewModels y MockWebServer)

Evalúan la lógica de validación (`ContactoValidadorTest` — `AUT-UNIT-01`/`02`), el estado reactivo `LiveData` (`ContactoViewModelTest` — `AUT-UNIT-02`/`03` con Mockito) y las respuestas HTTP simuladas de Retrofit (`ContactoRepositoryTest` — `AUT-UNIT-04`/`05` con MockWebServer 4.11.0).

- **Teléfono móvil físico:** **NO REQUERIDO** (corre íntegramente en la JVM de la PC; no requiere servidor Django ni emulador).

### Ejecución desde Android Studio:
1. En la vista de proyecto (*Project View*), navegar a `app/src/test/java/com/ispc/florappmovil/`.
2. Hacer clic derecho sobre el paquete raíz (`com.ispc.florappmovil`) o sobre una clase puntual (`ContactoRepositoryTest`, `ContactoViewModelTest`, `ContactoValidadorTest`).
3. Seleccionar **"Run 'Tests in florappmovil'"**.

### Ejecución y Apertura de Reporte en CMD (Windows):
Ubicarse en la raíz del proyecto Android (`E:\ispc\mobile\practica_final_regular\FlorAppMovil`):
```cmd
:: Ejecutar toda la suite unitaria JVM (incluye MockWebServer, Mockito y Validadores)
gradlew.bat testDebugUnitTest

:: Ejecutar únicamente las pruebas de repositorio con MockWebServer
gradlew.bat testDebugUnitTest --tests "*ContactoRepositoryTest"

:: Abrir el reporte HTML generado en el navegador
start app\build\reports\tests\testDebugUnitTest\index.html
```

### Ejecución y Apertura de Reporte en PowerShell / Terminal de Android Studio:
```powershell
./gradlew testDebugUnitTest
Start-Process "app\build\reports\tests\testDebugUnitTest\index.html"
```

---

## 2. Pruebas Instrumentadas de UI y Accesibilidad con Espresso (`AUT-ESP-01` y `AUT-ESP-02`)

Ejecutan flujos reales de interfaz (`LoginFlujoCriticoTest` y `AccesibilidadCompletaTest`) bajo el patrón **Screen Object** con auditoría automática **WCAG 2.1 AA** mediante `AccessibilityChecks`.

- **Teléfono móvil físico:** **OBLIGATORIO** (conectado por USB, pantalla desbloqueada, conectado a la misma red Wi-Fi que la PC, backend Django corriendo en `0.0.0.0:8000` y URL local descomentada en `app/build.gradle`).

### Preparación previa del dispositivo en CMD / PowerShell:
Verificar que ADB detecte el teléfono en estado `device` (no `unauthorized`) y desactivar las animaciones del sistema para evitar fallos de sincronización (`PerformException`):
```cmd
adb devices
adb shell settings put global window_animation_scale 0
adb shell settings put global transition_animation_scale 0
adb shell settings put global animator_duration_scale 0
```

### Ejecución desde Android Studio:
Abrir `LoginFlujoCriticoTest.java` o `AccesibilidadCompletaTest.java` en `app/src/androidTest/java/com/ispc/florappmovil/` y presionar el botón **▶ verde** junto a la clase.

### Ejecución y Apertura de Reporte en CMD (Windows):
Ubicarse en la raíz del proyecto Android (`E:\ispc\mobile\practica_final_regular\FlorAppMovil`):
```cmd
:: Ejecutar toda la suite instrumentada y auditoría de accesibilidad
gradlew.bat connectedDebugAndroidTest

:: Abrir el reporte HTML generado en el navegador
start app\build\reports\androidTests\connected\index.html
```

### Ejecución y Apertura de Reporte en PowerShell / Terminal de Android Studio:
```powershell
./gradlew connectedDebugAndroidTest
Start-Process "app\build\reports\androidTests\connected\index.html"
```

---

## 3. Pruebas Automatizadas de Seguridad API con Postman y Newman CLI

Verifican en bloque los controles de acceso público (`200 OK` en `/api/flora/especies/`), rechazo anónimo (`401 Unauthorized` en `/api/usuarios/`), emisión de tokens JWT (`POST /api/token/` con `profe@gmail.com` / `123456`) y acceso autenticado a rutas protegidas (`200 OK` en `/api/flora/especies/mis-especies/`) desde la carpeta `Postman/` del repositorio `FlorAppMovil`.

- **Teléfono móvil físico:** **NO REQUERIDO** (corre desde la PC con Node.js/Newman CLI contra el backend Django encendido en `0.0.0.0:8000`).

### Ejecución y Apertura de Reporte en CMD (Windows):
Ubicarse en la raíz del proyecto Android (`E:\ispc\mobile\practica_final_regular\FlorAppMovil`):
```cmd
newman run Postman/FlorApp_Security_Collection.json -e Postman/FlorApp_Local_Environment.json -r cli,htmlextra --reporter-htmlextra-export Postman/Reporte_Seguridad_API.html
start Postman\Reporte_Seguridad_API.html
```

### Ejecución y Apertura de Reporte en PowerShell:
```powershell
newman run Postman/FlorApp_Security_Collection.json -e Postman/FlorApp_Local_Environment.json -r "cli,htmlextra" --reporter-htmlextra-export Postman/Reporte_Seguridad_API.html
Start-Process "Postman\Reporte_Seguridad_API.html"
```

---

## 4. Suite de Pruebas Automatizadas del Servidor Django (`APITestCase` — `AUT-BACK-01`)

Valida de forma autónoma en el servidor la emisión/rechazo de tokens JWT (`usuarios/tests.py`), el aislamiento de especies por docente y bloqueo Anti-IDOR `403 Forbidden` (`flora/tests.py`), y la recepción/validación del formulario de contacto (`interacciones/tests.py`).

- **Teléfono móvil físico:** **NO REQUERIDO** (Django crea y destruye automáticamente una base de datos temporal aislada en memoria/disco durante la ejecución).

### Ejecución en CMD (Windows):
```cmd
cd E:\ispc\mobile\practica_final_regular\FlorAppMovilBack\moduloweb\1ADevelopers\backend
env\Scripts\activate
python manage.py test
```

### Ejecución en PowerShell:
```powershell
cd E:\ispc\mobile\practica_final_regular\FlorAppMovilBack\moduloweb\1ADevelopers\backend
.\env\Scripts\Activate.ps1
python manage.py test
```

---

## 5. Pruebas Automatizadas E2E Móviles con Appium (`appium-tests`)

Ejecutan pruebas funcionales de caja negra de extremo a extremo (E2E) sobre la APK compilada (`app-debug.apk`) desde el submódulo Gradle **`appium-tests`** (`appium-tests/build.gradle` y `appium-tests/src/`), cubriendo los flujos de **Ingreso** (`IngresoTest.java`), **Registro** (`RegisterAppiumTest.java`), **Login** (`LoginTest.java` — `AUT-LOG-01`) y **Vista de Perfil** (`ProfileTest.java` — `TC-P-AUT-01`).

- **Teléfono móvil físico:** **OBLIGATORIO** (conectado por USB con Depuración USB habilitada, servidor **Appium** iniciado en consola, variable `ANDROID_HOME` configurada, backend Django corriendo en `0.0.0.0:8000` y URL local descomentada en `app/build.gradle`).

### Preparación previa (Terminales separadas en CMD):
1. Compilar la APK de depuración y comprobar la conexión ADB:
   ```cmd
   cd E:\ispc\mobile\practica_final_regular\FlorAppMovil
   gradlew.bat assembleDebug
   adb devices
   ```
2. En otra ventana de CMD, iniciar el servidor Appium: