# Notas de trabajo — Natalia Alejo

Práctica P03 «El empleado infiel» · Ref. ITS-P03 · Caso de Autopsy `AFI-NataliaAlejo-P03`

## Cómo leer estas notas

- **Hora de trabajo** (cuándo hice cada paso): hora peninsular, UTC+1, fecha real de 2026.
- **Hora de los hechos** (lo que pasó en el portátil): CET (UTC+1), fechas de 2023.
- El visor de registro de Autopsy muestra GMT (UTC+0): les sumo 1 hora.
- Las capturas de Autopsy llevan el nombre del caso en la barra de título. Excepciones: las dos del cambio de memoria (se hicieron antes de crear el caso) y las tres del asistente «Add Data Source» (fuente de datos y módulos), que son diálogos recortados sin la ventana principal; el caso se ve en `p0-autopsy-nombre-del-caso` y `p0-autopsy-ingest-iniciado`. Las de PowerShell (`p1-*` y `p2-eventos`) no son de Autopsy.
- En las capturas de correos he pixelado el enlace, la contraseña, la dirección de pago, las cifras de dinero y la dirección de una tercera persona. Los datos originales los conservo en mis ficheros de trabajo.

## Herramientas

| Herramienta | Versión | Para qué |
|---|---|---|
| Autopsy | 4.23.1 | Análisis de la copia de trabajo |
| Windows PowerShell | 5.1.26100.9818 | Hashes, eventos, filtrado y registro de la sesión |
| certutil (Windows) | la del sistema | Segunda comprobación de un hash |

---

## 0. Preparación (07/12/2026)

| Hora | Qué hice |
|---|---|
| 15:58 | Anoto la descarga de la imagen desde el enlace del enunciado, con mi cuenta de educaand |
| 16:00 | La muevo a `C:\forense\P03\maestra\` y la marco como solo lectura, antes de calcular hashes |
| 16:11–16:19 | Hago la copia de trabajo en `C:\forense\P03\copia\` (comando a las 16:11:01) y calculo sus hashes (listos a las 16:19:08) |
| 16:19 | Guardo el `.zip` original en `C:\forense\P03\` como respaldo |
| 16:22 | Subo la memoria de Autopsy (Maximum JVM Memory) de 4 GB a 6 GB: la imagen ocupa 50 GB |
| 16:23 | Creo el caso `AFI-NataliaAlejo-P03` |
| 16:26 | Añado `copia\traidor.img` (zona Europe/Madrid, sector Auto Detect) |
| 16:42 | Lanzo los módulos, sin espacio no asignado |
| 19:42 | Termina el procesado |

**Módulos activados:** Recent Activity, Hash Lookup, File Type Identification, Extension
Mismatch Detector, Embedded File Extractor, Picture Analyzer, Email Parser y Data Source
Integrity. Dejé fuera el resto (entre ellos Keyword Search y PhotoRec) por tiempo.

**Avisos del procesado:** no había conjuntos de hashes configurados y hubo errores al
descomprimir algunos ficheros.

Capturas:
[memoria antes](../capturas/natalia/p0-autopsy-memoria-antes-del-cambio-naa.png) ·
[memoria 6 GB](../capturas/natalia/p0-autopsy-memoria-6gb-naa.png) ·
[nombre del caso](../capturas/natalia/p0-autopsy-nombre-del-caso-naa.png) ·
[fuente de datos](../capturas/natalia/p0-autopsy-fuente-de-datos-y-zona-horaria-naa.png) ·
[módulos 1](../capturas/natalia/p0-autopsy-modulos-ingest-1-naa.png) ·
[módulos 2](../capturas/natalia/p0-autopsy-modulos-ingest-2-naa.png) ·
[inicio del procesado](../capturas/natalia/p0-autopsy-ingest-iniciado-naa.png)

### Zona horaria del equipo analizado (07/12, 20:23–20:30)

- `SYSTEM\Select`, valor `Current` = 1, así que el conjunto en uso es `ControlSet001`.
- `SYSTEM\ControlSet001\Control\TimeZoneInformation`: Romance Standard Time,
  `ActiveTimeBias` = -60 minutos (UTC+1).
- **Decisión:** trabajo todo en CET.
- **Error corregido:** mi primera captura del `ControlSet` no mostraba el fichero `SYSTEM`;
  la descarté y la repetí.

Capturas: [zona horaria](../capturas/natalia/p0-zona-horaria-equipo-naa.png) ·
[ControlSet en uso](../capturas/natalia/p0-controlset-actual-2-naa.png)

---

## 1. ¿Es íntegra la imagen? (07/12, 16:00–16:19)

**Artefacto:** `traidor.img` (53.687.091.200 bytes).
**Herramientas:** `Get-FileHash` (Windows PowerShell 5.1.26100.9818) y `certutil` (incluido en
Windows 11, 10.0.26300).

```powershell
"MD5","SHA1","SHA256" | ForEach-Object { Get-FileHash C:\forense\P03\maestra\traidor.img -Algorithm $_ } | Format-List
certutil -hashfile C:\forense\P03\maestra\traidor.img SHA256
```

| Algoritmo | Calculado | Anotado por Alan | Resultado |
|---|---|---|---|
| MD5 | `dfdfba2231e3fa409676b1b737474288` | `dfdfba2231e3fa409676b1b737474208` | Difiere un carácter (el 31) |
| SHA-1 | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | igual | Coincide |
| SHA-256 | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | `…ace320d96` | Difiere el último carácter |

**Conclusión:** la imagen es íntegra. El SHA-1 coincide entero, y si la imagen hubiera
cambiado los tres hashes serían completamente distintos, no en un solo carácter. Lo más
probable es una errata al apuntar el MD5 y el SHA-256. `certutil` da el mismo SHA-256 que
`Get-FileHash`.

**Mi copia de trabajo** (16:19): sus tres hashes son iguales a los de la maestra.

Capturas: [hashes maestra](../capturas/natalia/p1-hashes-maestra-get-filehash-naa.png) ·
[certutil](../capturas/natalia/p1-sha256-maestra-certutil-naa.png) ·
[hashes de mi copia](../capturas/natalia/p1-hashes-copia-trabajo-naa.png)

---

## 2. Usuario y último inicio de sesión (07/12, 20:32–20:43)

**Artefactos:** colmena `SAM` y registro de eventos `Security.evtx`.
**Herramientas:** Autopsy 4.23.1 y `Get-WinEvent` (Windows PowerShell 5.1.26100.9818).

1. Autopsy → `OS Accounts`: cuenta `richard`, SID terminado en `-1001`, perfil
   `C:/Users/Richard`. Esta pantalla no muestra el último inicio de sesión.
2. `Windows/System32/config/SAM` → `Domains\Account\Users\000003E9` (1001 en hexadecimal),
   valor `F`, bytes 8 a 15 (`6A 1C 1E 4C C5 46 D9 01`, fecha FILETIME):
   22/02/2023 13:55:18 UTC.
3. Extraje `Windows/System32/winevt/Logs/Security.evtx` a la carpeta `Export` del caso,
   comprobé que su MD5 coincide con el de Autopsy y filtré el evento 4624 (inicio de sesión):

```powershell
Get-WinEvent -FilterHashtable @{Path="C:\forense\P03\casos\AFI-NataliaAlejo-P03\Export\Security.evtx"; Id=4624} | Where-Object { $_.Properties[5].Value -eq 'richard' -and $_.Properties[8].Value -in 2,7,10,11 } | Select-Object -First 5 TimeCreated, @{n='Usuario';e={$_.Properties[5].Value}}, @{n='Tipo';e={$_.Properties[8].Value}}
```

**Resultado:** cuenta `richard`; último inicio de sesión el **22/02/2023 a las 14:55:18 CET**
(tipo 2, en el propio equipo). Coinciden las dos fuentes.

**Conclusión:** la cuenta de Richard en el portátil es `richard` y su último inicio de sesión
fue el 22/02/2023 a las 14:55:18 CET.

**Límite:** prueba que se inició sesión con esa cuenta, no quién estaba al teclado.

Capturas: [cuenta](../capturas/natalia/p2-cuenta-usuario-naa.png) ·
[SAM](../capturas/natalia/p2-sam-usuario-richard-naa.png) ·
[eventos 4624](../capturas/natalia/p2-eventos-4624-richard-naa.png) ·
[metadatos Security.evtx](../capturas/natalia/p2-metadatos-security-evtx-naa.png)

---

## 3. Nombre del equipo y sistema operativo (07/12, 19:59–20:21)

**Artefactos:** colmenas `SOFTWARE` y `SYSTEM`.
**Herramienta:** Autopsy 4.23.1 (artefactos y visor de registro).

1. Autopsy → `Data Artifacts` → `Operating System Information`.
2. `SOFTWARE\Microsoft\Windows NT\CurrentVersion`.
3. `SYSTEM\ControlSet001\Control\ComputerName\ComputerName`.

**Resultado:** equipo **LADRONERA**; **Windows 10 Pro Education N, versión 22H2**, compilación
19045.2604; instalado el 20/02/2023 a las 19:30:01 CET.

**Decisión:** el valor `ReleaseId` dice 2009, pero está desfasado; me quedo con
`DisplayVersion` (22H2).

**Conclusión:** el portátil se llama LADRONERA y tiene Windows 10 Pro Education N 22H2; el
nombre del sistema coincide en Autopsy y en el registro.

Capturas: [Autopsy](../capturas/natalia/p3-sistema-operativo-autopsy-naa.png) ·
[detalle](../capturas/natalia/p3-sistema-operativo-autopsy-detalle-naa.png) ·
[versión en el registro](../capturas/natalia/p3-version-registro-naa.png) ·
[nombre del equipo](../capturas/natalia/p3-nombre-equipo-registro-naa.png) ·
[metadatos SOFTWARE](../capturas/natalia/p3-metadatos-software-naa.png) ·
[metadatos SYSTEM](../capturas/natalia/p3-metadatos-system-naa.png)

---

## 4. Memorias USB (07/12, 20:45–20:55 y 08/12, 17:15–17:34)

**Artefactos:** `SYSTEM` (`USBSTOR` y `MountedDevices`) y accesos directos `.lnk`.
**Herramientas:** Autopsy 4.23.1 y `Select-String` (Windows PowerShell 5.1.26100.9818).

1. Autopsy → `USB Device Attached`: tres entradas (un concentrador, un tablet de VirtualBox y
   una Kingston). La única memoria de almacenamiento es la Kingston.
2. **Callejón sin salida:** busqué el número de serie, «Kingston» y `VID_0951` en
   `Windows/INF/setupapi.dev.log` y la memoria no aparece.

```powershell
Select-String -Path C:\forense\P03\casos\AFI-NataliaAlejo-P03\Export\*setupapi.dev.log -Pattern "002618525C8E" -Context 0,1
```

3. `SYSTEM\ControlSet001\Enum\USBSTOR`: Kingston DataTraveler 3.0, serie
   `002618525C8EF0B0E87D2853`. La fecha de la clave no coincidía con la de Autopsy, así que
   miré sus `Properties`:
   - `0064` (primera instalación): 20/02/2023 21:09:49 CET.
   - `0066` (última conexión): 22/02/2023 01:27:42 CET, la que muestra Autopsy.
   - `0067` (última retirada): sin valor.
4. `Recent Documents`: rutas abiertas en una unidad `E:`.
5. **Callejón sin salida:** en `SOFTWARE\Microsoft` no existe la clave
   `Windows Portable Devices`.
6. `SYSTEM\MountedDevices`, valor `\DosDevices\E:`: apunta a la Kingston con el mismo número
   de serie. La clave se modificó el 20/02 a las 21:09:49 CET, igual que la primera conexión.

**Resultado:** Kingston DataTraveler 3.0, serie `002618525C8EF0B0E87D2853`; primera conexión
el 20/02/2023 a las 21:09:49 y última el 22/02/2023 a las 01:27:42 CET.

**Actividad en `E:` (22/02/2023):**

| Hora CET | Qué |
|---|---|
| 01:05–01:06 | Carpetas y `pom.xml` en `E:\social-query-2.0\` |
| 01:28:06 | Se abre la unidad, con la etiqueta «Mantemento» |
| 18:04:55 | Se abre `E:\` |
| 18:05:58–18:06:55 | Se abre `E:\social-query.7z` (primera y última vez, según el `.lnk`) |

**Conclusión:** se conectó una Kingston DataTraveler 3.0, que Windows montó como `E:`, y en
ella se abrieron ficheros del proyecto Social Query.

**Límites:** no prueba quién copió los ficheros ni desde dónde.

**Pendiente de explicar:** la última conexión registrada es a las 01:27:42, pero hay actividad
en `E:` a las 18:04–18:06. Podría ser que siguiera conectada; no lo he comprobado.

Capturas: [Autopsy](../capturas/natalia/p4-usb-autopsy-kingston-naa.png) ·
[concentrador](../capturas/natalia/p4-usb-autopsy-hub-naa.png) ·
[VirtualBox](../capturas/natalia/p4-usb-autopsy-virtualbox-naa.png) ·
[USBSTOR](../capturas/natalia/p4-usbstor-registro-naa.png) ·
[Properties](../capturas/natalia/p4-usbstor-properties-naa.png) ·
[0064](../capturas/natalia/p4-usb-0064-primera-instalacion-naa.png) ·
[0066](../capturas/natalia/p4-usb-0066-ultima-conexion-naa.png) ·
[0067](../capturas/natalia/p4-usb-0067-sin-valor-naa.png) ·
[documentos recientes](../capturas/natalia/p4-recientes-unidad-e-social-query-naa.png) ·
[letras de unidad](../capturas/natalia/p4-mounteddevices-letras-naa.png) ·
[E: es la Kingston](../capturas/natalia/p4-mounteddevices-e-kingston-naa.png) ·
[lnk social-query](../capturas/natalia/p4-metadatos-lnk-social-query-naa.png) ·
[lnk de la unidad](../capturas/natalia/p4-metadatos-lnk-unidad-mantemento-naa.png)

---

## 5. Uso personal en horario de trabajo (08/12, 16:38–17:10)

**Artefactos:** historial de Opera
(`Users/Richard/AppData/Roaming/Opera Software/Opera Stable/History`), historial de Firefox
(`.../Mozilla/Firefox/Profiles/mt13hmmn.default-release/places.sqlite`) y descargas.
**Herramientas:** Autopsy 4.23.1 y `filtrar-historial.ps1` (Windows PowerShell 5.1.26100.9818).

1. Autopsy → `Data Artifacts` → `Web History` (496 resultados) y `Web Search` (80).
2. Exporté `Web History` con `Save Table as CSV` y lo filtré con `filtrar-historial.ps1`, que
   busca en el título y la dirección estos patrones (cada visita va a la primera categoría que
   coincide, en este orden):

```text
viaje:    vuelo|flight|ryanair|vueling|iberia|easyjet|skyscanner|edreams|kayak|renfe|\balsa\b|blablacar|ferry|crucero|booking\.com|airbnb|trivago|hotel|vacaciones|billete|aeropuerto|google\.[a-z.]+/maps|maps\.google
futbol:   mundodeportivo|marca\.com|\bas\.com|f.tbol|fc.?barcelona|\bbar.a\b|real.?madrid|\bbetis\b|laliga|champions
rock:     \brock\b|concierto|festival|\bgira\b|spotify|\bheavy\b|\bmetal\b
pelicula: pel.cula|\bcine\b|netflix|filmaffinity|imdb|torrent|estreno|1080p|\bseries\b|prime.?video|\bhbo\b
video:    youtube\.com/watch
```

   **Límite del filtro:** solo encuentra esas palabras; los grupos de música salieron como
   «vídeo» y los identifiqué leyendo los títulos.
3. Volví a Autopsy para capturar cada cosa y miré `Web Downloads`.

**Resultado:**

| Fecha y hora CET | Qué aparece | Navegador | ¿Dentro de 9:00–18:00? |
|---|---|---|---|
| Lun 20/02 19:43–20:12 | Fútbol (prensa deportiva) | Opera | No |
| Mar 21/02 14:11–18:00 | Fútbol (prensa y vídeos) | Opera | **Sí** |
| Mar 21/02 18:00–18:51 | Fútbol (prensa y vídeos) | Opera | No |
| Mié 22/02 15:11–18:00 | Vídeos de música rock | Opera | **Sí** |
| Mié 22/02 15:29:30 | Búsqueda para descargar una película | Firefox | **Sí** |
| Mié 22/02 15:34:19 | Descarga del reproductor VLC 3.0.18 | Edge | **Sí** |

También hay fútbol y rock de madrugada (por ejemplo, el 22/02), fuera de ese horario.

**Horario de trabajo:** no consta en la imagen. El grupo supone de lunes a viernes, de 9:00 a
18:00 (**suposición**, no un dato de la imagen). Comprobé que el 20, 21 y 22 de febrero de
2023 fueron lunes, martes y miércoles. Un indicio a favor del miércoles: el 22/02 a las 15:25
escribe que acaba de hablar con su jefe (no lo prueba).

**Conclusión:** en el portátil hay navegación personal (fútbol, música rock y búsqueda de una
película). Con la suposición del grupo (lunes a viernes, 9:00–18:00), una parte cae dentro de
horario: el 21/02 de 14:11 a 18:00 y el 22/02 de 15:11 a 18:00, con la búsqueda de la película
y la descarga de VLC a las 15:29 y 15:34. El resto es fuera de horario.

**Límites:** el historial prueba que se visitó la página, no que se viera el vídeo o la
película. No vi ningún fichero de vídeo en las descargas que revisé.

**Segunda fuente (16/12/2026):** Autopsy → `Run Programs`, que lee los ficheros Prefetch de
`Windows\Prefetch` (registran qué programas se ejecutaron).

- **VLC:** el instalador `VLC-3.0.18-WIN64.EXE` se ejecutó el 22/02 a las 15:34:35 y `VLC.EXE`
  el 22/02 a las 17:24:57 (1 vez, en `Program Files\VideoLAN\VLC`). Casa con la descarga de
  las 15:34 y las dos horas caen dentro del horario supuesto.
- **Descarga de VLC:** la hizo **Microsoft Edge** (Autopsy → `Web Downloads`, y `Source File
  Metadata` apunta a `AppData\Local\Microsoft\Edge\User Data\Default\History`). El 22/02
  Edge visitó la web de VideoLAN a las 15:34:08–15:34:10 (llegó desde Bing) y descargó
  `C:\Users\Richard\Downloads\vlc-3.0.18-win64.exe` a las 15:34:19, desde `get.videolan.org`
  (y una réplica en `softlibre.unizar.es`). El instalador se ejecutó 16 segundos después
  (15:34:35, Prefetch). Son tres fuentes que cuadran.
- **Opera** (`OPERA.EXE-58AB7365.pf`, 11 ejecuciones, en `AppData\Local\Programs\Opera`): una
  ejecución el 21/02 a las 14:11:04, la hora en que empieza el historial de fútbol de ese día.
- **Firefox** (`FIREFOX.EXE-A606B53C.pf`, 39 ejecuciones; su instalador se ejecutó el 20/02
  a las 19:50:38): las cinco horas que muestra son de la noche del 22/02 (22:29–22:55).
  **No confirma** la ejecución de las 15:29: esa hora solo la prueba el historial web.
- **Límite:** Prefetch prueba que el programa se ejecutó, no qué se hizo con él, y solo guarda
  las últimas 8 horas de cada programa.

Los tres ficheros Prefetch (ruta real `C:\Windows\Prefetch\`, fechas en CET):

| Fichero | Tamaño (bytes) | Creado | Modificado | MD5 |
|---|---|---|---|---|
| `VLC.EXE-A11F73EE.pf` | 15.399 | 22/02 17:25:03 | 22/02 17:25:03 | `087257ac247ab7775b854690633bdb65` |
| `OPERA.EXE-58AB7365.pf` | 90.180 | 20/02 19:42:57 | 22/02 14:53:12 | `098b0b1d537daec9894456f9d067cea9` |
| `FIREFOX.EXE-A606B53C.pf` | 70.265 | 20/02 19:52:06 | 22/02 22:56:00 | `369562926ef3b0269488d6e59540b51f` |

Hay un segundo fichero de Opera, `OPERA.EXE-58AB7366.pf`, con ejecuciones de la tarde y la noche del
22/02 que no he usado. Los SHA-256 están en las fichas del anexo.

Capturas de la segunda fuente: [descarga de VLC en Edge](../capturas/natalia/p5-descarga-vlc-edge-metadatos-naa.png) ·
[VLC](../capturas/natalia/p5-prefetch-vlc-ejecutado-naa.png) ·
[Opera](../capturas/natalia/p5-prefetch-opera-ejecutado-naa.png) ·
[Firefox](../capturas/natalia/p5-prefetch-firefox-ejecutado-naa.png) ·
[metadatos Prefetch de VLC](../capturas/natalia/p5-metadatos-prefetch-vlc-naa.png) ·
[de Opera](../capturas/natalia/p5-metadatos-prefetch-opera-naa.png) ·
[de Firefox](../capturas/natalia/p5-metadatos-prefetch-firefox-naa.png)

Capturas: [primera vista del historial](../capturas/natalia/p5-historial-web-futbol-naa.png) ·
[fútbol](../capturas/natalia/p5-futbol-historial-opera-21feb-naa.png) ·
[rock](../capturas/natalia/p5-rock-historial-opera-22feb-naa.png) ·
[película](../capturas/natalia/p5-pelicula-historial-firefox-22feb-naa.png) ·
[VLC](../capturas/natalia/p5-descarga-vlc-22feb-naa.png) ·
[búsquedas](../capturas/natalia/p5-p8-busquedas-pelicula-vlc-7zip-22feb-naa.png) ·
[metadatos Opera](../capturas/natalia/p5-metadatos-historial-opera-naa.png) ·
[metadatos Firefox](../capturas/natalia/p5-metadatos-historial-firefox-naa.png)

---

## 6. ¿Pensaba ir a algún sitio? (08/12, 18:04–18:21)

**Artefactos:** correo de Thunderbird e historial de Opera.
**Herramientas:** Autopsy 4.23.1 y `filtrar-historial.ps1` (Windows PowerShell 5.1.26100.9818).

1. Correos «Me las piro» (22/02 01:40 y 15:25) a un contacto: anuncia que se va y
   que quiere tomarse vacaciones. **No dicen destino.**
2. **Callejón sin salida:** en `Web Search` no hay ninguna búsqueda de viajes.
3. Filtré el historial con la categoría `viaje` y localicé las visitas.

**Resultado:**

| Hora CET (22/02) | Qué |
|---|---|
| 01:32–01:36 | Vueling, eDreams y Booking (hoteles en Las Palmas de Gran Canaria) |
| 01:33:43 | eDreams: ida y vuelta Vigo (VGO) – Gran Canaria (LPA), 11/03 al 18/03/2023, 1 adulto |
| 01:36:23 | Vueling: página de datos del pasajero |

**Conclusión:** tenía previsto viajar en avión de Vigo a Gran Canaria.

**Límites:** no he visto indicios de que la compra se completara; en `Default` no hay correos
de confirmación de vuelo ni de hotel. La búsqueda de hotel en Vueling lleva el 01/03 como entrada y
salida, distinto de las fechas del vuelo.

Capturas: [correo 01:40](../capturas/natalia/p6-correo-me-las-piro-22feb-0140-naa.png) ·
[correo 15:25](../capturas/natalia/p6-correo-me-las-piro-22feb-1525-naa.png) ·
[historial de vuelos](../capturas/natalia/p6-historial-vuelos-vigo-grancanaria-naa.png) ·
[eDreams](../capturas/natalia/p6-edreams-vigo-grancanaria-detalle-naa.png) ·
[Booking](../capturas/natalia/p6-booking-hoteles-las-palmas-naa.png) ·
[Vueling](../capturas/natalia/p6-vueling-detalle-naa.png) ·
[búsqueda en Vueling](../capturas/natalia/p6-vueling-busqueda-vuelo-detalle-naa.png)

---

## 7. Navegador no Microsoft que se abre al iniciar sesión (08/12, 18:42–18:45)

**Artefacto:** `Users/Richard/NTUSER.DAT`.
**Herramienta:** Autopsy 4.23.1 (visor de registro).

1. `Software\Microsoft\Windows\CurrentVersion\Run`: `Opera Stable`, `OneDrive` y
   `MicrosoftEdgeAutoLaunch_…`.
2. `Opera Stable` = `C:\Users\Richard\AppData\Local\Programs\Opera\launcher.exe`.
3. `...\CurrentVersion\Explorer\StartupApproved\Run`: sin valores.

**Resultado:** `Opera Stable` está en la clave `Run` del usuario.

**Conclusión:** sí, **Opera** estaba configurado para abrirse al iniciar sesión, y no consta
que se desactivara. La clave `Run` se modificó por última vez el 20/02/2023 a las 20:40:49 CET
(es la fecha de la clave entera, no necesariamente la de Opera).

**Segunda fuente (16/12/2026):** comparé los inicios de sesión de `richard` (evento 4624, tipo 2;
cada inicio aparece dos veces con la misma hora) con las ejecuciones de `OPERA.EXE` que muestra
Prefetch. Desde que se modificó la clave `Run` (20/02 20:40:49), en las filas de Prefetch que
revisé Opera arranca entre 14 y 38 segundos después de varios inicios de sesión:

| Inicio de sesión | Ejecución de Opera |
|---|---|
| 20/02 23:54:30 y 23:54:51 | 20/02 23:55:08 |
| 21/02 14:10:27 | 21/02 14:11:04 |
| 22/02 02:00:41 | 22/02 02:01:00 |
| 22/02 14:52:29 y 14:52:39 | 22/02 14:52:53 |

No vi un arranque de Opera cercano tras los inicios de las 21/02 14:13:23, 22/02 00:18, 00:45 y
14:55:18. Es coherente con la clave `Run`, pero no pruebo que Opera arrancara en todos los
inicios de sesión: Prefetch guarda pocas horas por programa y solo revisé las filas visibles.

Capturas de la segunda fuente: [inicios de sesión de richard](../capturas/natalia/p7-logons-richard-4624-lista-naa.png) ·
[ejecuciones de Opera](../capturas/natalia/p5-prefetch-opera-ejecutado-naa.png)

Capturas: [clave Run](../capturas/natalia/p7-registro-run-opera-naa.png) ·
[ruta de Opera](../capturas/natalia/p7-registro-run-opera-ruta-naa.png) ·
[StartupApproved](../capturas/natalia/p7-startupapproved-sin-valores-naa.png) ·
[metadatos NTUSER.DAT](../capturas/natalia/p7-metadatos-ntuser-dat-naa.png)

---

## 8. ¿Envió información de la empresa por correo? (08/12, 17:38–18:22)

**Artefactos:** perfil de Thunderbird
(`Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/`).
**Herramienta:** Autopsy 4.23.1 (módulo Email Parser).

1. Autopsy → `E-Mail Messages`, carpetas `[Gmail]` (`Todos`, `Enviados`) y `Default`.
   **Ojo:** algunas respuestas recibidas las vi en `Default` y no en `Todos`.
2. Conversación entre `proba1.seguridade` (firma «Richard Eduardo Warner») y
   `proba2.seguridade` (firma «Tom»):

**Resultado:**

| Fecha y hora CET | Qué |
|---|---|
| 20/02 20:53–21:16 | Habla de condiciones económicas y de una «operación»; Tom pide saber qué tiene |
| 22/02 00:58 | Ofrece enviar una muestra a cambio de dinero |
| 22/02 01:06:44 | Envía **4 adjuntos** |
| 22/02 01:22:41 | Tom ofrece un pago en bitcoin a cambio del enlace con todo el código |
| 22/02 15:06 | Envía un enlace a Drive protegido con contraseña y pide el pago |
| 22/02 15:08 | Tom responde que ya está hecho y pide la contraseña |
| 22/02 15:10 | Envía la contraseña |

   La oferta de las 01:22:41 está en otro fichero de correo, `ImapMail/imap.gmail.com/INBOX`
   (carpeta `Default`, 1.582.348 bytes; MD5 `a97fb1844415fb0a1f8a63b692ee3af0`), no en `Todos`.
   Captura de sus metadatos: [fichero INBOX](../capturas/natalia/p8-metadatos-fichero-correo-default-inbox-naa.png).

3. Los 4 adjuntos son ficheros `pom.xml` (configuración) del proyecto **Social Query 2.0**:

| Parte | Tamaño (bytes) | MD5 |
|---|---|---|
| view | 905 | `d174c59f6048dc03480fa600d22f85c4` |
| model | 2576 | `c630071c36725d7789b45dfc2d0768a7` |
| principal | 18538 | `282df97f407be26a39b574c1a908c2a4` |
| controller | 1320 | `7e3299f5325c3cbb1b5b3776716e5116` |

Son ficheros derivados (Autopsy los extrae del fichero de correo `Todos`), por eso no tienen
marcas de tiempo propias.

4. **Corroboración:** a las 01:05–01:06 se abren ficheros de Social Query en la memoria USB,
   justo antes de enviar los adjuntos; hay búsquedas de «google drive» (01:24) y
   «bitcoin wallet» (01:30 y 14:59). Además, el historial muestra un acceso a la carpeta
`C:/Users/Richard/Proyectos` el 21/02 a las 23:40:06.

**Conclusión:** sí, desde esa cuenta se enviaron a un tercero ficheros de Social Query y un
enlace a un material protegido.

**Límites:** no está probado que Tom trabaje para la competencia. No abrí el enlace, así que
no sé qué contiene. Los adjuntos son configuración, no el código completo.

**Error corregido:** las capturas de los adjuntos abiertos en ventana aparte no mostraban el
nombre del caso; las repetí.

Capturas: [enviados](../capturas/natalia/p8-correos-enviados-lista-naa.png) ·
[1](../capturas/natalia/p8-correo-1-richard-a-tom-20feb-2053-naa.png) ·
[2](../capturas/natalia/p8-correo-2-respuesta-tom-20feb-2105-naa.png) ·
[3](../capturas/natalia/p8-correo-3-richard-a-tom-20feb-2116-naa.png) ·
[4](../capturas/natalia/p8-correo-4-cambios-22feb-0058-naa.png) ·
[5](../capturas/natalia/p8-correo-5-envio-muestra-22feb-0106-naa.png) ·
[oferta](../capturas/natalia/p8-correo-oferta-tom-22feb-0122-naa.png) ·
[6](../capturas/natalia/p8-correo-6-enlace-material-22feb-1506-naa.png) ·
[7](../capturas/natalia/p8-correo-7-respuesta-tom-22feb-1508-naa.png) ·
[8](../capturas/natalia/p8-correo-8-envio-contrasena-22feb-1510-naa.png) ·
[búsquedas](../capturas/natalia/p8-busquedas-drive-bitcoin-22feb-naa.png) ·
[fichero de correo](../capturas/natalia/p8-metadatos-fichero-correo-todos-naa.png)

Adjuntos: [lista](../capturas/natalia/p8-adjuntos-muestra-lista-naa.png) ·
[nombres](../capturas/natalia/p8-adjuntos-muestra-nombres-pom-naa.png) ·
[view](../capturas/natalia/p8-adjunto-1-pom-view-naa.png) y
[sus hashes](../capturas/natalia/p8-metadatos-adjunto-1-view-naa.png) ·
[model](../capturas/natalia/p8-adjunto-2-pom-model-naa.png) y
[sus hashes](../capturas/natalia/p8-metadatos-adjunto-2-model-naa.png) ·
[principal](../capturas/natalia/p8-adjunto-3-pom-principal-naa.png) y
[sus hashes](../capturas/natalia/p8-metadatos-adjunto-3-principal-naa.png) ·
[controller](../capturas/natalia/p8-adjunto-4-pom-controller-naa.png) y
[sus hashes](../capturas/natalia/p8-metadatos-adjunto-4-controller-naa.png)

---

## 9. Cierre: hashes al terminar (16/12/2026, 12:10–12:30)

Al dar por terminado el análisis volví a calcular los tres hashes de mi copia y de la maestra y
los comparé con los del 07/12 (apartado 1). Primero guardé los valores esperados y luego los
calculé y comparé en el mismo comando:

```powershell
$e = [ordered]@{ MD5='DFDFBA2231E3FA409676B1B737474288'; SHA1='F476A81089A10F9D5393AA8C2F8BBCCDB87F7D3C'; SHA256='66D6EE7A61EA7A986E8F6BB54B9986F79D95B5A0278BEF86678ED42ACE320D9B' }
foreach ($a in $e.Keys) { $h = (Get-FileHash C:\forense\P03\copia\traidor.img -Algorithm $a).Hash; "$a $h " + $(if ($h -eq $e[$a]) { 'COINCIDE' } else { 'DIFIERE' }) }
```

Para la maestra repetí el segundo comando con la ruta `C:\forense\P03\maestra\traidor.img`.

| Fichero | Hora | MD5 | SHA-1 | SHA-256 | Resultado |
|---|---|---|---|---|---|
| `copia\traidor.img` | 12:10:04–12:19:01 | `DFDFBA2231E3FA409676B1B737474288` | `F476A81089A10F9D5393AA8C2F8BBCCDB87F7D3C` | `66D6EE7A61EA7A986E8F6BB54B9986F79D95B5A0278BEF86678ED42ACE320D9B` | Los tres coinciden |
| `maestra\traidor.img` | 12:20:14–12:30:45 | `DFDFBA2231E3FA409676B1B737474288` | `F476A81089A10F9D5393AA8C2F8BBCCDB87F7D3C` | `66D6EE7A61EA7A986E8F6BB54B9986F79D95B5A0278BEF86678ED42ACE320D9B` | Los tres coinciden |

**Conclusión:** la maestra y mi copia de trabajo son idénticas a las del 07/12, así que no han
cambiado durante el análisis.

Capturas: [hashes de cierre de la copia](../capturas/natalia/p1-hashes-cierre-copia-naa.png) ·
[hashes de cierre de la maestra](../capturas/natalia/p1-hashes-cierre-maestra-naa.png)

---

## Límites generales y pendientes

- No analicé el espacio no asignado ni ejecuté Keyword Search.
- No revisé `Web Form Autofill`, `Web Bookmarks` ni los documentos PDF.
- El horario de trabajo (lunes a viernes, 9:00–18:00) es una suposición del grupo: no consta
  en la imagen.
- Hashes de cierre hechos el 16/12/2026 (apartado 9).
