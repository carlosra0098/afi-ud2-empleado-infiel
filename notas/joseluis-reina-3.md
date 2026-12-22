# Notas de trabajo:
## Módulos utilizados:

<pre>
<b>Data Source Integrity:</b>
<b>¿Qué hace?</b>
Verifica los valores hash del origen de datos para garantizar que la evidencia no haya sido alterada durante el análisis.

<b>¿Por qué lo uso?</b>
Con esto el usuario puede comprobar más fácilmente la integridad de la imagen del disco adquirida.
</pre>

<pre>
<b>Recent Activity:</b>
<b>¿Qué hace?</b>
Extrae y muestra los archivos abiertos o modificados recientemente, así como el historial de navegación web y dispositivos USB, para establecer una línea temporal de la actividad del usuario.

<b>¿Por qué lo uso?</b>
En el encargo nos pide, entre otras cosas que averigüemos si se conecto alguna memoria USB. Además una parte importante es el cuando de los datos, información que nos facilita Autopsy con este modulo.
</pre>

<pre>
<b>Hash Lookup:</b>
<b>¿Qué hace?</b>
Calcula los hashes de los archivos y los compara con bases de datos conocidas para identificar archivos "buenos conocidos" o "notables".
  
<b>¿Por qué lo uso?</b>
Todos los hallazgos y artefactos requieren de su hash por lo que es obligatorio este modulo para agilizar el trabajo y asignar siempre el hash. 
</pre>

<pre>
<b>File Type Identification:</b>
<b>¿Qué hace?</b>
Determina el tipo real de un archivo basándose en su firma en lugar de su extensión.

<b>¿Por qué lo uso?</b>
Ayuda a investigar más afondo modificaciones de archivos, además de servir de base para otros módulos,
</pre>

<pre>
<b>Extension Mismatch Detector</b>
<b>¿Qué hace?</b>
Compara el tipo real del archivo con su extensión y marca las discrepancias, útil para detectar archivos ocultos o disfrazados.
  
<b>¿Por qué lo uso?</b>
Al igual que el File Type Identification, nos ayuda a confirmar la veracidad de algunos archivos que se hayan visto modificados o ocultados.
</pre>

<pre>
<b>Embedded File Extractor:</b>
<b>¿Qué hace?</b>
Descomprime archivos ZIP, RAR, etc., y extrae archivos incrustados dentro de documentos de Office para que también puedan ser analizados y buscados.
  
<b>¿Por qué lo uso?</b>
Las imágenes pueden contener archivos comprimidos, esto ayuda a poder verlos desde autopsy sin necesidad de descargar tu mismo esos archivos para ver que contienen.
</pre>

<pre>
<b>Picture Analyzer</b>
<b>¿Qué hace?</b>
Extrae metadatos EXIF de las imágenes (fecha, ubicación GPS, modelo de cámara) y convierte formatos HEIC a JPG para su procesamiento.
  
<b>¿Por qué lo uso?</b>
Nos permite ver los metadatos dentro de las imágenes, esto nos puede llevar a hallazgos como datos de cuentas, información del usuario, etc...
</pre>

<pre>
<b>Keyword Search:</b>
<b>¿Qué hace?</b>
Extrae texto de los archivos y crea un índice para permitir búsquedas de palabras clave en todo el conjunto de datos.

<b>¿Por qué lo uso?</b>
Una vez encontramos indicios o detectamos un patrón en nombres, este modulo nos ayuda a agilizar la búsqueda de los mismos.
</pre>

<pre>
<b>Email Parser:</b>
<b>¿Qué hace?</b>
Identifica y analiza archivos de correo (PST, MBOX, EML), extrayendo el contenido de los mensajes y sus archivos adjuntos.
  
<b>¿Por qué lo uso?</b>
El encargo nos pide averiguar si información confidencial fue enviada por correo, este modulo nos ayudará a contestar esa pregunta.
</pre>

<pre>
<b>Encryption Detection</b>
<b>¿Qué hace?</b>
Basándose en características como la entropía del archivo, marca archivos o contenedores que parecen estar cifrados.
  
<b>¿Por qué lo uso?</b>
Este modulo nos ayuda a descubrir archivos, que generalmente, no podremos acceder aun asi nos sirve para documentar los mismos.
</pre>

<pre>
<b>Interesting Files Identifier</b>
<b>¿Qué hace?</b>
Utiliza reglas predefinidas para marcar archivos que suelen ser de interés forense (por ejemplo, archivos de historial, registros, documentos específicos, etc.).
  
<b>¿Por qué lo uso?</b>
Nos ofrece más agilidad a la hora de buscar datos dentro de la imagen del disco, marcando archivos de interés que pueden ayudar a completar el encargo.
</pre>

## Comprobación de zona horaria:

Si miramos dentro de los datos de los "artifacts" encontramos que la zona horaria es de Madrid/Europa. Por lo tanto, el grupo nos hemos puesto de acuerdo en usar esta para el trabajo.

## Preguntas a responder:

### Si la imagen que les damos es íntegra.

Para verificar que la imagen en la vamos a trabajar es integra, lo primero de todo es realizar el MD5, SHA-1 y SHA-256, los cuales son proporcionados en el encargo, de esta manera podemos corroborar que coinciden con los que nuestro sistema nos a dados
de esta forma sabemos si antes de recibir la imagen se realizaron cambios.

**MD5:** \
Para verificar el MD5 usamos el comando ``certutil -hashfile "ruta de la imagen" MD5`` dentro de powershell para generar el mismo, dando como resultado:

![MD5](../capturas/P1-MD5.png)

```
MD5 dado por el encargo: dfdfba2231e3fa409676b1b737474208
MD5 dado por comando: dfdfba2231e3fa409676b1b737474288
```
Podemos ver que ambos coinciden excepto en el penúltimo número, esto puede significar 2 cosas, el archivo ha sido modificado o un error tipográfico del usuario que escribió el correo. Aún podemos usar el SHA-1 Y SHA-256 para comprobar
donde esta el problema.

**SHA-1:** \
Identificamos el SHA-1 mediante el comando en powershell ``certutil -hashfile "ruta de la imagen" SHA1``, como podemos ver en la captura adjunta:

![SHA-1](../capturas/P2-SHA-1.png)

```
SHA-1 dado por el encargo: f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c
SHA-1 dado por el comando: f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c
```
A diferencia del MD5 esta vez ambos son idénticos, lo que nos lleva a pensar que el error se encuentra al escribir en el correo el MD5 y no por modificación de la imagen. 

**SHA-256:** \
En windows podemos usar el comando ``certutil -hashfile "ruta de la imagen" SHA256`` para realizar el SHA-256 de la misma, como se ve en la siguiente captura:

![SHA-256](../capturas/P3-SHA-256.png)

```
SHA-256 dado por el encargo: 66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d96
SHA-256 dado por el calculo en powershell: 66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b
```
Podemos corroborar que ambos son idénticos, por lo tanto la imagen es integra, ya que descartamos la modificación en el MD5. 
 
Además una vez terminemos de trabajar con la misma, podemos volver a realizar estos pasos para comprobar que durante el proceso no se modifico nada (aunque estemos trabajando sobre una copia del original).

### Qué usuario usaba Richard en el equipo y cuándo inició sesión por última vez.
A las **21:47 UTC+1 Madrid/Europa** localizamos usando el análisis de resultado "OS Accounts" dentro de la herramienta Autopsy versión 4.23.1 para localizar el nombre del usuario del dispositivo:
![hallazgo-nombre-usuario](../capturas/P4-nombre-usuario.png)

En la captura vemos como el directorio del disco duro revela el nombre del usuario que tiene la sesión iniciada como "richard", además de verificar que el login del sistema corresponde al mismo.

Si usamos la herramienta Windows Register Recovery versión 3.1.3.0 y utilizamos el archivo SAM sacado de ``C://Windows/System32/config/SAM`` desde Autopsy.

![hallazo_logoff](../capturas/P14-logoff.png)

Podemos ver como el usuario "Richard", el cual confirmamos que pertenece al sospechoso en los datos del SAM corroboramos que su último inicio de sesión fue el 22/2/2023 a las 1:55:18 PM

### El nombre del equipo y la versión del sistema operativo.
A las **22:27 UTC+1 Madrid/Europa** localizamos la información gracias al Data Artifact de "Operating System Information" dentro de la herramienta Autopsy versión 4.23.1:

![hallazgo-sistema-operativo](../capturas/P5-nombre-sistema-operativo.png)
Como podemos localizar en la imagen, el sistema operativo tiene el nombre de "LADRONERA" y el sistema operativo que usa es Windows 10 Pro Education N. Además podemos corroborar que el dueño de este sistema es el usuario Richard.

### Si conectó alguna memoria USB, cuál y cuándo.

A las **23:26 UTC+1 Madrid/Europa** mediante el artifacts "USB Device Attached" dentro de la herramienta Autopsy versión 4.23.1, encontramos lo siguiente:

![hallazgo-usb](../capturas/P6-datos-usb.png)

Los datos que encontramos son:
- Fabricante: Kingston Technology
- Modelo: DataTraveler 100 G3/G4/SE9 G2/50
- Número de serie: 002618525C8EF0B0E87D2853
- Fecha reguistrada: 22/02/2023 01:27:42 CET (00:27:42 UTC)

Por lo tanto podemos confirmar que el usuario conecto un USB Kingston a las 00:27:42 del día 22 de febrero de 2023.

### Si usaba el equipo para fines personales en horario de trabajo: en el departamento se sabe que es muy aficionado al fútbol y al rock, y alguien comentó que veía películas en el portátil.

A las **23:47 UTC+1 Madrid/Europa** usamos para realizar esta búsqueda el artifact "Web History" dentro de la herramienta Autopsy versión 4.23.1.

Al no facilitarnos el horario de trabajo del usuario, no podemos identificar con seguridad si el usuario realiza actividades personales en ese horario.

![horario](../capturas/P7-horario.png)

Podemos observar que el usuario "Richard" hace búsquedas con respecto a su trabajo por lo que mediante esto interpretamos su horario de trabajo de 1 de la tarde a 1 de la mañana aproximadamente. 
Teniendo en cuenta lo anterior, vemos que no usa el usuario "Richard" para búsquedas personales pero si localizamos estas dentro del usuario "Default"

![historial](../capturas/P8-historial.png) 

Aqui localizamos que el usuario realiza búsquedas sobre futbol y deportes, presuntamente en horario de trabajo como mencionamos antes sobre su horario.

![historial](../capturas/P9-historial-musica.png) 

Mediante esta otra captura podemos ver como usa el usuario "Default" para búsquedas de música, al igual que antes, en presunto horario de trabajo.

![historial](../capturas/P10-historial-pelis.png) 

De la misma forma podemos ver búsquedas de películas en el usuario "Default".

En conclusión, el usuario realiza presuntamente actividades con fines personales en horario de trabajo, para confirmarlo al completo deberíamos de poder estar seguros de su horario real de trabajo, el cual
debería de ser compartido por la empresa.

### Si tenía previsto ir a algún sitio tras dejar la empresa y cómo pensaba llegar.

A las **00:30 UTC+1 Madrid/Europa** usamos el artifact "E-mail Messages" dentro de la herramienta Autopsy versión 4.23.1.

![correos](../capturas/P11-correo-melaspiro.png) 
Dentro del artifact encontramos varios correos, para este apartado nos llama la atención los correos con asunto "me las piro", ahí el usuario afirma que tiene pensado desaparecer unos dias y tomar unas vacaciones como se ve
a continución:

![correos](../capturas/P12-correo-msj.png) 
Confirmamos el mensaje con su firma "Ri", abreviación de Richard.

Para localizar como pensaba llegar y a donde debemos volver a recurrir al artifact de "Web History" dentro de la herramienta Autopsy versión 4.23.1.
![historia](../capturas/P13-historial-viaje.png)

Aqui podemos ver búsquedas de la plataforma de viajes de vueling para realizar el viaje. También se revela que el usuario pretende ir tanto a Las Palmas de Gran Canaria como a alguna ciudad europea, estos dos destinos
coinciden con lo hablado en el correo, primero iba a desaparecer un tiempo y luego iba a irse de vacaciones.

Llegamos a la conclusión de que Richard planeaba desaparecer un tiempo en Las Palmas de Gran Canaria, para posteriormente irse de vacaciones a alguna ciudad de europa.

### Si tenía configurado algún navegador, aparte de los de Microsoft, que se abriera solo al iniciar sesión.

A las **15:02 UTC+1 Madrid/Europa** Mediante la herramienta Windows Register Recovery versión 3.1.3.0, usamos el archivo "NTUSER.DAT" que localizamos gracias a autopsy en la ruta ``C:/Users/Richard/NTUSER.DAT``:

![navegador](../capturas/P15-startup.png)

Aqui podemos observar como en el modulo StartUp Applications, el usuario tiene 3 aplicaciones que se inician a la vez que se inicia el usuario, el único que nos interesa es el navegador de Opera Stable.

### Si envió información de la empresa por correo a la competencia o a terceros.

A las **15:24 UTC+1 Madrid/Europa** usando la herramienta Autopsy versión 4.23.1 volvemos a usar el artifact "E-mail Messages", en el encontramos un correo que resalta:

![correos](../capturas/P16-correo-material.png)

Observamos un correo enviado el último día que el usuario se conectó al sistema, en él con el asunto "material" comparte con un tal "Tom" una url que lleva a un archivo drive con contraseña, además de que pide un pago
para revelar la contraseña. Esto nos lleva a pensar que Richard compartió a terceros archivos de los proyectos en los que trabajaba, por esa razón pide una compensación económica para compartir la clave.
