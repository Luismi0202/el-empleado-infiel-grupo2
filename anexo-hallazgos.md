# Anexo de hallazgos · Grupo 2

**Caso:** InnovaTech Solutions · Ref. ITS-P03 · "El empleado infiel"

En este anexo hay **una ficha por cada hallazgo** que usamos en el [informe](informe.md). El informe cita cada hallazgo por su código (H-01, H-02...). Cada ficha tiene:

- **Pregunta:** a cuál de las ocho preguntas del cliente responde.
- **Encontrado por:** qué integrantes lo encontraron. Debajo de la ficha están **las capturas de cada uno**, así se ve quién lo ha probado y con su propio caso de Autopsy.
- **Ruta:** dónde está el vestigio dentro de la imagen.
- **Contenido:** qué hay y qué nos dice.
- **Fechas (MACB):** M = modificado, A = último acceso, C = cambio de metadatos, B = creado. Si es una clave del registro, solo tiene una fecha: la última vez que se escribió.
- **Tamaño y hash:** solo si es un fichero.

## Antes de leer

**Siglas de los integrantes:**

| Siglas | Integrante | Caso de Autopsy | Carpeta de capturas |
|---|---|---|---|
| **LMGD** | Luis Miguel Gomila Domínguez (custodio) | `AFI-LuisMiguelGomila-P03` | [`capturas/luismi/`](capturas/luismi/) |
| **POR** | Pablo Ostenero Reyes | `AFI-PabloOstenero-P03` | [`capturas/pablo/`](capturas/pablo/) |
| **NAP** | Natalia Alejo Pérez | `AFI-NataliaAlejo-P03` | [`capturas/natalia/`](capturas/natalia/) |
| **GGV** | Gonzalo García Vega | `AFI-GonzaloGarciaVega-P03` | [`capturas/capturas_gonzalo/`](capturas/capturas_gonzalo/) |

Si un hallazgo lo encontraron los cuatro, pone **Todos**.

- **Zona horaria:** todas las horas están en **hora de Madrid, CET (UTC+1)**, la zona del propio portátil (H-02). El visor de registro de Autopsy da las horas de las claves en UTC: ya están pasadas a CET (+1 h).
- **Rutas:** cada ficha da dos rutas del mismo artefacto:
  - **Ruta en Autopsy:** dónde se encuentra dentro de la imagen. En Autopsy se llega por **Data Sources → (fuente de datos del integrante) → `vol_vol3` → ...**. `vol_vol3` es la partición de Windows del portátil.
  - **Ruta en Windows:** dónde estaba en el portátil de Richard. `vol_vol3` es su unidad **`C:`**; por ejemplo, `vol_vol3/Users/Richard/NTUSER.DAT` es `C:\Users\Richard\NTUSER.DAT`.
  - Si es una **clave del registro**, la flecha (→) separa el fichero del registro (`SYSTEM`, `SOFTWARE`, `SAM` o `NTUSER.DAT`) de la clave que hay dentro. En Windows esas claves se ven como `HKLM\SYSTEM\...`, `HKLM\SOFTWARE\...`, `HKLM\SAM\...` y, las del `NTUSER.DAT` de Richard, como `HKCU\...`.
  - La **fuente de datos** tiene un nombre distinto en el caso de cada integrante (es el nombre de su copia de trabajo):

    | Integrante | Fuente de datos en Autopsy | Ruta completa en Autopsy |
    |---|---|---|
    | LMGD | `traidor-trabajo-LuisMiguelGomila.img` | `/img_traidor-trabajo-LuisMiguelGomila.img/vol_vol3/...` |
    | POR | `traidor.img` | `/img_traidor.img/vol_vol3/...` |
    | NAP | `traidor.img` | `/img_traidor.img/vol_vol3/...` |
    | GGV | `traidor.img_1` | `traidor.img_1` → `vol_vol3/...` |
- **Datos privados:** lo que no tiene que ver con el encargo no se describe y en las capturas está difuminado. Aquí no se escriben la cifra del sueldo, la contraseña, el enlace de Google Drive ni la dirección bitcoin.

## Índice

| Ficha | Hallazgo | Pregunta | Encontrado por |
|---|---|---|---|
| [H-01](#h-01) | La imagen es íntegra | P1 | Todos |
| [H-02](#h-02) | Zona horaria del equipo | Preparación | Todos |
| [H-03](#h-03) | La cuenta de Richard es `richard` | P2 | Todos |
| [H-04](#h-04) | Último inicio de sesión en la SAM | P2 | Todos |
| [H-05](#h-05) | Perfil de Richard (`NTUSER.DAT`) | P2 | Todos |
| [H-06](#h-06) | Entrada y salida del perfil (ProfileList) | P2 | LMGD, POR |
| [H-07](#h-07) | Inicios de sesión en el registro de eventos | P2 / P7 | NAP, GGV |
| [H-08](#h-08) | Nombre del equipo: LADRONERA | P3 | Todos |
| [H-09](#h-09) | Windows 10 Pro Education N 22H2 | P3 | Todos |
| [H-10](#h-10) | Memoria USB Kingston conectada | P4 | Todos |
| [H-11](#h-11) | El USB se montó como E: en la sesión de Richard | P4 | Todos |
| [H-12](#h-12) | Nombre del USB: "Mantemento" | P4 | Todos |
| [H-13](#h-13) | Carpeta del proyecto Social Query en el USB | P4 / P8 | LMGD, POR, NAP |
| [H-14](#h-14) | Comprimido `E:\social-query.7z` | P4 / P8 | Todos |
| [H-15](#h-15) | Fútbol en horario de trabajo (21/02) | P5 | Todos |
| [H-16](#h-16) | Fútbol en horario de trabajo (22/02) | P5 | GGV |
| [H-17](#h-17) | Rock en horario de trabajo | P5 | Todos |
| [H-18](#h-18) | Película en horario de trabajo | P5 | Todos |
| [H-19](#h-19) | Descarga de VLC | P5 | LMGD, POR, NAP |
| [H-20](#h-20) | Instalación y uso de VLC (Prefetch) | P5 | LMGD, NAP |
| [H-21](#h-21) | Datos gastados por Firefox y Opera (SRUM) | P5 | LMGD |
| [H-22](#h-22) | No hay películas guardadas en el disco | P5 | LMGD |
| [H-23](#h-23) | Búsqueda de vuelos Vigo → Las Palmas | P6 | Todos |
| [H-24](#h-24) | Pestañas del viaje guardadas en Opera | P6 | LMGD, POR, GGV |
| [H-25](#h-25) | Correos "Me las piro" | P6 | NAP, GGV |
| [H-26](#h-26) | Opera en la clave Run | P7 | Todos |
| [H-27](#h-27) | Opera no está desactivado y no hay otros inicios | P7 | Todos |
| [H-28](#h-28) | Opera se ejecutaba en cada sesión | P7 | POR, NAP, GGV |
| [H-29](#h-29) | Correos del 20/02: negociación con "Tom" | P8 | LMGD, NAP, GGV |
| [H-30](#h-30) | Correos "Cambios": Richard ofrece una muestra | P8 | LMGD, NAP, GGV |
| [H-31](#h-31) | Envío de la muestra: 4 `pom.xml` de Social Query | P8 | Todos |
| [H-32](#h-32) | Los adjuntos salieron del USB (`prefs.js`) | P8 | LMGD |
| [H-33](#h-33) | Oferta de Tom: hasta 100K en bitcoin | P8 | LMGD, POR, NAP |
| [H-34](#h-34) | Entrada en Google Drive | P8 | LMGD, NAP |
| [H-35](#h-35) | `social-query.7z` subido a Google Drive | P8 | LMGD |
| [H-36](#h-36) | Fichero compartido en Google Drive | P8 | LMGD, POR |
| [H-37](#h-37) | Envío del enlace y de la contraseña | P8 | Todos |
| [H-38](#h-38) | Búsquedas de monedero bitcoin | P8 | LMGD, NAP, GGV |

---

## P1 · ¿La imagen es íntegra?

<a id="h-01"></a>
### H-01 · La imagen es íntegra

| | |
|---|---|
| **Pregunta** | P1 |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | La propia imagen: fuente de datos de cada integrante (ver "Antes de leer") |
| **Ruta en Windows** | No aplica: es la imagen del disco entero |
| **Contenido** | Los cuatro calculamos los tres hashes con PowerShell `Get-FileHash` y nos dan **lo mismo**. Frente a los de Alan, **el SHA-1 coincide** y el MD5 y el SHA-256 fallan **solo en un carácter** (ver tabla de abajo). Alan los apuntó **a mano**, y son caracteres que se confunden fácilmente al escribir (8 y 0; b y 6). Si la imagen hubiera cambiado, los tres hashes serían totalmente distintos, no solo un carácter. Son **erratas al apuntarlos a mano**. Lo confirman Autopsy (Data Source Integrity, LMGD y POR) y `certutil` (NAP). Al cerrar el análisis, todos repetimos los hashes y siguen iguales. |
| **Tamaño** | 53.687.091.200 bytes |
| **Hash** | MD5 `dfdfba2231e3fa409676b1b737474288` · SHA-1 `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` · SHA-256 `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` |

**Comparación con los hashes que apuntó Alan:**

| Hash | Dónde falla | Calculado por el grupo | Anotado por Alan | Resultado |
|---|---|---|---|---|
| MD5 | Penúltimo carácter (31 de 32) | `dfdfba2231e3fa409676b1b737474288` | `dfdfba2231e3fa409676b1b737474208` | Errata: un **8** escrito como **0** |
| SHA-1 | — | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | **Igual** |
| SHA-256 | Último carácter (64 de 64) | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d96` | Errata: una **b** escrita como **6** |

Un hash cambia por completo si cambia un solo bit de la imagen. Que solo falle un carácter, y que sea uno parecido a otro, indica un error al **copiar a mano** una cadena de 32 o 64 caracteres, no una imagen modificada. Por eso los hashes deben copiarse y pegarse desde la herramienta, no escribirse a mano.

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p1-hash-maestra-lmg.png" width="280"> <img src="capturas/luismi/p0-hash-copia-lmg.png" width="280"> <img src="capturas/luismi/p1-autopsy-integridad-lmg.png" width="280"> <img src="capturas/luismi/p0-cierre-custodia-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p0-hash-copia-por.png" width="280"> <img src="capturas/pablo/p1-autopsy-integridad-por.png" width="280"> <img src="capturas/pablo/p0-cierre-custodia-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p1-hashes-maestra-get-filehash-naa.png" width="280"> <img src="capturas/natalia/p1-sha256-maestra-certutil-naa.png" width="280"> <img src="capturas/natalia/p1-hashes-copia-trabajo-naa.png" width="280"> <img src="capturas/natalia/p1-hashes-cierre-copia-naa.png" width="280"> <img src="capturas/natalia/p1-hashes-cierre-maestra-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p1-hashes-referencia-actividad.png" width="280"> <img src="capturas/capturas_gonzalo/p0-hash-copia-md5.png" width="280"> <img src="capturas/capturas_gonzalo/p0-hash-copia-sha1.png" width="280"> <img src="capturas/capturas_gonzalo/p0-hash-copia-sha256.png" width="280"> <img src="capturas/capturas_gonzalo/cierre-custodia-recalculo-hashes.png" width="280"> |

---

## Preparación · Zona horaria

<a id="h-02"></a>
### H-02 · Zona horaria del equipo

| | |
|---|---|
| **Pregunta** | Preparación (para poner bien todas las horas) |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | `vol_vol3/Windows/System32/config/SYSTEM` → claves `Select` y `ControlSet001\Control\TimeZoneInformation` |
| **Ruta en Windows** | `C:\Windows\System32\config\SYSTEM` → `HKLM\SYSTEM\Select` y `HKLM\SYSTEM\ControlSet001\Control\TimeZoneInformation` |
| **Contenido** | `Select\Current = 1`: la configuración activa es ControlSet001. `TimeZoneKeyName = Romance Standard Time` y `Bias = -60`: **hora de Madrid, CET (UTC+1)** en invierno. |
| **Fechas** | Última escritura de la clave: 20/02/2023 19:27:25 CET |
| **Fichero SYSTEM** | 11.272.192 bytes · M 22/02/2023 23:00:00 · A 22/02/2023 23:00:00 · C 20/02/2023 19:26:47 · B 07/12/2019 10:03:44 · MD5 `03ae51ef17bee4f25106a0340cc63f15` · SHA-256 `24c2c01337a9f6b4101ff872c619b5a3534bce4eae97a61f376a072d3c307438` (captura de NAP en H-08) |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p0-registro-valor-select-lmg.png" width="280"> <img src="capturas/luismi/p0-registro-zona-horaria-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p0-registro-zona-horaria-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p0-controlset-actual-2-naa.png" width="280"> <img src="capturas/natalia/p0-zona-horaria-equipo-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p0-autopsy-zona-horaria.png" width="280"> |

---

## P2 · Usuario de Richard y último inicio de sesión

<a id="h-03"></a>
### H-03 · La cuenta de Richard es `richard`

| | |
|---|---|
| **Pregunta** | P2 |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | Nodo OS Accounts y `vol_vol3/Windows/System32/config/SAM` → claves `SAM\Domains\Account\Users` y `SAM\Domains\Account\Users\Names` |
| **Ruta en Windows** | `C:\Windows\System32\config\SAM` → `HKLM\SAM\SAM\Domains\Account\Users` y `HKLM\SAM\SAM\Domains\Account\Users\Names` |
| **Contenido** | Cuenta local **`richard`**, SID `S-1-5-21-1553725313-1940681398-2383738127-1001` (RID 1001), carpeta `C:\Users\Richard`, grupo Administradores. Es la única cuenta de usuario activa: las demás (Administrador, Invitado, defaultuser0...) están deshabilitadas. Se creó el **20/02/2023 a las 19:33:00** (Registry Explorer, LMGD; y clave `Names\Richard`, GGV). |
| **Fechas** | Clave `Names\Richard`: 20/02/2023 19:33:00 CET |
| **Fichero SAM** | 65.536 bytes · M 22/02/2023 22:58:05 · A 22/02/2023 23:00:00 · C 20/02/2023 19:26:45 · B 07/12/2019 10:03:44 · MD5 `b917d300b72f703c8514a84e97bfed8f` · SHA-256 `a8ac7a03b32c286bac33a8e943a90b599fd2fc08d97f940a13bdcc9dde058795` |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p2-usuario-sam-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p2-usuario-osaccount-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p2-cuenta-usuario-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p2-os-accounts-richard.png" width="280"> <img src="capturas/capturas_gonzalo/p2-sam-cuenta-richard.png" width="280"> |

<a id="h-04"></a>
### H-04 · Último inicio de sesión en la SAM

| | |
|---|---|
| **Pregunta** | P2 |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | `vol_vol3/Windows/System32/config/SAM` → clave `SAM\Domains\Account\Users\000003E9` (0x3E9 = 1001) |
| **Ruta en Windows** | `C:\Windows\System32\config\SAM` → `HKLM\SAM\SAM\Domains\Account\Users\000003E9` |
| **Contenido** | En el valor `F`, los bytes 8 a 15 (`6A 1C 1E 4C C5 46 D9 01`) guardan el último inicio de sesión: **22/02/2023 14:55:18 CET**. Registry Explorer (LMGD) da la misma hora y 16 inicios de sesión. La clave se escribió a esa misma hora, porque Windows la actualiza en cada inicio. |
| **Fechas** | Última escritura de `000003E9`: 22/02/2023 14:55:18 CET |
| **Tamaño y hash** | Los del fichero SAM (ver H-03) |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p2-sam-registry-explorer-lmg.png" width="280"> <img src="capturas/luismi/p2-sam-exportado-hash-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p2-sam-richard-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p2-sam-usuario-richard-naa.png" width="280"> <img src="capturas/natalia/p2-metadatos-sam-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p2-sam-richard-modificacion.png" width="280"> |

<a id="h-05"></a>
### H-05 · Perfil de Richard (`NTUSER.DAT`)

| | |
|---|---|
| **Pregunta** | P2 |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/NTUSER.DAT` |
| **Ruta en Windows** | `C:\Users\Richard\NTUSER.DAT` |
| **Contenido** | Es el registro personal del usuario. Se crea a la vez que la cuenta (19:33:01) y se guarda por última vez al **cerrar la sesión (22/02/2023 22:56:41)**. Su propietario es el SID que acaba en `-1001` (GGV). |
| **Fechas** | M 22/02/2023 22:56:41 · A 22/02/2023 22:56:41 · C 20/02/2023 19:33:01 · B 20/02/2023 19:33:01 (CET) |
| **Tamaño** | 1.310.720 bytes |
| **Hash** | MD5 `4956416f6dafb7bdeea2a0016a85920e` · SHA-256 `adfac101cc5d7877ea4788c6774c7e6fde747f58bd344f6433c20ee6c29c5202` |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p2-ntuser-metadata-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p2-ntuser-metadata-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p7-metadatos-ntuser-dat-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p2-perfil-richard-listado.png" width="280"> <img src="capturas/capturas_gonzalo/p2-metadata-sid-1001.png" width="280"> <img src="capturas/capturas_gonzalo/p2-metadata-mft-fechas.png" width="280"> |

<a id="h-06"></a>
### H-06 · Entrada y salida del perfil (ProfileList)

| | |
|---|---|
| **Pregunta** | P2 |
| **Encontrado por** | LMGD, POR |
| **Ruta en Autopsy** | `vol_vol3/Windows/System32/config/SOFTWARE` → clave `Microsoft\Windows NT\CurrentVersion\ProfileList\S-1-5-21-1553725313-1940681398-2383738127-1001` |
| **Ruta en Windows** | `C:\Windows\System32\config\SOFTWARE` → `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList\S-1-5-21-1553725313-1940681398-2383738127-1001` |
| **Contenido** | `ProfileImagePath = C:\Users\Richard`. `LocalProfileLoadTime` = **22/02/2023 14:55:18** (entrada, igual que la SAM). `LocalProfileUnloadTime` = **22/02/2023 22:56:41** (salida, igual que `NTUSER.DAT`). |
| **Fechas** | Última escritura de la clave: 22/02/2023 22:56:41 CET |
| **Tamaño y hash** | Fichero SOFTWARE: ver H-09 |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p2-profilelist-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p2-profilelist-por.png" width="280"> |

<a id="h-07"></a>
### H-07 · Inicios de sesión en el registro de eventos

| | |
|---|---|
| **Pregunta** | P2 (tercera fuente) y P7 |
| **Encontrado por** | NAP, GGV |
| **Ruta en Autopsy** | `vol_vol3/Windows/System32/winevt/Logs/Security.evtx` |
| **Ruta en Windows** | `C:\Windows\System32\winevt\Logs\Security.evtx` |
| **Contenido** | NAP extrajo el fichero y filtró los eventos **4624** (inicio de sesión) de `richard` con PowerShell `Get-WinEvent`. El último es el **22/02/2023 a las 14:55:18**, tipo 2 (en el propio equipo): igual que la SAM. La lista de inicios se usa también en H-28. GGV documentó los metadatos y el hash del fichero. |
| **Fechas** | M 22/02/2023 22:59:59 · A 22/02/2023 22:59:59 · C 22/02/2023 22:59:59 · B 20/02/2023 19:27:39 (CET) |
| **Tamaño** | 5.312.512 bytes |
| **Hash** | MD5 `ecea0732413eeab5efa922aa5953cb6f` · SHA-256 `cf4ddf6bcfec09488796f6b94dc8e187eab1689206764d65d4d37baabec60ab1` |

| Integrante | Capturas |
|---|---|
| NAP | <img src="capturas/natalia/p2-eventos-4624-richard-naa.png" width="280"> <img src="capturas/natalia/p2-metadatos-security-evtx-naa.png" width="280"> <img src="capturas/natalia/p7-logons-richard-4624-lista-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p2-security-evt.png" width="280"> |

---

## P3 · Nombre del equipo y sistema operativo

<a id="h-08"></a>
### H-08 · Nombre del equipo: LADRONERA

| | |
|---|---|
| **Pregunta** | P3 |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | Nodo Operating System Information y `vol_vol3/Windows/System32/config/SYSTEM` → clave `ControlSet001\Control\ComputerName\ComputerName` |
| **Ruta en Windows** | `C:\Windows\System32\config\SYSTEM` → `HKLM\SYSTEM\ControlSet001\Control\ComputerName\ComputerName` |
| **Contenido** | `ComputerName = LADRONERA`. Autopsy saca lo mismo, con arquitectura AMD64 (64 bits) y propietario Richard. |
| **Fechas** | Última escritura de la clave: 22/02/2023 14:53:33 CET (al arrancar) |
| **Tamaño y hash** | Fichero SYSTEM: ver H-02 |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p3-sistema-autopsy-lmg.png" width="280"> <img src="capturas/luismi/p3-computername-registro-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p3-sistema-autopsy-por.png" width="280"> <img src="capturas/pablo/p3-computername-registro-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p3-sistema-operativo-autopsy-naa.png" width="280"> <img src="capturas/natalia/p3-nombre-equipo-registro-naa.png" width="280"> <img src="capturas/natalia/p3-metadatos-system-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p3-equipo-so.png" width="280"> <img src="capturas/capturas_gonzalo/p3-system-computer-name.png" width="280"> |

<a id="h-09"></a>
### H-09 · Windows 10 Pro Education N 22H2

| | |
|---|---|
| **Pregunta** | P3 |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | `vol_vol3/Windows/System32/config/SOFTWARE` → clave `Microsoft\Windows NT\CurrentVersion` |
| **Ruta en Windows** | `C:\Windows\System32\config\SOFTWARE` → `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion` |
| **Contenido** | **Windows 10 Pro Education N**, versión **22H2** (`DisplayVersion`), compilación **19045.2604** (`CurrentBuild` + `UBR`). Propietario: Richard. **Instalado el 20/02/2023 a las 19:30:01** (`InstallDate` e `InstallTime`). `ReleaseId = 2009` es un valor antiguo que Windows ya no actualiza: vale `DisplayVersion`. |
| **Fechas** | Última escritura de la clave: 22/02/2023 22:58:20 CET |
| **Fichero SOFTWARE** | 72.351.744 bytes · M 22/02/2023 23:00:00 · A 22/02/2023 23:00:00 · C 20/02/2023 19:26:48 · B 07/12/2019 10:03:44 · MD5 `9600d7ab5a46cbecfb0f157be1522ca0` · SHA-256 `916bdc88020b29b4e3b822e4aba928b54e774832e738e06ac088406b2e9a331d` |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p3-currentversion-registro-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p3-currentversion-registro-por.png" width="280"> <img src="capturas/pablo/p3-currentversion2-registro-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p3-version-registro-naa.png" width="280"> <img src="capturas/natalia/p3-sistema-operativo-autopsy-detalle-naa.png" width="280"> <img src="capturas/natalia/p3-metadatos-software-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p3-version-windows.png" width="280"> |

---

## P4 · Memoria USB

<a id="h-10"></a>
### H-10 · Memoria USB Kingston conectada

| | |
|---|---|
| **Pregunta** | P4 |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | Nodo USB Device Attached y `vol_vol3/Windows/System32/config/SYSTEM` → claves `ControlSet001\Enum\USBSTOR\Disk&Ven_Kingston&Prod_DataTraveler_3.0&Rev_\002618525C8EF0B0E87D2853&0` y `ControlSet001\Enum\USB\VID_0951&PID_1666` |
| **Ruta en Windows** | `C:\Windows\System32\config\SYSTEM` → `HKLM\SYSTEM\ControlSet001\Enum\USBSTOR\Disk&Ven_Kingston&Prod_DataTraveler_3.0&Rev_\002618525C8EF0B0E87D2853&0` y `HKLM\SYSTEM\ControlSet001\Enum\USB\VID_0951&PID_1666` |
| **Contenido** | Memoria **Kingston DataTraveler 3.0**, número de serie **002618525C8EF0B0E87D2853**. En `Properties`: **primera conexión 20/02/2023 21:09:49** (0064 y 0065) y **última conexión 22/02/2023 01:27:42** (0066). La desconexión (0067) está vacía. Las otras dos entradas de Autopsy (ROOT_HUB30 y VirtualBox USB Tablet) no son memorias. |
| **Fechas** | Última escritura de la clave USBSTOR: 20/02/2023 21:09:49 CET |
| **Tamaño y hash** | Fichero SYSTEM: ver H-02 |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p4-usb-autopsy-lmg.png" width="280"> <img src="capturas/luismi/p4-usbstor-registro-lmg.png" width="280"> <img src="capturas/luismi/p4-usb-properties064-lmg.png" width="280"> <img src="capturas/luismi/p4-usb-properties065-lmg.png" width="280"> <img src="capturas/luismi/p4-usb-properties066-lmg.png" width="280"> <img src="capturas/luismi/p4-usb-properties067-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p4-usb-autopsy-por.png" width="280"> <img src="capturas/pablo/p4-usbstor-registro-por.png" width="280"> <img src="capturas/pablo/p4-usb-0064-por.png" width="280"> <img src="capturas/pablo/p4-usb-0066-por.png" width="280"> <img src="capturas/pablo/p4-usb-0067-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p4-usb-autopsy-kingston-naa.png" width="280"> <img src="capturas/natalia/p4-usb-autopsy-hub-naa.png" width="280"> <img src="capturas/natalia/p4-usb-autopsy-virtualbox-naa.png" width="280"> <img src="capturas/natalia/p4-usbstor-registro-naa.png" width="280"> <img src="capturas/natalia/p4-usbstor-properties-naa.png" width="280"> <img src="capturas/natalia/p4-usb-0064-primera-instalacion-naa.png" width="280"> <img src="capturas/natalia/p4-usb-0066-ultima-conexion-naa.png" width="280"> <img src="capturas/natalia/p4-usb-0067-sin-valor-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p4-usb-autopsy-kingston.png" width="280"> <img src="capturas/capturas_gonzalo/p4-usb-autopsy-roothub.png" width="280"> <img src="capturas/capturas_gonzalo/p4-usb-autopsy-virtualbox.png" width="280"> <img src="capturas/capturas_gonzalo/p4-usbstor-kingston-clave-equipo.png" width="280"> <img src="capturas/capturas_gonzalo/p4-usbstor-kingston-valores.png" width="280"> <img src="capturas/capturas_gonzalo/p4-usbstor-properties-0064.png" width="280"> <img src="capturas/capturas_gonzalo/p4-usbstor-properties-0065.png" width="280"> <img src="capturas/capturas_gonzalo/p4-usbstor-properties-0066-22feb.png" width="280"> <img src="capturas/capturas_gonzalo/p4-system-clave-usb-vid-pid.png" width="280"> |

<a id="h-11"></a>
### H-11 · El USB se montó como E: en la sesión de Richard

| | |
|---|---|
| **Pregunta** | P4 |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | `vol_vol3/Windows/System32/config/SYSTEM` → clave `MountedDevices` y `vol_vol3/Users/Richard/NTUSER.DAT` → clave `Software\Microsoft\Windows\CurrentVersion\Explorer\MountPoints2` |
| **Ruta en Windows** | `C:\Windows\System32\config\SYSTEM` → `HKLM\SYSTEM\MountedDevices` y `C:\Users\Richard\NTUSER.DAT` → `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\MountPoints2` (HKCU es el registro del usuario richard) |
| **Contenido** | `\DosDevices\E:` y el volumen `{6ea50e59-b155-11ed-bd23-080027a836fe}` apuntan a la Kingston con el mismo número de serie: **el USB era la unidad E:**. Ese volumen aparece en `MountPoints2` del `NTUSER.DAT` de Richard: **se montó en su sesión**. |
| **Fechas** | MountedDevices: 20/02/2023 21:09:49 · Clave MountPoints2: 20/02/2023 21:09:50 (un segundo después de la primera conexión; POR y GGV) · Subclave `{6ea50e59-...}`: 22/02/2023 01:27:42, igual que la última conexión (LMGD) |
| **Tamaño y hash** | SYSTEM: ver H-02 · `NTUSER.DAT`: ver H-05 |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p4-mounteddevices-lmg.png" width="280"> <img src="capturas/luismi/p4-mountpoints2-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p4-mounteddevices-por.png" width="280"> <img src="capturas/pablo/p4-mountpoints2-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p4-mounteddevices-letras-naa.png" width="280"> <img src="capturas/natalia/p4-mounteddevices-e-kingston-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p4-system-mounteddevices-dosdevices-e.png" width="280"> <img src="capturas/capturas_gonzalo/p4-ntuser-mountpoints2-richard.png" width="280"> |

<a id="h-12"></a>
### H-12 · Nombre del USB: "Mantemento"

| | |
|---|---|
| **Pregunta** | P4 |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Microsoft/Windows/Recent/Mantemento (E).lnk` |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Microsoft\Windows\Recent\Mantemento (E).lnk` |
| **Contenido** | Acceso directo a `E:\`. Su nombre da la **etiqueta del USB: "Mantemento"**. Se creó 24 s después de la última conexión. |
| **Fechas** | M, A, C y B: 22/02/2023 01:28:06 CET |
| **Tamaño** | 394 bytes |
| **Hash** | MD5 `1877777c8eace58b5682545555c3edf5` · SHA-256 `67b644ead1043ffcb9354cf3be86821ef864917075e4855fa570faff334f6e72` |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p4-lnk-mantemento-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p4-lnk-usb-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p4-metadatos-lnk-unidad-mantemento-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p4-recent-documents-e-social-query.png" width="280"> |

<a id="h-13"></a>
### H-13 · Carpeta del proyecto Social Query en el USB

| | |
|---|---|
| **Pregunta** | P4 y P8 |
| **Encontrado por** | LMGD, POR, NAP |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Microsoft/Windows/Recent/` (los `.lnk` de la tabla de abajo) y Shell Bags de `vol_vol3/Users/Richard/AppData/Local/Microsoft/Windows/UsrClass.dat` |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Microsoft\Windows\Recent\` y `C:\Users\Richard\AppData\Local\Microsoft\Windows\UsrClass.dat` |
| **Contenido** | En el USB estaba **`E:\social-query-2.0`**, con `pom.xml` y las carpetas `social-query-model`, `social-query-controller` y `social-query-view`: es el **código del proyecto Social Query**. Richard abrió esas carpetas el **22/02/2023 entre las 01:05:50 y las 01:06:37**, justo antes de enviar el correo de H-31. |
| **Diferencia de horas** | Las Shell Bags dan 1 h menos porque **Autopsy las enseña en UTC aunque pone CET** (comprobado con la carpeta `C:\Users\Richard`). Corregidas, la carpeta se creó en E: a las 01:04:58 y cuadran con los `.lnk`. **Damos más peso a los `.lnk`.** |

| Acceso directo | Tamaño | B (creado) | M (modificado) | MD5 |
|---|---|---|---|---|
| `social-query-model.lnk` | 732 B | 22/02/2023 01:05:50 | 01:05:50 | `ace28374b3628c0103fcb7e6615ad174` |
| `social-query-2.0.lnk` | 655 B | 22/02/2023 01:06:10 | 01:06:10 | `5a547b661e8e0b93f1d127a5477a5e23` |
| `social-query-controller.lnk` | 793 B | 22/02/2023 01:06:30 | 01:06:30 | `c8c91cc245add9da83c7323f5284eb02` |
| `social-query-view.lnk` | 465 B | 22/02/2023 01:06:37 | 18:06:40 | `75000d75527c33d37ccf0c8a878d2a1f` |

SHA-256 de `social-query-view.lnk`: `443c1319e2ad0e5561d16077df544360ac38d86259883ff449da702f8d891111`.

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p4-lnk-socialqueryview-lmg.png" width="280"> <img src="capturas/luismi/p4-recentdocs-usb-lmg.png" width="280"> <img src="capturas/luismi/p4-shellbags-usb-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p4-lnk-usb-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p4-recientes-unidad-e-social-query-naa.png" width="280"> |

<a id="h-14"></a>
### H-14 · Comprimido `E:\social-query.7z`

| | |
|---|---|
| **Pregunta** | P4 y P8 |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Microsoft/Windows/Recent/social-query.lnk` |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Microsoft\Windows\Recent\social-query.lnk` |
| **Contenido** | Acceso directo a **`E:\social-query.7z`**, un comprimido del proyecto en el USB. Se abrió con 7-Zip el **22/02/2023 a las 18:05:58** y otra vez a las 18:06:55. Antes, a las 18:04:55, se abre la unidad `E:\` (POR, NAP). Prueba que se **abrió**, no cuándo se creó. |
| **Fechas** | B 22/02/2023 18:05:58 · M, A y C 22/02/2023 18:06:55 (CET) |
| **Tamaño** | 247 bytes |
| **Hash** | MD5 `9b3257420fda43a595ec620941bed37b` · SHA-256 `1512bd53c3b89946142b17b2458d7e2719333c84358192e9f554f4e2405f6b00` |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p4-lnk-socialquery7z-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p4-lnk-7z-por.png" width="280"> <img src="capturas/pablo/p4-lnk-7z-metadata-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p4-metadatos-lnk-social-query-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p4-metadata-lnk-social-query.png" width="280"> |

---

## P5 · Uso personal en horario de trabajo

> **Horario de trabajo supuesto por el grupo:** de lunes a viernes, de 9:00 a 18:00. No consta en la imagen. El 21/02/2023 fue martes y el 22/02/2023, miércoles.
>
> **Historial de Opera** (lo usan H-15, H-16, H-17, H-23, H-34, H-36 y H-38): `vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/History` (en Windows, `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History`) · 262.144 bytes · M 22/02/2023 22:41:19 · A 22/02/2023 22:55:44 · C 22/02/2023 22:41:19 · B 20/02/2023 19:42:16 · MD5 `b761c8a0804c04cbc45b10cb7186be45` · SHA-256 `88c45210c583fcc148ce26f4224c72cb660454831536c1c619da806326257661` (captura de NAP en H-17).

<a id="h-15"></a>
### H-15 · Fútbol en horario de trabajo (21/02)

| | |
|---|---|
| **Pregunta** | P5 |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/History` (nodos Web History y Web Search) |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History` |
| **Contenido** | **Martes 21/02/2023, de 14:11 a 17:57:** búsqueda "barsa" (14:13:47), noticias del Barça en marca.com y sport.es, búsqueda "spider cule" en YouTube (14:29:31) y una lista de entrevistas y vídeos del Barça encadenados toda la tarde. |
| **Fechas, tamaño y hash** | Los del historial de Opera (arriba) |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p5-futbol-21feb-lmg.png" width="280"> <img src="capturas/luismi/p5-futbol-playlist-21feb-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p5-web-futbol-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p5-historial-web-futbol-naa.png" width="280"> <img src="capturas/natalia/p5-futbol-historial-opera-21feb-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p5-web-search-barsa-youtube-operA.png" width="280"> <img src="capturas/capturas_gonzalo/p5-web-search-spidercule-rock-classic.png" width="280"> <img src="capturas/capturas_gonzalo/p5-web-history-youtube-barca-zeref-operA.png" width="280"> |

<a id="h-16"></a>
### H-16 · Fútbol en horario de trabajo (22/02)

| | |
|---|---|
| **Pregunta** | P5 |
| **Encontrado por** | GGV |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/History` (nodos Web History y Web Search) |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History` |
| **Contenido** | **Miércoles 22/02/2023, de 17:26 a 17:31:** noticias del Barça en sport.es (Dembélé, Dybala, Neymar). |
| **Fechas, tamaño y hash** | Los del historial de Opera |

| Integrante | Capturas |
|---|---|
| GGV | <img src="capturas/capturas_gonzalo/p5-web-history-sport-es-barca.png" width="280"> |

<a id="h-17"></a>
### H-17 · Rock en horario de trabajo

| | |
|---|---|
| **Pregunta** | P5 |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/History` (nodos Web History y Web Search) |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History` |
| **Contenido** | **Miércoles 22/02/2023, de 15:11 a 18:00:** búsquedas "rock songs" (15:11:19) y "rock playlist" (15:11:26) en YouTube y una lista de rock (AC/DC, Nirvana, Bon Jovi, Pink Floyd, Metallica, Oasis, R.E.M....) hasta las 18:00:45. |
| **Fechas, tamaño y hash** | Los del historial de Opera |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p5-rock-22feb-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p5-web-musica-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p5-rock-historial-opera-22feb-naa.png" width="280"> <img src="capturas/natalia/p5-metadatos-historial-opera-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p5-web-search-rock-songs-fuente-operA.png" width="280"> <img src="capturas/capturas_gonzalo/p5-web-search-rock-playlist-operA.png" width="280"> <img src="capturas/capturas_gonzalo/p5-web-history-youtube-acdc-operA.png" width="280"> <img src="capturas/capturas_gonzalo/p5-web-history-youtube-rem-operA.png" width="280"> |

<a id="h-18"></a>
### H-18 · Película en horario de trabajo

| | |
|---|---|
| **Pregunta** | P5 |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Mozilla/Firefox/Profiles/mt13hmmn.default-release/places.sqlite` (historial de Firefox) |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Mozilla\Firefox\Profiles\mt13hmmn.default-release\places.sqlite` |
| **Contenido** | **Miércoles 22/02/2023 desde las 15:29:** busca en Google "trabajo basura español download" (15:29:30) y entra en páginas para ver **"Trabajo basura" (Office Space, 1999)** online: rebeldemule.org (15:29:37), cine24h.net (15:29:41) y "[CUEVANA.HD] Ver Trabajo basura" (15:29:44). De 15:39:28 a 15:41:12 usa el reproductor de vídeo de esa web (hqq.to). |
| **Fechas** | M 22/02/2023 22:55:45 · A 22/02/2023 22:56:08 · C 22/02/2023 22:55:45 · B 20/02/2023 19:51:56 (CET) |
| **Tamaño** | 5.242.880 bytes |
| **Hash** | MD5 `069c40b3140718f254b82fd73ac1c07a` · SHA-256 `3fae0bf074aaaafa496de4478a7e33e86a9e3e50ba4c38f56d04be232a8224ac` |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p5-pelicula-web-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p5-pelicula-busqueda-por.png" width="280"> <img src="capturas/pablo/p5-pelicula-web-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p5-pelicula-historial-firefox-22feb-naa.png" width="280"> <img src="capturas/natalia/p5-metadatos-historial-firefox-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p5-web-search-trabajo-basura-firefox.png" width="280"> <img src="capturas/capturas_gonzalo/p5-web-history-cine24h-trabajo-basura.png" width="280"> <img src="capturas/capturas_gonzalo/p5-web-history-rebellemulele-filmoteca.png" width="280"> |

<a id="h-19"></a>
### H-19 · Descarga de VLC

| | |
|---|---|
| **Pregunta** | P5 |
| **Encontrado por** | LMGD, POR, NAP |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Local/Microsoft/Edge/User Data/Default/History` (historial de Edge, nodo Web Downloads) |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Local\Microsoft\Edge\User Data\Default\History` |
| **Contenido** | El **22/02/2023 a las 15:34:19** descarga `vlc-3.0.18-win64.exe` (un reproductor de vídeo) en `C:\Users\Richard\Downloads`, desde la web oficial de VideoLAN, con Edge. Antes lo busca en Bing (15:34:08). |
| **Fechas** | M 22/02/2023 22:55:50 · A 22/02/2023 22:56:39 · C 22/02/2023 22:55:50 · B 20/02/2023 19:33:57 (CET) |
| **Tamaño** | 229.376 bytes |
| **Hash** | MD5 `2b8d1c4bb6ffe1fa4d2fe138e67f3abf` · SHA-256 `daea7e71a320918f350e1790cb509d7497dcfb10ccb71c1db6029f2600d736e9` |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p5-descarga-vlc-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p5-vlc-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p5-descarga-vlc-22feb-naa.png" width="280"> <img src="capturas/natalia/p5-descarga-vlc-edge-metadatos-naa.png" width="280"> <img src="capturas/natalia/p5-p8-busquedas-pelicula-vlc-7zip-22feb-naa.png" width="280"> |

<a id="h-20"></a>
### H-20 · Instalación y uso de VLC (Prefetch)

| | |
|---|---|
| **Pregunta** | P5 |
| **Encontrado por** | LMGD, NAP |
| **Ruta en Autopsy** | `vol_vol3/Windows/Prefetch/VLC-3.0.18-WIN64.EXE-5EF154D8.pf` y `vol_vol3/Windows/Prefetch/VLC.EXE-A11F73EE.pf` |
| **Ruta en Windows** | `C:\Windows\Prefetch\VLC-3.0.18-WIN64.EXE-5EF154D8.pf` y `C:\Windows\Prefetch\VLC.EXE-A11F73EE.pf` |
| **Contenido** | Windows guarda en Prefetch qué programas se ejecutan. El instalador de VLC se ejecutó **una vez, a las 15:34:35** (16 s después de la descarga) y VLC se abrió a las **17:24:57**, todo el 22/02/2023. |
| **Diferencia de horas** | El BAM pone el instalador a las 17:24:56. El BAM solo guarda la **última** ejecución y el Prefetch dice que el instalador se ejecutó una sola vez: **damos más peso al Prefetch**, que cuadra con la descarga. |
| **Fechas** | `VLC.EXE-A11F73EE.pf`: M 22/02/2023 17:25:03 · A 22/02/2023 19:23:06 · C 22/02/2023 22:58:21 · B 22/02/2023 17:25:03 (CET) |
| **Tamaño** | `VLC.EXE-A11F73EE.pf`: 15.399 bytes |
| **Hash** | MD5 `087257ac247ab7775b854690633bdb65` · SHA-256 `155c609628a89d7559108f0521a6f858d077cd5b184d3b2df4b7b344d8fc3894` |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p5-prefetch-vlc-lmg.png" width="280"> |
| NAP | <img src="capturas/natalia/p5-prefetch-vlc-ejecutado-naa.png" width="280"> <img src="capturas/natalia/p5-metadatos-prefetch-vlc-naa.png" width="280"> |

<a id="h-21"></a>
### H-21 · Datos gastados por Firefox y Opera (SRUM)

| | |
|---|---|
| **Pregunta** | P5 (segunda fuente) |
| **Encontrado por** | LMGD |
| **Ruta en Autopsy** | `vol_vol3/Windows/System32/sru/SRUDB.dat` |
| **Ruta en Windows** | `C:\Windows\System32\sru\SRUDB.dat` |
| **Contenido** | Windows apunta cuántos datos usa cada programa. **Firefox** recibió **73,7 MB** en el registro del 22/02 a las 15:55, cuando se ve la película. **Opera** recibió entre 285 y 427 MB por hora la tarde del 21/02 (399,8 MB a las 17:12), cuando se ven los vídeos de fútbol. Es tráfico propio de vídeo. |
| **Fechas** | M 22/02/2023 22:59:59 CET |
| **Tamaño** | 5.111.808 bytes |
| **Hash** | MD5 `b0bc39e33a450ab1766058e23f285423` · SHA-256 `7e63cc1785da495f3f99355504216605efff648e4e8411c50c2e740abdb0c6d2` |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p5-srum-firefox-lmg.png" width="280"> <img src="capturas/luismi/p5-srum-opera-lmg.png" width="280"> |

<a id="h-22"></a>
### H-22 · No hay películas guardadas en el disco

| | |
|---|---|
| **Pregunta** | P5 (resultado negativo) |
| **Encontrado por** | LMGD |
| **Ruta en Autopsy** | Vista File Types → By MIME Type → Videos (búsqueda en toda la imagen) |
| **Ruta en Windows** | No aplica: es una búsqueda, no un fichero |
| **Contenido** | Solo hay vídeos de Windows y de programas. **Ninguno en la carpeta de Richard**: la película se vio por internet, no se descargó. |
| **Tamaño y hash** | No aplica (es una búsqueda) |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p5-videos-sistema-lmg.png" width="280"> |

---

## P6 · Viaje después de dejar la empresa

<a id="h-23"></a>
### H-23 · Búsqueda de vuelos Vigo → Las Palmas

| | |
|---|---|
| **Pregunta** | P6 |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/History` (nodos Web History y Web Search) |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History` |
| **Contenido** | **22/02/2023, de 01:32 a 01:36:** en **Vueling** busca vuelo de ida y vuelta **Vigo (VGO) → Las Palmas de Gran Canaria (LPA)** con ida el **1/03/2023**, 1 adulto, y mira hoteles en Las Palmas. En **eDreams** compara la misma ruta del **11 al 18/03/2023**. A las **01:36:23** llega a la **pantalla de datos del pasajero** de Vueling. No hay billete, confirmación ni localizador en el equipo (Keyword Search, LMGD y POR). |
| **Fechas, tamaño y hash** | Los del historial de Opera |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p6-vueling-busqueda-lmg.png" width="280"> <img src="capturas/luismi/p6-edreams-lmg.png" width="280"> <img src="capturas/luismi/p6-vueling-pasajero-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p6-busqueda-viaje-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p6-historial-vuelos-vigo-grancanaria-naa.png" width="280"> <img src="capturas/natalia/p6-vueling-busqueda-vuelo-detalle-naa.png" width="280"> <img src="capturas/natalia/p6-vueling-detalle-naa.png" width="280"> <img src="capturas/natalia/p6-edreams-vigo-grancanaria-detalle-naa.png" width="280"> <img src="capturas/natalia/p6-booking-hoteles-las-palmas-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p6-web-history-vueling-vuelos-operA.png" width="280"> <img src="capturas/capturas_gonzalo/p6-web-history-awin1-edreams-operA.png" width="280"> <img src="capturas/capturas_gonzalo/p6-web-history-edreams-operA.png" width="280"> <img src="capturas/capturas_gonzalo/p6-web-history-tickets-vueling-operA.png" width="280"> <img src="capturas/capturas_gonzalo/p6-web-history-hoteles-laspalmas-lpa-operA.png" width="280"> |

<a id="h-24"></a>
### H-24 · Pestañas del viaje guardadas en Opera

| | |
|---|---|
| **Pregunta** | P6 (segunda fuente) |
| **Encontrado por** | LMGD, POR, GGV |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/Sessions/Tabs_13321547579302362` |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\Sessions\Tabs_13321547579302362` |
| **Contenido** | Es el fichero donde Opera guarda las pestañas abiertas. Dentro están las búsquedas de Vueling (VGO → LPA, ida y vuelta, marzo de 2023), la de eDreams (`fa1=VGO`, `fa2=LPA`, 11 y 18/03/2023) y "Booking.com: Hoteles en Las Palmas de Gran Canaria". Es un fichero distinto del historial y dice lo mismo. |
| **Fechas** | M, C y B 22/02/2023 14:52:59 · A 22/02/2023 14:55:46 (CET) |
| **Tamaño** | 788.692 bytes |
| **Hash** | MD5 `72810162e9c694b43a28e8569c590109` · SHA-256 `ab87ad77c034adf0c9a29e5e9d50c4a08fa698fc34be0bb9059c3b5fd04ef803` |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p6-opera-tabs-metadata-lmg.png" width="280"> <img src="capturas/luismi/p6-opera-tabs-laspalmas-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p6-sesion-opera-por.png" width="280"> <img src="capturas/pablo/p6-sesion-opera-metadata-por.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p6-opera-sessions-tabs-metadata.png" width="280"> <img src="capturas/capturas_gonzalo/p6-opera-sessions-edreams-vgo-lpa.png" width="280"> <img src="capturas/capturas_gonzalo/p6-opera-sessions-vueling-vgo-lpa-roundtrip.png" width="280"> |

<a id="h-25"></a>
### H-25 · Correos "Me las piro"

| | |
|---|---|
| **Pregunta** | P6 (y contexto de su salida) |
| **Encontrado por** | NAP, GGV |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/[Gmail].sbd/Enviados` (y su copia en `vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/[Gmail].sbd/Todos`) |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\[Gmail].sbd\Enviados` (y `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\[Gmail].sbd\Todos`) |
| **Contenido** | Dos correos de Richard a conocidos (sus direcciones están difuminadas: son terceros ajenos al encargo). **22/02/2023 01:40:** dice que se va de la empresa, que le han hecho "una oferta de esas que no se pueden rechazar" y que primero se tomará unas vacaciones. **22/02/2023 15:25:57:** cuenta que **acaba de decirle a su jefe que se iba** y que tuvieron una fuerte discusión, y que se irá unos días de vacaciones. **No dicen el destino.** |
| **Fechas** | Buzón Enviados: B 20/02/2023 20:53:13 · M 22/02/2023 15:26:00 · A 22/02/2023 15:26:18 (CET) |
| **Tamaño** | 147.483 bytes (buzón Enviados) |
| **Hash** | MD5 `ad91206948c9ad39e4cbd5c8c19101a5` · SHA-256 `fb18f6e21cb45f1f0a22771658ef7505a6e93bd78c4a6591a3c8817b53bb14fe` |

| Integrante | Capturas |
|---|---|
| NAP | <img src="capturas/natalia/p6-correo-me-las-piro-22feb-0140-naa.png" width="280"> <img src="capturas/natalia/p6-correo-me-las-piro-22feb-1525-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p8-gmail-sbd-enviados-opa-tio.png" width="280"> <img src="capturas/capturas_gonzalo/p8-gmail-sbd-enviados-hola-phy.png" width="280"> |

---

## P7 · Navegador que se abre solo al iniciar sesión

<a id="h-26"></a>
### H-26 · Opera en la clave Run

| | |
|---|---|
| **Pregunta** | P7 |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/NTUSER.DAT` → clave `Software\Microsoft\Windows\CurrentVersion\Run` |
| **Ruta en Windows** | `C:\Users\Richard\NTUSER.DAT` → `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` |
| **Contenido** | Valor **"Opera Stable" = `C:\Users\Richard\AppData\Local\Programs\Opera\launcher.exe`**. Todo lo que hay en esta clave se abre solo al entrar en la sesión. Las otras dos entradas son OneDrive (no es navegador) y Edge (es de Microsoft, no cuenta). No hay nada de Firefox. |
| **Fechas** | Última escritura de la clave: 20/02/2023 20:40:49 CET. Es la fecha de la clave entera (tiene tres valores), no solo la de Opera. |
| **Tamaño y hash** | `NTUSER.DAT`: ver H-05 |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p7-run-ntuser-lmg.png" width="280"> <img src="capturas/luismi/p7-run-opera-valor-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p7-run-registro-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p7-registro-run-opera-naa.png" width="280"> <img src="capturas/natalia/p7-registro-run-opera-ruta-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p7-ntuserdat-clave-run-opera-stable.png" width="280"> |

<a id="h-27"></a>
### H-27 · Opera no está desactivado y no hay otros inicios

| | |
|---|---|
| **Pregunta** | P7 (comprobación) |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/NTUSER.DAT` → claves `Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\Run` y `Software\Microsoft\Windows\CurrentVersion\RunOnce`; carpeta `vol_vol3/Users/Richard/AppData/Roaming/Microsoft/Windows/Start Menu/Programs/Startup` |
| **Ruta en Windows** | `C:\Users\Richard\NTUSER.DAT` → `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved\Run` y `HKCU\Software\Microsoft\Windows\CurrentVersion\RunOnce`; carpeta `C:\Users\Richard\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup` |
| **Contenido** | `StartupApproved\Run` está **vacía**: nadie desactivó Opera desde el Administrador de tareas, así que la entrada **está activa**. `RunOnce` también está vacía (GGV). La carpeta Startup solo tiene `desktop.ini` (LMGD). |
| **Fechas** | StartupApproved\Run: 22/02/2023 20:53:59 CET · RunOnce: 22/02/2023 00:46:28 CET |
| **Tamaño y hash** | No aplica |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p7-startupapproved-lmg.png" width="280"> <img src="capturas/luismi/p7-startup-carpeta-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p7-startupapproved-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p7-startupapproved-sin-valores-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p7-ntuserdat-runonce-vacio.png" width="280"> |

<a id="h-28"></a>
### H-28 · Opera se ejecutaba en cada sesión

| | |
|---|---|
| **Pregunta** | P7 (segunda fuente) |
| **Encontrado por** | POR, NAP, GGV |
| **Ruta en Autopsy** | `vol_vol3/Windows/Prefetch/LAUNCHER.EXE-03CB09B4.pf` y `vol_vol3/Windows/Prefetch/OPERA.EXE-58AB7365.pf` (nodo Run Programs) |
| **Ruta en Windows** | `C:\Windows\Prefetch\LAUNCHER.EXE-03CB09B4.pf` y `C:\Windows\Prefetch\OPERA.EXE-58AB7365.pf` |
| **Contenido** | El lanzador de Opera (`LAUNCHER.EXE`, en `\Users\Richard\AppData\Local\Programs\Opera`) se ejecutó **20 veces**, en todas las sesiones del 22/02 (POR, GGV). NAP comparó los inicios de sesión de H-07 con Prefetch: Opera arranca **entre 14 y 38 s después de varios inicios de sesión** (por ejemplo, inicio 21/02 14:10:27 → Opera 14:11:04). Cuadra con que se abriera solo. |
| **Fechas** | `OPERA.EXE-58AB7365.pf`: B 20/02/2023 19:42:57 · M 22/02/2023 14:53:12 (CET) |
| **Tamaño y hash** | `OPERA.EXE-58AB7365.pf`: 90.180 bytes · MD5 `098b0b1d537daec9894456f9d067cea9` |
| **Límite** | Prefetch prueba que Opera se ejecutó, no si fue solo o a mano. La prueba de la configuración es H-26. |

| Integrante | Capturas |
|---|---|
| POR | <img src="capturas/pablo/p7-prefetch-opera-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p5-prefetch-opera-ejecutado-naa.png" width="280"> <img src="capturas/natalia/p5-metadatos-prefetch-opera-naa.png" width="280"> <img src="capturas/natalia/p7-logons-richard-4624-lista-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p7-run-programs-launcher-opera-prefetch.png" width="280"> |

---

## P8 · Envío de información de la empresa

> Los correos están en **Thunderbird**, en `vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/` (en Windows, `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\`). La cuenta de Richard es **proba1.seguridade@gmail.com**, una cuenta **personal** de Gmail (firma "Richard Eduardo Warner"). La otra persona es **"Tom", proba2.seguridade@gmail.com**, que actúa como comprador. Horas de los correos: Date Received, en CET.
>
> **Buzones:**
>
> | Buzón | Tamaño | Fechas (CET) | MD5 | SHA-256 |
> |---|---|---|---|---|
> | `[Gmail].sbd/Enviados` | 147.483 B | B 20/02 20:53:13 · M y C 22/02 15:26:00 · A 22/02 15:26:18 | `ad91206948c9ad39e4cbd5c8c19101a5` | `fb18f6e21cb45f1f0a22771658ef7505a6e93bd78c4a6591a3c8817b53bb14fe` |
> | `[Gmail].sbd/Todos` | 721.317 B | B 20/02 20:49:31 · M, A y C 22/02 15:26:03 | `0370097a00c34071e6bc95409456a80f` | `042decdb9493260d8c95dd03e0262293097f62dfd255fbfe320dedaa162f6925` |
> | `INBOX` | 1.582.348 B | B 20/02 20:45:56 · M y C 22/02 15:28:51 · A 22/02 15:29:07 | `a97fb1844415fb0a1f8a63b692ee3af0` | `8c914595203c9067eb7777e82fb7c895270ab9c7eeb322be335390260f06a9fc` |
>
> El `INBOX` se creó el 20/02 a las 20:45:56: es cuando Richard **configuró su Gmail personal en Thunderbird** (captura de NAP en H-33).

<a id="h-29"></a>
### H-29 · Correos del 20/02: negociación con "Tom"

| | |
|---|---|
| **Pregunta** | P8 |
| **Encontrado por** | LMGD, NAP, GGV |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/[Gmail].sbd/Enviados`, `vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/[Gmail].sbd/Todos` y `vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/INBOX` |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\[Gmail].sbd\Enviados`, `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\[Gmail].sbd\Todos` y `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\INBOX` |
| **Contenido** | **Lunes 20/02/2023.** **20:53:11**, Richard → Tom, "Sobre lo que hablamos el otro día": pide una subida de sueldo para irse con ellos y que "la operación que acordamos" sea compensada (cifras difuminadas). **21:05:16**, Tom: acepta la subida, pero "lo de la operación" depende de lo que Richard pueda ofrecer. **21:16:49**, Richard: mirará lo que puede hacer. |
| **Fechas, tamaño y hash** | Los de los buzones (tabla de arriba) |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p8-correo-negociacion-lmg.png" width="280"> |
| NAP | <img src="capturas/natalia/p8-correos-enviados-lista-naa.png" width="280"> <img src="capturas/natalia/p8-correo-1-richard-a-tom-20feb-2053-naa.png" width="280"> <img src="capturas/natalia/p8-correo-2-respuesta-tom-20feb-2105-naa.png" width="280"> <img src="capturas/natalia/p8-correo-3-richard-a-tom-20feb-2116-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p8-gmail-sbd-enviados-vale-tom.png" width="280"> |

<a id="h-30"></a>
### H-30 · Correos "Cambios": Richard ofrece una muestra

| | |
|---|---|
| **Pregunta** | P8 |
| **Encontrado por** | LMGD, NAP, GGV |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/[Gmail].sbd/Enviados` (correo de Richard) y `vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/INBOX` (respuesta de Tom) |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\[Gmail].sbd\Enviados` y `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\INBOX` |
| **Contenido** | **22/02/2023 00:58:55**, Richard → Tom, "Cambios": "Quizá te pueda enviar una muestra y ya me dices cuánto ofreces", pide "el dinero en mi cuenta mañana y el contrato listo para firmar" y dice "Tengo que irme de esta empresa cuanto antes". **01:01:19**, Tom: "tú envía muestra que tendremos todo preparado". |
| **Fechas, tamaño y hash** | Los de los buzones |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p8-correo-cambios-lmg.png" width="280"> <img src="capturas/luismi/p8-correo-tom-envia-muestra-lmg.png" width="280"> |
| NAP | <img src="capturas/natalia/p8-correo-4-cambios-22feb-0058-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p8-gmail-sbd-enviados-buenas-noches-tom-richard.png" width="280"> <img src="capturas/capturas_gonzalo/p8-gmail-sbd-enviados-dinero-contrato.png" width="280"> |

<a id="h-31"></a>
### H-31 · Envío de la muestra: 4 `pom.xml` de Social Query

| | |
|---|---|
| **Pregunta** | P8 |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/[Gmail].sbd/Todos` → correo "Re: Cambios" y sus 4 adjuntos (ficheros derivados `vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/[Gmail].sbd/Todos/pom.xml`) |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\[Gmail].sbd\Todos` (los adjuntos van dentro del buzón, no son ficheros sueltos en Windows) |
| **Contenido** | **22/02/2023 a las 01:06:44**, Richard → Tom, "Re: Cambios" ("Ahí tienes"), con **4 adjuntos `pom.xml`**: los ficheros que describen los 4 módulos del proyecto **Social Query 2.0** de la empresa (proyecto padre, model, controller y view). En `Enviados` Autopsy no muestra los adjuntos; en `Todos` sí. POR los sacó también a mano del mensaje y dan **los mismos hashes**. |
| **Fechas** | Hora del correo: 22/02/2023 01:06:44 CET. Los adjuntos no tienen MACB propio (salen del buzón). Buzón `Todos`: ver tabla de arriba |

| Adjunto | Tamaño | MD5 | SHA-256 |
|---|---|---|---|
| POM padre `social-query` 2.0 | 18.538 B | `282df97f407be26a39b574c1a908c2a4` | `1b1c0b74e2b9ef7375ad7d05e70d245f02b5a1250c004bb54378dbfb00e33541` |
| `social-query-model` | 2.576 B | `c630071c36725d7789b45dfc2d0768a7` | `85bc081a9c69ab235ec4072fbae72c7a348a0a8f7139a08eab03b073f9b12712` |
| `social-query-controller` | 1.320 B | `7e3299f5325c3cbb1b5b3776716e5116` | `63844b87560be27d7259ef0c484650e0788db22218a14b74800baa1703c4799e` |
| `social-query-view` | 905 B | `d174c59f6048dc03480fa600d22f85c4` | `1c38d23eabf463cad9cc88b16bd3cf0a7b053d9503d2b99a6014f181639b10e7` |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p8-correo-muestra-adjuntos-lmg.png" width="280"> <img src="capturas/luismi/p8-adjunto-pomxml-metadata-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p8-correo-muestra-por.png" width="280"> <img src="capturas/pablo/p8-correo-muestra-adjuntos-por.png" width="280"> <img src="capturas/pablo/p8-correo-adjunto-mime-por.png" width="280"> <img src="capturas/pablo/p8-adjunto1-hash-por.png" width="280"> <img src="capturas/pablo/p8-adjunto2-hash-por.png" width="280"> <img src="capturas/pablo/p8-adjunto3-hash-por.png" width="280"> <img src="capturas/pablo/p8-adjunto4-hash-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p8-correo-5-envio-muestra-22feb-0106-naa.png" width="280"> <img src="capturas/natalia/p8-adjuntos-muestra-lista-naa.png" width="280"> <img src="capturas/natalia/p8-adjuntos-muestra-nombres-pom-naa.png" width="280"> <img src="capturas/natalia/p8-adjunto-1-pom-view-naa.png" width="280"> <img src="capturas/natalia/p8-metadatos-adjunto-1-view-naa.png" width="280"> <img src="capturas/natalia/p8-adjunto-2-pom-model-naa.png" width="280"> <img src="capturas/natalia/p8-metadatos-adjunto-2-model-naa.png" width="280"> <img src="capturas/natalia/p8-adjunto-3-pom-principal-naa.png" width="280"> <img src="capturas/natalia/p8-metadatos-adjunto-3-principal-naa.png" width="280"> <img src="capturas/natalia/p8-adjunto-4-pom-controller-naa.png" width="280"> <img src="capturas/natalia/p8-metadatos-adjunto-4-controller-naa.png" width="280"> <img src="capturas/natalia/p8-metadatos-fichero-correo-todos-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p8-thunderbird-sbd-pom-xml-attachments.png" width="280"> |

<a id="h-32"></a>
### H-32 · Los adjuntos salieron del USB (`prefs.js`)

| | |
|---|---|
| **Pregunta** | P8 (une P4 y P8) |
| **Encontrado por** | LMGD |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/prefs.js` |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\prefs.js` |
| **Contenido** | Es la configuración de Thunderbird. La línea `mail.compose.attach.dir = E:\social-query-2.0\social-query-2.0\social-query-view` dice que **la última carpeta desde la que se adjuntaron ficheros es la del USB**. Cuadra con H-13: `social-query-view.lnk` se crea a las 01:06:37, 7 s antes del correo. |
| **Fechas** | M y B 22/02/2023 22:49:56 CET |
| **Hash** | MD5 `17942904861219d6b95734dbd0839d58` |
| **Ojo** | En la captura se ven la búsqueda y la línea resaltada, pero la fila de `prefs.js` queda fuera de la lista. Su ruta y su MD5 están en el CSV exportado de esa búsqueda (notas de LMGD). |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p8-thunderbird-prefs-usb-lmg.png" width="280"> |

<a id="h-33"></a>
### H-33 · Oferta de Tom: hasta 100K en bitcoin

| | |
|---|---|
| **Pregunta** | P8 |
| **Encontrado por** | LMGD, POR, NAP |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/INBOX` (correo recibido de Tom) |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\INBOX` |
| **Contenido** | **22/02/2023 a las 01:22:41**, Tom → Richard: si está completo, le pueden pagar **hasta 100K**; no por transferencia ("cantaría demasiado") sino **en bitcoin**, "en cuanto nos pases el enlace con todo el código". |
| **Fechas, tamaño y hash** | Los del buzón `INBOX` (tabla de arriba) |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p8-correo-tom-100k-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p8-correo-oferta-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p8-correo-oferta-tom-22feb-0122-naa.png" width="280"> <img src="capturas/natalia/p8-metadatos-fichero-correo-default-inbox-naa.png" width="280"> |

<a id="h-34"></a>
### H-34 · Entrada en Google Drive

| | |
|---|---|
| **Pregunta** | P8 (segunda fuente) |
| **Encontrado por** | LMGD, NAP |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/History` (historial) y `vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/Web Data` (autorrelleno) |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History` y `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\Web Data` |
| **Contenido** | **22/02/2023 de 01:24:24 a 01:25:00**, dos minutos después de la oferta de Tom: busca "google drive" y entra en Google Drive. En el autorrelleno queda la cuenta usada, **proba1.seguridade@gmail.com**, guardada a las 01:24:47: la misma del correo. |
| **Fechas, tamaño y hash** | Historial de Opera: ver P5. Autorrelleno: entrada creada el 22/02/2023 01:24:47 CET |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p8-drive-login-lmg.png" width="280"> <img src="capturas/luismi/p8-autofill-cuenta-lmg.png" width="280"> |
| NAP | <img src="capturas/natalia/p8-busquedas-drive-bitcoin-22feb-naa.png" width="280"> |

<a id="h-35"></a>
### H-35 · `social-query.7z` subido a Google Drive

| | |
|---|---|
| **Pregunta** | P8 |
| **Encontrado por** | LMGD |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/Sessions/Session_13321547578074101` |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\Sessions\Session_13321547578074101` |
| **Contenido** | Opera guardó el texto de la página de Google Drive: **"social-query.7z lo has subido hoy"**. El comprimido del proyecto se subió a Drive el 22/02, antes de las 14:53. |
| **Fechas** | M 22/02/2023 14:53:37 CET |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p8-opera-drive-subido-lmg.png" width="280"> |

<a id="h-36"></a>
### H-36 · Fichero compartido en Google Drive

| | |
|---|---|
| **Pregunta** | P8 |
| **Encontrado por** | LMGD, POR |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/History` (nodos Web History y Web Search) |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History` |
| **Contenido** | **22/02/2023 de 15:01:28 a 15:01:49**: abre la ventana de **compartir** de Google Drive. El identificador del fichero es **el mismo** que el del enlace que manda a Tom a las 15:06 (H-37). |
| **Fechas, tamaño y hash** | Los del historial de Opera |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p8-drive-compartir-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p8-drive-compartir-por.png" width="280"> |

<a id="h-37"></a>
### H-37 · Envío del enlace y de la contraseña

| | |
|---|---|
| **Pregunta** | P8 |
| **Encontrado por** | Todos |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/[Gmail].sbd/Enviados` (correos de Richard) y `vol_vol3/Users/Richard/AppData/Roaming/Thunderbird/Profiles/tvtlv94f.default-release/ImapMail/imap.gmail.com/INBOX` (correo de Tom) |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\[Gmail].sbd\Enviados` y `C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\INBOX` |
| **Contenido** | Todo el 22/02/2023, **en horario de trabajo**. **15:06:09**, Richard → Tom, "material": le manda el **enlace a un fichero de Google Drive protegido con contraseña** y una dirección bitcoin; le dará la contraseña cuando le pague. **15:08:59**, Tom: "Hecho. Si todo está bien, por favor envía la contraseña". **15:10:23**, Richard **le envía la contraseña**. |
| **Fechas, tamaño y hash** | Los de los buzones |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p8-correo-material-enlace-lmg.png" width="280"> <img src="capturas/luismi/p8-correo-tom-hecho-lmg.png" width="280"> <img src="capturas/luismi/p8-correo-contrasena-lmg.png" width="280"> |
| POR | <img src="capturas/pablo/p8-correo-drive-por.png" width="280"> |
| NAP | <img src="capturas/natalia/p8-correo-6-enlace-material-22feb-1506-naa.png" width="280"> <img src="capturas/natalia/p8-correo-7-respuesta-tom-22feb-1508-naa.png" width="280"> <img src="capturas/natalia/p8-correo-8-envio-contrasena-22feb-1510-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p8-gmail-sbd-enviados-drive-bitcoin.png" width="280"> <img src="capturas/capturas_gonzalo/p8-gmail-sbd-enviados-tom-hecho.png" width="280"> <img src="capturas/capturas_gonzalo/p8-gmail-sbd-enviados-password.png" width="280"> |

<a id="h-38"></a>
### H-38 · Búsquedas de monedero bitcoin

| | |
|---|---|
| **Pregunta** | P8 (segunda fuente) |
| **Encontrado por** | LMGD, NAP, GGV |
| **Ruta en Autopsy** | `vol_vol3/Users/Richard/AppData/Roaming/Opera Software/Opera Stable/History` (nodos Web History y Web Search) |
| **Ruta en Windows** | `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History` |
| **Contenido** | Busca "bitcoin wallet" y "bitcoin wallet btc direct" el 22/02/2023 a las **01:30:01-01:30:12** (8 minutos después de la oferta de Tom) y otra vez a las **14:59:03**. A las **14:59:06** entra en btcdirect.eu, "Crear cuenta bitcoin". Es 7 minutos antes de mandar el enlace con la dirección bitcoin. |
| **Fechas, tamaño y hash** | Los del historial de Opera |

| Integrante | Capturas |
|---|---|
| LMGD | <img src="capturas/luismi/p8-busqueda-bitcoin-lmg.png" width="280"> |
| NAP | <img src="capturas/natalia/p8-busquedas-drive-bitcoin-22feb-naa.png" width="280"> |
| GGV | <img src="capturas/capturas_gonzalo/p5-web-history-btcdirect-bitcoin.png" width="280"> |
