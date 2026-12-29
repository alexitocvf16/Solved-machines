
> **Escenario**
>
> Un documento altamente confidencial ha sido sustraído del ordenador portátil del presidente y vendido en la Dark Web. El Servicio Secreto considera que alguien con acceso físico al equipo logró obtener dicho documento, y sospecha que el método empleado fue, probablemente, el correspondiente al identificador ATT&CK T1052.001. ¿Puedes ayudar al Servicio Secreto a determinar cómo ocurrió esto?

Para empezar con este lab, buscaremos el identificador del ataque en ATT&CK: Exfiltration Over Physical Medium: Exfiltration over USB

---

En el lab, aparecen las siguientes herramientas/escenarios:

![](./images/1.png)

![](./images/2.png)

![](./images/3.png)

![](./images/4.png)


Pregunta 1: ¿Cuál es el nombre del equipo?
	Para responder a esta pregunta, primero abriremos autopsy, y abrimos el caso. Una vez hecho esto, nos dirigimos en el árbol de la izquierda a "Results -> Extracted Content -> Operating System Information" y ahí en "Name" veremos el nombre del equipo

![](./images/5.png)

```
MSEDGEWIN10
```


- Pregunta 2: ¿Cuándo se instaló el sistema operativo?
	- Para responder a esta pregunta, nos fijaremos en el apartado software de la imagen anterior y clicamos en el, abajo en el desplegable veremos la fecha en el apartado "Date/Time". Le damos el formato que piden y por tanto la respuesta es:

```
19/03/2019
```

![](./images/6.png)


- Pregunta 3: ¿Cuál es la zona horaria del equipo?
	- Para responder a esta pregunta, debemos ir al hive directamente: Data Sources -> Lab1.E01 -> Partición windows -> Windows -> System32 -> config y le damos clic. A la derecha buscaremos el fichero SYSTEM, le damos clic y abajo en "Application" vamos a Controlset001 -> Control -> TimeZoneInformation y nos fijamos en "TimeZoneKeyName"

![](./images/7.png)

```
GMT
```


- Pregunta 4: ¿Cuál es el número de serie del primer dispositivo de almacenamiento masivo USB conectado?
	- Para responder a esta pregunta, en el árbol de la izquierda, nos ubicamos en: Results -> Extracted Content -> USB Device Attached (11), le damos click y a la derecha veremos todos. Le daremos clic a la cabecera Date/Time para ordenarlo. Y si nos fijamos en el último, veremos que se trata de un pen drive "Kingston". Aunque sea el último de la lista, es el primer dispositivo de almacenamiento masivo (mass storage), porque los Seagate usan UASP y no se registran en USBSTOR. Su número de serie es:

```
001CC0EC33B0BD10D70C00DE	
```

![](./images/8.png)


- Pregunta 5: ¿Cuál es el nombre del fabricante del primer dispositivo de almacenamiento masivo USB?
	- Para responder a esta pregunta, nos quedamos donde estamos, pero esta vez nos fijaremos en la columna "Device Make" y miraremos el nombre:

```
kingston
```


- Pregunta 6: ¿Cuándo se conectó por primera vez el primer dispositivo de almacenamiento masivo USB? (hora local del sistema)
	- Para responder a esta pregunta, en el árbol de la izquierda nos vamos a: Data Source -> Lab1.E01 -> Vol5 -> Windows -> INF, le damos clic y en la tabla de la derecha seleccionamos "setupapi.dev.log" -> clic derecho -> Extract files (Para verlo con el Notepad y filtrar)

![](./images/9.png)

Ahora en el notepad filtraremos y buscaremos: "Ven_Kingston" y nos fijaremos en la línea Section start

![](./images/10.png)

Por tanto la respuesta es:

```
2020/12/01 01:40:18
```


- Pregunta 7: ¿Cuál es la etiqueta de volumen del dispositivo de almacenamiento masivo USB único?
	- Para responder a esta pregunta, tendremos que buscar su hive. Para ello en el árbol de la izquierda, nos dirigimos a: Data Sources -> lab1.E01 -> vol5 -> Windows -> System32 -> config, y le damos clic. A la derecha seleccionamos el fichero "Software". Abajo en la pestaña "Application" Microsoft -> Windows Portable Devices -> Devices -> Subclave que contenga "Kingston" y nos fijamos en el valor "FriendlyName" en el panel de la derecha

![](./images/11.png)

Por tanto la respuesta es:

```
Darth Vader
```


- Pregunta 8: Identifica al usuario que utilizó el dispositivo USB. ¿Cuál es el SID de dicho usuario?
	- Para responder a esta pregunta, debemos enlazar dos hives, para ello nos dirigimos a  Data Sources -> lab1.E01 -> vol5 -> Windows -> System32 -> config, y le damos clic. En la tabla de la derecha damos clic a SYSTEM y abajo en la pestaña Application -> MountedDevices  y nos fijaremos en el que empiece por 5F que son los usb

![](./images/12.png)

Ahora con el GUID {65f83bd3-310e-11eb-a75c-000c297c1a10} iremos a Data Sources -> lab1.E01  -> vol5 -> Users y descartamos Public, Default y All users. Nos fijaremos en el NTUSER.DAT de los demás usuarios

![](./images/13.png)

Aquí clicamos en el NTUSER.DAT y abajo nos dirigimos a ROOT > Software > Microsoft > Windows > CurrentVersion > Explorer > MountPoints2 > {65f83bd3-310e-11eb-a75c-000c297c1a10}

![](./images/14.png)

Vemos que GUID coincide con el NTUSER.DAT del usuario "PM" ahora sacaremos su SID. Para ello, nos dirigimos a Results > Extracted Content > Operating System User Account, fila PM

![](./images/15.png)

Y en la primera fila, vemos en usuario PM con su SID:

```
S-1-5-21-321011808-3761883066-353627080-1004
```


- Pregunta 9: ¿Cuál es la última letra de unidad asignada al dispositivo USB?
	- Para responder a esta pregunta, nos volvemos a ir a Data Sources > lab1.E01 > vol5 > Windows > System32 > config, le damos clic y a la derecha vamos al fichero SYSTEM y abajo en Application vamos a Root -> MountDevices -> valor -> \DosDevices\E:

![](./images/16.png)

Por tanto la respuesta es: E, porque comparamos los valores binarios de \??\Volume{GUID y de \DosDevices\E: y vemos que son iguales, por tanto esa es la letra asignada


- Pregunta 10: ¿Cuál es el nombre del archivo del documento robado?
	- Para responder a esta pregunta, como sabemos que el USB es la letra E y que lo usó el usuario PM, nos iremos a Results -> Recent Documents (98) 

![](./images/17.png)

Damos clic en la cabecera Path para ordenarlo y buscamos los que empiecen por la letra E: 

![](./images/18.png)

Y vemos que el archivo es: finance.txt y damos por finalizado con éxito el laboratorio
