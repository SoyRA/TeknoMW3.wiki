## Requisitos
Tanto el Cliente como el Servidor necesitan cumplir los mismos requisitos para poder tener TeknoMW3 y que este funcione sin problemas.


- Conexión a Internet
- Una copia del [Call of Duty: Modern Warfare 3](https://store.steampowered.com/app/115300/) (no es obligatorio los DLCs para tener TeknoMW3, pero si los tienes: mejor). Recuerda que puedes usar el [Call of Duty: Modern Warfare 3 - Dedicated Server](https://steamdb.info/app/42750/) en caso de no tener el juego comprado (tanto para el Cliente como para el Servidor).
- Los archivos de la **[versión 1.4.382](https://github.com/SoyRA/TeknoMW3/wiki/Update-1.4.382)** del juego base (si consigues estos archivos en Español, deberás tener tu juego base en Español. Si los consigues en Inglés, en Inglés...y así).
- Abrir los puertos necesarios en tu Cable-Módem / Router (deberás buscar como hacerlo, algo como "Linksys E900 abrir puertos"...donde Linksys E900 sería el nombre de tu Router).
- Permitir **TeknoMW3_Server_Launcher.exe** e **iw5mp_server.exe** en el Firewall de Windows (y en cualquier otro Firewall que tengas en uso)
- Leer todo para no cometer errores.

### Aviso
* Recuerda que TeknoMW3 no apoya la piratería. Si has conseguido el juego o sus DLCs por otro medio, no podrás recibir soporte.
* El Servidor solo necesita el **iw5mp_server.exe** de la **[versión 1.4.382](https://github.com/SoyRA/TeknoMW3/wiki/Update-1.4.382)**, el resto de archivos no es necesario (muy importante para [algunos mapas DLC](https://github.com/SoyRA/TeknoMW3/wiki/Soluci%C3%B3n-de-problemas#cuando-pongo-los-mapas-mp_moab-gulch--mp_boardwalk-boardwalk-me-aparece-este-error-animation-xx-not-defined-in-anim-tree-yy))
* Puede ser que debas eliminar (o cambiar el nombre) a tu carpeta **admin** y utilizar todo en la carpeta **players2** (o viceversa).
* Deberás abrir el puerto que uses con el comando **net_port** (por defecto: 27016) para permitir que los jugadores puedan conectar a tu servidor.
* Deberás abrir el puerto que uses con el comando **net_masterServerPort** (por defecto: 27017) para permitir que tu servidor aparezca en la lista de servidores.
* TeknoMW3 no es compatible oficialmente con **Linux**, pero puedes Hex-Editar el **iw5mp_server.exe** para que use el **TeknoMW3S.dll** en vez del **steam_api.dll** (casi siempre lo guardan con el nombre **iw5mp_server_wine.exe**, y esto es para **NO** tener que usar el **TeknoMW3_Server_Launcher.exe**). Luego de eso te tocará usar algo como **[Wine](https://www.winehq.org/)** y **[Mono](https://wiki.winehq.org/Mono)** (puedes leer la guía [Instalar TeknoMW3 en el Servidor (Linux - Ubuntu)](../wiki/Servidor-Linux) para más detalle).

## Proceso de Instalación
Suponiendo que ya tienes el juego base, sus DLCs (opcional) y los archivos de la v1.4.382...puedes continuar leyendo. :P 


1. Ve a donde tienes el juego base (\steamapps\common\Call of Duty Modern Warfare 3) y copia toda la carpeta. Para luego pegarla en otro lado ("C:\Juegos\CoD MW 3", por ejemplo).
2. Copia los archivos de la v1.4.382 y pégalos donde has puesto tu CoD: MW 3 ("C:\Juegos\CoD MW 3", por ejemplo).
3. Descarga [TeknoMW3](https://mega.nz/#!8t1HCDaZ!uioNTTFnTZKhAhj8OW7QBZnc3BU9vxfpGiZhfzQXKOs) (v2.8.0.4 por ahora) y pega todo su contenido donde has puesto tu CoD: MW 3 ("C:\Juegos\CoD MW 3", por ejemplo).
4. Ponte a leer la parte de [Configuración del Servidor Dedicado](https://github.com/SoyRA/TeknoMW3/wiki/Servidor#configuraci%C3%B3n-del-servidor-dedicado)

## Configuración del Servidor Dedicado
* Editar el **server.cfg** que se encuentra en la carpeta **admin** a gusto (puedes usar mi [Servidor.cfg](https://github.com/SoyRA/TeknoMW3/blob/master/Servidor/admin/Servidor.cfg) que esta todo en Español y agrega un par de comandos que TeknoMW3 soporta)
* Editar el **default.dspl** que se encuentra en la carpeta **admin** a gusto (puedes usar mi [default.dspl](https://github.com/SoyRA/TeknoMW3/blob/master/Servidor/admin/default.dspl) que esta todo en Español)
* Editar el **archivo.dsr** que se encuentra en la carpeta **admin** a gusto (puedes usar el propio juego para configurar esto de forma más fácil, dado que aquí se toca las clases predeterminadas, opciones del modo de juego, etc. - Lee [Configurar un DSR desde el juego](https://github.com/SoyRA/TeknoMW3/wiki/Servidor#configuraci%C3%B3n-del-servidor-dedicado)
* Agregar uno o más **Infintity Script**, que van en la carpeta **scripts** y se pueden cargar de dos formas. Agregando **loadscript "XXX.dll"** a tu **server.cfg** (si usas mi [Servidor.cfg](https://github.com/SoyRA/TeknoMW3/blob/master/Servidor/admin/Servidor.cfg), ya tiene una parte donde esta el comando); o cambiando el nombre de tu **XXX.dll** a **XXX.auto.dll** (puedes usar [NoLimits.dll](https://github.com/SoyRA/TeknoMW3/blob/master/Servidor/scripts/NoLimits.dll) como ejemplo, un script que desbloquea todos los Dvars / Cvars y puedes usar el valor que quieras (aún fuera del limite)...pero no es asegurado que funcione al 100%)
* Crea un **archivo.bat** (puedes ponerle el nombre que quieras) y déjalo donde tienes el **TeknoMW3_Server_Launcher.exe** (puedes usar mi [TeknoMW3-Servidor.bat](https://github.com/SoyRA/TeknoMW3/blob/master/Servidor/TeknoMW3-Servidor.bat))
* Ejecuta el **archivo.bat** que has creado (y editado a tu gusto) para ejecutar el Servidor Dedicado

## Configurar un DSR desde el juego
- Puedes mirar el siguiente GIF: [https://gfycat.com/ObviousRareDrake](https://gfycat.com/ObviousRareDrake)

## Opciones de Lanzamiento
Hay varios parámetros que puede utilizar con el servidor. Los parámetros son los que se indican a continuación:

|         Parámetro         |                           Descripción                           | Predeterminado |
|---------------------------|-----------------------------------------------------------------|:--------------:|
| +set sv_config            | Nombre de la configuración que se utilizará                     |   server.cfg   |
| +set net_queryPort        | Puerto de consulta del servidor                                 |      27015     |
| +set net_authPort         | Puerto de autenticación del servidor (usado también por B3)     |      8766      |
| +set net_masterServerPort | Puerto del Servidor Maestro                                     |      27017     |
| +set net_port             | Puerto de juego de servidor                                     |      27016     |
| +set dedicated            | Determinar la visibilidad del servidor (1 = LAN - 2 = Internet) |        1       |
| -enable_b3                | Activa B3                                                       |   Desactivado  |
| -secure_b3                | Añade seguridad al B3                                           |   Desactivado  |
| -enable_rcon              | Activa el Server Rcon (requerido para el B3)                    |   Desactivado  |
| -no_integrity             | Saltea la verificación SHA-256 de los Mapas                     |   Desactivado  |
| -enable_slow_motion       | Activa la cámara lenta en la cámara de muerte final             |   Desactivado  |

# Comandos básicos
```C
// Iniciar la rotación, y, por lo tanto, el servidor.
start_map_rotate


// Muestra la lista de jugadores y otros datos del servidor
status


// Expulsar a un jugador por su Número de Cliente
// Ejemplo sin motivo: dropclient 1
// Ejemplo con motivo: dropclient 1 "Motivo"
dropclient
kickclient


// Expulsar a un jugador por su Nombre
// Ejemplo sin motivo: drop "Nombre"
// Ejemplo con motivo: drop "Nombre" "Motivo"
drop
kick


// Expulsar permanentemente a un jugador por su Número de Cliente
// Ejemplo sin motivo: banclient 1
// Ejemplo con motivo: banclient 1 "Motivo"
banclient


// Expulsar permanentemente a un jugador por su Nombre
// Ejemplo sin motivo: ban "Nombre"
// Ejemplo con motivo: ban "Nombre" "Motivo"
ban


// Apaga el servidor
killserver


// Cambiar a un mapa especifico
// Ejemplo a Dome: map mp_dome
map


// Reinicia el Mapa Actual
map_restart


// Reiniciar el Mapa Actual, pero sin recargarlo
fast_restart


// Cierra el servidor
quit


// Muestra información detallada sobre un jugador
// Ejemplo: dumpuser "Nombre"
dumpuser


// Carga un InfinityScript que se encuentre en la carpeta "scripts". Tomará efecto al cambiar de mapa!
// Ejemplo: loadScript "MiPlugin.dll"
loadScript


// Descarga un InfinityScript que haya sido cargado previamente. Tomará efecto al cambiar de mapa!
// Ejemplo: loadScript "MiPlugin.dll"
unloadScript
```

## Colores
Puedes poner tu nombre, clantag, nombre del servidor, etc en uno de los 12 colores posibles que hay.

* ^1 - Rojo
* ^2 - Verde
* ^3 - Amarillo
* ^4 - Azul
* ^5 - Cyan
* ^6 - Rosa
* ^7 - Blanco (por defecto)
* ^8 - Color predeterminado del mapa
* ^9 - Color dependiente del mapa
* ^0 - Negro
* ^; - Azul Yale
* ^: - Naranja