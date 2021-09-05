# Welcome to the Automatic-Desktop-Tools-ADT wiki!

## AUTOMATIC DESKTOP TOOLS-v1.4.1

### Author: Art-Codex-64<br>
#### NOVICE PROGRAMMER


**Descripción:**<br>
Este script ha sido creado para la instalación de las siguiente
herramientas de forma automática.<br>
Entre estas herramientas están **BSPWM**, **SXHKD**, **POLYBAR**, **PICOM**, **ROFI**, **FEH**,
**FIREJAIL**, **HACK-NERD-FONTS**, **ZSH**, **POWERLEVEL10K**, **BAT** y **LSD**.<br>
Este script está sin terminar aunque instale todas las
herramientas mencionadas anteriormente en la versión de **UBUNTU**, **DEBIAN** y **PARROT**.<br>

Para **ArchLinux** únicamente instalará **BWPWM**, **SXHKD**, **POLYBAR**y **HACK-NERD-FONTS** (de momento).<br>

### Ejemplo escritorios Debian y Ubuntu
_**Ubuntu**_
![Captura-escritorio-ubuntu](https://github.com/ArtCodex64/Automatic-Desktop-Tools-ADT/blob/main/assets/Captura-ubuntu.png)
![Captura-shells-ubuntu](https://github.com/ArtCodex64/Automatic-Desktop-Tools-ADT/blob/main/assets/Captura-ubuntu-shells.png)
![Captura-shells-comando-cat-ubuntu](https://github.com/ArtCodex64/Automatic-Desktop-Tools-ADT/blob/main/assets/Captura-ubuntu-shells-cat.png)
<br>
_**Debian**_
![Captura-escritorio-debian](https://github.com/ArtCodex64/Automatic-Desktop-Tools-ADT/blob/main/assets/Captura-debian.png)
![Captura-shells-debian](https://github.com/ArtCodex64/Automatic-Desktop-Tools-ADT/blob/main/assets/Captura-debian-shells.png)
![Captura-shells-comando-cat-debian](https://github.com/ArtCodex64/Automatic-Desktop-Tools-ADT/blob/main/assets/Captura-debian-shells-cat.png)

Espero ir mejorándolo poco a poco e ir compartiendo el código para
que el que quiera lo pueda estudiar, utilizar y mejorarlo si
quiere.<br>

Este script solo ha sido probado en máquinas **ubuntu**, **debian**, **parrot** y **arch-linux** por lo que es posible que no funcione en máquinas que no sean las mencionadas anteriormente.<br>
<br>
Ejemplo Escritorio **DEBIAN**:


**Manual de uso del script:**

-Para ejecutar el script primero hay que darle permisos de
ejecución, para ello utilizamos el comando: **“chmod +x automatic-**
**desktop-tools.sh”**<br>

-_Importante ejecutar el script como sudo:_
Ejemplo: **“sudo ./automatic-desktop-tools-sh <parámetro>”**<br>

-Si queremos ver la ayuda tenemos 3 opciones:
Ejecutar el script sin parámetro, es decir: **“sudo**
**./automatic-desktop-tools.sh”**<br>

Ejecutar el script con parámetro -h: **“sudo ./automatic-**
**desktop-tools.sh -h”**<br>

Ejecutar el script con parámetro –help: **“sudo ./automatic-**
**desktop-tools.sh –help”**<br>

-Para instalarlo procedemos a pasarle el parámetro -i y el script
instalará las herramientas una por una con sus dependencias
correspondientes.<br>


### Instalar:<br>
**“sudo ./automatic-desktop-tools.sh -i”**

Para desinstalarlo procedemos a pasarle el parámetro -d y el
script desinstalará las herramientas una por una y sus
dependencias correspondientes.
### Desinstalar:<br>
**“sudo ./automatic-desktop-tools.sh -d”**

**### IMPORTANTE !!!!!!!! (Echale un ojo)**<br>

_1-_INICIAR SESION DESDE OTRA CUENTA QUE NO SEA ROOT PARA QUE DE ESTA FORMA SE INSTALE EN /HOME/USER y no en ROOT_<br>
_2-_IMPORTANTE EJECUTARLO DESDE DENTRO DEL DIRECTORIO DONDE SE ENCUENTRA EL SCRIPT_


### Ejemplos: <br>
**“sudo ./automatic-desktop-tools.sh -h”**<br>
**“sudo./automatic-desktop-tools.sh -i ”**<br>
**“sudo ./automatic-desktop-tools.sh -d”**<br>

### **APORTACIONES:**<br>

-Crea un archivo en la ruta
/home/$(logname)/AUTOMATICOESC/recovery/installedPrograms.txt para
guardar los programas o dependencias que estaban instaladas antes
de ejecutar la instalación por lo que a la hora de desinstalar los
programas en caso de haber tenido alguna que otra dependencia o
programa instalado no los borrará.<br>
»»Una vez realizada la instalación ejecutar en la Shell bash el
comando -zsh para utilizar la shell ZSH y darle los estilos que
queramos de la PowerLevel10k. (En Ubuntu, Debian o Parrot)
<br>
Espero que os sea de utilidad este script.

-En **arhc-linux** únicamente de momento he instalado **BSPWM**, **SXHKD**, **POLYBAR **y **HACK-NERDFONTS**. _**(todo lo demás queda por desarrollar)**_.

-En arch-linux todavía no he desarrollado la opción de desinstalar, por lo que si ejecutamos la herramienta en **arch-linux** con el parámetro -d nos mostrará un “Hola” por pantalla.










### Art-Codex-64
