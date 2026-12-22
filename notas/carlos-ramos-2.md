# Parte 0. Análisis
### Comprobación de los hashes para el custodio
``` bash
# 2026/12/14 18:10
```
 get-childitem -Path .\traidor.img\ -File -Recurse | get-filehash -Algorithm MD5
``` bash
Algorithm       Hash                                    Path
---------       ----                                    ----
MD5             DFDFBA2231E3FA409676B1B737474288   C:\Users\clrg0\Downloads\trai...
```
Get-FileHash .\traidor.img -Algorithm SHA1
```bash
Algorithm     Hash                                          Path
---------     ----                                          ----
SHA1          F476A81089A10F9D5393AA8C2F8BBCCDB87F7D3C E:\traidor.img\traidor.img
```
Get-FileHash .\traidor.img -Algorithm SHA256
``` bash
Algorithm       Hash                                    Path
---------       ----                                    ----
SHA256          66D6EE7A61EA7A986E8F6BB54B9986F79D95B5A0278BEF86678ED42ACE320D9B E:\traidor.img\traidor.img
```
![[hash-md5.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/hash-md5.png)
![[hash-sha1.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/hash-sha1.png)
![[hash-sha256.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/hash-sha256.png)

Herramienta usada --> Windows Powershell 5.1
### Módulos utilizados para sacar la información pertinente
- Recent Activity --> Extrae navegadores, USB conectados, programas ejecutados, documentos recientes y cuentas.
- Hash Lookup --> Calcula el hash de cada fichero, necesario para las fichas de hallazgos (tamaño y hash). Además permite descartar ficheros del sistema conocidos si usa una base NSRL.
- File Type Identification --> Identifica el tipo real de un fichero por su firma, no por su extensión. Es base para otros módulos.
- Extension Mismatch Detector --> Detecta ficheros cuya extensión no coincide con su contenido, típico de quien intenta camuflar documentos.
- Embedded File Extractor --> Extrae ficheros incrustados en otros (adjuntos de Office, ZIP, PDF), por si hay documentos de la empresa dentro de otros contenedores.
- Picture Analyzer --> Extrae metadatos EXIF de imágenes (fechas, GPS, dispositivo).
- Keyword Search --> Busca términos como _Ligueitor_, _Social Query_, _Palomitas_, nombres de la competencia o de viajes.
- Email Parser --> Analiza clientes de correo (PST, mbox, Thunderbird) y extrae mensajes y adjuntos.
- Encryption Detection --> Detecta ficheros cifrados o protegidos con contraseña, un indicio posible de ocultación de información.
- Interesting Files Identifier --> Marca ficheros que cumplen reglas que defines (por ejemplo, código fuente, .pst, documentos de proyectos).
- Data Source Integrity --> Verifica el hash de la imagen dentro de Autopsy.
- Yara Analyzer --> Busca patrones con reglas YARA.
- GPX Parser --> Extrae rutas y coordenadas de ficheros GPX.

### Consulta de zona horaria de Richard y zona horaria sobre la que trabaja el grupo
``` bash
# 2026/12/16 12:30
Herramientas usadas --> Windows Registry Recovery v3.1.3.0 y Autopsy v4.23.1
```
Viendo WRR y Autopsy, utilizando SYSTEM podemos deducir que la zona horaria en la que está el equipo es Europe/Madrid CET Romance Standard Time con el indicador de cambio de horario automático de verano.
![[p1-zona-horaria 1.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p1-zona-horaria.png)
![[p1.1-zona-horaria.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p1.1-zona-horaria.png)

El grupo trabajará sobre la zona horaria Europa/Madrid CET.

# Parte 1. Investigación

> [!NOTE] **1. ¿La imagen es íntegra?**
> ``` bash
> # 2026/12/14 18:10
> Herramienta usada --> Windows Powershell 5.1
> ```

Tras calcular los hashes de la imagen en MD5, SHA1 y SHA256 podemos visualizar que los hashes entregados por la aseguradora no son correctos por un número y/o letra. Eso nos puede dar a entender que ha habido un error en la copia de los hashes. En cuyo caso que sea así, no podríamos deducir si es íntegra o no, pero basándonos en los hashes entregados y los calculados no saldría íntegra.

Hashes que han entregado:
- **MD5:** `dfdfba2231e3fa409676b1b737474208`
- **SHA-1:** `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c`
- **SHA-256:** `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d96`

Hashes que he calculado y resultado:
``` bash
get-childitem -Path .\traidor.img\ -File -Recurse | get-filehash -Algorithm MD5
```
``` bash
Algorithm       Hash                                    Path
---------       ----                                    ----
MD5             DFDFBA2231E3FA409676B1B737474288   C:\Users\clrg0\Downloads\trai...
```
``` bash
Get-FileHash .\traidor.img -Algorithm SHA1
```
```bash
Algorithm     Hash                                          Path
---------     ----                                          ----
SHA1          F476A81089A10F9D5393AA8C2F8BBCCDB87F7D3C E:\traidor.img\traidor.img
```
``` bash
Get-FileHash .\traidor.img -Algorithm SHA256
```
``` bash
Algorithm       Hash                                    Path
---------       ----                                    ----
SHA256          66D6EE7A61EA7A986E8F6BB54B9986F79D95B5A0278BEF86678ED42ACE320D9B E:\traidor.img\traidor.img
```
![[hash-md5.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/hash-md5.png)
![[hash-sha1.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/hash-sha1.png)
![[hash-sha256.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/hash-sha256.png)

> [!NOTE] 2. ¿Qué **usuario** usaba Richard en el equipo y **cuándo inició sesión por última vez**?
> ``` bash
> # 2026/12/21 20:24
> Herramientas usadas --> Autopsy v4.23.1, FTK Imager v.8.3.0.27, Windows Registry Recovery v3.1.3.0 y DCode 5.7
> ```

Tras indagar dentro de Autopsy mediante el módulo principal del árbol de datos estilo FTK Imager podemos encontrarnos que hay un usuario llamado Richard.

![[p3.1-usuariorichard.png|365]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p3.1-usuariorichard.png)

Tras investigar también el módulo de OS Accounts dentro de Autopsy podemos observar como también se encuentra el usuario Richard, corroborando así que es un usuario legítimo y quien usa el equipo.

![[p3-usuariorichard.png|700]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p3-usuariorichard.png)

Al ver esas pruebas, podemos deducir que Richard es el usuario que usaba Richard en el equipo para todo.

Dentro de WRR y DCode utilizando el archivo SAM y SYSTEM extraídos de FTK Imager, podemos observar que la última hora del último inicio de sesión aparece dentro del Artifact Last logon dando así la fecha 22/02/2023 con hora 13:55:18.

![[p2-ultima-hora-iniciosesion 1.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p2-ultima-hora-iniciosesion.png)

> [!NOTE] 3. Nombre del equipo y versión del sistema operativo
> ``` bash
> # 2026/12/21 22:33
> Herramientas usadas --> Autopsy v4.23.1, FTK Imager v.8.3.0.27 y Windows Registry Recovery v3.1.3.0
> ```

Tras revisar Autopsy en el Artifact de Operating System Information, podemos observar que el nombre del equipo es `LADRONERA` y la versión del sistema operativo es `Windows 10 Pro Education N`.

![[p4.1-nombreequipo-versionso.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p4.1-nombreequipo-versionso.png)

Basándonos también en WRR usando el Artifact de SYSTEM y SOFTWARE, podemos ver el nombre del equipo y la versión del sistema operativo que tiene el equipo, teniendo así concordancia con lo que aparece en Autopsy.

![[p4-nombre-equipo-wrr.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p4-nombre-equipo-wrr.png)
![[p4.2-versionso-wrrr.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p4.2-versionso-wrrr.png)

> [!NOTE] 4. ¿Se conectó alguna memoria USB? ¿Cúal? ¿Cuándo?
> ``` bash
> # 2026/12/21 23:32
> Herramientas usadas --> Autopsy v4.23.1, FTK Imager v.8.3.0.27 y Windows Registry Recovery v3.1.3.0
> ```

Ruta completa de visualización --> SYSTEM\ROOT\MountedDevices

Visualizando herramientas como Autopsy en el Artifact USB Device Attached, podemos visualizar que han sido conectado 6 tipos de memorias distintas al equipo.

![[p5-usbdeviceattached-autopsy.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p5-usbdeviceattached-autopsy.png)

Para poder corroborarlo, si usamos WRR con el Artifact de SYSTEM yendo al Artifact dentro de este mismo llamado MountedDevices, podemos ver de nuevo los 6 tipos de memorias pero con los nombres codificados.

![[p5.1-usbconectados-wrr.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p5.1-usbconectados-wrr.png)

> [!NOTE] 5. ¿Usaba el equipo para **fines personales** en horario de trabajo? 
> ``` bash
> # 2026/12/21 23:55
> Herramientas usadas --> Autopsy v4.23.1
> ```

Visualizando el Artifact de Web History, podemos visualizar como Richard llega a utilizar 3 cuentas distintas. Una llamada Default para uso personal fuera del trabajo, otra sin nombre también de uso personal y otra llamada Richard, usada principalmente para el trabajo.

![[p6-usernamedefaultysinnombre.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p6-usernamedefaultysinnombre.png)
![[p6.1-usernamerichard.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p6.1-usernamerichard.png)

Tras ver esto, podemos deducir que sí , Richard usaba el equipo para usos personales en horario de trabajo, aunque hay varias dudas al respecto, ya que no sabemos con certeza su horario de trabajo.

>[!NOTE] 6. ¿Tenía previsto ir a algún sitio al dejar la empresa? ¿Cómo pensaba llegar?
>``` bash
># 2026/12/22 00:24
>Herramientas usadas --> Autopsy v4.23.1
>```

Tras observar el Artifact E-Mail Messages, podemos visualizar como Richard habla con un tal `Tom` sobre una subida de sueldo y un envío de un drive con "material" el cual no se puede saber qué es, con un tal `Phy` diciéndole que se iba a ir de la empresa y se iba a ir de vacaciones.

![[p7-correo1 1.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p7-correo1.png)
![[p7.1-correo2 1.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p7.1-correo2.png)
![[p7.2-correo3 1.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p7.2-correo3.png)

Viendo los Artifacts de Web History, podemos visualizar como busca vuelos a Las Islas Canarias y a las principales ciudades europeas a través de edreams, Vueling y Booking. De esta manera, podemos deducir de forma correcta que sí tenía previsto irse de la empresa y pretendía irse de vacaciones a Las Islas Canarios y/o las principales ciudades europeas en avión.

![[p7.3-sitiodondeseva 1.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p7.3-sitiodondeseva.png)

>[!NOTE] 7.  ¿Tenía configurado algún **navegador, aparte de los de Microsoft, que se abriera solo al iniciar sesión**.?
>``` bash
># 2026/12/22 12:58
>Herramientas utilizadas --> Autopsy v4.23.1 y Windows Registry Recovery v3.1.3.0
>```

Visualizando el artifact Run Programs dentro de Autopsy, podemos observar todos los programas que están configurados para arrancar al iniciar sesión en el equipo.

Podemos observar como aparece un tipo de navegador distinto: Opera. También, podemos observar como tiene descargado Firefox, pero no lo tiene configurado para que se abriera solo al iniciar sesión, comparado con Opera, el cual si lo tiene configurado de esa manera.

![[p8-navegadores-ajenos-microsoft.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p8-navegadores-ajenos-microsoft.png)
![[p8.1-navegadores-ajenos.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p8.1-navegadores-ajenos.png)

Tras ver esto analizando el artifact NTUSER.DATA, podemos deducir que Richard sí usaba y tenía configurado otro navegador aparte del navegador predeterminado de Microsoft cuando iniciaba sesión en el equipo.

>[!NOTE] 8. ¿**Envió información de la empresa por correo** a la competencia o a terceros?
>``` bash
># 2026/12/22 13:20
>Herramientas usadas --> Autopsy v4.23.1
>```

Tras observar dentro del Artifact E-Mail Messages, podemos encontrar dos correos de Richard hablando con `Tom` sobre vender información por Bitcoins, entregándole un enlace de drive y después de que `Tom` realizara el pago de Bitcoins, le entrega la contraseña.

Podemos observar que los propios correos indican que son información sobre algo. Estos mismos se llaman `Material`, `Sobre lo que hablamos el otro día` y `Cambios`. También, dentro de estos mismos correos, podemos observar como se van contestando entre ellos dando a entender cómo `Tom` va a comprar la información y cómo Richard va a venderla.

![[p9-correo-cambios.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p9-correo-cambios.png)
![[p9.1-correo-material.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p9.1-correo-material.png)
![[p9.2-correo-sobreloquehablamos.png]](https://github.com/carlosra0098/afi-ud2-empleado-infiel/blob/notas/carlos-ramos-2/capturas/p9.2-correo-sobreloquehablamos.png)

Tras contemplar estos correos y datos, podemos deducir que Richard sí enviaba correos con información de la empresa a terceros, pero no podemos incriminarlo, ya que no sabemos con certeza qué contiene ese enlace.
