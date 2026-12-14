# Fusilli Hardware Manager 1.0 Beta

**PP4MNK · XFCE_FUSILLI · Puppy Linux · EasyOS**  
Python 3 · GTK 3 · GPL-3.0-only · PET de 17,2 KiB / 17.2 KiB PET

[Español](#español) · [English](#english)

## Español

Fusilli Hardware Manager reúne en una ventana los datos del equipo y los ajustes que Linux pone a disposición del usuario. Permite, por ejemplo, averiguar qué gobernador gestiona la CPU, observar la temperatura mientras se reproduce un vídeo o comprobar si un portátil admite limitar la carga de la batería.

Lo diseñé para XFCE_FUSILLI pensando tanto en los sobremesas que siguen dando servicio con Puppy Linux como en los portátiles con funciones específicas del fabricante. Puedes empezar con un informe de solo lectura y abrir la interfaz gráfica cuando quieras cambiar un ajuste.

### Para qué lo usaría

| Situación | Qué haría | Qué me diría el resultado |
|---|---|---|
| Un sobremesa veterano se ralentiza al navegar | Miraría la RAM y la swap antes y después de abrir las pestañas habituales. Pulsaría **Actualizar** en cada medición. | Si la RAM disponible cae y aumenta el uso de swap, investigaría la presión de memoria antes de cambiar el gobernador. |
| El ventilador se oye más al reproducir vídeo | Observaría **Sensores** en reposo y durante el mismo fragmento de vídeo. Compararía temperaturas y RPM si aparecen. | Vería qué lecturas cambian con la carga. Para identificar la causa harían falta más pruebas. |
| Un portátil pasa el día enchufado | Buscaría **Fin de carga (%)** o el modo de conservación del fabricante. Si admite un límite del 80 %, probaría ese ajuste y comprobaría la lectura. | Sabría si el controlador acepta el límite. La batería puede seguir por encima del valor elegido hasta que se descargue con el uso. |
| Estoy probando dos kernels en el mismo equipo | Guardaría un informe con cada arranque y compararía perfiles, gobernadores, sensores y controladores. | Detectaría qué interfaces aparecen o desaparecen. Esto orienta la investigación de diferencias entre kernels. |
| Quiero comunicar un fallo en el foro | Adjuntaría las líneas relevantes del informe, el modelo, la distribución y los pasos para reproducirlo. | Otros usuarios podrían comparar equipos sin tener que interpretar una captura completa. |

### Instalación y primer arranque

1. Necesitas Linux con acceso a `/proc` y `/sys`, Python 3.6 o posterior en `/usr/bin/python3` y, para la ventana, PyGObject (`gi`), GTK 3 y una sesión gráfica. El tamaño del PET excluye estas dependencias.
2. En un sistema compatible con PET, abre `fusilli-hardware-1.0.pet` y confirma la instalación con el gestor de paquetes.
3. Busca **Fusilli Hardware Manager** en el menú **Sistema** o **Configuración**. También puedes iniciar el programa desde una terminal.

```bash
fusilli-hardware
```

El programa elige español si el idioma detectado comienza por `es`. En los demás casos usa inglés. Puedes forzarlo con `fusilli-hardware --es` o `fusilli-hardware --en`. Algunos nombres y estados proceden directamente del kernel y conservan su formato original.

### Las seis pestañas

| Pestaña | Qué muestra | Qué puedes cambiar |
|---|---|---|
| **Sistema** | Fabricante, modelo, versión de BIOS, kernel, CPU, RAM y swap en uso y totales. | Solo consulta. El uso de RAM se estima restando la memoria disponible a la total. |
| **CPU** | Perfil de plataforma, políticas de frecuencia, controlador, gobernador y frecuencia en MHz cuando están disponibles. | Perfil y gobernador de cada política, entre las opciones anunciadas por el kernel. |
| **Batería** | Porcentaje actual, estado, ciclos y capacidad a plena carga respecto a la de diseño, por batería. | Umbral de fin de carga cuando se admite. |
| **Sensores** | Temperaturas en °C y velocidad de ventiladores en RPM a través de hwmon. | Solo consulta. Las lecturas se renuevan cada cuatro segundos mientras la pestaña está visible. |
| **Dispositivos** | Retroiluminación de pantalla y teclado, interruptores del fabricante y otros valores de plataforma. | Brillo y controles compatibles descritos más abajo. |
| **Drivers** | Nombres de los controladores vinculados a dispositivos del bus de plataforma. | Solo consulta. La lista no abarca todos los módulos del kernel. |

**Cómo interpretar los datos**

- **Perfil y gobernador.** El perfil corresponde a la plataforma. El gobernador regula cómo se ajusta la frecuencia de la CPU. Una política como `policy0` puede abarcar varios núcleos. La frecuencia es una lectura puntual. Pulsa **Actualizar** para volver a consultarla.
- **Carga y capacidad.** Un 100 % de carga indica que la batería está llena en ese momento. Si admite 40 Wh frente a los 50 Wh de diseño, la capacidad relativa es del 80 %. La aplicación calcula esa relación usando energía o carga eléctrica cuando dispone de ambos valores. Es una estimación.
- **Límite de carga.** La interfaz ofrece del 50 al 100 %, siempre por encima del umbral de inicio si se conoce. El controlador puede imponer límites adicionales. Si el valor actual queda fuera del intervalo admitido por la interfaz, se muestra como dato de consulta.
- **Brillo.** Se expresa en unidades del dispositivo. Un valor de 100 sobre 400 equivale a una cuarta parte de la escala. La pantalla parte de 1 y el teclado puede llegar a 0.
- **Interruptores editables.** Según el equipo pueden aparecer conservación de batería, Fn Lock, carga USB, alimentación de cámara, modo lectura, sonido de arranque y Battery Life Extender. La aplicación necesita un valor binario reconocido y permiso de escritura.
- **Solo lectura en esta beta.** Entre otros, modo y refuerzo de ventilador, touchpad, carga rápida, GPU dedicada o externa, turbo, sobreaceleración del panel y algunos límites de batería específicos de marca. El nombre del atributo puede aparecer tal cual, por ejemplo `fan_mode`.

### Cómo aplicar y deshacer cambios

1. Anota el valor inicial. Pasa el puntero sobre la etiqueta de un ajuste para ver su ruta en sysfs cuando esté disponible.
2. Modifica un ajuste y pulsa **Aplicar**. Revisa los valores anteriores y nuevos de todas las pestañas antes de confirmar.
3. El programa comprueba si el valor de partida ha cambiado e intenta escribir únicamente los ajustes modificados. Después vuelve a leerlos. Si hay errores, revisa cada línea. Un lote puede aplicarse parcialmente.
4. **Deshacer** intenta restaurar una sola vez los valores anteriores del último lote verificado durante esa sesión. Al cerrar se pierde el historial. **Actualizar** descarta los cambios pendientes y vuelve a leer los datos.

La aplicación usa los permisos de la sesión y no solicita elevación. Algunos ajustes pueden quedar en modo de consulta. La beta no instala servicios, no añade un icono a la bandeja y no reaplica perfiles al arrancar. El firmware puede conservar determinados ajustes tras reiniciar o desinstalar. Restaura los valores que quieras recuperar antes de cerrar.

### Informes y comparación de kernels

El modo `--report` funciona sin GTK ni escritorio gráfico. Lee los valores actuales sin modificar el hardware. Para verlos y guardar una copia en tu carpeta personal, ejecuta:

```bash
fusilli-hardware --es --report
fusilli-hardware --es --report > "$HOME/fusilli-$(uname -r).txt"
```

El segundo comando sustituye el fichero anterior si coincide el nombre. En una sesión en RAM, copia el informe a una unidad persistente antes de reiniciar. Para comparar dos arranques, guarda los informes con nombres distintos en la misma carpeta y ejecuta allí:

```bash
diff -u antes.txt despues.txt
```

Compara primero las etiquetas y los controladores. La RAM, las temperaturas y las frecuencias pueden variar incluso sin cambiar de kernel. Revisa el informe antes de publicarlo, ya que incluye datos del modelo y la BIOS.

### Problemas habituales

| Síntoma | Comprobación |
|---|---|
| La ventana no se abre | Ejecuta `fusilli-hardware --es` desde una terminal. Si funciona `--report`, comprueba la sesión gráfica, PyGObject y GTK 3. |
| Una pestaña aparece vacía | Pulsa **Actualizar**. En un sobremesa sin batería es normal. La ausencia de una lectura por sí sola no demuestra que falte un módulo. |
| El ajuste solo muestra texto | Comprueba los permisos, el valor actual y las opciones del controlador. Algunos campos son informativos por diseño. |
| Aparece «Sin verificar» | Actualiza y comprueba el valor real. El controlador pudo rechazarlo, redondearlo o sustituirlo. Repite con un único ajuste. |

Para desinstalar, busca `fusilli-hardware` en el gestor de paquetes y selecciona la opción de eliminación.

---

## English

Fusilli Hardware Manager brings hardware readings and the settings exposed by Linux into one window. Use it to identify the active CPU governor, watch temperatures during video playback or find out whether a laptop supports a battery charge limit.

I designed it for XFCE_FUSILLI with both older Puppy Linux desktops and laptops with vendor-specific features in mind. You can start with a read-only report and open the graphical interface when you want to change a setting.

### Where I would use it

| Situation | What I would do | What I would learn |
|---|---|---|
| An older desktop slows down while browsing | Check RAM and swap before and after opening my usual tabs. Click **Refresh** for each reading. | If available memory falls and swap usage rises, I would investigate memory pressure before changing the CPU governor. |
| The fan gets louder during video playback | Watch **Sensors** at idle and while playing the same video clip. Compare temperatures and fan RPM where available. | This shows which readings change under load. Identifying the cause takes further testing. |
| A laptop stays plugged in most of the day | Look for **Charge limit (%)** or the manufacturer's conservation mode. If an 80% limit is supported, try it and check the result. | I can see whether the driver accepts the setting. The battery may remain above the new limit until normal use discharges it. |
| I am testing two kernels on the same machine | Save a report after each boot and compare profiles, governors, sensors and drivers. | I can spot interfaces that appear or disappear and investigate the difference. |
| I need to report a problem on the forum | Share the relevant report lines, computer model, distribution and steps to reproduce the issue. | Other users can compare their machines without having to interpret a full screenshot. |

### Installation and first launch

1. You need Linux with access to `/proc` and `/sys`, Python 3.6 or later at `/usr/bin/python3` and, for the graphical interface, PyGObject (`gi`), GTK 3 and a graphical session. The PET size excludes these dependencies.
2. On a PET-compatible system, open `fusilli-hardware-1.0.pet` and confirm installation in the package manager.
3. Look for **Fusilli Hardware Manager** under **System** or **Settings**, or launch it from a terminal.

```bash
fusilli-hardware
```

The program selects Spanish when the detected locale starts with `es` and English otherwise. Use `fusilli-hardware --en` or `fusilli-hardware --es` to override it. Some names and status values come directly from the kernel and retain their original format.

### The six tabs

| Tab | What it shows | What you can change |
|---|---|---|
| **System** | Manufacturer, model, BIOS version, kernel, CPU, used and total RAM and swap. | Read only. RAM usage is estimated by subtracting available memory from total memory. |
| **CPU** | Platform profile, frequency policies, driver, governor and frequency in MHz where available. | Platform profile and governor for each policy, using choices advertised by the kernel. |
| **Battery** | Current charge, status, cycle count and full capacity relative to design capacity for each battery. | End-of-charge threshold where supported. |
| **Sensors** | Temperatures in °C and fan speeds in RPM through hwmon. | Read only. Readings update every four seconds while the tab is visible. |
| **Devices** | Screen and keyboard backlights, vendor switches and other platform values. | Brightness and supported switches listed below. |
| **Drivers** | Names of drivers bound to platform bus devices. | Read only. This list covers a subset of kernel modules. |

### Understanding the readings

- **Profile and governor.** The profile applies to the platform. The governor controls how CPU frequency is adjusted. A policy such as `policy0` can cover several cores. Frequency is a snapshot. Click **Refresh** to read it again.
- **Charge and capacity.** A 100% charge means the battery is currently full. If it holds 40 Wh against a design capacity of 50 Wh, its relative capacity is 80%. The program estimates this ratio from energy or electrical charge when both readings are available.
- **Charge limit.** The interface offers 50–100%, above the start threshold when known. Drivers may impose additional restrictions. A current value outside the interface range is displayed as read only.
- **Brightness.** Values use device units. A reading of 100 out of 400 is one quarter of the scale. The display control starts at 1 and the keyboard can go down to 0.
- **Editable switches.** Depending on the device, you may see battery conservation, Fn Lock, USB charging, camera power, reader mode, boot sound and Battery Life Extender. A recognised binary value and write access are required.
- **Read only in this beta.** Examples include fan mode and boost, touchpad, rapid charging, discrete or external GPU, turbo, panel overdrive and some vendor-specific battery limits. Raw attribute names such as `fan_mode` may appear.

### Applying and undoing changes

1. Note the original value. Hover over a setting label to see its sysfs path where available.
2. Change a setting and click **Apply**. Review the old and new values across all tabs before confirming.
3. The program checks whether the starting value has changed and attempts to write only edited settings. It then reads them back. Check each error message carefully. A batch can succeed partially.
4. **Undo** makes one attempt to restore the previous values from the last verified batch in the current session. Closing the program clears the history. **Refresh** discards pending edits and reads current values again.

The application uses your session permissions and does not request elevation. Some settings may be read only. This beta installs no background service, adds no tray icon and does not reapply profiles at startup. Firmware may retain some changes across reboots or removal. Restore any settings you want to keep at their original values before closing.

### Reports and kernel comparisons

The `--report` mode works without GTK or a graphical desktop. It reads current values without changing hardware settings. To display the report and save a copy in your home directory, run:

```bash
fusilli-hardware --en --report
fusilli-hardware --en --report > "$HOME/fusilli-$(uname -r).txt"
```

The second command overwrites a file with the same name. When running in RAM, copy the report to persistent storage before rebooting. To compare two boots, save both reports under different names in the same directory and run the following command there:

```bash
diff -u before.txt after.txt
```

Compare labels and drivers first. RAM usage, temperatures and frequencies may vary even with the same kernel. Review the report before sharing it publicly since it includes model and BIOS information.

### Troubleshooting

| Symptom | What to check |
|---|---|
| The window does not open | Run `fusilli-hardware --en` in a terminal. If `--report` works, check the graphical session, PyGObject and GTK 3. |
| A tab is empty | Click **Refresh**. An empty Battery tab is expected on a desktop without a battery. A missing reading alone does not establish that a module is missing. |
| A setting appears as text only | Check permissions, the current value and driver choices. Some fields are informational by design. |
| An “Unverified” message appears | Refresh and check the actual value. The driver may have rejected, rounded or replaced it. Try one setting at a time. |

To uninstall, find `fusilli-hardware` in the package manager and select the removal option.

---

## Créditos y licencia / Credits and licence

**Fusilli Hardware Manager 1.0 Beta** · PP4MNK · GNU GPL v3.0 only

Implementación independiente inspirada en **Laptop Settings** de **pemasu** para EasyOS. La licencia GPL se aplica al código de Fusilli Hardware Manager. El paquete incluye la licencia y una guía breve en `/usr/share/doc/fusilli-hardware/`.

An independent implementation inspired by **Laptop Settings** by **pemasu** for EasyOS. The GPL applies to the Fusilli Hardware Manager code. The package includes the licence and a quick guide in `/usr/share/doc/fusilli-hardware/`.

**Estado de las pruebas / Test status**  
Se han probado la detección y la escritura con dispositivos simulados. Quedan pendientes las pruebas de la interfaz gráfica y del funcionamiento en equipos físicos.  
Detection and write operations have been tested with simulated devices. Graphical interface and physical hardware testing are still pending.
