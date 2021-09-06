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

Para **ArchLinux** únicamente instalará **BWPWM**, **SXHKD**, **POLYBAR**, **PICOM**, **ROFI**, **FEH **y **HACK-NERD-FONTS** (de momento).<br>

### Ejemplo escritorios Debian y Ubuntu
_**Ubuntu**_

![Captura-escritorio-ubuntu](https://github.com/ArtCodex64/Automatic-Desktop-Tools-ADT/blob/main/assets/Captura-ubuntu.png)
**DATO:** _$(logname) hace referencia al nombre del usuario, mediante el comando -logname obtenemos el nombre del usuario que inicio sesión._<br>
En éste ejemplo podemos ver cómo quedaría nuestro ubuntu después de la instalación.<br>
El fondo de escritorio se podría modificar y poner el que se quiera al gusto, habría que modificar el archivo:<br>
==> **/home/$(logname)/.config/bspwm/bspwmrc**<br>
Habría que añadir la imagen que queramos colocar como fondo al directorio:<br>
==> **/home/$(logname)/BGIMAGES**<br>
Una vez añadida la imagen modificamos la línea de código que pone:<br>
==> **feh --bg-fill /home/$(logname)/BGIMAGES/fondo-ubuntu.jpg**<br>
Cambiaríamos **fondo-ubuntu.jpg** por el nombre del archivo que hemos subido al directorio BGIMAGES.<br>

![Captura-shells-ubuntu](https://github.com/ArtCodex64/Automatic-Desktop-Tools-ADT/blob/main/assets/Captura-ubuntu-shells.png)
En ésta imagen se ve cómo quedaría la **shell zsh** con **bspwm**.<br>
**DATO:**_ La tecla super hacer referencia a la tecla windows del teclado._<br>
Estos son algunos de los atajos de teclado que están definidos en el archivo **/home/$(logname)/.config/AUTOMATICOESC/sxhkd/sxhkdrc**<br>
Para abrir una nueva shell pulsamos las teclas **super + Return** o lo que sería las teclas **windows + enter**.<br>
Para cerrar la shell pulsamos **super + w** o lo que sería **windows + w**.<br>
Si una vez que tenemos una shell abierta quemos abrir otra shell en un posición en concreto de la pantalla bastaría con pulsar las teclas **ctrl + super + alt + culquiera de las flechas** del teclado.<br>
Para agrandar la shell o hacerla más pequeña ya sea de altura o de anchura podemos utilizar las teclas **super + alt + cualquiera de las flechas**.<br>
Para bloquear la pantalla con slimlock bastaría con pulsar las teclas **super + alt + x**<br>
Para ver todos los atajos de teclado mirar el archivo **/home/$(logname)/.config/AUTOMATICOESC/sxhkd/sxhkdrc**<br>
También podeis añadir comandos predefinidos a la shell zsh, todos los que querais con la palabra **alias nombre_comando="comando a ejecutar"**.<br>
Para ello habría que añadirlo al archivo /home/$(logname)/.zshrc
_**Sintaxis:**_ alias nombre_comando="comando o comandos a ejecutar"
**Ejemplo:** alias cat="/bin/bat"<br>
En esta captura podemos ver el resultado de el comado cat, éste comando ejecutará bat para que salga los resultado más vistosos por consola.<br>
![Captura-shells-comando-cat-ubuntu](https://github.com/ArtCodex64/Automatic-Desktop-Tools-ADT/blob/main/assets/Captura-ubuntu-shells-cat.png)
En esta captura podemos ver el resultado de el comado cat, éste comando ejecutará bat para que salga los resultado más vistosos por consola.<br>
<br>
_**Debian**_
![Captura-escritorio-debian](https://github.com/ArtCodex64/Automatic-Desktop-Tools-ADT/blob/main/assets/Captura-debian.png)
Ejemplo de escritorio en **Debian**<br>
![Captura-shells-debian](https://github.com/ArtCodex64/Automatic-Desktop-Tools-ADT/blob/main/assets/Captura-debian-shells.png)
Ejemplo shells de **Debian**<br>
![Captura-shells-comando-cat-debian](https://github.com/ArtCodex64/Automatic-Desktop-Tools-ADT/blob/main/assets/Captura-debian-shells-cat.png)
Ejemplo ejecución del comando **cat** en **Debian**.<br>

Espero ir mejorándolo poco a poco e ir compartiendo el código para
que el que quiera lo pueda estudiar, utilizar y mejorarlo si
quiere.<br>

Este script solo ha sido probado en máquinas **ubuntu**, **debian**, **parrot** y **arch-linux** por lo que es posible que no funcione en máquinas que no sean las mencionadas anteriormente.<br>
<br>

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
dependencias correspondientes.<br>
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
Espero que os sea de utilidad este script.<br><br>

-En **arhc-linux** únicamente de momento he instalado **BSPWM**, **SXHKD**, **POLYBAR ** , **PICOM**, **ROFI**, **FEH **y **HACK-NERDFONTS**. _**(todo lo demás queda por desarrollar)**_.

-En arch-linux todavía no he desarrollado la opción de desinstalar, por lo que si ejecutamos la herramienta en **arch-linux** con el parámetro -d nos mostrará un “Hola” por pantalla.










### Art-Codex-64
