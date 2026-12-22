# Cuaderno forense: caso InnovaTech, traidor.img

Coraima Medina · 22 de diciembre de 2026

Este es mi cuaderno de la práctica de análisis forense. El caso trata de Richard Eduardo Warner, un desarrollador que dejó InnovaTech, y de la sospecha de que se llevó información de la empresa. Mi trabajo ha sido revisar una copia del disco de su ordenador y contar qué he encontrado.

Lo hice entre el 19 y el 22 de diciembre de 2026, en jornadas de 12:00 a 21:00.

## Qué he averiguado

- El ordenador se llamaba **LADRONERA** y lo usaba **Richard**. Su último inicio de sesión fue el 22 de febrero de 2023 a las 14:55.
- Se conectó una memoria USB **Kingston**, la última vez el 22 de febrero a la 01:27.
- Richard buscó páginas de fútbol, música rock y una película.
- Tenía **Opera** configurado para abrirse solo al encender el ordenador.
- Ofreció material a una persona llamada **Tom** a cambio de dinero, y le pasó un enlace para descargarlo.
- Contó por correo que dejaba la empresa y se iba de vacaciones, aunque no dijo adónde.

Todas las horas del cuaderno son hora peninsular española. Algunas capturas marcan una hora menos porque ese programa usa otra referencia horaria.

## 1. Asegurarme de que la copia es la buena

Lo primero fue comprobar que trabajaba con la misma copia que entregó el cliente. Para eso se calcula una especie de huella digital del archivo: si alguien cambia algo, por pequeño que sea, la huella sale distinta.

Abrí la carpeta donde tenía la copia y pedí al ordenador que calculara la huella. Tardó un rato, porque son 50 GB.

![primera huella de la copia](../capturas/01-SHA1.png)

*Captura 1. La copia del disco y su primera huella.*

Después, en vez de comparar los números a ojo, dejé que lo hiciera el propio ordenador. Contestó «True», es decir, que son iguales.

![comparación de la huella](../capturas/02-SHA1-comprobacion.png)

*Captura 2. La comparación da un resultado correcto.*

Calculé también una segunda huella con otro método y la repetí para ver que siempre salía lo mismo.

![segunda huella](../capturas/03-SHA256-mas-comprobacion.png)

*Captura 3. Segunda huella, calculada dos veces con el mismo resultado.*

Y una tercera, para dejar las tres anotadas.

![tercera huella](../capturas/04-MD5.png)

*Captura 4. Tercera huella de la copia.*

**Con qué me quedo:** la primera huella coincide con la que facilitó el cliente, así que puedo trabajar con la tranquilidad de que la copia no se ha tocado.

## 2. Encontrar dónde guarda Windows la información

Abrí la copia con Autopsy, un programa que permite mirar un disco por dentro sin modificarlo. Windows va apuntando casi todo lo que pasa en unos archivos propios, y me interesaban dos.

El primero guarda las cuentas de usuario del ordenador. Lo encontré dentro de la carpeta de Windows.

![archivo de cuentas de usuario](../capturas/05-SAM-FileMetaData.png)

*Captura 5. El archivo donde Windows guarda las cuentas.*

El segundo está en la carpeta personal de Richard y guarda sus preferencias y parte de su actividad.

![archivo personal de Richard](../capturas/06-NTuser-filemetadata.png)

*Captura 6. El archivo con la configuración de Richard.*

Saqué una copia de estos archivos para abrirlos con otro programa, Registry Explorer. Así pude comprobar los datos importantes por dos caminos distintos.

## 3. Quién usaba el ordenador y cuándo entró por última vez

En Autopsy abrí la lista de cuentas. Casi todas son del propio Windows; la única con nombre de persona es la de **Richard**.

![cuentas del ordenador](../capturas/07-OS-Fecha.png)

*Captura 7. La cuenta de Richard y su carpeta personal.*

Luego busqué esa misma cuenta en el archivo que había sacado antes, donde Windows apunta la fecha de la última entrada.

![ficha de la cuenta de Richard](../capturas/08-sesion.png)

*Captura 8. La ficha de la cuenta de Richard.*

![la misma ficha con otro archivo abierto](../capturas/09-SAM-fecha.png)

*Captura 9. La misma ficha, ya con otro archivo de Windows abierto al lado.*

Para confirmarlo miré el diario de Windows, donde queda escrito cada inicio de sesión. Filtré la lista para ver solo las entradas correctas y busqué la de esa hora.

![lista de inicios de sesión](../capturas/10-visor-eventos.png)

*Captura 10. Inicios de sesión del 22 de febrero.*

Al abrirla se ve el nombre de Richard y que entró directamente en el ordenador, no a distancia.

![detalle del inicio de sesión](../capturas/11-visor-richard.png)

*Captura 11. Detalle del inicio de sesión de Richard.*

**Con qué me quedo:** los dos sitios dan la misma hora exacta, el **22 de febrero de 2023 a las 14:55:18**. Eso me dice qué cuenta se usó, aunque no quién estaba sentado delante.

## 4. Cómo se llama el ordenador y qué Windows tiene

Este dato lo da Autopsy directamente, en el apartado de información del sistema.

![información del sistema](../capturas/12-version-nombreequipo.png)

*Captura 12. Nombre del ordenador, versión de Windows y propietario.*

Lo contrasté con lo que Windows tiene apuntado sobre sí mismo, y coincide.

![versión de Windows](../capturas/13-Registry-versionnequipo.png)

*Captura 13. Los mismos datos vistos desde los archivos de Windows.*

**Con qué me quedo:** el equipo se llama **LADRONERA**, tiene **Windows 10 Pro Education N** (versión 22H2) y está a nombre de Richard. Windows se instaló el 20 de febrero de 2023, solo dos días antes de la última actividad.

## 5. Qué memorias USB se conectaron

Autopsy muestra tres dispositivos. Los miré uno por uno, porque no todo lo que aparece ahí es una memoria.

![conector interno](../capturas/14-usb1.png)

*Captura 14. El primero es una pieza interna del ordenador.*

![memoria Kingston](../capturas/15-usb2.png)

*Captura 15. El segundo sí es una memoria USB, de la marca Kingston.*

![ratón virtual](../capturas/16-usb3.png)

*Captura 16. El tercero es un ratón simulado por el programa VirtualBox.*

Ese tercer dispositivo es curioso: indica que este Windows funcionaba dentro de un ordenador simulado por otro programa.

Busqué la Kingston en los archivos de Windows para confirmar las fechas. Es la misma memoria, porque el número de serie coincide.

![registro de la memoria](../capturas/17-usb-encontrado.png)

*Captura 17. La única memoria USB que Windows recuerda.*

![primera conexión](../capturas/18-usb0064.png)

*Captura 18. Fecha en que se instaló.*

![última conexión](../capturas/19-usb0066.png)

*Captura 19. Fecha de la última conexión.*

![desconexión sin datos](../capturas/20-usb0067.png)

*Captura 20. El hueco donde iría la fecha de retirada, vacío.*

**Con qué me quedo:** la Kingston se conectó por primera vez el **20 de febrero a las 21:09** y por última el **22 de febrero a la 01:27**. Esto demuestra que se conectó, no que se copiaran archivos en ella.

## 6. Si usaba el ordenador para cosas personales

Abrí la lista de búsquedas en internet y la ordené por fecha para seguirla como una historia.

![primeras búsquedas](../capturas/21-websearch.png)

*Captura 21. Primeras búsquedas, entre ellas «mundo deportivo».*

![búsquedas de fútbol y música](../capturas/22-websearch1.png)

*Captura 22. Búsquedas de fútbol, heavy metal y rock clásico.*

![últimas búsquedas](../capturas/23-websearch2.png)

*Captura 23. Últimas búsquedas, con más rock y una película.*

Estas son las que tienen que ver con ocio:

| Tema | Qué buscó | Cuándo |
| --- | --- | --- |
| Fútbol | mundo deportivo | 20 de febrero, 19:43 |
| Música | heavy metal classics | 20 de febrero, 23:55 |
| Fútbol | barsa | 21 de febrero, 14:13 |
| Fútbol | spider cule | 21 de febrero, 14:29 |
| Fútbol | elmundo deportivo | 22 de febrero, 00:19 |
| Música | classic rock playlist 60s 70s and 80s and 90s | 22 de febrero, 01:09 |
| Música | rock songs y rock playlist | 22 de febrero, 15:11 |
| Películas | trabajo basura español download | 22 de febrero, 15:29 |

«Trabajo basura» es una película. Cinco minutos después de buscarla, Richard buscó también un reproductor de vídeo.

**Con qué me quedo:** usó el ordenador para temas personales. Unas búsquedas son a primera hora de la tarde y otras de noche, así que solo se puede hablar de horario laboral comparándolas con su jornada.

## 7. Qué pensaba hacer al irse

La pista está en dos correos que Richard envió a un conocido, Phy, con el asunto «Me las piro».

En el primero, de madrugada, dice que se va antes que nadie, que tiene una oferta muy buena y que quiere tomarse unas vacaciones.

![primer correo a Phy](../capturas/24-salida.png)

*Captura 24. Primer correo, 22 de febrero a la 01:40.*

En el segundo, ya por la tarde, cuenta que acaba de decírselo a su jefe y que discutieron. Añade que va a desaparecer unos días, que después se irá de vacaciones y que cree tener algo arreglado para la vuelta.

![segundo correo a Phy](../capturas/25-salida1.png)

*Captura 25. Segundo correo, 22 de febrero a las 15:25.*

**Con qué me quedo:** Richard tenía decidido marcharse y parece que ya contaba con otro trabajo. En estos correos no menciona ningún lugar ni cómo pensaba llegar.

## 8. Qué navegador se abría solo

Windows guarda una lista de los programas que se abren al iniciar sesión. En la de Richard hay tres: Opera, OneDrive y Edge. Los dos últimos son de Microsoft, así que el que buscaba es **Opera**.

![programas que se abren solos](../capturas/26-run.png)

*Captura 26. Programas que se abren al iniciar sesión.*

Miré también la lista de programas que se abren una sola vez, y está vacía.

![lista de un solo uso](../capturas/27-runone.png)

*Captura 27. Lista de programas de un solo uso, sin nada dentro.*

Después comprobé que Opera estaba de verdad en el disco. Encontré su carpeta dentro de la de Richard, creada el 20 de febrero de 2023.

![archivos de Opera](../capturas/28-opera-filemetadata.png)

*Captura 28. Opera instalado en la carpeta de Richard.*

![datos relacionados con Opera](../capturas/29-opera-dataartifact.png)

*Captura 29. Autopsy relaciona ese archivo con otros datos del disco.*

Por último busqué más rastros. Aparecen complementos propios de Opera, mientras que en la lista de perfiles solo sale Edge.

![complementos de Opera](../capturas/30-dataartifacts-opera.png)

*Captura 30. Complementos de Opera.*

![perfiles de navegador](../capturas/31-dataartifacts-profiles.png)

*Captura 31. Lista de perfiles de navegador, donde solo aparece Edge.*

**Con qué me quedo:** Opera se abría solo y además Richard lo usaba, porque muchas de las búsquedas del apartado 6 están hechas con él.

## 9. Si envió información a alguien de fuera

Esta es la parte más importante del caso. Abrí la carpeta de correos enviados y vi varios mensajes a un tal Tom.

![correos enviados](../capturas/32-mail1.png)

*Captura 32. Correos enviados por Richard.*

En el correo «Cambios», Richard dice que pueden llegar a un acuerdo. Ofrece mandar una muestra, pide el dinero para el día siguiente y un contrato listo para firmar.

![correo Cambios](../capturas/33-mail2.png)

*Captura 33. La oferta a Tom, 22 de febrero a las 00:58.*

Ocho minutos después le escribe otra vez.

![siguiente correo a Tom](../capturas/34-mail5.png)

*Captura 34. Las dos cuentas de correo de la conversación.*

Por la tarde le envía un enlace para descargar «el material». Le avisa de que está protegido y de que le dará la contraseña cuando reciba el dinero, que pide en bitcoin.

![correo con el enlace](../capturas/35-mail6.png)

*Captura 35. El enlace y la petición de pago, 22 de febrero a las 15:06.*

Cuatro minutos más tarde manda un mensaje muy corto con lo que parece ser la contraseña.

![correo con la posible contraseña](../capturas/36-mail7.png)

*Captura 36. Mensaje con la posible contraseña, a las 15:10.*

No abrí el enlace, porque lleva fuera del disco que me encargaron revisar.

Para saber quién escribía, miré los datos internos de uno de los correos a Phy, enviado desde la misma cuenta. El remitente figura como Richard Eduardo Warner.

![datos del remitente](../capturas/37-mail3.png)

*Captura 37. El nombre completo de Richard como remitente.*

![cuentas del correo a Phy](../capturas/38-mail4.png)

*Captura 38. Las cuentas de Richard y de Phy.*

**Con qué me quedo:** desde la cuenta de Richard se ofreció material a cambio de dinero y se envió un enlace para descargarlo. Los correos que he visto no aclaran qué contenía ni para quién trabaja Tom.

## 10. La historia completa del 22 de febrero

Al poner las horas en orden se entiende mucho mejor lo que pasó ese día.

| Hora | Qué pasó |
| --- | --- |
| 00:58 | Richard ofrece una muestra a Tom |
| 01:06 | Le escribe de nuevo |
| 01:24 | Busca Google Drive |
| 01:27 | Se conecta por última vez la memoria Kingston |
| 01:30 | Busca cómo tener un monedero de bitcoin |
| 01:40 | Cuenta a Phy que se va de la empresa |
| 14:55 | Último inicio de sesión |
| 15:06 | Envía a Tom el enlace y pide el pago en bitcoin |
| 15:10 | Le manda lo que parece la contraseña |
| 15:25 | Cuenta a Phy que ya se lo ha dicho a su jefe |

## Conclusión

Lo que he encontrado apoya la sospecha de InnovaTech. En un mismo día, desde la cuenta de Richard se negoció la entrega de un material, se envió el enlace, se pidió dinero y se anunció que dejaba la empresa.

También tengo claro hasta dónde llego. Que la memoria USB se conectara esa misma madrugada llama la atención, pero no demuestra por sí solo que el material saliera de ella.

De esta práctica me llevo sobre todo una idea: un dato suelto dice poco. Lo que da confianza es encontrar lo mismo en dos sitios distintos y ordenar los hechos en el tiempo.
