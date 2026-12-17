# Notas de trabajo · Luis Miguel Gomila Domínguez

- **Proyecto:** P03 · El empleado infiel (InnovaTech Solutions, ref. ITS-P03)
- **Caso de Autopsy:** `AFI-LuisMiguelGomila-P03` (en `D:\P03\autopsy`)
- **Evidencia:** `traidor.img` (maestra) -> mi copia de trabajo `traidor-trabajo-LuisMiguelGomila.img`
- **Zona horaria de trabajo:** Europe/Madrid. En febrero de 2023 es CET (UTC+1). Es la zona del propio equipo analizado (ver 0.2) y la que he configurado en Autopsy. **Todas las horas de la imagen van en CET** salvo que se indique UTC.
- **Horas de mis pasos:** hora local de mi equipo de análisis (Europe/Madrid, CET). Días de trabajo: 02/12/2026 (recepción de la imagen), 04/12/2026 (comprobación de hashes, copia e ingesta), 06/12/2026 (fin de la ingesta), 11/12/2026 y 12/12/2026 (análisis de las ocho preguntas).
- **Horario laboral supuesto (decisión, 11/12 21:27):** de lunes a viernes, de 9:00 a 18:00 (hora de Madrid). Fechas del caso: lunes 20/02/2023, martes 21/02/2023 y miércoles 22/02/2023.

## Herramientas

| Herramienta | Versión | Para qué |
|---|---|---|
| PowerShell, `Get-FileHash` | 5.1.26100.10248 (Windows PowerShell) | Hashes de la maestra, de la copia y de los ficheros exportados |
| Autopsy | 4.23.1 (todos los módulos en 4.23.1) | Análisis completo, incluido el visor de registro (pestaña Application) |
| Registry Explorer (Eric Zimmerman) | 2026.10.2 | **Solo** para la SAM (P2): Autopsy 4.23.1 no muestra el último inicio de sesión, el número de inicios ni la fecha de creación de la cuenta |
| Excel | (cualquiera) | Revisar con más detalle la exportación de Registry Explorer (no se sube) |

## Reglas que he aplicado

- **La evidencia no se toca:** la maestra está en solo lectura y no se ha abierto en ninguna herramienta. Todo el análisis es sobre mi copia de trabajo.
- **Solo lo que se pregunta:** al revisar la imagen han aparecido datos personales de Richard ajenos al encargo. No se describen aquí ni se anotan, y donde salen en una captura están difuminados. Las cifras del sueldo y la contraseña del fichero compartido también están difuminadas.
- **Nada de la evidencia en el repositorio:** ni la imagen, ni la copia, ni el caso de Autopsy, ni los ficheros exportados (CSV, Excel, SAM, pom.xml). Sus hashes quedan anotados al final de estas notas para que conste qué se revisó.
- En mis capturas de Autopsy se ve el nombre del caso (`AFI-LuisMiguelGomila-P03`) en la barra de título o, en las que no la incluyen (ventanas de configuración, visor de registro recortado), el nombre de mi copia de trabajo `traidor-trabajo-LuisMiguelGomila.img`.
- **Direcciones de correo:** en algunas capturas difuminé las direcciones de correo pensando que eran un dato sensible, pero no lo son: son las cuentas implicadas en el caso, hay que conocerlas y además aparecen en estas notas y sin difuminar en alguna captura. Por eso el difuminado de las direcciones no es coherente entre capturas y no tiene mayor importancia.

---

## 0. Recepción (02/12/2026) y copia de trabajo (04/12/2026)

- **Custodio del grupo: yo, Luis Miguel Gomila Domínguez.** Por eso recibo la imagen, compruebo los hashes de la maestra frente a los de Alan, abro el registro de custodia y hago el cierre final de la maestra. Todo queda en el transcript `D:\P03\log-custodia-LuisMiguelGomila.txt`.
- **02/12/2026 (hora no anotada) · Recepción.** Recibo la imagen `traidor.img` de Alan (sistemas de InnovaTech) por el enlace de descarga del encargo. La guardo sin abrirla.
- **02/12/2026 · Entrega a Gonzalo.** Ese mismo día paso una copia de la imagen a Gonzalo García Vega, que calcula sus hashes a las 16:57-16:58. **Error de orden:** se la pasé antes de comparar yo los hashes con los de Alan (lo hice el 04/12). Sus hashes coinciden con los que calculo después para la maestra, así que la copia que recibió es correcta.
- Primera transferencia del registro: Alan (sistemas de InnovaTech) -> Luis Miguel Gomila Domínguez (custodio), con los hashes que anotó Alan y el resultado de mi comprobación (abajo).
- **16:10 · Error (callejón sin salida).** Primer intento de verificación: falló porque la ruta `D:\P03\maestra\traidor.img` no existía. La imagen seguía en `D:\traidor.img`. No se llegó a calcular ningún hash. Lo corrijo creando las carpetas y moviendo la imagen a `D:\P03\maestra\`.
- **16:12:48 a 16:35:45 · Verificación de la maestra** (53.687.091.200 bytes), **antes de abrirla en ninguna herramienta**:

| Hash | Calculado | Anotado por Alan | Resultado |
|---|---|---|---|
| MD5 | `dfdfba2231e3fa409676b1b737474288` | `dfdfba2231e3fa409676b1b737474208` | No coincide: solo el penúltimo carácter (8 frente a 0) |
| SHA-1 | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | **Coincide** |
| SHA-256 | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d96` | No coincide: solo el último carácter (b frente a 6) |

  Captura: `p1-hash-maestra-lmg.png` (SHA-1 en verde, MD5 y SHA-256 en rojo).

  ![p1-hash-maestra-lmg.png](../capturas/luismi/p1-hash-maestra-lmg.png)

- **Análisis y decisión (registrada con su hora en el transcript):** la imagen es íntegra y lo que falla son dos erratas en la anotación de Alan:
  1. El SHA-1 coincide exactamente. Si la imagen hubiera cambiado en un solo bit, el SHA-1 sería otro completamente distinto.
  2. Por el efecto avalancha, una imagen alterada no da un MD5 con 31 de 32 caracteres iguales ni un SHA-256 con 63 de 64.
  3. Los caracteres que fallan se confunden al escribir a mano (8/0 y b/6), y el correo dice que Alan "dejó apuntados" los hashes.

  A partir de aquí la referencia son los tres hashes **calculados**. Recomendación: que InnovaTech confirme con Alan los valores originales. Para poder seguir, el bloque de copia se desbloqueó con `$global:todoOK = $true` tras escribir la línea DECISION en el transcript.
- **Maestra en solo lectura:** `IsReadOnly = True`.
- **16:38:33 a 16:59:12 · Copia de trabajo** a `D:\P03\trabajo\traidor-trabajo-LuisMiguelGomila.img`.
- **16:59:12 a 17:22:58 · Hashes de la copia:** MD5 `dfdfba2231e3fa409676b1b737474288`, SHA-1 `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c`, SHA-256 `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` -> los tres coinciden con la maestra ("COPIA DE TRABAJO IDENTICA A LA MAESTRA"). Captura: `p0-hash-copia-lmg.png`.

  ![p0-hash-copia-lmg.png](../capturas/luismi/p0-hash-copia-lmg.png)

- **Entrega al resto del grupo (función de custodio):** la imagen verificada se pasó a los demás integrantes como copia idéntica a la maestra (MD5 `dfdfba2231e3fa409676b1b737474288`, SHA-1 `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c`, SHA-256 `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b`). La maestra no sale de `D:\P03\maestra\` y no se abre. Cada integrante hace a partir de ella su propia copia de trabajo, comprueba que sus hashes coinciden con estos tres (no con los de Alan) y me pasa su línea para el registro de custodia: quién la hizo, cuándo, a quién se asigna y su hash.
- **Línea para el registro de custodia:** copia de trabajo hecha por Luis Miguel Gomila Domínguez el 04/12/2026 de 16:38:33 a 16:59:12 (+01:00), asignada a Luis Miguel Gomila Domínguez, fichero `traidor-trabajo-LuisMiguelGomila.img`, hashes anteriores. Coincide con la maestra. Observación: los hashes de Alan tienen erratas en MD5 y SHA-256.

## 0.1 Preparación de Autopsy

- Versión: Autopsy 4.23.1 (Help -> About). Captura: `p0-autopsy-version-lmg.png`.

  ![p0-autopsy-version-lmg.png](../capturas/luismi/p0-autopsy-version-lmg.png)

- Caso creado: `AFI-LuisMiguelGomila-P03`, Single-User, en `D:\P03\autopsy`.
- **Tools -> Options -> View:** "Use another time zone: (GMT+1:00) Europe/Madrid", para que todas las horas salgan en la zona del equipo y no en la de mi ordenador. Captura: `p0-autopsy-opciones-zona-lmg.png`.

  ![p0-autopsy-opciones-zona-lmg.png](../capturas/luismi/p0-autopsy-opciones-zona-lmg.png)

- **Fuente añadida:** Disk Image -> mi copia de trabajo, zona horaria (GMT+1:00) Europe/Madrid y los tres hashes rellenos, para que el módulo Data Source Integrity los compruebe. Captura: `p0-autopsy-fuente-lmg.png`.

  ![p0-autopsy-fuente-lmg.png](../capturas/luismi/p0-autopsy-fuente-lmg.png)

- **Módulos de ingesta activados y por qué** (captura `p0-autopsy-modulos-lmg.png`):

  ![p0-autopsy-modulos-lmg.png](../capturas/luismi/p0-autopsy-modulos-lmg.png)


| Módulo | Para qué lo necesito |
|---|---|
| Recent Activity | Registro (equipo, SO, USB, cuentas), navegadores, documentos recientes, Shell Bags, BAM, SRUM, Prefetch (P2-P8) |
| Hash Lookup | Calcular MD5/SHA-256 de cada fichero para las fichas |
| File Type Identification | Tipo real de los ficheros (vídeos, comprimidos, correo) |
| Extension Mismatch Detector | Detectar ficheros con la extensión cambiada para ocultarlos |
| Embedded File Extractor | Abrir comprimidos y documentos con contenido embebido |
| Keyword Search | Buscar los proyectos (Ligueitor, Social Query, Palomitas) y datos del viaje |
| Email Parser | Leer los buzones mbox de Thunderbird (P8) |
| Interesting Files Identifier | Señalar ficheros llamativos |
| Data Source Integrity | Segunda comprobación del hash de la copia dentro de Autopsy (P1) |

- El resto de módulos se dejaron sin activar porque no responden a ninguna pregunta del encargo y alargan la ingesta (por ejemplo, reconocimiento de imágenes o análisis de dispositivos móviles).
- **Ingesta:** del 04/12/2026 18:02:14 al 06/12/2026 09:34:15, estado Completed (Data Sources Summary -> Ingest History). La hora de inicio cuadra con mi reloj, así que Autopsy muestra las horas en CET. Capturas: `p0-autopsy-ingesta-fin-lmg.png` y `p0-ingesta-hora-fin-lmg.png`.

  ![p0-autopsy-ingesta-fin-lmg.png](../capturas/luismi/p0-autopsy-ingesta-fin-lmg.png)

  ![p0-ingesta-hora-fin-lmg.png](../capturas/luismi/p0-ingesta-hora-fin-lmg.png)

- Data Sources Summary: tipo "OS Drive (Windows 10 Pro Education N)", 1.183.006 ficheros y 236.558 artefactos. La partición de Windows es `vol_vol3`.

## 0.2 Zona horaria del equipo

- Artefacto: hive SYSTEM, `/img_traidor-trabajo-LuisMiguelGomila.img/vol_vol3/Windows/System32/config/SYSTEM`. Herramienta: visor de registro de Autopsy 4.23.1 (pestaña Application).
- `SYSTEM\Select\Current = 0x1` -> el ControlSet activo es **ControlSet001**. Captura: `p0-registro-valor-select-lmg.png`.

  ![p0-registro-valor-select-lmg.png](../capturas/luismi/p0-registro-valor-select-lmg.png)

- `SYSTEM\ControlSet001\Control\TimeZoneInformation` (clave modificada 2023-02-20 18:27:25 UTC): TimeZoneKeyName = **Romance Standard Time**, Bias = -60, ActiveTimeBias = -60, DaylightBias = -60, DynamicDaylightTimeDisabled = 0. Paso a horario de verano el último domingo de marzo a las 02:00 y a invierno el último domingo de octubre a las 03:00. Captura: `p0-registro-zona-horaria-lmg.png`.

  ![p0-registro-zona-horaria-lmg.png](../capturas/luismi/p0-registro-zona-horaria-lmg.png)

- Conclusión: el equipo está en **Europe/Madrid, CET (UTC+1)**, con CEST (UTC+2) en verano. Todos los hechos del caso son de febrero de 2023, así que van en CET. Lo propuse al grupo (trabajar en Europe/Madrid indicando siempre CET/CEST) y todos los integrantes cambiaron a esa zona.
- **Aviso importante (descubierto el 11/12 a las 21:21, ver P4):** Autopsy 4.23.1 muestra las horas de **Shell Bags en UTC aunque las etiqueta como CET**. A esas horas hay que sumarles 1 h. El resto de artefactos sí salen bien en CET.

---

## P1 · ¿La imagen es íntegra?

- **Pregunta:** si la imagen que entrega InnovaTech es íntegra.
- **Artefacto:** el propio fichero `traidor.img` (y mi copia).
- **Herramientas:** PowerShell `Get-FileHash` (MD5, SHA-1, SHA-256) y el módulo Data Source Integrity de Autopsy 4.23.1.
- **Qué hice:**
  - 04/12 16:12:48 a 16:35:45: hashes de la maestra comparados con los de Alan **antes** de abrirla (ver sección 0).
  - 04/12 17:22:58: la copia de trabajo coincide con la maestra en los tres hashes.
  - 06/12 09:26:04: Autopsy empieza a comprobar la copia ("Starting traidor-trabajo-LuisMiguelGomila.img").
  - 06/12 09:34:15: resultado "Integrity of traidor-trabajo-LuisMiguelGomila.img **verified**" (Ingest Inbox).
- **Qué salió:** el SHA-1 coincide con el de Alan. El MD5 y el SHA-256 difieren en un único carácter cada uno. La copia es idéntica a la maestra.
- **Segunda fuente:** Data Source Integrity de Autopsy confirma la copia con los hashes calculados.
- **Conclusión:** **la imagen es íntegra.** Las dos diferencias son erratas de transcripción en los hashes que anotó Alan (MD5: 8/0; SHA-256: b/6), no una alteración de la imagen. La referencia de la custodia son los hashes calculados. Hay que pedir a Alan que confirme sus valores.
- **Capturas:** `p1-hash-maestra-lmg.png`, `p0-hash-copia-lmg.png`, `p1-autopsy-integridad-lmg.png`.

  ![p1-hash-maestra-lmg.png](../capturas/luismi/p1-hash-maestra-lmg.png)

  ![p0-hash-copia-lmg.png](../capturas/luismi/p0-hash-copia-lmg.png)

  ![p1-autopsy-integridad-lmg.png](../capturas/luismi/p1-autopsy-integridad-lmg.png)

- **Errores o callejones:** el error de ruta de las 16:10 (sección 0).

## P2 · Usuario de Richard y último inicio de sesión

- **Pregunta:** qué usuario usaba Richard y cuándo inició sesión por última vez.
- **Artefactos:** nodo OS Accounts de Autopsy, hive SAM, `NTUSER.DAT` del perfil y clave ProfileList de la hive SOFTWARE.
- **Herramientas:** Autopsy 4.23.1 y Registry Explorer 2026.10.2 (solo para la SAM).
- **Qué hice (11/12/2026):**
  - **19:19 · Callejón sin salida:** busqué "Operating System User Account" dentro de Data Artifacts, pero en Autopsy 4.23.1 no existe. Las cuentas están en el nodo **OS Accounts**.
  - **19:28 · OS Accounts** (9 cuentas, exportado a CSV). La cuenta de Richard es **`richard`**, SID `S-1-5-21-1553725313-1940681398-2383738127-1001` (RID 1001), carpeta personal `C:/Users/Richard`. Hay otra cuenta sin nombre del mismo equipo con RID 1000, que después identifico como `defaultuser0`. Autopsy no muestra la fecha de creación, el último inicio de sesión ni el número de inicios: **por eso hace falta Registry Explorer**. Captura: `p2-usuario-sam-lmg.png`.

    ![p2-usuario-sam-lmg.png](../capturas/luismi/p2-usuario-sam-lmg.png)

  - **19:34 · Exporto desde Autopsy** `SAM`, `SAM.LOG1` y `SAM.LOG2` (`/vol_vol3/Windows/System32/config/`) a `D:\P03\exportado\` para abrirlos en Registry Explorer con los logs de transacciones.
  - **19:37:36 · SHA-256 de lo exportado:** SAM `a8ac7a03b32c286bac33a8e943a90b599fd2fc08d97f940a13bdcc9dde058795`, SAM.LOG1 `5ce4fcf1bffa9a32d7bca9fd12a329f65ab728702f81024ec94e05eca549f11c`, SAM.LOG2 `1affde2fb716e6aa6991c20f725856f2de4c4c8ca5f6411dc2a4c698ef2e3b99`. Captura: `p2-sam-exportado-hash-lmg.png`.

    ![p2-sam-exportado-hash-lmg.png](../capturas/luismi/p2-sam-exportado-hash-lmg.png)

  - **19:48 · Registry Explorer**, `SAM\Domains\Account\Users`. Exporto la tabla a Excel para revisarla con más detalle; el Excel no se sube. Las horas salen en UTC; las paso a CET (+1 h):
    - `richard` (RID 1001): creada el 20/02/2023 a las **19:33:00 CET**; **último inicio de sesión 22/02/2023 14:55:18 CET**; 16 inicios de sesión; 0 inicios fallidos; último cambio de contraseña 20/02 19:33:00; último intento con contraseña incorrecta 20/02 23:54:47; grupo **Administradores**; cuenta habilitada.
    - `defaultuser0` (RID 1000): creada 20/02 19:29:45 CET, 2 inicios, deshabilitada. Es la cuenta temporal que crea la instalación de Windows y explica la cuenta sin nombre de Autopsy.
    - Administrador (500), Invitado (501), DefaultAccount (503) y WDAGUtilityAccount (504): deshabilitadas y con 0 inicios.
    - Hay una columna con datos personales ajenos al encargo: no se anota y está difuminada en la captura.

    Captura: `p2-sam-registry-explorer-lmg.png`.

    ![p2-sam-registry-explorer-lmg.png](../capturas/luismi/p2-sam-registry-explorer-lmg.png)

  - **19:56 · Segunda fuente, `NTUSER.DAT`:** `/img_traidor-trabajo-LuisMiguelGomila.img/vol_vol3/Users/Richard/NTUSER.DAT`, 1.310.720 bytes. Modified y Accessed 22/02/2023 22:56:41 CET; Created y Changed 20/02/2023 19:33:01 CET. MD5 `4956416f6dafb7bdeea2a0016a85920e`, SHA-256 `adfac101cc5d7877ea4788c6774c7e6fde747f58bd344f6433c20ee6c29c5202`. El perfil nace a la vez que la cuenta (19:33). Captura: `p2-ntuser-metadata-lmg.png`.

    ![p2-ntuser-metadata-lmg.png](../capturas/luismi/p2-ntuser-metadata-lmg.png)

  - **20:07 · Corrijo dos capturas:** en `p2-ntuser-metadata-lmg.png` había difuminado los hashes por error, y en `p2-sam-registry-explorer-lmg.png` las fechas no se leían bien. Las repito.

    ![p2-ntuser-metadata-lmg.png](../capturas/luismi/p2-ntuser-metadata-lmg.png)

    ![p2-sam-registry-explorer-lmg.png](../capturas/luismi/p2-sam-registry-explorer-lmg.png)

  - **20:07 · Tercera fuente, ProfileList:** hive SOFTWARE -> `Microsoft\Windows NT\CurrentVersion\ProfileList\S-1-5-21-1553725313-1940681398-2383738127-1001` (clave modificada 22/02/2023 21:56:41 UTC). ProfileImagePath = `C:\Users\Richard`. LocalProfileLoadTime (High `0x01d946c5`, Low `0x4c34c0c5`) = 22/02/2023 **14:55:18 CET**. LocalProfileUnloadTime (High `0x01d94708`, Low `0x8b905789`) = 22/02/2023 **22:56:41 CET**. Captura: `p2-profilelist-lmg.png`.

    ![p2-profilelist-lmg.png](../capturas/luismi/p2-profilelist-lmg.png)

- **Qué salió:** las tres fuentes coinciden.
- **Conclusión:** Richard usaba la cuenta local **`richard`** (RID 1001, grupo Administradores, perfil `C:\Users\Richard`), creada el 20/02/2023 a las 19:33:00 CET. Su **último inicio de sesión fue el miércoles 22/02/2023 a las 14:55:18 CET** (SAM y LocalProfileLoadTime). Esa sesión se cerró a las 22:56:41 CET (LocalProfileUnloadTime, igual que el Modified de `NTUSER.DAT`).
- **Errores o callejones:** el nodo inexistente de las 19:19 y las dos capturas repetidas a las 20:07.

## P3 · Nombre del equipo y versión del sistema operativo

- **Pregunta:** nombre del equipo y versión del sistema operativo.
- **Artefactos:** Operating System Information de Autopsy; hive SOFTWARE (`Microsoft\Windows NT\CurrentVersion`); hive SYSTEM (`ComputerName`).
- **Herramienta:** Autopsy 4.23.1 (Data Artifacts y visor de registro).
- **Qué hice (11/12/2026, 20:16):**
  - **Operating System Information** (fuente: Recent Activity): Name **LADRONERA**, Windows 10 Pro Education N, AMD64, Path `C:\Windows`, Owner Richard. Captura: `p3-sistema-autopsy-lmg.png`.

    ![p3-sistema-autopsy-lmg.png](../capturas/luismi/p3-sistema-autopsy-lmg.png)

  - **SOFTWARE\Microsoft\Windows NT\CurrentVersion** (`/vol_vol3/Windows/System32/config/SOFTWARE`, clave modificada 22/02/2023 21:58:20 UTC): ProductName Windows 10 Pro Education N; EditionID ProfessionalEducationN; DisplayVersion **22H2**; CurrentBuild 19045; UBR 2604 -> **compilación 10.0.19045.2604**; RegisteredOwner Richard. InstallDate `0x63f3bc29` = 1676917801 (Unix) = **20/02/2023 19:30:01 CET**. La compilación 19045 es menor que 22000, así que es Windows 10 aunque ProductName pudiera confundir. Captura: `p3-currentversion-registro-lmg.png`.

    ![p3-currentversion-registro-lmg.png](../capturas/luismi/p3-currentversion-registro-lmg.png)

  - **SYSTEM\ControlSet001\Control\ComputerName\ComputerName** = **LADRONERA** (clave modificada 22/02/2023 14:53:33 CET, al arrancar el equipo). Captura: `p3-computername-registro-lmg.png`.

    ![p3-computername-registro-lmg.png](../capturas/luismi/p3-computername-registro-lmg.png)

- **Segunda fuente:** el registro (SOFTWARE y SYSTEM) confirma lo que Autopsy extrajo en Operating System Information.
- **Conclusión:** el equipo se llama **LADRONERA** y tiene **Windows 10 Pro Education N, versión 22H2, compilación 10.0.19045.2604, de 64 bits**, instalado el 20/02/2023 a las 19:30:01 CET (unos 3 minutos antes de crearse la cuenta de Richard).

## P4 · ¿Conectó alguna memoria USB? ¿Cuál y cuándo?

- **Pregunta:** si conectó alguna memoria USB, cuál y cuándo.
- **Artefactos:** USB Device Attached de Autopsy; SYSTEM `Enum\USBSTOR` y sus Properties; SYSTEM `MountedDevices`; `NTUSER.DAT` `MountPoints2`; ficheros LNK de Recent; Shell Bags (`UsrClass.dat`).
- **Herramienta:** Autopsy 4.23.1. No hizo falta Registry Explorer: el visor de Autopsy muestra las Properties de USBSTOR.
- **Qué hice (11/12/2026):**
  - **20:27 · USB Device Attached** (3 entradas, exportado a CSV; fuente: hive SYSTEM):
    - **Kingston DataTraveler**, número de serie **002618525C8EF0B0E87D2853**, 22/02/2023 **01:27:42 CET**. Es la memoria USB.
    - ROOT_HUB30 (22/02 22:58:13): es el concentrador raíz USB 3.0, no un almacenamiento.
    - VirtualBox USB Tablet (22/02 22:58:14): el puntero virtual de VirtualBox, no un almacenamiento.
  - **20:29** · Captura: `p4-usb-autopsy-lmg.png`.

    ![p4-usb-autopsy-lmg.png](../capturas/luismi/p4-usb-autopsy-lmg.png)

  - **20:46 · USBSTOR:** `SYSTEM\ControlSet001\Enum\USBSTOR\Disk&Ven_Kingston&Prod_DataTraveler_3.0...\002618525C8EF0B0E87D2853&0` (clave modificada 20/02/2023 20:09:49 UTC = 21:09:49 CET). FriendlyName "Kingston DataTraveler 3.0 USB Device", Service disk. Captura: `p4-usbstor-registro-lmg.png`.

    ![p4-usbstor-registro-lmg.png](../capturas/luismi/p4-usbstor-registro-lmg.png)

  - **20:50 · Properties `{83da6326-97a6-4088-9453-a1923f573b29}`** (FILETIME little-endian, convertido a mano):
    - 0064, primera instalación: `80 39 65 49 67 45 D9 01` = **20/02/2023 21:09:49 CET**.
    - 0065, última instalación: mismo valor.
    - 0066, última conexión: `40 81 30 7A 54 46 D9 01` = **22/02/2023 01:27:42 CET**. Coincide con USB Device Attached.
    - 0067, última desconexión: la clave existe pero **no tiene valor**, así que no consta la desconexión.

    Capturas: `p4-usb-properties064-lmg.png`, `p4-usb-properties065-lmg.png`, `p4-usb-properties066-lmg.png`, `p4-usb-properties067-lmg.png`. Las anoté a las 20:54.

    ![p4-usb-properties064-lmg.png](../capturas/luismi/p4-usb-properties064-lmg.png)

    ![p4-usb-properties065-lmg.png](../capturas/luismi/p4-usb-properties065-lmg.png)

    ![p4-usb-properties066-lmg.png](../capturas/luismi/p4-usb-properties066-lmg.png)

    ![p4-usb-properties067-lmg.png](../capturas/luismi/p4-usb-properties067-lmg.png)

  - **20:59 a 21:02 · MountedDevices** (clave modificada 20/02 20:09:49 UTC, la misma hora que la primera instalación): `\DosDevices\E:` = `_??_USBSTOR#Disk&Ven_Kingston&Prod_DataTraveler_3.0&Rev_#002618525C8EF0B0E87D2853&0#{53f56307-...}` -> **la letra E: es la Kingston**. Es el mismo destino que el volumen `{6ea50e59-b155-11ed-bd23-080027a836fe}`. Captura: `p4-mounteddevices-lmg.png`.

    ![p4-mounteddevices-lmg.png](../capturas/luismi/p4-mounteddevices-lmg.png)

  - **21:07 · Callejón sin salida:** busqué la etiqueta del volumen en `SOFTWARE\Microsoft\Windows Portable Devices`, pero la clave no existe en esta hive.
  - **21:10 · MountPoints2** (`NTUSER.DAT` de Richard): existe `Explorer\MountPoints2\{6ea50e59-b155-11ed-bd23-080027a836fe}` (clave modificada 22/02 01:27:42 CET, igual que la última conexión) -> **el USB se montó en la sesión de `richard`**. Captura: `p4-mountpoints2-lmg.png`.

    ![p4-mountpoints2-lmg.png](../capturas/luismi/p4-mountpoints2-lmg.png)

  - **21:13 a 21:14 · Exporto Recent Documents y Shell Bags** a CSV para revisarlos con calma.
  - **21:21 · LNK de Recent** (`/vol_vol3/Users/Richard/AppData/Roaming/Microsoft/Windows/Recent/`, horas CET del 22/02/2023):
    - `Mantemento (E).lnk` -> `E:\`. MACB 01:28:06, 394 bytes, MD5 `1877777c8eace58b5682545555c3edf5`, SHA-256 `67b644ead1043ffcb9354cf3be86821ef864917075e4855fa570faff334f6e72`. De aquí sale **la etiqueta del volumen: "Mantemento"**. Captura: `p4-lnk-mantemento-lmg.png`.

      ![p4-lnk-mantemento-lmg.png](../capturas/luismi/p4-lnk-mantemento-lmg.png)

    - `social-query-model.lnk` (creado 01:05:50), `pom.lnk` -> `E:\social-query-2.0\social-query-2.0\social-query-view\pom.xml` (creado 01:05:50), `social-query-2.0.lnk` (01:06:10), `social-query-controller.lnk` (01:06:30).
    - `social-query-view.lnk`: Created 01:06:37; Modified, Accessed y Changed 18:06:40; 465 bytes; MD5 `75000d75527c33d37ccf0c8a878d2a1f`; SHA-256 `443c1319e2ad0e5561d16077df544360ac38d86259883ff449da702f8d891111`. Captura: `p4-lnk-socialqueryview-lmg.png`.

      ![p4-lnk-socialqueryview-lmg.png](../capturas/luismi/p4-lnk-socialqueryview-lmg.png)

    - `social-query.lnk` -> `E:\social-query.7z`: Created 18:05:58; Modified, Accessed y Changed 18:06:55; 247 bytes; MD5 `9b3257420fda43a595ec620941bed37b`; SHA-256 `1512bd53c3b89946142b17b2458d7e2719333c84358192e9f554f4e2405f6b00`. Captura: `p4-lnk-socialquery7z-lmg.png`.

      ![p4-lnk-socialquery7z-lmg.png](../capturas/luismi/p4-lnk-socialquery7z-lmg.png)


    Vista general: `p4-recentdocs-usb-lmg.png`.

    ![p4-recentdocs-usb-lmg.png](../capturas/luismi/p4-recentdocs-usb-lmg.png)

  - **21:21 · Shell Bags** (`/vol_vol3/Users/Richard/AppData/Local/Microsoft/Windows/UsrClass.dat`): aparecen `E:\social-query-2.0` y sus subcarpetas `social-query-model`, `social-query-controller` y `social-query-view`. Es un proyecto Maven/Java con capas de modelo, vista y controlador. Captura: `p4-shellbags-usb-lmg.png`.

    ![p4-shellbags-usb-lmg.png](../capturas/luismi/p4-shellbags-usb-lmg.png)

  - **Discrepancia de 1 hora resuelta.** Las Shell Bags daban unas 00:05-00:06 y las LNK unas 01:05-01:06 para las mismas carpetas. Lo comprobé con un dato conocido: la Shell Bag de `C:\Users\Richard` marca la creación a las "18:33:02 CET", pero el perfil y `NTUSER.DAT` se crearon a las 19:33:01 CET reales. Así que **Autopsy muestra las Shell Bags en UTC con la etiqueta CET**. Corregidas (+1 h), la carpeta `E:\social-query-2.0` se creó en el USB a las **01:04:58 CET** y se navegó de 01:05:33 a 01:06:35, igual que las LNK. **Doy más peso a las LNK** (el Created de NTFS del propio .lnk), y la corrección queda confirmada por otro dato: 7-Zip se descargó a las 18:05:19 (Web Downloads) y su carpeta aparece creada a las 18:05:30 tras corregir.
  - **Matiz posterior (12/12, al revisar la P8):** el LNK de `E:\social-query.7z` de las 18:05:58 está en la jump list de 7-Zip (`556353beba95157c`). Prueba que **se abrió** el `.7z` con 7-Zip a esa hora, no que se creara entonces. Además, Google Drive ya decía a las 14:53 que el fichero se había subido ese día (ver P8).
- **Conclusión:** sí. Richard conectó una memoria **Kingston DataTraveler 3.0**, número de serie **002618525C8EF0B0E87D2853**, etiqueta de volumen **"Mantemento"**, que Windows montó como **E:** en la sesión de `richard`.
  - Primera conexión: **lunes 20/02/2023 a las 21:09:49 CET**.
  - Última conexión: **miércoles 22/02/2023 a las 01:27:42 CET**.
  - No consta la desconexión.
  - **Matiz sobre la "última conexión" (01:27:42):** el registro solo guarda la primera instalación (20/02 21:09:49) y la última conexión (22/02 01:27:42); no guarda las intermedias. Pero las LNK, las Shell Bags y el correo con la muestra (01:06:44) prueban que el USB ya estaba conectado y en uso **antes** de las 01:27:42 (la carpeta `E:\social-query-2.0` se creó a las 01:04:58 y se navegó de 01:05 a 01:06). Por tanto, las 01:27:42 no son la primera conexión de esa noche, sino la de una conexión posterior: lo más probable es que desconectara el USB y lo volviera a conectar. Lo apoya que `MountPoints2` se modificara a esa misma hora y que `Mantemento (E).lnk` se creara a las 01:28:06, 24 s después. Es una interpretación mía: el registro no tiene la conexión anterior con hora propia. Después de esa conexión no consta desconexión, y el `.7z` se abre con 7-Zip a las 18:05:58, así que el USB siguió conectado o se volvió a conectar durante el 22/02.

  En el USB estaba la carpeta del proyecto **`social-query-2.0`** (creada en E: a las 01:04:58 y abierta de 01:05 a 01:06 del 22/02) y el comprimido **`E:\social-query.7z`**, abierto con 7-Zip el 22/02 a las 18:05:58. Las conexiones registradas son fuera del horario laboral. La apertura del `.7z` (18:05:58) queda justo después de las 18:00.
- **Errores o callejones:** Windows Portable Devices (21:07) y la diferencia de 1 h de las Shell Bags.

## P5 · ¿Uso personal en horario de trabajo? (fútbol, rock, películas)

- **Pregunta:** si usaba el equipo para fines personales en horario de trabajo: fútbol, rock y películas.
- **Artefactos:** Web History y Web Downloads (Opera, Edge y Firefox); BAM (SYSTEM); Prefetch; SRUM (`SRUDB.dat`); vista File Types -> Videos.
- **Herramienta:** Autopsy 4.23.1.
- **Qué hice (11/12/2026):**
  - **21:27 · Decido el horario laboral:** de lunes a viernes, de 9:00 a 18:00.
  - **21:28 · Exporto Web History (496 filas), Web Downloads y Web Bookmarks.** Los marcadores son los que traen Firefox y Edge por defecto: no aportan nada. Filtro las visitas por fecha y por horario. Las que no tienen que ver con fútbol, rock o películas no se anotan.
  - **Fútbol en horario laboral, martes 21/02/2023** (Opera): 14:11:19 vídeo de YouTube de fútbol; 14:13:47 búsqueda en Google "barsa"; 14:13:57 noticia del FC Barcelona en marca.com; de 14:16 a 14:26 noticias en sport.es; 14:29:31 búsqueda en YouTube "spider cule" y una lista de entrevistas del Barça **hasta las 17:57:03**. Capturas: `p5-futbol-21feb-lmg.png` y `p5-futbol-playlist-21feb-lmg.png`.

    ![p5-futbol-21feb-lmg.png](../capturas/luismi/p5-futbol-21feb-lmg.png)

    ![p5-futbol-playlist-21feb-lmg.png](../capturas/luismi/p5-futbol-playlist-21feb-lmg.png)

  - **Fútbol el miércoles 22/02/2023:** de 17:26 a 17:31, sport.es.
  - **Rock en horario laboral, miércoles 22/02/2023** (Opera): 15:11:19 búsqueda en YouTube "rock songs"; 15:11:26 "rock playlist"; vídeos de Nirvana y AC/DC; la lista de rock sigue **hasta las 18:00:45**. Captura: `p5-rock-22feb-lmg.png`.

    ![p5-rock-22feb-lmg.png](../capturas/luismi/p5-rock-22feb-lmg.png)

  - **Película en horario laboral, miércoles 22/02/2023** (Firefox):
    - 15:29:30 búsqueda en Google "trabajo basura español download".
    - 15:29:37 rebeldemule.org, "Trabajo basura (Mike Judge, 1999)".
    - 15:29:41 cine24h.net, "Trabajo Basura (Office Space) - películas y series online".
    - 15:29:44 new.c.mi.com, "[CUEVANA.HD] Ver Trabajo basura (1999)".
    - De 15:39:28 a 15:41:12, hqq.to (el reproductor de vídeo de cine24h).

    Captura: `p5-pelicula-web-lmg.png`, con las filas ajenas difuminadas.

    ![p5-pelicula-web-lmg.png](../capturas/luismi/p5-pelicula-web-lmg.png)

  - **Descarga de VLC:** `vlc-3.0.18-win64.exe` a `C:\Users\Richard\Downloads` el 22/02 a las **15:34:19** (Edge, Web Downloads). Captura: `p5-descarga-vlc-lmg.png`, con la barra de título cortada a medias pero legible.

    ![p5-descarga-vlc-lmg.png](../capturas/luismi/p5-descarga-vlc-lmg.png)

  - **23:02 · Exporto Run Programs y Videos.** Autopsy dio un error al exportar Run Programs: el CSV solo tiene 1.976 filas de las 2.804 del nodo y le falta el Prefetch. Por eso el Prefetch lo miro directamente en Autopsy.
  - **Prefetch** (`/vol_vol3/Windows/Prefetch/`):
    - `VLC-3.0.18-WIN64.EXE-5EF154D8.pf`: 22/02 **15:34:35**, count 1, desde `\USERS\RICHARD\DOWNLOADS`. Es la instalación, 16 s después de la descarga.
    - `VLC-CACHE-GEN.EXE-4CD0B4D6.pf`: 15:34:54 (forma parte de la instalación).
    - `VLC.EXE-A11F73EE.pf`: **17:24:57**.

    Captura: `p5-prefetch-vlc-lmg.png`.

    ![p5-prefetch-vlc-lmg.png](../capturas/luismi/p5-prefetch-vlc-lmg.png)

  - **BAM** (SYSTEM): el instalador de VLC consta a las 17:24:56 y `vlc.exe` a las 17:25:03. **Diferencia de horas:** el BAM guarda la última ejecución de cada programa y el Prefetch del instalador, con count 1, su única ejecución (15:34:35). Para la instalación doy más peso al Prefetch, y la hora encaja con la descarga de las 15:34:19. Las 17:24-17:25 corresponden a cuando se abrió VLC.
  - **SRUM** (`/vol_vol3/Windows/System32/sru/SRUDB.dat`, 5.111.808 bytes, MD5 `b0bc39e33a450ab1766058e23f285423`, SHA-256 `7e63cc1785da495f3f99355504216605efff648e4e8411c50c2e740abdb0c6d2`, Modified 22/02 22:59:59 CET):
    - `firefox.exe`, registro del 22/02 a las 15:55:00: **73.729.945 bytes recibidos** y 8.473.576 enviados. Cuadra con el streaming de cine24h/hqq.to de 15:29 a 15:41. Captura: `p5-srum-firefox-lmg.png`.

      ![p5-srum-firefox-lmg.png](../capturas/luismi/p5-srum-firefox-lmg.png)

    - `opera.exe`, registro del 21/02 a las 17:12:00: 399.836.394 bytes recibidos, uno de los registros por hora que van de 15:10 a 19:14 con unos 285-427 MB cada uno. Cuadra con los vídeos de YouTube. Captura: `p5-srum-opera-lmg.png`.

      ![p5-srum-opera-lmg.png](../capturas/luismi/p5-srum-opera-lmg.png)

  - **Videos (File Types):** solo hay vídeos del sistema y de aplicaciones; ninguno en el perfil de Richard. La película no se descargó, se vio en streaming. Captura: `p5-videos-sistema-lmg.png`.

    ![p5-videos-sistema-lmg.png](../capturas/luismi/p5-videos-sistema-lmg.png)

  - **23:17** · Capturas hechas.
- **Fuera de horario** (solo como contexto, no es uso en horario laboral): fútbol el 20/02 de 20:11 a 21:17; heavy metal del 20/02 a las 23:55 al 21/02 a las 02:37; fútbol el 22/02 de 00:19 a 00:28; rock el 22/02 de 01:09 a 01:50.
- **Segunda fuente:** el SRUM confirma el volumen de datos de Firefox (película) y de Opera (YouTube) en esas horas. El Prefetch y el BAM confirman la instalación y el uso de VLC.
- **Conclusión:** sí, usaba el portátil para fines personales en horario de trabajo:
  - **Fútbol:** martes 21/02/2023 de 14:11 a 17:57, y miércoles 22/02 de 17:26 a 17:31.
  - **Rock:** miércoles 22/02 de 15:11 a 18:00.
  - **Película:** "Trabajo basura" (Office Space, 1999), buscada y vista en streaming en Firefox el miércoles 22/02 desde las 15:29. Firefox recibió 73,7 MB en esa franja.
  - **VLC:** descargado a las 15:34:19, instalado a las 15:34:35 y abierto a las 17:24:57.

  No hay películas guardadas en el disco.

## P6 · ¿Tenía previsto ir a algún sitio? ¿Cómo pensaba llegar?

- **Pregunta:** si tenía previsto ir a algún sitio tras dejar la empresa y cómo pensaba llegar.
- **Artefactos:** Web History de Opera (`/vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/History`); ficheros de sesión de Opera (`.../Opera Stable/Sessions/`); Keyword Search.
- **Herramienta:** Autopsy 4.23.1.
- **Qué hice (11/12/2026):**
  - **23:19 · Exporto Web Search y Web Form Autofill.** Web Search no tiene búsquedas de viajes (callejón sin salida). El autofill lo uso en la P8.
  - **Web History (Opera, miércoles 22/02/2023, CET):**
    - 01:32:01 vueling.com; 01:32:03 edreams.es.
    - 01:32:36 tickets.vueling.com, búsqueda de ida y vuelta **VGO (Vigo) -> LPA (Las Palmas de Gran Canaria)** para el **1 de marzo de 2023**, 1 adulto (`departureStationCode1=VGO&arrivalStationCode1=LPA`).
    - 01:32:38 hotel.vueling.com, hoteles en Las Palmas de Gran Canaria con entrada el 2023-03-01.
    - 01:32:42 selección de vuelo (ScheduleSelectNew.aspx).
    - 01:33:43 edreams.es, búsqueda VGO -> LPA del **11/03/2023 al 18/03/2023**, 1 adulto.
    - 01:36:23 tickets.vueling.com/**PassengersInformation.aspx**: llegó a la pantalla de datos del pasajero.
    - 01:36:33 hoteles en Las Palmas.

    Fichero History: 262.144 bytes, MD5 `b761c8a0804c04cbc45b10cb7186be45`, SHA-256 `88c45210c583fcc148ce26f4224c72cb660454831536c1c619da806326257661`, Modified 22/02 22:41:19 CET, Created 20/02 19:42:16 CET.
  - **23:30** · Capturas: `p6-vueling-busqueda-lmg.png`, `p6-edreams-lmg.png`, `p6-vueling-pasajero-lmg.png`.

    ![p6-vueling-busqueda-lmg.png](../capturas/luismi/p6-vueling-busqueda-lmg.png)

    ![p6-edreams-lmg.png](../capturas/luismi/p6-edreams-lmg.png)

    ![p6-vueling-pasajero-lmg.png](../capturas/luismi/p6-vueling-pasajero-lmg.png)

  - **23:32 · Keyword Search (Exact Match), exportado a CSV:**
    - "vueling" (291 aciertos) y "Las Palmas" (52): solo artefactos de navegación de Opera (History, caché, cookies, favicons, sesiones) y `pagefile.sys`.
    - "localizador": solo diccionarios y DLL del sistema.
    - **No hay** ningún correo, PDF ni billete con confirmación o localizador (resultado negativo, también relevante).
  - **Segunda fuente: fichero de sesión de Opera** `/vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/Sessions/Tabs_13321547579302362`: 788.692 bytes; Modified, Created y Changed 22/02 14:52:59 CET; Accessed 14:55:46; MD5 `72810162e9c694b43a28e8569c590109`; SHA-256 `ab87ad77c034adf0c9a29e5e9d50c4a08fa698fc34be0bb9059c3b5fd04ef803`. Contiene "Booking.com: Hoteles en Las Palmas de Gran Canaria" y las URL de hotel.vueling.com con `checkin=2023-03-01` e `iata=LPA`: las pestañas del viaje seguían guardadas en la sesión del navegador.
  - **23:41** · Captura `p6-opera-tabs-metadata-lmg.png`. La captura del texto no dejaba ver el acierto resaltado, así que **la repetí a las 23:50**: `p6-opera-tabs-laspalmas-lmg.png`.

    ![p6-opera-tabs-metadata-lmg.png](../capturas/luismi/p6-opera-tabs-metadata-lmg.png)

    ![p6-opera-tabs-laspalmas-lmg.png](../capturas/luismi/p6-opera-tabs-laspalmas-lmg.png)

- **Conclusión:** tenía previsto ir a **Las Palmas de Gran Canaria en avión con Vueling, saliendo de Vigo**. Buscó un vuelo de ida y vuelta VGO -> LPA para el 1/03/2023 para 1 adulto y llegó hasta la pantalla de datos del pasajero. Comparó en eDreams del 11 al 18/03/2023 y miró hoteles en Las Palmas. Fue el miércoles 22/02 entre las 01:32 y las 01:36, fuera de horario. **Límite:** no hay prueba de que completara la reserva (ni confirmación, ni billete, ni localizador).

## P7 · ¿Navegador no Microsoft que se abriera solo al iniciar sesión?

- **Pregunta:** si tenía configurado algún navegador, aparte de los de Microsoft, que se abriera solo al iniciar sesión.
- **Artefactos:** `NTUSER.DAT` de Richard (`Software\Microsoft\Windows\CurrentVersion\Run` y `Explorer\StartupApproved\Run`); carpeta Startup del perfil; SRUM; ficheros de sesión de Opera.
- **Herramienta:** Autopsy 4.23.1 (visor de registro y Run Programs).
- **Qué hice (11/12/2026):**
  - **23:50 · HKCU Run** (`/vol_vol3/Users/Richard/NTUSER.DAT` -> `Software\Microsoft\Windows\CurrentVersion\Run`, clave modificada 20/02/2023 19:40:49 UTC = 20:40:49 CET), 3 valores:
    - **"Opera Stable" = `C:\Users\Richard\AppData\Local\Programs\Opera\launcher.exe`**.
    - "OneDrive": no es un navegador.
    - "MicrosoftEdgeAutoLaunch_...": Edge, de Microsoft, así que queda excluido.

    Capturas: `p7-run-ntuser-lmg.png` y `p7-run-opera-valor-lmg.png` (valor completo).

    ![p7-run-ntuser-lmg.png](../capturas/luismi/p7-run-ntuser-lmg.png)

    ![p7-run-opera-valor-lmg.png](../capturas/luismi/p7-run-opera-valor-lmg.png)

  - **23:50 · StartupApproved\Run:** 0 valores (clave modificada 22/02 20:53:59 CET). Ninguna entrada está deshabilitada desde el Administrador de tareas, así que la de Opera está activa. Captura: `p7-startupapproved-lmg.png`.

    ![p7-startupapproved-lmg.png](../capturas/luismi/p7-startupapproved-lmg.png)

  - **23:55 · Uso real (Run Programs y Prefetch, sin captura por decisión mía; queda explicado aquí):**
    - SRUM registra `\Users\Richard\AppData\Local\Programs\Opera\launcher.exe`, el mismo ejecutable de la clave Run, en **cada sesión**: 20/02 a las 21:35 y 21:56; 21/02 a las 00:55 y 15:11; 22/02 a las 00:45, 01:47, 02:50, 14:54 y 15:55 (9 registros).
    - BAM: última ejecución de `opera.exe` el 22/02 a las 22:56:39.
  - **Ficheros de sesión de Opera.** El nombre es una marca de tiempo WebKit (microsegundos desde 1601 UTC):
    - `Tabs_13321547749101739` = 22/02/2023 **14:55:49 CET** (creado a las 14:55:51), **31 s después del inicio de sesión** de las 14:55:18 (P2): Opera se abrió solo al entrar.
    - `Session_13321547578074101` = 14:52:58 CET.

    **Diferencia de horas:** el sistema ya estaba arrancado hacia las 14:53 (ComputerName escrito a las 14:53:33), pero la SAM da el inicio de sesión a las 14:55:18. Lo anoto como límite: puede haber un inicio anterior en ese arranque que la SAM sobrescribió. Para el último inicio de sesión doy más peso a la SAM y a ProfileList, que coinciden al segundo.
  - **23:57 · Carpeta de inicio** `/vol_vol3/Users/Richard/AppData/Roaming/Microsoft/Windows/Start Menu/Programs/Startup`: solo `desktop.ini`, ningún `.lnk` (resultado negativo: no arranca nada más desde ahí). Captura: `p7-startup-carpeta-lmg.png`.

    ![p7-startup-carpeta-lmg.png](../capturas/luismi/p7-startup-carpeta-lmg.png)

- **Conclusión:** sí. **Opera** (no es de Microsoft) estaba configurado para abrirse al iniciar sesión mediante el valor **"Opera Stable"** de `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, que apunta a `C:\Users\Richard\AppData\Local\Programs\Opera\launcher.exe`. La clave se escribió el 20/02/2023 a las 20:40:49 CET, tras instalar Opera (descargado a las 19:40:20). No está deshabilitado en StartupApproved. Lo confirman el SRUM, con `launcher.exe` en cada sesión, y el fichero de sesión de Opera creado 31 s después del último inicio de sesión. Edge también arranca solo, pero es de Microsoft y queda fuera de la pregunta.

## P8 · ¿Envió información de la empresa por correo a la competencia o a terceros?

- **Pregunta:** si envió información de la empresa por correo a la competencia o a terceros.
- **Artefactos:**
  - Buzones mbox de Thunderbird: `/vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/[Gmail].sbd/` (Enviados, Todos) e `INBOX`.
  - Los adjuntos que extrae Autopsy.
  - `prefs.js` de Thunderbird.
  - Web History, Web Search y Web Form Autofill de Opera.
  - El fichero de sesión de Opera.
  - Keyword Search.
- **Herramientas:** Autopsy 4.23.1 (Email Parser, Keyword Search, Data Artifacts) y la pestaña File Metadata de Autopsy para comprobar el hash de los adjuntos exportados.
- **Qué hice (12/12/2026):**
  - **00:05 · E-Mail Messages (98):** cuenta [Gmail] (Borradores 1, Enviados 11, Importantes 3, Papelera 9, Todos 30) y cuenta Default (44, el INBOX). El CSV del nodo raíz solo trae los nombres de las carpetas (error de método), así que exporto cada carpeta por separado (00:21).
  - **00:08 · Keyword "Ligueitor":** 0 resultados (negativo).
  - **00:15 · Keyword "Palomitas":** solo diccionarios y emojis del sistema y cachés (negativo).
  - **00:17 · Keyword "social-query":** unos 195 aciertos. Los importantes están en los buzones de Thunderbird, los adjuntos `pom.xml`, `prefs.js`, el fichero de sesión de Opera, las LNK y las Shell Bags.
  - **00:21 · Exporto [Gmail]/Enviados (11) y Default/Default (44).**
    - La cuenta de correo de Richard es **proba1.seguridade@gmail.com** (firma "Richard Eduardo Warner").
    - Su interlocutor es **"Tom", proba2.seguridade@gmail.com**, que actúa como comprador de la información.
    - El resto de correos son ajenos al encargo y no se describen. Los he revisado y **no llevan adjuntos ni información de la empresa**.
  - **00:31 · Callejón:** el "Re: Cambios" de [Gmail]/Enviados sale **sin adjuntos** en Autopsy. **00:32:** la copia del mismo correo en [Gmail]/Todos **sí** muestra los 4 adjuntos.
  - **Buzón Enviados:** `.../[Gmail].sbd/Enviados`, mbox de 147.483 bytes, Modified 22/02 15:26:00 CET, Created 20/02 20:53:13 CET, MD5 `ad91206948c9ad39e4cbd5c8c19101a5`, SHA-256 `fb18f6e21cb45f1f0a22771658ef7505a6e93bd78c4a6591a3c8817b53bb14fe`. El buzón Todos ocupa 721.317 bytes y se modificó el 22/02 a las 15:26:03.
  - **Correos clave (hora de Date Received, CET):**
    - **Lunes 20/02 20:53:11 · Richard -> Tom, "Sobre lo que hablamos el otro día":** le pide que le suba el sueldo hasta una cifra mínima y que "la operación que acordamos" sea compensada. Cifras difuminadas. Captura: `p8-correo-negociacion-lmg.png` (00:40).

      ![p8-correo-negociacion-lmg.png](../capturas/luismi/p8-correo-negociacion-lmg.png)

    - **Miércoles 22/02 00:58:55 · Richard -> Tom, "Cambios":** "Creo que podemos llegar a un acuerdo. Quizá te pueda enviar una muestra y ya me dices cuánto ofreces. Pero tiene que ser rápido…", y "Tengo que irme de esta empresa cuanto antes". Captura: `p8-correo-cambios-lmg.png` (00:33).

      ![p8-correo-cambios-lmg.png](../capturas/luismi/p8-correo-cambios-lmg.png)

    - **01:01:19 · Tom -> Richard, "Re: Cambios":** "Sí, tú envía muestra que tendremos todo preparado". Captura: `p8-correo-tom-envia-muestra-lmg.png` (00:50).

      ![p8-correo-tom-envia-muestra-lmg.png](../capturas/luismi/p8-correo-tom-envia-muestra-lmg.png)

    - **01:06:44 · Richard -> Tom, "Re: Cambios", con 4 adjuntos `pom.xml`:** es la **muestra**. Captura: `p8-correo-muestra-adjuntos-lmg.png` (00:32-00:33).

      ![p8-correo-muestra-adjuntos-lmg.png](../capturas/luismi/p8-correo-muestra-adjuntos-lmg.png)

    - **01:22:41 · Tom -> Richard, "Re: Cambios":** "Si está completo como parece te podemos pagar hasta 100K. Pero no te podemos hacer una transferencia… **Tendrá que ser con bitcoin.** En cuanto nos pases el enlace con todo el código te hacemos la transferencia." Captura: `p8-correo-tom-100k-lmg.png` (00:50).

      ![p8-correo-tom-100k-lmg.png](../capturas/luismi/p8-correo-tom-100k-lmg.png)

    - **15:06:09 · Richard -> Tom, "material":** "Aquí tienes el enlace al material. (enlace a un fichero de Google Drive; la dirección completa no se reproduce aquí ni se ve en las capturas). **Está protegido por contraseña.** En cuanto me hayas ingresado el dinero, te la doy." Incluye una dirección bitcoin para el cobro (visible en la captura). Captura: `p8-correo-material-enlace-lmg.png` (00:35).

      ![p8-correo-material-enlace-lmg.png](../capturas/luismi/p8-correo-material-enlace-lmg.png)

    - **15:08:59 · Tom -> Richard, "Re: material":** "Hecho. Si todo está bien, por favor envía la contraseña". Captura: `p8-correo-tom-hecho-lmg.png` (00:50).

      ![p8-correo-tom-hecho-lmg.png](../capturas/luismi/p8-correo-tom-hecho-lmg.png)

    - **15:10:23 · Richard -> Tom, "Re: material":** responde a ese mensaje con la contraseña (difuminada en la captura). Captura: `p8-correo-contrasena-lmg.png` (00:36).

      ![p8-correo-contrasena-lmg.png](../capturas/luismi/p8-correo-contrasena-lmg.png)

  - **00:44 · Los adjuntos de la muestra.** Exporto desde Autopsy los 4 `pom.xml` adjuntos a "Re: Cambios" (ruta en la imagen: `/img_traidor-trabajo-LuisMiguelGomila.img/vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/[Gmail].sbd/Todos/pom.xml`; IDs internos 961002 a 961005), calculo sus hashes y leo su contenido:

| ID Autopsy | Contenido (`artifactId`) | Tamaño | MD5 | SHA-256 |
|---|---|---|---|---|
| 961003 | POM padre `social-query` 2.0, "SocialQuery: A social search application with query exchange", con los módulos model, controller y view | 18.538 B | `282df97f407be26a39b574c1a908c2a4` | `1b1c0b74e2b9ef7375ad7d05e70d245f02b5a1250c004bb54378dbfb00e33541` |
| 961002 | `social-query-model` (capa de modelo) | 2.576 B | `c630071c36725d7789b45dfc2d0768a7` | `85bc081a9c69ab235ec4072fbae72c7a348a0a8f7139a08eab03b073f9b12712` |
| 961004 | `social-query-controller` (capa de controlador) | 1.320 B | `7e3299f5325c3cbb1b5b3776716e5116` | `63844b87560be27d7259ef0c484650e0788db22218a14b74800baa1703c4799e` |
| 961005 | `social-query-view` (capa de vista, empaquetado war) | 905 B | `d174c59f6048dc03480fa600d22f85c4` | `1c38d23eabf463cad9cc88b16bd3cf0a7b053d9503d2b99a6014f181639b10e7` |

  Son los descriptores de compilación de los **cuatro módulos del proyecto Social Query**. Con ellos se ve la estructura del producto, sus dependencias y sus versiones (Hibernate, Spring, Tapestry, MySQL).
  - **01:06 · Comprobación en Autopsy:** File Metadata del POM padre: tipo Derived (fichero extraído del buzón), MIME application/xml, 18.538 bytes, Allocated, **MD5 `282df97f407be26a39b574c1a908c2a4` y SHA-256 `1b1c0b74…dbfb00e33541`, idénticos a los de mi exportación**. Lo que leí es exactamente el adjunto que está en la imagen. Las marcas MACB salen a 0000-00-00 porque es un fichero derivado: la hora válida es la del correo (01:06:44). Captura: `p8-adjunto-pomxml-metadata-lmg.png`. No hago captura del contenido: basta con el hash coincidente y la descripción anterior.

    ![p8-adjunto-pomxml-metadata-lmg.png](../capturas/luismi/p8-adjunto-pomxml-metadata-lmg.png)

  - **01:11 · De dónde salieron los adjuntos: `prefs.js`.** Hago una búsqueda puntual con Keyword Search "social-query-2.0" (Exact Match, 75 resultados). En `/vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/prefs.js` (Modified y Created 22/02 22:49:56 CET, MD5 `17942904861219d6b95734dbd0839d58`) está la línea `user_pref("mail.compose.attach.dir", "E:\\social-query-2.0\\social-query-2.0\\social-query-view")`: **la última carpeta desde la que Thunderbird adjuntó ficheros está en el USB E:**. El mismo fichero confirma que la identidad configurada es proba1.seguridade@gmail.com / "Richard Eduardo Warner". Captura: `p8-thunderbird-prefs-usb-lmg.png`. **Límite de la captura:** muestra la pestaña de la búsqueda ("Keyword search 5 - social-query-2.0"), el texto resaltado y las demás preferencias del perfil (`mail.identity.id1...`, `tvtlv94f.default-release`), pero la fila de `prefs.js` queda fuera de la parte visible de la lista. La ruta del fichero y sus datos (fechas y MD5) están en `RESULTS_socialquery.csv` (SHA-256 en el anexo B), que recoge el mismo acierto en `prefs.js`. Lo cruzo con las LNK de la P4: `pom.lnk` apunta a `E:\...\social-query-view\pom.xml` (01:05:50) y `social-query-view.lnk` se creó a las 01:06:37, 7 s antes de enviar el correo.

    ![p8-thunderbird-prefs-usb-lmg.png](../capturas/luismi/p8-thunderbird-prefs-usb-lmg.png)

  - **Segunda fuente, la subida a Google Drive y el enlace compartido:**
    - **00:51 · Web History, 22/02 de 01:24:24 a 01:25:00 (Opera):** "Google Drive: inicio de sesión" en accounts.google.com, contraseña a las 01:24:46 y entrada en drive.google.com/drive a las 01:25:00. Justo después, a las 01:30:01-01:30:12, aparecen las búsquedas de "bitcoin wallet" y "bitcoin wallet btc direct" y la visita a btcdirect.eu. Captura: `p8-drive-login-lmg.png`.

      ![p8-drive-login-lmg.png](../capturas/luismi/p8-drive-login-lmg.png)

    - **00:55 · Web Form Autofill (Opera,** `/vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/Web Data`**):** campo `identifier` = proba1.seguridade@gmail.com, creado el 22/02 a las 01:24:47 CET, count 1. Es la cuenta con la que entró en Drive, la misma del correo. Captura: `p8-autofill-cuenta-lmg.png`.

      ![p8-autofill-cuenta-lmg.png](../capturas/luismi/p8-autofill-cuenta-lmg.png)

    - **01:00 · Fichero de sesión de Opera** `/vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/Sessions/Session_13321547578074101` (Modified 22/02 14:53:37 CET): contiene el texto de la página de Google Drive "Mi unidad … **social-query.7z lo has subido hoy**". El comprimido del proyecto se había subido a Drive ese mismo día, antes de las 14:53. Captura: `p8-opera-drive-subido-lmg.png`.

      ![p8-opera-drive-subido-lmg.png](../capturas/luismi/p8-opera-drive-subido-lmg.png)

    - **00:52 · Web History, 22/02 de 15:01:28 a 15:01:49 (Opera):** diálogo de compartir de Google Drive, `drive.google.com/sharing/boq/driveshare?id=…`, "Mi unidad - Google Drive". Es el **mismo identificador** de fichero que envía por correo a las 15:06:09. Captura: `p8-drive-compartir-lmg.png`. **Límite de la captura:** la columna URL sale cortada (`driveshare?id=1…`) y no se ve el id entero. Lo comprobé en el CSV exportado de Web History (`Web_History_20261211092846.csv`, SHA-256 en el anexo B), donde las filas de 15:01:28 a 15:01:49 tienen la URL completa y su identificador coincide con el del enlace del correo de las 15:06:09 (no lo reproduzco aquí). Para verlo en Autopsy hay que seleccionar la fila de las 15:01:28 y mirar la pestaña Data Artifacts.

      ![p8-drive-compartir-lmg.png](../capturas/luismi/p8-drive-compartir-lmg.png)

    - **01:02 · Web Search (Opera):** "bitcoin wallet" y "bitcoin wallet btc direct" el 22/02 a las 01:30:01-01:30:12 (8 minutos después de la oferta de Tom) y otra vez a las **14:59:03**, 7 minutos antes de mandar el enlace con una dirección bitcoin. Captura: `p8-busqueda-bitcoin-lmg.png`.

      ![p8-busqueda-bitcoin-lmg.png](../capturas/luismi/p8-busqueda-bitcoin-lmg.png)

    - Cierre: el 22/02 a las 17:26:36 cierra la sesión de Google en Opera (Web History, Logout).
- **Límites:**
  - No he podido comprobar qué contiene el fichero de Drive: está fuera del equipo y protegido por contraseña. Que sea `social-query.7z` lo apoyan tres cosas: Drive dice que ese día se subió `social-query.7z`, Tom pide "el enlace con todo el código" y Richard le responde con "el enlace al material".
  - No hay ningún artefacto que muestre la creación de `social-query.7z` en este equipo. 7-Zip se instaló a las 18:05, después de la subida, así que el comprimido pudo crearse en otro equipo.
  - No hay prueba en la imagen de que el pago llegara a hacerse.
  - Ligueitor y Palomitas no aparecen en ningún envío.
- **Conclusión:** sí. Richard **envió información de la empresa a un tercero que actúa como competidor ("Tom", proba2.seguridade@gmail.com)** desde su cuenta personal **proba1.seguridade@gmail.com**, configurada en Thunderbird en el portátil de la empresa.
  1. **Miércoles 22/02/2023 a las 01:06:44 CET (fuera de horario):** envió como "muestra" los 4 `pom.xml` del proyecto **Social Query**, adjuntados desde la memoria USB (E:).
  2. Tom le ofreció **hasta 100.000 pagados en bitcoin** a cambio del código completo.
  3. **A las 15:06:09 del mismo día (en horario laboral):** le envió el enlace a un fichero de su Google Drive protegido con contraseña, compartido a las 15:01, con una dirección bitcoin para cobrar.
  4. **A las 15:10:23:** le mandó la contraseña, después de que Tom dijera "Hecho".

  Ya el 20/02 había negociado con Tom una subida de sueldo y "la operación". No hay envíos de Ligueitor ni de Palomitas.

---

## Cierre de custodia (12/12/2026)

- Como custodio compruebo la maestra y, como integrante, mi copia de trabajo. Los hashes de cierre de las copias de los compañeros los recojo yo en el registro de custodia.
- **Antes de las 01:40 ·** Cierro el caso en Autopsy (Case -> Close Case) y salgo del programa, para que la copia no esté abierta mientras se calcula el hash.
- **01:40:09 a 02:26:52 ·** Ejecuto el bloque 3 de la guía en una ventana nueva de PowerShell 5.1, con el mismo transcript `D:\P03\log-custodia-LuisMiguelGomila.txt`. La referencia son los hashes calculados al comprobar la imagen el 04/12/2026, no los de Alan.

| Fichero | Inicio | Tamaño | MD5 | SHA-1 | SHA-256 | Resultado |
|---|---|---|---|---|---|---|
| Maestra `D:\P03\maestra\traidor.img` | 01:40:09 | 53.687.091.200 B | `dfdfba2231e3fa409676b1b737474288` OK | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` OK | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` OK | **INTACTA** |
| Copia `D:\P03\trabajo\traidor-trabajo-LuisMiguelGomila.img` | 02:03:05 | 53.687.091.200 B | `dfdfba2231e3fa409676b1b737474288` OK | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` OK | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` OK | **INTACTA** |

- Fin: 02:26:52 (+01:00).
- **Qué salió:** en los dos ficheros, los tres hashes son idénticos a los calculados el 04/12/2026 al comprobar la imagen y hacer la copia. El script vuelve a avisar en amarillo de que el MD5 y el SHA-256 difieren de los anotados por Alan; son las dos erratas ya explicadas en la sección 0, no un cambio.
- **Conclusión:** ni la maestra ni mi copia de trabajo han cambiado durante el análisis (del 04/12/2026 al 12/12/2026). La evidencia se ha preservado. Los cierres de las copias de los compañeros los recojo en el registro de custodia: Pablo el 11/12/2026, Gonzalo el 14/12/2026 y Natalia el 16/12/2026. Línea para el registro de custodia: cierre del custodio y de la copia de Luis Miguel Gomila Domínguez, 12/12/2026 de 01:40:09 a 02:26:52 (+01:00), hashes anteriores, resultado "coinciden con los de recepción".
- Captura: `p0-cierre-custodia-lmg.png`. En la captura el texto de los avisos amarillos del SHA-256 sale partido por el ancho de la ventana ("errata … entada"), pero se lee completo en el transcript.

  ![p0-cierre-custodia-lmg.png](../capturas/luismi/p0-cierre-custodia-lmg.png)


---

## Anexo A · Índice de capturas

El SHA-256 de cada captura se calculó con PowerShell `Get-FileHash` sobre los ficheros de `capturas/luismi/` el 12/12/2026, después del cierre de custodia.

| Captura | Pregunta | Qué prueba | SHA-256 |
|---|---|---|---|
| [`p1-hash-maestra-lmg.png`](../capturas/luismi/p1-hash-maestra-lmg.png) | Custodia / P1 | Hashes de la maestra frente a los de Alan (SHA-1 OK; MD5 y SHA-256 con erratas) | `8c5490f39fe88d53e6bc74b7656e409cb426438d2a5cfdbfb1bc7ad5e870ea5d` |
| [`p0-hash-copia-lmg.png`](../capturas/luismi/p0-hash-copia-lmg.png) | Custodia / P1 | Maestra en solo lectura y copia idéntica en los tres hashes | `3cca6298b29a405d745ebfad385dab7600e5d8b27490b8d5f279e128e89f6ded` |
| [`p0-autopsy-version-lmg.png`](../capturas/luismi/p0-autopsy-version-lmg.png) | Preparación | Autopsy 4.23.1 | `682111c57c1e30ad0ba95568c606773a05ae0a1748f8c30aeb0c59cc33c9523a` |
| [`p0-autopsy-opciones-zona-lmg.png`](../capturas/luismi/p0-autopsy-opciones-zona-lmg.png) | Preparación | Vista configurada en Europe/Madrid | `d40891f62eee375fc3d052e9163a527315c866082f45a2eb8a79fa4cf1250eda` |
| [`p0-autopsy-fuente-lmg.png`](../capturas/luismi/p0-autopsy-fuente-lmg.png) | Preparación | Fuente añadida con zona y hashes | `af7a8a9ff1f5f85d9de60a4b54b53a31bef7a976234eec755066b737a1ef3c03` |
| [`p0-autopsy-modulos-lmg.png`](../capturas/luismi/p0-autopsy-modulos-lmg.png) | Preparación | Módulos de ingesta activados | `3caffef458cf66e5573c8423baf23f29822610de69f52df060d8954bfd6ecb70` |
| [`p0-autopsy-ingesta-fin-lmg.png`](../capturas/luismi/p0-autopsy-ingesta-fin-lmg.png) | Preparación | Ingest History: inicio, fin y estado Completed | `99cbd9912150bebe54c845269df1e9397e7d8ec013310dc5cd7c569124a07a83` |
| [`p0-ingesta-hora-fin-lmg.png`](../capturas/luismi/p0-ingesta-hora-fin-lmg.png) | Preparación | Hora de fin de la ingesta | `7b451077301e0998b5b332f48a40da350057c901da775623171cdadb33c7685f` |
| [`p0-registro-valor-select-lmg.png`](../capturas/luismi/p0-registro-valor-select-lmg.png) | Zona horaria | Select\Current = 1 (ControlSet001) | `88a4336f1bb7835987652cb59baef08aa050b3b6eeef8d2850f31f19b51e170c` |
| [`p0-registro-zona-horaria-lmg.png`](../capturas/luismi/p0-registro-zona-horaria-lmg.png) | Zona horaria | TimeZoneInformation: Romance Standard Time | `a797d1e27829aef968d95b235f556f32316bf0ab629de357bc783de7e20b6309` |
| [`p1-autopsy-integridad-lmg.png`](../capturas/luismi/p1-autopsy-integridad-lmg.png) | P1 | Data Source Integrity "verified" | `cdd104a492cc9c0bfd811d6ca304a436cd8e870466499420958036f3126a8ec6` |
| [`p2-usuario-sam-lmg.png`](../capturas/luismi/p2-usuario-sam-lmg.png) | P2 | OS Accounts: cuenta richard, RID 1001 | `1308b482fbf9a45ebc25405050ca24e130c5983c845960b693e6a637bbef1467` |
| [`p2-sam-exportado-hash-lmg.png`](../capturas/luismi/p2-sam-exportado-hash-lmg.png) | P2 | Hashes de SAM, SAM.LOG1 y SAM.LOG2 exportados | `662f17c9c7a5e75e569bde9007bbc6e35bce3c42f3cd42b47a8080b1ed8086eb` |
| [`p2-sam-registry-explorer-lmg.png`](../capturas/luismi/p2-sam-registry-explorer-lmg.png) | P2 | Creación, último inicio de sesión y número de inicios | `3fa539b9fcfdeaa264b6d0b5eec92b0cd621dd6d6a4909dbd77bf7335262cc74` |
| [`p2-ntuser-metadata-lmg.png`](../capturas/luismi/p2-ntuser-metadata-lmg.png) | P2 | MACB, tamaño y hash de NTUSER.DAT | `b37cdf701d5f244015946063a0b414c77edc435c903ef3f88890cb10649d79c7` |
| [`p2-profilelist-lmg.png`](../capturas/luismi/p2-profilelist-lmg.png) | P2 | LocalProfileLoadTime y UnloadTime | `b6f549676f0df9f0191a4215bd23db5d7f294b8d55dc8afe51f5fc9d78df3582` |
| [`p3-sistema-autopsy-lmg.png`](../capturas/luismi/p3-sistema-autopsy-lmg.png) | P3 | Operating System Information: LADRONERA | `79cf3b853bca8a25d49534580160c14fcf5d34cd0a6e353530d599e4505ffe5d` |
| [`p3-currentversion-registro-lmg.png`](../capturas/luismi/p3-currentversion-registro-lmg.png) | P3 | Edición, 22H2, compilación 19045.2604, InstallDate | `a6ad3d78d0a00d26255520dd64bd89ff05e586702e95ae470cbf459069308fc3` |
| [`p3-computername-registro-lmg.png`](../capturas/luismi/p3-computername-registro-lmg.png) | P3 | ComputerName = LADRONERA | `fa549a43b9703f8bc6fc0815efc4e0770b8aec036396744bdb57d08d8c5f995a` |
| [`p4-usb-autopsy-lmg.png`](../capturas/luismi/p4-usb-autopsy-lmg.png) | P4 | USB Device Attached: Kingston y su número de serie | `99da493fe2313865da8cbaa717ae4c301e04225ac4e7d40956cb7fd38abe58e9` |
| [`p4-usbstor-registro-lmg.png`](../capturas/luismi/p4-usbstor-registro-lmg.png) | P4 | USBSTOR: Kingston DataTraveler 3.0 | `ac04f231c310fa38bd54f68d627744faa6797de89e3053ada8bfbf8af95fa921` |
| [`p4-usb-properties064-lmg.png`](../capturas/luismi/p4-usb-properties064-lmg.png) | P4 | Primera instalación (20/02 21:09:49) | `db457922c96d2cbaad9ab475703d06a1155a3b3d19041feba51b1def69520926` |
| [`p4-usb-properties065-lmg.png`](../capturas/luismi/p4-usb-properties065-lmg.png) | P4 | Última instalación | `5ba5782cf6728dad656962b23e60c4f138af7c8de72feaa7371a8bd4081107e4` |
| [`p4-usb-properties066-lmg.png`](../capturas/luismi/p4-usb-properties066-lmg.png) | P4 | Última conexión (22/02 01:27:42) | `a946f6cb7ab7f93fe0befdcfaaf9f3d40042c77478bed4163ade49ebdc7ec112` |
| [`p4-usb-properties067-lmg.png`](../capturas/luismi/p4-usb-properties067-lmg.png) | P4 | Desconexión no registrada | `66a5af66029f5cffed224966a2ac77965802370090eb62a814a7b1410c731846` |
| [`p4-mounteddevices-lmg.png`](../capturas/luismi/p4-mounteddevices-lmg.png) | P4 | E: = Kingston con ese número de serie | `f2732203dc7cb07d435a9bd74cfc116316675180dc38f2a77170ef474342bf38` |
| [`p4-mountpoints2-lmg.png`](../capturas/luismi/p4-mountpoints2-lmg.png) | P4 | Montada en la sesión de richard | `737151f9cbc7e3dddf7fb1a39bd83b2b76c318c297090eeae90a1f0c09ceda79` |
| [`p4-recentdocs-usb-lmg.png`](../capturas/luismi/p4-recentdocs-usb-lmg.png) | P4 | LNK con destino E: | `7b698eecb15cf2b56a89b75030416ad23839e06630bb35774f83340a93306ffc` |
| [`p4-shellbags-usb-lmg.png`](../capturas/luismi/p4-shellbags-usb-lmg.png) | P4 | Carpetas de E:\social-query-2.0 navegadas | `b5e05dc11c7413f33801cfb65c5134b868ab84b1c900a79ab58e62ab6785d0fe` |
| [`p4-lnk-socialqueryview-lmg.png`](../capturas/luismi/p4-lnk-socialqueryview-lmg.png) | P4 | MACB y hash de social-query-view.lnk | `9b39b126c202558af2b44a57d7b65ab909486416e29109004acc2e00076fd3bc` |
| [`p4-lnk-socialquery7z-lmg.png`](../capturas/luismi/p4-lnk-socialquery7z-lmg.png) | P4 | MACB y hash de social-query.lnk (E:\social-query.7z) | `d7ca01296798f3bde925bab1a246c164c33f2029770af6979969812b63386b69` |
| [`p4-lnk-mantemento-lmg.png`](../capturas/luismi/p4-lnk-mantemento-lmg.png) | P4 | Etiqueta del volumen "Mantemento" | `296840f10574dca8d5d7072d5ce77eb1a617b96bf4cbda54e2526018d13871fa` |
| [`p5-futbol-21feb-lmg.png`](../capturas/luismi/p5-futbol-21feb-lmg.png) | P5 | Fútbol el 21/02 desde las 14:11 | `13745bd8d5d0bb4e635c0a9d797ca2c475c55a96594816d6eb87512ba6c746e8` |
| [`p5-futbol-playlist-21feb-lmg.png`](../capturas/luismi/p5-futbol-playlist-21feb-lmg.png) | P5 | Entrevistas del Barça hasta las 17:57 | `1b6b956a445fb3eb1b827e568a8fb9d3e3a0580aedb51f9f9ae6ac8739c43b38` |
| [`p5-rock-22feb-lmg.png`](../capturas/luismi/p5-rock-22feb-lmg.png) | P5 | Rock el 22/02 desde las 15:11 | `6b946ca2eee8dbd3470b15c9d4002add28ff1d815828b65ad317a55351a82cd9` |
| [`p5-pelicula-web-lmg.png`](../capturas/luismi/p5-pelicula-web-lmg.png) | P5 | "Trabajo basura" en streaming (Firefox) | `abf5d153008228711bdcd8d3f01718d5eb22b73a6e5fd66c81bed80d353020cf` |
| [`p5-descarga-vlc-lmg.png`](../capturas/luismi/p5-descarga-vlc-lmg.png) | P5 | Descarga de VLC a las 15:34:19 | `27e78a83eaaae48c3ca46acf487f3ddda3ce4717b8aff599e8060aee675606c6` |
| [`p5-prefetch-vlc-lmg.png`](../capturas/luismi/p5-prefetch-vlc-lmg.png) | P5 | Prefetch: instalación a las 15:34:35 y uso a las 17:24:57 | `d5b3b7a51c1a7525acd1703f86fb4f2c25905fc2f8f69392279e00e57a57cf18` |
| [`p5-srum-firefox-lmg.png`](../capturas/luismi/p5-srum-firefox-lmg.png) | P5 | Firefox: 73,7 MB recibidos el 22/02 a las 15:55 | `6403b9feea348cdc103c64651f8e51ef6a2f6f56346e56c6b8dd7508ed707198` |
| [`p5-srum-opera-lmg.png`](../capturas/luismi/p5-srum-opera-lmg.png) | P5 | Opera: unos 400 MB/h el 21/02 por la tarde | `9db266d1c5927ac537bdfcc73a7864e019adbdd9e715cc3ee7420d3d319a7f3a` |
| [`p5-videos-sistema-lmg.png`](../capturas/luismi/p5-videos-sistema-lmg.png) | P5 | Sin vídeos en el perfil de Richard | `01128397038b61a383b0fce86de0bc042de916e01c04445d83dc86fe71988fe8` |
| [`p6-vueling-busqueda-lmg.png`](../capturas/luismi/p6-vueling-busqueda-lmg.png) | P6 | Búsqueda VGO -> LPA para el 1/03/2023 | `1d552fe6ad1cc886ef454b0cbd5b881c2a9b1ac3eb18edf0b73f2cc99a9f4e69` |
| [`p6-edreams-lmg.png`](../capturas/luismi/p6-edreams-lmg.png) | P6 | eDreams VGO -> LPA del 11 al 18/03/2023 | `b634f6731b3b07d7d4723a5418e4e3ff85355f0532b67c770b80885e0436e31f` |
| [`p6-vueling-pasajero-lmg.png`](../capturas/luismi/p6-vueling-pasajero-lmg.png) | P6 | Pantalla de datos del pasajero a las 01:36:23 | `555c596d127126fbdd7c93906f43945070d72ef2ead3d4490546e40e4122d22a` |
| [`p6-opera-tabs-metadata-lmg.png`](../capturas/luismi/p6-opera-tabs-metadata-lmg.png) | P6 | MACB y hash de Tabs_13321547579302362 | `b0009d153c042673367a760770a3b84d6cf197d60a7f1c5c4140c0b640ab92d9` |
| [`p6-opera-tabs-laspalmas-lmg.png`](../capturas/luismi/p6-opera-tabs-laspalmas-lmg.png) | P6 | Hoteles en Las Palmas en la sesión de Opera | `2ecd5868115a371d010aa2ba2c773197a686395ab8219ecddabf054f88b11867` |
| [`p7-run-ntuser-lmg.png`](../capturas/luismi/p7-run-ntuser-lmg.png) | P7 | Clave HKCU Run con "Opera Stable" | `e9398811e14a2275a6400a7c84502524fbcbb979904de796ac1893e1148a37fd` |
| [`p7-run-opera-valor-lmg.png`](../capturas/luismi/p7-run-opera-valor-lmg.png) | P7 | Valor completo: launcher.exe de Opera | `9c19123b016a2ce0b233aac647afc8cd1cf46eaa35e3343d1542eee65139c36a` |
| [`p7-startupapproved-lmg.png`](../capturas/luismi/p7-startupapproved-lmg.png) | P7 | StartupApproved\Run vacío | `bc65cff8568f805ec0d23cff19974a02f93477b2f38205a4b4def54b0a9783e2` |
| [`p7-startup-carpeta-lmg.png`](../capturas/luismi/p7-startup-carpeta-lmg.png) | P7 | Carpeta Startup sin accesos directos | `240d5a6caa7838533c2e331499d2d621a034fd6809cbcb486916810b83dac796` |
| [`p8-correo-negociacion-lmg.png`](../capturas/luismi/p8-correo-negociacion-lmg.png) | P8 | 20/02 20:53:11, negociación con Tom | `0687dd94e05df5977b4893ee37888876bea866abedd2f591f36e081086dd8f83` |
| [`p8-correo-cambios-lmg.png`](../capturas/luismi/p8-correo-cambios-lmg.png) | P8 | 22/02 00:58:55, ofrece una muestra | `6a7bf78bffba2f9dfad2eb05dc41c3e21d2eeeb25f8b5438af145f6a89df5f47` |
| [`p8-correo-tom-envia-muestra-lmg.png`](../capturas/luismi/p8-correo-tom-envia-muestra-lmg.png) | P8 | 01:01:19, Tom pide la muestra | `c86d90dbc2df7434ff608be57cc286abb8f9a383218bf83c3c94c6b0e5559b11` |
| [`p8-correo-muestra-adjuntos-lmg.png`](../capturas/luismi/p8-correo-muestra-adjuntos-lmg.png) | P8 | 01:06:44, envío con los 4 pom.xml | `fecc4117709d03de0036e7924dfb6fe0c8612d2cccb5483ba07cb9e9b716b3db` |
| [`p8-adjunto-pomxml-metadata-lmg.png`](../capturas/luismi/p8-adjunto-pomxml-metadata-lmg.png) | P8 | Ruta y hash del pom.xml padre (coincide con la exportación) | `e8ae68f1f1d311b0c7bca3435dd982fee9d514d67bac2bb0c4aaaf285ae29386` |
| [`p8-correo-tom-100k-lmg.png`](../capturas/luismi/p8-correo-tom-100k-lmg.png) | P8 | 01:22:41, hasta 100K en bitcoin | `205fe7dff3baaec8825939791c4ba08625751ae83ac9d63bedc5e48293eae0a1` |
| [`p8-correo-material-enlace-lmg.png`](../capturas/luismi/p8-correo-material-enlace-lmg.png) | P8 | 15:06:09, enlace de Drive protegido | `05deedbf658a273dae10f148a4ffd07cfc8e45fb64e0dcf39127e917bb397e24` |
| [`p8-correo-tom-hecho-lmg.png`](../capturas/luismi/p8-correo-tom-hecho-lmg.png) | P8 | 15:08:59, Tom pide la contraseña | `460aa88ea79ab0e8f11e1a5f64841ab54bd8215161de01abd12f518b15e5e77e` |
| [`p8-correo-contrasena-lmg.png`](../capturas/luismi/p8-correo-contrasena-lmg.png) | P8 | 15:10:23, envía la contraseña | `5c306ca561010931599188d0c46acad4a63b03fbb955b4b5d0ecf76814b9c840` |
| [`p8-thunderbird-prefs-usb-lmg.png`](../capturas/luismi/p8-thunderbird-prefs-usb-lmg.png) | P8 | Adjuntos tomados de E:\social-query-2.0 | `c2b421abbdb16efb25932d0835f17f072f023aab43adf2c85ad759603cf70d3a` |
| [`p8-drive-login-lmg.png`](../capturas/luismi/p8-drive-login-lmg.png) | P8 | Inicio de sesión en Google Drive a las 01:24 | `cc1aeef4e685e6727e7f053c204fee733b65988492a85df69e3827bc924e7d8f` |
| [`p8-autofill-cuenta-lmg.png`](../capturas/luismi/p8-autofill-cuenta-lmg.png) | P8 | Cuenta usada en Google a las 01:24:47 | `928981c7b791d93eeaa7ea07e3892e65e68c7e9b32c259d3905ab4004223e835` |
| [`p8-opera-drive-subido-lmg.png`](../capturas/luismi/p8-opera-drive-subido-lmg.png) | P8 | "social-query.7z lo has subido hoy" | `e81dd9a702ec495a85aaddf63d9879d3283058267b7941ae9befc2da9da5c660` |
| [`p8-drive-compartir-lmg.png`](../capturas/luismi/p8-drive-compartir-lmg.png) | P8 | Compartir en Drive el mismo id a las 15:01 | `2635c42b9e5322c1de038c9e09ffebed8fa71d483c69c8960a3f4c50aa461d5f` |
| [`p8-busqueda-bitcoin-lmg.png`](../capturas/luismi/p8-busqueda-bitcoin-lmg.png) | P8 | Búsquedas de monedero bitcoin | `e0bc5152ce59fa4b9c3c6c5930624372760f0b9ca9bc2e8a5f60a1a8cd753fe7` |
| [`p0-cierre-custodia-lmg.png`](../capturas/luismi/p0-cierre-custodia-lmg.png) | Custodia | Hashes finales de la maestra y de la copia | `960763df7b172354e98091499a76c4ed9214a4eb4f707ff4edd25984b5be887c` |

## Anexo B · Ficheros exportados durante el análisis (no se suben al repositorio)

Contienen datos ajenos al encargo o son parte de la evidencia. Solo dejo constancia de qué revisé, con su hash, para que se pueda comprobar que no han cambiado.

| Fichero | Hora | Qué es | Tamaño | MD5 | SHA-256 |
|---|---|---|---|---|---|
| `SAM` | 11/12 19:34 | Hive SAM extraída de la imagen | | | `a8ac7a03b32c286bac33a8e943a90b599fd2fc08d97f940a13bdcc9dde058795` |
| `SAM.LOG1` | 11/12 19:34 | Log de transacciones de la SAM | | | `5ce4fcf1bffa9a32d7bca9fd12a329f65ab728702f81024ec94e05eca549f11c` |
| `SAM.LOG2` | 11/12 19:34 | Log de transacciones de la SAM | | | `1affde2fb716e6aa6991c20f725856f2de4c4c8ca5f6411dc2a4c698ef2e3b99` |
| `User_accounts_Values_Export_20261211194759.xlsx` | 11/12 19:48 | Registry Explorer, SAM\...\Users | 6.940 | `5ddeaaa7ad8a46277c244fb65b2cf7b8` | `d4dfcf5b52352f81422fc6d54db484acb6b3adc5ff121d9ee54dc45ae7ba0079` |
| `Results_20261211072018_CUENTAS.csv` | 11/12 19:28 | OS Accounts | 1.048 | `6ee3f17c5d1e1c004f59178b797997fe` | `ccae74064ba4b245f8cfcfd6f1b832630973cc3e28c68e2dada3e7ea49784dda` |
| `USB_Device_Attached_20261211082703.csv` | 11/12 20:27 | USB Device Attached | 447 | `146a0f2c1c32f965d709fed7cf2c949d` | `bf71cbc4bce862a4cda22ad223f174bc61cfdf48a07aa055bf2f1ba7b869d0b3` |
| `Recent_Documents_20261211091327.csv` | 11/12 21:13 | Recent Documents | 6.769 | `0e2163236577bf7e7d3e1755762aee72` | `e815f2dd6e6ea390e73011e87027a60b4f4b6a71c46c194391114ab790129de8` |
| `Shell_Bags_20261211091345.csv` | 11/12 21:14 | Shell Bags | 17.475 | `64907bb3b93b58566a38b09e2d68de8b` | `49d97b7ca172c1dee91a980f5d4e611e4357b39aff3ebf5af8e00e6952742a57` |
| `Web_History_20261211092846.csv` | 11/12 21:28 | Web History (496) | 200.264 | `ff3ce83dfe49603cf3f208a0a0616434` | `7d6fddd4f3a163668fb6272f473d4d4f0a915690eb8c21d7e6f838bbccce33b6` |
| `Web_Downloads_20261211092855.csv` | 11/12 21:28 | Web Downloads | 30.034 | `dd5ccee177d40340c8451038c414dda2` | `666ae8a76fa7612ae2814246e248a0b8304bbb5951c6d35e8ea2b6009501fdd5` |
| `Web_Bookmarks_20261211092905.csv` | 11/12 21:29 | Web Bookmarks | 3.043 | `4704cedaa49abf7b3259fb37ad7f3474` | `67475a5a979f9677d2095e086a63716c1d91b09b3a7ccbdca15abbd3b2a688ba` |
| `Run_Programs_20261211105817.csv` | 11/12 23:02 | Run Programs (incompleto: 1.976 de 2.804 filas) | 349.306 | `6e9181f1067e99be08fe62e0393fe361` | `3fa60bf609faa3baf410a17e6412f65f1a561d09cab219fa02f732cb281e9fe5` |
| `Videos_20261211110202.csv` | 11/12 23:02 | File Types -> Videos | 8.371 | `8b3b26aae698f87c1473ef4ae1f8f296` | `652bf3d92e987b9b6a267e1860853e4cc5b4f9bf1b79434c40830ce0a98617cd` |
| `Web_Search_20261211111845.csv` | 11/12 23:19 | Web Search | 9.002 | `f621538c281e81bed2d88c250b8789f0` | `0ebb0d1506f7e10211fa6daf36bc4127abb1a8d569646c699a30f03e618c1a25` |
| `Web_Form_Autofill_20261211111908.csv` | 11/12 23:19 | Web Form Autofill | 562 | `97a225856eee93f1eacb9e592791563e` | `1afa7cac85f5ba103d0939a9e3e0fd5013e3ca574d07022519f9f543a503138d` |
| `RESULTS_VUELING.csv` | 11/12 23:32 | Keyword "vueling" | 136.704 | `b5338d5f4178896ec64c64cfb1938c30` | `f754c9c78a0a5279d6b1c37de387cfbe5c2bbf3c89ca827cb2276e384bc56737` |
| `RESULTS_LAS_PALMAS.csv` | 11/12 23:32 | Keyword "Las Palmas" | 24.782 | `6d6641e7e1be2062d2bca81c8beeb4f3` | `d4ead7cf886187d906fa8b0bb22864232426074dfa61f29f7106b3276b817c57` |
| `RESULTS_LOCALIZADOR.csv` | 11/12 23:32 | Keyword "localizador" | 34.824 | `7ac3aaec0112bf2ca8471894a55219c1` | `5eba6f03826b8856aaab1d80bb5beb284efeefc2a1948b471ea5a3d81a42988b` |
| `TSK_EMAIL_MSG_20261212120545.csv` | 12/12 00:05 | E-Mail Messages, nodo raíz (solo los nombres de las carpetas) | 21 | `ae01a56f3ff33da6d228411320070d31` | `56aac40cd29cdf17572594a0c77a120d22de423c12a70d9a1c12398ec60627ea` |
| `RESULTS_PALOMITAS.csv` | 12/12 00:15 | Keyword "Palomitas" | 5.712 | `417fa80e7337b1b75494b12685470148` | `19cb21c9ff0e00fd9f150d25d7a8afb8449f4dbf13197a42e3092f5d06e52d37` |
| `RESULTS_socialquery.csv` | 12/12 00:17 | Keyword "social-query" | 47.156 | `870770a72fac208d11d87fe88a1d4b48` | `229e8a41b84162340b13e34c926fb1f3af15ebf7893ae57d200a63d88d3b8d80` |
| `Gmail_Enviados_20261212122120.csv` | 12/12 00:21 | [Gmail]/Enviados (11) | 4.382 | `eaef98c7223e1885e172e436b10f4f09` | `a7433d1f2810c6c9d8c5deb56cf8daec1ff09c19f1cd5ab3a7099fd8fc4a3aa9` |
| `Default_Default_20261212122138.csv` | 12/12 00:21 | Default/Default (44) | 17.579 | `4793df84438ea312cf501eece8a301f7` | `169113b16d767f4573ea071e7c5307791657c11938c8d832b78fdc5e3191a1ee` |
| `961002-pom.xml` | 12/12 00:44 | Adjunto: social-query-model | 2.576 | `c630071c36725d7789b45dfc2d0768a7` | `85bc081a9c69ab235ec4072fbae72c7a348a0a8f7139a08eab03b073f9b12712` |
| `961003-pom.xml` | 12/12 00:44 | Adjunto: POM padre social-query 2.0 | 18.538 | `282df97f407be26a39b574c1a908c2a4` | `1b1c0b74e2b9ef7375ad7d05e70d245f02b5a1250c004bb54378dbfb00e33541` |
| `961004-pom.xml` | 12/12 00:44 | Adjunto: social-query-controller | 1.320 | `7e3299f5325c3cbb1b5b3776716e5116` | `63844b87560be27d7259ef0c484650e0788db22218a14b74800baa1703c4799e` |
| `961005-pom.xml` | 12/12 00:44 | Adjunto: social-query-view | 905 | `d174c59f6048dc03480fa600d22f85c4` | `1c38d23eabf463cad9cc88b16bd3cf0a7b053d9503d2b99a6014f181639b10e7` |

## Resumen de respuestas

| # | Respuesta corta | Fuentes principales |
|---|---|---|
| 1 | Imagen íntegra. SHA-1 idéntico; MD5 y SHA-256 de Alan con una errata cada uno | Get-FileHash + Data Source Integrity |
| 2 | Cuenta `richard` (RID 1001, Administradores). Último inicio de sesión: 22/02/2023 14:55:18 CET | SAM + ProfileList + NTUSER.DAT |
| 3 | LADRONERA, Windows 10 Pro Education N 22H2 (10.0.19045.2604), 64 bits | OS Information + SOFTWARE + SYSTEM |
| 4 | Kingston DataTraveler 3.0, serie 002618525C8EF0B0E87D2853, "Mantemento", E:. Del 20/02 21:09:49 al 22/02 01:27:42 CET | USBSTOR + MountedDevices + MountPoints2 + LNK |
| 5 | Sí: fútbol (21/02 14:11-17:57), rock (22/02 15:11-18:00) y película en streaming (22/02 15:29), con VLC instalado a las 15:34 | Web History + SRUM + Prefetch |
| 6 | Viaje a Las Palmas de Gran Canaria en avión (Vueling desde Vigo) para el 1/03/2023; no consta reserva | Web History + sesión de Opera |
| 7 | Opera, desde HKCU\...\Run "Opera Stable" | NTUSER.DAT + SRUM + sesión de Opera |
| 8 | Sí: la muestra de Social Query (4 pom.xml desde el USB) y un enlace de Drive protegido con su contraseña a "Tom", a cambio de hasta 100K en bitcoin | mbox de Thunderbird + prefs.js + Web History + sesión de Opera |
