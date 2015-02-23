## Selección de Canales

El criterio de selección para agregar señales es bastante amplio, pero en general tengo las siguientes condiciones:

1. **Debe ser un canal de factoría Chilena**  
    Esto cuenta canales que sean de origen chileno. La idea es mantener canales que sean de carácter nacional, regional o que sea de contenido orientado a público chileno. Si bien sería lindo tener a CNN o la BBC en la lista, no es la idea.
2. **En lo posible que transmita de manera contínua**  
    Usualmente los canales locales o comunitarios no transmiten regularmente online, para esto es conveniente tener alguna forma de guía para saber en qué momentos transmite el canal. No desfavorezco estos canales, pero de preferencia ojalá transmitan de forma lo más contínua posible. Esto deja fuera canales de uso desechable.
3. **Que tenga una dirección regular de transmisión**  
    Usualmente los partidos de fútbol de ligas internacionales son retransmitidos por usuarios anónimos de la web que buscan romper un poco con la exclusividad que tienen los diferentes operadores de cable. Esto hace que no tengan señales constantes, las muevan de un lado a otro por los reclamos de copyright y no transmiten de forma contínua. Por lo mismo, no contemplo agregar canales como éstos a la lista. Lo siento.

## Clasificación de Canales

### Nacional

Son canales de emisión nacional, así de sencillo. El orden de los canales sigue el patrón de numeración que tienen en Santiago, para tener referencia. Estos son los canales en el orden y cantidad clásicos de las señales analógicas VHF. Los canales UHF de Santiago califican como Regionales.

### Regionales

Son canales que emiten dentro de una o varias regiones, ya sea en señal abierta o por cable. Tomo en cuenta la región de origen. Los canales están listados alfabéticamente, por región.

### Comunitarios

Corren los mismos criterios que en las regiones. Listados alfabéticamente, por región.

### Otros

Son canales de factoría nacional que usualmente transmiten por cable. Aquí caben canales online de factoría chilena.

### Radios

Radios de emisión nacional, regional, local, comunitaria u online. El criterio será igual a la organización de canales regionales.

## Agregando nuevas señales

Por el momento estoy aceptando nuevos canales [a través del issue designado](https://github.com/noquierouser/tavocles/issues/4) para esos objetivos. Para eso se requieren los siguientes datos:

* Nombre de la señal
* Si es nacional, regional, comunitario o de factoría nacional, o una radio.
* Logo de la señal  
    Vectores (`.svg`, `.ai`, `.eps`) o `png` transparente con un tamaño mínimo de 400x400 pixeles.
* URL de la transmisión
    Se priorizan `http` (`m3u`, `m3u8`) y `rtsp`. Por alguna razón los `rtmp` no funcionan muy bien, así que los dejo como última alternativa. Recomiendo probar las señales `rtmp` con [Livestreamer](https://github.com/chrippa/livestreamer) o [rtmpdump](https://rtmpdump.mplayerhq.hu/). Si la señal tiene diferentes calidades, escoger la mejor y la menor, para la lista de baja calidad.