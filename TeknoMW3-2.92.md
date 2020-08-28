<blockquote>
<p>⚠️<b>Aviso</b><br>
<b>-</b> TeknoMW3 ya no proporciona soporte a esta versión.<br>
&nbsp;&nbsp;<b>*</b> Pero es la última versión donde tiene soporte para el SP / SO.<br>
<b>-</b> Podrás jugar, pero no estamos obligados a ayudarte, no habrá corrección de errores, etc.</p>
</blockquote>

# TeknoMW3 2.92 (2.9.2.0)
- Si solamente quieres jugar al **Modo Individual (SP)**, **Operaciones Especiales (SO)** y/o en **Cooperativo** (solamente SO), puedes usar **TeknoMW3 2.92**.
- Si quieres jugar al **Modo Multijugador (MP)**, deberás usar [TeknoMW3 2.8.0.4](../wiki/Cliente).
  - No puedes tener las dos al mismo tiempo, pero puedes probar esto: [Hacer que TeknoMW3 2.92 y TeknoMW3 2.8.0.4 puedan coexistir](../wiki/TeknoMW3-2.92#hacer-que-teknomw3-292-y-teknomw3-2804-puedan-coexistir).

## Requisitos
- **Lee antes de hacer, así no cometerás errores.**
- Conexión a Internet (no se requiere para una LAN física).
- Una copia del [Call of Duty: Modern Warfare 3](../wiki/Juego-Base---DLC).
  - Los DLCs no son obligatorios, a menos que quieras jugar algo de un DLC.
- El `iw5sp.exe` de la **Actualización 1.9.446**.
- Permitir `TeknoMW3.exe` e `iw5sp.exe` en el **Firewall de Windows** (y en cualquier otro Firewall que estés usando).

### Aviso
- **TeknoMW3** no apoya la **piratería**, esto significa:
  - No podemos darte los archivos del juego (como la Actualización 1.9.446).
  - No te ayudaremos si has usado una copia pirata (el juego está [gratis en Steam](../wiki/Juego-Base---DLC) ¿Por qué necesitas usar _[Lowlife repackers profiting of other peoples work].ru?_).

## Proceso de Instalación
1. Descarga e instala el **[Juego Base](../wiki/Juego-Base---DLC)**.
    - Quizás tengas que instalar manualmente el **[Visual C++ 2008 Redistributable](https://www.microsoft.com/es-ES/download/details.aspx?id=29)** (`vcredist_x86.exe`) y **[DirectX](https://www.microsoft.com/es-ES/download/details.aspx?id=35)** (`DXSETUP.exe`) de la carpeta `Redist`.
2. Ve a donde tienes el juego base (`\steamapps\common\Call of Duty Modern Warfare 3`) y copia toda la carpeta. Luego pégala en otro lugar.
    - Una ruta simple, como: `C:\Juegos\CoD MW 3` Aquí es donde instalarás todo (paso 3 en adelante).
3. Copia el `iw5sp.exe` de **Actualización 1.9.446**, y pégalo en la carpeta del juego.
    - Te recomiendo que hagas una copia de seguridad del archivo original que vas a editar/reemplazar.
4. Descarga el **[TeknoMW3 - 2.92](../blob/master/TeknoMW3/2.92/TeknoMW3-292.zip)** y pégalo en la carpeta del juego.
5. Inicia **TeknoMW3.exe** y continua con el [Proceso de Configuración](../wiki/TeknoMW3-2.92#proceso-de-configuraci%C3%B3n).

## Proceso de Configuración
### Como Host
- **IP Address and Port (MP only)**: En el primer campo, debes poner tu _IPv4 Interna_ (`192.168.1.100` por ejemplo). En el segundo campo, debes poner un _Puerto_ que no este en uso (`27016` por ejemplo).
- **Settings**: Aquí debes poner el nombre que quieres tener dentro del juego (caracteres alfanuméricos solamente, por favor) y el Campo de Visión (FOV).
- **Coop**: Aquí deberás hacer click en _Start as host_ para que tu juego se abra. Una vez dentro, deberás darle a _TeknoGods Coop_ y listo (ahora el cliente puede conectarse). Configura todo a tu gusto y dale a _START OP_ cuando tu y el cliente estén listos.

### Como Cliente
- **IP Address and Port (MP only)**: En el primer campo, debes poner la _IPv4 Interna_ (`192.168.1.100` por ejemplo) del Host en el caso de LAN o la _IPv4 Externa_ (`216.58.202.35` por ejemplo) del Host en el caso de Internet (no LAN). En el segundo campo, debes poner el _Puerto_ del Host (`27016` por ejemplo).
- **Settings**: Aquí debes poner el nombre que quieres tener dentro del juego (caracteres alfanuméricos solamente, por favor) y el Campo de Visión (FOV).
- **Coop**: Aquí deberás hacer click en _Start as client_ para que tu juego se abra. Una vez el Host te diga que tiene todo listo, deberás darle a _TeknoGods Coop_ y te conectará con el Host (si todo va bien, claro).

## Hacer que TeknoMW3 2.92 y TeknoMW3 2.8.0.4 puedan coexistir
<blockquote>
<p>⚠️<b>Aviso</b><br>
<b>-</b> La mejor opción es que aprendas a tener <a href="../wiki/Steam-y-TeknoMW3-usando-Enlace-Simb%C3%B3lico">Steam y TeknoMW3 usando Enlace Simbólico</a>.<br>
<b>-</b> Puede ser que debas guardar tu <b>teknogods.ini</b>, <b>players2\settings_c.zip.iw5</b> y <b>players2\settings_s.zip.iw5</b>.<br>
&nbsp;&nbsp;<b>*</b> Porque ambas versiones usan el mismo archivo.<br>
<b>-</b> Si tienes dos copias separadas (una para 2.92 y otra para 2.8.0.4), no debes hacer nada.<br>
&nbsp;&nbsp;<b>*</b> Es la mejor opción, a menos que no tengas demasiado espacio en el disco.</p>
</blockquote>

#### 🛠️ Forma Manual
1. Crea una carpeta llamada `TeknoMW3-Backup` donde tienes el juego (y TeknoMW3 2.8.0.4) instalado.
2. Dentro de dicha carpeta, crea una carpeta llamada `MP` y otra llamada `SPSO`.
3. Dentro de la carpeta `MP`, debes poner el `TeknoMW3.dll` del **TeknoMW3 2.8.0.4**.
4. Dentro de la carpeta `SPSO`, debes poner el `TeknoMW3.dll` del **TeknoMW3 2.92**.
5. Cada vez que quieras iniciar uno u otro, deberás de copiar su respectivo `TeknoMW3.dll` y pegarlo en la carpeta del juego.

#### 🤖 Forma Semi-Automática
- Tienes que hacer lo mismo de arriba ([Forma Manual](../wiki/TeknoMW3-2.92#%EF%B8%8F-forma-manual)), pero el último paso lo reemplazaremos con un **Batch** :P 
- Abre el **Bloc de Notas** u otro editor de texto.
- Copia y edita (la parte de `:: Rutas` solamente, se supone) este código:
```batch
:: ---------------- Ignora esto ----------------
@ECHO OFF
TITLE TeknoMW3 Launcher
:: ---------------------------------------------
@SETLOCAL ENABLEEXTENSIONS
@CD /D "%~dp0"
:: ---------------------------------------------


:: Rutas
:: Edita "C:\Juegos\CoD MW 3" por la ruta donde tienes el CoD: MW 3
SET IW5=C:\Juegos\CoD MW 3


:: ---------------------------------------------
:: Ignora esto también...
:: A menos que sepas lo que estás haciendo.
:: ---------------------------------------------
:Menu
CLS
ECHO.
ECHO /////////////////////////////////////////////////////////
ECHO ////                    TeknoMW3                     ////
ECHO /////////////////////////////////////////////////////////
ECHO.
ECHO [ 1 ] Iniciar el Modo Individual / Operaciones Especiales
ECHO [ 2 ] Iniciar el Modo Multijugador
ECHO.
ECHO.
SET /P VER="Que desea hacer? "
IF NOT %VER%=="" SET VER=%VER:~0,1%
IF %VER%==1 GOTO SPSO
IF %VER%==2 GOTO MP
GOTO Menu
:: ----------------- Opción 1 ------------------
:SPSO
CLS
ECHO.
ECHO /////////////////////////////////////////////////////
ECHO ////                    AVISO                    ////
ECHO /////////////////////////////////////////////////////
ECHO.
ECHO Iniciando el Modo Individual / Operaciones Especiales
ECHO No debes cerrar esta ventana
ECHO.
ECHO.
CD /D "%IW5%"
COPY /V /Y "%IW5%\TeknoMW3-Backup\SPSO\TeknoMW3.dll" "%IW5%\TeknoMW3.dll"
TeknoMW3.exe
COPY /V /Y "%IW5%\TeknoMW3-Backup\MP\TeknoMW3.dll" "%IW5%\TeknoMW3.dll"
EXIT
:: ----------------- Opción 2 ------------------
:MP
CLS
ECHO.
ECHO /////////////////////////////////////////////////////
ECHO ////                    AVISO                    ////
ECHO /////////////////////////////////////////////////////
ECHO.
ECHO Iniciando el Modo Multijugador
ECHO Puedes cerrar esta ventana tras iniciarse el Launcher
ECHO.
ECHO.
CD /D "%IW5%"
COPY /V /Y "%IW5%\TeknoMW3-Backup\MP\TeknoMW3.dll" "%IW5%\TeknoMW3.dll"
TeknoMW3_Client_Launcher.exe
EXIT
```
- Guárdalo donde tienes donde tienes el juego (y TeknoMW3 2.8.0.4) instalado con el nombre `TeknoMW3-Client.bat` (por ejemplo).
- Inicia el `TeknoMW3-Client.bat`, escribe el número del TeknoMW3 que quieras iniciar (`1` para **2.92** y `2` para **2.8.0.4**) y pulsa <kbd>Entrar</kbd>.

<blockquote>
<p>⚠️<b>AVISO</b><br>
<b>-</b> El <b>Batch</b> para el <b>SP / SO</b> hace que, cuando <b>TeknoMW3.exe</b> es cerrado (al 100%, no debe ni aparecer en la lista de procesos), copiará el <b>TeknoMW3.dll</b> de la 2.8.0.4</b>.<br>
&nbsp;&nbsp;<b>*</b> Lo hago así por si solamente quieres usar este .bat únicamente para jugar SP / SO, mientras que para el MP seguirás ejecutando tu TeknoMW3_Client_Launcher.exe.</p>
</blockquote>