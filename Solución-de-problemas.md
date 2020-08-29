<h1 align="center"><br>Client-Side<br></h1>

## Update servers are currently unavailable / No puedo pulsar Play / Error when updating / Etc.
- **Aviso**
  - Esto sucede cuando no se puede conectar al servidor que utiliza el Launcher para verificar y descargar los archivos de TeknoMW3.
    - Esto no significa que necesariamente no funcionará la lista de servidores dentro del juego y esas cosas.
- **Solución 1**
  - Descarga [TeknoMW3 - 2.8.0.4b - Farewell Release](../wiki/Preguntas-Frecuentes#donde-puedo-descargar-la-última-versión-de-teknomw3) en caso de que no lo hayas hecho antes.
    - Es la actualización completa, para casos como este donde el Launcher no puede verificar y descargar los archivos.
  - Se paciente y espera ([GIF](https://gfycat.com/healthyinferiorarabianhorse)).
- **Solución 2**
  - Lo mismo que la _Solución 1_, pero luego descarga y usa el [Viejo Launcher](https://teknogods.com/wp-content/TeknoMW3_Client_Launcher_for_2.8.0.4b.7z) ([Mirror](../blob/master/TeknoMW3/Old-TeknoMW3-Client-Launcher-2804b-Hotfix.zip)).
- **Solución 3**
  - Solución Crítica: Utilice esta solución si las soluciones anteriores no funcionan.
    - Renombra `TeknoMW3C.dll` a `steam_api.dll` (haz una copia de seguridad de este archivo) y haz los cambios en [teknogods.ini](../wiki/Preguntas-Frecuentes#qué-significan-las-opciones-que-tiene-el-teknogodsini) como quieras y ejecuta el juego desde `iw5mp.exe` en lugar de TeknoMW3 Launcher.

## TeknoMW3_Client_Launcher.exe ha dejado de funcionar tras pulsar Play
- **Solución 1**
  - Ve a donde tienes el juego y crea una carpeta llamada `dw` y otra llamada `players2`. Luego de esto, vuelve a intentarlo.
- **Solución 2**
  - Descarga este [Hotfix Launcher for TeknoMW3](https://teknogods.com/wp-content/TeknoMW3_Client_Launcher_for_2.8.0.4b.7z) y ponlo donde tienes el juego.
    - Aunque la mejor opción (y recomendada) es que uses el [New TeknoMW3 Client Launcher](../wiki/Preguntas-Frecuentes#donde-puedo-descargar-la-última-versión-de-teknomw3).
- **Solución 3**
  - Solución Crítica: Utilice esta solución si las soluciones anteriores no funcionan.
    - Renombra `TeknoMW3C.dll` a `steam_api.dll` (haz una copia de seguridad de este archivo) y haz los cambios en [teknogods.ini](../wiki/Preguntas-Frecuentes#qué-significan-las-opciones-que-tiene-el-teknogodsini) como quieras y ejecuta el juego desde `iw5mp.exe` en lugar de TeknoMW3 Launcher.

## Mis valores de FPS y FOV no se guardan
- **Solución 1**
  - Descarga este [Hotfix Launcher for TeknoMW3](https://teknogods.com/wp-content/TeknoMW3_Client_Launcher_for_2.8.0.4b.7z) y ponlo donde tienes el juego.
    - Aunque la mejor opción (y recomendada) es que uses el [New TeknoMW3 Client Launcher](../wiki/Preguntas-Frecuentes#donde-puedo-descargar-la-última-versión-de-teknomw3).
- **Solución 2**
  - Abre tu [teknogods.ini](../wiki/Preguntas-Frecuentes#qué-significan-las-opciones-que-tiene-el-teknogodsini) y edita el valor para `FOV=XXX` y `Maxfps=XXX`, luego guarda y cierra el archivo.

## Cuando inicio el juego, me aparece un error diciendo que falta algún archivo .DLL en mi equipo / Couldn't load localization.txt / Couldn't load image xxx
- Debes reparar tu juego con Steam (lee [esto](../wiki/Cómo-verificar-mis-archivos-de-juego-con-Steam) si no sabes como hacerlo), luego debes volver a aplicar la [Actualización 1.4.382](../wiki/Actualización-1.4.382) y el TeknoMW3.

## Cuando inicio el juego, aparece un mensaje de error "La aplicación no ha podido iniciarse correctamente" y/o el Launcher está tildado mostrando este mensaje "Patching Con_Maxfps"
- Es probable que hayas olvidado de instalar la [Actualización 1.4.382](../wiki/Actualización-1.4.382), así que deberás de hacer la solución del problema anterior.

## Cuando entro a un servidor, soy expulsado instantáneamente por "Invalid connection." / "Try removing your hacks." / "Try using official TeknoMW3 files."
- Verifica los archivos de tu juego con Steam (lee [esto](../wiki/Cómo-verificar-mis-archivos-de-juego-con-Steam) si no sabes como hacerlo).
- Vuelve a aplicar la [Actualización 1.4.382](../wiki/Actualización-1.4.382) (preferiblemente, intenta buscar otro link mejor).
- Vuelve a instalar el [TeknoMW3](../wiki/Preguntas-Frecuentes#donde-puedo-descargar-la-última-versión-de-teknomw3) (asegúrate de estar usando los archivos oficiales y actualizados).
- Elimina tu `teknogods.ini` antes de iniciar el juego.

## Apenas abro el Launcher, este se crashea
- Suponiendo que tienes la última versión de TeknoMW3, ¿tienes algún `d3d9.dll` en la carpeta de tu juego? puede ser que estés intentando usar ReShade, SweetFX u otros y sean los causantes.

## Cuando quiero abrir el juego usando el Launcher, obtengo el error "Could not write to process memory. Error was: 487"
- No estamos 100% seguros que causa este problema, pero puedes intentar esto:
  - Renombrar `steam_api.dll` a `steam_api.dll.bak`.
  - Renombrar `TeknoMW3C.dll` a `steam_api.dll`.
  - Iniciar (a partir de ahora) el `iw5mp.exe` (para volver todo a como era antes, deberás seguir los mismos pasos pero a la inversa).
    - Todo cambio que quieras hacer (nombre, título, FPS, FOV, etc) deberás editar manualmente tu `teknogods.ini`. Puedes leer esto para más información: [¿Qué significan las opciones que tiene el teknogods.ini?](../wiki/Preguntas-Frecuentes#qué-significan-las-opciones-que-tiene-el-teknogodsini)

## Wrong teknogods.ini file!
- Abre tu `teknogods.ini` y guarda tu `ID=XXXXXXXX`.
- Elimina tu `teknogods.ini` y vuelve a iniciar el Launcher (y configurar todo) para que este regenere el archivo; luego cierralo.
- Abre tu `teknogods.ini` y pon la `ID=XXXXXXXX` que has guardado, luego guarda y cierra el archivo; y vuelve a intentar.
  - Si el problema sigue, intenta hacer todo de nuevo pero sin poner tu antigua `ID=XXXXXXXX` (todas tus estadísticas se reiniciarán).

##  El juego inicia, pero yo sólo consigo una pantalla negra
- Suponiendo que tienes bien tus archivos del [juego base](../wiki/Cómo-verificar-mis-archivos-de-juego-con-Steam), de la [Actualización 1.4.382](../wiki/Actualización-1.4.382) y de [TeknoMW3](../wiki/Preguntas-Frecuentes#donde-puedo-descargar-la-última-versión-de-teknomw3): Intenta actualizar los controladores de tu placa de vídeo.

## No encuentro partida / No veo la lista de servidores
- TeknoMW3 no tiene implementado el sistema de Matchmaking, así que buscar partida como haces en Steam / Consola no funcionará.
  - TeknoMW3 solamente usa servidores dedicados y la lista de servidores. Para activar esta, deberás leer esto: [¿Cómo se activa la lista de servidores?](../wiki/Cómo-se-activa-la-lista-de-servidores)

## No aparece ningún servidor en la lista de servidores!
- Puede ser que el Servidor Maestro de TeknoMW3 se haya caído, así que deberás esperar (se informará en [Discord](../blob/master/README.md#enlaces-de-teknomw3) cuando este vuelva y todo)
  - Asegúrate de estar en la pestaña **Internet** de la lista de servidores.
  - Asegúrate de reiniciar los **Filtros** en la lista de servidores.
  - Limpia tus DNS (el gran `ipconfig /flushdns` en Windows, busca como hacerlo si no sabes).
  - Tambien puede ser que TeknoMW3 está usando la IPv4 Interna equivocada, puedes leer esto para tratar de solucionarlo: [¿Qué significan las opciones que tiene el teknogods.ini?](../wiki/Preguntas-Frecuentes#qué-significan-las-opciones-que-tiene-el-teknogodsini)

## Me uno y mi amigo es expulsado del servidor
- Puede que tengan la misma ID.
  - Que uno de los dos vaya a su carpeta principal de TeknoMW3, busque un archivo llamado `teknogods.ini`, ábralo con el Bloc de notas y cambie la línea de `ID=` con una letra/número diferente (o dos) para arreglarlo; guarde el archivo y luego ciérrelo.

## Mi juego se crashea!
- Por favor, asegúrese de que su clantag y título no contengan espacios (ni caracteres especiales, solo alfanuméricos).
  - **NO DEBERÍA PASAR MÁS, ES UN ERROR VIEJO.**
- Si el problema se produce cuando intenta conectarse a un servidor, es posible que los datos de su jugador hayan sido dañados por un servidor malintencionado. Renombra la carpeta `players2` e inténtalo de nuevo; si el problema se ha solucionado, esto significa que los datos de tu antiguo jugador han sido dañados y desafortunadamente has perdido todos los desbloqueos/XP, etc.

## Intento crear una clase, y todas las armas salen en negro / gris
- Tu archivo `localized_ui_mp.ff` (que se encuentra en `zone\spanish` (o el idioma en que tengas el juego)) no es de la [Actualización 1.4.382](../wiki/Actualización-1.4.382), así que deberás conseguirlo en dicha versión (y en tu idioma) para solucionar el problema.
- Puedes encontrar este archivo para el juego en **Inglés**: [zone\english\localized_ui_mp.ff](../wiki/Actualización-1.4.382)
- Puedes encontrar este archivo para el juego en **Alemán**: [zone\german\localized_ui_mp.ff](../wiki/Actualización-1.4.382)
- Puedes encontrar este archivo para el juego en **Italiano**: [zone\italian\localized_ui_mp.ff](../wiki/Actualización-1.4.382)
- Para los otros idiomas, puedes intentar esto: [¿Cómo puedo jugar por TeknoMW3 en cualquier idioma?](../wiki/Actualización-1.4.382#cómo-puedo-jugar-por-teknomw3-en-cualquier-idioma)
  - Y sí, tendrás que buscar este archivo en Google (u otro motor de búsqueda).

## El Matchmaking no funciona
- TeknoMW3 no tiene implementado el sistema de Matchmaking, así que buscar partida como haces en Steam / Consola no funcionará.
  - TeknoMW3 solamente usa servidores dedicados y la lista de servidores. Para activar esta, deberás leer esto: [¿Cómo se activa la lista de servidores?](../wiki/Cómo-se-activa-la-lista-de-servidores)

## Soy expulsado del servidor por "Impure client detected. Invalid IWD files referenced! iw_xx.iwd"
- Esto se debe a una versión incorrecta del archivo mencionado en el mensaje de error; se encuentra en su carpeta `main`. Repara tus archivos de juego con [Steam](../wiki/Cómo-verificar-mis-archivos-de-juego-con-Steam) y reinstala [TeknoMW3](../wiki/Cliente). Asegúrate de que la [Actualización 1.4.382](../wiki/Actualización-1.4.382) que estás usando no contiene ese archivo.

## No puedo jugar al Modo Campaña (SP) / Operaciones Especiales (SO)
- TeknoMW3 no tiene soporte para ninguno de los dos...al menos, por ahora. :P 
  - Puedes usar [TeknoMW3 2.92](../wiki/TeknoMW3-2.92) mientras tanto.

## Obtengo un error diciendo "Sus datos están corruptos o no se descargaron correctamente"
- Esto se debe a que se han corrompido tus archivos que almacenan tus estadísticas y demás datos de tu perfil. Lamentablemente deberás borrarlos y empezar de cero.
  - Dentro de la carpeta `dw`, elimina todo (excepto los dos `.dat` que son para mantener tu Historial y Favoritos en la lista de servidores).
  - Dentro de la carpeta `players2`, elimina todos los `.stat` (en caso de tener) y todos los `.iw5`.
  - Ahora vuelve a iniciar el juego y debería de funcionar todo correctamente. Si quieres desbloquear todo, puedes leer esto: [¿Cómo puedo desbloquear todo?](../wiki/Preguntas-Frecuentes#c%C3%B3mo-puedo-desbloquear-todo)

## Mi ratón tiene retraso y a veces da saltos
Hay muchas cosas que pueden ayudar. Pruebe todas las correcciones antes de revertir algo, algunas personas cambian todo y aún así tienen el error, otras prueban sólo unas pocas correcciones y funciona.
1. Abra su `players2\config_mp.cfg` y asegúrese de que estos valores están configurados:
```c
seta r_autopriority "0"
seta cl_mouseAccel "0"
seta m_filter "0"
seta m_forward "0.25"
seta m_pitch "0.022"
seta m_side "0.25"
seta m_yaw "0.022"
```
2. Entra en tus opciones gráficas dentro del juego y use la pantalla completa (no la pantalla completa sin bordes) y desactiva Sincronización Vertical (VSync).
3. Desactivar la aceleración del ratón en la configuración de Windows - [Tutorial](https://www.tomshardware.com/news/how-to-disable-mouse-acceleration-windows,36886.html)
4. Vaya al software del ratón si tiene uno (use Google para averiguar si hay un software para el ratón) y cambie su **Polling Rate** a **125 Hz**.

## Obtengo "Disk Read Error" cuando hago clic en SERVER LIST
- Abra su carpeta `dw` en el directorio del juego y borre todos los archivos `.dat`.

## Error 1017: Invalid Connection (invalid prestige level)
- Abra su carpeta `dw` en el directorio del juego y borre todos los archivos `.stat`.


<h1 align="center"><br>Server-Side<br></h1>

## Mi servidor deja de funcionar
- Compruebe que tiene los archivos correctos del [juego base](../wiki/Cómo-verificar-mis-archivos-de-juego-con-Steam), de la [Actualización 1.4.382](../wiki/Actualización-1.4.382) y del [TeknoMW3](../wiki/Preguntas-Frecuentes#donde-puedo-descargar-la-última-versión-de-teknomw3).
  - Si todavía está fallando, entonces un Script puede ser la causa (así que tendrá que revisar uno por uno).

## Mi servidor no aparece en la lista de servidores
- Lo más probable es que su servidor esté detrás de un NAT. Esto significa que los paquetes enviados a su IP son entregados a su enrutador doméstico y luego descartados porque nada está escuchando en el puerto al que se dirige el paquete. Para solucionar este problema, deberá reenviar los puertos del enrutador (deberás buscar de como abrir los puertos, básicamente).
- Otra causa podría ser un Firewall mal configurado. Puede intentar deshabilitar el Firewall de Windows para ver si ésta es la razón. Por favor, recuerde que deshabilitarlo permanentemente es una mala idea. Debería agregar una excepción apropiada para `TeknoMW3_Server_Launcher.exe` e `iw5mp_server.exe`
- Por último, asegúrese de que está utilizando la versión más reciente de TeknoMW3. Tenga en cuenta que si no se puede ver ningún servidor en la lista de servidores, lo más probable es que sea un problema con el servidor maestro, no con su servidor dedicado o configuración de red.

## Mi servidor se crashea al momento de expulsar a un jugador
- Es un bug, deberás agregar el siguiente comando a tu **server.cfg**: `seta sv_clanWebsite ""`

## Cuando inicio mi servidor, dice "Discovering external IP address..." y luego se muestra la dirección 127.0.0.1
- Asegúrate de usar la última versión de TeknoMW3.
  - Si la opción anterior no ha funcionado, y no hay nada que bloquee TeknoMW3...lea esto: [¿Qué significan las opciones que tiene el teknogods.ini?](../wiki/Preguntas-Frecuentes#qué-significan-las-opciones-que-tiene-el-teknogodsini)

## Al intentar conectar a mi servidor, recibo este mensaje: Unable to connect to host
- Asegúrate de que tu servidor sea visible en la lista de servidores ([Mi servidor no aparece en la lista de servidores](../wiki/Soluci%C3%B3n-de-problemas/#mi-servidor-no-aparece-en-la-lista-de-servidores)), solucionando eso es la forma más conocida de solucionar este error.
- Si el problema sigue, cambie el `net_port` y `net_masterServerPort` (deberá abrir dichos puertos en su Router, permitir en el Firewall, etc).
- Si aún así, sigue el problema...intenta desactivar todos los scripts, quizás alguno esta causando el fallo.
  - Y si aún sigue todo, te recomiendo ir al [Discord](../blob/master/README.md#enlaces-de-teknomw3) y pedir soporte...y explicando que ya has intentado todos los pasos.

## Cuando alguien muere en mi servidor, el mismo se apaga y todos los jugadores son expulsados con este mensaje: Error getting persistent data. See console.
- Esto se debe a que tu `patch_mp.ff` (que se encuentra en `zone\spanish`; o el idioma en que tengas el juego) no es de la [Actualización 1.4.382](../wiki/Actualización-1.4.382); así que deberás conseguir dicho archivo (o buscar un link mejor).

## Algunos jugadores son expulsado cuando alguien más se une al juego con este mensaje: Server Disconnected
- Esto sucede cuando comparten el mismo **ID**.
  - Uno de ellos deberá ir a su carpeta principal de TeknoMW3, buscar un archivo llamado `teknogods.ini`, abrirlo con el Bloc de notas y cambiar la línea de `ID=` con una letra/número diferente (o dos) para arreglarlo.

## Cuando pongo los mapas mp_moab (Gulch) / mp_boardwalk (Boardwalk), me aparece este error: animation xx not defined in anim tree yy
```
// animation xx not defined in anim tree yy
- Sanctuary ......: mp_meteora
- Oasis ..........: mp_qadeem
- Getaway ........: mp_hillside_ss
- Vortex .........: mp_six_ss
- Boardwalk ......: mp_boardwalk
- Gulch ..........: mp_moab

// Server Shutdown
- Decommission ...: mp_shipbreaker
```
- El Servidor solo necesita el `iw5mp_server.exe` de la **[Actualización 1.4.382](../wiki/Actualización-1.4.382)**, el resto de archivos deben ser de la última versión del juego base.

## Cuando inicio mi servidor, me aparece: failed to create ban database 'bans.db'
- Es un error causado por la versión actual de TeknoMW3.
  - Debes crear una carpeta vacía con el nombre `TeknoBanManager` donde tienes tu servidor dedicado.

<h1 align="center"><br>Ambos Lados<br></h1>

## Aún sigo esperando por la nueva versión de TeknoMW3! -.-"
- Pues sigue esperando como todos.
  - Recuerda que este proyecto está siendo desarrollado por muy pocos, sumado a que usan su tiempo libre (que puede ser poco) y que hay que probar que todo funcione...y si algo falla, buscar que falla, corregirlo, blablabla...creo que no hace falta explicar. e,é

## Cuando inicio el juego, recibo un error diciendo que "MSVCRT.dll" o "MSVCP120.dll" falta en mi equipo
- Debes descargar e instalar el [Visual C++ 2013 Redistributable Packages (x86)](https://www.microsoft.com/es-ES/download/details.aspx?id=40784).

## No puedo encontrar la Actualización 1.4.382
- Lee esto: [Descargando la Actualización 1.4.382](../wiki/Actualización-1.4.382).