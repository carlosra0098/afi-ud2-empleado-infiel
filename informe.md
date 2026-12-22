# Informe pericial: caso InnovaTech (`traidor.img`)

**Solicitante:** InnovaTech
**Peritos:** Esteban Altero, José Luis Reina, Coraima Medina y Carlos Ramos
**Fecha:** 22 de diciembre de 2026
**Anexo:** [`anexo-hallazgos.md`](anexo-hallazgos.md)

## Índice

- Resumen ejecutivo
- Informe técnico
  1. Objeto y alcance
  2. Evidencia, integridad y método
  3. Sistema analizado
  4. Resultados
  5. Línea temporal
  6. Discrepancias, limitaciones y declaración
  7. Conclusiones

---

# Resumen ejecutivo

**El encargo.** Revisar una copia del disco del ordenador que usaba Richard, desarrollador que dejó la empresa, para saber si se llevó o entregó información.

**Qué se ha encontrado**

- Desde la cuenta de correo usada en el equipo, Richard **negoció con una persona identificada como «Tom» la entrega de un material a cambio de dinero**.
- El 22 de febrero de 2023 le envió **primero un archivo de muestra** y, por la tarde, **un enlace de descarga protegido y la contraseña**.
- Esa madrugada se conectó al ordenador **una memoria externa**, y ese día se abrieron desde una segunda unidad del equipo archivos de un proyecto llamado *social-query*.
- Ese mismo día escribió que **dejaba la empresa**. Buscó viajes de Vigo a Las Palmas; no consta que llegara a comprarlos.
- Usó el ordenador para fútbol, música y la búsqueda de una película.

**Qué significa para la empresa**

Hay indicios serios de que se ofreció y entregó material a un tercero. **Todavía no está demostrado qué contenía**: no hemos accedido al enlace y el contenido de la muestra no está documentado. Tampoco sabemos quién es Tom, si es un competidor ni si llegó a pagar. Sin esos datos no puede afirmarse que saliera información de InnovaTech.

**Qué recomendamos**

1. Poner el caso en manos de los abogados antes de actuar contra Richard o contra terceros.
2. Conservar sin modificar el ordenador o disco original, la copia analizada y este informe.
3. Que los abogados pidan por vía legal la conservación y el acceso al archivo compartido y a las cuentas de correo. Nadie de la empresa debe abrir el enlace ni usar la contraseña por su cuenta.
4. Que InnovaTech identifique si el proyecto *social-query* es suyo, qué acceso tenía Richard y cuál era su horario.
5. Si Richard conserva accesos a sistemas de la empresa, retirarlos.

---

# Informe técnico

## 1. Objeto y alcance

El objeto es responder a ocho cuestiones: integridad de la imagen; usuario y último inicio de sesión; equipo y sistema operativo; memorias USB; uso personal; planes de viaje; navegadores de arranque automático; y envío de información a terceros.

El material examinado es la imagen forense `traidor.img`. **No se ha examinado el disco físico** ni se dispone de documentación sobre cómo se adquirió la imagen. Quedan fuera las cuentas en la nube, el contenido del enlace remitido, los equipos de terceros y la red de la empresa.

## 2. Evidencia, integridad y método

### 2.1. Evidencia

Origen: [descarga desde Google Drive](https://drive.google.com/file/d/1c3kj2XixUDt67-nSIZ0EPbzvznsYqDfu/view). Horas en Europe/Madrid.

| | `traidor.img.zip` | `traidor.img` |
|---|---|---|
| Tamaño | 18.742.971.982 bytes (17,4 GB) | 53.687.091.200 bytes (50,0 GB) |
| Obtención | Descargado el 10/12/2026 a las 21:12 | Descomprimida el 10/12/2026 a las 22:13 |
| MD5 | `DFDCF8AE8A29919B0172105DFF38E467` | `DFDFBA2231E3FA409676B1B737474288` |
| SHA-1 | `4D568F624FDDAEB348ED648F4FDF4CD81D8BFF79` | `F476A81089A10F9D5393AA8C2F8BBCCDB87F7D3C` |
| SHA-256 | `B0F2F1D42FAF049C1587E493012E0CABE2546ABF58463977BF822BD9965593E9` | `66D6EE7A61EA7A986E8F6BB54B9986F79D95B5A0278BEF86678ED42ACE320D9B` |

### 2.2. Método

Se calcularon los hashes de una copia local con Windows PowerShell 5.1 (`Get-FileHash`) y `certutil`. La imagen se abrió con Autopsy 4.23.1. Las colmenas del Registro y otros artefactos se extrajeron y se contrastaron con herramientas independientes. Las exportaciones de historial y correo se ordenaron y filtraron cronológicamente.

| Herramienta | Versión | Uso |
|---|---|---|
| Autopsy | 4.23.1 | Análisis de la imagen y extracción |
| FTK Imager | 8.3.0.27 | Extracción de archivos |
| Windows Registry Recovery (WRR) | 3.1.3.0 | Registro de Windows |
| Registry Explorer | No anotada | Contraste del Registro |
| Visor de eventos de Windows | No anotada | Inicios de sesión |
| DCode | 5.7 | Conversión de marcas temporales |
| Windows PowerShell | 5.1 | Cálculo de hashes |
| `certutil` | La del sistema | Cálculo de hashes |
| Google Sheets | Servicio web | Ordenación y filtrado |

No se anotaron la procedencia ni los hashes de los instaladores de las herramientas.

Módulos de Autopsy empleados: Data Source Integrity, Recent Activity, Hash Lookup, File Type Identification, Extension Mismatch Detector, Embedded File Extractor, Picture Analyzer, Keyword Search, Email Parser, Encryption Detection, Interesting Files Identifier, YARA Analyzer y GPX Parser. La ejecución de un módulo no implica que aportara hallazgos.

**Zona horaria.** El equipo estaba configurado en Europe/Madrid (*Romance Standard Time*, con horario de verano). Todo el informe usa esa zona; en febrero de 2023 corresponde a **CET (UTC+1)**.

## 3. Sistema analizado

| Dato | Valor |
|---|---|
| Nombre del equipo | `LADRONERA` |
| Sistema | Windows 10 Pro Education N, 64 bits, 22H2, compilación 19045 |
| Propietario registrado | `Richard` |
| Instalación | 20/02/2023 19:30:01 CET |
| Entorno | Máquina virtual VirtualBox (ratón virtual y `VBoxTray`) |

El sistema se instaló dos días antes de la última actividad. Su historial no cubre la etapa anterior de Richard en la empresa.

## 4. Resultados

Los códigos `H-xx` identifican las fichas de [`anexo-hallazgos.md`](anexo-hallazgos.md), donde corresponde documentar capturas, rutas, tamaños y hashes de cada hallazgo.

### 4.1. ¿La imagen es íntegra? (H-01)

| Algoritmo | Valor de referencia del encargo | Resultado |
|---|---|---|
| SHA-1 | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | Coincide |
| MD5 | `dfdfba2231e3fa409676b1b737474208` | Difiere en un carácter (penúltimo: `0` frente a `8`) |
| SHA-256 | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d96` | Difiere en el último carácter (`6` frente a `b`) |

**Respuesta: sí, la imagen coincide con la entregada según el SHA-1; las referencias MD5 y SHA-256 contienen, con toda probabilidad, errores de transcripción.** Un cambio en el archivo altera el hash por completo (efecto avalancha), no un solo carácter. La coincidencia exacta del SHA-1 lo corrobora. Debe solicitarse al emisor la rectificación escrita de las dos referencias.

### 4.2. ¿Qué usuario usaba Richard y cuándo inició sesión por última vez? (H-02)

**Respuesta: la cuenta local `Richard`; último inicio de sesión el 22/02/2023 a las 14:55:18 CET.**

- La cuenta consta en *OS Accounts* y en `C:\Windows\System32\config\SAM`, con perfil en `C:\Users\Richard\`.
- El SAM, leído con Registry Explorer, y el registro de eventos de inicio de sesión (local, no remoto) sitúan el acceso en ese instante.
- WRR muestra `13:55:18`. Lo interpretamos como UTC, una hora menos que CET (véase 6.1).

### 4.3. Nombre del equipo y sistema operativo (H-03)

**Respuesta: `LADRONERA`, Windows 10 Pro Education N (22H2, compilación 19045).**

Fuentes: *Operating System Information* de Autopsy y las colmenas `SYSTEM` (`ControlSet001\Control\ComputerName\ComputerName`) y `SOFTWARE` (`Microsoft\Windows NT\CurrentVersion`). `InstallDate` = `0x63F3BC29`. La primera página de bienvenida de Edge, a las 19:39:41, es coherente con la instalación.

### 4.4. ¿Se conectó alguna memoria USB? (H-04)

**Respuesta: sí, una Kingston DataTraveler, número de serie `002618525C8EF0B0E87D2853`.**

| Propiedad en `SYSTEM\ControlSet001\Enum\USBSTOR` | Valor (CET) |
|---|---|
| `0064`, primera instalación | 20/02/2023 21:09:49 |
| `0066`, última conexión | 22/02/2023 01:27:42 |
| `0067`, última retirada | Sin valor |

Los demás dispositivos identificados (concentrador interno y ratón virtual) no son memorias. La conexión **no demuestra que se copiaran archivos**.

**Unidad `E:` (H-05).** El historial registra accesos a `file:///E:/social-query-2.0/.../pom.xml` (22/02, 00:05:50 a 00:06:30) y a `file:///E:/social-query.7z` (17:06:40 y 17:06:55). Acreditan que se abrieron rutas en una unidad `E:`. **No está acreditado que `E:` fuera la Kingston**, ni que se comprimieran o copiaran archivos. Debe contrastarse con `MountedDevices` y con los accesos recientes.

### 4.5. ¿Usaba el equipo para fines personales en horario de trabajo? (H-06)

**Respuesta: consta uso personal; que fuera en horario laboral no puede afirmarse sin conocer la jornada.**

| Tema | Evidencia (CET) |
|---|---|
| Fútbol | 20/02, 19:43 a 21:17; 21/02, 14:11 a 18:51, con 10 vídeos de `@SpiderCule`; 22/02, 00:19 a 00:28 y 17:26 a 17:31 |
| Música rock y *heavy metal* | 20/02, 23:55; 22/02, 01:09 y 15:11 a 18:00, con 25 canciones en YouTube |
| Películas | 22/02, 15:29:30, `trabajo basura español download` en Firefox; acceso a webs de cine; reproductor incrustado de 15:39 a 15:41 |

Si la jornada incluía las tardes, hubo uso personal prolongado el 21 y el 22. El historial acredita páginas cargadas, no atención ni tiempo de visionado. No consta que se descargara la película.

### 4.6. ¿Tenía previsto ir a algún sitio y cómo pensaba llegar? (H-07)

**Respuesta: planificó un viaje en avión de Vigo (VGO) a Las Palmas de Gran Canaria (LPA) para un adulto. No consta compra ni reserva.**

Historial de Opera, 22/02/2023, 01:32:01 a 01:36:33:

- Vueling (01:32:36): ida y vuelta VGO–LPA, con fecha inicial 01/03/2023.
- Hoteles en Las Palmas, en Vueling (01:32:38) y Booking (01:36:33), con entrada el 01/03/2023.
- eDreams (01:33:43): VGO–LPA, ida el 11/03/2023 y vuelta el 18/03/2023.

Las fechas consultadas no coinciden, así que no puede fijarse el día del viaje. En los correos a «Phy» (01:40 y 15:25) anuncia que desaparecerá unos días y se irá de vacaciones, sin nombrar destino. Dos cuadernos mencionan además búsquedas de ciudades europeas; no se han documentado las URL y no se dan por acreditadas.

### 4.7. ¿Se abría solo algún navegador ajeno a Microsoft? (H-08)

**Respuesta: sí, Opera.**

En `C:\Users\Richard\NTUSER.DAT`, clave `Software\Microsoft\Windows\CurrentVersion\Run`:

- `Opera Stable` → `C:\Users\Richard\AppData\Local\Programs\Opera\launcher.exe`
- `OneDrive` (Microsoft)
- `MicrosoftEdgeAutoLaunch_…` (Microsoft, con `--no-startup-window`)

`RunOnce` y `StartupApproved\Run` no tienen entradas. La clave `Run` de `SOFTWARE` solo contiene `SecurityHealth` y `VBoxTray`. Firefox está instalado, pero no figura en el arranque.

### 4.8. ¿Envió información de la empresa a la competencia o a terceros? (H-09, H-10)

**Respuesta: envió a un tercero una muestra adjunta, un enlace protegido y su contraseña, en una negociación a cambio de dinero. No está acreditado que el contenido fuera de InnovaTech ni que Tom sea un competidor.**

Correo en Mozilla Thunderbird, `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\`, carpetas `INBOX` y `[Gmail]/Todos`. Cuenta de Richard: `proba1.seguridade@gmail.com` (*Richard Eduardo Warner*). Cuenta de «Tom»: `proba2.seguridade@gmail.com`.

| Momento (CET) | Contenido |
|---|---|
| 20/02, 20:53 a 21:16, *Sobre lo que hablamos el otro día* | Richard negocia un sueldo (de 38K a 45K como mínimo) y se habla de una «operación» ligada al material que pueda aportar |
| 22/02, 00:58 a 01:01, *Cambios* | Ofrece una muestra, pide rapidez, dinero y contrato; Tom acepta |
| 22/02, 01:06:44, *Re: Cambios* | Mensaje **con adjunto** («Ahí tienes.») |
| 22/02, 15:06:09, *material* | Enlace de Drive protegido; pide pago en bitcoin antes de dar la contraseña |
| 22/02, 15:08:59, *Re: material* | Tom responde «Hecho» y pide la contraseña |
| 22/02, 15:10:23, *Re: material* | Richard envía la contraseña (se recoge en la ficha H-10) |

Enlace remitido: `https://drive.google.com/file/d/1Uw8umw_mZJdLbXfjBQzeRkeEQqzz-3s0/view?usp=share_link`.

**Corroboración:** Opera registra la acción `init_share` sobre ese mismo identificador a las 15:01:28 y 15:01:49. Vincula el equipo con la compartición del archivo, pero no revela su contenido.

**Límites:** «Hecho» no acredita por sí solo un pago. Un cuaderno recoge una compensación de hasta 100.000 €, sin identificar el mensaje; la cifra queda pendiente de verificación. El enlace no se abrió.

## 5. Línea temporal

Todas las horas son **CET (UTC+1)**. † Ubicación habitual en Windows, no anotada durante el análisis. «Perfil» equivale a `C:\Users\Richard\`.

| Fecha y hora (con zona) | Qué hizo Richard | Artefacto y ruta | Herramienta |
|---|---|---|---|
| 20/02/2023 19:30:01 CET | Instalación de Windows (autor no determinado) | `SOFTWARE`, `InstallDate`; `C:\Windows\System32\config\SOFTWARE` (H-03) | WRR, DCode |
| 20/02/2023 19:39:41 CET | Primera bienvenida de Edge | Historial de Edge, perfil (H-03) | Autopsy |
| 20/02/2023 19:43 a 21:17 CET | Busca y consulta fútbol | Web Search y Web History, perfil (H-06) | Autopsy, Sheets |
| 20/02/2023 20:53 a 21:16 CET | Negocia sueldo y «operación» con Tom | Correo de Thunderbird (H-09) | Autopsy, Sheets |
| 20/02/2023 21:09:49 CET | Primera conexión de la Kingston | `SYSTEM`, USBSTOR `0064` (H-04) | WRR |
| 20/02/2023 23:55 CET | Busca *heavy metal classics* | Web Search, perfil (H-06) | Autopsy |
| 21/02/2023 14:11 a 18:51 CET | Fútbol: `barsa` (14:13), `spider cule` (14:29), vídeos | Web Search y Web History, perfil (H-06) | Autopsy, Sheets |
| 22/02/2023 00:05:50 a 00:06:30 CET | Abre `pom.xml` de *social-query-2.0* en `E:` | Web History (H-05) | Autopsy |
| 22/02/2023 00:19 a 00:28 CET | Consulta fútbol | Web Search y Web History (H-06) | Autopsy |
| 22/02/2023 00:58 a 01:01 CET | Ofrece una muestra; Tom acepta | Correo de Thunderbird (H-09) | Autopsy, Sheets |
| 22/02/2023 01:06:44 CET | Envía correo con adjunto | Correo de Thunderbird (H-09) | Autopsy |
| 22/02/2023 01:09 CET | Busca una lista de rock clásico | Web Search (H-06) | Autopsy |
| 22/02/2023 01:24 CET | Busca Google Drive | Web Search (H-10) | Autopsy |
| 22/02/2023 01:27:42 CET | Última conexión registrada de la Kingston | `SYSTEM`, USBSTOR `0066` (H-04) | WRR, DCode |
| 22/02/2023 01:30 CET | Busca cómo tener un monedero de bitcoin | Web Search (H-10) | Autopsy |
| 22/02/2023 01:32:01 a 01:36:33 CET | Busca vuelos y hotel | `AppData\Roaming\Opera Software\Opera Stable\History`, perfil (H-07) | Autopsy, Sheets |
| 22/02/2023 01:40 CET | Cuenta a Phy que deja la empresa | Correo de Thunderbird, *Me las piro* (H-07) | Autopsy |
| 22/02/2023 14:55:18 CET | Último inicio de sesión | `C:\Windows\System32\config\SAM`; `C:\Windows\System32\winevt\Logs\Security.evtx` † (H-02) | Registry Explorer, Visor de eventos |
| 22/02/2023 15:01:28 y 15:01:49 CET | Acción de compartir en Drive | Historial de Opera (H-10) | Autopsy |
| 22/02/2023 15:06:09 CET | Envía enlace y pide pago | Correo de Thunderbird (H-09) | Autopsy |
| 22/02/2023 15:08:59 CET | Recibe «Hecho» de Tom | Correo de Thunderbird (H-09) | Autopsy |
| 22/02/2023 15:10:23 CET | Envía la contraseña | Correo de Thunderbird (H-10) | Autopsy |
| 22/02/2023 15:11 a 18:00 CET | Busca y reproduce rock | Web Search y Web History (H-06) | Autopsy, Sheets |
| 22/02/2023 15:25 CET | Cuenta a Phy que ha discutido con su jefe al comunicar su marcha | Correo de Thunderbird (H-07) | Autopsy |
| 22/02/2023 15:29:30 CET | Busca una película; unos minutos después, un reproductor | Historial de Firefox, `places.sqlite` (H-06) | Autopsy |
| 22/02/2023 15:39 a 15:41 CET | Carga un reproductor de cine en línea | Historial de Firefox (H-06) | Autopsy |
| 22/02/2023 17:06:40 y 17:06:55 CET | Accede a `E:/social-query.7z` | Web History (H-05) | Autopsy |
| 22/02/2023 17:26 a 17:31 CET | Consulta fútbol | Web History (H-06) | Autopsy |

Sin hora anotada: creación de la carpeta de Opera (20/02/2023) e instalación de Firefox.

## 6. Discrepancias, limitaciones y declaración

### 6.1. Discrepancias

| Hecho | Valores | Criterio |
|---|---|---|
| Último inicio de sesión | 13:55:18 y 14:55:18 | Prevalece 14:55:18 CET, por el registro de eventos y el SAM; 13:55:18 se interpreta como UTC. Un acceso a `login.live.com` anotado a las 13:55:53 CET apoyaría la otra lectura. **Debe verificarse el valor UTC en origen de los tres registros antes de la firma.** |
| Última conexión USB | 00:27:42 y 01:27:42 | Mismo instante: UTC y CET |
| Dispositivos USB | Tres o seis, según el cuaderno | Solo se acredita una memoria, por `USBSTOR`. `MountedDevices` lista volúmenes, no solo memorias. Revisar el recuento de Autopsy |
| Perfil `Default` | Interpretado como otro usuario | Lo consideramos el nombre de un perfil de navegador, no una cuenta de Windows. Confirmar con la ruta de origen |

### 6.2. Limitaciones

- La cuenta y el correo identifican actividad bajo la identidad de Richard, **no quién estaba físicamente ante el equipo**.
- No se conoce el horario laboral ni el inventario de información confidencial de InnovaTech.
- No están documentados el nombre ni el contenido del adjunto, ni el contenido del enlace.
- No se han recogido resultados de metadatos EXIF, geolocalización, cifrado ni reglas YARA.
- No consta un cálculo de hash al cierre del análisis.
- La rectificación de los hashes de referencia y la documentación de adquisición siguen pendientes.

### 6.3. Declaración de los peritos

Declaramos que hemos actuado con objetividad, considerando tanto lo que apoya como lo que limita la sospecha, y que las conclusiones se refieren únicamente a la evidencia examinada.

| Esteban Altero | José Luis Reina | Coraima Medina | Carlos Ramos  |
| -------------- | --------------- | -------------- | ------------- |
| Firma: Esteban | Firma: Jose     | Firma: Coraima | Firma: Carlos |

## 7. Conclusiones

Richard negoció con «Tom» desde el 20/02/2023 y el día 22 le envió una muestra adjunta (01:06).
Después buscó vuelos (01:32), anunció su marcha (01:40) y envió un enlace protegido (15:06) y su contraseña (15:10).
Quedan probados los envíos desde su cuenta; no el contenido, que fuera de InnovaTech, el pago ni quién es Tom.
La memoria USB y los accesos a *social-query* son indicios relacionados, sin prueba de copia ni de que salieran por esa vía.
