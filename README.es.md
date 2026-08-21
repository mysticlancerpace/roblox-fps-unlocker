<div align="center">

<img src="assets/banner.svg" alt="Desbloquear FPS en Roblox: Roblox se queda en 60 FPS y un monitor de 240 Hz puede mostrar 240 cuadros por segundo" width="100%">

<h1>FPS Unlocker for Roblox — Desbloquear FPS en Roblox y quitar el lag, gratis para Windows</h1>

<p><b>FPS Unlocker for Roblox</b> es un <b>desbloqueador de FPS para Roblox</b> gratis y de código abierto para Windows 10 y 11 que ajusta con un clic el <b>límite de FPS de Roblox</b> a la frecuencia de tu monitor, lo conserva después de cada actualización de Roblox y <b>quita el lag</b> en servidores llenos.<br>
120, 144, 165 o <b>240 FPS en Roblox</b>, guardados en el mismo archivo de configuración que usa el menú del juego. Sin inyectar nada.</p>

<p>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest"><img alt="Última versión" src="https://img.shields.io/github/v/release/mysticlancerpace/roblox-fps-unlocker?style=flat-square&labelColor=12151c&color=4cb4ff"></a>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/stargazers"><img alt="Estrellas en GitHub" src="https://img.shields.io/github/stars/mysticlancerpace/roblox-fps-unlocker?style=flat-square&labelColor=12151c&color=4cb4ff"></a>
<a href="LICENSE"><img alt="Licencia MIT" src="https://img.shields.io/badge/licencia-MIT-4cb4ff?style=flat-square&labelColor=12151c"></a>
<img alt="Windows 10 y 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-4cb4ff?style=flat-square&labelColor=12151c">
<a href="https://github.com/DISCORD_INVITE"><img alt="Comunidad en Discord" src="https://img.shields.io/badge/Discord-unirse-4cb4ff?style=flat-square&labelColor=12151c"></a>
</p>

<p>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip"><img alt="Descargar FPS Unlocker for Roblox para Windows (instalador)" src="https://img.shields.io/badge/Descargar_para_Windows-instalador-4cb4ff?style=for-the-badge&labelColor=04182b&logo=windows&logoColor=white"></a>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip"><img alt="Descargar la versión portable" src="https://img.shields.io/badge/Portable-zip-12151c?style=for-the-badge&labelColor=12151c&color=222733"></a>
</p>

<a href="README.md">English</a> · <b>Español</b> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a>

<p>
<a href="#por-qué-roblox-está-limitado-a-60-fps">¿Por qué 60?</a> ·
<a href="#inicio-rápido-3-pasos">Inicio rápido</a> ·
<a href="#qué-hace">Funciones</a> ·
<a href="#opción-del-juego-vs-fps-unlocker">Opción del juego vs FPS Unlocker</a> ·
<a href="#preguntas-frecuentes">Preguntas frecuentes</a> ·
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest">Descargas</a>
</p>

</div>

---

## De un vistazo

| | |
|---|---|
| **Qué es** | Desbloqueador de FPS y mejoras de lag para Roblox en PC |
| **Precio / licencia** | Gratis, código abierto MIT. Sin anuncios, sin cuenta |
| **Plataformas** | Windows 10 (1909 o posterior) y Windows 11, x64. Roblox Player (de roblox.com o con Bloxstrap); la versión de Microsoft Store solo usa el límite de FPS |
| **Datos** | Sin telemetría. La única conexión es para buscar actualizaciones |
| **Funciones principales** | Límite de FPS ajustado a tu monitor (120 / 144 / 165 / 240 / Max), conservado tras las actualizaciones, mejoras de lag con fast flags permitidos, pausar apps en segundo plano, prueba de FPS antes y después, copias de seguridad y restaurar con un clic |
| **Qué cambia / qué nunca toca** | Límite de FPS: `FramerateCap` en `%LOCALAPPDATA%\Roblox\GlobalBasicSettings_13.xml`, el archivo que guarda la opción Velocidad de fotogramas máxima del juego. Mejoras de lag: flags permitidos en el `ClientAppSettings.json` de la carpeta de versión actual. Nunca abre el proceso de Roblox, no inyecta DLL ni edita memoria |
| **Anticheat** | Hyperion no se toca. Ninguna herramienta externa puede prometer nada en nombre de Roblox, y esta nunca dice ser "a prueba de baneos" |
| **Alternativa a** | `rbxfpsunlocker` (archivado en junio de 2024); funciona junto a la opción del juego y a Bloxstrap |
| **Versión** | 1.0.0 |

## ¿Por qué Roblox está limitado a 60 FPS?

Roblox viene con un **límite de 60 FPS**. La mayoría de los celulares, laptops y monitores de oficina se actualizan 60 veces por segundo, así que durante años 60 fue un valor razonable. Pero un monitor gamer de 144, 165 o 240 Hz puede mostrar muchos más cuadros. Con el límite puesto, el monitor repite la misma imagen varias veces y el juego se siente más pesado de lo que es.

Dicho fácil: **tu PC quizá puede dibujar más de 200 cuadros por segundo, Roblox le pide que pare en 60 y tu monitor se queda esperando.**

Hubo dos cambios recientes, y por eso muchas guías para desbloquear FPS en Roblox ya no sirven:

1. **2024:** Roblox agregó la opción **Velocidad de fotogramas máxima** (Maximum Frame Rate) en la configuración del juego en PC. Tiene algunos valores fijos, hasta 240.
2. **29 de septiembre de 2025:** Roblox empezó a leer solo una **lista permitida** (allowlist) de fast flags desde `ClientAppSettings.json`. El flag antiguo de FPS no está en esa lista, así que los trucos que dependían de él ahora se ignoran.

FPS Unlocker for Roblox trabaja con esos dos cambios, no contra ellos. Guarda el límite de FPS en el mismo lugar donde lo guarda el menú del juego, lo ajusta a tu monitor, lo revisa después de cada actualización de Roblox y para quitar el lag usa solo flags que Roblox sigue permitiendo.

## Inicio rápido (3 pasos)

| 1. Descarga | 2. Cierra Roblox | 3. Haz clic en **Unlock** |
|---|---|---|
| Baja el [instalador o el zip portable](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest). No necesitas cuenta. | Roblox guarda su configuración al cerrarse, así que tiene que estar cerrado para que el nuevo límite se quede. | La app lee la frecuencia de tu monitor (aquí 240 Hz) y pone el límite en ese valor. Entra a un juego y presiona <kbd>Shift</kbd>+<kbd>F5</kbd> para ver los FPS. |

<div align="center">
<img src="assets/gifs/unlock-roblox-fps.gif" alt="Demo para desbloquear FPS en Roblox: se elige 120, 144 y luego 240 FPS y se hace clic en Unlock 240 FPS" width="860">
</div>

## Qué hace

<table>
<tr>
<td width="33%" valign="top">✓ <b>Desbloquear FPS con un clic</b><br><sub>Pone el límite de Roblox en 120, 144, 165, 240 o Max. Por defecto usa la frecuencia de tu monitor.</sub></td>
<td width="33%" valign="top">✓ <b>Se mantiene tras las actualizaciones</b><br><sub>Roblox instala cada actualización en una carpeta <code>version-…</code> nueva. La app lo detecta, vuelve a aplicar las mejoras de lag ahí y revisa el límite.</sub></td>
<td width="33%" valign="top">✓ <b>Más ligero en servidores llenos</b><br><sub>Detalle más simple a lo lejos y pasto a menor distancia, solo con flags de la lista permitida de Roblox.</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>Calidad de texturas</b><br><sub>Baja, Auto o Alta. Baja ahorra memoria de video en tarjetas de 4 GB y laptops.</sub></td>
<td valign="top">✓ <b>Sin sombras</b><br><sub>Pausa la actualización de luces y sombras. Suele ser lo que más ayuda con gráficos integrados.</sub></td>
<td valign="top">✓ <b>Pausar apps en segundo plano</b><br><sub>La sincronización de OneDrive, los launchers y los actualizadores esperan mientras Roblox está abierto y luego vuelven.</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>Prueba de FPS antes y después</b><br><sub>30 o 60 segundos, tiempos de cuadro medidos con PresentMon desde fuera de Roblox: FPS promedio, 1% low y tiempo de cuadro.</sub></td>
<td valign="top">✓ <b>Encuentra cada instalación de Roblox</b><br><sub>Roblox Player, Bloxstrap y la versión de Microsoft Store, para que los cambios vayan al lugar correcto.</sub></td>
<td valign="top">✓ <b>Copias de seguridad y restaurar con un clic</b><br><sub>Se guardan antes de cada cambio. Tu configuración original se conserva siempre y puede volver al desinstalar.</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>API gráfica y antialiasing</b><br><sub>Prueba DirectX 11 o Vulkan si tienes tirones; apaga el MSAA forzado para ganar velocidad.</sub></td>
<td valign="top">✓ <b>No inyecta nada</b><br><sub>Sin DLL, sin editar memoria, Hyperion no se toca. Solo cambian los archivos de configuración de Roblox.</sub></td>
<td valign="top">✓ <b>Gratis, abierto y privado</b><br><sub>Licencia MIT, sin anuncios, sin cuenta, sin telemetría. La única conexión a internet es para buscar actualizaciones.</sub></td>
</tr>
</table>

## Capturas

<div align="center">
<img src="assets/screenshots/roblox-lag-fix.png" alt="Pantalla para quitar el lag en Roblox: calidad de texturas, detalle a lo lejos, pasto, sombras, API gráfica y pausar apps en segundo plano" width="860">
<table>
<tr>
<td width="50%"><img src="assets/screenshots/roblox-fps-test-before-after.png" alt="Prueba de FPS en Roblox: gráfica de tiempo de cuadro antes y después de desbloquear, promedio de 60 a 212 FPS, 1% low de 49 a 141" width="420"></td>
<td width="50%"><img src="assets/screenshots/roblox-update-keeps-fps-unlock.png" alt="Pantalla de instalaciones de Roblox: carpeta de versión, Bloxstrap detectado y configuración aplicada de nuevo tras la actualización" width="420"></td>
</tr>
<tr>
<td align="center"><sub>Prueba de FPS: los mismos 30 segundos, antes y después</sub></td>
<td align="center"><sub>Roblox se actualizó y tus 240 se quedaron</sub></td>
</tr>
</table>
</div>

<details>
<summary><b>Dos pantallas más: copias de seguridad y ajustes</b></summary>
<br>
<img src="assets/screenshots/roblox-settings-backup-restore.png" alt="Copias de seguridad de la configuración de Roblox con la configuración original guardada para siempre" width="420">
<img src="assets/screenshots/roblox-fps-unlocker-settings.png" alt="Ajustes de FPS Unlocker for Roblox: monitor de 240 Hz detectado, el límite sigue la frecuencia, inicio con Windows" width="420">
<br>
<img src="assets/gifs/roblox-update-reapply.gif" alt="Se detecta una actualización de Roblox, se encuentra la nueva carpeta de versión y se vuelven a aplicar los 240 FPS" width="420">
<img src="assets/gifs/roblox-fps-test.gif" alt="Prueba de FPS en Roblox grabando tiempos de cuadro durante 30 segundos y mostrando el resultado antes y después" width="420">
</details>

<p><sub>La interfaz de la app aparece en inglés en las capturas; también está disponible en español (Settings → Language).</sub></p>

## Opción del juego vs FPS Unlocker

Siendo honestos: **la opción integrada de Velocidad de fotogramas máxima funciona bien**. Si la frecuencia de tu monitor es uno de sus valores y no te interesa quitar el lag, quizá no necesites esta app. Estas son las diferencias al momento de escribir esto:

| | Opción dentro de Roblox | FPS Unlocker for Roblox |
|---|---|---|
| Precio | Gratis | Gratis, código abierto (MIT) |
| Valores de límite | Pasos fijos, hasta 240 | Cualquier valor según tu monitor (por ejemplo 165 o 175), hasta 240, más Max |
| Conoce la frecuencia de tu monitor | No, eliges un paso | Sí, la lee de Windows |
| Después de una actualización de Roblox | El límite se mantiene | El límite se revisa y las mejoras de lag se copian a la carpeta nueva |
| Para quitar el lag | Un control de Calidad gráfica | Texturas, detalle a lo lejos, pasto, sombras, API gráfica, antialiasing |
| Pausar apps en segundo plano | No | Sí, mientras Roblox está abierto |
| Prueba de FPS antes y después | Contador de FPS (<kbd>Shift</kbd>+<kbd>F5</kbd>) | Registro de tiempos de cuadro, promedio, 1% low |
| Copias de seguridad | No hacen falta | Antes de cada cambio, con un clic |
| Plataformas | Windows, y Mac donde Roblox la ofrezca | Solo Windows 10 y 11 |

**Otras herramientas, sin rodeos:** el conocido `rbxfpsunlocker` de código abierto fue archivado por su autor en junio de 2024, después de que Roblox agregó la opción en el juego. Los launchers alternativos (bootstrappers) como Bloxstrap y Fishstrap tienen su propio editor de fast flags; desde la lista permitida, también solo pueden aplicar flags permitidos. FPS Unlocker funciona junto a ellos: si encuentra Bloxstrap, le deja los fast flags a Bloxstrap y solo pone el límite de FPS. Todo esto es al momento de escribir y puede cambiar.

## Mitos, desmentidos

| Quizá leíste | Lo que de verdad pasa |
|---|---|
| "Para pasar de 60 FPS necesitas un inyector." | No. Roblox tiene su propia opción de Velocidad de fotogramas máxima y el límite se guarda en un archivo de configuración normal. |
| "Pega `DFIntTaskSchedulerTargetFps` en ClientAppSettings.json." | Desde el 29 de septiembre de 2025 Roblox ignora los flags que no están en su lista permitida, y este no está. |
| "Más FPS es menos ping." | Los FPS dependen de qué tan rápido dibuja tu PC. El ping es tu conexión con el servidor. Desbloquear FPS hace el juego más fluido, no la red más rápida. |
| "Desbloquear FPS va a quemar tu PC." | Tu tarjeta de video trabaja más a 240 que a 60, como en cualquier otro juego. En una laptop con batería, 60 o 120 es una buena opción. |
| "Cualquier FPS unlocker es seguro contra baneos." | Ninguna herramienta puede prometer eso. Esta solo cambia archivos de configuración, lo mismo que hace el menú del juego. |

## Descarga

| Paquete | Archivo | Notas |
|---|---|---|
| Instalador | [`roblox-fps-unlocker.zip`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | Recomendado. Incluye el vigilante en la bandeja que vuelve a aplicar todo tras cada actualización de Roblox |
| Portable | [`roblox-fps-unlocker.zip`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | Sin instalar. Los ajustes quedan en la carpeta de la app |
| Sumas de verificación | [`SHA256SUMS.txt`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | Verifica antes de ejecutar |
| winget / Scoop | `winget install FPSUnlockerRoblox` · `scoop install roblox-fps-unlocker` | Se envían después de la 1.0.0, pueden tardar en estar disponibles |

**Requisitos:** Windows 10 (1909 o posterior) o Windows 11, x64, unos 9 MB de espacio. Roblox Player instalado desde roblox.com (o con Bloxstrap). La versión de Roblox de Microsoft Store solo puede usar el límite de FPS, no las mejoras de lag.

Windows SmartScreen puede mostrar un aviso con apps nuevas y con pocas descargas. Revisa la suma SHA-256 y descarga solo desde la página de Releases de este repositorio.

## Preguntas frecuentes

<details>
<summary><b>¿Cómo aumentar los FPS en Roblox a más de 60?</b></summary>

Cierra Roblox, abre FPS Unlocker, deja el valor sugerido (la frecuencia de tu monitor) y haz clic en **Unlock**. Sin la app: en Roblox abre el menú (<kbd>Esc</kbd>) → Configuración → **Velocidad de fotogramas máxima** y elige el valor más alto que soporte tu monitor. En ambos casos revisa que Windows use tu monitor a su frecuencia completa (Configuración → Pantalla → Configuración de pantalla avanzada).
</details>

<details>
<summary><b>¿Me pueden banear por usar un FPS unlocker en Roblox?</b></summary>

Ninguna herramienta externa puede prometer eso en nombre de Roblox, pero esta solo cambia los archivos de configuración de Roblox: el límite de FPS que también guarda el menú del juego y fast flags que Roblox incluye en su lista permitida pública. No inyecta nada, no lee ni escribe memoria y no toca el anticheat (Hyperion). Roblox dijo que los flags fuera de la lista simplemente se ignoran. Este proyecto nunca dice ser "a prueba de baneos" ni "indetectable".
</details>

<details>
<summary><b>¿Toca el anticheat Hyperion / Byfron?</b></summary>

No. La app no abre el proceso de Roblox. Escribe archivos mientras Roblox está cerrado y, cuando haces una prueba de FPS, lee los tiempos de cuadro desde Windows con PresentMon (el mismo sistema de eventos que usan los overlays y los programas de grabación).
</details>

<details>
<summary><b>Límite de 240 FPS en Roblox: ¿se puede pasar de 240?</b></summary>

No de forma confiable. 240 es el valor más alto que Roblox soporta oficialmente al momento de escribir esto. El botón **Max** quita el límite en el archivo de configuración, pero las versiones recientes de Roblox pueden seguir parando en 240, y el equipo de Roblox dijo que más de 240 no tiene soporte oficial. Para monitores de 360 Hz o 480 Hz, 240 es la opción segura.
</details>

<details>
<summary><b>Ya lo desbloqueé y Roblox sigue en 60 FPS. ¿Por qué?</b></summary>

Suele ser una de estas: Windows usa el monitor a 60 Hz; VSync o un limitador de cuadros está activo en el panel de NVIDIA, AMD o Intel; la laptop está en ahorro de batería; Roblox estaba abierto cuando aplicaste el cambio (sobrescribe el archivo al cerrarse); o cambiaste la Velocidad de fotogramas máxima en el juego después. La app te avisa de los dos últimos casos.
</details>

<details>
<summary><b>¿Los fast flags todavía funcionan en Roblox en 2026?</b></summary>

Solo los que están en la lista permitida de Roblox (desde el 29 de septiembre de 2025). Calidad de texturas, distancias de nivel de detalle, distancia del pasto, la API gráfica y el MSAA están en ella al momento de escribir esto; el flag antiguo de FPS no. Roblox dice que la lista puede cambiar, por eso la app revisa sus flags en cada versión.
</details>

<details>
<summary><b>¿Sirve para quitar el lag en Roblox?</b></summary>

Sí, si el lag viene de tu PC: pocos FPS en servidores llenos, memoria de video llena, tirones por apps en segundo plano. No puede arreglar el lag de red (ping alto, personajes que "saltan") ni un servidor lento.
</details>

<details>
<summary><b>¿Dónde están ClientAppSettings.json y GlobalBasicSettings_13.xml?</b></summary>

El límite de FPS está en `%LOCALAPPDATA%\Roblox\GlobalBasicSettings_13.xml` (`FramerateCap`). Los fast flags van en `%LOCALAPPDATA%\Roblox\Versions\version-…\ClientSettings\ClientAppSettings.json`, dentro de la carpeta de la versión actual; por eso desaparecen tras cada actualización si nada los copia.
</details>

<details>
<summary><b>¿Por qué se reiniciaron mis FPS en Roblox después de una actualización?</b></summary>

Roblox instala cada actualización en una carpeta `version-…` nueva y borra la anterior (con tu `ClientAppSettings.json`). Deja activado **Keep after updates**: el vigilante de la bandeja ve la carpeta nueva y vuelve a aplicar tus mejoras de lag, normalmente antes de que entres a un juego.
</details>

<details>
<summary><b>¿Hay FPS unlocker de Roblox para Mac, celular o Xbox?</b></summary>

No, esta app es solo para Windows. En Mac, busca la opción de Velocidad de fotogramas máxima dentro de Roblox. En celulares y consolas los FPS los deciden Roblox y el dispositivo.
</details>

<details>
<summary><b>¿Es un virus? Windows Defender o SmartScreen me avisó.</b></summary>

No, si la descargas desde la página de Releases de este repositorio. El código es público y cada versión trae sumas de verificación SHA-256. SmartScreen avisa con apps nuevas y con pocas descargas. Descarga solo desde la página de Releases de este repositorio; las copias en otros sitios pueden venir con malware.
</details>

<details>
<summary><b>¿Cómo deshago todo?</b></summary>

Abre **Backups**, elige **Original settings** y haz clic en **Restore this backup**, o haz clic en **Reset Roblox to its defaults**. Con **Restore on uninstall** activado, al desinstalar también vuelve tu configuración original.
</details>

## Hoja de ruta

- [x] Límite de FPS ajustado al monitor y conservado tras las actualizaciones de Roblox
- [x] Mejoras de lag solo con flags permitidos, pausar apps en segundo plano
- [x] Prueba de FPS antes y después con PresentMon
- [ ] Perfiles por monitor para laptops con pantalla externa
- [ ] Perfil de batería: 60 FPS con batería, frecuencia completa conectada
- [ ] Detección de Fishstrap y Voidstrap
- [ ] Más idiomas (portugués, alemán, filipino)

## Hecho con

<img alt="Tauri" src="https://img.shields.io/badge/Tauri-2-222733?style=flat-square&labelColor=12151c"> <img alt="Rust" src="https://img.shields.io/badge/Rust-stable-222733?style=flat-square&labelColor=12151c"> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-222733?style=flat-square&labelColor=12151c"> <img alt="PresentMon" src="https://img.shields.io/badge/PresentMon-frame_times-222733?style=flat-square&labelColor=12151c">

## Contribuir

Reportes de errores, traducciones y nuevas mejoras de lag son bienvenidos. Lee primero [CONTRIBUTING.md](CONTRIBUTING.md) (en inglés): cada cambio debe tocar solo archivos de configuración u opciones de Windows y poder deshacerse. Problemas de seguridad: [SECURITY.md](SECURITY.md).

<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/graphs/contributors"><img src="https://contrib.rocks/image?repo=mysticlancerpace/roblox-fps-unlocker" alt="Personas que contribuyen a FPS Unlocker for Roblox" width="400"></a>

<a href="https://star-history.com/#mysticlancerpace/roblox-fps-unlocker&Date"><img src="https://api.star-history.com/svg?repos=mysticlancerpace/roblox-fps-unlocker&type=Date&theme=dark" alt="Historial de estrellas de FPS Unlocker for Roblox" width="600"></a>

## Licencia y aviso legal

[MIT](LICENSE). FPS Unlocker for Roblox es un proyecto independiente de la comunidad. **No está afiliado, respaldado ni patrocinado por Roblox Corporation.** Roblox es una marca registrada de Roblox Corporation; aquí se menciona solo para indicar con qué juego funciona la app. No se usan logotipos, arte ni imágenes del juego. Usa la app de acuerdo con los Términos de uso de Roblox.

---

<div align="center">

Si FPS Unlocker for Roblox hizo tu juego más fluido, **⭐ dale una estrella al repo** para que otros jugadores lo encuentren.

<sub>Palabras clave: desbloquear fps roblox, aumentar fps roblox, quitar lag roblox, roblox 240 fps, límite de fps roblox, cómo tener más de 60 fps en roblox, fast flags roblox, roblox fps unlocker, roblox lag fix</sub>

</div>
