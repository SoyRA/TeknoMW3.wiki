# Cliente
- Optimizar el cliente para un mejor rendimiento (tanto de FPS como de Conexión) **EN CONSTRUCCIÓN**
- ETA: Not yet. e,é

## Paso #01: Entrar al juego y configurar algunas opciones.
- **Resolution**: Ponemos la más baja posible, en este caso **640x480** (dicha resolución tiene una Relación de Aspecto de **4:3**)
- **Display mode**: Ponemos **Pantalla Completa** / **Fullscreen**, dado que en Modo Ventana / Pantalla Completa (Sin Bordes) puede haber problemas de Input Lag.
- **Color Blind Assist** y **Theater Recording**: No afectan en el rendimiento (se supone).
![IMG-01.png](https://images2.imgbox.com/4b/00/QxDpu7f0_o.png)


- **Aspect Ratio**: Ponemos el acorde a la Resolución de Pantalla que elegimos anteriormente, en este caso corresponde usar **Standard 4:3**
- **Screen Refresh Rate**: Depende de cada Monitor, en mi caso el máximo es **60 Hz** y usaré este (cuanto más alto, mejor...siempre y cuando tus FPS puedan igualar y/o superar el valor de Hz)
![IMG-02.png](https://images2.imgbox.com/19/5b/4QsgxBnH_o.png)


- **Speaker Config**: Depende lo que soporten tus Auriculares / Parlantes, y no hay mejora/perdida de rendimiento según lo que elijas aquí...salvo que tu PC sea exageradamente mala, más aya de la imaginación.
![IMG-03.png](https://images2.imgbox.com/a9/13/svpmJ0Tj_o.png)

- Ahora puedes volver para atrás, darle a confirmar / guardar cambios y el juego se reinicia; luego de esto debes cerrarlo.


## Paso #02: Configurar la CFG del juego.
- Debes ir a la carpeta donde tienes el juego, abrir la carpeta **players2** y editar **config_mp.cfg**. Te recomiendo usar un editor de texto más "avanzado" que el **Bloc de notas** o **WordPad**, algo como [Notepad++](https://notepad-plus-plus.org/)
- Si no has descargado ninguna CFG de Internet, y la que tienes ahora se te ha generado con el propio juego...deberías de tener casi 320 lineas o menos
- Te toca buscar cada comando que diré abajo, y editar su valor...en caso de que no exista en tu CFG, deberás agregarlo

```
/////////////////////////////////////
////        Mejora de FPS        ////
/////////////////////////////////////
// Estos comandos son para mejorar el rendimiento...no tendrán en cuenta si ganas o pierdes "ventaja visual", todo sea para tener más FPS.

// Este comando hace X cosa
// Valores
// Valor recomendado
seta ai_corpseCount "16"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta cg_blood "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta cg_brass "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta cg_viewZSmoothingMax "16"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta cg_viewZSmoothingMin "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta cg_viewZSmoothingTime "0.1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta dynEnt_active "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta fx_marks "0"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta fx_marks_ents "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta fx_marks_smodels "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_aaMaxQuality "0"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_aaSamples "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_altModelLightingUpdate "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_autopriority "0"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_depthPrepass "None"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_distortion "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_dof_enable "0"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_drawSun "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_drawWater "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_fastSkin "0"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_glow_allowed "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_imageQuality "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_inGameVideo "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_lodBiasRigid "0"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_lodBiasSkinned "0"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_lodScaleRigid "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_lodScaleSkinned "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_picmip "2"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_picmip_bump "3"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_picmip_manual "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_picmip_spec "3"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_picmip_water "0"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_polygonOffsetBias "-1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_polygonOffsetScale "-1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_portalBevels "0.7"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_preloadShaders "0"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_rendererPreference "Default"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_specular "0"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_ssao "0_Off"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_texFilterAnisoMax "4"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_texFilterAnisoMin "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_texFilterMipMode "Unchanged"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_vsync "0"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta r_zFeather "0"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta ragdoll_enable "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta ragdoll_max_simulating "16"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta sm_enable "0"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta sm_maxLights "4"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta sm_sunShadowScaleLocked "1"


////////////////////////////////////////
////        Mejora de Sonido        ////
////////////////////////////////////////
// Estos comandos son para mejorar el sonido...realmente depende de cada jugador, pero bueno. :P

// Este comando hace X cosa
// Valores
// Valor recomendado
seta snd_enableEq "1"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta snd_errorOnMissing "0"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta snd_khz "44"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta snd_outputConfiguration "Stereo"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta snd_touchStreamFilesOnLoad "0"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta snd_volume "0.8"


///////////////////////////////////////
////        Mejora de Mouse        ////
///////////////////////////////////////
// Estos comandos son para mejorar el Mouse...básicamente evitando que tenga aceleración y que sea lo más "1:1" posible.

// Este comando hace X cosa
// Valores
// Valor recomendado
seta cl_mouseAccel "0"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta m_filter "0"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta m_forward "0.25"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta m_pitch "0.022"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta m_side "0.25"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta m_yaw "0.022"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta sensitivity "1"


//////////////////////////////////////////
////        Mejora de Conexión        ////
//////////////////////////////////////////
// Estos comandos son para mejorar la Conexión...no se trata de que tengas 50 ms, se trata de que tengas un ping estable y que tu hitreg no sea una basura. e,é

// Este comando hace X cosa
// Valores
// Valor recomendado
seta com_maxfps "91"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta com_maxFrameTime "100"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta cl_maxpackets "30"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta cl_timenudge "-10"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta rate "25000"

// Este comando hace X cosa
// Valores
// Valor recomendado
seta snaps "20"

// Este comando hace X cosa
// Valores
// Valor recomendado
set cl_packetdup "1"


```


***


# Servidor
- Optimizar el servidor para un mejor rendimiento (especialmente mejoras de Conexión) **EN CONSTRUCCIÓN**
- ETA: Not yet. e,é

## Coming Soon ™
- Coming Soon ™
  - Coming Soon ™
    - Coming Soon ™