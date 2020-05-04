<blockquote>
<p><b>⚠️ Aviso</b><br>
<b>- Cliente:</b> Solo necesitas de los archivos <b>iw5mp.exe</b> y <b>zone\tu-idioma\localized_ui_mp.ff</b> de la <b>1.4.382</b><br>
<b>- Servidor:</b> Solo necesitas del archivo <b>iw5mp_server.exe</b> de la <b>1.4.382</b><br>
&nbsp;&nbsp;<b>*</b> Todos los demás archivos deben ser de la última versión del juego.<br>
</blockquote>

## Descargando la Actualización 1.4.382
La **última versión** de Call of Duty: Modern Warfare 3 es **1.9.388110**, y eso es lo que obtienes cuando lo descargas desde Steam. **Nuestro mod ha sido desarrollado para una versión anterior (1.4.382)**, y por lo tanto, después de instalar el juego, necesitarás bajar de versión.\
Desafortunadamente, el desarrollador no pone a disposición versiones anteriores del juego, y no podemos alojar los archivos aquí porque esto constituye a una violación de los derechos de autor.

1. Ve a **[Google](https://www.google.com/)** (o cualquier motor de búsqueda).
2. Busca algo como esto: **TeknoMW3 1.4.382 Patch**
    - Elige un enlace de aspecto confiable.
3. Compruebe el archivo antes de extraer (o después de extraer, los 3 archivos que necesitarás) en **[VirusTotal](https://www.virustotal.com/)**.
    - Si hay más de 2 detecciones, busca un enlace mejor.
    - La mayoría de ellos pueden ser empaquetados en formato RAR o ZIP, quizás necesites [7-Zip](https://www.7-zip.org/), [WinRAR](https://www.winrar.es/) u otro para extraer los archivos.
4. Extraer **sólo los archivos necesarios** en la carpeta del juego base (reemplazando los archivos originales).
    - Se recomienda hacer una copia de seguridad de los archivos originales.

## Checksums
- Para verificar el Checksum, puedes usar **[HashCheck](https://github.com/gurnec/HashCheck)**.
  - Tendrás que mover el archivo **.md5** a donde tienes los archivos de la **Actualización 1.4.382**, y abrirlo para empezar a verificarlos.
- [Partial-Checksums.md5](../blob/master/IW5/Actualizacion%201.4.382/Partial-Checksums.md5)
  - Los 3 archivos necesarios en Inglés, Alemán e Italiano.

## ¿Cómo puedo jugar por TeknoMW3 en cualquier idioma?
- Como leerás a través de la Wiki, necesitas de la **Actualización 1.4.382** (sólo 2 archivos para el cliente y 1 archivo para el servidor). Pero uno de esos archivos, cambia de acuerdo al idioma (`localized_ui_mp.ff`).
  - Todo porque el único error (de no usar este archivo) es **"[Intento crear una clase, y todas las armas salen en negro / gris](../wiki/Solución-de-problemas#intento-crear-una-clase-y-todas-las-armas-salen-en-negro--gris)"**.

### Pero no todo esta perdido!
- ⚠️ Todo lo que vas a leer, está basado en: **CoD: MW 3 - Dedicated Server** y usando solo el `iw5mp.exe`, `iw5mp_server.exe` y `zone\english\localized_ui_mp.ff` de la **Actualización 1.4.382**.
- El único fallo que se presenta al usar el `localized_ui_mp.ff` (del juego en Inglés) en otro idioma, es el error **Couldn't load image 'specialty_new'**.
- Por lo tanto, podrías "evitar" ese error haciendo algunas pequeñas modificaciones.

### 🤖 Modo Semi-Automatico
### Paso 1
- Renombrar tu `zone\spanish\localized_ui_mp.ff` a `localized_ui_mp.ff.bak`.
  - Si tienes el juego en Ruso, será `zone\russian\localized_ui_mp.ff`...y así.
- Descarga la **Actualización 1.4.382**, copia su `zone\english\localized_ui_mp.ff` y pegalo en tu `zone\spanish`.

### Paso 2
- Descarga y extrae el **[TeknoMW3-MultiLang-Generator.zip](../blob/master/Recursos/Herramientas/TeknoMW3-MultiLang-Generator.zip)**.
  - Quizás necesites [7-Zip](https://www.7-zip.org/), [WinRAR](https://www.winrar.es/) u otro para extraer los archivos.
- Mueve el `7za.exe` y `MultiLang-Generator.bat` a la carpeta `main`.
- Inicia `MultiLang-Generator.bat`.
  - Con o sin administrador, no importa.
- Si todo está OK, verás que ambos archivos fueron borrados y que ahora tienes un archivo `a_MultiLang.iwd`.

### Paso 3
- Ya está...ahora se supone que todo funciona perfectamente.
  - Si no funciona, vuelve todo a su estado original e intenta el "Modo Manual".

### 🛠️ Modo Manual
### Paso 1
- Renombrar tu `zone\spanish\localized_ui_mp.ff` a `localized_ui_mp.ff.bak`.
  - Si tienes el juego en Ruso, será `zone\russian\localized_ui_mp.ff`...y así.
- Descarga la **Actualización 1.4.382**, copia su `zone\english\localized_ui_mp.ff` y pegalo en tu `zone\spanish`.

### Step 2
- Crea una copia de seguridad de tu `main\localized_spanish_iw00.iwd`, ya que editarás el archivo original.
  - Si tienes el juego en Ruso, será `main\localized_russian_iw00.iwd`...y así.
- Abre este archivo con [7-Zip](https://www.7-zip.org/), [WinRAR](https://www.winrar.es/) u otro.
- Ve a la carpeta `images` y extrae el archivo `specialty_new_nonenglish.iwi`.
- Renombra el `specialty_new_nonenglish.iwi` que has extraido, a `specialty_new.iwi`.
- Añade este archivo a tu `main\localized_spanish_iw00.iwd`.
  - Dentro de la carpeta `images`.

### Paso 3
- Ya está...ahora se supone que todo funciona perfectamente.
  - Si no funciona, empieza a llorar...y descarga el juego en Inglés.

<blockquote>
<p><b>⚠️ Aviso</b><br>
<b>-</b> Se ha verificado que este metodo funciona con <b>Francés</b> y <b>Español</b>. ✅<br>
<br>
<b>-</b> No se ha podido verificar con <b>Japonés</b>, <b>Polaco</b> y <b>Ruso</b>. ❗<br>
&nbsp;&nbsp;<b>*</b> Esto no significa que no funcione, tan solo no puedo asegurar que debas editar el "main\localized_XXXXXX_iw00.iwd".<br>
<br>
<b>-</b> No debes seguir esta guía si tienes <b>Inglés</b>, <b>Alemán</b> o <b>Italiano</b>. ❌<br>
&nbsp;&nbsp;<b>*</b> Ya que puedes encontrar "rápidamente" el "localized_ui_mp.ff" en esos idiomas.</p>
</blockquote>