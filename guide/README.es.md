# Death Stranding 2 VR · Player

[English](README.md) · [Português](README.pt-BR.md) · **Español** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

[← Guía rápida](../README.es.md)

[Versiones](https://github.com/petonexus/ds2-vr-releases/releases) · [Instalación](#instalar-y-jugar) · [Ultra Performance](#ultra-performance) · [PICO](#pico) · [Controles](#controles) · [FPS](#fps-en-vr) · [Problemas conocidos](#problemas-conocidos) · [Desinstalar o actualizar](#desinstalar-o-actualizar)

Mod gratuito y no oficial de realidad virtual para la versión de Steam de *Death Stranding 2: On the Beach* en Windows. Camina en primera persona, manipula la carga con los mandos de movimiento y abre el mapa en VR.

**[▶ Ver el tráiler del mod de VR en YouTube](https://youtu.be/k7Zs30qusLo)**

**Nuestra prioridad es la inmersión en primera persona.** El [objetivo para la versión 1.0](https://github.com/petonexus/ds2-vr/blob/main/docs/ROADMAP.es.md) es que puedas completar la campaña con comodidad usando solo los dos mandos de VR, combinando gestos, botones y palancas.

El soporte específico para **mandos convencionales (gamepads)** depende de que alguien de la comunidad lo implemente. Si te interesa, puedes [proponer un esquema de control](https://github.com/petonexus/ds2-vr/issues/new?template=proposal.md) y [enviar el código en un pull request para su revisión](https://github.com/petonexus/ds2-vr/blob/main/CONTRIBUTING.md#gamepad-support).

**[Alpha 5](https://github.com/petonexus/ds2-vr-releases/releases/tag/r48-alpha.5)** · [Reload](#physical-reload) · [PICO](#pico) · [Settings → Comfort → Arm reach for balance](#balance) · [Full vehicle visor](#vehicle-visor)

Alpha 5 añade pasos ilustrados en **How to play**. En **Comfort**, previsualiza un perfil y aplica solo los cambios que quieras. Aún faltan pruebas con un visor físico.

En Alpha 5, **Problems** muestra el último paso de inicio registrado. El informe sobre Quest 3 con una RTX 5070 Ti sigue abierto. [#2](https://github.com/petonexus/ds2-vr/issues/2)

Alpha 3.1 reúne la reasignación completa de 13 funciones de Alpha 2.6 con PICO, la calibración de brazos para el equilibrio y el visor completo en los vehículos. Las configuraciones personalizadas aún necesitan pruebas con un visor real.

La **Alpha 2.5** permite [intercambiar el botón Menu con la pulsación de un stick](#cambiar-el-botón-menu). El botón Menu del mando izquierdo sigue siendo el predeterminado.

La **Alpha 2.4** reutiliza texturas y libera poco a poco los recursos de imagen que ya no se usan sin cambiar la resolución ni los efectos que elegiste. El contador de FPS es más pequeño y está más cerca del centro. La repetición de un fotograma por sí sola ya no activa ni prolonga el reencuadre automático de las opciones de diálogo. Seguimos investigando los tirones cerca de grupos de EV y en las carreteras elevadas. Prueba dos nuevos modos para [colocar escaleras](#colocar-una-escalera) en VR. **Immersive** sigue siendo el modo predeterminado.

El mod ahora gestiona automáticamente la compatibilidad con mandos de VR. Para cambiar solo el botón del menú, abre **Controls → Menu button**.

La **Alpha 2.2** introdujo un [tutorial interactivo de la rueda de equipo](#rueda-de-equipo-y-cambio-de-arma). Mira la muñeca izquierda para aprender a seleccionar objetos y cambiar de arma.

**Alpha 2** incorporó un [contador de FPS en el visor](#fps-en-vr) y una forma de [ver la imagen completa al elegir](#leer-las-opciones). Player puede [desinstalar versiones anteriores reconocidas](#desinstalar-o-actualizar), incluida la Alpha 1. La primera hora en otra versión de R47 incluyó una entrega, combate, el mapa y una partida guardada manualmente. La campaña completa sigue pendiente de validación.

> [!IMPORTANT]
> **Haz una copia de tus partidas antes de jugar.** Algunas escenas recortan el texto de las opciones incluso en el modo **Window**. Si solo ves la cruceta, [prueba la vista completa](#leer-las-opciones). Espera a poder leer las opciones antes de elegir.

> [!WARNING]
> Para disfrutar de la mejor experiencia en la **Alpha 2** recomendamos **16 GB de VRAM o más**. Incluso con 16 GB puede haber fallos gráficos, parpadeos y tirones. La cantidad de VRAM por sí sola no garantiza fluidez.
>
> - **De 12 GB a menos de 16 GB.** Empieza con [Ultra Performance](#ultra-performance) y selecciona **Low** en **Overall quality**.
> - **De 10 GB a menos de 12 GB.** Solo para pruebas experimentales con **Ultra Performance** en **Low**.
> - **Menos de 10 GB.** No se ha verificado el funcionamiento y desaconsejamos jugar.
>
> En una prueba breve de VR a **72 Hz** con una **RTX 4080 SUPER de 16 GB** y los ocho grupos en **Low**, el uso de VRAM de toda la tarjeta fue de **8,07 GiB de media** y llegó a **8,31 GiB**. Ese pico puede superarse. La prueba no demuestra que una tarjeta de 8 GB sea suficiente.
>
> Empieza con todo en **Low** y [sube un solo grupo cada vez](#ajustar-la-imagen), solo si el juego va fluido.
>
> [Comparte tus resultados](#compartir-resultados) tanto si funcionó como si tuviste problemas. Nos interesan especialmente las pruebas con 10 y 12 GB.

## Descargar Player

1. Abre [Releases](https://github.com/petonexus/ds2-vr-releases/releases/tag/r48-alpha.5) y comprueba en las notas de la **Pre-release** que tu versión del juego sea compatible. Esta guía corresponde a la **Alpha 5**. Para la Alpha 1, sigue el `README.txt` de ese paquete. Descarga la versión solo cuando aparezca el ZIP de Player.
2. Para la Alpha 5, busca **`DS2-VR-R48-e0a9a9e.zip`** en **Assets**. Contiene `DS2 VR Player.exe`. El ZIP que termina en `-Source.zip` incluye el código del mod. Los archivos **Source code** que GitHub genera aquí solo contienen la documentación de las versiones.
3. Descarga `SHA256SUMS.txt` de **Assets**. Compara el SHA-256 completo con la línea correspondiente al ZIP de Player. En PowerShell, sustituye `PLAYER.zip` por el nombre exacto del archivo descargado.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\PLAYER.zip'
```

El ejecutable y la DLL de esta alfa carecen de firma digital. Si el valor no coincide o Windows bloquea un archivo, detente y comunica el aviso. Mantén activas las protecciones del sistema.

## Equipo de prueba

**Pruebas de Alpha 3 (antes de Alpha 3.1)** · Las pruebas al 80% usaron una RTX 4080 SUPER y un visor simulado. Las pruebas de FSR simularon la selección de Radeon en esa GeForce. El hardware físico de Radeon y los nuevos gestos en un visor real siguen pendientes de prueba. Todavía puede producirse una pausa antes de la estereoscopia.

| Componente | Primera sesión con visor · R47 `aa9eb66` |
| --- | --- |
| Juego | Steam para Windows, `1.10.89.0`, Direct3D 12 |
| PC | Windows 11 Pro, Core i5-13400F, 64 GB de RAM |
| Gráfica | GeForce RTX 4080 SUPER, 16 GB de VRAM |
| Visor | Meta Quest 3, Virtual Desktop OpenXR (VDXR), 90 Hz |
| Mandos | Dos mandos con seguimiento y perfil Touch |
| Imagen | Native Framegen, principalmente Balanced, hasta 1792 × 2016 por ojo |

En dos pruebas breves de la **Alpha 2** con el visor a **72 Hz** y una **RTX 4080 SUPER de 16 GB** usamos **Ultra Performance**, **Light** y una escala del **80%**. Elegimos por separado el perfil de imagen experimental **Performance**. En GeForce, el perfil predeterminado es **Balanced**.

Las cifras corresponden al uso de VRAM de **toda la tarjeta**. Cada media incluye todas las muestras de su prueba en VR.

| Gráficos en VR | VRAM media | VRAM máxima |
| --- | ---: | ---: |
| Ocho grupos en **Low** | 8,07 GiB | 8,31 GiB |
| Cuatro en **Medium** y cuatro en **Low** | 8,71 GiB | 8,93 GiB |

En la segunda prueba subimos a **Medium** las texturas y el filtrado, las nubes y la iluminación volumétrica, el terreno y el nivel de detalle. Estas mediciones no permiten saber cómo funcionará el juego en tarjetas con menos memoria.

Este equipo sirve de referencia. **Aún no hay requisitos mínimos confirmados de GPU ni de VRAM.** Faltan pruebas independientes con la RTX 5070, tarjetas con menos memoria, Radeon y otros visores. La compatibilidad con Radeon es experimental. Esta alfa no admite gráficas Intel.

## Instalar y jugar

> **¿Actualizas desde alguna versión entre Alpha 2 y Alpha 4?** Usa el Player de Alpha 5 para [desinstalar la versión anterior](#desinstalar-o-actualizar) antes de instalar la nueva.

> Después de una instalación o un inicio correctos, Player conserva las tres copias de seguridad completas más recientes. También conserva una copia anterior si es la última que contiene las partidas guardadas de un perfil. Player elimina permanentemente las demás copias completas antiguas. Mueve una copia a otro lugar para conservarla permanentemente. (`%LOCALAPPDATA%\ds2vr\backups`)

1. **Protege tus partidas.** Cierra el juego, comprueba tu cuenta de Steam y espera a que termine la sincronización. Copia toda la carpeta `DEATH STRANDING 2 - ON THE BEACH` de Documentos en un lugar seguro. Player usa las partidas habituales y hace una copia local al instalar y antes de cada inicio con **Play now**. No puede comprobar la cuenta ni el estado de sincronización de Steam Cloud.
2. **Extrae el ZIP fuera de la carpeta del juego.** Usa una carpeta nueva para cada versión y lee `README.txt`. Si usas Radeon, inicia primero el juego sin el mod para que cree la configuración gráfica. Si otro mod ya usa `version.dll`, detente.
3. **Abre `DS2 VR Player.exe`.** Comprueba la carpeta que contiene `DS2.exe`. Si aparece **Previous version**, [desinstala esa versión](#desinstalar-o-actualizar) primero. Pulsa **Install** y espera a que aparezca **Installed**. Si falla la copia o faltan partidas, detente y revisa la cuenta y los archivos. Player funciona sin Python.
4. **Conecta el visor.** Selecciona su entorno de ejecución OpenXR y desactiva la generación externa de fotogramas, incluido OFXR. Para ahorrar VRAM, prueba [Ultra Performance](#ultra-performance). Con la configuración estándar, empieza con **Native Framegen**, **Balanced** en GeForce o AMD FSR en Radeon, escala del **80%** y **Window** para las escenas.
5. **Elige la frecuencia en la aplicación del visor.** Si el visor lo permite, prueba 72 Hz con Ultra Performance o 90 Hz con la configuración estándar. Elige la misma frecuencia en Player. Pulsa **Save settings** si aparece, luego **Play now** una sola vez y espera a que terminen de compilarse los shaders.
6. **Haz una prueba corta.** Usa **Continue** para cargar una partida en una zona abierta. Mira al frente y selecciona **Settings → Recenter** con el gatillo derecho. Espera la confirmación y pulsa B. Camina, gira despacio y comprueba la imagen en ambos ojos. Si sientes molestias, detente.

La interfaz ofrece **English** y **Português (BR)**. Al iniciar por primera vez, Player usa portugués de Brasil si Windows está en portugués. En los demás casos, incluso si falla la detección, usa inglés. Cambia el idioma en la parte superior de Player o en **Settings → Comfort → Language** en VR. Se respeta la elección guardada. Esta guía utiliza los nombres de los botones en inglés.

En **Comfort**, compara **Immersive** y **Comfort** con tus cambios actuales. Elige los cambios que quieras y después selecciona **Apply selection** y **Save settings**. Puedes previsualizar un perfil mientras el juego está en marcha.

## Ultra Performance

Con el juego cerrado, abre **Picture → Ultra Performance**. El perfil está disponible para cualquier tarjeta compatible. Si no hay un perfil guardado y Player detecta hasta 12 GB de VRAM dedicada, selecciona Ultra Performance automáticamente. Esto incluye las Radeon, cuyo soporte es experimental. Aún falta comprobar si se puede jugar con 12 GB.

El perfil empieza con **Light** (hasta 1280 × 1440 por ojo), escala del **80%**, **Native Framegen** y **Balanced** en GeForce o AMD FSR en Radeon. La calidad gráfica empieza en **Low** para la sesión de VR. El mod conserva los ajustes gráficos guardados para jugar en el monitor.

### PICO

Si PICO ya te da estereoscopia, déjalo en el menú del juego. Elige la escala de VR en Player. Con PICO Quality activo, la resolución dinámica desactivada y la generación de fotogramas del juego desactivada, el mod pide al juego que desactive el escalado PICO al ajustar la resolución de VR. El menú puede seguir mostrando PICO para el antialiasing.

Revisa la escala activa en **Settings → Frame stats** dentro de VR. Si el juego mantiene texturas más pequeñas, GeForce con DLSS puede limitar la escala al 60% de forma temporal. Tu elección guardada se mantiene igual. En Radeon, el FSR experimental necesita una entrada a tamaño completo. Si el juego sigue renderizando a una resolución reducida, la imagen se ve plana.

Con el juego cerrado, elige **Picture → Intermediate** para probar una mezcla de ajustes de calidad. Este preset usa una escala del 100% en GeForce y del 80% en Radeon. Ajusta tu visor a 90 Hz para un objetivo de 30 pares estereoscópicos por segundo.

### Ajustar la imagen

1. Abre **Advanced · in-game VR graphics** y elige **Low** en **Overall quality** para los ocho grupos. Pulsa **Save settings**, inicia el juego y prueba un recorrido que conozcas bien.
2. Si el juego va fluido, ciérralo y sube solo **Textures and filtering** a **Medium**. Pulsa **Save settings**, vuelve a abrir el juego y repite el mismo recorrido.
3. Si sigues jugando con comodidad, prueba un grupo más cada vez. Si notas tirones o fallos gráficos, deshaz el último cambio, guarda y vuelve a probar.

**Overall quality** permite aplicar **Low**, **Medium** o **High** a los ocho grupos a la vez. También puedes ajustar por separado las nubes y la iluminación volumétrica, el terreno, las sombras, el nivel de detalle, los reflejos, la oclusión ambiental y la translucidez. Si combinas niveles, aparece **Custom**. El trazado de rayos permanece desactivado en todos los niveles.

**Restore Ultra Performance** restablece los gráficos y los ajustes de VR iniciales del perfil. Vuelve a guardar para conservar los cambios.

**Shadows** también controla la resolución de las sombras y las sombras en espacio de pantalla. **Translucency** usa la mitad de la resolución en Low y Medium y la resolución completa en High. Al desactivar Ultra Performance se conservan los ocho ajustes guardados.

### Frecuencia y generación de fotogramas

En **Picture → Advanced · refresh rate and multiplier**, **Desired rate** indica tu preferencia. Cambia la frecuencia real en la aplicación del visor. **OpenXR now** muestra la frecuencia que comunica OpenXR al jugar. **Last Player reading** corresponde a una sesión anterior. La escala del **80%** es independiente de los Hz.

| Frecuencia de OpenXR | Objetivo estándar | Objetivo de Ultra Performance |
| --- | --- | --- |
| 72 Hz | 36 pares/s × 2 | 24 pares/s × 3 |
| 80 Hz | ≈26,7 pares/s × 3 | 20 pares/s × 4 |
| 90 Hz | 30 pares/s × 3 | 30 pares/s × 3 |
| 120 Hz | 30 pares/s × 4 | 30 pares/s × 4 |

Ultra Performance empieza con una preferencia de 72 Hz y activa **Economy** para 72 y 80 Hz. Solo se aplica el ajuste de la frecuencia que comunica OpenXR. Los objetivos de Native Framegen son estimaciones. Economy es experimental y puede aumentar la latencia. Si notas retraso al girar la cabeza, desactiva Economy para esa frecuencia, guarda y vuelve a abrir el juego.

## Controles

> **Menú principal** · Si el panel **Guide** está abierto, pulsa **B** para cerrarlo. Con la mano izquierda abajo, mueve la palanca izquierda hacia arriba o hacia abajo y confirma con **A** en el mando derecho.

> Si el menú no responde después de cerrar Guide, comprueba tu perfil en **Controls** y reinicia el juego. También puedes seguir usando un mando de Xbox. No existe un modo exclusivo para gamepad.

> **Si un menú pide la cruceta**, deja que la palanca izquierda vuelva al centro. Mantén la mano izquierda junto a la oreja izquierda sin pulsar Grip. Mueve la misma palanca para usarla como cruceta (D-pad, ↑ ↓ ← →). En los menús también puedes usar la palanca derecha junto a la oreja derecha. Suelta la palanca antes de bajar la mano.

El panel de VR cancela un clic si el controlador se desconecta. Suelta el gatillo antes de intentarlo de nuevo.

| Acción | Cómo hacerlo |
| --- | --- |
| Abrir el panel de VR a pie | Pulsa brevemente el botón Menu elegido. Mantenlo pulsado para abrir el menú del juego. |
| Abrir el panel de VR desde un menú del juego | Mantén pulsado Menu un segundo. Durante las cinemáticas, el juego controla ese botón. Algunas secuencias no permiten pausar. |
| Navegar por una terminal | Mantén la mano izquierda abajo y usa la palanca izquierda. La vista previa del mapa permanece fija. |
| Desplazar el mapa interactivo | Mueve la palanca izquierda. Acerca la mano a la oreja para elegir opciones con la cruceta. |
| Subir por una cuerda o escalera con la palanca | En **Settings → Comfort**, desactiva **Ropes and ladders by hand**. **Two hands on ledges** solo afecta al impulso para subir a un saliente. |
| Buscar un gesto | Abre **How to play** en Player y busca el control o la acción. |

### Personalizar los controles

1. Cierra el juego. En Player, abre **Controls**. Elige **Meta Quest** (predeterminado) si el sistema usa o emula mandos Touch. Con mandos Index, incluso si usas un visor Pimax, prueba **Valve Index** (experimental). Presiona con firmeza el panel táctil izquierdo para abrir el menú del mod.
2. Busca la función y elige una entrada del mismo tipo. El perfil pasa a **Custom**. Si otra función ya usa esa entrada, ambas se intercambian. En la configuración predeterminada de Quest, al asignar **Right B** a **Confirm / pick up**, **Back / cancel** pasa a **Right A**. El movimiento de cada stick es independiente de la pulsación. Revisa los cambios, pulsa **Save settings** y reinicia el juego. Cada perfil conserva sus propios ajustes.

Antes de guardar, puedes usar **Undo** para deshacer el último cambio. Para recuperar los valores predeterminados, pulsa **Reset profile** y **Save settings** en el PC. Con **Export JSON** e **Import JSON** puedes compartir un perfil de DS2 VR a la vez.

Si falla un botón, cierra el juego y abre **Controls**. Player indica las entradas que no estaban disponibles en la última sesión de OpenXR con ambos mandos y puede sugerir una alternativa para Menu, Confirm o Back. El sistema aún puede reservarse un botón. No hay un perfil específico para PS VR2 Sense.

### Cambiar el botón Menu

Este atajo sirve para el perfil predeterminado de Quest. Si has personalizado el perfil, cambia el botón Menu en [Controls](#personalizar-los-controles). La configuración personalizada tiene prioridad sobre `menu_button`.

En Player, abre **Controls → Menu button**. Deja **Left Menu** o elige la pulsación del stick izquierdo (**L3**) o derecho (**R3**). Pulsa **Save settings** y reinicia el juego. La guía y los iconos de los botones se adaptan a tu selección.

Si eliges L3, usa el botón Menu original para correr. Si eliges R3, úsalo para saltar. Para desmontar un vehículo, mantén pulsados a la vez el botón Menu original y el otro stick. Si el visor se reserva el botón Menu, este atajo deja de estar disponible. Aún puedes balancear los dos brazos para correr y levantarlos para saltar.

Player guarda `menu_button` en `%LOCALAPPDATA%\ds2vr\fit.json` (`0` para Menu, `1` para L3, `2` para R3). Si OpenXR no detecta la pulsación, vuelve a **Left Menu** en Player.

<a name="balance"></a>

### Arm reach for balance

En VR, abre **Settings → Comfort → Arm reach for balance** y selecciona **Measure**. Mira al frente, suelta ambos grips y gatillos, y abre los brazos con comodidad a los lados durante un segundo. El mod mide cada lado por separado.

Para estabilizar tu equilibrio, abre ambos brazos con las manos abiertas mientras te mueves o cuando aparezca el aviso de equilibrio. Cada brazo debe alcanzar el 60% de su medición (al menos 36 cm). Después puedes doblar los codos y mantenerlos al 50% (al menos 31 cm). Sin calibración, los umbrales son 45 cm y 38 cm por brazo.

<a name="vehicle-visor"></a>

### Full vehicle visor

En un vehículo, mantén el Grip izquierdo junto a tu oreja izquierda. Mira a un objetivo y pulsa X cuando puedas colocar un marcador. Para bajarte, suelta el Grip o baja la mano, luego suelta X y vuelve a pulsarla. Desactiva **Full vehicle visor** para usar la brújula compacta.

Para dirigir con el cuerpo, activa **Comfort → Advanced → Board and vehicles → Lean to steer the board**. Esta opción viene desactivada. Inclina la cabeza y el torso a la vez para girar suavemente. El stick izquierdo tiene prioridad. Centra el stick y el cuerpo antes de volver a inclinarte.

### Colocar una escalera

**Settings → Experimental → Ladder placement**

**Immersive** conserva los gestos y gatillos habituales. Elige **Stabilized** para apuntar con el mando derecho sin inclinar la escalera al girar la muñeca, o **Head aiming** para apuntar con el punto del centro de la vista.

En ambos modos alternativos, mantén pulsado el gatillo izquierdo para ver la vista previa y pulsa el derecho para colocar la escalera. Suelta el izquierdo para cancelar. Pulsa **X** durante la vista previa para cambiar la longitud cuando esté disponible. Puedes cambiar de modo en VR. La elección se guarda sin afectar a la escalada ni a las anclas.

### Rueda de equipo y cambio de arma

Cuando estés a pie, cierra el panel **Guide** con **B** si sigue abierto. El tutorial comienza en un momento tranquilo. Acercar la mano a la oreja activa la cruceta. Para la rueda, usa la **muñeca izquierda**.

1. Suelta los dos botones Grip y los gatillos. Mira la muñeca izquierda como si consultaras la hora.
2. Centra la **palanca derecha**. Muévela hacia arriba para abrir **Weapons**, hacia abajo para **Tools** o a la derecha para **Actions**. Si la flecha derecha indica **Page**, abre **Weapons**, centra la palanca y pulsa **A** para cambiar de pestaña.
3. Deja que la palanca vuelva al centro. Sin apartar la vista de la muñeca, apunta con la mano derecha o mueve la palanca derecha hacia un objeto. Cuando se ilumine, aprieta el **Grip derecho** o pulsa **Y** para seleccionarlo. Baja la muñeca para cancelar.
4. Con la rueda cerrada, mantén pulsado el **Grip izquierdo** y pulsa **Y** para cambiar de arma. Pulsa solo **Y** para sacar o guardar el arma.

Para omitir o repetir el tutorial, pulsa el botón **Menu** elegido y abre **Guide → Wheel tutorial**. Elige **Skip** o **Replay**. Si está desactivado, selecciona **Settings → Comfort → Tutorial → Until learned**. En Player, busca `wheel` en **How to play**.

<a name="physical-reload"></a>
**Reload**

En **Comfort → Advanced → Combat and reloading → Reload**, elige **Automatic**, **Assisted manual** o **Physical manual**.

En cualquiera de los modos manuales, pulsa **B** para expulsar antes de tiempo un cargador extraíble. Mantén pulsado el Grip izquierdo junto a la cadera para tomar un cargador nuevo. Para la inserción asistida, acerca el cargador al arma. Para la inserción física, empújalo hacia arriba hasta notar el clic y luego suelta Grip. En una escopeta, alinea el cargador detrás de la mano que acciona el gatillo. Acciona el cerrojo de las armas largas.

Si el cargador no encaja con un clic, bájalo y vuelve a intentarlo o cambia a **Assisted manual**.

### Leer las opciones

En la Alpha 2, el mod puede mostrar automáticamente la imagen plana completa al detectar opciones recortadas en una escena en tiempo real. Si solo ves la cruceta, mira al frente y deja la palanca centrada. Acerca una mano a la oreja del mismo lado sin pulsar Grip. Espera un momento. El simple gesto de levantar la mano no envía ninguna dirección.

Cuando puedas leer las opciones, mueve la palanca de ese lado. Suéltala y baja la mano. La vista anterior debería volver unos segundos después de que desaparezcan las opciones. Si el texto sigue oculto, evita confirmar. Indica el modo de escena, el ojo afectado y si girar la cabeza ayudó. Evita revelar detalles de la historia.

## FPS en VR

En la Alpha 5, activa **Picture → Show FPS in VR** en Player o **Settings → Frame stats → Show FPS in VR** en el visor. El contador viene desactivado. Cierra el panel y espera un segundo. En primera persona, el contador sigue el movimiento de la cabeza por encima y a la derecha del punto de mira. Se oculta en los menús y empieza una nueva medición al volver.

| Indicador | Qué cuenta por segundo |
| --- | --- |
| Original | Pares de imágenes nuevos del juego. Las imágenes de ambos ojos cuentan como un par. |
| Generated | Fotogramas nuevos de Native Framegen enviados correctamente. Las repeticiones no aumentan esta cifra. |
| Submitted | Fotogramas estereoscópicos enviados a OpenXR, incluidas las repeticiones. |

**Hz** indica la frecuencia de actualización que comunica OpenXR. Lee cada columna por separado. Un fotograma generado puede usar ya el último original, por lo que sumar las dos primeras cifras puede sobrestimar el rendimiento. Con OFXR, **Generated** muestra `--`. Pulsa **F6** para consultar la capa externa. Anota `--` si no hay lectura y `0` si el valor medido es cero.

**Peak** muestra el hueco más largo que OpenXR predijo entre nuevos pares estereoscópicos en las últimas cinco lecturas. Un único hueco de 125 ms puede revelar un tirón breve incluso después de que el promedio se recupere.

## Problemas conocidos

| Síntoma | Qué probar o comunicar |
| --- | --- |
| Falta el texto de las opciones | En la Alpha 2, prueba la [imagen completa](#leer-las-opciones). En la Alpha 1, el gesto solo permite enviar direcciones. Algunas opciones pueden seguir ocultas. |
| Bordes recortados, créditos repetidos, luces que siguen la cabeza o cámara momentáneamente bajo el escenario | Indica el modo de escena y hacia dónde mirabas. Prueba **Window** entre escenas. |
| Una pierna parece fuera de lugar | Vuelve a centrar la vista. En **Settings → Comfort → Camera height**, empieza con 0 cm. |
| Tirones, defectos en la lluvia o manos que parpadean | Prueba **Balanced**. **Performance** es un perfil de imagen experimental. **Light** reduce la resolución de salida independientemente del perfil. |
| El agua se ve más oscura en un ojo | Indica qué ojo y si el suelo cercano también cambia. Puede ocurrir con **Balanced**. |
| Cuesta guardar o recoger carga | Describe la mano, el aviso y cuánto tuviste que estirar el brazo. Detente si el movimiento te resulta incómodo. |
| El juego o la sesión de VR siguen abiertos al salir | Indica qué quedó abierto y cuánto esperaste. Espera a que ambos se cierren antes de desinstalar o actualizar. El cierre se retrasó en dos pruebas adicionales del simulador. Falta comprobarlo en el juego real. |

## Desinstalar o actualizar

Sal desde el menú y espera a que se cierren el juego y la sesión de VR. Extrae el nuevo ZIP fuera de la carpeta del juego y abre `DS2 VR Player.exe`. Comprueba la carpeta y la versión en **Home**.

> [!IMPORTANT]
> El Player de Alpha 5 reconoce la DLL pública de Alpha 4 (`013277d`). En **Previous version**, elige **Remove**, espera a que aparezca **Not installed** y luego elige **Install**. Nunca sobrescribas una DLL desconocida.

Antes de actualizar, cierra el juego, VR y todos los Players. Haz una copia de tus partidas y, si existe `%LOCALAPPDATA%\ds2vr\fit.json`, cópialo a otra carpeta. El Player de Alpha 5 conserva y aplica las asignaciones válidas de Alpha 2.6. Una asignación personalizada completa y válida tiene prioridad sobre la elección sencilla del botón Menu. No puede recuperar una configuración perdida antes de esta actualización.

| Estado en Player | Qué hacer |
| --- | --- |
| **Previous version** | Pulsa **Remove** y confirma la carpeta y la versión. Para actualizar, pulsa **Install** después. Puedes hacer ambas cosas desde el nuevo Player. |
| **Installed** | Ya está instalada la versión de este paquete. Si quieres desinstalarla, pulsa **Remove** y confirma. |
| **Another DLL** | Detente. Conserva el archivo y comprueba qué mod lo instaló. Una versión que no figure en la lista puede requerir su Player original. |
| **Not installed** | Pulsa **Install** para instalar. Si solo querías quitar el mod, ya has terminado. |

Player solo elimina una `version.dll` verificada. Al confirmar, vuelve a comprobar el tamaño y el SHA-256 de las versiones anteriores, incluso si se instalaron manualmente. Si el archivo cambia o la eliminación queda pendiente, pulsa **Check again**. Nunca sobrescribas una DLL desconocida.

Tras desinstalar, abre el juego normal en Steam y comprueba tu progreso. Conserva `%LOCALAPPDATA%\ds2vr` con las copias y los ajustes. Quitar el mod no restaura partidas anteriores. Haz tus propias copias antes de instalar manualmente o iniciar el juego directamente desde Steam.

## Compartir resultados

[Comparte el resultado de compatibilidad](https://github.com/petonexus/ds2-vr/issues/new?template=compatibility.md) aunque todo haya ido bien. Para un problema concreto, [informa del fallo](https://github.com/petonexus/ds2-vr/issues/new?template=bug_report.md). Escribe en inglés en GitHub. Si no tienes acceso al repositorio del código, responde en la conversación donde recibiste la invitación.

Para una prueba de GPU de 15 minutos, compara **Light** y **Medium** en el mismo recorrido cambiando solo el límite de salida. Omite la segunda pasada si la primera te ha resultado incómoda.

- Incluye las versiones de Player y del juego, GPU de sobremesa o portátil, VRAM, controlador gráfico, visor, conexión, entorno OpenXR y Hz reales.
- Comprueba el modo, el perfil y la escala en **Settings → Frame stats**. Cierra el panel y anota [Original, Generated y Submitted](#fps-en-vr) en cada pasada. Describe qué sentiste al girar la cabeza. Con OFXR, indica por separado la entrada y la salida de **F6**.
- Cuenta si pudiste instalar, cargar una partida, jugar, salir y desinstalar. Si algo falló, indica los pasos mínimos para reproducirlo.

En **Problems → Startup details**, revisa el texto antes de seleccionar **Copy diagnosis**. El último paso registrado no confirma la profundidad en el visor.

Si está disponible, usa **Settings → Report → Mark problem now**. Guarda el informe antes de volver a iniciar el juego y revísalo en tu equipo. La grabación detallada es opcional y puede incluir movimientos de las manos. Evita publicar detalles de la historia, rutas personales, cuentas, partidas, capturas, registros o ZIP de soporte. Consulta la [guía de privacidad](../SECURITY.md#en-español).

## Acerca del proyecto

[**Petonexus**](https://github.com/petonexus) · [Descripción del proyecto](https://github.com/petonexus/ds2-vr/blob/main/README.es.md) · [Código del mod de Alpha 5](https://github.com/petonexus/ds2-vr-releases/releases/download/r48-alpha.5/DS2-VR-R48-e0a9a9e-Source.zip) (`e0a9a9eb999abd03856b8e8d72f4e0e53c32e72d`) · [Licencia del juego](https://store.steampowered.com/eula/3280350_eula_0)

Necesitas tu propia copia del juego. El paquete no incluye archivos del juego. Consulta `LICENSE.txt`, `THIRD_PARTY.md` y `NOTICES.txt` en el ZIP de Player. Es un proyecto independiente de aficionados sin afiliación con Kojima Productions, Sony Interactive Entertainment ni Nixxes.
