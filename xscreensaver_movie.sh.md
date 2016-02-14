
### xscreensaver_movie.sh ###

Éste script se utiliza con el programa **xscreensaver**, para **reproducir vídeo como protector de pantalla**.

Primero se buscan **todos** los archivos de vídeo en un directorio, luego de esa lista, se reproduce **uno** de ellos seleccionado aleatoriamente.([Opcional - Lista completa)](https://github.com/daltomi/bashinshell/wiki/xscreensaver_movie.sh/#opcional---lista-de-reproducci%C3%B3n-playlist-completa) 

>_Nota: 'seleccionado aleatoriamente.' significa uno diferente (probablemente) cada vez que se activa el protector de pantalla_

Programas:
* xscreensaver
* [MPV](https://mpv.io/)
* Y por supuesto, el script [xscreensaver_movie.sh](https://github.com/daltomi/bashinshell/blob/master/xscreensaver_movie.sh)


***

### Tres simples pasos:
**1)** Editar el archivo de configuración de **~/.xscreensaver**.

>*Nota: si no existe dicho archivo, es posible que nunca haya ejecutado el programa xscreensaver-demo*

Agregar la siguiente línea dentro del bloque _programs_:
```bash
"Video aleatorio" $HOME/.local/bin/xscreensaver_movie.sh $XSCREENSAVER_WINDOW  \n\
```
Éste ítem, "Video aleatorio", se mostrará luego en la lista de selección del programa _xscreensaver-demo_


**2)** Copiar el _script_ [xscreensaver_movie.sh](https://github.com/daltomi/bashinshell/blob/master/xscreensaver_movie.sh) al directorio **~/.local/bin/**


**3)** Adaptar el script:

Las primeras líneas indica el lugar en que se ubican los vídeos a buscar:
```bash
#!/bin/bash
# Lugar en donde se encuentran los vídeos.  
    videos=~/Video/xscreensaver
...
```
Un poco más abajo se puede editar los formatos de vídeos que se listarán.
```bash
...
# Listamos los archivos disponibles según formato.
    for nombre in $(ls $videos/{*.avi,*.mp4,*.flv} 2>/dev/null)
...
```
>Nota: Los vídeos se reproducen **sin sonido**. Si no quiere ésta característica, elimine el parámetro de _mpv_:
```bash
--no-audio
```

***

### Opcional - Descargar vídeos.

Busque desde Google, vídeos para colocar en el directorio que indica la variable _vídeos_.

Por ejemplo, yo utilice los términos: _'video ambient loop'_

>_Nota: tenga en cuenta el tipo de licencia del vídeo._

Luego, puede utilizar algún programa para descargar los vídeos, yo utilizo [youtube-dl](https://rg3.github.io/youtube-dl/).

### Opcional - Lista de reproducción (playlist) completa.

Si desea reproducir **todos los videos** de la lista modifique el script como [aquí](https://github.com/daltomi/bashinshell/blob/xscreensaver/xscreensaver_movie.sh) se muestra.
>Nota: Si quiere que **MPV** elija aleatoriamente los vídeos de la lista, agrege el parámetro `--shuffle`.

***

Eso es todo :)

Saludos.