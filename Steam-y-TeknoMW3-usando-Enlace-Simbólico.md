<blockquote>
<p><b>⚠️ Aviso</b><br>
<b>-</b> Esto no ha sido probado al 100%<br>
&nbsp;&nbsp;<b>*</b> Debería de funcionar todo sin problemas.<br>
<b>-</b> La idea es que puedas tener tu copia del juego en Steam y TeknoMW3 sin problemas.<br>
&nbsp;&nbsp;<b>*</b> Nada de tener 2 copias del juego base (una por Steam y otra por TeknoMW3).</p>
</blockquote>

## Requisitos
- **Lee antes de hacer, así no cometerás errores.**
- Tener instalado [Link Shell Extension](https://schinagl.priv.at/nt/hardlinkshellext/linkshellextension.html).
  - Obviamente, puedes utilizar otros programas que hagan lo mismo o realizar todo en el _Símbolo del sistema_ usando `MKLINK`.
- Una copia limpia del [Call of Duty: Modern Warfare 3](../wiki/Juego-Base---DLC) en Steam.
  - Los DLCs no son obligatorios, incluso podrías instalarlos en TeknoMW3 (evitando problemas en Steam, en caso de que no los hayas comprado).
- Tener una idea de [Como instalar TeknoMW3 en el Cliente](../wiki/Cliente).
- Tener una idea de los archivos que se editarán/reemplazarán.

## Proceso de Instalación / Configuración
1. Ve a donde tienes el juego base (`\steamapps\common\Call of Duty Modern Warfare 3`) y crea una carpeta llamada `TeknoMW3`.
2. Dentro de la carpeta `TeknoMW3`, tendrás que instalar el [New TeknoMW3 Client Launcher](../wiki/Preguntas-Frecuentes#donde-puedo-descargar-la-última-versión-de-teknomw3) al igual que la [Actualización 1.4.382](../wiki/Update-1.4.382).
3. En la carpeta del juego base, seleccionas todo excepto:
    - iw5mp.exe
    - iw5mp_server.exe
    - admin
    - main
    - players2
    - zone
      - Y algún otro archivo/carpeta que no debería ser leído/modificado por TeknoMW3 (por ejemplo, no se si Steam utiliza una carpeta llamada `dw` al igual que TeknoMW3).
4. Haces click derecho y seleccionas **Seleccionar el origen del Vínculo**.
5. Dentro de la carpeta `TeknoMW3`, haces click derecho, seleccionas **Soltar como...** y finalmente **Vínculo Simbólico**.
6. Ahora crea una carpeta `main`, otra `zone` y dentro de esta `spanish` (o el idioma en que tengas el juego base).
7. Dentro de la carpeta `main` del juego base, seleccionas todo excepto:
    - demo
    - localized_spanish_iw00.iwd (en caso de que hagas el **Modo Manual** de la guía [¿Cómo puedo jugar por TeknoMW3 en cualquier idioma?](../wiki/Update-1.4.382#cómo-puedo-jugar-por-teknomw3-en-cualquier-idioma) Porque deberías de copiarlo, pegarlo en `\TeknoMW3\main` y editarlo ahí).
      - Y algún otro archivo/carpeta que no debería ser leído/modificado por TeknoMW3 (creo que no hay).
8. Haces click derecho y seleccionas **Seleccionar el origen del Vínculo**.
9. Dentro de la carpeta `main` de `TeknoMW3`, haces click derecho, seleccionas **Soltar como...** y finalmente **Vínculo Simbólico**.
10. Dentro de la carpeta `zone\spanish` del juego base, seleccionas todo excepto:
    - localized_ui_mp.ff
      - Y algún otro archivo/carpeta que no debería ser leído/modificado por TeknoMW3 (creo que no hay).
11. Haces click derecho y seleccionas **Seleccionar el origen del Vínculo**.
12. Dentro de la carpeta `zone\spanish` de `TeknoMW3`, haces click derecho, seleccionas **Soltar como...** y finalmente **Vínculo Simbólico**.
13. Si todo está bien, ahora puedes iniciar **TeknoMW3** y que este funcione sin problemas.
    - Y luego de cerrar TeknoMW3, puedes iniciar tu juego en **Steam** sin problemas. :P 