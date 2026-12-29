# Sticky Situation — Blue Team Labs Online (BTLO)

## Descripción

Laboratorio de **Blue Team Labs Online** orientado a **Blue Team**, centrado en **análisis forense de disco en Windows con Autopsy**. No se trata de una máquina de explotación: toda la investigación se realiza sobre la imagen de disco del equipo afectado (`Lab1.E01`).

El escenario plantea que un documento altamente confidencial ha sido sustraído del portátil del presidente y vendido en la Dark Web. El Servicio Secreto sospecha de alguien con acceso físico al equipo, que habría usado la técnica **T1052.001** de MITRE ATT&CK (*Exfiltration Over Physical Medium: Exfiltration over USB*).

## Objetivo

A partir de la imagen de disco, identificar el dispositivo USB utilizado, cuándo se conectó, qué usuario lo usó y qué documento fue robado.

## Metodología aplicada

1. **Identificación del equipo** en Autopsy: nombre, fecha de instalación del sistema operativo y zona horaria (hive `SYSTEM`, clave `TimeZoneInformation`).
2. **Identificación del USB** en *USB Device Attached*: fabricante y número de serie del primer dispositivo de almacenamiento masivo.
3. **Primera conexión**: extracción de `setupapi.dev.log` (`Windows\INF`) y búsqueda de `Ven_Kingston` para localizar la línea *Section start*.
4. **Etiqueta de volumen**: valor `FriendlyName` en `Microsoft\Windows Portable Devices\Devices`, dentro del hive `SOFTWARE`.
5. **Atribución al usuario**: el GUID del volumen se obtiene de `MountedDevices` (hive `SYSTEM`) y se busca en `MountPoints2`, dentro del `NTUSER.DAT` de cada usuario.
6. **Letra de unidad**: comparación de los valores binarios de `\??\Volume{GUID}` y `\DosDevices\E:` en `MountedDevices`.
7. **Documento robado**: revisión de *Recent Documents*, filtrando por las rutas que empiezan por `E:`.

## Hallazgos clave

| Dato | Valor |
|---|---|
| **Equipo** | `MSEDGEWIN10` |
| **Instalación del sistema operativo** | 19/03/2019 |
| **Zona horaria** | GMT |
| **Fabricante del USB** | Kingston |
| **Número de serie del USB** | `001CC0EC33B0BD10D70C00DE` |
| **Primera conexión (hora local)** | 2020/12/01 01:40:18 |
| **Etiqueta de volumen** | Darth Vader |
| **GUID del volumen** | `{65f83bd3-310e-11eb-a75c-000c297c1a10}` |
| **Letra de unidad** | `E:` |
| **Usuario** | `PM` |
| **SID** | `S-1-5-21-321011808-3761883066-353627080-1004` |
| **Documento robado** | `finance.txt` |

## Conclusión

El incidente se resume en: conexión de un USB Kingston con etiqueta "Darth Vader" → montaje como unidad `E:` → uso del dispositivo desde la cuenta `PM` → acceso a `finance.txt` en esa unidad. Los artefactos encajan con la exfiltración por USB (T1052.001) que sospechaba el Servicio Secreto.

## Herramientas utilizadas

- `Autopsy` (resultados extraídos y visor de hives del registro)
- `Notepad` (búsqueda en `setupapi.dev.log`)

➡️ Writeup completo con capturas paso a paso: [Sticky Situation.md](./Sticky%20Situation.md)
