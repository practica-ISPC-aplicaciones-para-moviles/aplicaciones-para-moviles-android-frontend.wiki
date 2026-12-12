Se implementó una suite de pruebas automatizadas de interfaz de usuario (UI) utilizando **Appium**, **JUnit** y **Selenium WebDriver** para garantizar la correcta renderización e integridad de los componentes iniciales de **FlorApp** en dispositivos físicos.

---

##  Ficha Técnica del Caso de Prueba Automatizado (`TC-ING-AUT-01`)

| Campo | Detalle |
| :--- | :--- |
| **Título** | Validar visibilidad e integridad de componentes de bienvenida mediante Appium |
| **Código del Caso** | `TC-ING-AUT-01` |
| **Requerimiento** | `REQ-08` / `US-RF-01` |
| **Criterio de Aceptación** | **`CA-ING-AUT-03`** |
| **Módulo / Submódulo** | Autenticación / Pantalla de Ingreso (`IngresoActivity`) |
| **Tipo de Prueba** | Automatizada / UI Render |
| **Prioridad** | Alta |
| **Automatizable** | Sí (Implementado) |
| **Capa** | Frontend / Mobile UI |
| **Ambiente** | Mobile / Dispositivo Físico (Samsung Android) + Appium Server GUI[cite: 2] |
| **Etiquetas (#Tags)** | `#Appium` `#UIAutomation` `#JUnit` `#IngresoActivity` `#QA_AUT` |

---

##  Criterio de Aceptación Técnico (`CA-ING-AUT-03`)

> **Dado que** la prueba automatizada inicia la aplicación desde `SplashActivity` sin token JWT activo,  
> **Cuando** el script de Appium aguarde la transición a `IngresoActivity`,  
> **Entonces** el runner debe validar programáticamente mediante `WebDriverWait` la presencia y visibilidad (`isDisplayed() == true`) de los IDs `btnLogin`, `btnRegistrarse` y `btnInvitado`, finalizando la prueba con resultado **PASSED** (`exit code 0`).

---

##  Precondiciones y Configuración Técnica
1. Servidor de **Appium Server GUI** activo y escuchando peticiones[cite: 2].
2. Dispositivo móvil físico (Samsung) conectado vía depuración USB con la app instalada.
3. Configuración de actividad inicial en `AndroidManifest.xml`:
   * `com.ispc.florappmovil.ui.SplashActivity`
   * `android:exported="true"`

---

##  Pasos de Ejecución (Script Técnico)
1. Inicializar el driver de Appium (`AndroidDriver`) en el dispositivo objetivo.
2. Esperar de forma explícita la transición sincrónica desde `SplashActivity` hacia `IngresoActivity`.
3. Validar mediante aserciones programáticas (`assertTrue`) la presencia y renderizado visual de los componentes:
   * `btnLogin` (Botón Iniciar Sesión)
   * `btnRegistrarse` (Botón Registrarse)
   * `btnInvitado` (Botón Modo Invitado)

---

##  Resultados de Ejecución

* **Resultado Esperado:** El framework de automatización identifica los 3 elementos en la vista y completa el test sin excepciones de timeout o visibilidad.
* **Resultado Obtenido:** Ejecución exitosa en dispositivo físico. Consola de Appium Server confirma resultado limpio:  
  * Status: `OK (1 test)`[cite: 2]
  * Exit Code: `0`[cite: 2]
* **Estado:** **`PASSED` / APROBADO** [cite: 2]

> **Evidencia de Ejecución:**  
> ![Resultado de Appium](ingreso.apium.png)

---
<img width="1208" height="167" alt="ingreso apium" src="https://github.com/user-attachments/assets/0decadb7-2460-435f-ac1d-7fd1a0982f60" />


##  Aclaraciones de Calidad (QA)
* Este caso es de **verificación técnica de interfaz mediante código**.
* Es **independiente y no repetitivo** respecto a los casos de prueba funcionales de navegación o interacción manual, asegurando una separación limpia entre la documentación funcional y la automatización técnica.