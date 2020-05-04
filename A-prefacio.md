Drush 8  instalacion is sometimes no-facil.

sigo los pasos de https://github.com/drush-ops/drush-launcher

que son los recomendados de  https://docs.drush.org/en/master/usage/

   Linux:
desde el folder del proyecto (consultas)


wget -O drush.phar https://github.com/drush-ops/drush-launcher/releases/latest/download/drush.phar

Make downloaded file executable: chmod +x drush.phar

Move drush.phar to a location listed in your $PATH, rename to drush:

sudo mv drush.phar /usr/local/bin/drush

hasta aqui los 3 pasos de la instalacion.


ahora escribo :   drush

me devuelve error...DOMCLASS no esta...

instalo en ubuntu 18.04 desde root..folder /

apt get php7.2-xml

da error de no hallar la IP.....

solucion :  

aqui esta la SOLUCION ........ hacer el apt update....

porque ...porque el error frecuente es que no halla   la IP  ...entonces hay que hacer un UPDATE...     

desde folder root....no en folder consultas

  ubuntu40@ubuntu40-Dell-System-XPS-L502X:~$    **sudo apt update**

y despues instalar php7.2-xml

 ahora corro el comando que necesito ..php7.2-xml  que es el q	ue corresponde a mi version instalada de PHP


ubuntu40@ubuntu40-Dell-System-XPS-L502X:~$ **sudo apt-get install php7.2-xml**

ahora voy a mi proyecto : CONSULTAS  y hago DRUSH


ubuntu40@ubuntu40-Dell-System-XPS-L502X:~$ cd consultas
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~/consultas$ drush

output :

Execute a drush command. Run `drush help [command]` to view command-specific
help.  Run `drush topic` to read even more documentation.

Global options (see `drush topic core-global-options` for the full list):
count(): Parameter must be an array or an object that implements     [warning]
Countable Table.ph

y sigue un largo listado de comandos.

listo  ya está instaladpo Drush 8 .




