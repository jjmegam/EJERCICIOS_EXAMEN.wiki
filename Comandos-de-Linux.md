$ sudo
$ sudo apt-get update  $ sudo apt-get upgrade  $ sudo apt-get install apache2

estos tres comandos miran en el sistema las versiones instaladas, instalan las actualizaciones necesarias para funcionar correctamente e instalar las actualizaciones. el tercer comando instala el APACHE2 y crea 2 carpetas dependientes de VAR la primera es WWW y dependiente de esta la HTML en donde se encuentra alojada la página index.html . Nos desplazamos hasta esta carpeta y creamos una nueva pagina web llamada hola.html con la orden:
sudo nano hola.html  --> <h1> Hola </h1>   y guardamos salvando el fichero.

En el navegador ponemos la ip del servidor linux ubuntu http://192.168.1.89/hola.html

y voila.

Otros comandos son:

ls
cd ..
rmdir
mkdir
rm
ifconfig
* el ?
