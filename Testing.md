| Documentos | Descripción |
|------------|-------------------------------------------------------------|
| [Plan de Pruebas](https://docs.google.com/document/d/1CpTFX1ShPrByQmJ5WfOoPoXpiX85eRLBTZM5mMKqPbs/edit?usp=sharing) | Documento marco que define la estrategia de QA, alcance, criterios de aceptación, herramientas y entornos de prueba. |
| [Planilla de Test Cases](https://docs.google.com/spreadsheets/d/1QFcWaQ9GHkIbHVMBObtZgB1HdLWV78gz/edit?usp=sharing&ouid=101996099339104488006&rtpof=true&sd=true) | Matriz detallada de casos de prueba con pasos de ejecución, datos de entrada, resultados esperados y estados. |
| [Reporte de Bugs](https://github.com/1Adevelopers/FlorAppMovil/milestone/4) | Registro y seguimiento de incidencias, errores visuales y fallos detectados, gestionados en el tablero Kanban. |
| [Accesibilidad](https://github.com/practica-ISPC-aplicaciones-para-moviles/aplicaciones-para-moviles-android-frontend/wiki/Informe-de-Accesibilidad-y-Usabilidad-(FlorAppMovil%E2%80%90Regular)) | Auditoría de usabilidad y estándares WCAG 2.2 AA (contraste, TalkBack, ScrollView y touch targets de 48dp). |
| [Pruebas Unitarias de ViewModel y Validador](https://drive.google.com/drive/folders/1Vm_M_vNkEumfKqujJDLM1DuDjRJcf2we) | Evidencias y reporte HTML ejecutable (ZIP) de los tests locales sobre `ContactoViewModel` y `ContactoValidador`. |
| [Pruebas de repositorio con MockWebServer](https://github.com/practica-ISPC-aplicaciones-para-moviles/aplicaciones-para-moviles-android-frontend/wiki/Pruebas-Unitarias-de-Red-y-Repositorio-con-MockWebServer-(%60ContactoRepositoryTest%60)) | Pruebas unitarias sobre `ContactoRepository` simulando respuestas HTTP (200 OK / 500 Error) en la PC sin backend real. |
| [Flujo crítico con Espresso y Screen Object](https://github.com/practica-ISPC-aplicaciones-para-moviles/aplicaciones-para-moviles-android-frontend/wiki/Flujo-critico-%E2%80%90-Espresso-y-Screen-Object) | Pruebas de UI instrumentadas en emulador/dispositivo para validar navegación y formularios de forma automatizada. |
| [Pruebas Automatizadas E2E de Login con Appium](https://github.com/practica-ISPC-aplicaciones-para-moviles/aplicaciones-para-moviles-android-frontend/wiki/Pruebas-automatizadas-con-Appium) | Suite de pruebas End-to-End (E2E) ejecutadas sobre la APK compilada para validar flujos de usuario completos. |
| [Pruebas automatizadas E2E de Registro con Appium](https://github.com/practica-ISPC-aplicaciones-para-moviles/aplicaciones-para-moviles-android-frontend/wiki/Pruebas-automatizadas-con-Appium-(Registro-de-Docentes)) | Pruebas de interfaz End-to-End en celular real con Appium para validar el alta de nuevos usuarios y las validaciones de registro. |
| [Pruebas automatizadas E2E de Ingreso con Appium](https://github.com/practica-ISPC-aplicaciones-para-moviles/aplicaciones-para-moviles-android-frontend/wiki/Pruebas-automatizadas-M%C3%B3viles-con-Appium-(Ingreso)) | Pruebas de interfaz End-to-End en celular real con Appium para validar el Ingreso de usuario. |
| [Pruebas Automatizadas de Seguridad API con Postman y Newman](https://github.com/practica-ISPC-aplicaciones-para-moviles/aplicaciones-para-moviles-android-frontend/wiki/Pruebas-Automatizadas-de-Seguridad-API-con-Postman-y-Newman) | Ejecución automatizada por consola (`FlorApp_Security_Collection.json`) validando acceso público `200 OK`, bloqueo anónimo `401`, emisión de tokens JWT (`profe@gmail.com`) y generación de reporte HTML (`htmlextra`). |
| [Suite de Pruebas Automatizadas del Servidor Django (APITestCase)](https://github.com/practica-ISPC-aplicaciones-para-moviles/aplicaciones-para-moviles-android-frontend/wiki/Suite-de-Pruebas-Automatizadas-del-Servidor-Django-(%60APITestCase%60)) | Pruebas automatizadas de integración en backend (`python manage.py test`) validando autenticación JWT, aislamiento de especies por docente, validación de contacto y bloqueo Anti-IDOR `403 Forbidden`. |


# Guía de Ejecución de Pruebas - FlorApp Móvil

Este documento detalla las instrucciones necesarias para ejecutar las **4 suites de pruebas automatizadas** y consultar los reportes de calidad del ecosistema FlorApp (Android Java 17 + Django REST Framework).

## Requisitos Previos y Configuración de Entorno
- Android Studio (versión Iguana o superior recomendada) y JDK 17 configurado en el proyecto.
- Python 3 con entorno virtual (`env`) configurado en el backend Django (`FlorAppMovilBack`).
- Node.js y **Newman CLI** (`newman` + `newman-reporter-htmlextra`) instalados globalmente para pruebas de API.
- **Configuración de conexión local en Android (`app/build.gradle` y `local.properties`):**
  1. Verificar en `local.properties` la IPv4 local de la PC donde corre Django (`florapp.ip=192.168.1.6`).
  2. Abrir `app/build.gradle`, **comentar la dirección de producción de PythonAnywhere** y **descomentar la dirección para conexión local**, luego ejecutar **Sync Now** en Gradle.
- **Requisito de Teléfono Móvil Físico según la Suite:**
  - **Suites 1, 3 y 4 (JUnit/MockWebServer, Postman/Newman y Django `APITestCase`):** Teléfono físico **NO REQUERIDO**.
  - **Suite 2 (Pruebas Instrumentadas Espresso y Accesibilidad):** Teléfono físico **OBLIGATORIO** conectado por USB (Android 8.0 / API 26 o superior, con Depuración USB habilitada).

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

Verifican en bloque los controles de acceso público (`200 OK` en `/api/flora/especies/`), rechazo anónimo (`401 Unauthorized` en `/api/usuarios/`), emisión de tokens JWT (`POST /api/token/` con `profe@gmail.com` / `123456`) y acceso autenticado a rutas protegidas (`200 OK` en `/api/flora/especies/mis-especies/`).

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
---

# Pruebas Unitarias de ViewModel y Validador (Contacto)

Esta sección documenta las pruebas unitarias locales para la lógica de presentación (`ContactoViewModel`) y la validación de formularios (`ContactoValidador`). Verifican el comportamiento reactivo de la interfaz y las reglas de negocio en la PC sin necesidad de encender un emulador, conectar un dispositivo físico ni levantar el backend Django.

| Dato | Valor |
| :--- | :--- |
| **Herramientas** | JUnit 4 + Mockito (`org.mockito:mockito-core:4.8.0`) + ArchTaskExecutor |
| **Lenguaje / Framework** | Java 17 + JUnit 4 |
| **Tipo de prueba** | Unitaria local en JVM (corre en la PC; **teléfono móvil físico NO requerido**) |
| **Clases probadas** | `com.ispc.florappmovil.ui.contacto.ContactoViewModel`<br>`com.ispc.florappmovil.util.ContactoValidador` |
| **Clases de test** | `app/src/test/java/com/ispc/florappmovil/ui/contacto/ContactoViewModelTest.java`<br>`app/src/test/java/com/ispc/florappmovil/util/ContactoValidadorTest.java` |
| **Responsables** | M. Florencia Lorenzati / Ignacio Bentivoglio / Darío Bosque |
| **Reportes** | [Capturas y Reporte HTML (Drive)](https://drive.google.com/drive/folders/1Vm_M_vNkEumfKqujJDLM1DuDjRJcf2we) |

---

## 1. ¿Qué es cada cosa y para qué sirven estas pruebas?

### Mockito y pruebas de ViewModel (`AUT-UNIT-02`)
Un `ViewModel` gestiona los estados de la interfaz gráfica a través de `LiveData`. Para probarlo de forma aislada sin depender del servidor ni de la base de datos real, se utiliza **Mockito** para crear un repositorio simulado (`@Mock`).
- El *mock* simula respuestas instantáneas (éxito o excepción de red) y se comprueba que el `ViewModel` exponga los mensajes correctos a la vista.

### Pruebas de validación (`AUT-UNIT-03`)
Son pruebas de lógica pura creadas con **JUnit 4**. Evalúan métodos estáticos o utilitarios (`ContactoValidador`) aplicando **clases de equivalencia y valores límite** para garantizar que los datos ingresados por el usuario cumplan el formato y longitud obligatoria (3 a 30 caracteres) antes de disparar peticiones hacia `/api/interacciones/`.

---

## 2. Capa probada: Lógica de presentación y validación

En el módulo de contacto, las pruebas unitarias locales cubren las capas previas al envío HTTP (complementadas en la capa de red por `ContactoRepositoryTest` con MockWebServer):

| Capa | Clase de Test | Técnica / Herramienta | Qué simula / verifica |
| :--- | :--- | :--- | :--- |
| **ViewModel** | `ContactoViewModelTest` (`AUT-UNIT-02`) | Mockito (`@Mock`) + `InstantTaskExecutorRule` | Simula la respuesta del repositorio y verifica la actualización reactiva del `LiveData` (`mensajeExito` / `mensajeError`). |
| **Validador** | `ContactoValidadorTest` (`AUT-UNIT-03`) | JUnit 4 (Lógica pura) | Verifica restricciones de formato, vacíos, longitud mínima (3 caracteres), longitud máxima (30 caracteres) y caracteres permitidos en el campo Nombre. |

---

## 3. Pruebas implementadas

### Suite 1: `ContactoViewModelTest` (`AUT-UNIT-02`)
- **Requerimiento / US:** `REQ-05` / `US-RF-05` / `CA-CTO-01`

| ID Automatización | Método de Test | Caso / Respuesta del Mock | Verificación y Criterio de Éxito |
| :--- | :--- | :--- | :--- |
| **AUT-UNIT-02a** | `enviarConsultaExito_actualizaEstadoExitoso` | El mock del repositorio retorna `true`. | `ContactoViewModel` expone en `mensajeExito` el texto *"¡Consulta enviada con éxito!"*. |
| **AUT-UNIT-02b** | `enviarConsultaError_actualizaEstadoError` | El mock del repositorio lanza una excepción (`IOException`). | `ContactoViewModel` captura el error y expone en `mensajeError` el texto *"Error al conectar con el servidor"*. |

---

### Suite 2: `ContactoValidadorTest` (`AUT-UNIT-03`)
- **Requerimiento / US:** `CA-CTO-03` / Tarea `[P2-03]`

| ID Automatización | Método de Test | Dato de entrada evaluado | Resultado esperado | Criterio de validación |
| :--- | :--- | :--- | :---: | :--- |
| **AUT-UNIT-03a** | `valorValido_retornaTrue` | `"Pedro Perez"` | **`true`** | Cumple con longitud (3–30 caracteres) y caracteres alfabéticos permitidos. |
| **AUT-UNIT-03b** | `valorVacio_retornaFalse` | `"   "` | **`false`** | Rechaza cadenas compuestas únicamente por espacios en blanco (`.trim()`). |
| **AUT-UNIT-03c** | `valorEnLimiteInferior_retornaTrue` | `"Ana"` | **`true`** | Cumple con el límite inferior exacto de 3 caracteres. |
| **AUT-UNIT-03d** | `valorFueraDeFormato_retornaFalse` | `"Pedro_#123"` | **`false`** | Rechaza caracteres especiales y números no permitidos. |
| **AUT-UNIT-03e** | `valorExcedeLongitudMaxima_retornaFalse` | Cadena > 30 caracteres | **`false`** | Rechaza entradas que superan el tope `max_length=30` definido en Django. |

---

## 4. Configuración en Gradle

En el archivo `app/build.gradle`, dentro del bloque `dependencies`:

```groovy
testImplementation 'junit:junit:4.13.2'
testImplementation 'org.mockito:mockito-core:4.8.0'
testImplementation 'androidx.arch.core:core-testing:2.1.0' // Regla para ejecutar LiveData de forma síncrona en JVM
```
> Nota: La dependencia `core-testing` proporciona la regla `@Rule public InstantTaskExecutorRule`, imprescindible para que los observadores de `LiveData` respondan de manera síncrona dentro de la prueba unitaria.

---

## 5. Ejecución de las pruebas

No requiere encender el backend de Django, ni conectar teléfono físico o emulador.

### Desde Android Studio
1. Navegar en la vista de proyecto a `app/src/test/java/com/ispc/florappmovil/`.
2. Hacer clic derecho sobre `ContactoViewModelTest.java` o `ContactoValidadorTest.java`.
3. Seleccionar **Run 'ContactoViewModelTest'** (o presionar `Ctrl + Shift + F10`).

### Desde la terminal CMD (Windows)
Ubicarse en la raíz del proyecto Android (`E:\ispc\mobile\practica_final_regular\FlorAppMovil`):
```cmd
:: Ejecutar únicamente la suite del ViewModel
gradlew.bat :app:testDebugUnitTest --tests "*ContactoViewModelTest"

:: Ejecutar únicamente la suite del Validador
gradlew.bat :app:testDebugUnitTest --tests "*ContactoValidadorTest"

:: Ejecutar la suite completa de pruebas unitarias locales
gradlew.bat :app:cleanTestDebugUnitTest :app:testDebugUnitTest
```

### Desde PowerShell / Terminal de Android Studio
```powershell
.\gradlew.bat :app:testDebugUnitTest --tests "*ContactoViewModelTest"
.\gradlew.bat :app:testDebugUnitTest --tests "*ContactoValidadorTest"
.\gradlew.bat :app:cleanTestDebugUnitTest :app:testDebugUnitTest
```

### Visualización del reporte HTML
El reporte consolidado se genera en `app/build/reports/tests/testDebugUnitTest/index.html`:
- **Desde CMD:** `start app\build\reports\tests\testDebugUnitTest\index.html`
- **Desde PowerShell:** `Start-Process "app\build\reports\tests\testDebugUnitTest\index.html"`

---

## 6. Resultado de la ejecución

| Fecha / Etapa | Entorno de Ejecución | Tests Ejecutados | Resultado | Evidencia |
| :---: | :--- | :---: | :---: | :--- |
| **12/10/2026** (Sprint 2) | Linux Lubuntu / Windows 10 — JVM 17 (Android Studio) | 6 de 6 pasaron | **100 % successful** (81 ms) | [Capturas y Reporte HTML (Drive)](https://drive.google.com/drive/folders/1Vm_M_vNkEumfKqujJDLM1DuDjRJcf2we) |
| **Diciembre 2026** (Cierre Final) | Windows 10 — Gradle CLI / JVM 17 (`[P2-03]` / `[P3-01]`) | 100 % aprobados (`0` fallos) | **BUILD SUCCESSFUL** | Sincronizado en `Testing.md` y planilla `QA Test Cases` |

```text
==============================================================================
BUILD SUCCESSFUL in 2s
21 actionable tasks: 6 executed, 15 up-to-date

Test Results:
[PASSED] ContactoViewModelTest > enviarConsultaExito_actualizaEstadoExitoso
[PASSED] ContactoViewModelTest > enviarConsultaError_actualizaEstadoError
[PASSED] ContactoValidadorTest > valorValido_retornaTrue
[PASSED] ContactoValidadorTest > valorVacio_retornaFalse
[PASSED] ContactoValidadorTest > valorEnLimiteInferior_retornaTrue
[PASSED] ContactoValidadorTest > valorFueraDeFormato_retornaFalse
[PASSED] ContactoValidadorTest > valorExcedeLongitudMaxima_retornaFalse

Tests completed, 0 failed, 0 skipped.
==============================================================================
```

---

## 7. Problemas frecuentes y soluciones

| Síntoma | Causa probable | Solución |
| :--- | :--- | :--- |
| `NullPointerException` al evaluar `LiveData` | El hilo de `LiveData` no está sincronizado en la JVM. | Agregar la regla `@Rule public InstantTaskExecutorRule instantExecutorRule = new InstantTaskExecutorRule();` en la clase de test. |
| `Cannot resolve symbol Mockito` | Falta la dependencia `mockito-core` o ejecutar Sync. | Revisar `app/build.gradle` y presionar **Sync Now** en Android Studio. |
| Test no detectado por Gradle | La clase de prueba quedó guardada en `src/main` o `src/androidTest`. | Asegurarse de que el archivo se encuentre bajo la ruta `app/src/test/java/...`. |