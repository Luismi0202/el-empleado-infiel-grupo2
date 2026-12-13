# Notas de trabajo · Pablo Ostenero Reyes

Proyecto P03 · El empleado infiel · Cliente: InnovaTech Solutions, S.L. · Ref. ITS-P03
Caso en Autopsy: `AFI-PabloOstenero-P03`

- **Custodio del grupo:** Luis Miguel Gomila Domínguez
- **Zona horaria de trabajo del grupo:** Europe/Madrid, CET (UTC+01:00) (motivo: es la zona del equipo analizado, según `TimeZoneInformation`, y la del cliente)
- **Herramientas y versiones:**
  - PowerShell 5.1.26100.10248 (`Get-FileHash`), según `$PSVersionTable.PSVersion`
  - Autopsy 4.23.1 (todos los módulos de ingesta en la versión 4.23.1)
  - Python 3 (módulos `base64` y `hashlib`), usado en P4 y P8 para decodificar valores y adjuntos
  - Registry Explorer: no se ha usado
- **Convenciones:** cada paso lleva la hora local en que lo hice (HH:MM, Europe/Madrid); "~" indica una hora aproximada, reconstruida después. Las horas de los artefactos van siempre con su zona indicada.

---

## 0. Recepción de la imagen y copia de trabajo

- 2026-12-04 17:22 (UTC+01:00) Recibo del custodio, Luis Miguel Gomila Domínguez, una copia de la imagen `traidor.img` en una memoria USB (pendrive). La guardo en `D:\traidor\traidor.img`. Este fichero se conserva y no se abre en ninguna herramienta.
- 2026-12-08 18:04 (UTC+01:00) Hago mi copia de trabajo a partir del fichero recibido (`D:\traidor\traidor.img`), para no trabajar sobre lo que me entregó el custodio. La copia queda en `D:\AFI imagen\traidor.img\traidor.img`, con 53.687.091.200 bytes según Autopsy.
- 2026-12-10 18:40 Primer intento de verificación con `Get-FileHash D:\AFI imagen\traidor.img\traidor.img -Algorithm MD5, SHA1, SHA256`. Dos errores, y no se calculó ningún hash:
  1. `-Algorithm` solo admite un valor por ejecución en esta versión de PowerShell ("No se puede convertir el valor al tipo System.String").
  2. La ruta tiene un espacio ("AFI imagen") y no iba entre comillas, así que PowerShell la partió en dos argumentos ("No se encuentra ningún parámetro de posición que acepte el argumento...").
  Corrección: la ruta entre comillas y una ejecución por algoritmo.
- 2026-12-10 18:41:33 – 18:47:03 (UTC+01:00) Verificación de `D:\AFI imagen\traidor.img\traidor.img` con `Get-FileHash`, ruta entre comillas y una ejecución por algoritmo (MD5, SHA1, SHA256):

  | Algoritmo | Mi copia (calculado) | Maestra (custodio) | Anotado por Alan | Frente al custodio | Frente a Alan |
  |---|---|---|---|---|---|
  | MD5 | `dfdfba2231e3fa409676b1b737474288` | `dfdfba2231e3fa409676b1b737474288` | `dfdfba2231e3fa409676b1b737474208` | Coincide | No coincide: penúltimo carácter, 8 frente a 0 |
  | SHA-1 | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | Coincide | Coincide |
  | SHA-256 | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d96` | Coincide | No coincide: último carácter, b frente a 6 |

  **Resultado:** mi copia de trabajo es idéntica a la maestra en los tres algoritmos.

  Análisis de la diferencia con Alan: el SHA-1 coincide exactamente, y el MD5 y el SHA-256 difieren en un único carácter cada uno. Por el efecto avalancha, si la imagen hubiera cambiado aunque fuera en un bit, los tres hashes serían completamente distintos, no casi iguales. Se atribuye a errores de transcripción en los hashes que anotó Alan (8/0 y b/6 se confunden fácilmente al escribirlos a mano). Pendiente de que InnovaTech lo confirme con Alan.

  Captura: [p0-hash-copia-por.png](../capturas/pablo/p0-hash-copia-por.png)
- Observación: la copia se hizo el 2026-12-08 y se añadió a Autopsy el 2026-12-09, pero sus hashes no se comprobaron hasta el 2026-12-10, después del análisis en Autopsy. Lo dejo anotado como error de orden en el procedimiento: lo correcto era verificarla antes de abrirla. Coincide en los tres algoritmos con la maestra, lo que confirma que ni la copia ni Autopsy (que trabaja en solo lectura sobre la imagen) la han alterado.
- 2026-12-11 11:04 (UTC+01:00) Paso al custodio los datos de mi copia de trabajo (quién la hizo, cuándo, ruta y hashes iniciales) para su línea del registro de custodia, junto con los hashes del cierre.

## 0.1 Preparación de Autopsy

- 2026-12-09 ~19:52 (UTC+01:00) Caso creado: `AFI-PabloOstenero-P03`, justo antes de añadir la fuente de datos.
- 2026-12-09 19:53:03 (UTC+01:00) Fuente de datos añadida: `D:\AFI imagen\traidor.img\traidor.img` (mi copia de trabajo, no el fichero recibido del custodio). Tipo Raw Single, 53.687.091.200 bytes, sector de 512 bytes. Zona horaria en el asistente: Europe/Madrid. **No introduje hashes en el asistente**: los campos MD5, SHA1 y SHA256 de la fuente aparecen vacíos. Los calculó después Data Source Integrity (ver P1).
- 2026-12-10 19:08 Compruebo en Data Sources Summary → Container que la fuente apunta a la copia de trabajo (File Paths: `D:\AFI imagen\traidor.img\traidor.img`). La captura [p0-autopsy-fuente-por.png](../capturas/pablo/p0-autopsy-fuente-por.png) muestra solo el diálogo, sin el nombre del caso; la prueba válida es [p1-autopsy-integridad-por.png](../capturas/pablo/p1-autopsy-integridad-por.png) (2026-12-10 20:17), que muestra el mismo panel Container con File Paths, Time Zone y el caso `AFI-PabloOstenero-P03` en la barra de título.
- Módulos de ingesta **activados** y por qué:

  | Módulo | Por qué |
  |---|---|
  | Recent Activity | Extrae del registro y de los navegadores los usuarios, el sistema, los USB, el historial web, las descargas, los programas ejecutados e instalados y los documentos recientes (P2 a P7). |
  | Hash Lookup | Calcula el hash de cada fichero para las fichas de hallazgos. |
  | File Type Identification | Identifica el tipo real de cada fichero por su firma. Lo necesitan otros módulos. |
  | Extension Mismatch Detector | Detecta ficheros con la extensión cambiada para disimularlos (P8). |
  | Embedded File Extractor | Abre comprimidos y documentos Office para ver su contenido (P8). |
  | Picture Analyzer | Extrae los metadatos EXIF de las imágenes (fecha, dispositivo, ubicación). Sirve para fechar imágenes relacionadas con P5 y P6. |
  | Keyword Search | Busca los nombres de los proyectos y palabras clave en todo el disco (P5, P6, P8). |
  | Email Parser | Analiza los buzones PST, OST, MBOX y EML para encontrar correos enviados (P8). |
  | Interesting Files Identifier | Marca ficheros llamativos según reglas predefinidas. |
  | Data Source Integrity | Calcula el hash de la imagen dentro de Autopsy (segunda fuente para P1). |

- Módulos **desactivados**: el resto de módulos de ingesta de Autopsy 4.23.1 se dejaron sin marcar porque no responden a ninguna de las ocho preguntas y alargan mucho la ingesta de una imagen de 50 GB.
- Ingesta: el trabajo de ingesta empezó el 2026-12-09 19:53:03 (UTC+01:00) y Autopsy se cerró antes de terminarlo. En Data Sources Summary → Ingest History aparece un solo trabajo, con End Time "N/A" e Ingest Status "Started". Hay 774.416 ficheros y 29.600 artefactos procesados, pero la imagen no tiene hashes calculados, lo que indica que Data Source Integrity no llegó a terminar. Un intento de ingesta anterior quedó corrupto y no mostraba resultados, por lo que se descartó.
- 2026-12-10 19:53 Decisión: no repito la ingesta completa (tarda muchas horas y se ha cortado dos veces por el tamaño de la imagen). Conservo este caso, relanzo solo los módulos necesarios y compruebo, pregunta a pregunta, que cada módulo ha dado resultados. Captura: [p0-autopsy-ingest-history-por.png](../capturas/pablo/p0-autopsy-ingest-history-por.png) (solo el diálogo, sin el nombre del caso: documenta el proceso, no es un hallazgo)
- 2026-12-10 20:00 Compruebo qué módulos dieron resultados: aparecen Data Artifacts → E-Mail Messages (Email Parser), Analysis Results → Extension Mismatch Detected (Extension Mismatch Detector) y Analysis Results → Interesting Items (Interesting Files Identifier; en Autopsy 4.23.1 sus resultados se agrupan con ese nombre). Una búsqueda de `Ligueitor` con Keyword Search no da resultados: queda pendiente comprobar si es porque el índice está incompleto o porque el término no aparece en el texto indexado.
- 2026-12-10 20:04 El panel de Keyword Search indica 414.365 ficheros indexados, frente a 774.416 ficheros en la fuente. La diferencia no prueba por sí sola que el índice esté incompleto, porque Autopsy no indexa todos los ficheros (por ejemplo, ejecutables o ficheros sin texto extraíble). Lo compruebo con una búsqueda por nombre, que no depende del índice.
- 2026-12-10 20:07 Tools → File Search by Attributes → Name: `Ligueitor` y `Palomitas` no devuelven ningún fichero cuyo nombre los contenga; `Social` devuelve 100 resultados (exportados a `Results_Social.csv`). Con Keyword Search, `palomitas` sí aparece dentro del contenido de un par de ficheros. **Conclusión:** el índice de Keyword Search funciona (encuentra texto dentro de los ficheros), así que no relanzo ese módulo. Que `Ligueitor` no salga ni por nombre ni por contenido se investigará en P8 (otro nombre, comprimido o adjunto).
- 2026-12-10 21:01:25 – 21:07:27 (UTC+01:00) Relanzo solo el módulo Hash Lookup (clic derecho sobre `traidor.img` → Run Ingest Modules), porque en la ingesta inicial no llegó a calcular los hashes de todos los ficheros: NTUSER.DAT aparecía con MD5 y SHA-256 "Not calculated" (ver P2). Ingest History: "Completed".
- 2026-12-10 21:17 Compruebo NTUSER.DAT en File Metadata: sigue mostrando MD5 y SHA-256 "Not calculated" aunque Hash Lookup aparece como "Completed". Lo más probable es que el módulo no vuelva a procesar los ficheros que ya trató en la ingesta anterior. Decisión: no repito la ingesta. Los hashes de los ficheros que vayan a las fichas de hallazgos los calcularé uno por uno, exportando cada fichero desde Autopsy (Extract File) a una carpeta fuera de la evidencia y aplicándole `Get-FileHash`.

## 0.2 Zona horaria del equipo

- 2026-12-10 20:26 Fichero: `/img_traidor.img/vol_vol3/Windows/System32/config/SYSTEM` (11.272.192 bytes; Modified 2023-02-22 23:00:00 CET), visto en la pestaña Application de Autopsy.
- `Select\Current` = `0x1` → ControlSet activo: `ControlSet001`
- `ControlSet001\Control\TimeZoneInformation` (última escritura de la clave: 2023-02-20 18:27:25 UTC = 19:27:25 CET):
  - `TimeZoneKeyName` = `Romance Standard Time` → zona de Madrid, París y Bruselas (Europe/Madrid)
  - `Bias` = `0xffffffc4` = -60 minutos → UTC+01:00 en horario estándar
  - `ActiveTimeBias` = `0xffffffc4` = -60 minutos → cuando se escribió por última vez, el equipo estaba en UTC+01:00 (CET, horario de invierno)
  - `DynamicDaylightTimeDisabled` = `0x0` → el cambio automático al horario de verano estaba activado
  - `StandardBias` = 0 y `DaylightBias` = -60 (una hora más en verano, UTC+02:00)
- **Conclusión:** el equipo estaba configurado en la zona de Madrid: CET (UTC+01:00) en invierno y CEST (UTC+02:00) en verano. En 2023, el horario de verano empezó el 26 de marzo, así que los hechos de febrero de 2023 están en UTC+01:00.
- **Aviso para todo el análisis:** el visor de registro de Autopsy muestra las horas de modificación de las claves en UTC ("GMT+00:00"), mientras que las tablas de ficheros y artefactos las muestran en la zona configurada en Autopsy (CET). Las horas del registro hay que sumarles una hora antes de pasarlas a la línea temporal.
- Captura: [p0-registro-zona-horaria-por.png](../capturas/pablo/p0-registro-zona-horaria-por.png)
- Decisión del grupo: se trabaja en Europe/Madrid, CET (UTC+01:00), porque es la zona del equipo analizado y la del cliente. Todas las horas de estas notas van en esa zona, salvo las que se indican expresamente en UTC. La fuente de datos se añadió con la zona Europe/Madrid (Data Sources Summary → Container → Time Zone: Europe/Madrid, visible en [p1-autopsy-integridad-por.png](../capturas/pablo/p1-autopsy-integridad-por.png)), y todas las tablas de Autopsy muestran las horas en CET.

---

## P1 · ¿La imagen es íntegra?

- **Pregunta:** si la imagen entregada por InnovaTech es íntegra.
- **Artefacto:** la propia imagen, mi copia de trabajo `D:\AFI imagen\traidor.img\traidor.img` (53.687.091.200 bytes), comparada con los hashes que anotó Alan y con los que calculó el custodio para la maestra.
- **Herramienta y versión:** PowerShell `Get-FileHash` (primera fuente); Autopsy 4.23.1, módulo Data Source Integrity 4.23.1 (segunda fuente).
- **Qué hice (con horas):**
  - 2026-12-10 18:41:33 – 18:47:03 (UTC+01:00) Cálculo de MD5, SHA-1 y SHA-256 de mi copia con `Get-FileHash` (detalle y errores previos en la sección 0).
  - 2026-12-10 20:11:42 – 20:14:57 (UTC+01:00) En Autopsy, clic derecho sobre `traidor.img` → Run Ingest Modules, solo con Data Source Integrity marcado. En Ingest History, este segundo trabajo aparece como "Completed". Al no haber introducido hashes al añadir la fuente, el módulo los calcula y los guarda en la fuente de datos.
  - 2026-12-10 20:17 Data Sources Summary → Container: aparecen los hashes calculados por Autopsy. Los comparo con los de PowerShell, con los del custodio y con los de Alan.
- **Qué salió:**

  | Algoritmo | PowerShell (mi copia) | Autopsy, Data Source Integrity | Custodio (maestra) | Alan |
  |---|---|---|---|---|
  | MD5 | `dfdfba2231e3fa409676b1b737474288` | `dfdfba2231e3fa409676b1b737474288` | `dfdfba2231e3fa409676b1b737474288` | `...474208` (difiere en el penúltimo carácter) |
  | SHA-1 | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | Coincide |
  | SHA-256 | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | `...320d96` (difiere en el último carácter) |

- **Segunda fuente:** el módulo Data Source Integrity de Autopsy, con una implementación distinta a la de PowerShell, obtiene los mismos tres hashes.
- **Conclusión:** la imagen es íntegra. Dos herramientas independientes dan los mismos tres hashes, idénticos a los que calculó el custodio para la maestra. Frente a los hashes que anotó Alan, el SHA-1 coincide exactamente y el MD5 y el SHA-256 difieren en un único carácter cada uno (8/0 y b/6). Una alteración de la imagen, por mínima que fuera, cambiaría por completo los tres hashes (efecto avalancha), así que las diferencias se atribuyen a errores de transcripción en la anotación de Alan. Se recomienda que InnovaTech confirme con Alan los valores originales.
- **Capturas:** [p0-hash-copia-por.png](../capturas/pablo/p0-hash-copia-por.png) (PowerShell), [p1-autopsy-integridad-por.png](../capturas/pablo/p1-autopsy-integridad-por.png) (Data Sources Summary → Container, con el caso `AFI-PabloOstenero-P03` en la barra de título).
- **Errores o callejones sin salida:** el primer intento con PowerShell falló por la sintaxis (sección 0). La ingesta inicial no llegó a ejecutar Data Source Integrity, por lo que hubo que relanzarlo solo (sección 0.1).

## P2 · Usuario de Richard y último inicio de sesión

- **Pregunta:** qué usuario usaba Richard y cuándo inició sesión por última vez.
- **Artefacto:** cuentas del equipo extraídas por Autopsy (OS Accounts) del hive `Windows/System32/config/SAM`; perfil `Users/Richard`.
- **Herramienta y versión:** Autopsy 4.23.1 (OS Accounts)
- **Qué hice (con horas):**
  - 2026-12-10 ~20:35 Abro OS Accounts en el árbol de Autopsy. Aparecen las cuentas de sistema `S-1-5-18` (SYSTEM), `S-1-5-19` (LOCAL SERVICE) y varias `S-1-5-80-...` (NT SERVICE), que se descartan por ser cuentas internas de Windows y servicios. Aparece la cuenta **`richard`**:
    - SID: `S-1-5-21-1553725313-1940681398-2383738127-1001` → RID **1001**, la primera cuenta de usuario creada en el equipo después de las integradas (500–504).
    - Home Directory: `C:/Users/Richard`
    - Full Name, Type y Creation Date: vacíos en Autopsy. Autopsy no muestra en esta vista el último inicio de sesión ni el número de inicios.
    - Otras cuentas en la lista, sin nombre de inicio de sesión: `S-1-5-21-1553725313-1940681398-2383738127-1000` y `S-1-5-21-3933942852-973373972-2766786355-1032` (esta última con un identificador de equipo distinto). Ninguna de las dos tiene subclave en el SAM del equipo (ver paso siguiente), así que no son cuentas locales activas: Autopsy las crea a partir de propietarios de ficheros o de otras referencias. Se descartan para esta pregunta.
  - 2026-12-10 ~20:45 La pestaña Data Artifacts del panel inferior no muestra datos para la cuenta `richard`, así que el último inicio de sesión no se puede sacar de esa vista.
  - 2026-12-10 ~20:50 Abro `/img_traidor.img/vol_vol3/Windows/System32/config/SAM` (65.536 bytes; Modified 2023-02-22 22:58:05 CET) en la pestaña Application y navego a `SAM\Domains\Account\Users`. Subclaves: `000001F4` (RID 500, Administrator), `000001F5` (501, Guest), `000001F7` (503, DefaultAccount), `000001F8` (504, WDAGUtilityAccount), cuentas integradas de Windows que se descartan, y `000003E9` (RID 1001 = `richard`).
    - Clave `000003E9`: última modificación 2023-02-22 13:55:18 UTC (14:55:18 CET).
    - Valor `F` (REG_BIN): `03 00 01 00 00 00 00 00 6A 1C 1E 4C C5 46 D9 01 ...`. Los bytes 8 a 15 (`6A 1C 1E 4C C5 46 D9 01`) son el último inicio de sesión en formato FILETIME (little-endian: `0x01D946C54C1E1C6A`, intervalos de 100 ns desde el 1601-01-01 UTC). Decodificado: **2023-02-22 13:55:18 UTC = 14:55:18 CET**. Coincide con la última modificación de la clave, que es lo esperado: Windows reescribe el valor `F` en cada inicio de sesión.
    - No se anota el número de inicios de sesión (bytes 0x42–0x43 del valor `F`): la pregunta no lo pide y el visor de Autopsy muestra el valor `F` truncado.
  - 2026-12-10 ~20:55 Abro `/img_traidor.img/vol_vol3/Users/Richard/NTUSER.DAT`, pestaña File Metadata: tamaño 1.310.720 bytes; Modified 2023-02-22 22:56:41 CET, Accessed 2023-02-22 22:56:41 CET, Created 2023-02-20 19:33:01 CET, Changed 2023-02-20 19:33:01 CET. MD5 y SHA-256: "Not calculated" (el módulo Hash Lookup no llegó a calcularlos en la ingesta incompleta).
  - 2026-12-10 ~21:00 Abro `/img_traidor.img/vol_vol3/Windows/System32/config/SOFTWARE` (72.351.744 bytes; Modified 2023-02-22 23:00:00 CET) en la pestaña Application y voy a `Microsoft\Windows NT\CurrentVersion\ProfileList\S-1-5-21-1553725313-1940681398-2383738127-1001` (última modificación de la clave: 2023-02-22 21:56:41 UTC = 22:56:41 CET):
    - `ProfileImagePath` = `C:\Users\Richard` → relaciona el SID de la cuenta `richard` con la carpeta de perfil.
    - `LocalProfileLoadTimeHigh` / `Low` = `0x01d946c5` / `0x4c34c0c5` → FILETIME `0x01d946c54c34c0c5` = **2023-02-22 13:55:18 UTC (14:55:18 CET)**: carga del perfil, es decir, inicio de sesión.
    - `LocalProfileUnloadTimeHigh` / `Low` = `0x01d94708` / `0x8b905789` → FILETIME `0x01d947088b905789` = **2023-02-22 21:56:41 UTC (22:56:41 CET)**: descarga del perfil, es decir, cierre de sesión.
- **Qué salió:** la cuenta de Richard es `richard` (RID 1001), con perfil en `C:\Users\Richard`. Su último inicio de sesión registrado en el SAM es el 2023-02-22 a las 14:55:18 CET. El NTUSER.DAT se escribió por última vez el mismo día a las 22:56:41 CET.
- **Segunda fuente:** `ProfileList` en SOFTWARE. La carga del perfil (14:55:18 CET) coincide al segundo con el último inicio de sesión del SAM, y la descarga del perfil (22:56:41 CET) coincide al segundo con la última modificación de NTUSER.DAT. Tres artefactos de dos hives distintos y del sistema de ficheros cuentan la misma historia.
- **Conclusión:** Richard usaba la cuenta local `richard` (SID `S-1-5-21-1553725313-1940681398-2383738127-1001`, perfil `C:\Users\Richard`), la única cuenta de usuario no integrada del equipo. Su último inicio de sesión fue el **2023-02-22 a las 14:55:18 CET** (SAM, corroborado por ProfileList) y esa sesión se cerró el mismo día a las **22:56:41 CET** (ProfileList, corroborado por la última modificación de NTUSER.DAT).
- **Capturas:** [p2-usuario-osaccount-por.png](../capturas/pablo/p2-usuario-osaccount-por.png), [p2-sam-richard-por.png](../capturas/pablo/p2-sam-richard-por.png), [p2-ntuser-metadata-por.png](../capturas/pablo/p2-ntuser-metadata-por.png), [p2-profilelist-por.png](../capturas/pablo/p2-profilelist-por.png).
- **Errores o callejones sin salida:** la pestaña Data Artifacts de OS Accounts no mostraba el último inicio de sesión, así que hubo que leer el valor `F` del SAM a mano. El hash de NTUSER.DAT no está calculado por la ingesta incompleta.

## P3 · Nombre del equipo y versión del sistema operativo

- **Pregunta:** nombre del equipo y versión del sistema operativo.
- **Artefacto:** hives `SYSTEM` y `SOFTWARE` (`/img_traidor.img/vol_vol3/Windows/System32/config/`), leídos por Autopsy (Operating System Information) y directamente en su visor de registro.
- **Herramienta y versión:** Autopsy 4.23.1 (Data Artifacts → Operating System Information, extraído por el módulo Recent Activity; pestaña Application para el registro).
- **Qué hice (con horas):**
  - 2026-12-10 ~23:05 Data Artifacts → Operating System Information (1 resultado), pestaña Data Artifacts:
    - Name: **LADRONERA**
    - Program Name: **Windows 10 Pro Education N**
    - Processor Architecture: AMD64 · Temporary Files Directory: `%SystemRoot%\TEMP` · Path: `C:\Windows`
    - Product ID: `00378-50000-00001-AA619` · Owner: Richard
    - Autopsy no muestra en esta vista la versión ni la compilación.
  - 2026-12-10 ~23:08 `SYSTEM` → `ControlSet001\Control\ComputerName\ComputerName` (última modificación de la clave: 2023-02-22 13:53:33 UTC = 14:53:33 CET):
    - `ComputerName` (REG_SZ) = **`LADRONERA`**
  - 2026-12-10 ~23:12 `SOFTWARE` → `Microsoft\Windows NT\CurrentVersion` (última modificación de la clave: 2023-02-22 21:58:20 UTC = 22:58:20 CET):

    | Valor | Tipo | Dato | Interpretación |
    |---|---|---|---|
    | `ProductName` | REG_SZ | Windows 10 Pro Education N | Nombre comercial |
    | `EditionID` | REG_SZ | ProfessionalEducationN | Edición Pro Education N (versión europea sin reproductor multimedia) |
    | `DisplayVersion` | REG_SZ | 22H2 | Versión |
    | `ReleaseId` | REG_SZ | 2009 | Identificador interno de la rama 20H2 y posteriores |
    | `CurrentBuild` / `CurrentBuildNumber` | REG_SZ | 19045 | Compilación |
    | `UBR` | REG_DWORD | `0x00000a2c` (2604) | Revisión de actualización → compilación completa **19045.2604** |
    | `CurrentMajorVersionNumber` / `CurrentMinorVersionNumber` | REG_DWORD | 10 / 0 | Windows 10.0 |
    | `InstallDate` | REG_DWORD | `0x63f3bc29` (1676917801) | Tiempo Unix → **2023-02-20 18:30:01 UTC = 19:30:01 CET** |
    | `InstallTime` | REG_QWORD | 133213914018257991 | FILETIME → 2023-02-20 18:30:01 UTC = 19:30:01 CET (coincide con `InstallDate`) |
    | `RegisteredOwner` | REG_SZ | Richard | Propietario registrado |
    | `ProductId` | REG_SZ | 00378-50000-00001-AA619 | Coincide con lo que muestra Autopsy |
- **Qué salió:** el equipo se llama LADRONERA y tiene Windows 10 Pro Education N, versión 22H2, compilación 19045.2604, de 64 bits (AMD64). El sistema se instaló el 2023-02-20 a las 19:30:01 CET.
- **Segunda fuente:** el nombre del equipo coincide en Operating System Information de Autopsy y en la clave `ComputerName` de SYSTEM. El sistema operativo coincide en Autopsy (Program Name) y en `ProductName` de SOFTWARE. La compilación 19045 es menor que 22000, así que se confirma que es Windows 10 y no un Windows 11 que se presente como Windows 10. `InstallDate` e `InstallTime` dan la misma fecha de instalación en dos formatos distintos. Además, la creación del perfil de Richard (NTUSER.DAT, Created 2023-02-20 19:33:01 CET) es tres minutos posterior a la instalación, lo que cuadra.
- **Conclusión:** el equipo se llama **LADRONERA** y tiene **Windows 10 Pro Education N, versión 22H2 (compilación 19045.2604), de 64 bits**, instalado el **2023-02-20 a las 19:30:01 CET**. El propietario registrado es Richard.
- **Capturas:** [p3-sistema-autopsy-por.png](../capturas/pablo/p3-sistema-autopsy-por.png), [p3-computername-registro-por.png](../capturas/pablo/p3-computername-registro-por.png), [p3-currentversion-registro-por.png](../capturas/pablo/p3-currentversion-registro-por.png), [p3-currentversion2-registro-por.png](../capturas/pablo/p3-currentversion2-registro-por.png).
- **Errores o callejones sin salida:** ninguno.

## P4 · Memorias USB conectadas

- **Pregunta:** si conectó alguna memoria USB, cuál y cuándo.
- **Artefacto:** hive `SYSTEM` (`/img_traidor.img/vol_vol3/Windows/System32/config/SYSTEM`): `ControlSet001\Enum\USB` y `ControlSet001\Enum\USBSTOR`.
- **Herramienta y versión:** Autopsy 4.23.1 (Data Artifacts → USB Device Attached, extraído por Recent Activity; pestaña Application para el registro).
- **Qué hice (con horas):**
  - 2026-12-10 ~23:18 Data Artifacts → USB Device Attached (3 resultados, todos con fuente SYSTEM):

    | Date/Time | Device Make | Device Model | Device ID | Decisión |
    |---|---|---|---|---|
    | 2023-02-22 22:58:13 CET | (vacío) | ROOT_HUB30 | `4&24054718&0&0` | Se descarta: es el concentrador raíz USB 3.0 del propio equipo, no un dispositivo conectado |
    | 2023-02-22 01:27:42 CET | Kingston Technology | DataTraveler 100 G3/G4/SE9 G2/50 | `002618525C8EF0B0E87D2853` | **Memoria USB** |
    | 2023-02-22 22:58:14 CET | VirtualBox | USB Tablet | `5&12c8f4c0&0&1` | Se descarta: es el puntero virtual de VirtualBox, no un almacenamiento. Indica que el sistema analizado se ejecutaba en una máquina virtual VirtualBox |

  - 2026-12-10 ~23:22 `SYSTEM` → `ControlSet001\Enum\USBSTOR\Disk&Ven_Kingston&Prod_DataTraveler_3.0&Rev_\002618525C8EF0B0E87D2853&0` (última modificación de la clave: 2023-02-20 20:09:49 UTC = 21:09:49 CET):
    - `FriendlyName` = **Kingston DataTraveler 3.0 USB Device**
    - `HardwareID` = `USBSTOR\DiskKingstonDataTraveler_3.0____...`
    - `Service` = `disk`; `ClassGUID` = `{4d36e967-e325-11ce-bfc1-08002be10318}` (clase de unidades de disco) → es un dispositivo de almacenamiento masivo.
    - El número de serie de la clave de USBSTOR (`002618525C8EF0B0E87D2853`) coincide con el Device ID de Autopsy: es el mismo dispositivo.
    - Subclaves: `Device Parameters` y `Properties`.
    - La hora de Autopsy (2023-02-22 01:27:42 CET) y la última modificación de la clave de USBSTOR (2023-02-20 21:09:49 CET) no coinciden. Lo aclaro con las propiedades del dispositivo.
  - 2026-12-10 ~23:28 `...\002618525C8EF0B0E87D2853&0\Properties\{83da6326-97a6-4088-9453-a1923f573b29}`. Cada subclave tiene un valor `(Default)` REG_BIN con una fecha FILETIME de 8 bytes (little-endian, intervalos de 100 ns desde el 1601-01-01 UTC):

    | Subclave | Significado | Bytes | Fecha decodificada (UTC) | Fecha (CET) |
    |---|---|---|---|---|
    | `0064` | Primera instalación del dispositivo | `80 39 65 49 67 45 D9 01` | 2023-02-20 20:09:49 | **2023-02-20 21:09:49** |
    | `0066` | Última conexión | `40 81 30 7A 54 46 D9 01` | 2023-02-22 00:27:42 | **2023-02-22 01:27:42** |
    | `0067` | Última desconexión | (la subclave no tiene valores) | — | — |

    - La primera instalación (`0064`) coincide con la última modificación de la clave de USBSTOR, porque esa clave se crea al instalar el dispositivo. La última conexión (`0066`) coincide con la hora que muestra Autopsy en USB Device Attached. **Las dos horas no se contradicen: miden cosas distintas.** La memoria se conectó por primera vez el 20/02 y por última vez el 22/02.
    - `0067` no tiene valores (la clave se modificó el 2023-02-22 00:27:42 UTC, al conectar): no consta ninguna desconexión registrada después de la última conexión. Puede que la memoria se retirara sin que Windows lo registrara (por ejemplo, al apagar el equipo con ella puesta o al desconectarla de la máquina virtual). No se puede afirmar a qué hora se retiró.
  - 2026-12-10 ~23:35 Exporto desde Autopsy (Extract File) `/img_traidor.img/vol_vol3/Windows/INF/setupapi.dev.log` para buscar en él la instalación de la memoria. Fichero exportado: 1.193.983 bytes, 12.553 líneas, MD5 `e57395ba56b767c132a3a4309f46f935`, SHA-256 `72e2bfd230a90440cd176da707e11c9d8502b57179f6448cfb40dfae47dcf956`.
    - Busco `002618525C8EF0B0E87D2853`, `Kingston`, `DataTraveler` y `USBSTOR`: **ningún resultado**. El fichero no registra la instalación de la memoria.
    - El log contiene 23 secciones (del 2023-02-20 19:32 al 2023-02-22 22:59, hora local) y 6 sesiones de arranque. Hay una sesión que empieza el 2023-02-20 a las 19:29:35 y la siguiente no llega hasta el 2023-02-21 a las 14:10:10, así que la primera conexión de la memoria (2023-02-20 21:09:49 CET) ocurrió dentro de una sesión registrada, pero no dejó entrada. Las únicas instalaciones de dispositivos que aparecen son los controladores de VirtualBox (19:37 del 20/02) y actualizaciones de controladores.
    - **Callejón sin salida:** `setupapi.dev.log` no sirve como segunda fuente de la conexión del USB en esta imagen. Se buscará la corroboración en MountedDevices, MountPoints2 (NTUSER.DAT de Richard) y los accesos directos a ficheros de la memoria.
    - Dato útil para la línea temporal: las sesiones de arranque del log (`[Boot Session: ...]`, hora local) son 2023-02-20 19:29:35, 2023-02-21 14:10:10, 2023-02-22 00:45:47, 2023-02-22 01:59:18, 2023-02-22 14:53:48 y 2023-02-22 22:58:11. El arranque de las 14:53:48 del 22/02 es justo anterior al último inicio de sesión de Richard (14:55:18, ver P2) y coincide con la modificación de la clave `ComputerName` (14:53:33, ver P3).
  - 2026-12-10 ~23:42 `SYSTEM` → `MountedDevices` (en la raíz del hive). Valores: `\DosDevices\C:`, `\??\Volume{3947eff2-b14c-11ed-bd20-806e6f6e6963}`, `\DosDevices\D:`, `\??\Volume{6ea50e59-b155-11ed-bd23-080027a836fe}` y `\DosDevices\E:`.
    - `\DosDevices\E:` (REG_BIN) contiene en UTF-16 la cadena `_??_USBSTOR#Disk&Ven_Kingston&Prod_DataTraveler_3.0&Rev_#002618525C8EF0B0E87D2853&0#{53f56307-b6bf-11d0-94f2-00a0c91efb8b}` → **Windows asignó la letra E: a la memoria Kingston con número de serie 002618525C8EF0B0E87D2853.** El `{53f56307-...}` es la clase de interfaz de disco.
  - 2026-12-10 ~23:47 `Users/Richard/NTUSER.DAT` → `Software\Microsoft\Windows\CurrentVersion\Explorer\MountPoints2` (última modificación de la clave: 2023-02-20 20:09:50 UTC = **21:09:50 CET**). Subclaves: `CPC`, `{1905a532-0000-0000-0000-303300000000}`, `{3947eff2-b14c-11ed-bd20-806e6f6e6963}` y `{6ea50e59-b155-11ed-bd23-080027a836fe}`.
    - La clave `MountPoints2` del usuario `richard` se modificó **un segundo después** de la primera instalación de la memoria (0064: 21:09:49 CET). MountPoints2 registra los volúmenes que se montan durante la sesión del usuario, así que la memoria se conectó mientras había una sesión de `richard` abierta.
    - Los GUID de volumen son de versión 1 y llevan dentro su fecha de creación: `{3947eff2-b14c-11ed-...}` → 2023-02-20 18:27:25 UTC (19:27:25 CET, durante la instalación de Windows: volumen del sistema) y `{6ea50e59-b155-11ed-...}` → 2023-02-20 19:33:20 UTC (20:33:20 CET). 
  - 2026-12-10 ~23:52 Compruebo el contenido de los otros valores de `MountedDevices`:
    - `\??\Volume{6ea50e59-b155-11ed-bd23-080027a836fe}` → `_??_USBSTOR#Disk&Ven_Kingston&Prod_DataTraveler_3.0&Rev_#002618525C8EF0B0E87D2853&0#{53f56307-...}`: **es el volumen de la memoria Kingston.** Está en `MountPoints2` de `richard`, lo que confirma que la memoria se montó en su sesión.
    - `\DosDevices\D:` → `\??\SCSI#CdRom&Ven_VBOX&Prod_CD-ROM#...`: es el lector de CD virtual de VirtualBox. Se descarta.
    - Diferencia de horas: la fecha que lleva el GUID `{6ea50e59-...}` (20:33:20 CET) es anterior a la primera instalación de la memoria (0064, 21:09:49 CET). Windows genera estos GUID a partir de bloques de identificadores que reserva por adelantado, así que la fecha del GUID indica cuándo se reservó el bloque, no cuándo se conectó el volumen. **Doy más peso a 0064**, que es el valor que Windows escribe precisamente al instalar el dispositivo, y que además coincide con la modificación de `MountPoints2` (21:09:50 CET).
  - 2026-12-10 ~23:55 Data Artifacts → Recent Documents (55 resultados, extraídos de los `.lnk` de `Users/Richard/AppData/Roaming/Microsoft/Windows/Recent/`), ordenado por Path. Accesos directos que apuntan a la unidad **E:** (la memoria Kingston):

    | Acceso directo | Destino (Path) | Date Accessed (CET) |
    |---|---|---|
    | `Mantemento (E).lnk` | `E:\` | 2023-02-22 01:28:06 |
    | `E.lnk` / `.lnk` | `E:\` | 2023-02-22 18:04:55 / — |
    | `social-query-2.0.lnk` (dos) | `E:\social-query-2.0` y `E:\social-query-2.0\social-query-2.0` | — |
    | `pom.xml.lnk` | `E:\social-query-2.0\social-query-2.0\pom.xml` | — |
    | `social-query-model.lnk` | `E:\social-query-2.0\social-query-2.0\social-query-model` | 2023-02-22 01:05:50 |
    | `social-query-controller.lnk` | `E:\social-query-2.0\social-query-2.0\social-query-controller` | 2023-02-22 01:06:30 |
    | `social-query-view.lnk` | `E:\social-query-2.0\social-query-2.0\social-query-view` | 2023-02-22 01:06:37 |
    | `pom.lnk` / `pom.xml.lnk` | `E:\social-query-2.0\social-query-2.0\social-query-view\...` y `...\social-query-model\...`, `...\social-query-controller\...` | 2023-02-22 01:05:50 / — |
    | `social-query.lnk` | **`E:\social-query.7z`** | 2023-02-22 18:05:58 |
    | `social-query.7z.lnk` | **`E:\social-query.7z`** | — |

    - El acceso directo `Mantemento (E).lnk` indica que la etiqueta del volumen de la memoria era **"Mantemento"**.
    - La memoria contenía la carpeta `social-query-2.0`, con la estructura de un proyecto Maven (`pom.xml` y los módulos `social-query-model`, `-controller` y `-view`): **el código fuente del proyecto Social Query de InnovaTech.** Richard la abrió el 2023-02-22 entre las 01:05:50 y las 01:06:37 CET.
    - En la raíz de la memoria había un comprimido **`E:\social-query.7z`**, abierto o creado el 2023-02-22 a las 18:05:58 CET.
    - Diferencia de horas: hay accesos a E: a las 01:05–01:06 (antes de la "última conexión" del registro, 0066 = 01:27:42) y a las 18:04–18:05 (después, y tras dos reinicios: 01:59:18 y 14:53:48). Los `.lnk` prueban que la memoria estaba montada como E: en esos momentos, así que **se conectó más veces de las que refleja `0066`**, que solo guarda una fecha. Para saber **cuándo se usó**, doy más peso a los `.lnk`, que recogen cada apertura concreta. Para la **primera conexión**, a `0064`.
  - 2026-12-11 ~00:00 Detalle de `social-query.lnk`:
    - Data Artifacts: Path `E:\social-query.7z`; Date Accessed 2023-02-22 18:05:58 CET; Source File Path `/img_traidor.img/vol_vol3/Users/Richard/AppData/Roaming/Microsoft/Windows/Recent/social-query.lnk`. Autopsy no muestra el número de serie ni la etiqueta del volumen dentro del `.lnk`.
    - File Metadata del `.lnk`: 247 bytes; **B** (Created) 2023-02-22 18:05:58 CET, **M** (Modified) 18:06:55 CET, **A** (Accessed) 18:06:55 CET, **C** (Changed) 18:06:55 CET; MD5 `9b3257420fda43a595ec620941bed37b`; SHA-256 `1512bd53c3b89946142b17b2458d7e2719333c84358192e9f554f4e2405f6b00`; entrada MFT 127100, secuencia 13.
    - Interpretación: Windows creó el acceso directo la primera vez que Richard abrió `E:\social-query.7z` (18:05:58) y lo actualizó en una segunda apertura (18:06:55).
- **Qué salió:** se conectó una sola memoria USB: una **Kingston DataTraveler 3.0** con número de serie `002618525C8EF0B0E87D2853`, a la que Windows asignó la letra **E:** y cuya etiqueta de volumen era "Mantemento". Primera conexión: 2023-02-20 21:09:49 CET. Última conexión registrada: 2023-02-22 01:27:42 CET. Los accesos directos de Richard muestran que la usó al menos el 2023-02-22 a las 01:05–01:06, a las 01:28 y a las 18:04–18:06 CET, y que contenía el código fuente del proyecto `social-query-2.0` y un comprimido `social-query.7z`.
- **Segunda fuente:** el mismo dispositivo aparece, con el mismo número de serie, en cinco artefactos: USB Device Attached de Autopsy, `Enum\USBSTOR` (con `Properties` 0064 y 0066) y `MountedDevices` en SYSTEM, `MountPoints2` en el NTUSER.DAT de Richard (modificado un segundo después de la primera conexión) y los `.lnk` de su carpeta `Recent`, que apuntan a E:. `setupapi.dev.log` no registra el dispositivo (callejón sin salida).
- **Conclusión:** Richard conectó al portátil una memoria USB Kingston DataTraveler 3.0 (n.º de serie `002618525C8EF0B0E87D2853`, letra E:), incumpliendo la política de la empresa. La conectó por primera vez el **20/02/2023 a las 21:09:49 CET**, dentro de su sesión, y volvió a usarla el **22/02/2023**. Ese día abrió desde la memoria el código del proyecto Social Query (**01:05–01:06 CET**) y un comprimido `E:\social-query.7z` (**18:05:58 y 18:06:55 CET**). **Límites:** no consta a qué hora se desconectó por última vez. Los `.lnk` prueban que esos ficheros estaban en la memoria y que se abrieron, pero no por sí solos si se copiaron del portátil a la memoria o al revés. Eso se analiza en P8.
- **Capturas:** [p4-usb-autopsy-por.png](../capturas/pablo/p4-usb-autopsy-por.png), [p4-usbstor-registro-por.png](../capturas/pablo/p4-usbstor-registro-por.png), [p4-usb-0064-por.png](../capturas/pablo/p4-usb-0064-por.png), [p4-usb-0066-por.png](../capturas/pablo/p4-usb-0066-por.png), [p4-usb-0067-por.png](../capturas/pablo/p4-usb-0067-por.png), [p4-mounteddevices-por.png](../capturas/pablo/p4-mounteddevices-por.png), [p4-mountpoints2-por.png](../capturas/pablo/p4-mountpoints2-por.png), [p4-lnk-usb-por.png](../capturas/pablo/p4-lnk-usb-por.png), [p4-lnk-7z-por.png](../capturas/pablo/p4-lnk-7z-por.png), [p4-lnk-7z-metadata-por.png](../capturas/pablo/p4-lnk-7z-metadata-por.png).
- **Errores o callejones sin salida:** `setupapi.dev.log` no contiene la instalación de la memoria. La fecha del GUID de volumen no coincide con la primera conexión (explicado arriba).

## P5 · Uso personal en horario de trabajo (fútbol, rock, películas)

- **Pregunta:** si usaba el equipo para fines personales en horario de trabajo (fútbol, rock, películas).
- **Supuesto de horario de trabajo:** de lunes a viernes, de 09:00 a 18:00 (CET), acordado por el grupo. El correo del cliente no indica el horario. Días analizados: 2023-02-20 (lunes), 2023-02-21 (martes) y 2023-02-22 (miércoles).
- **Artefacto:** historial y búsquedas de Opera (`/img_traidor.img/vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/History`), de Firefox (`/img_traidor.img/vol_vol3/Users/Richard/AppData/Roaming/Mozilla/Firefox/Profiles/mt13hmmn.default-release/places.sqlite`) y de Edge (`/img_traidor.img/vol_vol3/Users/Richard/AppData/Local/Microsoft/Edge/User Data/Default/History`); descargas web; programas instalados (`SOFTWARE`); programas ejecutados (BAM en `SYSTEM` y SRUM en `Windows/System32/sru/SRUDB.dat`); ficheros de vídeo y audio del disco.
- **Herramienta y versión:** Autopsy 4.23.1 (Data Artifacts → Web History, Web Search, Web Downloads, Installed Programs y Run Programs; File Views → File Types → Videos y Audio). Las tablas se exportaron a CSV (Save Table as CSV) para filtrarlas por dominio y fecha. Los CSV se guardan fuera del repositorio porque contienen información personal ajena al encargo.
- **Qué hice (con horas):**
  - 2026-12-11 00:10–00:15 Exporto a CSV Web History (496 filas), Web Search (80), Web Downloads (154), Installed Programs (33), Run Programs (2804; la exportación dio un error, pero el CSV contiene 1.976 filas, que se usan como orientación y no como prueba), Videos (17) y Audio (395).
  - 2026-12-11 00:16–00:30 Filtro el historial por dominios de fútbol (`mundodeportivo.com`, `sport.es`, `marca.com`), por YouTube y por webs de películas, y lo comparo con el horario supuesto. **Solo se documenta lo relacionado con fútbol, rock y películas.** El resto del historial no se describe.
- **Qué salió:**

  | Fecha y hora (CET) | Día | Qué | Artefacto | ¿En horario? |
  |---|---|---|---|---|
  | 2023-02-20 19:43:30 | Lunes | Búsqueda "mundo deportivo" en Google (Opera) | Web Search | No |
  | 2023-02-20 20:11–21:17 | Lunes | Noticias del FC Barcelona en mundodeportivo.com y vídeos de fútbol en YouTube (Opera) | Web History | No |
  | 2023-02-20 23:55 – 2023-02-21 02:37 | Lunes–martes | Búsqueda "heavy metal classics" en YouTube y lista de reproducción de heavy metal (Iron Maiden, Black Sabbath, Metallica, Judas Priest...) | Web Search / Web History | No (de madrugada) |
  | **2023-02-21 14:11–14:29** | **Martes** | Búsqueda "barsa" (14:13:47), artículos de marca.com y sport.es sobre el FC Barcelona (14:13–14:26) y búsqueda "spider cule" en YouTube (14:29:31) | Web Search / Web History | **Sí** |
  | **2023-02-21 14:29–18:51** | **Martes** | Lista de entrevistas y vídeos sobre el FC Barcelona en YouTube, encadenados durante toda la tarde | Web History | **Sí** (hasta las 18:00) |
  | 2023-02-22 00:19–00:28 | Miércoles | Búsqueda "elmundo deportivo" y noticias en mundodeportivo.com y sport.es | Web Search / Web History | No |
  | 2023-02-22 01:09–01:50 | Miércoles | Búsqueda "classic rock playlist..." en YouTube y vídeos de AC/DC y Aerosmith | Web Search / Web History | No |
  | **2023-02-22 15:11–18:00** | **Miércoles** | Búsquedas "rock songs" (15:11:19) y "rock playlist" (15:11:26) en YouTube y lista de reproducción de rock (Nirvana, AC/DC, Pink Floyd, Metallica, Oasis...) encadenada hasta las 18:00 | Web Search / Web History | **Sí** |
  | **2023-02-22 15:29:30** | **Miércoles** | Búsqueda en Google "trabajo basura español download" (Firefox). *Trabajo basura* es el título en España de la película *Office Space* (1999) | Web Search | **Sí** |
  | **2023-02-22 15:29:37–15:41:12** | **Miércoles** | Visita a la ficha de la película en rebeldemule.org (15:29:37) y en cine24h.net, web de películas y series online (15:29:41), y redirecciones al reproductor de vídeo de esa web (`hqq.to`, 15:39–15:41) (Firefox) | Web History | **Sí** |
  | **2023-02-22 15:34:08–15:34:19** | **Miércoles** | Búsqueda "vlc" en Bing y descarga de `vlc-3.0.18-win64.exe` (reproductor multimedia) en `C:\Users\Richard\Downloads` (Edge) | Web Search / Web Downloads | **Sí** |
  | **2023-02-22 17:24:56 / 17:25:03** | **Miércoles** | Ejecución del instalador de VLC y de `C:\Program Files\VideoLAN\VLC\vlc.exe` | Run Programs (BAM) | **Sí** |
  | **2023-02-22 17:26–17:31** | **Miércoles** | Noticias de fútbol en sport.es (Opera) | Web History | **Sí** |

  - Ficheros de vídeo y audio: los 17 vídeos y 395 audios del disco son recursos de Windows, de aplicaciones o del sistema Ubuntu (WSL). No hay películas ni música descargadas en la carpeta de Richard.
  - **Diferencia de horas detectada:** Installed Programs muestra VLC instalado el 2023-02-22 a las 16:24:56 CET, pero BAM registra la ejecución del instalador a las 17:24:56 CET. Ocurre lo mismo con 7-Zip (16:05:28 frente a la descarga a las 18:05:19 y la ejecución del instalador a las 18:05:39), con Firefox y con Thunderbird. La diferencia es siempre de una hora exacta: Autopsy muestra la hora de esa clave del registro sin aplicar la zona horaria. **Doy más peso a BAM y a las descargas web**, que coinciden entre sí. A las horas de Installed Programs hay que sumarles una hora.
- **Segunda fuente:**
  - Fútbol y rock: la misma actividad aparece en dos artefactos independientes del navegador, las búsquedas (Web Search) y las visitas (Web History), con horas coherentes (por ejemplo, búsqueda "rock playlist" a las 15:11:26 y primer vídeo de la lista a las 15:11:30).
  - Películas: la búsqueda (15:29:30), las visitas a la web de la película (15:29:37–15:41:12), la descarga de VLC (15:34:19) y su ejecución (BAM, 17:25:03).
- **Conclusión:** sí. Durante el horario supuesto (L–V, 9:00–18:00), Richard usó el portátil para fines personales relacionados con lo que se pregunta:
  - **Fútbol:** el martes 21/02, de 14:11 a 18:00, leyó noticias del FC Barcelona y vio vídeos de fútbol en YouTube; el miércoles 22/02, de 17:26 a 17:31, leyó noticias en sport.es.
  - **Rock:** el miércoles 22/02, de 15:11 a 18:00, buscó y reprodujo una lista de canciones de rock en YouTube.
  - **Películas:** el miércoles 22/02, a las 15:29, buscó cómo descargar la película *Trabajo basura* y visitó dos webs de películas online (cine24h.net a las 15:29:41 y una página titulada "[CUEVANA.HD] Ver Trabajo basura" a las 15:29:44); después descargó e instaló el reproductor VLC (15:34 y 17:25).
  - Además, hubo actividad del mismo tipo fuera del horario supuesto (tardes y madrugadas del 20 al 22/02).
  - **Límites:** el historial prueba que se visitaron esas páginas y se reprodujeron vídeos de YouTube, pero no cuánto tiempo estuvo Richard viéndolos. No se ha encontrado ninguna película descargada en el disco ni prueba de que llegara a ver la película completa. El horario de trabajo es un supuesto: si el real es distinto, la clasificación "en horario" cambia.
- **Capturas:** [p5-web-futbol-por.png](../capturas/pablo/p5-web-futbol-por.png) (Web History, 21/02 14:13–14:29, fila de marca.com seleccionada), [p5-web-musica-por.png](../capturas/pablo/p5-web-musica-por.png) (Web History, 22/02 15:11–15:29: búsquedas de rock, Nirvana, AC/DC y Bon Jovi en Opera, y las visitas de Firefox a webs de la película), [p5-pelicula-busqueda-por.png](../capturas/pablo/p5-pelicula-busqueda-por.png) (Web Search, "trabajo basura español download", con el fichero `places.sqlite` de origen), [p5-pelicula-web-por.png](../capturas/pablo/p5-pelicula-web-por.png) (Web History, 22/02 15:29:30–15:29:41, fila de rebeldemule.org seleccionada), [p5-vlc-por.png](../capturas/pablo/p5-vlc-por.png) (Web Downloads, `vlc-3.0.18-win64.exe`, 15:34:19, con el `History` de Edge como origen).
- 2026-12-11 00:45 Compruebo en Source File Metadata las rutas de las bases de datos del navegador (Opera, Firefox y Edge). `places.sqlite` de Firefox: entrada MFT con `$FILE_NAME` creado el 2023-02-20 19:51:56.
- **Errores o callejones sin salida:** la exportación de Run Programs dio un error por el tamaño de la tabla. No hay ficheros de vídeo ni audio personales.

> Solo se documenta lo relacionado con fútbol, rock, películas y el horario. Cualquier otro contenido personal no se describe ni se captura.

## P6 · Viaje previsto tras dejar la empresa

- **Pregunta:** si tenía previsto ir a algún sitio y cómo pensaba llegar.
- **Artefacto:** historial de Opera (`/img_traidor.img/vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/History`).
- **Herramienta y versión:** Autopsy 4.23.1 (Data Artifacts → Web History), con el CSV exportado en P5 para filtrar.
- **Qué hice (con horas):**
  - 2026-12-11 ~00:50 Filtro el historial por webs de viajes (aerolíneas, agencias, hoteles, trenes y autobuses). Resultados, todos en Opera, el 2023-02-22 (miércoles) entre las 01:32 y las 01:36 CET, **fuera del horario supuesto y la misma madrugada en que abrió el proyecto Social Query desde la memoria USB (01:05–01:06, ver P4)**:

    | Hora (CET) | Web | Qué indica |
    |---|---|---|
    | 01:32:01 | vueling.com (llegando desde un anuncio) | Página principal de Vueling |
    | 01:32:03 | edreams.es | Página principal de eDreams |
    | 01:32:36 | tickets.vueling.com | **Búsqueda de vuelos de ida y vuelta (`RoundTrip`) de Vigo (`departureStationCode1 = VGO`) a Gran Canaria (`arrivalStationCode1 = LPA`), con ida el 1 de marzo de 2023** (`DropDownListMarketDay1 = 1`, `DropDownListMarketMonth1 = 2023-3`), según los parámetros de la URL |
    | 01:32:38 | hotel.vueling.com (Booking.com) | Hoteles en Las Palmas de Gran Canaria con entrada el 2023-03-01 (`checkin=2023-03-01`, `iata=LPA`) |
    | 01:32:42 | tickets.vueling.com/ScheduleSelectNew.aspx | Selección de horario del vuelo |
    | 01:33:43 | edreams.es | Búsqueda de vuelos de Vigo (`from=VGO`) a Gran Canaria (`to=LPA`), ida el 2023-03-11 y vuelta el 2023-03-18, 1 adulto |
    | 01:36:23 | tickets.vueling.com/PassengersInformation.aspx | **Paso de datos de los pasajeros: Richard pasó de la búsqueda a la reserva** |
    | 01:36:33 | hotel.vueling.com | Vuelve a la búsqueda de hoteles en Las Palmas de Gran Canaria |

  - URL completa de la búsqueda de las 01:32:36 (copiada desde Autopsy): `https://tickets.vueling.com/?__EVENTTARGET=AvailabilitySearchInputSearchView$LinkButtonNewSearch&...&RadioButtonMarketStructure=RoundTrip&departureStationCode1=VGO&arrivalStationCode1=LPA&...DropDownListMarketDay1=1&...DropDownListMarketMonth1=2023-3&Culture=es-ES&...DropDownListMarketDay2=1&...DropDownListMarketMonth2=2023-3&...DropDownListPassengerType_ADT=1&...CHD=0&...INFANT=0`: ida y vuelta, Vigo → Gran Canaria, 1 adulto, fechas preseleccionadas el 1 de marzo de 2023.
  - 2026-12-11 ~00:55 Busco una confirmación de la reserva:
    - Data Artifacts → E-Mail Messages (exportados a CSV las carpetas `Default` y `[Gmail]/Todos` del buzón): **no hay ningún correo de Vueling, eDreams ni Booking**.
    - Web Form Autofill (3 entradas): ninguna tiene que ver con el viaje.
    - Keyword Search `vueling` (273 resultados) y `LPA` (324): casi todos están en los datos de Opera (`AppData/Roaming/Opera Software/Opera Stable` y `AppData/Local/Opera Software/Opera Stable`: historial, caché y sesiones). El resto son coincidencias sin relación (listas de socios de Opera y Edge, espacio libre de otros ficheros, ficheros de Ubuntu). **No aparece ninguna tarjeta de embarque, billete en PDF ni localizador.**
    - Entre los resultados, el fichero de sesión de Opera `/img_traidor.img/vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/Sessions/Tabs_13321547579302362` (Modified 2023-02-22 14:52:59 CET) contiene las URL de `tickets.vueling.com/ScheduleSelectNew.aspx` y de la búsqueda de eDreams `from=VGO;to=LPA;dep=2023-03-11;ret=2023-03-18`: las pestañas del viaje seguían guardadas en la sesión del navegador. La caché de Opera (`AppData/Local/Opera Software/Opera Stable/Cache/Cache_Data/`) contiene fragmentos de las páginas de Vueling con la ruta "Vigo (VGO) – Gran Canaria (LPA)".
  - No se recoge ningún dato personal de los formularios.
- **Qué salió:** el 2023-02-22, entre las 01:32 y las 01:36 CET, Richard buscó vuelos de ida y vuelta de Vigo a Gran Canaria en Vueling (ida el 1 de marzo de 2023), comparó la misma ruta en eDreams (del 11 al 18 de marzo) y buscó hotel en Las Palmas de Gran Canaria. Llegó al paso de datos de los pasajeros de Vueling. No se ha encontrado ninguna confirmación de compra.
- **Segunda fuente:** el fichero de sesión de Opera `Sessions/Tabs_13321547579302362`, independiente de la base de datos del historial, conserva las pestañas de Vueling y de eDreams con la misma ruta (VGO–LPA). La caché de Opera también contiene las páginas de esa ruta.
- **Conclusión:** Richard tenía previsto viajar a **Gran Canaria (Las Palmas)** **en avión, desde Vigo**, con **Vueling** como opción principal, a principios o mediados de **marzo de 2023** (ida el 1 de marzo en Vueling; del 11 al 18 de marzo en eDreams). Lo preparó la madrugada del 22/02/2023 (01:32–01:36 CET), media hora después de abrir el proyecto Social Query desde la memoria USB y de recibir la oferta económica por correo (ver P8). **Límites:** el historial muestra que llegó a la página de datos de los pasajeros, pero no hay billete, correo de confirmación ni localizador. No se puede afirmar que llegara a comprar el vuelo ni la fecha definitiva.
- **Capturas:** [p6-busqueda-viaje-por.png](../capturas/pablo/p6-busqueda-viaje-por.png) (Web History, 22/02 01:32–01:36, fila de tickets.vueling.com de las 01:32:36 seleccionada), [p6-sesion-opera-por.png](../capturas/pablo/p6-sesion-opera-por.png) (pestaña Text → Extracted Text del fichero de sesión, página 6 de 8, con las URL de `tickets.vueling.com/ScheduleSelectNew.aspx`), [p6-sesion-opera-metadata-por.png](../capturas/pablo/p6-sesion-opera-metadata-por.png).
- Ficha del fichero de sesión: `/img_traidor.img/vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/Sessions/Tabs_13321547579302362`; 788.692 bytes; M 2023-02-22 14:52:59 CET, A 14:55:46 CET, C 14:52:59 CET, B 14:52:59 CET; MD5 `72810162e9c694b43a28e8569c590109`; SHA-256 `ab87ad77c034adf0c9a29e5e9d50c4a08fa698fc34be0bb9059c3b5fd04ef803`. Opera lo escribió a las 14:52:59, 49 segundos antes del arranque de las 14:53:48 que registra `setupapi.dev.log` (ver P4). Lo más probable es que lo guardara al cerrarse el navegador o el sistema justo antes de ese reinicio, con las pestañas del viaje todavía abiertas.
- **Errores o callejones sin salida:** no hay correo de confirmación ni billete descargado.

## P7 · Navegador no Microsoft con inicio automático

- **Pregunta:** si tenía configurado algún navegador, aparte de los de Microsoft, que se abriera solo al iniciar sesión.
- **Artefacto:** NTUSER.DAT de Richard (`/img_traidor.img/vol_vol3/Users/Richard/NTUSER.DAT`): claves `Software\Microsoft\Windows\CurrentVersion\Run` y `...\Explorer\StartupApproved\Run`; carpeta de inicio del usuario; SRUM (`Windows/System32/sru/SRUDB.dat`) y BAM (`SYSTEM`) para las ejecuciones.
- **Herramienta y versión:** Autopsy 4.23.1 (pestaña Application para el registro; Data Artifacts → Run Programs).
- **Qué hice (con horas):**
  - Navegadores no Microsoft en el equipo: **Opera** (instalado solo para el usuario en `C:\Users\Richard\AppData\Local\Programs\Opera`, por eso no aparece en Installed Programs, que lee SOFTWARE; descargado el 2023-02-20 a las 19:40:20 CET e instalador ejecutado a las 19:42:29 CET según BAM, ver P5) y **Firefox 110.0** (Installed Programs). Edge es de Microsoft y no se tiene en cuenta.
  - 2026-12-11 ~01:15 `NTUSER.DAT` → `Software\Microsoft\Windows\CurrentVersion\Run` (3 valores; última modificación de la clave: 2023-02-20 19:40:49 UTC = 20:40:49 CET):

    | Valor | Tipo | Dato |
    |---|---|---|
    | **`Opera Stable`** | REG_SZ | **`C:\Users\Richard\AppData\Local\Programs\Opera...`** (Autopsy muestra el dato cortado, también en la fila seleccionada) |
    | `OneDrive` | REG_SZ | `"C:\Users\Richard\AppData\Local\Microsoft\One..."` (de Microsoft, se descarta) |
    | `MicrosoftEdgeAutoLaunch_E6E0F87A7AA9D36D919DF1D4B38CE2F...` | REG_SZ | `"C:\Program Files (x86)\Microsoft\Edge\Applic..."` (de Microsoft, se descarta) |

    No hay ningún valor para Firefox.
  - 2026-12-11 ~01:17 `NTUSER.DAT` → `...\Explorer\StartupApproved\Run`: **la clave no tiene ningún valor** (última modificación: 2023-02-22 19:53:59 UTC = 20:53:59 CET). En esta clave Windows solo guarda las entradas de inicio que el usuario ha activado o desactivado a mano (por ejemplo, desde el Administrador de tareas). Si no hay valor para `Opera Stable`, es que nunca se desactivó: **la entrada estaba activa**.
  - 2026-12-11 ~01:18 Carpeta `Users/Richard/AppData/Roaming/Microsoft/Windows/Start Menu/Programs/Startup`: no hay ningún `.lnk`.
  - Run Programs (CSV exportado en P5, parcial por el error de exportación): SRUM registra `C:\Users\Richard\AppData\Local\Programs\Opera\launcher.exe` y `opera.exe` en las franjas que empiezan justo después de cada arranque: 2023-02-22 00:45 (arranque a las 00:45:47) y 2023-02-22 14:54 (arranque a las 14:53:48 e inicio de sesión a las 14:55:18). Además, en la franja de las 14:54 **no hay ninguna visita web hasta las 14:59** (búsqueda en Google desde Opera), lo que cuadra con que Opera se abriera solo al iniciar sesión. Por la granularidad horaria de SRUM, es un indicio y no una prueba al minuto.
  - 2026-12-11 ~01:30 Data Artifacts → Run Programs, ordenado por Program Name: Prefetch de **`LAUNCHER.EXE`** (`/img_traidor.img/vol_vol3/Windows/Prefetch/LAUNCHER.EXE-03CB09B4.pf`), ruta del ejecutable `/USERS/RICHARD/APPDATA/LOCAL/PROGRAMS/OPERA`, **20 ejecuciones**. Las 8 últimas (CET): 2023-02-22 00:56:38, 01:06:58, 01:36:13, 01:43:19, 01:53:38, 02:11:24, 14:52:53 y 15:06:04. El lanzador de Opera se ejecutó en todas las sesiones del día 22.
  - Diferencia de horas: la ejecución de las 14:52:53 (Prefetch) y la escritura del fichero de sesión de Opera (14:52:59, ver P6) son anteriores al arranque que registra `setupapi.dev.log` (14:53:48) y al inicio de sesión del SAM (14:55:18). El equipo es una máquina virtual de VirtualBox, cuyas Guest Additions pueden ajustar el reloj del sistema después del arranque, y eso puede producir saltos de pocos minutos entre artefactos. No se puede determinar con seguridad el orden de esos eventos al minuto. **Para la configuración del inicio automático, el peso está en la clave Run**. Prefetch y SRUM solo confirman que Opera se ejecutaba de forma habitual, y no permiten distinguir si cada ejecución fue automática o manual.
- **Qué salió:** en el NTUSER.DAT de Richard, la clave `Run` contiene el valor `Opera Stable`, que ejecuta Opera desde `C:\Users\Richard\AppData\Local\Programs\Opera` cada vez que Richard inicia sesión. La entrada no está desactivada en `StartupApproved\Run`. No hay entradas de inicio automático para Firefox ni accesos directos en la carpeta Startup.
- **Segunda fuente:** Prefetch de `LAUNCHER.EXE` (20 ejecuciones, en todas las sesiones del 22/02) y SRUM (`launcher.exe` y `opera.exe` en las franjas posteriores a cada arranque). Confirman que Opera se ejecutaba con regularidad desde esa ruta.
- **Conclusión:** sí. Richard tenía configurado **Opera** (navegador no Microsoft) para que **se abriera automáticamente al iniciar sesión**, mediante el valor `Opera Stable` de `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, que apunta a su instalación en `C:\Users\Richard\AppData\Local\Programs\Opera`. La entrada estaba activa (no consta desactivada en `StartupApproved`). **Límites:** Autopsy muestra el dato del valor cortado, así que no se ve el nombre exacto del ejecutable ni sus parámetros. La clave `Run` se modificó por última vez el 2023-02-20 a las 20:40:49 CET, pero esa fecha es de la clave entera (tiene tres valores), así que no fecha por sí sola la entrada de Opera.
- **Capturas:** [p7-run-registro-por.png](../capturas/pablo/p7-run-registro-por.png), [p7-startupapproved-por.png](../capturas/pablo/p7-startupapproved-por.png), [p7-prefetch-opera-por.png](../capturas/pablo/p7-prefetch-opera-por.png).
- **Errores o callejones sin salida:** no se pudo ver el dato completo de `Opera Stable`. Opera no aparece en Installed Programs porque se instaló solo para el usuario.

## P8 · Envío de información de la empresa por correo

- **Pregunta:** si envió información de la empresa por correo a la competencia o a terceros.
- **Artefacto:** buzón IMAP de Thunderbird del perfil de Richard (cuenta `proba1.seguridade@gmail.com`), leído por Autopsy en Data Artifacts → E-Mail Messages (carpetas `[Gmail]/Enviados`, `[Gmail]/Todos` y `Default`); accesos directos y jump lists de `Users/Richard/AppData/Roaming/Microsoft/Windows/Recent/` (ver P4).
- **Herramienta y versión:** Autopsy 4.23.1 (E-Mail Messages, File Search by Attributes, Keyword Search); Python 3 (módulos `base64` y `hashlib`) para decodificar los adjuntos MIME y calcular sus hashes.
- **Qué hice (con horas):**
  - 2026-12-10 20:07 Búsqueda por nombre de los tres proyectos (ver sección 0.1). Resultados para `Social`, filtrando los ficheros del sistema y de los navegadores (`socialapis.dll`, listas `social-track*` de Firefox y `Trust Protection Lists/.../Social` de Edge, que no tienen relación con el proyecto):

    | Fichero | Ruta | Created (B) | Modified (M) | Tamaño | MD5 |
    |---|---|---|---|---|---|
    | `social-query-model.lnk` | `/vol_vol3/Users/Richard/AppData/Roaming/Microsoft/Windows/Recent/` | 2023-02-22 01:05:50 CET | 2023-02-22 01:05:50 CET | 732 | `ace28374b3628c0103fcb7e6615ad174` |
    | `social-query-2.0.lnk` | ídem | 2023-02-22 01:06:10 CET | 2023-02-22 01:06:10 CET | 655 | `5a547b661e8e0b93f1d127a5477a5e23` |
    | `social-query-controller.lnk` | ídem | 2023-02-22 01:06:30 CET | 2023-02-22 01:06:30 CET | 793 | `c8c91cc245add9da83c7323f5284eb02` |
    | `social-query-view.lnk` | ídem | 2023-02-22 01:06:37 CET | 2023-02-22 18:06:40 CET | 465 | `75000d75527c33d37ccf0c8a878d2a1f` |
    | `social-query.lnk` | ídem | 2023-02-22 18:05:58 CET | 2023-02-22 18:06:55 CET | 247 | `9b3257420fda43a595ec620941bed37b` |

    Además, en las jump lists (`Recent/AutomaticDestinations/`) aparecen entradas con estos mismos nombres y, sobre todo, **`social-query.7z`** en dos jump lists distintas (`556353beba95157c.automaticDestinations-ms` y `5f7b5f1e01b83767.automaticDestinations-ms`). Es decir, existió un comprimido 7z con el nombre del proyecto Social Query.
  - _Interpretación provisional, a confirmar:_ los `.lnk` de `Recent` se crean al abrir un fichero o carpeta, y su fecha B indica la primera apertura y la M la última. Richard abrió elementos del proyecto Social Query (model, controller, view: estructura de código) entre la 01:05 y la 01:06 y de nuevo a las 18:05–18:06 del 2023-02-22 (CET). Falta mirar a qué ruta apunta cada `.lnk` (unidad local o USB) y dónde está `social-query.7z`. (Resuelto en P4: apuntan a la memoria USB, E:.)
  - 2026-12-11 00:50 Exporto a CSV las carpetas de correo `[Gmail]/Todos` y `Default` (E-Mail Messages). La cuenta es **`proba1.seguridade@gmail.com`**, una cuenta **personal de Gmail**, configurada en Thunderbird el 2023-02-20 (alerta de Google "Se ha concedido el acceso a tu cuenta de Google a Mozilla Thunderbird Email", 20:45:50 CET). Los mensajes van firmados como "Richard Eduardo Warner". Correos relacionados con el encargo, entre `proba1.seguridade@gmail.com` (Richard) y **`proba2.seguridade@gmail.com` ("Tom")** (horas CET):

    | Fecha y hora | De → Para | Asunto | Contenido relevante | Adjuntos |
    |---|---|---|---|---|
    | 2023-02-20 20:53:11 | Richard → Tom | Sobre lo que hablamos el otro día | Richard indica su salario actual y pide que se lo suban para irse con ellos | No |
    | 2023-02-20 21:05:16 | Tom → Richard | Re: Sobre lo que hablamos el otro día | Aceptan la subida salarial; "lo de la operación" depende de lo que Richard pueda ofrecer | No |
    | 2023-02-20 21:16:49 | Richard → Tom | Re: Sobre lo que hablamos el otro día | Richard dice que mirará lo que puede hacer | No |
    | 2023-02-22 00:58:55 | Richard → Tom | Cambios | Propone enviar "una muestra" a cambio de dinero y un contrato; quiere irse de la empresa cuanto antes | No |
    | 2023-02-22 01:01:19 | Tom → Richard | Re: Cambios | Tom le pide que envíe la muestra | No |
    | **2023-02-22 01:06:44** | **Richard → Tom** | **Re: Cambios** | **"Ahí tienes."** | **Sí: 4 ficheros `pom.xml`** |
    | 2023-02-22 01:22:41 | Tom → Richard | Re: Cambios | Ofrece **hasta 100K** si está completo, pero sin transferencia bancaria | No |
    | **2023-02-22 15:06:09** | **Richard → Tom** | **material** | **Enlace de Google Drive al "material", protegido con contraseña** | No |
    | 2023-02-22 15:08:59 | Tom → Richard | Re: material | Confirma la descarga y pide la contraseña | No |
    | **2023-02-22 15:10:23** | **Richard → Tom** | **Re: material** | **Envía la contraseña en texto claro** (no se reproduce aquí) | No |

  - 2026-12-11 01:35 Selecciono en Autopsy el correo "Re: Cambios" (2023-02-22 01:06:44) en `[Gmail]/Enviados`. Captura: [p8-correo-muestra-por.png](../capturas/pablo/p8-correo-muestra-por.png). La pestaña Attachments aparece como "Attachments (0)": Autopsy no separó los adjuntos, aunque el CSV indica "Has Attachments: Yes".
  - 2026-12-11 01:40 Copio el cuerpo MIME completo del mensaje desde la pestaña Text. Contiene, además del texto, **4 partes `Content-Disposition: attachment; filename="pom.xml"`** codificadas en base64. Las decodifico con Python y calculo sus hashes:

    | Adjunto | Proyecto (`artifactId`) | Tamaño | MD5 | SHA-256 |
    |---|---|---|---|---|
    | 1 · `pom.xml` | `social-query-model` (módulo modelo) | 2.576 bytes | `c630071c36725d7789b45dfc2d0768a7` | `85bc081a9c69ab235ec4072fbae72c7a348a0a8f7139a08eab03b073f9b12712` |
    | 2 · `pom.xml` | `social-query` 2.0 (proyecto padre, "A social search application with query exchange") | 18.538 bytes | `282df97f407be26a39b574c1a908c2a4` | `1b1c0b74e2b9ef7375ad7d05e70d245f02b5a1250c004bb54378dbfb00e33541` |
    | 3 · `pom.xml` | `social-query-controller` (módulo controlador) | 1.320 bytes | `7e3299f5325c3cbb1b5b3776716e5116` | `63844b87560be27d7259ef0c484650e0788db22218a14b74800baa1703c4799e` |
    | 4 · `pom.xml` | `social-query-view` (módulo vista) | 905 bytes | `d174c59f6048dc03480fa600d22f85c4` | `1c38d23eabf463cad9cc88b16bd3cf0a7b053d9503d2b99a6014f181639b10e7` |

    Son los cuatro ficheros de configuración Maven del proyecto **Social Query 2.0**: el proyecto padre y sus tres módulos (model, controller y view), los mismos que Richard abrió desde la memoria USB entre las 01:05:50 y las 01:06:37 (ver P4: `pom.xml.lnk` apuntando a `E:\social-query-2.0\social-query-2.0\...`). El correo se envió **siete segundos después** del último acceso (01:06:37 → 01:06:44).
  - 2026-12-11 01:45 Captura de las cabeceras MIME del primer adjunto en la pestaña Text del correo: [p8-correo-adjunto-mime-por.png](../capturas/pablo/p8-correo-adjunto-mime-por.png).
  - 2026-12-11 01:46 Tools → File Search by Attributes → Name `pom.xml` (resultado exportado a CSV). **Autopsy sí extrajo los adjuntos como ficheros derivados** del buzón `/img_traidor.img/vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/[Gmail].sbd/Todos`. Aparecen cuatro `pom.xml` con **exactamente los mismos tamaños, MD5 y SHA-256** que los que decodifiqué a mano (2.576, 18.538, 1.320 y 905 bytes; MD5 `c630071c...`, `282df97f...`, `7e3299f5...` y `d174c59f...`). Las dos vías, independientes, dan el mismo resultado.
    - En el disco del portátil **no hay ningún `pom.xml` de Social Query**. Los demás `pom.xml` son de Eclipse y de proyectos de código abierto de la carpeta `Users/Richard/Proyectos` (jgloss, mallet, reverb, selenium), sin relación con el encargo. Los originales estaban en la memoria USB (`E:\social-query-2.0\...`, ver P4), que no forma parte de la evidencia, así que no se puede comparar el hash del adjunto con el del original. La relación entre ambos se apoya en los `.lnk` (mismos nombres y rutas, abiertos siete segundos antes del envío).
  - 2026-12-11 01:50 Filtro el historial web por Google Drive (Opera):
    - 2023-02-22 01:24:24–01:25:00: Richard inicia sesión en Google Drive con la cuenta `proba1.seguridade@gmail.com` (Web Form Autofill: campo `identifier`, 01:24:47), **dos minutos después de recibir la oferta de "hasta 100K"** (01:22:41).
    - **2023-02-22 15:01:28–15:01:49: abre el diálogo de compartir de Google Drive (`drive.google.com/sharing/boq/driveshare?id=1Uw8umw_mZJdLbXfjBQzeRkeEQqzz-3s0`)**. **Es el mismo identificador de fichero** que aparece en el enlace que envía a Tom a las 15:06:09 (`https://drive.google.com/file/d/1Uw8umw_mZJdLbXfjBQzeRkeEQqzz-3s0/view?usp=share_link`).
    - 2023-02-22 17:26:36: cierra la sesión de Google.
    - No consta en la imagen qué fichero se subió a Drive ni su contenido, porque está en la nube. Tom confirma la descarga a las 15:08:59 ("Hecho") y le pide la contraseña.
  - 2026-12-11 ~01:58 En `[Gmail]/Todos`, el mismo correo "Re: Cambios" (01:06:44) sí muestra la pestaña **"Attachments (4)"** (en `Enviados` aparecía como "Attachments (0)"). Captura: [p8-correo-muestra-adjuntos-por.png](../capturas/pablo/p8-correo-muestra-adjuntos-por.png).
  - 2026-12-11 ~02:00 Correo **"material"** (`[Gmail]/Enviados`, 2023-02-22 15:06:09 CET, de `proba1.seguridade@gmail.com` a `proba2.seguridade@gmail.com`). Texto: le envía el enlace de Google Drive al "material", que está protegido por contraseña, y le dice que le dará la contraseña en cuanto le haya "ingresado el dinero". Incluye una **dirección de bitcoin** (`bitcoin:bc1qar0srrr7xfkvy5l643lydnw9re59gtzzwf5mdq`) para el pago. Captura: [p8-correo-drive-por.png](../capturas/pablo/p8-correo-drive-por.png).
    - Esto da sentido a las búsquedas de Richard en Google "bitcoin wallet" (01:30:01) y "bitcoin wallet btc direct" (01:30:12 y 14:59:03) y a sus visitas a btcdirect.eu (14:59). Las primeras son ocho minutos después de que Tom le dijera que no le podían pagar por transferencia (01:22:41). Solo se recogen en relación con el pago por la información de la empresa.
  - 2026-12-11 02:07 Correo de Tom **"Re: Cambios"** (`Default/INBOX`, 2023-02-22 01:22:41 CET, de `proba2.seguridade@gmail.com` a `proba1.seguridade@gmail.com`), pestaña HTML. Tom le dice que, si está completo, pueden pagarle **hasta 100K**; que no puede ser por transferencia, porque "cantaría demasiado", y que **"tendrá que ser con bitcoin"**; y que harán el pago **"en cuanto nos pases el enlace con todo el código"**. Captura: [p8-correo-oferta-por.png](../capturas/pablo/p8-correo-oferta-por.png).
  - 2026-12-11 02:10–02:15 Tools → File Search by Attributes → `pom.xml`. Selecciono uno a uno los cuatro ficheros **derivados** (Type: Derived, sin fechas MACB porque no existen como ficheros en el disco) de `/img_traidor.img/vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/[Gmail].sbd/Todos/pom.xml` y capturo su File Metadata: [p8-adjunto1-hash-por.png](../capturas/pablo/p8-adjunto1-hash-por.png) (18.538 bytes, MD5 `282df97f407be26a39b574c1a908c2a4`, proyecto padre social-query), [p8-adjunto2-hash-por.png](../capturas/pablo/p8-adjunto2-hash-por.png) (2.576 bytes, MD5 `c630071c36725d7789b45dfc2d0768a7`, social-query-model), [p8-adjunto3-hash-por.png](../capturas/pablo/p8-adjunto3-hash-por.png) (1.320 bytes, MD5 `7e3299f5325c3cbb1b5b3776716e5116`, social-query-controller) y [p8-adjunto4-hash-por.png](../capturas/pablo/p8-adjunto4-hash-por.png) (905 bytes, MD5 `d174c59f6048dc03480fa600d22f85c4`, social-query-view). Los MD5 y SHA-256 coinciden con los de la decodificación manual.
  - 2026-12-11 ~02:00 Web History, fila del 2023-02-22 15:01:28 CET (Opera, título "Mi unidad - Google Drive", URL `https://drive.google.com/sharing/boq/driveshare?id=1Uw8umw_mZJdLbXfjBQzeRkeEQqzz-3s0&...command=init_share...`). Captura: [p8-drive-compartir-por.png](../capturas/pablo/p8-drive-compartir-por.png).
- **Qué salió:** desde su cuenta personal de Gmail (`proba1.seguridade@gmail.com`), configurada en Thunderbird en el portátil de la empresa, Richard negoció con un tercero, "Tom" (`proba2.seguridade@gmail.com`), una subida de sueldo y la venta del código del proyecto **Social Query**:
  1. **2023-02-22 01:06:44 CET**: le envió como "muestra" **cuatro ficheros `pom.xml`** del proyecto Social Query 2.0 (proyecto padre y módulos model, controller y view). Los había abierto desde la memoria USB entre las 01:05:50 y las 01:06:37.
  2. **01:22:41**: Tom le ofreció hasta 100K, a pagar en bitcoin, a cambio del "enlace con todo el código".
  3. **01:24–01:25**: Richard entró en Google Drive. **15:01:28**: abrió el diálogo de compartir del fichero `1Uw8umw_mZJdLbXfjBQzeRkeEQqzz-3s0`.
  4. **15:06:09**: envió a Tom el enlace a ese fichero ("el material"), protegido con contraseña, junto con una dirección de bitcoin para cobrar.
  5. **15:10:23**: tras la confirmación de Tom (15:08:59), le envió la contraseña.
- **Segunda fuente:**
  - Adjuntos: los cuatro `pom.xml` aparecen como ficheros derivados del buzón de Thunderbird, con los mismos MD5 y SHA-256 que la decodificación manual del mensaje MIME. Los `.lnk` y las jump lists prueban que esos mismos ficheros (`E:\social-query-2.0\...\pom.xml`) se abrieron desde la memoria USB siete segundos antes del envío (ver P4).
  - Enlace de Google Drive: el identificador del fichero del correo de las 15:06:09 coincide con el del diálogo de compartir que registra el historial de Opera a las 15:01:28.
- **Conclusión:** sí. Richard envió información de la empresa a un tercero, que por el contenido de los correos actuaba en nombre de otra empresa interesada en contratarle y en comprar el código (la competencia): el 22/02/2023 a las **01:06:44 CET**, cuatro ficheros de configuración del proyecto **Social Query** como muestra; y a las **15:06:09 CET**, el enlace de Google Drive con lo que Tom llama "todo el código", protegido con contraseña y a cambio de un pago en bitcoin. Lo hizo desde una cuenta de correo personal, incumpliendo la política de la empresa.
  - **Límites:** no se conoce el contenido del fichero compartido en Google Drive, porque está en la nube y no en la imagen. Que fuera el código completo se apoya en lo que dicen los correos. No se puede comparar el hash de los adjuntos con el de los originales, porque estaban en la memoria USB, que no forma parte de la evidencia. No hay rastros de los proyectos **Ligueitor** ni **Palomitas** en los envíos (la búsqueda de "Ligueitor" no da resultados; "palomitas" aparece en un par de ficheros que, en una revisión rápida de los resultados de Keyword Search, no parecen relacionados con el proyecto; no se han documentado con captura). No consta en la imagen que se llegara a efectuar el pago. La identidad real de "Tom" y de su empresa no se puede determinar con la evidencia disponible.
- **Capturas:** [p8-correo-muestra-por.png](../capturas/pablo/p8-correo-muestra-por.png), [p8-correo-muestra-adjuntos-por.png](../capturas/pablo/p8-correo-muestra-adjuntos-por.png), [p8-correo-adjunto-mime-por.png](../capturas/pablo/p8-correo-adjunto-mime-por.png), [p8-adjunto1-hash-por.png](../capturas/pablo/p8-adjunto1-hash-por.png) a [p8-adjunto4-hash-por.png](../capturas/pablo/p8-adjunto4-hash-por.png), [p8-correo-oferta-por.png](../capturas/pablo/p8-correo-oferta-por.png), [p8-drive-compartir-por.png](../capturas/pablo/p8-drive-compartir-por.png), [p8-correo-drive-por.png](../capturas/pablo/p8-correo-drive-por.png). Relacionadas de P4: [p4-lnk-usb-por.png](../capturas/pablo/p4-lnk-usb-por.png), [p4-lnk-7z-por.png](../capturas/pablo/p4-lnk-7z-por.png).
- **Errores o callejones sin salida:** la pestaña de adjuntos del correo en `Enviados` aparecía vacía ("Attachments (0)"); los adjuntos se localizaron en el mensaje MIME y como ficheros derivados de la carpeta `Todos`. La búsqueda de "Ligueitor" no dio resultados.

---

## Cierre de custodia

- 2026-12-11 ~02:19 (UTC+01:00) Cierro el caso en Autopsy (Case → Close Case) y salgo del programa, justo antes de recalcular los hashes.
- 2026-12-11 02:19:25 – 02:30:00 (UTC+01:00) Recalculo con `Get-FileHash` los hashes de mi copia de trabajo `D:\AFI imagen\traidor.img\traidor.img`:

  | Algoritmo | Al recibir (2026-12-10 18:41–18:47) | Al cerrar (2026-12-11 02:19–02:30) | Resultado |
  |---|---|---|---|
  | MD5 | `dfdfba2231e3fa409676b1b737474288` | `dfdfba2231e3fa409676b1b737474288` | Coincide |
  | SHA-1 | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | Coincide |
  | SHA-256 | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | Coincide |

  **Resultado:** la copia de trabajo no ha cambiado durante el análisis y sigue siendo idéntica a la maestra (hashes del custodio). Las diferencias con los hashes que anotó Alan (MD5 y SHA-256) son las erratas ya documentadas en la sección 0.
- Captura: [p0-cierre-custodia-por.png](../capturas/pablo/p0-cierre-custodia-por.png)
- 2026-12-11 11:04 (UTC+01:00) Paso al custodio, Luis Miguel Gomila Domínguez, los hashes finales de mi copia y la hora del cálculo, para el cierre del registro de custodia.
