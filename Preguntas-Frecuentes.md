## ¿Cuando saldrá la nueva versión de TeknoMW3?
- Nunca, TeknoMW3 ha sido cancelado (hey...por ahora). :P

## ¿Donde puedo descargar la última versión de TeknoMW3?
- Puedes usar el [New TeknoMW3 Client Launcher](https://github.com/SoyRA/TeknoMW3/blob/master/TeknoMW3/TeknoMW3_Client_Launcher.exe) para tener siempre la última versión.

## ¿Donde puedo descargar el Parche 1.4.382?
- Recuerda que TeknoMW3 no apoya la piratería, esto significa que no te podremos dar los archivos del juego base, DLCs, Parche 1.4.382, etc.
- Puedes leer esto: [Descargando el Parche 1.4.382](https://forum.teknomw3.pw/showthread.php?tid=66)
  - Y si necesitas verificar que estas descargando lo correcto, puedes mirar esto: [Update 1.4.382](../wiki/Update-1.4.382)

## ¿Por qué no puedes alojar ni compartir los archivos del Parche 1.4.382, el juego base, etc?
- Porque podría constituir una violación de los derechos de autor y permitir que Activision nos persiga por actos delictivos (y lo más probable es que nos clausure).
- Esto es exactamente lo que ocurrió con el proyecto FourDeltaOne (4D1), que ponía abiertamente los archivos del juego a disposición de todo el mundo.

## ¿Cómo puedo reparar/verificar mis archivos de juego con Steam?
- Lee este tema: [[Tutorial] How to verify my game files with Steam?](https://forum.teknomw3.pw/showthread.php?tid=46)

## ¿TeknoMW3 tendrá soporte para las Operaciones Especiales, Modo Caos, etc?
- No, TeknoMW3 ha sido cancelado (hey...por ahora). :P 
- Puedes usar [TeknoMW3 2.92](../wiki/TekonMW3-2.92) mientras tanto.

## ¿Cómo puedo crear mi servidor dedicado?
- Lee esto: [Guía para instalar TeknoMW3 en el Servidor](../wiki/Servidor)
  - Y para Linux (Ubuntu) lee este tema: [Instalar TeknoMW3 en el Servidor (Linux - Ubuntu)](https://forum.teknomw3.pw/showthread.php?tid=98)

## ¿Por qué mi servidor dedicado no aparece en TeknoMW3?
- Tienes los puertos cerrados
- Tienes algún Firewall bloqueando la conexión
- Tienes algo mal configurado
- Tienes mal los archivos del juego base/TeknoMW3
- Sinceramente, pueden ser varios factores. :P
  - Por ejemplo, en mi caso no tengo NAT Loopback. El mundo puede ver y conectar a mi servidor, pero yo no (ni yo ni mi red, solo podré verlo/conectar usando la IP Interna).

## Mis privilegios de administrador desaparecen ¿Tengo que añadir a alguien como admin todos los días o qué?
- Algunos scripts te identifican por tu IP/HWID, lo que podría cambiar después de reiniciar tu Router o PC. No hay mucho que puedas hacer al respecto, lo siento (deberás contactar al creador del script y que él te ayude)

## Mi servidor deja de funcionar ¿Por qué?
- Compruebe que tiene los archivos correctos del juego base, de la versión [1.4.382](../wiki/Update-1.4.382) y del TeknoMW3.
- Si todavía está fallando, entonces un script puede ser la causa (así que tendrá que revisar uno por uno).

## No encuentro partida / No veo la lista de servidores
- TeknoMW3 no tiene implementado el sistema de Matchmaking, así que buscar partida como haces en Steam / Consola no funcionará.
- TeknoMW3 solamente usa servidores dedicados y la lista de servidores. Para activar esta, deberás leer esto: [[Tutorial] How to enable the server list?](https://forum.teknomw3.pw/showthread.php?tid=45)

## No aparece ningún servidor en la lista de servidores!
- Puede ser que el Servidor Maestro de TeknoMW3 se haya caído, así que deberás esperar (se informará en [Discord](https://discord.gg/7Wxn85M) cuando este vuelva y todo)
- Asegúrate de estar en la pestaña "Internet" de la lista de servidores.
- Asegúrate de reiniciar los Filtros en la lista de servidores.
- Limpia tus DNS (el gran `ipconfig /flushdns` en Windows, busca como hacerlo (por Internet) si no sabes).

## He sido baneado del servidor de X ¿Cuál es su sitio web?
- Los usuarios de TeknoMW3, especialmente el personal y los administradores, no están afiliados o son responsables de ningún servidor en el juego. Sólo el propietario del servidor o el clan que lo aloja es responsable de las acciones que se lleven a cabo en él. Para ponerse en contacto con ellos en caso de un ban o algo más, intente encontrar el sitio web o Discord específico del servidor y no pida ayuda aquí.

## ¿Cómo puedo encontrar la DEMO? Me lo piden para apelar un ban!
- Antes que nada, recuerda de tener **ACTIVADA** dicha opción. Abres el juego, vas a **Options** y en **Video** te sale **Theater Recording**...este debe estar en **Enabled** ([Imagen](https://images2.imgbox.com/4b/00/QxDpu7f0_o.png)).
  - Una vez que tenes eso, cada vez que juegas se empieza a grabar la demo (si te sales con **Alt + F4** o cosas así, es probable que la demo no se guarde).
1. Descarga el archivo **[Demo Info.7z](https://github.com/SoyRA/TeknoMW3/blob/master/Anti-Cheat/Demo%20Info.7z)**
2. Ve a la carpeta de tu juego (**C:\Juegos\CoD MW 3**, por ejemplo)
3. Ve a la carpeta **main**, y extrae aquí el **Demo-Info.7z**
4. Entra a la carpeta **Demo Info**, y extrae el archivo **MSCOMCTL.OCX** (que está dentro del archivo **MSCOMCTL.zip**) en **C:\Windows\SysWOW64**
5. Abre un **cmd.exe** como administrador y escribe esto:
```batch
CD /D "C:\Windows\SysWOW64"
regsvr32.exe MSCOMCTL.OCX
:: Se supone que obtengas una ventana que diga "DllRegisterServer in mscomctl.ocx succeeded" :P
```
6. Inicia tu **CoD: MW 3**, ve a **Options** y en **Video** pon **Display Mode** en **Windowed (No Border)**
7. Ve a **Vault** y luego a **Theater**
8. Ejecuta **mw3demoinfo.exe** como administrador, y haz click en **Set demo's folder** (obviamente, selecciona la carpeta **demo**)
9. Verás que te sale el nombre de la demo (**x00ba_5c1e97f8.demo**, por ejemplo) en el mismo orden que el juego.
10. Usa un poco la cabeza para encontrar el archivo correcto, y dárselo al quien te lo pide.

## ¿Me uno y mi amigo es expulsado del servidor?
- Puede que tengan la misma ID.
- Que uno de los dos vaya a su carpeta principal de TeknoMW3, busque un archivo llamado "teknogods.ini", ábralo con el Bloc de notas y cambie la línea de ID= con una letra/número diferente (o dos) para arreglarlo; guarde el archivo y luego ciérrelo.

## ¿Cómo puedo aumentar mi FPS?
- Comprate una PC Gamer de 50.000 USD
- Es broma, puedes leer esto: [Optimizar TeknoMW3](../wiki/Optimizar-TeknoMW3)...y no, no esperes que de 30 FPS pases a 333 FPS . _  .

## ¿Cómo puedo crear un Infinity Script?
- Por ahora, puedes usar los dos enlaces de abajo como guía...espero que te sirvan. :P
- [Getting started writing plugins with InfinityScript 1.1](https://forum.teknomw3.pw/showthread.php?tid=13)
- [Getting started writing plugins with InfinityScript 1.5](https://forum.teknomw3.pw/showthread.php?tid=16)
- **[VIEJO]** [Getting started with writing InfinityScript plugins](https://forum.teknogods.com/viewtopic.php?f=76&t=11470)
- **[VIEJO]** [Compiling InfinityScript plugins](https://forum.teknogods.com/viewtopic.php?f=59&t=13184)

## ¿Cómo puedo desbloquear todo?
- Debes usar el [New TeknoMW3 Client Launcher](https://github.com/SoyRA/TeknoMW3/blob/master/TeknoMW3/TeknoMW3_Client_Launcher.exe), que incorpora la opción de Desbloquear Todo. Luego ponerlo donde tienes el juego (reemplazando el antiguo **TeknoMW3_Client_Launcher.exe**), y ejecutarlo.
- Selecciona **Settings**, edita **Unlock all - Level** y **Unlock All - Prestige**, y finalmente dale a **Save** para guardar el Nivel y Prestigio que quieres tener dentro del juego; ahora dale a **Play**
- Una vez dentro del juego, debes darle a **PLAY** y esperar a que termine de "conectar con los servicios en línea".
- Minimiza el juego, y en el Launcher (que sigue abierto) deberás darle a **Unlock All**.
- Listo, ya puedes volver al juego para editar tus clases, título, emblema, etc, etc.

<blockquote>
<p><b>⚠️ Aviso</b><br>
Por ahora esta opción está <b>bugeada</b>, y pese a que se desbloquea todo...hay dos cosas que no se hacen instantáneamente:<br>
<b>- Titulo / Emblema</b><br>
<b>- Nivel del Arma</b><br>
<br>
<b>El primero</b> se resuelve fácil, entras a <b>Prestige Shop</b> y compras <b>Regular package</b>, <b>Hardened package</b> y <b>Veteran package</b>.<br>
<b>El segundo</b> es más tedioso, dado que, el arma con la que aparezcas al jugar, tendrá su nivel máximo automáticamente.<br>
<b>*</b> Por ejemplo: MP7 y MP9 -> Entrar a una partida -> Seleccionar la clase de la MP7 y MP9 -> Aparecer -> Listo, ya tengo la MP7 y MP9 con su máximo nivel.</p>
</blockquote>

## ¿Cómo puedo desbloquear los camuflajes Marine y Winter?
1. Descarga y extrae el archivo [BTF Elite Trainer.7z](https://www.mediafire.com/file/u85g05uid13zk2q/BTF_Elite_Trainer.7z/file) ([VirusTotal](https://www.virustotal.com/#/file/7993eac06368192e68d848fbf09cbd4a3997986d0a87af599371daf480ff33ec/detection))
2. Inicia **TeknoMW3**, dale click a **PLAY** y espera a que termine de **Conectando con los servicios en línea**.
3. Edita tus clases primero.
4. Abre **BTF MW3 Elite Trainer.exe** (puede que debas hacerlo como administrador) y dale click a las flechas de la derecha.
5. Selecciona el camuflaje que quieres en la clase X y dale click a **Setta Custom Camos!**
6. Listo. :P

## ¿Cómo puedo reiniciar mis estadísticas y/o eliminar mi perfil al 100%?
- Debes eliminar la carpeta **dw** (o dentro de esta, eliminar todos los archivos **.stat**).
- Debes eliminar la carpeta **players2** (o dentro de esta, eliminar todos los **.iw5**).
- **[OPCIONAL]** Debes eliminar el archivo **teknogods.ini** (o dentro de este, cambiar el valor de tu **ID**).

## ¿Cómo puedo seleccionar mi Título desde el Launcher?
- Lamentablemente no hay una "Vista Previa" del número de **Clan Title** que podemos asignar desde el Launcher. Así que mi recomendación es poner el juego en **Modo Ventana** (con o sin bordes) y usar la Tabla de abajo como referencia. :P 
- Recuerda que el **Clan Title** va desde **0 - 511**, si cuentas desde el número 1 (como esta en la tabla), tendrás que **restarle 1** al número final para que sea el correcto.
- Por ejemplo: La **Bandera de España** está en la **Página 23** y es el **Número 477**, pero en el **Clan Title** del Launcher debo poner **476**. :c!

| Page 1/25 | Page 1/25 | Page 1/25 |
| :---:     | :---:     | :---:     |
| 01        | 08        | 15        |
| 02        | 09        | 16        |
| 03        | 10        | 17        |
| 04        | 11        | 18        |
| 05        | 12        | 19        |
| 06        | 13        | 20        |
| 07        | 14        | 21        |

- Ah, si. Puedes mirar este enlace como referencia en caso de no querer hacer "muchas" cuentas: [Playercard/Modern Warfare 3 Titles](http://callofduty.wikia.com/wiki/Playercard/Modern_Warfare_3_Titles)

## ¿Cómo puedo seleccionar mi Emblema desde el Launcher?
- Lamentablemente no hay una "Vista Previa" del número de **Clan Emblem** que podemos asignar desde el Launcher. Así que mi recomendación es poner el juego en **Modo Ventana** (con o sin bordes) y usar la Tabla de abajo como referencia. :P 
- Recuerda que el **Clan Emblem** va desde **0 - 350**, si cuentas desde el número 1 (como esta en la tabla), tendrás que **restarle 1** al número final para que sea el correcto.
- Por ejemplo: El **Logo de CoD 4: MW** está en la **Página 1** y es el **Número 43**, pero en el **Clan Emblem** del Launcher debo poner **42**. :c!

| Page 1/7 | Page 1/7 | Page 1/7 | Page 1/7 | Page 1/7 | Page 1/7 | Page 1/7 | Page 1/7 | Page 1/7 | Page 1/7 |
| :---:    | :---:    | :---:    | :---:    | :---:    | :---:    | :---:    | :---:    | :---:    | :---:    |
| 01       | 06       | 11       | 16       | 21       | 26       | 31       | 36       | 41       | 46       |
| 02       | 07       | 12       | 17       | 22       | 27       | 32       | 37       | 42       | 47       |
| 03       | 08       | 13       | 18       | 23       | 28       | 33       | 38       | 43       | 48       |
| 04       | 09       | 14       | 19       | 24       | 29       | 34       | 39       | 44       | 49       |
| 05       | 10       | 15       | 20       | 25       | 30       | 35       | 40       | 45       | 50       |

- Ah, si. Puedes mirar este enlace como referencia en caso de no querer hacer "muchas" cuentas: [Playercard/Modern Warfare 3 Emblems](http://callofduty.wikia.com/wiki/Playercard/Modern_Warfare_3_Emblems)

## ¿Qué significan las opciones que tiene el teknogods.ini?
- El **teknogods.ini** se genera una vez que abras el juego, aunque hay algunas opciones "ocultas".
- Puede ser que necesites editar dichas opciones porque no te funciona el Launcher o algún otro motivo. :P 

```ini
[Settings]
Name=
ID=
FOV=90
HPAllowed=true
Clantag=
Title=
ClanTile=
ClanEmblem=
Maxfps=91
[Network]
NetworkInterface=255
NetworkInterfaceList=[0 = 192.168.1.100; 1 = 5.245.99.104; 255 (default) = ANY IP]
GlobalBans=false
OnlineMode=true
#ExternalIP=203.279.200.211
#MasterServer=mw3master.teknogods.com:27017

# El NÚMERAL / HASHTAG / "#" indica que dicha línea es un comentario y no será leída (por lo tanto, si no eliminas dicho símbolo al inicio de "ExternalIP", no tomará la IP que le pongas).
# Name ...................: El nombre que quieres tener dentro del juego (15 caracteres máximo).
# ID .....................: Tu ID única que se genera automáticamente (8 caracteres, alfanumérico).
# FOV ....................: El Campo de Visión que quieres tener dentro del juego (65-90).
# HPAllowed ..............: Activar o Desactivar los Parches Opcionales.
# Clantag ................: El Clan Tag que quieres tener dentro del juego (4 caracteres máximo).
# Title ..................: El texto que quieras tener en tu Titulo dentro del juego (25 caracteres máximo).
# ClanTile ...............: El Titulo que quieras tener dentro del juego (0-511).
# ClanEmblem .............: El Emblema que quieras tener dentro del juego (0-350).
# Maxfps .................: Limite de FPS que quieras tener dentro del juego (46-500) - Te recomiendo que pongas el resultado de 1000/X (1000/4 = 250 FPS, por ejemplo).
# NetworkInterface .......: Usará la IPv4 Interna definida en "NetworkInterfaceList".
# NetworkInterfaceList ...: Todas las IPv4 Interna que ha detectado en tu Equipo (en MI caso: "0" corresponde a Ethernet - "1" corresponde a Hamachi - "255" tomará cualquier IP, muy probablemente la que tenga menor Métrica).
# GlobalBans .............: "false" desactiva la Lista de Baneos Global - "true" activa la Lista de Baneos Global.
# OnlineMode .............: "false" tu servidor no aparecerá en el Servidor Maestro - "true" tu servidor aparecerá en el Servidor Maestro.
# ExternalIP .............: Si modificando los dos comandos anteriores no resuelve que tu servidor no este tomando bien su IP Externa, puedes definirla aquí.
# MasterServer ...........: IP:Puerto del Servidor Maestro (no tocar, no descomentar, NADA) . _  .
```