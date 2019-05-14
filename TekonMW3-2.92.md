<blockquote>
<p>⚠️<b>AVISO</b><br>
<b>-</b> TeknoMW3 ya no proporciona soporte a esta versión.<br>
<b>-</b> Si quieres usar esta versión y la <b>v2.8.0.4</b> al mismo tiempo, deberás leer más abajo que hacer.</p>
</blockquote>

# TeknoMW3 (2.9.2.0)
- Si solamente quieres jugar al **Modo Individual (SP)**, **Operaciones Especiales (SO)** y/o en **Cooperativo** (solamente SO), puedes usar **TeknoMW3 2.92**.
- Si quieres jugar al **Modo Multijugador (MP)**, no podrás usar esta versión de TeknoMW3. Si quieres tener esta versión y la más reciente (2.8.0.4) en simultáneo, deberás leer esto: **[Hacer que TeknoMW3 2.9.2.0 y TeknoMW3 2.8.0.4 puedan coexistir](../wiki/TekonMW3-2.92#hacer-que-teknomw3-2920-y-teknomw3-2804-puedan-coexistir)**

## Requisitos
Tanto el Cliente (el quien se quiere unir) como el Host (el quien creará la sala y todo el tema) necesitan cumplir los mismos requisitos para poder tener TeknoMW3 y que este funcione sin problemas.

- Conexión en LAN (si no están bajo la misma red (físicamente), pueden usar programas como [Radmin VPN](https://www.radmin-vpn.com/es/), [Hamachi](https://www.vpn.net/), [Evolve](https://www.evolvehq.com/), etc).
  - No es obligatorio mientras el Host use su IPv4 Interna (192.168.1.10 - Ejemplo) y el Cliente la IPv4 Externa del Host (104.24.109.229 - Ejemplo)...y que el Host tenga el puerto abierto en TCP y UDP. :P
- Una copia del [Call of Duty: Modern Warfare 3](https://store.steampowered.com/app/115300/) (no es obligatorio los DLCs). Recuerda que puedes usar el [Call of Duty: Modern Warfare 3 - Dedicated Server](https://forum.teknomw3.pw/showthread.php?tid=96) en caso de no tener el juego comprado (pero necesitarás el **iw5sp.exe** para iniciarlo).
- El archivo **iw5sp.exe** de la **versión 1.9.446**.
- Permitir **TeknoMW3.exe** e **iw5sp.exe** en el Firewall de Windows (y en cualquier otro Firewall que tengas en uso).
- Leer todo para no cometer errores.


## Proceso de Instalación
Suponiendo que ya tienes el juego base, sus DLCs (opcional) y el iw5sp.exe de la v1.9.446...puedes continuar leyendo. :P 

1. Ve a donde tienes el juego base (\steamapps\common\Call of Duty Modern Warfare 3) y copia toda la carpeta. Para luego pegarla en otro lado ("C:\Juegos\CoD MW 3", por ejemplo).
2. Copia el iw5sp.exe de la v1.9.446 y pégalo donde has puesto tu CoD: MW 3 ("C:\Juegos\CoD MW 3", por ejemplo).
3. Descarga [TeknoMW3](https://github.com/SoyRA/TeknoMW3/blob/master/TeknoMW3/2.92/TeknoMW3%20(v2.92).zip) y pega todo su contenido donde has puesto tu CoD: MW 3 ("C:\Juegos\CoD MW 3", por ejemplo).
4. Ejecuta TeknoMW3.exe y sigue con el [Proceso de Configuración](../wiki/TekonMW3-2.92#proceso-de-configuraci%C3%B3n)


## Proceso de Configuración
### Como Host
- **IP Address and Port (MP only)**: En el primer campo, debes poner tu IPv4 Interna (192.168.1.100, por ejemplo). En el segundo campo, debes poner un Puerto que no este en uso (27016, por ejemplo).
- **Settings**: Aquí debes poner el nombre que quieres tener dentro del juego (caracteres alfanuméricos solamente, por favor) y el Campo de Visión (FOV).
- **Coop**: Aquí deberás hacer click en "Start as host" para que tu juego se abra. Una vez dentro, deberás darle a "TeknoGods Coop" y listo (ahora el cliente puede conectarse). Configura todo a tu gusto y dale a **START OP** cuando tu y el cliente estén listos.


### Como Cliente
- **IP Address and Port (MP only)**: En el primer campo, debes poner la IPv4 del Host (192.168.1.100, por ejemplo). En el segundo campo, debes poner el Puerto del Host (27016, por ejemplo).
- **Settings**: Aquí debes poner el nombre que quieres tener dentro del juego (caracteres alfanuméricos solamente, por favor) y el Campo de Visión (FOV).
- **Coop**: Aquí deberás hacer click en "Start as client" para que tu juego se abra. Una vez el Host te diga que tiene todo listo, deberás darle a "TeknoGods Coop" y te conectará con el Host (si todo va bien, claro).


## Hacer que TeknoMW3 2.9.2.0 y TeknoMW3 2.8.0.4 puedan coexistir
<blockquote>
<p>⚠️<b>AVISO</b><br>
<b>-</b> Puede ser que debas guardar tu <b>teknogods.ini</b>, <b>players2\settings_c.zip.iw5</b> y <b>players2\settings_s.zip.iw5</b>, porque ambas versiones usan el mismo archivo.</p>
</blockquote>

### Forma Manual
- Crea una carpeta llamada **TeknoMW3-Backup** donde tienes el juego (y TeknoMW3 2.8.0.4) instalado.
- Dentro de dicha carpeta, crea una carpeta llamada **2.8.0.4** y otra llamada **2.92**
- Dentro de la carpeta **2.8.0.4**, debes poner el **TeknoMW3.dll** del **TeknoMW3 2.8.0.4**.
- Dentro de la carpeta **2.92**, debes poner el **TeknoMW3.dll** del **TeknoMW3 2.92**.
- Cada vez que quieras iniciar uno u otro, deberás de copiar su respectivo **TeknoMW3.dll** y pegarlo en la carpeta del juego.

### Forma Automática
- Tienes que hacer lo mismo de arriba (**Forma Manual**), pero el último paso lo reemplazaremos con un **Batch** :P 
- Abre el **Bloc de Notas** u otro editor de texto.
- Copia y edita (la parte de **:: Rutas** solamente, se supone) este código:
```batch
@ECHO OFF
TITLE TeknoMW3 Launcher
COLOR 07


:: Rutas
:: Edita "C:\Juegos\CoD MW 3" por la ruta donde tienes el CoD: MW 3
SET IW5M=%IW5M%C:\Juegos\CoD MW 3


:: Menú para decidir que hacer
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
IF %VER%==1 goto SPSO
IF %VER%==2 goto MP


:: Opción 1
:SPSO
CLS
ECHO.
ECHO /////////////////////////////////////////////////////
ECHO ////                    AVISO                    ////
ECHO /////////////////////////////////////////////////////
ECHO.
ECHO Iniciando el Modo Individual / Operaciones Especiales
ECHO Puedes cerrar esta ventana tras iniciarse el Launcher
ECHO.
ECHO.
CD /D "%IW5M%"
COPY /V /Y "%IW5M%\TeknoMW3-Backup\2.92\TeknoMW3.dll" "%IW5M%\TeknoMW3.dll"
TeknoMW3.exe
COPY /V /Y "%IW5M%\TeknoMW3-Backup\2.8.0.4\TeknoMW3.dll" "%IW5M%\TeknoMW3.dll"
EXIT


:: Opción 2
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
CD /D "%IW5M%"
COPY /V /Y "%IW5M%\TeknoMW3-Backup\2.8.0.4\TeknoMW3.dll" "%IW5M%\TeknoMW3.dll"
TeknoMW3_Client_Launcher.exe
EXIT
```
- Guárdalo donde tienes donde tienes el juego (y TeknoMW3 2.8.0.4) instalado con el nombre **TeknoMW3-Client.bat** (por ejemplo).
- Inicia el **TeknoMW3-Client.bat**, escribe el número del TeknoMW3 que quieras iniciar (**1** para **2.92** y **2** para **2.8.0.4**) y pulsa **Entrar**.
<blockquote>
<p>⚠️<b>AVISO</b><br>
<b>-</b> El <b>Batch</b> para el <b>Modo Individual / Operaciones Especiales</b> hace que, cuando <b>TeknoMW3.exe</b> es cerrado (al 100%, no debe ni aparecer en la lista de procesos), copiará el <b>TeknoMW3.dll</b> de la 2.8.0.4</b>.<br>
<b>*</b> Lo hago así por si solamente quieres usar este .bat únicamente para jugar SP / SO, mientras que para el MP seguirás ejecutando tu TeknoMW3_Client_Launcher.exe :P</p>
</blockquote>