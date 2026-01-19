Welcome to the PVE-mods wiki!

Para poder usar el script de instalacion, hay unos requisitos previos:

1.- # `apt update && apt upgrade`

2.- # comprobar si tienes cargado el modulo drivetemp, `lsmod |grep drivetemp`

3.- # si no esta cargado: `echo drivetemp > /etc/modules-load.d/drivetemp.conf` y reiniciar para cargarlo.

4.- # instalar lm-sensors: `apt install lm-sensors`

5.- # Detectar los sensores del sistema, solo he modificado la pregunta de si quieres temperatura de cada core de CPU o la temperatura media de todo CPU, he seleccionado temperatura media de CPU (asi solo veo un valor, ocupa menos en el panel WEB). El resto se responde pulsando `ENTER` para que tome los valores sugeridos por defecto (asegurate de que una de la preguntas es relativa a drivetemp para que se muestre temperatura de discos sdd)

6.- # ahora si puedes instalar el script: `bash pve-mod-gui-sensors.sh install` (responde con ENTER a cada pregunta para que tome los valores por defecto)

7.- # Ahora en un navegador web, asegutarte de la ip del nodo donde has instalado el script (si tienes cluster y estas en otro nodo, no se actualiza correctamente), mayusculas + recargar, para refrescar la cache.