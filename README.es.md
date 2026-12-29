# Death Stranding 2 VR · Player

[English](README.md) · [Português](README.pt-BR.md) · **Español** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

[Versiones](https://github.com/petonexus/ds2-vr-releases/releases) · [Instalación](#instalar-y-jugar) · [Controles](#controles) · [FPS](#fps-en-vr) · [Problemas conocidos](#problemas-conocidos) · [Desinstalar o actualizar](#desinstalar-o-actualizar)

Mod gratuito y no oficial de realidad virtual para la versión de Steam de *Death Stranding 2: On the Beach* en Windows. Camina en primera persona, manipula la carga con los mandos de movimiento y abre el mapa en VR.

**R47 · Alpha 2** incluye un [contador de FPS en el visor](#fps-en-vr) y una forma de [ver la imagen completa al elegir](#leer-las-opciones). El nuevo Player puede [desinstalar versiones anteriores reconocidas](#desinstalar-o-actualizar), incluida la Alpha 1. La primera hora en otra versión de R47 incluyó una entrega, combate, el mapa y una partida guardada manualmente. Queda por probar la Alpha 2 con un visor y completar la campaña.

> [!IMPORTANT]
> **Haz una copia de tus partidas antes de jugar.** Algunas escenas recortan el texto de las opciones incluso en el modo **Window**. Si solo ves la cruceta, [prueba la vista completa](#leer-las-opciones). Espera a poder leer las opciones antes de elegir.

## Descargar Player

1. Abre [Releases](https://github.com/petonexus/ds2-vr-releases/releases) y comprueba en las notas de la **Pre-release** que tu versión del juego sea compatible. Esta guía corresponde a la Alpha 2. Para la Alpha 1, sigue el `README.txt` de ese paquete. Descarga la versión solo cuando aparezca el ZIP de Player.
2. Para la Alpha 2, busca **`DS2-VR-R47-c9efc51.zip`** en **Assets**. Contiene `DS2 VR Player.exe`. El ZIP que termina en `-Source.zip` incluye el código del mod. Los archivos **Source code** que GitHub genera aquí solo contienen la documentación de las versiones.
3. Descarga `SHA256SUMS.txt` de **Assets**. Compara el SHA-256 completo con la línea correspondiente al ZIP de Player. En PowerShell, sustituye `PLAYER.zip` por el nombre exacto del archivo descargado.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\PLAYER.zip'
```

El ejecutable y la DLL de esta alfa carecen de firma digital. Si el valor no coincide o Windows bloquea un archivo, detente y comunica el aviso. Mantén activas las protecciones del sistema.

## Equipo de prueba

| Componente | Primera sesión con visor · R47 `aa9eb66` |
| --- | --- |
| Juego | Steam para Windows, `1.10.89.0`, Direct3D 12 |
| PC | Windows 11 Pro, Core i5-13400F, 64 GB de RAM |
| Gráfica | GeForce RTX 4080 SUPER, 16 GB de VRAM |
| Visor | Meta Quest 3, Virtual Desktop OpenXR (VDXR), 90 Hz |
| Mandos | Dos mandos con seguimiento y perfil Touch |
| Imagen | Native Framegen, principalmente Balanced, hasta 1792 × 2016 por ojo |

Este equipo sirve de referencia. **Aún no hay requisitos mínimos confirmados de GPU ni de VRAM.** Faltan pruebas independientes con la RTX 5070, tarjetas con menos memoria, Radeon y otros visores. La compatibilidad con Radeon es experimental. Esta alfa no admite gráficas Intel.

## Instalar y jugar

1. **Protege tus partidas.** Cierra el juego, comprueba tu cuenta de Steam y espera a que termine la sincronización. Copia toda la carpeta `DEATH STRANDING 2 - ON THE BEACH` de Documentos en un lugar seguro. Player usa las partidas habituales y hace una copia local al instalar y antes de cada inicio con **Play now**. No puede comprobar la cuenta ni el estado de sincronización de Steam Cloud.
2. **Extrae el ZIP fuera de la carpeta del juego.** Usa una carpeta nueva para cada versión y lee `README.txt`. Si usas Radeon, inicia primero el juego sin el mod para que cree la configuración gráfica. Si otro mod ya usa `version.dll`, detente.
3. **Abre `DS2 VR Player.exe`.** Comprueba la carpeta que contiene `DS2.exe`. Si aparece **Previous version**, [desinstala esa versión](#desinstalar-o-actualizar) primero. Pulsa **Install** y espera a que aparezca **Installed**. Si falla la copia o faltan partidas, detente y revisa la cuenta y los archivos. Player funciona sin Python.
4. **Conecta el visor.** Selecciona su entorno de ejecución OpenXR. Empieza con la generación externa de fotogramas desactivada, incluido OFXR. Con GeForce, prueba **Native Framegen**, **Balanced**, escala del **80%** y **Window** para las escenas. Con poca VRAM, elige **Light** (hasta 1280 × 1440 por ojo). Con Radeon, usa los ajustes AMD FSR que muestra Player.
5. **Iguala la frecuencia de actualización.** Si es posible, elige 90 Hz tanto en la aplicación del visor como en Player. A 90 Hz con generación 3×, el objetivo es de 30 pares estereoscópicos originales por segundo. El rendimiento puede variar. Guarda los ajustes, pulsa **Play now** una sola vez y espera a que terminen de compilarse los shaders.
6. **Haz una prueba corta.** Usa **Continue** para cargar una partida en una zona abierta. Mira al frente y selecciona **Settings → Recenter** con el gatillo derecho. Espera la confirmación y pulsa B. Camina, gira despacio y comprueba la imagen en ambos ojos. Si sientes molestias, detente.

La interfaz ofrece **English** y **Português (BR)**. Al iniciar por primera vez, Player usa portugués de Brasil si Windows está en portugués. En los demás casos, incluso si falla la detección, usa inglés. Cambia el idioma en la parte superior de Player o en **Settings → Comfort → Language** en VR. Se respeta la elección guardada. Esta guía utiliza los nombres de los botones en inglés.

## Controles

> **Si un menú no responde a la palanca**, deja que la izquierda vuelva al centro. Mantén la mano izquierda junto a la oreja izquierda sin pulsar Grip. Mueve la misma palanca para usarla como cruceta (D-pad, ↑ ↓ ← →). En los menús también puedes usar la palanca derecha junto a la oreja derecha. Suelta la palanca antes de bajar la mano.

| Acción | Cómo hacerlo |
| --- | --- |
| Abrir el panel de VR a pie | Pulsa brevemente Menu en el mando izquierdo. Mantenlo pulsado para abrir el menú del juego. |
| Abrir el panel de VR desde un menú del juego | Mantén pulsado Menu un segundo. Durante las cinemáticas, el juego controla ese botón. Algunas secuencias no permiten pausar. |
| Navegar por una terminal | Mantén la mano izquierda abajo y usa la palanca izquierda. La vista previa del mapa permanece fija. |
| Desplazar el mapa interactivo | Mueve la palanca izquierda. Acerca la mano a la oreja para elegir opciones con la cruceta. |
| Subir por una cuerda o escalera con la palanca | En **Settings → Comfort**, desactiva **Ropes and ladders by hand**. **Two hands on ledges** solo afecta al impulso para subir a un saliente. |
| Buscar un gesto | Abre **How to play** en Player y busca el control o la acción. |

### Leer las opciones

En la Alpha 2, el mod puede mostrar automáticamente la imagen plana completa al detectar opciones recortadas en una escena en tiempo real. Si solo ves la cruceta, mira al frente y deja la palanca centrada. Acerca una mano a la oreja del mismo lado sin pulsar Grip. Espera un momento. El simple gesto de levantar la mano no envía ninguna dirección.

Cuando puedas leer las opciones, mueve la palanca de ese lado. Suéltala y baja la mano. La vista anterior debería volver unos segundos después de que desaparezcan las opciones. Si el texto sigue oculto, evita confirmar. Indica el modo de escena, el ojo afectado y si girar la cabeza ayudó. Evita revelar detalles de la historia.

## FPS en VR

En la Alpha 2, activa **Picture → Show FPS in VR** en Player o **Settings → Frame stats → Show FPS in VR** en el visor. El contador viene desactivado. Cierra el panel y espera un segundo. En primera persona, el contador sigue el movimiento de la cabeza en la esquina superior derecha. Se oculta en los menús y empieza una nueva medición al volver.

| Indicador | Qué cuenta por segundo |
| --- | --- |
| Original | Pares de imágenes nuevos del juego. Las imágenes de ambos ojos cuentan como un par. |
| Generated | Fotogramas nuevos de Native Framegen enviados correctamente. Las repeticiones no aumentan esta cifra. |
| Submitted | Fotogramas estereoscópicos enviados a OpenXR, incluidas las repeticiones. |

**Hz** indica la frecuencia de actualización que comunica el visor. Lee cada columna por separado. Un fotograma generado puede usar ya el último original, por lo que sumar las dos primeras cifras puede sobrestimar el rendimiento. Con OFXR, **Generated** muestra `--`. Pulsa **F6** para consultar la capa externa. Anota `--` si no hay lectura y `0` si el valor medido es cero.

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

Si está disponible, usa **Settings → Report → Mark problem now**. Guarda el informe antes de volver a iniciar el juego y revísalo en tu equipo. La grabación detallada es opcional y puede incluir movimientos de las manos. Evita publicar detalles de la historia, rutas personales, cuentas, partidas, capturas, registros o ZIP de soporte. Consulta la [guía de privacidad](SECURITY.md#en-español).

## Acerca del proyecto

Por Marco ([petonexus](https://github.com/petonexus)). [Descripción del proyecto](https://github.com/petonexus/ds2-vr/blob/main/README.es.md) · [Código del mod en c9efc51](https://github.com/petonexus/ds2-vr/commit/c9efc5118cd32af2513774ae2776270e43d152a7) · [Licencia del juego](https://store.steampowered.com/eula/3280350_eula_0)

Necesitas tu propia copia del juego. El paquete no incluye archivos del juego. Consulta `LICENSE.txt`, `THIRD_PARTY.md` y `NOTICES.txt` en el ZIP de Player. Es un proyecto independiente de aficionados sin afiliación con Kojima Productions, Sony Interactive Entertainment ni Nixxes.
