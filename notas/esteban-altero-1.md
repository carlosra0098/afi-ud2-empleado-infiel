## Parte 1: Investiga
### Pregunta 1 · Si la imagen que les damos es íntegra

- **Artefacto:** Imagen forense completa `traidor.img` y hashes de referencia (MD5, SHA-1 y SHA-256).
- **Herramienta y versión:** `PowerShell Get-FileHash [Major 5, Minor 1, Build 26100, Revision 10248]`.
- **Qué hice exactamente:** Calculé los hashes criptográficos MD5, SHA-1 y SHA-256 de mi copia local de `traidor.img` antes de iniciar el análisis y los comparé carácter a carácter con los hashes de referencia facilitados en la entrega a través de Powershell.
- **Qué salió:**
  - **SHA-1:** Coincidencia exacta (100 %).
    - Referencia: `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c`
    - Calculado:  `F476A81089A10F9D5393AA8C2F8BBCCDB87F7D3C`

![comparacion_sha1](../capturas/comparacion_sha1.png)

  - **MD5:** Difiere únicamente en **1 carácter** (`[ej. posición 30: '0' --> '8']`).
    - Referencia: `dfdfba2231e3fa409676b1b737474208`
    - Calculado:  `DFDFBA2231E3FA409676B1B737474288`

![](../capturas/comparacion_md5.png)

  - **SHA-256:** Difiere únicamente en **1 carácter** (`[ej. posición última: '6' --> 'B']`).
    - Referencia: `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d96`
    - Calculado:  `66D6EE7A61EA7A986E8F6BB54B9986F79D95B5A0278BEF86678ED42ACE320D9B`

![](../capturas/comparacion_sha256.png)

- **Conclusión y corroboración: La imagen `traidor.img` es íntegra y válida para el análisis**. Si la imagen hubiera sido modificada o corrompida por tan solo un bit, los hashes hubieran sido completamente diferentes por el **efecto avalancha**. Además, la coincidencia exacta del algortimo **SHA-1** actúa como segunda fuente de corroboración y verifica que la discrepancia en los hashes MD5 y SHA-256 se debe a un **error humano de transcripción**.

### Pregunta 2 · Qué usuario usaba Richard en el equipo y cuándo inició sesión por última vez

- **Artefacto:** Colmena del Registro `SAM` (`C:\Windows\System32\config\SAM`).
- **Herramienta y versión:** **Autopsy 4.23.1** (localización y extracción) y **Windows Registry Recovery (WRR) 3.1.3.0** (análisis de la colmena).
- **Qué hice exactamente:** Localicé el archivo `SAM` dentro de la partición del sistema en Autopsy, lo extraje a mi equipo el 18/12/2026 a las 11:00 y lo abrí con Windows Registry Recovery (WRR) para inspeccionar las cuentas locales de usuario y sus marcas temporales de inicio de sesión.

![](../capturas/extraccion_sam.png)

- **Qué salió:**
	- Nombre de usuario local: **`Richard`**
	- Último inicio de sesión (*Last Logon*): **`22/02/2023 13:55:18 CET`**.

![](../capturas/usuarios_wrr.png)

- **Conclusión y corroboración:** Richard operaba en el equipo bajo la cuenta local **`Richard`** y su último inicio de sesión se produjo el **22 de febrero de 2023 a las 13:55:18 CET**. Este hallazgo se corrobora con una segunda fuente: en el historial de navegación (`Web History`) se registra actividad automática de autenticación contra `login.live.com` apenas 35 segundos después (**`2023-02-22 13:55:53 CET`**), y todos los perfiles de navegadores y descargas analizados residen en `C:\Users\Richard\`.

![](../capturas/login_live_com.png)

### Pregunta 3 · El nombre del equipo y la versión del sistema operativo

- **Artefacto:** Colmenas del Registro `SYSTEM` (`C:\Windows\System32\config\SYSTEM`) y `SOFTWARE` (`C:\Windows\System32\config\SOFTWARE`).
- **Herramienta y versión:** **Autopsy 4.23.1** (localización y extracción), **Windows Registry Recovery (WRR) 3.1.3.0** (análisis de colmenas) y **DCode 5.7** (decodificación de fecha).
- **Qué hice exactamente:** Localicé y extraje desde Autopsy las colmenas `SYSTEM` (18/12/2026 a las 11:15) y `SOFTWARE` (18/12/2026 a las 11:20). Las abrí en WRR para consultar el nombre del equipo en `SYSTEM` (`ControlSet001\Control\ComputerName\ComputerName`), y los datos del sistema operativo en `SOFTWARE` (`Microsoft\Windows NT\CurrentVersion`). Por último, convertí el valor hexadecimal `InstallDate` (`0x63F3BC29`) de tiempo Unix a fecha legible.
- **Qué salió:**
  - Hostname (`ComputerName`): `LADRONERA`

![](../capturas/computername.png)

  - Sistema operativo (`ProductName`): `Windows 10 Pro Education N`

![](../capturas/productname.png)

  - Número de compilación (`CurrentBuildNumber`): `19045` (`CompositionEditionID`: `EnterpriseN`)

![](../capturas/numeros_compilacion.png)

  - Propietario registrado (`RegisteredOwner`): `Richard`

![](../capturas/registeredowner.png)

  - Fecha de instalación (`InstallDate`): `0x63F3BC29` (`1676917801`) → `20/02/2023 18:30:01 UTC` (`20/02/2023 19:30:01 CET`)

![](../capturas/installdate_wrr.png)

![](../capturas/installdate_autopsy.png)

![](../capturas/fecha_dcode.png)

También se corroboró mediante PowerShell:

![](../capturas/decodificacion_installdate_powershell.png)
 
- **Conclusión y corroboración:** El equipo tiene el nombre **`LADRONERA`** y ejecuta **Windows 10 Pro Education N de 64 bits (compilación 19045)**, instalado el **20 de febrero de 2023 a las 19:30:01 CET**. La fecha de instalación se corrobora con una segunda fuente: en el historial y descargas de Microsoft Edge (`Web History` y `Web Downloads`), la primera pantalla de bienvenida del navegador (`microsoftedgewelcome.microsoft.com`) se registra apenas 9 minutos después de la instalación (`20/02/2023 19:39:41 CET`).

![](../capturas/microsoftedgewelcome.png)

### Pregunta 4 · Si conectó alguna memoria USB, cuál y cuándo
- **Artefacto:** Colmena del Registro `SYSTEM` (`C:\Windows\System32\config\SYSTEM`, clave `ControlSet001\Enum\USBSTOR\Disk&Ven_Kingston&Prod_DataTraveler_3.0&Rev_\002618525C8EF0B0E87D2853&0\Properties\{83da6326-97a6-4088-9453-a1923f573b29}`).
- **Herramienta y versión:** Autopsy 4.23.1 (extracción de colmena) y Windows Registry Recovery (WRR) 3.1.3.0 (análisis de `USBSTOR`).
- **Qué hice exactamente:** Localicé el dispositivo en la clave `USBSTOR` dentro de la colmena `SYSTEM` en WRR, identifiqué el modelo y número de serie, y consulté las subclave de propiedades `0064` (primera instalación), `0066` (última conexión) y `0067` (última desconexión). Convertí los valores binarios en formato *Windows FILETIME* (64 bits, *little-endian*, UTC) a fecha y hora legible en CET (UTC+1).
- **Qué salió:**
  - Fabricante y modelo: `Kingston DataTraveler 3.0` (`Disk&Ven_Kingston&Prod_DataTraveler_3.0&Rev_`)

![](../capturas/usb_fabricante_modelo.png)

  - Número de serie: `002618525C8EF0B0E87D2853&0`

![](../capturas/usb_nserie.png)

  - Primera instalación (`0064`): `80 39 65 49 67 45 D9 01` → `20/02/2023 20:09:49 UTC` (`20/02/2023 21:09:49 CET`)

![](../capturas/fecha_instalacion_usb.png)

![](../capturas/decode_fecha_instalacion_usb.png)

  - Última conexión (`0066`): `40 81 30 7A 54 46 D9 01` → `22/02/2023 00:27:42 UTC` (`22/02/2023 01:27:42 CET`)

![](../capturas/fecha_ult_conexion_usb.png)

![](../capturas/decode_fecha_ult_conexion_usb.png)

  - Última desconexión (`0067`): Sin valor registrado (vacío).

![](../capturas/no_fecha_ult_desconexion_usb.png)

- **Conclusión y corroboración:** Sí, Richard conectó una memoria USB **Kingston DataTraveler 3.0** (número de serie `002618525C8EF0B0E87D2853`) por primera vez el **20/02/2023 a las 21:09:49 CET** y por última vez el **22/02/2023 a las 01:27:42 CET** (sin registro de desconexión en `0067`). Este hallazgo se corrobora con una segunda fuente: en el historial de navegación (`Web History`) se registran accesos directos a la unidad externa **`E:`** el **22/02/2023 entre las 00:05:50 y las 00:06:30 CET** (`file:///E:/social-query-2.0/.../pom.xml`) y nuevamente a las **17:06:40 y 17:06:55 CET** (`file:///E:/social-query.7z`), lo que confirma el uso del almacenamiento externo para manipular y comprimir código de la empresa.

![](../capturas/disco_e1.png)

![](../capturas/disco_e2.png)

### Pregunta 5 · Si usaba el equipo para fines personales en horario de trabajo

- **Artefacto:** Artefactos de navegación y multimedia de Autopsy (`Web History`, `Web Search`, `Web Downloads`, `Audio` y `Videos`), procedentes de Opera, Mozilla Firefox (`places.sqlite`) y Microsoft Edge, en el perfil `C:\Users\Richard\`.
- **Herramienta y versión:** Autopsy 4.23.1 (extracción y exportación a CSV) y Google Sheets (ordenación cronológica y filtrado por palabras clave y dominios).
- **Qué hice exactamente:** Exporté desde Autopsy los registros de historial web (496), búsquedas web (80), descargas (154), audios (402) y vídeos (18) del usuario `Richard`. Ordené los registros cronológicamente en zona horaria **CET (UTC+1)** entre el 20 y el 22 de febrero de 2023 y filtré por términos relacionados con fútbol, música rock, películas y ocio, contrastando además si existían archivos multimedia personales guardados en el disco local.
- **Qué salió:**
  - **Fútbol (FC Barcelona):**
    - Lun 20/02 (19:43–21:17 CET): búsqueda `mundo deportivo`, lectura de `mundodeportivo.com` y vídeos de fútbol en YouTube.

![](../capturas/busqueda_mundo_deportivo.png)

![](../capturas/lectura_futbol.png)

    - **Mar 21/02 (14:11–18:51 CET):** búsqueda `barsa` (14:13), lectura de `marca.com` y `sport.es`, búsqueda `spider cule` (14:29) y reproducción consecutiva de **10 vídeos** del canal `@SpiderCule` durante más de 4 horas seguidas.

![](../capturas/youtube_futbol.png)

    - **Mié 22/02 (00:19–00:28 y 17:26–17:31 CET):** búsqueda `elmundo deportivo` y consultas en `mundodeportivo.com` y `sport.es`.

![](../capturas/futbol_dia_22.png)

  - **Música rock y heavy metal:**
    - **Mié 22/02 (15:11–18:00 CET):** búsquedas `rock songs` y `rock playlist` en YouTube, con reproducción ininterrumpida durante casi 3 horas de **25 canciones** (Nirvana, AC/DC, Pink Floyd, Rammstein, etc.).

![](../capturas/musica_dia_22.png)

  - **Películas (streaming, sin descarga local):**
    - **Mié 22/02 (15:29:30 CET, Firefox):** búsqueda en Google de `trabajo basura español download` (*Office Space*, 1999) y acceso inmediato a portales de cine online (`rebeldemule.org`, `cine24h.net` y enlace de Cuevana en `new.c.mi.com`).

![](../capturas/trabajo_basura.png)

    - **Mié 22/02 (15:39–15:41 CET, Firefox):** múltiples redirecciones del reproductor embebido (`hqq.to` y `ak.phumpauk.com`) desde `cine24h.net`.

![](../capturas/ak_phumpauk_com.png)

- **Conclusión y corroboración:** **Sí**, queda demostrado que Richard utilizó el portátil de la empresa para fines personales de forma prolongada en horario laboral (destacando las tardes del martes 21/02 entre las 14:11 y las 18:51 CET, y del miércoles 22/02 entre las 15:11 y las 18:00 CET). Se confirman sus aficiones al **fútbol** y al **rock**, así como el intento de ver **películas** en streaming (sin almacenar ficheros multimedia locales). La conclusión queda corroborada cruzando **tres fuentes independientes**: `Web Search` (intencionalidad directa al teclear las búsquedas), `Web History` (reproducción continuada en YouTube y redirecciones de `cine24h.net`).

### Pregunta 6 · Si tenía previsto ir a algún sitio tras dejar la empresa y cómo pensaba llegar

- **Artefacto:** Historial de navegación (`Web History`, navegador **Opera**, perfil `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History`) y correos electrónicos (`E-Mail Messages`, cuenta `proba1.seguridade@gmail.com`).
- **Herramienta y versión:** Autopsy 4.23.1 (extracción y exportación a CSV) y Google Sheets (filtrado y análisis de parámetros de URL).
- **Qué hice exactamente:** Filtré el historial web exportado de Autopsy por términos y dominios relacionados con viajes (`vueling`, `edreams`, `booking`, `viajar`, `LPA`, `VGO`) en zona horaria **CET (UTC+1)** y analicé los parámetros GET y fragmentos de las URLs.
- **Qué salió:**
  - Toda la actividad se concentra la madrugada del **miércoles 22/02/2023 entre las 01:32:01 y las 01:36:33 CET** en el navegador **Opera**:
	  - **Vueling (`tickets.vueling.com`, 01:32:36 CET):** Búsqueda de vuelo de ida y vuelta (`RadioButtonMarketStructure=RoundTrip`) desde **Vigo** (`departureStationCode1=VGO`) hasta **Las Palmas de Gran Canaria** (`arrivalStationCode1=LPA`) para **1 adulto** (`ADT=1`, `CHD=0`, `INFANT=0`), con fecha inicial `2023-3` día `1` (1 de marzo de 2023).
	    ![](../capturas/vueling.png)
	  - **Alojamiento (`hotel.vueling.com` y `booking.com`, 01:32:38 y 01:36:33 CET):** Consulta de hoteles en **Las Palmas de Gran Canaria** (`iata=LPA`, `checkin=2023-03-01`, `group_adults=1`).
	    ![](../capturas/booking.png)
	  - **eDreams (`edreams.es`, 01:33:43 CET):** Búsqueda de vuelo de ida y vuelta (`type=R`) `from=VGO;to=LPA` con salida el **11 de marzo de 2023** (`dep=2023-03-11`) y regreso el **18 de marzo de 2023** (`ret=2023-03-18`) para **1 adulto**.
	    ![](../capturas/edreams.png)

- **Conclusión y corroboración:** **Sí**, Richard tenía previsto viajar a **Las Palmas de Gran Canaria (`LPA`)** y pensaba llegar **en avión desde el aeropuerto de Vigo (`VGO`)** en un vuelo de ida y vuelta para una sola persona, consultando también alojamiento en destino. No obstante, al no existir registro de pago ni correo de confirmación, únicamente queda acreditada la planificación y el inicio del proceso de reserva, no la compra definitiva.

### Pregunta 7 · Si tenía configurado algún navegador, aparte de los de Microsoft, que se abriera solo al iniciar sesión

- **Artefacto:** Colmenas del Registro `NTUSER.DAT` (`C:\Users\Richard\NTUSER.DAT`, claves `Software\Microsoft\Windows\CurrentVersion\Run` y `Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\Run`) y `SOFTWARE` (`C:\Windows\System32\config\SOFTWARE`, clave `Microsoft\Windows\CurrentVersion\Run`).
- **Herramienta y versión:** Autopsy 4.23.1 (localización y extracción de colmenas) y Windows Registry Recovery (WRR) 3.1.3.0 (análisis de claves de autoarranque).
- **Qué hice exactamente:** Extraje las colmenas `NTUSER.DAT` y `SOFTWARE` desde Autopsy y las abrí en WRR. Revisé las entradas de autoarranque en `Run` y `RunOnce` tanto a nivel de usuario (`NTUSER.DAT`) como de equipo (`SOFTWARE`), y comprobé la clave `StartupApproved\Run` en `NTUSER.DAT` para verificar si algún elemento había sido deshabilitado por el usuario desde el Administrador de tareas. También comprobé las carpetas de inicio (*Startup*) en Autopsy.
- **Qué salió:**
  - En `NTUSER.DAT\Software\Microsoft\Windows\CurrentVersion\Run`:
    - `Opera Stable` (`REG_SZ`) → `C:\Users\Richard\AppData\Local\Programs\Opera\launcher.exe`
    - `OneDrive` (`REG_SZ`) → `"C:\Users\Richard\AppData\Local\Microsoft\OneDrive\OneDrive.exe" /background`
    - `MicrosoftEdgeAutoLaunch_E6E0F87A7AA9...` (`REG_SZ`) → `"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --no-startup-window --win-session-start /prefetch:5`
      ![](../capturas/currentversion_run.png)
  - En `NTUSER.DAT\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\Run`: Sin entradas (vacía).
    
    ![](../capturas/startupapproved_run.png)
  - En `SOFTWARE\Microsoft\Windows\CurrentVersion\Run`: Únicamente `SecurityHealth` (`%windir%\system32\SecurityHealthSystray.exe`) y `VBoxTray` (`%SystemRoot%\system32\VBoxTray.exe`).
    
    ![](../capturas/software_currentversion_run.png)

- **Conclusión y corroboración:** **Sí**, el navegador **Opera** estaba configurado para abrirse automáticamente al iniciar sesión en la cuenta de `Richard`, mediante la entrada `Opera Stable` apuntando directamente a `launcher.exe` sin parámetros de ejecución en segundo plano (a diferencia de Microsoft Edge, que incluye `--no-startup-window` para precargarse oculto). Que `StartupApproved\Run` esté vacía confirma que el usuario no deshabilitó este autoarranque, y la ausencia de otras entradas en `SOFTWARE` descarta a Firefox o a otros navegadores. Este hallazgo se corrobora con los artefactos de `Web History` en Autopsy, donde Opera figura como el navegador principal de uso diario dentro del perfil `C:\Users\Richard\`.

### Pregunta 8 · Si envió información de la empresa por correo a la competencia o a terceros

- **Artefacto:** Mensajes de correo electrónico (`Data Artifacts → E-Mail Messages`) extraídos del perfil de **Mozilla Thunderbird** de la cuenta `proba1.seguridade@gmail.com` (carpetas `/imap.gmail.com/INBOX` y `/imap.gmail.com/[Gmail]/Todos`), dentro de `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\`.
- **Herramienta y versión:** Autopsy 4.23.1 (análisis de correo y exportación a hoja de cálculo) y Google Sheets (ordenación cronológica y filtrado por remitente/destinatario).
- **Qué hice exactamente:** Localicé y revisé los correos electrónicos almacenados en el perfil de Thunderbird configurado por el usuario en el equipo. Exporté las tablas de `INBOX` y `[Gmail]/Todos`, filtré las comunicaciones de febrero de 2023 en zona horaria **CET (UTC+1)** y reconstruí la secuencia completa de envío de información hacia cuentas externas, verificando adjuntos, enlaces y contraseñas.
- **Qué salió:**
  - **Cuenta utilizada por Richard:** `proba1.seguridade@gmail.com` (*Richard Eduardo Warner*).
    ![](../capturas/proba1.png)
  - **Destinatario externo principal:** `proba2.seguridade@gmail.com` (se identifica como *"Tom"*).
    ![](../capturas/proba2.png)
  - **Secuencia cronológica de la negociación y fuga (CET):**
    - **20/02/2023 (20:53 – 21:16):** Hilo *«Sobre lo que hablamos el otro día»*. Richard negocia su salida (pide pasar de 38K a al menos 45K) y ambos abordan una *"operación"* condicionada al material que Richard pueda aportar.
      ![](../capturas/eamil_sobre_lo_que_hablamos_el_otro_dia.png)
    - **22/02/2023 (00:58 – 01:01):** Hilo *«Cambios»*. Richard propone enviar **una muestra** para fijar precio y exige rapidez; Tom acepta.
      ![](../capturas/email_cambios.png)
    - **22/02/2023 (01:06:44):** *«Re: Cambios»* (`proba1` → `proba2`, **`Has Attachments: Yes`**). **Primer envío de información:** Richard adjunta la muestra directamente al correo (*Ahí tienes.*).
      ![](../capturas/email_re_cambios.png)
      
      ![](../capturas/email_adjuntos_re_cambios.png)
    - **22/02/2023 (15:06:09):** *«material»* (`proba1` → `proba2`). Richard remite el enlace de Google Drive `https://drive.google.com/file/d/1Uw8umw_mZJdLbXfjBQzeRkeEQqzz-3s0/view?usp=share_link`, indicando que está protegido por contraseña.
      ![](../capturas/email_material.png)
      
    - **22/02/2023 (15:08:59):** *«Re: material»* (`proba2` → `proba1`). Tom confirma (*«Hecho»*) y solicita la contraseña.
      ![](../capturas/email_material2.png)
    - **22/02/2023 (15:10:23):** *«Re: material»* (`proba1` → `proba2`). Richard envía la contraseña del archivo: **`pa$$word @|`**.
      ![](../capturas/email_material_password.png)
      
- **Conclusión y corroboración:** **Sí**, queda probado de forma concluyente que Richard negoció y envió información confidencial de la empresa por correo electrónico a un tercero externo (*Tom*, `proba2.seguridade@gmail.com`) a cambio de una compensación de hasta **100.000 €**, realizando dos entregas: una muestra adjunta el **22/02/2023 a las 01:06:44 CET** y el material completo mediante enlace protegido con contraseña (`pa$$word @|`) el **22/02/2023 entre las 15:06 y las 15:10 CET**. Esta conclusión queda sólidamente corroborada con **múltiples fuentes independientes** del historial web (`Web History` y `Web Search`):
  1. **Coincidencia exacta del archivo en Google Drive:** Cinco minutos antes del envío del enlace (`22/02 15:01:28` y `15:01:49 CET`), Opera registra la acción `init_share` sobre exactamente el mismo identificador de recurso (`1Uw8umw_mZJdLbXfjBQzeRkeEQqzz-3s0`).
     ![](../capturas/googledrive.png)

  2. **Preparación del código en la unidad externa `E:`:** Menos de una hora antes de ofrecer la muestra (`22/02 00:05–00:06 CET`), se registran accesos al proyecto `file:///E:/social-query-2.0/.../pom.xml`, y posteriormente al comprimido `file:///E:/social-query.7z` (`17:06:55 CET`).
     ![](../capturas/disco_e_muestra.png)
