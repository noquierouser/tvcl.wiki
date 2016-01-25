## Requisitos

1. Tener Android 2.3 o superior 
2. Tener instalada la app [IPTV](https://play.google.com/store/apps/details?id=ru.iptvremote.android.iptv).  
    Las instrucciones también sirven con la [versión Pro](https://play.google.com/store/apps/details?id=ru.iptvremote.android.iptv.pro) de la aplicación. En caso de utilizar otra aplicación de IPTV en Android, siga las instrucciones para aquella app, pero recuerde los detalles importantes como la URL de la lista de reproducción.
3. Un reproductor de medios y sus códecs. Recomendados son [VLC](https://play.google.com/store/apps/details?id=org.videolan.vlc), [MX Player](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.ad) o [BS Player](https://play.google.com/store/apps/details?id=com.bsplayer.bspandroid.free).

## Instrucciones

### Lista de Canales

1. Una vez instalada la app verá la siguiente pantalla. Escoja `Agregar a lista de reproducción` y en el menú seleccionar `Añadir URL`.
  
    ![](images/android/01-agregar-url.png)
    
2. En el cuadro siguiente debe rellenar con los siguientes datos:

    * Lista de URL: http://noquierouser.com/tvcl/listlow.m3u
    * Nombre de lista de reproducción (opcional): Nacionales
    
  ![](images/android/02-url-lista.png)
  
3. Una vez aceptado el cuadro, la app automáticamente descargará la lista actualizada de canales junto con sus logos.

    ![](images/android/03-listado-canales.png)

### Guía de Programación

Agregar la Guía de Programación es completamente opcional.

1. Acceder a los ajustes de la aplicación tocando el menú `≡`, y escogiendo la opción `Ajustes`.
2. En las opciones de ajustes seleccionar la opción `Fuentes de EPG`.
3. Tocar la opción `+ Nueva fuente EPG`. En el cuadro que aparece llenar con los siguientes datos:
    * Fuente de EPG: http://noquierouser.com/tvcl/prog.xml
4. Para ver la información de programación, en el listado de canales de la aplicación, debe cambiarse la vista a `Lista`. Para esto debe presionar en el ícono de cuadrícula —ubicado a la izquierda de `⋮`— y seleccionar `Lista`.

    ![](images/android/04-lista-cuadricula.png)

## Problemas de Reproducción

Durante la reproducción de diversos elementos de la lista pueden darse algunos problemas que pueden tener fácil solución. He aquí una pequeña lista de los problemas conocidos:

* **La reproducción tiene saltos o demoras en el audio o video**

    La causa probable de esto es que la lista de reproducción agregada contenga las transmisiones de más alta calidad para ciertos canales. Por ello se han creado dos listas principales: `list.m3u` contiene las transmisiones de más alta calidad de los proveedores y recomendada para vista en televisores y tablets con una conexión veloz a internet, mientras que las listas de menor calidad están en `listlow.m3u` y son adecuadas para móviles y conexiones más lentas.

* **El video no reproduce**

    Una de las causas posibles es que no haya instalado los packs de códecs de su reproductor de medios, o que no tenga una aplicación de reproducción de medios instalada.
    
    Android por omisión viene con una aplicación para reproducir videos y streaming, pero tiene ciertas limitaciones de acuerdo a la versión de Android y el dispositivo utilizado. Estas limitaciones pueden remediarse utilizando aplicaciones para reproducir medios como VLC, MX Player o BS Player, entre otras. En el caso de MX Player, por ejemplo, además de instalar la aplicación se debe instalar un pack de códecs compatible con la CPU del equipo, por lo que se recomienda revisar qué pack de códecs es adecuado para su equipo y descargarlo desde la Play Store.
    
    Basado en experiencias y pruebas, VLC da resultados bastante aceptables para reproducción en equipos sin requerir descarga de códecs adicionales, ya que están integrados en la app. Sin embargo, no funciona en todos los equipos o versiones de Android. BS Player también es otra buena opción.
    
* **Ya tengo un reproductor instalado, pero no me abre el video**

    Por omisión la app IPTV asume que uno tiene MX Player instalado y configurado correctamente y tratará de reproducir las transmisiones con esa aplicación. En caso de no tenerla instalada, dentro de ajustes está la opción que permite escoger el reproductor instalado en el equipo.