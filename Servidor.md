## Requisitos
- Tanto el Cliente como el Servidor necesitan cumplir los mismos requisitos para poder tener TeknoMW3 y que este funcione sin problemas.
- Conexión a Internet (no es necesario para jugar en LAN fisicamente).
- Una copia del [Call of Duty: Modern Warfare 3](https://store.steampowered.com/app/115300/).
  - No es obligatorio los DLCs para tener TeknoMW3 (pero si los tienes, mejor).
  - Recuerda que puedes usar el [Call of Duty: Modern Warfare 3 - Dedicated Server](https://forum.teknomw3.pw/showthread.php?tid=96) en caso de no tener el juego comprado (tanto para el Cliente como para el Servidor).
- Los archivos de la **[versión 1.4.382](../wiki/Update-1.4.382)** del juego base (si consigues estos archivos en Español, deberás tener tu juego base en Español. Si los consigues en Inglés, en Inglés...y así).
- Abrir los puertos necesarios en tu Cable-Módem / Router (deberás buscar como hacerlo, algo como "Linksys E900 abrir puertos"...donde Linksys E900 sería el nombre de tu Router).
- Permitir **TeknoMW3_Server_Launcher.exe** e **iw5mp_server.exe** en el Firewall de Windows (y en cualquier otro Firewall que tengas en uso)
- Leer todo para no cometer errores.

### Aviso
- Recuerda que TeknoMW3 no apoya la piratería. Si has conseguido el juego o sus DLCs por otro medio, no podrás recibir soporte.
- ❗ El Servidor solo necesita el **iw5mp_server.exe** de la **[versión 1.4.382](../wiki/Update-1.4.382)**, el resto de archivos no es necesario.
- Puede ser que debas eliminar (o cambiar el nombre) tu carpeta **players2** y utilizar todo en la carpeta **admin** (o viceversa).
- Deberás abrir el puerto que uses con el comando `net_port` (por defecto: 27016) para permitir que los jugadores puedan conectar a tu servidor.
- Deberás abrir el puerto que uses con el comando `net_masterServerPort` (por defecto: 27017) para permitir que tu servidor aparezca en la lista de servidores.
- TeknoMW3 no es compatible oficialmente con **Linux**, pero puedes Hex-Editar el **iw5mp_server.exe** para que use el **TeknoMW3S.dll** en vez del **steam_api.dll** (casi siempre lo guardan con el nombre **iw5mp_server_wine.exe**, y esto es para **NO** tener que usar el **TeknoMW3_Server_Launcher.exe**). Luego de eso te tocará usar algo como **[Wine](https://www.winehq.org/)** y **[Mono](https://wiki.winehq.org/Mono)** (puedes leer la guía [Instalar TeknoMW3 en el Servidor (Linux - Ubuntu)](../wiki/Servidor-Linux) para más detalle).

## Proceso de Instalación
Suponiendo que ya tienes el juego base, sus DLCs (opcional) y los archivos de la v1.4.382...puedes continuar leyendo. :P 

1. Ve a donde tienes el juego base (`\steamapps\common\Call of Duty Modern Warfare 3`) y copia toda la carpeta. Para luego pegarla en otro lado (`C:\Juegos\CoD MW 3`, por ejemplo).
2. Copia los archivos de la v1.4.382 y pégalos donde has puesto tu CoD: MW 3 (`C:\Juegos\CoD MW 3`, por ejemplo).
3. Descarga [TeknoMW3 (v2.8.0.5b)](https://mega.nz/#!Up1DTKqa!O_0IB8F6-hJSFjG8aClw_5rduwkvm4d33ydtXNkCmdg) y pega todo su contenido donde has puesto tu CoD: MW 3 (`C:\Juegos\CoD MW 3`, por ejemplo).
4. Elimina tu carpeta **admin** y **players2**, luego descarga y extrae el [TeknoMW3-Servidor-Dedicado-CFG.7z](#) en la carpeta del juego.
5. Configura todo como quieras, inicia el **Start-Dedicated-Server.bat** y listo!
    - Si quieres personalizar un modo de juego (archivo.dsr) dentro del juego, puedes mirar este [GIF](https://gfycat.com/ObviousRareDrake).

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
```c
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

- ^1 - Rojo
- ^2 - Verde
- ^3 - Amarillo
- ^4 - Azul
- ^5 - Cyan
- ^6 - Rosa
- ^7 - Blanco (por defecto)
- ^8 - Color predeterminado del mapa
- ^9 - Color dependiente del mapa
- ^0 - Negro
- ^; - Azul Yale
- ^: - Naranja