# Prácticas AFI — P03 El empleado infiel

**Alumno:** Gonzalo García Vega
**Caso de Autopsy:** `AFI-GonzaloGarciaVega-P03`
**Copia de trabajo:** `C:\Users\usuario\Downloads\copia-traidor.img\traidor.img` (53 687 091 200 bytes, 50 GiB)
**Herramientas:** Autopsy 4.23.1 y PowerShell 5.1 (como Administrador)
**Custodio de la imagen:** Luismi (Luis Miguel Gomila Domínguez). Él lleva el registro de custodia; yo aquí dejo la comprobación de mi copia y le pasé los hashes para que los apunte.
**Zona horaria:** Europe/Madrid. Autopsy me sale con (GMT+1:00) Europe/Madrid y todas las horas las pongo en esa zona.

En cada pregunta intento dejar claro qué miré, con qué herramienta y comando, qué salió y qué concluyo, con la ruta original para que se pueda repetir. También apunto los intentos que no salieron.

---

# 0 · Recibo la imagen y compruebo mi copia (antes de analizar)

## Recepción

- Caso P03 El empleado infiel.
- Imagen: `traidor.img`, 53 687 091 200 bytes (50 GiB).
- Mi copia de trabajo: `C:\Users\usuario\Downloads\copia-traidor.img\traidor.img`.
- Custodio de la imagen maestra: Luismi.

## Herramienta y método

- PowerShell 5.1 como Administrador y `Get-FileHash` con MD5, SHA-1 y SHA-256.
- Una llamada por algoritmo sobre mi copia de trabajo:

```powershell
Get-FileHash -Path * -Algorithm MD5 | Format-List
Get-FileHash -Path * -Algorithm SHA1 | Format-List
Get-FileHash -Path * -Algorithm SHA256 | Format-List
```

## Qué hice

1. **02/12/2026, 16:57–16:58** calculé los tres hashes de mi copia, la que me pasó Luismi.
2. **06/12/2026** los volví a calcular en disco, dos veces, y en las dos ejecuciones me dio lo mismo.

## Resultados

| Algoritmo | Mi copia | Maestra del custodio | Anotado por Alan | Con el custodio | Con Alan |
|---|---|---|---|---|---|
| MD5 | `dfdfba2231e3fa409676b1b737474288` | `dfdfba2231e3fa409676b1b737474288` | `dfdfba2231e3fa409676b1b737474208` | Coincide | No, falla el penúltimo carácter (8 frente a 0) |
| SHA-1 | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | Coincide | Coincide |
| SHA-256 | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d96` | Coincide | No, falla el último carácter (b frente a 6) |

## Conclusión

Los tres hashes de mi descarga coinciden con los de la imagen maestra que tiene Luismi. Con los que anotó Alan no coinciden el MD5 ni el SHA-256, pero el SHA-1 sí.

- **Errores y callejones sin salida:** PowerShell 5.1 solo acepta un algoritmo por llamada a `Get-FileHash`, si le pasas un array falla, así que hice una llamada por cada uno. El recálculo de la copia de 50 GiB tarda varios minutos.

Captura del 02/12/2026 (Europe/Madrid, recorte sin reloj en la barra de tareas): hashes de referencia de la actividad, los que anotó Alan (MD5 `dfdfba22…474208`, SHA-1 `f476a810…7d3c`, SHA-256 `66d6ee7a…320d96`).

![Hashes de referencia de la actividad, anotación de Alan](../capturas/capturas_gonzalo/p1-hashes-referencia-actividad.png)

Captura del 02/12/2026 16:57 (Europe/Madrid): `Get-FileHash -Path * -Algorithm MD5 | Format-List` sobre mi copia de `traidor.img`, con el MD5 resaltado.

![MD5 de la copia](../capturas/capturas_gonzalo/p0-hash-copia-md5.png)

Captura del 02/12/2026 16:57 (Europe/Madrid): `Get-FileHash -Path * -Algorithm SHA1 | Format-List` sobre mi copia, con el SHA-1 resaltado.

![SHA-1 de la copia](../capturas/capturas_gonzalo/p0-hash-copia-sha1.png)

Captura del 02/12/2026 16:58 (Europe/Madrid): `Get-FileHash -Path * -Algorithm SHA256 | Format-List` sobre mi copia, con el SHA-256 resaltado.

![SHA-256 de la copia](../capturas/capturas_gonzalo/p0-hash-copia-sha256.png)

## 1 · Preparación del caso en Autopsy

La actividad pide el caso con nombre `AFI-NombreApellido-P03` (sin tildes, eñes ni espacios), que se vea en las capturas de Autopsy, y los módulos que activo con el motivo. También la zona horaria del grupo, porque Autopsy muestra las horas en la zona del equipo donde analizo.

- **Caso:** `AFI-GonzaloGarciaVega-P03` con Autopsy 4.23.1. El nombre cumple y se ve en la barra de título de la captura de abajo, guardada el 02/12/2026.

Captura del 02/12/2026 (Europe/Madrid, recorte de la ventana de Autopsy sin reloj): barra de título con el caso `AFI-GonzaloGarciaVega-P03` y Autopsy 4.23.1.

![Barra de título con el caso AFI-GonzaloGarciaVega-P03 y Autopsy 4.23.1](../capturas/capturas_gonzalo/p0-autopsy-caso-visible.png)

- **Copia de trabajo como fuente de datos** (captura del 02/12/2026, 17:12): `C:\Users\usuario\Downloads\copia-traidor.img\traidor.img` como imagen de disco, todo por defecto: Time zone (GMT+1:00) Europe/Madrid, Sector size Auto Detect, "Ignore orphan files in FAT file systems" sin marcar y los "Hash Values (optional)" vacíos (el propio diálogo avisa de que así no se validan al añadir la fuente).

Captura del 02/12/2026 17:12 (Europe/Madrid): diálogo Add Data Source con la ruta de mi copia de trabajo y la zona (GMT+1:00) Europe/Madrid.

![Add Data Source: ruta de la copia de trabajo y zona Europe/Madrid](../capturas/capturas_gonzalo/p0-autopsy-fuente-datos.png)

- **Módulos que activé y por qué** (captura del 02/12/2026, 17:13, con "Run ingest modules on: All Files, Directories, and Unallocated Space"):

| Módulo | Por qué |
|---|---|
| Recent Activity | para ver la actividad reciente del usuario, navegación, ficheros recientes, jump lists: el uso personal y el posible viaje |
| Hash Lookup | para tener los hashes de los ficheros y comprobar la integridad |
| File Type Identification | para saber el tipo real del fichero aunque la extensión mienta |
| Extension Mismatch Detector | para ver ficheros renombrados u ocultos |
| Embedded File Extractor | para sacar los ficheros dentro de otros, como los adjuntos de correo |
| Keyword Search | para buscar los nombres de los proyectos (Ligueitor, Social Query, Palomitas) y cosas del viaje |
| Email Parser | para el correo del equipo, que es lo que me interesa por el envío de información a terceros |
| Encryption Detection | para ver si hay ficheros cifrados que escondan algo |

Captura del 02/12/2026 17:13 (Europe/Madrid): Configure Ingest con los módulos activados y Run ingest modules on: All Files, Directories, and Unallocated Space.

![Configure Ingest: módulos activados](../capturas/capturas_gonzalo/p0-autopsy-modulos-ingest.png)

- **Zona horaria del análisis:** el grupo trabaja en Europe/Madrid y en mis capturas Autopsy muestra (GMT+1:00) Europe/Madrid. Todas las horas del cuaderno van en esa zona y lo digo siempre.

- **Hora de cada paso:** la hora que apunto en los pasos es la de cuando hago la cosa, sacada del reloj de Windows que sale abajo a la derecha en cada captura (Europe/Madrid). Las horas de la evidencia (marcas MACB y `Date Accessed` de 2023) las apunto aparte en cada hallazgo.

- **Zona horaria del sistema investigado:** en el hive `SYSTEM`, la clave `TimeZoneInformation` tiene `TimeZoneKeyName` = `Romance Standard Time` (UTC+1, lo mismo que Europe/Madrid; en la captura también sale `ActiveTimeBias` −60). Eso es cómo estaba configurado el equipo analizado, aunque por sí solo no dice dónde estaba físicamente ni dónde estaba Richard.

Captura del 11/12/2026 12:42 (Europe/Madrid): visor de registros sobre el hive SYSTEM, clave TimeZoneInformation con TimeZoneKeyName = Romance Standard Time y ActiveTimeBias −60.

![Registro SYSTEM (visor de registros): clave TimeZoneInformation con TimeZoneKeyName = Romance Standard Time](../capturas/capturas_gonzalo/p0-autopsy-zona-horaria.png)

- **Errores y callejones sin salida:** el 11/12/2026 me di cuenta de que la captura del Registro SYSTEM la tenía puesta debajo del diálogo Add Data Source; moví el texto y las capturas para que cada una quedara en su sitio.

---

## Pregunta 1 · ¿La imagen es íntegra?

- **Pregunta:** comprobar si la imagen que entrega InnovaTech es íntegra y si mi copia de trabajo coincide con mi descarga y con los hashes de referencia de la actividad.

- **Artefacto:** la imagen `traidor.img` y mi descarga original (`Downloads\copia-traidor.img\traidor.img`, 53 687 091 200 bytes), comparadas con los hashes de referencia que da la actividad.

- **Herramienta y versión:** PowerShell 5.1 como Administrador con `Get-FileHash`, y Autopsy 4.23.1 para el módulo Data Source Integrity.

- **Qué hice (Europe/Madrid):**
  - 02/12/2026 16:57–16:58 calculé MD5, SHA-1 y SHA-256 de mi copia de `traidor.img`.
  - 06/12/2026 los volví a calcular en disco, dos ejecuciones independientes de PowerShell y las dos me dieron lo mismo.
  - Le pasé a Luismi los hashes de mi descarga y de mi copia para que los compare con la imagen maestra y los apunte en el registro de custodia.

- **Comando utilizado:**

```powershell
Get-FileHash -Path * -Algorithm MD5 | Format-List
Get-FileHash -Path * -Algorithm SHA1 | Format-List
Get-FileHash -Path * -Algorithm SHA256 | Format-List
```

  Una llamada por algoritmo, sobre mi copia de trabajo.

- **Qué salió:**

| Algoritmo | Mi copia | Autopsy (Data Source Integrity) | Custodio (maestra) | Alan |
|---|---|---|---|---|
| MD5 | `dfdfba2231e3fa409676b1b737474288` | `dfdfba2231e3fa409676b1b737474288` | `dfdfba2231e3fa409676b1b737474288` | `...474208` (difiere en el penúltimo carácter) |
| SHA-1 | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | Coincide |
| SHA-256 | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | `...320d96` (cambia en el último carácter) |

El SHA-1 coincide. El MD5 de Alan termina en 4208 y el mío en 4288, y el SHA-256 de Alan termina en 320d96 y el mío en 320d9b.

- **Conclusión:** la imagen es íntegra. Las herramientas y el custodio dan los mismos hashes que los míos y las únicas diferencias son las de los valores que anotó Alan, que son erratas.

- **Errores y callejones sin salida:** los hashes de referencia de la actividad no cuadraban con mi copia (MD5 …4208 frente a …4288 y SHA-256 …d96 frente a …d9b) y al principio parecía que la imagen no estaba íntegra. Lo traté como posible error de la referencia y lo comprobé: el SHA-1 coincide y mis tres hashes coinciden con la maestra de Luismi.

---

## Pregunta 2 · ¿Qué usuario usaba Richard y cuándo inició sesión por última vez?

-**Artefacto**: el `NTUSER.DAT` del perfil Richard (`C:\Users\Richard\NTUSER.DAT`) y sus metadatos NTFS (MACB y Security ID con RID 1001); el hive SAM (`C:\Windows\System32\config\SAM`) con `Users\<RID>` y `Names\<cuenta>`; y los ficheros de eventos `Security.evtx` y `System.evtx` (`C:\Windows\System32\winevt\Logs`).

-**Herramienta y versión**: Autopsy 4.23.1 (nodo OS Accounts y visor de registros sobre el hive SAM) y PowerShell 5.1 para los eventos exportados.

-**Comando exacto**: navego en Autopsy (árbol de ficheros y visor de registros sobre `vol3\Windows\System32\config\SAM`). 

-**Pasos** (hora de la máquina de análisis, Europe/Madrid):

1. 06/12/2026 12:20 — en el caso `AFI-GonzaloGarciaVega-P03`, fuente `traidor.img_1`: árbol de ficheros → `C:\Users\` y ahí los perfiles: All Users (2), Default (28), Default User (2), Public (11) y **Richard (45)**. El volumen del sistema es **vol3**, que corresponde a `C:`.

Captura del 06/12/2026 12:20 (Europe/Madrid): árbol de Usuarios con los perfiles (All Users (2), Default (28), Default User (2), Public (11), Richard (45)) y el perfil Richard con NTUSER.DAT y ntuser.dat.LOG1.

![Árbol de Usuarios, listado del perfil Richard con NTUSER.DAT y ntuser.dat.LOG1](../capturas/capturas_gonzalo/p2-perfil-richard-listado.png)

2. 06/12/2026 12:20–12:24 — entro en el perfil (`C:\Users\Richard\`) y miro la tabla y el File Metadata: `NTUSER.DAT` Modified 2023-02-22 22:56:41 CET y Change 2023-02-20 19:33:01 CET; `ntuser.dat.LOG1` con todo 2023-02-20 19:33:01 CET. En febrero CET es lo mismo que Europe/Madrid (UTC+1).

Captura del 06/12/2026 12:23–12:24 (Europe/Madrid): File Metadata de los ficheros del hive con el Security ID S-1-5-21-…-1001 (RID 1001).

![Panel File Metadata: Security ID S-1-5-21-…-1001 y nombres de fichero del hive](../capturas/capturas_gonzalo/p2-metadata-sid-1001.png)

3. 06/12/2026 12:23–12:24 — en el File Metadata de los ficheros del hive: Security ID `S-1-5-21-1553725313-1940681398-2383738127-1001` (RID 1001) y las marcas MFT (`estMFT`) Created/Modified/Accessed 2023-02-20 19:33:01.660986900.

Captura del 06/12/2026 12:23–12:24 (Europe/Madrid): File Metadata con las marcas MFT (estMFT) del hive.

![Panel File Metadata: marcas MFT estMFT de los ficheros del hive](../capturas/capturas_gonzalo/p2-metadata-mft-fechas.png)

4. 06/12/2026 13:33 — con el visor de registros sobre el SAM (`C:\Windows\System32\config`): `Users` con 000001F4, 000001F5, 000001F7, 000001F8 y 000003E9, y `Names` con Administrador, DefaultAccount, Invitado, **Richard** y WDAGUtilityAccount. Selecciono `Names\Richard`: Modification Time 2023-02-20 18:33:00 GMT+00:00, con un valor (Default) REG_BIN.

Captura del 11/12/2026 13:33 (Europe/Madrid): visor de registros sobre el SAM, clave Names\Richard con Modification Time 2023-02-20 18:33:00 GMT+00:00.

![Visor de registros de Autopsy: hive SAM, clave Names\Richard con Modification Time 2023-02-20 18:33:00 GMT+00:00](../capturas/capturas_gonzalo/p2-sam-cuenta-richard.png)

5. 11/12/2026 13:27 — visor sobre el SAM: clave `Users\000003E9` (0x3E9 = 1001, la cuenta de Richard) con Modification Time 2023-02-22 13:55:18 GMT+00:00 (= 14:55:18 CET) y los valores F, V, ForcePasswordReset, SupplementalCredentials y ResetData. En la tabla de `config` el fichero `SAM` sale Modified 2023-02-22 22:58:05 CET.

Captura del 11/12/2026 13:27 (Europe/Madrid): visor de registros sobre el SAM, clave Users\000003E9 con Modification Time 2023-02-22 13:55:18 GMT+00:00.

![Visor de registros de Autopsy: hive SAM, clave Users\000003E9 con Modification Time 2023-02-22 13:55:18 GMT+00:00](../capturas/capturas_gonzalo/p2-sam-richard-modificacion.png)

6. 11/12/2026 13:33 — nodo **OS Accounts**: cuenta `richard` con SID `S-1-5-21-1553725313-1940681398-2383738127-1001`, Object ID 358 y Home Directory `C:/Users/Richard`.

Captura del 11/12/2026 13:33 (Europe/Madrid): nodo OS Accounts con la cuenta richard, SID S-1-5-21-1553725313-1940681398-2383738127-1001 y Home Directory C:/Users/Richard.

![Nodo OS Accounts de Autopsy: cuenta richard con SID S-1-5-21-1553725313-1940681398-2383738127-1001 y Home Directory C:/Users/Richard](../capturas/capturas_gonzalo/p2-os-accounts-richard.png)

7. 14/12/2026 16:42 — en el árbol de ficheros, `C:\Windows\System32\winevt\Logs`, File Metadata de `Security.evtx`: Size 5312512, Modified/Accessed/Changed 2023-02-22 22:59:59 CET, Created 2023-02-20 19:27:39 CET, MD5 `ecea0732413eeab5efa922aa5953cb6f`, SHA-256 `cf4ddf6bfcfec09488796f6b94dc8e187eab1689206764d65d4d37baabec60ab1`, Hash Lookup Results UNKNOWN.

Captura del 14/12/2026 16:42 (Europe/Madrid): File Metadata de Security.evtx con Size, marcas CET y los hashes completos.

![File Metadata de Security.evtx (C:\Windows\System32\winevt\Logs): Size 5312512, Modified/Accessed/Changed 2023-02-22 22:59:59 CET, Created 2023-02-20 19:27:39 CET, MD5 ecea0732413eeab5efa922aa5953cb6f, SHA-256 cf4ddf6b…60ab1, Hash Lookup Results UNKNOWN](../capturas/capturas_gonzalo/p2-security-evt.png)

8. 14/12/2026 16:43 — lo mismo con `System.evtx`: Size 1118208, Modified/Accessed/Changed 2023-02-22 22:59:59 CET, Created 2023-02-20 19:27:39 CET, MD5 `68766ef1c469f0b36a135bfdcc4dca81`, SHA-256 `a0b71004bb00aa5daf0e72cf045bed650d32cca62893d2a87d65cfaeacc79e8f`, Hash Lookup Results UNKNOWN. El contenido de los eventos (4624/4634/4647 y 6005/6006/1074) me queda pendiente de leer.

Captura del 14/12/2026 16:43 (Europe/Madrid): File Metadata de System.evtx con Size, marcas CET y los hashes completos.

![File Metadata de System.evtx (C:\Windows\System32\winevt\Logs): Size 1118208, Modified/Accessed/Changed 2023-02-22 22:59:59 CET, Created 2023-02-20 19:27:39 CET, MD5 68766ef1c469f0b36a135bfdcc4dca81, SHA-256 a0b71004…9e8f, Hash Lookup Results UNKNOWN](../capturas/capturas_gonzalo/p2-system-evt.png)

---

## Pregunta 3 · ¿Nombre del equipo y versión del sistema operativo?

-**Artefacto**: el artefacto `Operating System Information` de Autopsy y, como segunda fuente, los hives `SYSTEM` (`C:\Windows\System32\config\SYSTEM`) con la clave `ComputerName`, y `SOFTWARE` (`C:\Windows\System32\config\SOFTWARE`) con `Windows NT\CurrentVersion`.

-**Herramienta y versión**: Autopsy 4.23.1, nodo Operating System Information y visor de registros sobre los hives.

-**Comando exacto**: navego en Autopsy (Data Sources → traidor.img_1 → Data Artifacts → Operating System Information); para este artefacto no lancé ningún comando de línea.

-**Pasos** (Europe/Madrid):

1. 06/12/2026 13:05 — nodo Operating System Information (1 result) en el caso `AFI-GonzaloGarciaVega-P03` y leo la tabla Result de abajo.

Captura del 06/12/2026 13:05 (Europe/Madrid): nodo Operating System Information con LADRONERA, Windows 10 Pro Education N, AMD64 y Owner Richard.

![Operating System Information: nombre del equipo LADRONERA, Windows 10 Pro Education N, AMD64, Owner Richard](../capturas/capturas_gonzalo/p3-equipo-so.png)

2. 11/12/2026 13:59 — segunda fuente, visor de registros sobre `SYSTEM` (`C:\Windows\System32\config\SYSTEM`): clave `ComputerName` y valor `ComputerName` = `LADRONERA`.

Captura del 11/12/2026 13:59 (Europe/Madrid): visor de registros sobre SYSTEM, clave ComputerName con valor LADRONERA.

![Visor de registros, hive SYSTEM: clave ComputerName con valor LADRONERA](../capturas/capturas_gonzalo/p3-system-computer-name.png)

3. 11/12/2026 14:03 — lo mismo sobre `SOFTWARE`: clave `Windows NT\CurrentVersion` con `ProductName` = `Windows 10 Pro Education N`, `DisplayVersion` = `22H2`, `ReleaseId` = `2009`, `UBR` = `2604` (0x00000a2c), `ProductId` = `00378-50000-00001-AA619` y `RegisteredOwner` = `Richard`.

Captura del 11/12/2026 14:03 (Europe/Madrid): visor de registros sobre SOFTWARE, clave Windows NT\CurrentVersion con ProductName, DisplayVersion y RegisteredOwner Richard.

![Visor de registros, hive SOFTWARE: clave Windows NT\CurrentVersion con ProductName Windows 10 Pro Education N, DisplayVersion 22H2 y RegisteredOwner Richard](../capturas/capturas_gonzalo/p3-version-windows.png)

-**Qué salió**: Name = `LADRONERA`; Program Name = `Windows 10 Pro Education N`; Processor Architecture = `AMD64` (64 bits); Product ID = `00378-50000-00001-AA619`; Path = `C:\Windows`; Temporary Files Directory = `%SystemRoot%\TEMP`; Owner = `Richard`; Source = Recent Activity.

-**Conclusión**: el equipo se llama **LADRONERA** y tiene **Windows 10 Pro Education N** de 64 bits (AMD64). Lo de Path `C:\Windows` confirma que vol3 era el `C:` del equipo, y Owner `Richard` confirma el perfil de la pregunta 2.

-**Segunda fuente**: los hives leídos con el visor de registros de Autopsy sobre `C:\Windows\System32\config`, que es una vía independiente del artefacto: `SYSTEM` → `ComputerName` = `LADRONERA`, y `SOFTWARE` → `Windows NT\CurrentVersion` con `ProductName`, `DisplayVersion`, `ReleaseId`, `UBR` y `ProductId` que confirman la versión. `RegisteredOwner` = `Richard` refuerza lo de la pregunta 2. Capturas del 11/12/2026 en el bloque de abajo.

-**Errores y callejones sin salida**: al principio dejé la segunda fuente como pendiente de leer los hives "fuera de Autopsy"; el 11/12/2026 lo corregí, porque el visor de registros de Autopsy sobre `SYSTEM` y `SOFTWARE` ya es una vía distinta del artefacto `Operating System Information` y me vale como segunda fuente (`p3-system-computer-name.png` y `p3-version-windows.png`).

---

## Pregunta 4 · ¿Conectó alguna memoria USB, cuál y cuándo?

-**Artefacto**: el nodo **USB Device Attached (3)** de Autopsy; el hive `SYSTEM` (`C:\Windows\System32\config\SYSTEM`) con las claves `USBSTOR` y `USB`; el `NTUSER.DAT` de Richard (`C:\Users\Richard\NTUSER.DAT`) con `MountPoints2`; y el artefacto `Recent Documents` con los atajos que apuntan a `E:`.

-**Herramienta y versión**: Autopsy 4.23.1 (nodo USB Device Attached, visor de registros sobre los hives y nodo Recent Documents).

-**Comando exacto**: navego en Autopsy (Data Sources → traidor.img_1 Host → Data Artifacts → USB Device Attached; visor de registros sobre `C:\Windows\System32\config\SYSTEM` y `C:\Users\Richard\NTUSER.DAT`). Aquí tampoco lancé comandos de línea.

-**Pasos** (Europe/Madrid):

1. 11/12/2026 16:46–16:51 — nodo **USB Device Attached (3)**: tres filas, todas del hive `C:\Windows\System32\config\SYSTEM`: (a) ROOT_HUB30, Device ID `4&24054718&0&0`, Date/Time 2023-02-22 22:58:13 CET; (b) **Kingston Technology**, Device Model `DataTraveler 100 G3/G4/SE9 G2/50`, Device ID `002618525C8EF0B0E87D2853`, Date/Time **2023-02-22 01:27:42 CET**; (c) VirtualBox, Device Model `USB Tablet`, Device ID `5&12c8f4c0&0&1`, Date/Time 2023-02-22 22:58:14 CET.

Captura del 11/12/2026 16:51 (Europe/Madrid): nodo USB Device Attached con la fila Kingston resaltada (Date/Time 2023-02-22 01:27:42 CET) y su panel Data Artifacts.

![Nodo USB Device Attached de Autopsy: fila Kingston Technology DataTraveler 100 G3/G4/SE9 G2/50, Device ID 002618525C8EF0B0E87D2853, Date/Time 2023-02-22 01:27:42 CET](../capturas/capturas_gonzalo/p4-usb-autopsy-kingston.png)

Captura del 11/12/2026 16:46–16:51 (Europe/Madrid): la fila ROOT_HUB30 (root hub del host, no memoria).

![Nodo USB Device Attached de Autopsy: fila ROOT_HUB30, Device ID 4&24054718&0&0 (root hub del host, no memoria)](../capturas/capturas_gonzalo/p4-usb-autopsy-roothub.png)

Captura del 11/12/2026 16:46–16:51 (Europe/Madrid): la fila VirtualBox USB Tablet (controlador virtual, no memoria).

![Nodo USB Device Attached de Autopsy: fila VirtualBox USB Tablet, Device ID 5&12c8f4c0&0&1 (controlador virtual, no memoria)](../capturas/capturas_gonzalo/p4-usb-autopsy-virtualbox.png)

2. 11/12/2026 16:54–16:56 — nodo **Recent Documents**: `social-query.Lnk` con Path `E:\social-query.7z` y Date Accessed **2023-02-22 18:05:58 CET** (ruta original `C:\Users\Richard\AppData\Roaming\Microsoft\Windows\Recent\social-query.Lnk`) y `Mantemento (E).Lnk` con Path `E:\` y Date Accessed 2023-02-22 01:28:06 CET. El Metadata del Lnk da Created 2023-02-22 18:05:58 CET, Modified/Changed 18:06:55 CET y MD5 `9b3257420fda43a595ec620941bed37b`.

Captura del 11/12/2026 16:54–16:56 (Europe/Madrid): nodo Recent Documents con social-query.Lnk (Path E:\social-query.7z, Date Accessed 2023-02-22 18:05:58 CET) y Mantemento (E).Lnk (Path E:\, 01:28:06 CET).

![Nodo Recent Documents: social-query.Lnk con Path E:\\social-query.7z y Date Accessed 2023-02-22 18:05:58 CET; Mantemento (E).Lnk con Path E:\\](../capturas/capturas_gonzalo/p4-recent-documents-e-social-query.png)

Captura del 11/12/2026 16:54–16:56 (Europe/Madrid): Metadata de social-query.Lnk (Created/Modified/Changed y MD5).

![Panel Metadata de social-query.Lnk: Created 2023-02-22 18:05:58 CET, Modified 18:06:55 CET, MD5 9b3257420fda43a595ec620941bed37b](../capturas/capturas_gonzalo/p4-metadata-lnk-social-query.png)

3. 11/12/2026 17:06 — visor de registros sobre `SYSTEM`: clave `MountedDevices` con `\DosDevices\C:`, `\DosDevices\D:` y `\DosDevices\E:` y los GUID de volumen `{3947eff2-b14c-11ed-bd20-806e…}` y `{6ea50e59-b155-11ed-bd23-0800…}`. El valor binario de `\DosDevices\E:` lleva dentro el texto `USBSTOR#Disk&Ven_Kingston…`, o sea que la `E:` era la Kingston.

Captura del 11/12/2026 17:06 (Europe/Madrid): visor de registros sobre SYSTEM, clave MountedDevices; el binario de DosDevices\E: lleva la cadena USBSTOR#Disk&Ven_Kingston.

![Visor de registros, hive SYSTEM: clave MountedDevices con DosDevices\C:, DosDevices\D: y DosDevices\E:; el binario de E: contiene USBSTOR#Disk&Ven_Kingston](../capturas/capturas_gonzalo/p4-system-mounteddevices-dosdevices-e.png)

4. 11/12/2026 17:12 — visor de registros sobre el `NTUSER.DAT`: clave `MountPoints2` (Modification Time 2023-02-20 20:09:50 GMT+00:00 = 21:09:50 CET) con `CPC`, `{1905a532-…}`, `{3947eff2-…}` y `{6ea50e59-…}`, los mismos GUID que en `MountedDevices` pero vistos desde el hive del usuario.

Captura del 11/12/2026 17:12 (Europe/Madrid): visor de registros sobre el NTUSER.DAT de Richard, clave MountPoints2 con los GUID de volumen (Modification Time 2023-02-20 20:09:50 GMT+00:00).

![Visor de registros, hive NTUSER.DAT de Richard: clave MountPoints2 con los GUID de volumen {3947eff2-…} y {6ea50e59-…}, Modification Time 2023-02-20 20:09:50 GMT+00:00](../capturas/capturas_gonzalo/p4-ntuser-mountpoints2-richard.png)

5. 11/12/2026 17:17–17:21 — visor sobre `SYSTEM`: clave `USBSTOR\Disk&Ven_Kingston&Prod_DataTraveler_3.0&Rev_…\002618525C8EF0B0E87D2853&0` con Modification Time **2023-02-20 20:09:49 GMT+00:00 = 21:09:49 CET** (primera conexión); dentro, `Properties\0064` y `0065` con la misma hora y `Properties\0066` con **2023-02-22 00:27:42 GMT+00:00 = 01:27:42 CET** (segunda conexión). La clave del dispositivo tiene 12 valores, entre ellos `FriendlyName` = `Kingston DataTraveler 3.0 USB Device`, `HardwareID` = `USBSTOR\DiskKingstonDataTraveler_3.0___,USB…`, `Service` = `disk` y `Mfg` = `@disk.inf,%genmanufacturer%;`.

Captura del 11/12/2026 17:17–17:21 (Europe/Madrid): visor de registros sobre SYSTEM, subclave USBSTOR del Kingston con Modification Time 2023-02-20 20:09:49 GMT+00:00 (primera conexión).

![Visor de registros, hive SYSTEM: clave USBSTOR con la subclave Disk&Ven_Kingston&Prod_DataTraveler_3.0…\002618525C8EF0B0E87D2853&0, Modification Time 2023-02-20 20:09:49 GMT+00:00](../capturas/capturas_gonzalo/p4-usbstor-kingston-clave-equipo.png)

Captura del 11/12/2026 17:17–17:21 (Europe/Madrid): USBSTOR…\Properties\0064 con valor REG_BIN.

![Visor de registros, hive SYSTEM: USBSTOR…\Properties\0064 con valor REG_BIN, Modification Time 2023-02-20 20:09:49 GMT+00:00](../capturas/capturas_gonzalo/p4-usbstor-properties-0064.png)

Captura del 11/12/2026 17:17–17:21 (Europe/Madrid): USBSTOR…\Properties\0065 con el mismo valor.

![Visor de registros, hive SYSTEM: USBSTOR…\Properties\0065 con el mismo valor REG_BIN, Modification Time 2023-02-20 20:09:49 GMT+00:00](../capturas/capturas_gonzalo/p4-usbstor-properties-0065.png)

Captura del 11/12/2026 17:17–17:21 (Europe/Madrid): USBSTOR…\Properties\0066 con Modification Time 2023-02-22 00:27:42 GMT+00:00 (segunda conexión).

![Visor de registros, hive SYSTEM: USBSTOR…\Properties\0066 con Modification Time 2023-02-22 00:27:42 GMT+00:00 (segunda conexión)](../capturas/capturas_gonzalo/p4-usbstor-properties-0066-22feb.png)

Captura del 11/12/2026 17:17–17:21 (Europe/Madrid): la clave del dispositivo con 12 valores, entre ellos FriendlyName Kingston DataTraveler 3.0 USB Device.

![Visor de registros, hive SYSTEM: clave del dispositivo USBSTOR 002618525C8EF0B0E87D2853&0 con 12 valores, FriendlyName Kingston DataTraveler 3.0 USB Device](../capturas/capturas_gonzalo/p4-usbstor-kingston-valores.png)

6. 11/12/2026 17:24 — visor sobre `SYSTEM`: clave `USB` (3 subclaves, Modification Time 2023-02-20 20:09:49 GMT+00:00): `ROOT_HUB30\4&24054718&0&0`, `VID_0951&PID_1666\002618525C8EF0B0E87D2853` (VID 0951 = Kingston, PID 1666 = DataTraveler 3.0) y `VID_80EE&PID_0021\5&12c8f4c0&0&1` (VID 80EE = VirtualBox).

Captura del 11/12/2026 17:24 (Europe/Madrid): clave USB con ROOT_HUB30, VID_0951&PID_1666 (Kingston) y VID_80EE&PID_0021 (VirtualBox).

![Visor de registros, hive SYSTEM: clave USB con subclaves ROOT_HUB30, VID_0951&PID_1666 (Kingston) y VID_80EE&PID_0021 (VirtualBox)](../capturas/capturas_gonzalo/p4-system-clave-usb-vid-pid.png)

-**Qué salió**: el nodo lista tres dispositivos pero solo uno es una memoria que conectara el usuario: **Kingston DataTraveler** (modelo del nodo `DataTraveler 100 G3/G4/SE9 G2/50` y `FriendlyName` `Kingston DataTraveler 3.0 USB Device`), con instancia `002618525C8EF0B0E87D2853` y VID `0951`/PID `1666`. Las otras dos filas no son memorias: `ROOT_HUB30` es el root hub del equipo y `VirtualBox USB Tablet` el controlador virtual. La memoria se montó como **`E:`** (`MountedDevices` con `\DosDevices\E:` y la cadena `USBSTOR#Disk&Ven_Kingston…`, y los mismos GUID en `MountPoints2`). Richard la usó: `Mantemento (E).Lnk` (raíz `E:\`) el 2023-02-22 01:28:06 CET y `social-query.Lnk` (`E:\social-query.7z`) el 2023-02-22 18:05:58 CET. Las conexiones quedan en dos momentos: **2023-02-20 21:09:49 CET** (primera escritura de USBSTOR/USB/MountPoints2, 20:09:49 GMT+00:00) y **2023-02-22 01:27:42 CET** (`Properties\0066` reescrito, 00:27:42 GMT+00:00, que cuadra con el Date/Time del nodo y con el accessed de `Mantemento (E).Lnk` a 01:28:06 CET).

-**Conclusión**: sí conectó una memoria USB, una **Kingston DataTraveler 3.0** (DataTraveler 100 G3/G4/SE9 G2/50, instancia `002618525C8EF0B0E87D2853`), la primera vez el **2023-02-20 ~21:09 CET** y otra el **2023-02-22 ~01:27 CET** (Europe/Madrid), con la letra `E:`. Esa unidad se usó esa madrugada (raíz `E:\`) y el 22/02 por la tarde para abrir `E:\social-query.7z`. Las otras dos entradas del nodo (ROOT_HUB30 y VirtualBox USB Tablet) las descarto, son el root hub y el controlador virtual.

-**Segunda fuente**: las tres vías cuadran: el nodo USB Device Attached (fila Kingston con Date/Time 2023-02-22 01:27:42 CET), el hive `SYSTEM` (claves `USBSTOR` y `USB` con VID_0951&PID_1666, `FriendlyName`, la instancia y Modification Times 20/02 20:09:49 y 22/02 00:27:42 GMT+00:00, más `MountedDevices` que asocia `\DosDevices\E:` a la cadena de la Kingston) y el hive del usuario (`MountPoints2` con los mismos GUID) junto con Recent Documents (los atajos a `E:\` y `E:\social-query.7z`). Las horas cuadran sin contradicción: 00:27:42 GMT+00:00 del hive = 01:27:42 CET del nodo = 01:28:06 CET del accessed de `Mantemento (E).Lnk`. No hizo falta mirar `setupapi.dev.log` porque el registro del sistema y el del usuario ya se corroboran.

-**Errores y callejones sin salida**: al principio leí las tres filas del nodo como tres memorias y no lo son, ROOT_HUB30 y VirtualBox USB Tablet no son memorias del usuario. El Date/Time 2023-02-22 22:58 CET de esas dos filas tampoco es una conexión, es la hora a la que se escribió el hive al apagar; las fechas de conexión de verdad las saqué de las claves del registro (20/02 21:09 CET y 22/02 01:27 CET). Me queda como opcional mirar `setupapi.dev.log` (`C:\Windows\INF\setupapi.dev.log`) para ver la instalación del driver con su fecha.

---

## Pregunta 5 · ¿Usaba el equipo para fines personales en horario laboral (fútbol, rock, películas)?

-**Artefacto**: los nodos **Web Search (80)** y **Web History (496)** de Autopsy, que salen de los historiales del perfil de Richard: `History` de Opera (`C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History`), `places.sqlite` de Firefox (`C:\Users\Richard\AppData\Roaming\Mozilla\Firefox\Profiles\mt13hmm…\places.sqlite`).

-**Herramienta y versión**: Autopsy 4.23.1 (nodos Web Search y Web History, paneles Listing y Visit Details).

-**Comando exacto**: navego en Autopsy (Data Sources → traidor.img_1 Host → Data Artifacts → Web Search / Web History). No lancé comandos de línea.

-**Pasos** (Europe/Madrid):

1. 11/12/2026 17:33–17:34 — nodo **Web Search (80)**, filas del `History` de Opera con Domain/Text/Program/Date Accessed: `youtube.com` "rock songs" 2023-02-22 15:11:19 CET y "rock playlist" 15:11:26 CET (Opera). Abajo el panel me confirma Term/Time/Domain/Program Name de la fila que selecciono.

Captura del 11/12/2026 17:33–17:34 (Europe/Madrid): nodo Web Search, filas del History de Opera ("rock songs"/"rock playlist", youtube.com, 2023-02-22 15:11 CET).

![Nodo Web Search (80): búsquedas "rock songs" y "rock playlist" en youtube.com con Opera, 2023-02-22 15:11 CET; fuente History de Opera](../capturas/capturas_gonzalo/p5-web-search-rock-songs-fuente-operA.png)

Captura del 11/12/2026 17:33–17:34 (Europe/Madrid): fila seleccionada "rock playlist" con su detalle (Term/Time/Domain/Program Name).

![Nodo Web Search: fila seleccionada "rock playlist", youtube.com, Opera, 2023-02-22 15:11:26 CET](../capturas/capturas_gonzalo/p5-web-search-rock-playlist-operA.png)

2. 11/12/2026 17:36 — mismo nodo, filas de `places.sqlite` (Firefox): `google.com` "trabajo basura español download" 2023-02-22 15:29:30 CET (FireFox Analyzer), del fichero `C:\Users\Richard\AppData\Roaming\Mozilla\Firefox\Profiles\mt13hmm…\places.sqlite`.

Captura del 11/12/2026 17:36 (Europe/Madrid): nodo Web Search, places.sqlite de Firefox ("trabajo basura español download", google.com, 15:29:30 CET).

![Nodo Web Search: places.sqlite de Firefox con "trabajo basura español download" google.com 2023-02-22 15:29:30 CET](../capturas/capturas_gonzalo/p5-web-search-trabajo-basura-firefox.png)

3. 11/12/2026 17:41 — mismo nodo (Opera): `google.com` "barsa" **2023-02-21 14:13:47 CET** (dos filas); `google.com` "youtube" 2023-02-22 15:11:02 CET.

Captura del 11/12/2026 17:41 (Europe/Madrid): nodo Web Search, "barsa" en google.com (Opera, 2023-02-21 14:13:47 CET).

![Nodo Web Search: "barsa" en google.com con Opera 2023-02-21 14:13:47 CET](../capturas/capturas_gonzalo/p5-web-search-barsa-youtube-operA.png)

4. 11/12/2026 17:44 — nodo **Web History (496)**, filas de `places.sqlite` (Firefox): `bersha.com/es/h-woman.html` 2023-02-22 15:41:16 CET con Title "Ropa, Zapatos y Accessorios de Mujer | Bershka España" y referrer de afiliación (tradedoubler/donkeydeal).

Captura del 11/12/2026 17:44 (Europe/Madrid): nodo Web History, bersha.com con referrer de afiliación (22/02 15:41:16 CET).

![Nodo Web History (496): places.sqlite Firefox con bersha.com "Ropa, Zapatos y Accessorios de Mujer | Bershka España" 2023-02-22 15:41:16 CET y afiliación tradedoubler](../capturas/capturas_gonzalo/p5-web-history-bershka-firefox.png)

5. 11/12/2026 17:45–17:46 — mismo nodo: `cine24h.net/movie/trabajo-basura/` 2023-02-22 15:29:41 CET con Title "Trabajo Basura (Office Space) – CINE24H | PELICULAS Y SERIES ONLINE GRATIS FULL HD 2023" y referrer `google.com`; `rebellemulele.org/foro/filmoteca-ficcion/tema3105.html` 15:29:37 CET con Title "Trabajo basura (Mike Judge, 1999) : Filmoteca de ficción"; y filas de `amazon.es` 15:31:48–15:31:54 CET.

Captura del 11/12/2026 17:45–17:46 (Europe/Madrid): nodo Web History, cine24h.net "Trabajo Basura (Office Space)" (15:29:41 CET) y filas de amazon.es.

![Nodo Web History: cine24h.net/movie/trabajo-basura "PELICULAS Y SERIES ONLINE GRATIS FULL HD 2023" 2023-02-22 15:29:41 CET con referrer google; filas amazon.es](../capturas/capturas_gonzalo/p5-web-history-cine24h-trabajo-basura.png)

Captura del 11/12/2026 17:45–17:46 (Europe/Madrid): nodo Web History, rebellemulele.org filmoteca (15:29:37 CET).

![Nodo Web History: rebellemulele.org filmoteca "Trabajo basura (Mike Judge, 1999)" 2023-02-22 15:29:37 CET con referrer google](../capturas/capturas_gonzalo/p5-web-history-rebellemulele-filmoteca.png)

6. 11/12/2026 17:47 — mismo nodo: `sport.es/es/noticias/barca/momento-clave…` 2023-02-22 17:26:50 CET con Title "Lesión Dembélé | Momento clave para la vuelta de Dembélé" (Opera); más `sport.es` 17:31:15, "dybala-queda…" 17:27:02 y "neymar-juega…" 17:30:30 CET.

Captura del 11/12/2026 17:47 (Europe/Madrid): nodo Web History, sport.es/barca "Lesión Dembélé" (17:26:50 CET) y más filas del barça.

![Nodo Web History: sport.es/es/noticias/barca "Lesión Dembélé | Momento clave para la vuelta de Dembélé" 2023-02-22 17:26:50 CET; dybala, neymar y sport.es](../capturas/capturas_gonzalo/p5-web-history-sport-es-barca.png)

7. 11/12/2026 17:48–17:54 — mismo nodo: `youtube.com/watch` de rock en Opera: "Back in Black - AC/DC (Sub Español)" 2023-02-22 15:11:34 CET; "R.E.M. - Losing My Religion - Subtitulada en español e inglés" 16:23:47 CET; y la cadena de vídeos 15:11–16:36 CET (results?search_query=rock…, Bon Jovi, Pink Floyd, Metallica, Dream, Oasis, BLACK…, The Cr…, Kiss-R…, Green…, Run To…, LED ZE…).

Captura del 11/12/2026 17:48–17:54 (Europe/Madrid): nodo Web History, youtube.com/watch "R.E.M. - Losing My Religion" (16:23:47 CET) y cadena de rock.

![Nodo Web History: youtube.com/watch "R.E.M. - Losing My Religion" 2023-02-22 16:23:47 CET con Opera y cadena de vídeos de rock](../capturas/capturas_gonzalo/p5-web-history-youtube-rem-operA.png)

Captura del 11/12/2026 17:48–17:54 (Europe/Madrid): nodo Web History, youtube.com/watch "Back in Black - AC/DC" (15:11:34 CET).

![Nodo Web History: youtube.com/watch "Back in Black - AC/DC (Sub Español)" 2023-02-22 15:11:34 CET con Opera; results?search_query=rock](../capturas/capturas_gonzalo/p5-web-history-youtube-acdc-operA.png)

8. 11/12/2026 17:55 — mismo nodo: `btcdirect.eu/es-es/bitcoin-wallet` 2023-02-22 14:59:06 CET con Title "Bitcoin wallet - Crear cuenta bitcoin - Elige tu monedero | BTC Direct" y búsqueda `google.com` "bitcoin" 14:59:03 CET (Opera).

Captura del 11/12/2026 17:55 (Europe/Madrid): nodo Web History, btcdirect.eu "Bitcoin wallet - BTC Direct" (14:59:06 CET).

![Nodo Web History: btcdirect.eu/es-es/bitcoin-wallet "Bitcoin wallet - BTC Direct" 2023-02-22 14:59:06 CET con Opera](../capturas/capturas_gonzalo/p5-web-history-btcdirect-bitcoin.png)

9. 11/12/2026 17:59 — mismo nodo, filas de `places.sqlite` (Firefox): `amazon.es/Elements-Desktop-WDBWLG…` 2023-02-22 15:33:18 CET con Title "Western Digital Elements - Disco duro externo de sobremesa de 10 TB con USB 3.0, Color Negro : Amazon.es: Informática"; "Seagate-Touch-Negro" 15:33:28 y "Seagate-Expansion-STKP100…" 15:33:40 CET; búsquedas internas `amazon.es/s?k=discos+duros+10tb` 15:31:54 CET.

Captura del 11/12/2026 17:59 (Europe/Madrid): nodo Web History, amazon.es discos duros externos (WD Elements 10 TB y Seagate; 15:31–15:33 CET).

![Nodo Web History: amazon.es "Western Digital Elements - Disco duro externo 10 TB" 2023-02-22 15:33:18 CET y Seagate Touch/Expansion; búsqueda "discos duros + 10tb"](../capturas/capturas_gonzalo/p5-web-history-amazon-discos-duros.png)

10. 11/12/2026 18:00 — nodo Web Search: `youtube.com` "spider cule" **2023-02-21 14:29:31 CET** (Opera).

Captura del 11/12/2026 18:00 (Europe/Madrid): nodo Web Search, "spider cule" (Opera, 21/02 14:29:31 CET).

![Nodo Web Search: "spider cule" youtube.com Opera 2023-02-21 14:29:31 CET](../capturas/capturas_gonzalo/p5-web-search-spidercule-rock-classic.png)

11. 11/12/2026 19:33 — nodo **Web History (496)**, filas del `History` de Opera, cadena del 21/02: `youtube.com/results?search_query=spide…` 2023-02-21 14:29:31 CET (Title "spider cule -"), canal `youtube.com/@SpiderCule` 14:29:35 CET y la fila `youtube.com/watch?v=gqAlDkFmcKA…` **2023-02-21 14:29:54 CET** con Title ""ME HE PERDIDO SOLO 10 PARTIDOS DEL BARÇA EN MI VIDA"| ENTREVISTA A ZERF - YouTube" (Visit Details: Domain `youtube.com`, Program Name Opera); más `youtube.com/watch?v=FdwjXMJlc6k…` y `youtube.com/watch?v=7BbEkLrPX08…` 16:07:08 CET (Titles "ILAIX MORI…", referrer el vídeo del barça) y `youtube.com/watch?v=RxtTBto_cHzg…` 16:28:09 CET (Title "ENTREVISTA"); y `https://www.youtube.com/` 2023-02-22 15:11:07 CET.

Captura del 11/12/2026 19:33 (Europe/Madrid): nodo Web History, cadena del 21/02 (Opera): búsqueda "spider cule", canal @SpiderCule y el vídeo "ME HE PERDIDO SOLO 10 PARTIDOS DEL BARÇA EN MI VIDA | ENTREVISTA A ZERF".

![Nodo Web History (496): cadena del 21/02 con Opera — búsqueda "spider cule" (14:29:31), canal @SpiderCule (14:29:35) y visionado "ME HE PERDIDO SOLO 10 PARTIDOS DEL BARÇA EN MI VIDA | ENTREVISTA A ZERF" (14:29:54 CET); más ILAIX MORI (16:07) y ENTREVISTA (16:28)](../capturas/capturas_gonzalo/p5-web-history-youtube-barca-zeref-operA.png)

-**Qué salió**: en los historiales de Opera y Firefox de Richard hay actividad personal dentro de la ventana laboral (lunes a viernes, 09:00–18:00, Europe/Madrid) en las tres categorías que pregunta el cliente: **fútbol** (búsqueda "barsa" el 21/02 14:13, el vídeo del barça y "spider cule" en YouTube el 21/02 14:29–16:28, y sport.es con Dembélé, Dybala y Neymar el 22/02 17:26–17:31); **rock** (búsquedas "rock songs" y "rock playlist" el 22/02 15:11 y vídeos de YouTube de AC/DC, Bon Jovi, Pink Floyd, Metallica, Oasis y R.E.M. ese mismo día de 15:11 a 16:36); y **películas** (búsqueda "trabajo basura español download" el 22/02 15:29 y las webs cine24h.net y rebellemulele.org con "Trabajo basura / Office Space"). Además hay otras cosas personales dentro de esa ventana: Amazon (discos duros de 10 TB, 15:31–15:33), Bershka (15:41) y el monedero bitcoin de BTC Direct (14:59). Los días que cuentan son el 21/02 (martes) y el 22/02 (miércoles), los dos laborables.

-**Cronología de lo que vio Richard** (horas de la evidencia, Europe/Madrid, solo lo que cae dentro de lunes a viernes 09:00–18:00):
- 21/02/2023 14:13–16:28 CET — "barsa" en google, "spider cule" y el vídeo "ME HE PERDIDO SOLO 10 PARTIDOS DEL BARÇA EN MI VIDA | ENTREVISTA A ZERF" en YouTube (14:29:31, 14:29:54), y el resto de vídeos del barça hasta las 16:28 (Opera).
- 22/02/2023 14:59 CET — "bitcoin" en google y la web `btcdirect.eu` (Opera).
- 22/02/2023 15:11–16:36 CET — "rock songs" y "rock playlist" y una cadena de vídeos de rock: AC/DC "Back in Black" (15:11:34), Bon Jovi, Pink Floyd, Metallica, Oasis y R.E.M. "Losing My Religion" (16:23:47) (Opera).
- 22/02/2023 15:29 CET — "trabajo basura español download" en google y las webs `rebellemulele.org` y `cine24h.net` con la película "Trabajo Basura" (Firefox).
- 22/02/2023 15:31–15:41 CET — Amazon (discos duros WD Elements de 10 TB y Seagate) y Bershka (Firefox).
- 22/02/2023 17:26–17:31 CET — fútbol: `sport.es` con Dembélé, Dybala y Neymar (Opera).

-**Conclusión**: sí. Tomando el horario laboral que acordamos en el grupo, lunes a viernes de 09:00 a 18:00 (Europe/Madrid), el equipo se usó para cosas personales dentro de esa ventana los días 21/02 (mar) y 22/02 (mié) de 2023 (21/02 14:13–16:28 y 22/02 14:59–17:31 CET, los dos días laborables y dentro de las 09:00–18:00): fútbol (barça/barsa, el vídeo "ME HE PERDIDO SOLO 10 PARTIDOS DEL BARÇA EN MI VIDA | ENTREVISTA A ZERF" el 21/02 y sport.es el 22/02), rock (YouTube: AC/DC, R.E.M., playlist de rock) y películas (cine24h.net y rebellemulele.org con "Trabajo basura / Office Space"), además de Amazon, Bershka y BTC Direct.

-**Segunda fuente**: cada categoría la tengo por dos artefactos del mismo perfil: los términos del nodo **Web Search** (Opera `History`: "rock songs"/"rock playlist"/"barsa"/"spider cule"; Firefox `places.sqlite`: "trabajo basura español download") y las URLs del nodo **Web History** (`youtube.com/watch` AC/DC y R.E.M., `sport.es/es/noticias/barca`, `cine24h.net` y `rebellemulele.org`, `amazon.es` y `bersha.com`). Las búsquedas "rock songs/rock playlist" y la cadena de vídeos de rock son lo mismo visto por dos artefactos; "barsa" y "spider cule" con las noticias de sport.es y el vídeo del barça es igual, así que el fútbol me sale por tres fuentes; y "trabajo basura español download" con cine24h.net y rebellemulele es igual. Amazon y Bershka solo están en Web History, por eso las cito como uso personal extra y no como categoría corroborada por dos.

-**Errores y callejones sin salida**: no hay que confundir Web Search (80, los términos) con Web History (496, las URLs), son artefactos distintos sobre los mismos ficheros de historial. El horario laboral lo tomo como el que acordamos en el grupo, lunes a viernes de 09:00 a 18:00 (Europe/Madrid); en los historiales hay más actividad personal en otras horas, pero como cae fuera de esa ventana la he dejado aparte y no la uso en esta pregunta.

---

## Pregunta 6 · ¿Tenía previsto ir a algún sitio tras dejar la empresa y cómo pensaba llegar?

-**Artefacto**: el nodo **Web History (496)**, que sale del `History` de Opera (`C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\History`); y como segunda fuente la carpeta `Sessions` de Opera (`C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\Sessions`) con los `Tabs_*` leídos en la pestaña Text.

-**Herramienta y versión**: Autopsy 4.23.1 (nodo Web History y árbol de ficheros con File Metadata y Text/Strings).

-**Comando exacto**: navego en Autopsy (Data Sources → traidor.img_1 Host → Data Artifacts → Web History, y árbol → `C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\Sessions`). Sin comandos de línea.

-**Pasos** (Europe/Madrid):

1. 11/12/2026 19:35 — nodo **Web History (496)**, filas del `History` de Opera de **2023-02-22 01:32:01 CET**: la fila `https://www.vueling.com/es?utm_medium=affiliate&…` con Title "Vueling: vuelos baratos a las principales ciudades europeas - Vueling" (Visit Details: Domain `vueling.com`, Opera), junto a filas de afiliación `cj.dotomi.com`, `kqzyfj.com`, `kdukv.com`, `apiservices.krxd.net` y `ad.colcos.com` en el mismo minuto con Title "Vueling: vuel…".

Captura del 11/12/2026 19:35 (Europe/Madrid): nodo Web History, fila seleccionada de vueling.com/es con afiliación y su Title (2023-02-22 01:32:01 CET).

![Web History (496): vueling.com/es?utm_medium=affiliate… 2023-02-22 01:32:01 CET, title "Vueling: vuelos baratos a las principales ciudades europeas", Opera; afiliación cj.dotomi/kqzyfj/kdukv/krxd](../capturas/capturas_gonzalo/p6-web-history-vueling-vuelos-operA.png)

2. 11/12/2026 19:36 — mismo nodo: `https://www.awin1.com/cread.php?awinmid=10573&awinaffid=141629&clickref=SD…` 2023-02-22 01:32:03 CET con Title "Ofertas de viajes, y vacaciones: reserva con la agencia online eDreams" (Domain `awin1.com`, Opera).

Captura del 11/12/2026 19:36 (Europe/Madrid): nodo Web History, enlace de afiliación awin1.com/eDreams (01:32:03 CET).

![Web History: awin1.com/cread.php?awinmid=10573&awinaffid=141629 01:32:03 CET, title "Ofertas de viajes… eDreams", Opera](../capturas/capturas_gonzalo/p6-web-history-awin1-edreams-operA.png)

3. 11/12/2026 19:38 — mismo nodo: `https://www.edreams.es/?awc=10573_1677025922_98e89a3bb1b05ec3b802872f5f81c387&mkportal=affiliatewindow…` 2023-02-22 01:32:03 CET con el mismo Title "Ofertas de viajes… eDreams" (Domain `edreams.es`, Opera); la tabla muestra también `tickets.vueling.com/ScheduleSelectNew.aspx` 01:32:42 y `hotel.vueling.com/searchresults.html?aid=158…` 01:36:33.

Captura del 11/12/2026 19:38 (Europe/Madrid): nodo Web History, edreams.es con el mismo afiliado awc y filas de tickets/hotel de Vueling (01:32:03–01:36:33 CET).

![Web History: edreams.es/?awc=10573_1677025922… 01:32:03 CET "Ofertas de viajes… eDreams", Opera; filas tickets.vueling.com y hotel.vueling.com](../capturas/capturas_gonzalo/p6-web-history-edreams-operA.png)

4. 11/12/2026 19:38 — mismo nodo: `https://tickets.vueling.com/ScheduleSelectNew.aspx` 2023-02-22 01:32:42 CET, Title "Vueling" (Domain `vueling.com`, Opera).

Captura del 11/12/2026 19:38 (Europe/Madrid): nodo Web History, fila seleccionada de tickets.vueling.com/ScheduleSelectNew.aspx (01:32:42 CET).

![Web History: tickets.vueling.com/ScheduleSelectNew.aspx 2023-02-22 01:32:42 CET, title "Vueling", Opera](../capturas/capturas_gonzalo/p6-web-history-tickets-vueling-operA.png)

5. 11/12/2026 19:40 — mismo nodo: `https://hotel.vueling.com/searchresults.html?aid=1588675&label=vlng-se&checkin=2023-03-01&checkout=2023-03-01&group_adults=1&group_children=0&iata=LPA…` 2023-02-22 01:36:33 CET con Title "Booking.com : Hoteles en Las Palmas de Gran Canaria . ¡Reserva tu hotel ahora!" (Domain `vueling.com`, Opera).

Captura del 11/12/2026 19:40 (Europe/Madrid): nodo Web History, fila seleccionada de hotel.vueling.com con iata=LPA y Title de Booking.com Las Palmas (01:36:33 CET).

![Web History: hotel.vueling.com/searchresults.html?aid=1588675…iata=LPA checkin 2023-03-01, title "Booking.com : Hoteles en Las Palmas de Gran Canaria" 01:36:33 CET, Opera](../capturas/capturas_gonzalo/p6-web-history-hoteles-laspalmas-lpa-operA.png)

6. 11/12/2026 19:44 — árbol de ficheros en `…/Opera Stable/Sessions` (6 results): `Tabs_13321547579302362` con Modified 2023-02-22 14:52:59 CET y Accessed 14:55:46 CET; Metadata: Size 788692, MD5 `72810162e9c694b43a28e8569c590109`, SHA-256 `ab87ad77c034adf0c9a29e5e9d50c4a08fa698fc34be0bb9059c3b5fd04ef803`.

Captura del 11/12/2026 19:44 (Europe/Madrid): árbol de ficheros en Opera Sessions, Tabs_13321547579302362 con sus marcas (Modified 2023-02-22 14:52:59 CET) y su Metadata.

![Árbol de ficheros vol3, Opera Sessions: Tabs_13321547579302362, Modified 2023-02-22 14:52:59 CET; Metadata MD5 72810162… y SHA-256 ab87ad77…](../capturas/capturas_gonzalo/p6-opera-sessions-tabs-metadata.png)

7. 11/12/2026 19:51 — misma carpeta: `Tabs_13321547749101739` con Modified 2023-02-22 17:31:40 CET. En la pestaña Text de `Tabs_13321547579302362` (página 6 de 8) sale `https://www.edreams.es` y `https://static.sojern.com/cip/p/…?pname=flights_results&…&domain=EES&fa1=VGO&fa2=LPA&fc1=Gran%20Canaria&fc2=Vigo&fd1=2023-03-11&fd2=2023-03-18…` (búsqueda de vuelos eDreams Vigo a Las Palmas, 11 y 18/03/2023) y el mismo afiliado `awc=10573_1677025922_98e89a3bb1b05ec3b802872f5f81c387`.

Captura del 11/12/2026 19:51 (Europe/Madrid): pestaña Text de Tabs_13321547579302362 con la búsqueda de vuelos eDreams VGO→LPA y fechas 11/18-03-2023.

![Opera Sessions (vol3), Text de Tabs_13321547579302362: búsqueda de vuelos eDreams fa1=VGO fa2=LPA Gran Canaria fd1=2023-03-11 fd2=2023-03-18](../capturas/capturas_gonzalo/p6-opera-sessions-edreams-vgo-lpa.png)

8. 11/12/2026 19:52 — misma carpeta, pestaña Text: `https://tickets.vueling.com/ScheduleSelectNew.aspx` y `https://tickets.vueling.com/?__EVENTTARGET=AvailabilitySearchInputSearchView$LinkButtonNewSearch&…RadioButtonMarketStructure=RoundTrip&departureStationCode1=VGO&arrivalStationCode1=LPA&…DropDownListMarketMonth1=2023-3&…MarketMonth2=2023-3&…PassengerType_ADT=1&…CHD=0&…INFANT=0…` (búsqueda Vueling ida y vuelta Vigo VGO a Las Palmas LPA, marzo 2023, 1 adulto).

Captura del 11/12/2026 19:52 (Europe/Madrid): pestaña Text con la búsqueda Vueling ida y vuelta VGO→LPA, marzo 2023, 1 adulto.

![Opera Sessions (vol3), Text: tickets.vueling.com RoundTrip departureStationCode1=VGO arrivalStationCode1=LPA mes 2023-3, 1 adulto](../capturas/capturas_gonzalo/p6-opera-sessions-vueling-vgo-lpa-roundtrip.png)

-**Qué salió**: en la madrugada del 22/02/2023 (01:32–01:36 CET) el historial de Opera tiene un plan de viaje a **Las Palmas de Gran Canaria**. Llega a Vueling por enlaces de afiliación, busca en `tickets.vueling.com` un vuelo **Vigo (VGO) → Las Palmas (LPA), ida y vuelta, marzo 2023, 1 adulto**, y en `hotel.vueling.com` con `iata=LPA` le sale "Booking.com : Hoteles en Las Palmas de Gran Canaria". eDreams tiene la misma búsqueda con fechas 11/03 (ida) y 18/03 (vuelta). Los `Tabs_*` de `Sessions` repiten los parámetros, así que se hizo en Opera. Lo que veo es búsqueda y selección de horario, no una compra ni un billete pagado.

-**Conclusión**: sí. Tras dejar la empresa pensaba ir a **Las Palmas de Gran Canaria** en **avión**, con un Vueling **Vigo (VGO) → Las Palmas (LPA)** de ida y vuelta (fechas 11–18/03/2023, en eDreams) y hotel en Las Palmas. Lo que hay es el plan y las búsquedas, no una compra.

-**Segunda fuente**: la carpeta `Sessions` de Opera (`C:\Users\Richard\AppData\Roaming\Opera Software\Opera Stable\Sessions`). En el Text de `Tabs_13321547579302362` y `Tabs_13321547749101739` están los mismos parámetros que en Web History: eDreams (`fa1=VGO`, `fa2=LPA`, `fc1=Gran Canaria`, `fd1=2023-03-11`, `fd2=2023-03-18`) y Vueling (`RoundTrip`, `departureStationCode1=VGO`, `arrivalStationCode1=LPA`, mes `2023-3`).

-**Errores y callejones sin salida**: la URL del hotel trae checkin=checkout=2023-03-01, que es el valor por defecto del sitio; las fechas buenas las tomo de eDreams (11 y 18/03/2023). Las 01:32–01:36 CET caen fuera de la ventana laboral del grupo, pero esta pregunta no va de horario laboral, así que las dejo tal cual.

---

## Pregunta 7 · ¿Tenía algún navegador (además de los de Microsoft) configurado para abrirse solo al iniciar sesión?

-**Artefacto**: el nodo **Run Programs (2804)**, que es Prefetch, con las filas `LAUNCHER.EXE-03CB09B4.pf` (Comment "Prefetch File", `C:\Windows\Prefetch\LAUNCHER.EXE-03CB09B4.pf`); y como segunda fuente el `NTUSER.DAT` de Richard (`C:\Users\Richard\NTUSER.DAT`) con las claves `Run` y `RunOnce` dentro de `Software\Microsoft\Windows\CurrentVersion\`.

-**Herramienta y versión**: Autopsy 4.23.1 (nodo Run Programs y visor de registros sobre el NTUSER.DAT de Richard).

-**Comando exacto**: navego en Autopsy (Data Sources → traidor.img_1 Host → Data Artifacts → Run Programs, y árbol → Users → Richard (45) → NTUSER.DAT → visor de registros). Sin comandos de línea.

-**Pasos** (Europe/Madrid):

1. 11/12/2026 20:01 — árbol Users → **Richard (45)**: `NTUSER.DAT` con Modified 2023-02-22 22:56:41 CET (`C:\Users\Richard\NTUSER.DAT`); en el visor de registros, clave **Run** (Modification Time 2023-02-20 19:40:49 GMT+00:00 = 20:40:49 CET) con 3 valores: `Opera Stable` REG_SZ `C:\Users\Richard\AppData\Local\Programs\Opera…`, `OneDrive` REG_SZ `"C:\Users\Richard\AppData\Local\Microsoft\One…` y `MicrosoftEdgeAutoLaunch_E6E0F87A7AA9D36D919DF1D4B38C…` REG_SZ `"C:\Program Files (x86)\Microsoft\Edge\Applic…`.

Captura del 11/12/2026 20:01 (Europe/Madrid): árbol Users→Richard y visor de registros sobre NTUSER.DAT, clave Run con el valor Opera Stable y Mod 2023-02-20 19:40:49 GMT+00:00.

![Árbol Users→Richard y visor de registros sobre NTUSER.DAT (vol3): clave Run con valores Opera Stable (C:\Users\Richard\AppData\Local\Programs\Opera…), OneDrive y MicrosoftEdgeAutoLaunch…; Mod 2023-02-20 19:40:49 GMT+00:00](../capturas/capturas_gonzalo/p7-ntuserdat-clave-run-opera-stable.png)

2. 11/12/2026 20:10 — nodo **Run Programs (2804)**: filas `LAUNCHER.EXE-03CB09B4.pf` (Prefetch) con Date/Time 2023-02-22 01:43:19, **14:52:53** (la que selecciono), 00:56:38 y 01:53:38 CET, y `JAVAW.EXE-…` 00:51:11 CET; panel Result: Program Name `LAUNCHER.EXE`, Path `/USERS/RICHARD/APPDATA/LOCAL/PROGRAMS/OPERA`, Count 20 (ruta original `C:\Windows\Prefetch\LAUNCHER.EXE-03CB09B4.pf`).

Captura del 11/12/2026 20:10 (Europe/Madrid): nodo Run Programs con LAUNCHER.EXE-03CB09B4.pf (Path …/OPERA, Count 20) y la fila del 22/02 14:52:53 CET seleccionada.

![Nodo Run Programs (2804): LAUNCHER.EXE-03CB09B4.pf (Prefetch) Path /USERS/RICHARD/APPDATA/LOCAL/PROGRAMS/OPERA, Count 20, Date/Time 2023-02-22 14:52:53 CET](../capturas/capturas_gonzalo/p7-run-programs-launcher-opera-prefetch.png)

3. 11/12/2026 20:21 — mismo hive (árbol Users → Richard (45), listado `C:\Users\Richard`): clave **RunOnce** con Number of subkeys 0 y Number of values 0, Modification Time 2023-02-21 23:46:28 GMT+00:00 (= 22/02 00:46:28 CET); la tabla Values está vacía.

Captura del 11/12/2026 20:21 (Europe/Madrid): visor de registros sobre NTUSER.DAT, clave RunOnce vacía (0 subclaves y 0 valores).

![Visor de registros sobre NTUSER.DAT (vol3, Users→Richard): clave RunOnce con 0 subclaves y 0 valores, Modification Time 2023-02-21 23:46:28 GMT+00:00](../capturas/capturas_gonzalo/p7-ntuserdat-runonce-vacio.png)

-**Qué salió**: la clave `Run` del hive de Richard tiene puesto que arranque **Opera** al iniciar sesión (`Opera Stable` → `C:\Users\Richard\AppData\Local\Programs\Opera…`), junto a `OneDrive` (que no es navegador) y `MicrosoftEdgeAutoLaunch_…` (Edge, de Microsoft). `RunOnce` está vacía. El Prefetch lo acompaña: `LAUNCHER.EXE` (Path `/USERS/RICHARD/APPDATA/LOCAL/PROGRAMS/OPERA`) se ejecutó 20 veces, con filas el 22/02 a las 00:56:38, 01:43:19, 01:53:38 y 14:52:53 CET.

-**Conclusión**: sí. Había un navegador que no es de Microsoft, **Opera**, configurado para abrirse solo al iniciar sesión: es el valor `Opera Stable` de la clave `Run` del NTUSER.DAT de Richard. Edge AutoLaunch queda fuera porque es de Microsoft, y OneDrive no es navegador. El Prefetch lo pega: `LAUNCHER.EXE` de Opera se ejecutó 20 veces.

-**Segunda fuente**: el `NTUSER.DAT` de Richard (`C:\Users\Richard\NTUSER.DAT`) con el visor de registros, donde están la clave `Run` con `Opera Stable` (REG_SZ, `C:\Users\Richard\AppData\Local\Programs\Opera…`, Mod 2023-02-20 19:40:49 GMT+00:00) y `RunOnce` vacía (Mod 2023-02-21 23:46:28 GMT+00:00); eso corrobora el nodo **Run Programs (2804)**, con `LAUNCHER.EXE` en `/USERS/RICHARD/APPDATA/LOCAL/PROGRAMS/OPERA` y Count 20.

-**Errores y callejones sin salida**: el valor `MicrosoftEdgeAutoLaunch_…` se podía leer como "cualquier navegador", pero es Edge de Microsoft y la pregunta pide otros, así que lo excluyo (`OneDrive` tampoco es navegador). El visor de registros da las horas en GMT+00:00 y las pasé a CET sumando 1 hora.

---

## Pregunta 8 · ¿Envió información de la empresa por correo a la competencia o a terceros?

-**Artefacto**: el buzón Thunderbird del perfil de Richard, la carpeta `[Gmail].sbd` (mbox) dentro de `ImapMail/imap.gmail.com` del perfil `tvtlv94f.default-release` (`C:\Users\Richard\AppData\Roaming\Thunderbird\Profiles\tvtlv94f.default-release\ImapMail\imap.gmail.com\[Gmail].sbd`), sobre todo el fichero **Enviados** (mbox, 147483 bytes, Created 2023-02-20 20:53:13 CET, Modified 2023-02-22 15:26:00 CET) leído en la pestaña Text, y los adjuntos de la carpeta **Todos** (22 resultados: cuatro `pom.xml` y `attachment960553617`).

-**Herramienta y versión**: Autopsy 4.23.1 (árbol de ficheros con File Metadata y Text/Strings sobre `[Gmail].sbd`).

-**Comando exacto**: navego en Autopsy (árbol → Users → Richard → AppData → Roaming → Thunderbird → Profiles → tvtlv94f.default-release → ImapMail → imap.gmail.com → `[Gmail].sbd` → `Enviados` / `Todos`). Sin comandos de línea.

-**Pasos** (Europe/Madrid):

1. 11/12/2026 20:30 — árbol de ficheros, ruta Thunderbird → `[Gmail].sbd`; listado de `[Gmail].sbd/Todos` (22 Results): `pom.xml` seleccionado (2576 bytes), más `pom.xml` de 18538, 1320 y 905 bytes y `attachment960553617` (7829), todos con Modified/Accessed/Created/Changed `0000-00-00 00:00:00` y Allocated. File Metadata del `pom.xml`: MIME `application/xml`, Size 2576, MD5 `c630071c36725d7789b45dfc2d0768a7`, SHA-256 `85bc081a9c69ab235ec4072fbae72c7a348a0a8f7139a08eab03b073f9b12712`, Internal ID 960997.

Captura del 11/12/2026 20:30 (Europe/Madrid): árbol Thunderbird → [Gmail].sbd y listado de Todos con los cuatro pom.xml y attachment960553617; File Metadata del pom.xml seleccionado.

![Árbol Thunderbird → [Gmail].sbd y listado de Todos: cuatro pom.xml (2576/18538/1320/905) y attachment960553617; File Metadata del pom.xml seleccionado: MD5 c630071c…, SHA-256 85bc081a…](../capturas/capturas_gonzalo/p8-thunderbird-sbd-pom-xml-attachments.png)

2. 11/12/2026 20:38 — listado de `[Gmail].sbd` (14 Results): `Borradores.msf` (2285, Mod 22/02 00:57:28), `Destacados.msf` (1608, 01:36:53), **`Enviados`** (147483, Modified 2023-02-22 15:26:00 CET, Accessed 15:26:18, Created 2023-02-20 20:53:13) y `Enviados.msf` (6872, 17:25:19). En el Text de `Enviados`: "Vale Tom, / Miraré lo que puedo hacer. Pero es que la situación no me gusta ni un pelo y no me acabo de fiar. / A ver si mañana puedo decirte algo." (respuesta del 20/02 21:05).

Captura del 11/12/2026 20:38 (Europe/Madrid): listado de [Gmail].sbd con Enviados (147483 bytes) y su Text con la respuesta del 20/02 21:05 ("Vale Tom…").

![Listado de [Gmail].sbd: Enviados (147483, Created 20/02 20:53:13, Modified 22/02 15:26:00 CET) y Text "Vale Tom, … la situación no me gusta ni un pelo…" (respuesta 20/02 21:05)](../capturas/capturas_gonzalo/p8-gmail-sbd-enviados-vale-tom.png)

3. 11/12/2026 20:39 — mismo `Enviados`, Text: "…ofreces. / Pero tiene que ser rápido, el dinero en mi cuenta mañana y el contrato listo para firmar. / Tengo que irme de esta empresa cuanto antes. / Saludos,".

Captura del 11/12/2026 20:39 (Europe/Madrid): Text de Enviados con el trozo del dinero y el contrato ("…el dinero en mi cuenta mañana…").

![Text de Enviados: "…el dinero en mi cuenta mañana y el contrato listo para firmar. Tengo que irme de esta empresa cuanto antes."](../capturas/capturas_gonzalo/p8-gmail-sbd-enviados-dinero-contrato.png)

4. 11/12/2026 20:40 — mismo fichero, el correo entero: "Buenas noches Tom, / Creo que podemos llegar a un acuerdo. / Quizá te pueda enviar una muestra y ya me dices cuánto ofreces. / Pero tiene que ser rápido, el dinero en mi cuenta mañana y el contrato listo para firmar. / Tengo que irme de esta empresa cuanto antes. / Saludos, / Richard" (22/02 00:59–01:01).

Captura del 11/12/2026 20:40 (Europe/Madrid): Text de Enviados con el correo entero "Buenas noches Tom…" (22/02 00:59–01:01).

![Text de Enviados, correo completo "Buenas noches Tom, Creo que podemos llegar a un acuerdo. Quizá te pueda enviar una muestra… Richard" (22/02 00:59–01:01)](../capturas/capturas_gonzalo/p8-gmail-sbd-enviados-buenas-noches-tom-richard.png)

5. 11/12/2026 20:44 — mismo fichero, correo a un tercero: "Opa tío, / Parece ser que se viene movida gorda. Pero yo soy más listo que los cabrones estos y me las piro el primero… / Además, me han hecho una oferta de esas que no se pueden rechazar. Primero a ver si me tomo unas vacaciones a costa del jefe… / Y después a ver si te puedo conseguir algo que mole a ti también. / Ri".

Captura del 11/12/2026 20:44 (Europe/Madrid): Text de Enviados con el correo al primero de los terceros ("Opa tío…").

![Text de Enviados, correo a tercero "Opa tío, … se viene movida gorda… me las piro el primero… vacaciones a costa del jefe… Ri"](../capturas/capturas_gonzalo/p8-gmail-sbd-enviados-opa-tio.png)

6. 11/12/2026 20:45 — mismo fichero, fila `Enviados` seleccionada; Text del correo del 22/02 15:06: "Hola Tom, / Aquí tienes el enlace al material. / https://drive.google.com/file/d/1Uw8umw_mZJdLbXfjBQzeRkeEQqzz-3s0/view?usp=share_link / Está protegido por contraseña. En cuanto me hayas ingresado el dinero, te la doy. / bitcoin:bc1qar0srrr7xfkvy5l643lydnw9re59gtzzwf5mdq / Un saludo, / Richard".

Captura del 11/12/2026 20:45 (Europe/Madrid): Text de Enviados con el correo del 22/02 15:06, enlace de Google Drive protegido por contraseña y la cuenta bitcoin.

![Text de Enviados, correo 22/02 15:06: enlace Google Drive 1Uw8umw_mZJdLbXfjBQzeRkeEQqzz-3s0 protegido por contraseña y bitcoin:bc1qar0srrr7xfkvy5l643lydnw9re59gtzzwf5mdq](../capturas/capturas_gonzalo/p8-gmail-sbd-enviados-drive-bitcoin.png)

7. 11/12/2026 20:46 — mismo fichero, respuesta de Tom (22/02 15:08): "Hola Richard, / Hecho. Si todo está bien, por favor envía la contraseña. / Un saludo, / Tom".

Captura del 11/12/2026 20:46 (Europe/Madrid): Text de Enviados con la respuesta de Tom del 22/02 15:08 ("Hecho…").

![Text de Enviados, respuesta de Tom 22/02 15:08: "Hecho. Si todo está bien, por favor envía la contraseña. Un saludo, Tom"](../capturas/capturas_gonzalo/p8-gmail-sbd-enviados-tom-hecho.png)

8. 11/12/2026 20:47 — mismo fichero, Text después de la línea `bitcoin:…`: la contraseña del Drive que Richard manda tras el "Hecho" de Tom, cuyo valor va **tachado** en la captura y no lo transcribo; y texto citado "El 22/02/2023 a las 15:08…".

Captura del 11/12/2026 20:47 (Europe/Madrid): Text de Enviados con la línea de la contraseña del Drive tachada en la captura (no transcribo el valor).

![Text de Enviados: línea de contraseña del Drive tachada en la captura, tras la línea bitcoin:… y texto citado "El 22/02/2023 a las 15:08…"](../capturas/capturas_gonzalo/p8-gmail-sbd-enviados-password.png)

9. 11/12/2026 20:47 — mismo fichero, correo al segundo tercero: "Hola Phy: / Al final ha estallado la caja de los truenos. Acabo de ir a junto el jefe a decirle que me piraba. / Se me ha puesto a gritar como un energúmeno durante unos 10 minutos… / …voy a estar unos días desaparecido, y luego me voy de vacaciones… Creo que ya tengo algo amanañado para la vuelta. / Ya te iré contando, / Un abrazo, / Ri".

Captura del 11/12/2026 20:47 (Europe/Madrid): Text de Enviados con el correo al segundo tercero ("Hola Phy…").

![Text de Enviados, correo al segundo tercero "Hola Phy: … le dije que me piraba … se me ha puesto a gritar … me voy de vacaciones … Ri"](../capturas/capturas_gonzalo/p8-gmail-sbd-enviados-hola-phy.png)

-**Cronología según el mbox Enviados** (horas de los correos, Europe/Madrid): 20/02 20:53 — Richard pide a Tom subir de 38K a 45K mínimo más compensación por "la operación que acordamos" (Created del `Enviados`). 20/02 21:05 — Tom acepta la subida pero quiere ver antes qué ofrece Richard; Richard duda ("la situación no me gusta ni un pelo"). 22/02 00:59–01:01 — Richard propone mandar una muestra y pide dinero y contrato para el día siguiente; Tom contesta "tú envía muestra que tendremos todo preparado". La muestra se envía ("Hola Tom, Ahí tienes.") con los cuatro `pom.xml` de social-query 2.0 (jp.ku.dsi.ir): el padre y los tres submódulos (model, controller, view). 22/02 15:06 — manda el enlace de Drive con contraseña y pide el pago en bitcoin (`bc1qar0srrr7xfkvy5l643lydnw9re59gtzzwf5mdq`). 22/02 15:08 — Tom dice "Hecho" y Richard manda la clave. Aparte, dos correos a terceros ("Opa tío" y "Hola Phy") contando que se va, la discusión a gritos con el jefe y las vacaciones antes de empezar lo que cree tener amañado.

-**Qué salió**: el Enviados de la cuenta Gmail de Richard (Thunderbird) muestra que pasó información de la empresa por correo. Primero negocia con Tom (subir de 38K a 45K por "la operación que acordamos"), después manda la **muestra** con los cuatro `pom.xml` del proyecto **social-query 2.0** (`jp.ku.dsi.ir`: padre + model/controller/view) y el 22/02 15:06 el **enlace de Google Drive con el material**, protegido con contraseña, pidiendo el pago en la cuenta bitcoin `bc1qar0srrr7xfkvy5l643lydnw9re59gtzzwf5mdq`. Tras el "Hecho" de Tom (15:08) manda la contraseña. Aparte hay dos correos a terceros ("Opa tío" y "Hola Phy") contando la dimisión a gritos y su plan de vacaciones. Los `pom.xml` de `Todos` salen con marcas `0000-00-00` (adjuntos extraídos, sin MFT propio), así que las horas las tomo del propio mbox.

-**Conclusión**: sí. Richard envió información de la empresa por correo a un tercero, **Tom**, que es la contraparte: la muestra con los `pom.xml` de social-query 2.0 y, el 22/02/2023 15:06 CET, el enlace de Drive con el material (la contraseña la da tras pedir el pago en bitcoin). Además escribió a dos terceros ("Opa tío" y "Hola Phy") contando la operación y su dimisión. El mbox no dice el nombre ni la empresa de Tom ni de los otros dos, así que no afirmo que sean "la competencia" como hecho probado; lo probado es el envío de información de la empresa a gente de fuera por correo.

-**Segunda fuente**: el mismo "social-query" sale fuera del correo. En P4, `Recent Documents` tiene `social-query.Lnk` con Path `E:\social-query.7z`, accedido 2023-02-22 18:05:58 CET en la USB Kingston, o sea el paquete está a la vez como adjuntos en el mbox y como `.7z` en la USB. Y el pago en bitcoin lo corrobora P5: `btcdirect.eu/es-es/bitcoin-wallet`, 2023-02-22 14:59:06 CET en Opera, minutos antes de exigir el ingreso.

-**Errores y callejones sin salida**: los `pom.xml` de `Todos` tienen marcas `0000-00-00` porque son adjuntos extraídos del mbox y no tienen MFT, así que las horas las saqué del `Enviados` y de las cabeceras del correo. La contraseña del Drive no la transcribo: va tachada en `p8-gmail-sbd-enviados-password.png`, y por la regla del encargo lo que importa es que la mandó tras el pago, no el valor. A Tom y a los otros dos el mbox no los pone como empleados de la competencia y no me invento esa relación. El buzón es el store offline de Thunderbird (`[Gmail].sbd`), no una copia del servidor.

---

## Cierre de custodia

- 2026-12-14 17:26, cerré el Autopsy justo antes de volver a calcular los hashes y luego desde PowerShell me metí en la ruta "C:\Users\usuario\Downloads\copia-traidor.img" con cd y los recalculé con Get-FileHash, los de mi copia de trabajo, en MD5, SHA1 y SHA256.

- Comparé los hashes del cierre (captura a las 17:32, hora de la barra de tareas, zona Europe/Madrid) con los de cuando recibí la imagen de Luismi (02/12/2026). Según la regla del grupo, cada integrante recalcula los hashes de su copia y los compara con los del principio; yo pongo aquí los míos:

| Algoritmo | Hash al recibir la imagen de Luismi (02/12/2026) | Hash al cierre de custodia (14/12/2026 17:32) | ¿Coincide? |
|---|---|---|---|
| SHA-1 | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | `f476a81089a10f9d5393aa8c2f8bbccdb87f7d3c` | Sí |
| SHA-256 | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | `66d6ee7a61ea7a986e8f6bb54b9986f79d95b5a0278bef86678ed42ace320d9b` | Sí |
| MD5 | `dfdfba2231e3fa409676b1b737474288` | `dfdfba2231e3fa409676b1b737474288` | Sí |

Captura del 14/12/2026 17:32 (Europe/Madrid): PowerShell con los tres hashes del cierre, iguales que los de la recepción de la imagen.

![PowerShell (Administrador) 14/12/2026 17:32, zona Europe/Madrid: Get-FileHash MD5, SHA1 y SHA256 sobre traidor.img, Path C:\Users\usuario\Downloads\copia-traidor.img\traidor.img, con los tres hashes coincidentes](../capturas/capturas_gonzalo/cierre-custodia-recalculo-hashes.png)

- **Conclusión:** los tres hashes del cierre coinciden igual que los de cuando recibí la imagen de Luismi, o sea que mi copia no cambió entre el 02/12 y el 14/12 y la imagen sigue íntegra. Le pasé mis hashes finales y la hora (14/12/2026 17:32, Europe/Madrid) a Luismi, el custodio, para que los meta en el registro de custodia.
