# Informe de análisis forense · Portátil de R. Warner

| | |
|---|---|
| **Cliente** | InnovaTech Solutions, S.L. · Laura Ortega Pinzón (Personas y Cumplimiento) |
| **Referencia** | ITS-P03 |
| **Peritos** | Grupo 2: Luis Miguel Gomila Domínguez (custodio), Pablo Ostenero Reyes, Natalia Alejo Pérez y Gonzalo García Vega |
| **Fecha del informe** | 17/12/2026 |
| **Documentos que lo acompañan** | [Anexo de hallazgos](anexo-hallazgos.md) · Registro de custodia (`registro-custodia.pdf`) · [Notas de trabajo](notas/) |

---

# Parte 1 · Resumen ejecutivo

**Qué nos pidieron.** Revisar el portátil de la empresa que usaba Richard Eduardo Warner para saber si se llevó información de los proyectos y si usó el equipo para otras cosas durante el trabajo.

**Qué hemos encontrado.**

1. **La copia del disco que nos entregaron es fiable.** No ha sido modificada. Dos de los tres códigos de control que apuntó Alan tienen un carácter mal escrito, porque los copió a mano y son cadenas muy largas. El tercero coincide exactamente, y el disco es correcto.
2. **Richard vendió parte del proyecto Social Query a una persona de fuera.** Entre el 20 y el 22 de febrero de 2023 habló por correo con un tal "Tom", desde una cuenta de Gmail personal que configuró en el portátil. Primero le envió una muestra del proyecto. Después le envió un enlace a un fichero guardado en Google Drive y su contraseña. Tom le ofreció **hasta 100.000 pagados en bitcoin**.
3. **Usó una memoria USB.** Conectó una memoria Kingston llamada "Mantemento". En ella tenía la carpeta del proyecto Social Query, y de ahí sacó los ficheros que envió.
4. **Usó el portátil para fines personales en horario de trabajo.** Vio vídeos de fútbol y de música rock durante varias horas, y buscó y vio una película por internet ("Trabajo basura").
5. **Estaba preparando un viaje.** Buscó vuelos de Vigo a Las Palmas de Gran Canaria para marzo de 2023. No hay prueba de que comprara el billete.
6. **Tenía el navegador Opera configurado para abrirse solo** al entrar en el portátil.

No hemos encontrado envíos de **Ligueitor** ni de **Palomitas**.

**Qué significa para la empresa.** Richard incumplió la política de uso de medios tecnológicos en sus tres puntos: conectó una memoria USB, envió información de la empresa a una cuenta externa y usó el equipo para fines personales. Además, hay indicios claros de que **vendió información del proyecto Social Query** a un tercero. Desde el portátil no se puede saber qué había exactamente dentro del fichero de Google Drive, quién es "Tom" ni si el pago llegó a hacerse.

**Qué recomendamos.**

- **Guardar la evidencia tal como está**, con su registro de custodia, por si hay un procedimiento judicial.
- **Hablar con la asesoría jurídica** sobre las acciones contra Richard y contra quien compró la información.
- **Dar por expuesto el proyecto Social Query**: revisar qué contraseñas, claves o datos de clientes había en él y cambiarlos.
- **Bloquear las memorias USB** en los portátiles de la empresa y vigilar el envío de ficheros a cuentas personales.
- **Pedir a Alan que confirme** los códigos de control que apuntó, para dejar cerrado el error de copia.
- Si los abogados lo ven necesario, **pedir a Google por la vía legal** el contenido del fichero compartido.

---

# Parte 2 · Informe técnico

## 1. Objeto y alcance

InnovaTech nos encarga analizar la imagen del disco del portátil corporativo que usaba Richard Eduardo Warner para responder a ocho preguntas:

| # | Pregunta |
|---|---|
| P1 | ¿La imagen entregada es íntegra? |
| P2 | ¿Qué usuario usaba Richard y cuándo inició sesión por última vez? |
| P3 | ¿Cuál es el nombre del equipo y la versión del sistema operativo? |
| P4 | ¿Conectó alguna memoria USB? ¿Cuál y cuándo? |
| P5 | ¿Usaba el equipo para fines personales en horario de trabajo (fútbol, rock, películas)? |
| P6 | ¿Tenía previsto ir a algún sitio tras dejar la empresa y cómo pensaba llegar? |
| P7 | ¿Tenía algún navegador, aparte de los de Microsoft, que se abriera solo al iniciar sesión? |
| P8 | ¿Envió información de la empresa por correo a la competencia o a terceros? |

**Alcance.** Como pide la asesoría jurídica de InnovaTech, el análisis se limita a estas preguntas. Los datos de la vida privada de Richard que no tienen relación con el encargo no se describen y aparecen difuminados en las capturas. Tampoco se reproducen la contraseña, el enlace de Google Drive ni la dirección bitcoin.

## 2. Evidencia y cadena de custodia

| | |
|---|---|
| **Evidencia** | Imagen del disco `traidor.img`, hecha por Alan (sistemas de InnovaTech) |
| **Tamaño** | 53.687.091.200 bytes |
| **Custodio** | Luis Miguel Gomila Domínguez |

**Pasos que se siguieron (hora de Madrid):**

1. **Recepción (02/12/2026).** El custodio recibe la imagen de Alan por el enlace de descarga. Es la primera transferencia del registro de custodia.
2. **Comprobación de los hashes (04/12/2026, de 16:12 a 16:35)**, antes de abrir la imagen con ninguna herramienta, con PowerShell `Get-FileHash`:

| Hash | Calculado | Anotado por Alan | Resultado |
|---|---|---|---|
| MD5 | `dfdfba2231e3fa409676b1b737474288` | `dfdfba2231e3fa409676b1b737474208` | Distinto en 1 carácter |
| SHA-1 | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | **Igual** |
| SHA-256 | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d96` | Distinto en 1 carácter |

   **Dónde fallan:**

   - **MD5:** el **penúltimo carácter** (el 31 de 32). Nosotros obtenemos un **8** y Alan anotó un **0** (`...4288` frente a `...4208`).
   - **SHA-256:** el **último carácter** (el 64 de 64). Nosotros obtenemos una **b** y Alan anotó un **6** (`...0d9b` frente a `...0d96`).

   **Explicación:** si la imagen hubiera cambiado aunque fuera en un solo bit, los tres hashes serían completamente diferentes, no solo un carácter. Aquí el SHA-1 es idéntico y los otros dos fallan en un único carácter cada uno. Además, son caracteres que se parecen mucho al escribirlos o leerlos: un **8 y un 0**, y una **b y un 6**. Alan apuntó los hashes **a mano**, y al copiar a mano cadenas tan largas (32 y 64 caracteres) es fácil equivocarse en uno. Por eso concluimos que son **erratas al anotar**, no un cambio en la imagen. Desde aquí, la referencia son los hashes calculados, y recomendamos que Alan confirme los valores originales (ver resumen ejecutivo). Para evitar este problema, los hashes deberían copiarse y pegarse desde la herramienta, nunca escribirse a mano.

3. **Maestra protegida.** La imagen recibida queda como **maestra**, en solo lectura, y no se vuelve a abrir.
4. **Copia verificada (04/12/2026, de 16:38 a 17:22).** El custodio hace una copia de la maestra y calcula sus tres hashes: **coinciden** con los de la maestra.
5. **Reparto al grupo.** El custodio entrega a Pablo la copia verificada el 04/12/2026 a las 17:22. A Gonzalo le pasó la imagen el mismo 02/12/2026, antes de comprobar los hashes con los de Alan: es un error de orden, y queda anotado. Los hashes de la copia de Gonzalo (02/12/2026 16:57) coinciden con los que el custodio calculó después para la maestra, así que la copia es correcta. Cada uno trabaja sobre su propia copia de trabajo y comprueba que sus tres hashes son los de la maestra. Natalia descargó la imagen del mismo enlace con su cuenta el 07/12/2026 y comprobó igualmente que sus tres hashes coinciden con los de la maestra. Cada copia es una línea del registro de custodia.
6. **Segunda comprobación.** Autopsy (módulo Data Source Integrity) da los mismos hashes (LMGD y POR) y `certutil` da el mismo SHA-256 (NAP).
7. **Cierre (del 11/12/2026 al 16/12/2026).** Al terminar, cada integrante vuelve a calcular los hashes de su copia y el custodio los de la maestra: **son los mismos que al principio**. La evidencia no ha cambiado durante el análisis.

Hallazgo del anexo: [H-01](anexo-hallazgos.md#h-01).

## 3. Método

**Herramientas:**

| Herramienta | Versión | Uso |
|---|---|---|
| PowerShell `Get-FileHash` | 5.1 | Hashes de la imagen y de las copias |
| `certutil` (Windows) | La del sistema | Segunda comprobación del SHA-256 (NAP) |
| Autopsy | 4.23.1 | Análisis de la imagen y visor del registro (todos) |
| Registry Explorer (Eric Zimmerman) | 2026.10.2 | Solo para la SAM (LMGD) |
| PowerShell `Get-WinEvent` | 5.1 | Leer los inicios de sesión de `Security.evtx` (NAP) |
| Python 3 (`base64`, `hashlib`) | 3 | Sacar a mano los adjuntos del correo y calcular sus hashes (POR) |

**Preparación de Autopsy.** Cada integrante crea su caso con el nombre `AFI-NombreApellido-P03`, que se ve en sus capturas. Los módulos comunes son Recent Activity (registro, navegadores, USB, programas), Hash Lookup, File Type Identification, Extension Mismatch Detector, Embedded File Extractor, Email Parser y Data Source Integrity. Algunos integrantes añadieron Keyword Search e Interesting Files Identifier. Cada uno explica en sus notas qué módulos activó y por qué.

**Zona horaria.** En el registro (`SYSTEM\ControlSet001\Control\TimeZoneInformation`) el equipo está en **Romance Standard Time**, es decir, **hora de Madrid**. En febrero de 2023 es **CET (UTC+1)**. El grupo acordó trabajar en esa zona y configurar Autopsy en Europe/Madrid. **Todas las horas de este informe están en CET.** El visor de registro de Autopsy da las horas de las claves en UTC: se han pasado a CET (+1 h). [H-02](anexo-hallazgos.md#h-02).

**Cómo se trabaja.** Los cuatro integrantes analizan las ocho preguntas, cada uno sobre su copia. Para cada pregunta se busca el artefacto que la responde y, siempre que se puede, una segunda fuente que lo confirme. Después se ponen en común los resultados. Cada hallazgo tiene su ficha en el [anexo](anexo-hallazgos.md), con ruta, contenido, fechas, tamaño, hash y las capturas de cada integrante que lo encontró. **Horario de trabajo supuesto:** de lunes a viernes, de 9:00 a 18:00. No consta en la imagen.

## 4. Resultados

### P1 · Integridad de la imagen

**La imagen es íntegra.** Los cuatro integrantes obtienen los mismos tres hashes. El SHA-1 coincide con el de Alan. En el MD5 y el SHA-256 Alan se equivocó al apuntarlos a mano en un solo carácter: en el MD5 escribió un 0 donde va un 8 (penúltimo carácter) y en el SHA-256 un 6 donde va una b (último carácter). Son caracteres fáciles de confundir al escribir a mano; un cambio real en la imagen cambiaría el hash entero (ver apartado 2). *Hallazgo: [H-01](anexo-hallazgos.md#h-01).*

### P2 · Usuario y último inicio de sesión

Richard usaba la cuenta local **`richard`** (RID 1001, grupo Administradores, carpeta `C:\Users\Richard`), creada el 20/02/2023 a las 19:33:00. Su **último inicio de sesión fue el 22/02/2023 a las 14:55:18 CET**. Lo dicen tres fuentes que coinciden al segundo: la SAM, la clave ProfileList y el evento 4624 de `Security.evtx`. Esa sesión se cerró a las 22:56:41. *Hallazgos: [H-03](anexo-hallazgos.md#h-03) a [H-07](anexo-hallazgos.md#h-07).*

### P3 · Equipo y sistema operativo

El equipo se llama **LADRONERA** y tiene **Windows 10 Pro Education N, versión 22H2 (compilación 19045.2604), de 64 bits**, instalado el 20/02/2023 a las 19:30:01. *Hallazgos: [H-08](anexo-hallazgos.md#h-08) y [H-09](anexo-hallazgos.md#h-09).*

### P4 · Memoria USB

Sí. Conectó una **Kingston DataTraveler 3.0**, número de serie **002618525C8EF0B0E87D2853**, con el nombre **"Mantemento"**, que Windows montó como **E:** dentro de la sesión de `richard`.

- Primera conexión: **20/02/2023 a las 21:09:49**.
- Última conexión registrada: **22/02/2023 a las 01:27:42**.
- La desconexión no consta.

En el USB estaban la carpeta del proyecto **`E:\social-query-2.0`** (abierta el 22/02 de 01:05 a 01:06) y el comprimido **`E:\social-query.7z`** (abierto el 22/02 a las 18:05). *Hallazgos: [H-10](anexo-hallazgos.md#h-10) a [H-14](anexo-hallazgos.md#h-14).*

### P5 · Uso personal en horario de trabajo

Sí.

- **Fútbol:** martes 21/02 de 14:11 a 17:57 y miércoles 22/02 de 17:26 a 17:31.
- **Rock:** miércoles 22/02 de 15:11 a 18:00.
- **Película:** "Trabajo basura" (1999), buscada y vista por internet en Firefox el 22/02 desde las 15:29.
- **VLC:** reproductor de vídeo descargado a las 15:34:19, instalado a las 15:34:35 y abierto a las 17:24:57 del 22/02.

El consumo de datos de Firefox y Opera en esas horas (SRUM) confirma que se estaba viendo vídeo. No hay películas guardadas en el disco. *Hallazgos: [H-15](anexo-hallazgos.md#h-15) a [H-22](anexo-hallazgos.md#h-22).*

### P6 · Viaje previsto

Pensaba ir a **Las Palmas de Gran Canaria en avión, desde Vigo**, con **Vueling** como primera opción. El 22/02 entre las 01:32 y las 01:36 buscó un vuelo de ida y vuelta con ida el **1/03/2023**, llegó a la pantalla de datos del pasajero y miró hoteles. También comparó en eDreams del **11 al 18/03/2023**. Ese mismo día escribió a dos conocidos que se iba de la empresa y que se iba a tomar unas vacaciones, sin decir dónde. **No hay billete ni confirmación** en el equipo. *Hallazgos: [H-23](anexo-hallazgos.md#h-23) a [H-25](anexo-hallazgos.md#h-25).*

### P7 · Navegador que se abre solo

Sí, **Opera**. En `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` está el valor **"Opera Stable"**, que apunta a `C:\Users\Richard\AppData\Local\Programs\Opera\launcher.exe`. No está desactivado en `StartupApproved`. El Prefetch confirma que Opera se ejecutaba en cada sesión, segundos después de iniciarla. *Hallazgos: [H-26](anexo-hallazgos.md#h-26) a [H-28](anexo-hallazgos.md#h-28).*

### P8 · Envío de información de la empresa

Sí. Desde su cuenta personal **proba1.seguridade@gmail.com**, configurada en Thunderbird el 20/02, Richard habló con **"Tom" (proba2.seguridade@gmail.com)**, que actúa como comprador:

1. El **20/02** negocian una subida de sueldo y "la operación".
2. El **22/02 a las 01:06:44** le envía como muestra **los 4 `pom.xml` del proyecto Social Query**, sacados de la memoria USB (E:).
3. A las **01:22:41** Tom le ofrece **hasta 100K en bitcoin** por "todo el código".
4. Ese día sube `social-query.7z` a Google Drive y a las **15:01** comparte un fichero.
5. A las **15:06:09** le envía el **enlace a ese fichero**, con contraseña, y una dirección bitcoin para cobrar.
6. A las **15:10:23**, cuando Tom dice "Hecho", le envía la **contraseña**.

No aparecen envíos de Ligueitor ni de Palomitas. *Hallazgos: [H-29](anexo-hallazgos.md#h-29) a [H-38](anexo-hallazgos.md#h-38).*

## 5. Línea temporal

**Quién encontró cada hallazgo.** La columna "Hallazgo" lleva a la ficha del anexo, donde están **las capturas de cada integrante** que lo encontró. Así no se repiten pruebas y se sabe de quién es cada una. La columna "Encontrado por" usa estas siglas (**Todos** si lo encontraron los cuatro):

| Siglas | Integrante |
|---|---|
| **LMGD** | Luis Miguel Gomila Domínguez |
| **POR** | Pablo Ostenero Reyes |
| **NAP** | Natalia Alejo Pérez |
| **GGV** | Gonzalo García Vega |

Todas las horas están en **CET (UTC+1), hora de Madrid**. La columna "Artefacto y ruta" da la **ruta en Windows**, es decir, dónde estaba el artefacto en el portátil de Richard. En la imagen, su unidad `C:` es la partición `vol_vol3` de Autopsy. La ruta exacta en Autopsy está en la ficha de cada hallazgo. En las claves del registro, la flecha (→) separa el fichero del registro de la clave que hay dentro. Las filas marcadas con (\*) tienen una diferencia de horas explicada debajo de la tabla.

| Fecha y hora (CET) | Qué hizo Richard | Artefacto y ruta | Herramienta | Hallazgo | Encontrado por |
|---|---|---|---|---|---|
| 20/02/2023 19:30:01 | Se instala Windows en el portátil | `C:\Windows\System32\config\SOFTWARE` → `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion` (`InstallDate`) | Autopsy 4.23.1 | [H-09](anexo-hallazgos.md#h-09) | Todos |
| 20/02/2023 19:33:00 | Se crea su cuenta `richard` | `C:\Windows\System32\config\SAM` → `HKLM\SAM\SAM\Domains\Account\Users` | Registry Explorer 2026.10.2 y Autopsy 4.23.1 | [H-03](anexo-hallazgos.md#h-03) | Todos |
| 20/02/2023 20:40:49 | Deja Opera configurado para abrirse solo | `C:\Users\Richard\NTUSER.DAT` → `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | Autopsy 4.23.1 | [H-26](anexo-hallazgos.md#h-26) | Todos |
| 20/02/2023 20:45:56 | Configura su Gmail personal en Thunderbird | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\INBOX` (fecha de creación) | Autopsy 4.23.1 | [H-33](anexo-hallazgos.md#h-33) | NAP |
| 20/02/2023 20:53:11 | Pide a Tom dinero por "la operación que acordamos" | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\[Gmail].sbd\Enviados` | Autopsy 4.23.1 (Email Parser) | [H-29](anexo-hallazgos.md#h-29) | LMGD, NAP, GGV |
| 20/02/2023 21:05:16 | Tom acepta la subida; "la operación" depende de lo que ofrezca | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\INBOX` | Autopsy 4.23.1 (Email Parser) | [H-29](anexo-hallazgos.md#h-29) | NAP |
| 20/02/2023 21:09:49 | Conecta por primera vez la memoria USB Kingston | `C:\Windows\System32\config\SYSTEM` → `HKLM\SYSTEM\ControlSet001\Enum\USBSTOR\Disk&Ven_Kingston&Prod_DataTraveler_3.0&Rev_\002618525C8EF0B0E87D2853&0\Properties` (0064) | Autopsy 4.23.1 | [H-10](anexo-hallazgos.md#h-10) | Todos |
| 20/02/2023 21:09:50 | El USB se monta como E: en su sesión | `C:\Windows\System32\config\SYSTEM` → `HKLM\SYSTEM\MountedDevices` y `C:\Users\Richard\NTUSER.DAT` → `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\MountPoints2` | Autopsy 4.23.1 | [H-11](anexo-hallazgos.md#h-11) | Todos |
| 20/02/2023 21:16:49 | Responde a Tom que mirará qué puede hacer | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\[Gmail].sbd\Enviados` | Autopsy 4.23.1 (Email Parser) | [H-29](anexo-hallazgos.md#h-29) | NAP, GGV |
| 21/02/2023 14:10:27 y 14:11:04 | Inicia sesión y Opera se abre solo 37 s después | `C:\Windows\System32\winevt\Logs\Security.evtx` (4624) y `C:\Windows\Prefetch\OPERA.EXE-58AB7365.pf` | PowerShell `Get-WinEvent` y Autopsy 4.23.1 | [H-28](anexo-hallazgos.md#h-28) | NAP |
| 21/02/2023 14:11 a 17:57 | Ve vídeos y noticias de fútbol en horario de trabajo | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History` | Autopsy 4.23.1 | [H-15](anexo-hallazgos.md#h-15) | Todos |
| 21/02/2023 17:12 | Opera recibe unos 400 MB en una hora (vídeo) | `C:\Windows\System32\sru\SRUDB.dat` | Autopsy 4.23.1 | [H-21](anexo-hallazgos.md#h-21) | LMGD |
| 22/02/2023 00:58:55 | Ofrece a Tom una "muestra" y dice que tiene que irse de la empresa | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\[Gmail].sbd\Enviados` | Autopsy 4.23.1 (Email Parser) | [H-30](anexo-hallazgos.md#h-30) | LMGD, NAP, GGV |
| 22/02/2023 01:01:19 | Tom le pide que envíe la muestra | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\INBOX` | Autopsy 4.23.1 (Email Parser) | [H-30](anexo-hallazgos.md#h-30) | LMGD |
| 22/02/2023 01:04:58 (\*) | La carpeta `E:\social-query-2.0` aparece en el USB | `C:\Users\Richard\AppData\Local\Microsoft\Windows\UsrClass.dat` (Shell Bags) | Autopsy 4.23.1 | [H-13](anexo-hallazgos.md#h-13) | LMGD |
| 22/02/2023 01:05:50 a 01:06:37 | Abre las carpetas del proyecto Social Query en E: | `C:\Users\Richard\AppData\Roaming\Microsoft\Windows\Recent\social-query-model.lnk`, `social-query-2.0.lnk`, `social-query-controller.lnk` y `social-query-view.lnk` | Autopsy 4.23.1 | [H-13](anexo-hallazgos.md#h-13) | LMGD, POR, NAP |
| 22/02/2023 01:06:44 | **Envía a Tom los 4 `pom.xml` de Social Query** | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\[Gmail].sbd\Todos` (correo "Re: Cambios" y adjuntos) | Autopsy 4.23.1 y Python 3 | [H-31](anexo-hallazgos.md#h-31) | Todos |
| 22/02/2023 01:06:44 | Los adjuntos se tomaron de la carpeta del USB | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\prefs.js` | Autopsy 4.23.1 (Keyword Search) | [H-32](anexo-hallazgos.md#h-32) | LMGD |
| 22/02/2023 01:22:41 | Tom le ofrece hasta 100K en bitcoin | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\INBOX` | Autopsy 4.23.1 (Email Parser) | [H-33](anexo-hallazgos.md#h-33) | LMGD, POR, NAP |
| 22/02/2023 01:24:24 a 01:25:00 | Entra en Google Drive con su cuenta personal | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History` y `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\Web Data` | Autopsy 4.23.1 | [H-34](anexo-hallazgos.md#h-34) | LMGD, NAP |
| 22/02/2023 01:27:42 (\*) | Última conexión registrada del USB | `C:\Windows\System32\config\SYSTEM` → `HKLM\SYSTEM\ControlSet001\Enum\USBSTOR\Disk&Ven_Kingston&Prod_DataTraveler_3.0&Rev_\002618525C8EF0B0E87D2853&0\Properties` (0066) | Autopsy 4.23.1 | [H-10](anexo-hallazgos.md#h-10) | Todos |
| 22/02/2023 01:28:06 | Abre la unidad E: "Mantemento" | `C:\Users\Richard\AppData\Roaming\Microsoft\Windows\Recent\Mantemento (E).lnk` | Autopsy 4.23.1 | [H-12](anexo-hallazgos.md#h-12) | Todos |
| 22/02/2023 01:30:01 a 01:30:12 | Busca cómo crear un monedero bitcoin | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History` (Web Search) | Autopsy 4.23.1 | [H-38](anexo-hallazgos.md#h-38) | LMGD, NAP |
| 22/02/2023 01:32 a 01:36 | Busca vuelo Vigo → Las Palmas y llega a los datos del pasajero | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History` | Autopsy 4.23.1 | [H-23](anexo-hallazgos.md#h-23) | Todos |
| 22/02/2023 01:32 a 01:36 | Las pestañas del viaje quedan guardadas en Opera | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\Sessions\Tabs_13321547579302362` | Autopsy 4.23.1 | [H-24](anexo-hallazgos.md#h-24) | LMGD, POR, GGV |
| 22/02/2023 01:40 | Escribe a un conocido que se va de la empresa y que se tomará vacaciones | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\[Gmail].sbd\Enviados` | Autopsy 4.23.1 | [H-25](anexo-hallazgos.md#h-25) | NAP, GGV |
| 22/02/2023, antes de 14:53:37 | Sube `social-query.7z` a Google Drive | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\Sessions\Session_13321547578074101` | Autopsy 4.23.1 | [H-35](anexo-hallazgos.md#h-35) | LMGD |
| 22/02/2023 14:55:18 (\*) | **Último inicio de sesión** | `C:\Windows\System32\config\SAM` → `HKLM\SAM\SAM\Domains\Account\Users\000003E9`, `C:\Windows\System32\config\SOFTWARE` → `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList\S-1-5-21-1553725313-1940681398-2383738127-1001` y `C:\Windows\System32\winevt\Logs\Security.evtx` (4624) | Autopsy 4.23.1, Registry Explorer y `Get-WinEvent` | [H-04](anexo-hallazgos.md#h-04), [H-06](anexo-hallazgos.md#h-06), [H-07](anexo-hallazgos.md#h-07) | Todos |
| 22/02/2023 14:59:03 y 14:59:06 | Vuelve a buscar monedero bitcoin y entra en btcdirect.eu | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History` | Autopsy 4.23.1 | [H-38](anexo-hallazgos.md#h-38) | LMGD, NAP, GGV |
| 22/02/2023 15:01:28 a 15:01:49 | Comparte el fichero en Google Drive | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History` | Autopsy 4.23.1 | [H-36](anexo-hallazgos.md#h-36) | LMGD, POR |
| 22/02/2023 15:06:09 | **Envía a Tom el enlace de Drive** con contraseña | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\[Gmail].sbd\Enviados` | Autopsy 4.23.1 (Email Parser) | [H-37](anexo-hallazgos.md#h-37) | Todos |
| 22/02/2023 15:08:59 | Tom responde "Hecho" y pide la contraseña | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\INBOX` | Autopsy 4.23.1 (Email Parser) | [H-37](anexo-hallazgos.md#h-37) | LMGD, NAP, GGV |
| 22/02/2023 15:10:23 | **Envía la contraseña a Tom** | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\[Gmail].sbd\Enviados` | Autopsy 4.23.1 (Email Parser) | [H-37](anexo-hallazgos.md#h-37) | LMGD, NAP, GGV |
| 22/02/2023 15:11 a 18:00 | Escucha música rock en YouTube en horario de trabajo | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History` | Autopsy 4.23.1 | [H-17](anexo-hallazgos.md#h-17) | Todos |
| 22/02/2023 15:25:57 | Escribe a otro conocido que acaba de decirle a su jefe que se va | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\[Gmail].sbd\Enviados` | Autopsy 4.23.1 | [H-25](anexo-hallazgos.md#h-25) | NAP, GGV |
| 22/02/2023 15:29:30 a 15:41:12 | Busca y ve la película "Trabajo basura" en Firefox | `C:\Users\Richard\AppData\Roaming\Mozilla\Firefox\Profiles\mt13hmmn.default-release\places.sqlite` | Autopsy 4.23.1 | [H-18](anexo-hallazgos.md#h-18) | Todos |
| 22/02/2023 15:34:19 | Descarga el reproductor VLC con Edge | `C:\Users\Richard\AppData\Local\Microsoft\Edge\User Data\Default\History` | Autopsy 4.23.1 | [H-19](anexo-hallazgos.md#h-19) | LMGD, POR, NAP |
| 22/02/2023 15:34:35 (\*) | Instala VLC | `C:\Windows\Prefetch\VLC-3.0.18-WIN64.EXE-5EF154D8.pf` | Autopsy 4.23.1 | [H-20](anexo-hallazgos.md#h-20) | LMGD, NAP |
| 22/02/2023 15:55 | Firefox lleva recibidos 73,7 MB (la película) | `C:\Windows\System32\sru\SRUDB.dat` | Autopsy 4.23.1 | [H-21](anexo-hallazgos.md#h-21) | LMGD |
| 22/02/2023 17:24:57 | Abre VLC | `C:\Windows\Prefetch\VLC.EXE-A11F73EE.pf` | Autopsy 4.23.1 | [H-20](anexo-hallazgos.md#h-20) | LMGD, NAP |
| 22/02/2023 17:26 a 17:31 | Lee noticias de fútbol en horario de trabajo | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History` | Autopsy 4.23.1 | [H-16](anexo-hallazgos.md#h-16) | GGV |
| 22/02/2023 18:04:55 | Abre la unidad E: | `C:\Users\Richard\AppData\Roaming\Microsoft\Windows\Recent\E.lnk` | Autopsy 4.23.1 | [H-14](anexo-hallazgos.md#h-14) | POR, NAP |
| 22/02/2023 18:05:58 y 18:06:55 | Abre `E:\social-query.7z` con 7-Zip | `C:\Users\Richard\AppData\Roaming\Microsoft\Windows\Recent\social-query.lnk` | Autopsy 4.23.1 | [H-14](anexo-hallazgos.md#h-14) | Todos |
| 22/02/2023 22:56:41 | **Cierra su última sesión** en el portátil | `C:\Users\Richard\NTUSER.DAT` (Modified) y `C:\Windows\System32\config\SOFTWARE` → `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList\S-1-5-21-1553725313-1940681398-2383738127-1001` (`LocalProfileUnloadTime`) | Autopsy 4.23.1 | [H-05](anexo-hallazgos.md#h-05), [H-06](anexo-hallazgos.md#h-06) | Todos |

### Diferencias de horas (\*)

| Hecho | Lo que dicen los artefactos | A cuál damos más peso y por qué |
|---|---|---|
| Carpeta `E:\social-query-2.0` | Las Shell Bags dan 00:05-00:06 y los accesos directos (.lnk) 01:05-01:06 | A los **.lnk**. Autopsy muestra las Shell Bags **en UTC aunque pone CET**: la carpeta `C:\Users\Richard` sale a las 18:33 y se creó a las 19:33. Sumando 1 h, las dos fuentes coinciden. |
| Conexiones del USB | El registro da la última conexión a las 01:27:42, pero el USB se usa a las 01:05 y otra vez a las 18:04-18:06 | El registro solo guarda la primera y la última conexión. Los .lnk prueban que E: estaba montada en esos momentos, así que **se conectó más veces** de las que guarda el registro. Para saber **cuándo se usó**, pesan los .lnk; para la **primera conexión**, el valor 0064. |
| Instalación de VLC | El BAM pone el instalador a las 17:24:56 y el Prefetch a las 15:34:35. Installed Programs da 16:24:56 | Al **Prefetch**: el BAM solo guarda la última ejecución, y el Prefetch dice que el instalador se ejecutó una sola vez y cuadra con la descarga (15:34:19). Installed Programs muestra esa clave sin aplicar la zona horaria: hay que sumarle 1 h. |
| Último inicio de sesión | Opera arranca a las 14:52:53 (Prefetch) y guarda sus pestañas a las 14:52:59, antes del inicio de sesión de la SAM (14:55:18) | A la **SAM, ProfileList y el evento 4624**, que coinciden al segundo. El equipo es una máquina virtual (VirtualBox), que puede ajustar el reloj al arrancar, y pudo haber un inicio anterior en ese arranque. |
| MountPoints2 | La clave se escribió el 20/02 a las 21:09:50 y la subclave del USB el 22/02 a las 01:27:42 | No se contradicen: la clave se crea con la primera conexión y la subclave se actualiza con la última. |

## 6. Límites del análisis

- **No sabemos qué hay dentro del fichero de Google Drive**: está fuera del portátil y protegido con contraseña. Que sea `social-query.7z` lo apoyan tres datos: Drive dice que ese día se subió `social-query.7z`, Tom pide "el enlace con todo el código" y Richard le manda "el enlace al material".
- **No sabemos quién es "Tom"** ni para qué empresa trabaja. Por los correos, actúa en nombre de una empresa que quiere contratar a Richard y comprar el código, pero no se puede afirmar que sea la competencia.
- **No hay prueba de que el pago se hiciera.** Tom dice "Hecho", pero en el equipo no hay ningún justificante.
- **No podemos comparar los adjuntos con los originales**, que estaban en el USB, y el USB no es parte de la evidencia. La relación se apoya en los .lnk y en `prefs.js`.
- **No sabemos dónde se creó `social-query.7z`.** 7-Zip se instaló después de la subida a Drive, así que pudo crearse en otro equipo.
- **No hay billete de avión**: solo búsquedas.
- La **desconexión del USB** no quedó registrada.
- **Ligueitor y Palomitas** no aparecen en ningún envío, pero esta búsqueda no tiene captura en el anexo. No podemos descartar que se llevara información por otras vías que no dejan rastro en el portátil.
- El **horario de trabajo** es una suposición del grupo. Si el real es otro, cambia qué actividad cae "en horario".

## 7. Conclusiones

El 20/02/2023, con el portátil recién instalado, Richard configura Opera para que se abra solo, conecta su Gmail personal, negocia con "Tom" una "operación" a cambio de dinero y conecta una memoria USB Kingston ("Mantemento"). La madrugada del 22/02 abre en el USB la carpeta del proyecto Social Query, envía a Tom cuatro ficheros del proyecto como muestra, recibe una oferta de hasta 100K en bitcoin y busca vuelos a Las Palmas. Ese mismo día, en horario de trabajo, sube `social-query.7z` a Google Drive, envía a Tom el enlace y la contraseña y cuenta por correo que ya le ha dicho a su jefe que se va. Además, el 21 y el 22/02 usa el equipo para ver fútbol, rock y una película durante la jornada. Los hallazgos prueban el envío de información de Social Query, pero no qué contenía el fichero de Drive, quién es Tom ni que el pago se hiciera.
