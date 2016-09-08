Welcome to the touchbarAndroidApp wiki!

![TouchBar](https://github.com/osmaroi/touchbarAndroidApp/blob/master/logo.png?raw=true)


Recomendaciones para el desarrollo:


El proyecto esta diseñado para utilizar:

AppWeb Touchbar requiere instalar:
- Id Eclispe versión Juno , proyecto aplicacion Touchbar.
- Tomcat 7
- Mysql 5.1

Sistema Operativo:
- Windows7


hardware:
Pc:
- Intel core 2 duo.
- 2GB RAM
- 80GB disco duro.


AppAndroid Touchbar requiere instalar:
- Id Eclipse Helios
- SdkAndroid version minima 7

hardware:
Pc:
- Intel core 2 duo.
- 2GB RAM
- 80GB disco duro.


-------------------------------------------------------------

Recomendaciones para producción:

El proyecto esta diseñado para utilizar:

AppWebAndroid requiere instalar:
- Tomcat 7
- Mysql 5.1

Sistema Operativo:
- Windows7

hardware:
- Pc:
-- Intel core 2 duo.
-- 2GB RAM
-- 80GB disco duro.


AppWebAndroid requiere:

hardware:
- Movil con sistema operativo android con camara web.




---------------------------------------------------------------

* Una vez instalado tomcat y mysql acceder a la consola de mysql y tecleamos:

mysql -uroot -mysqlRoot1

default-storage-engine = InnoDB innodb_file_per_table
character-set-server=utf8 collationserver=
utf8_general_ci lower_case_table_names = 1
mysql -uroot - mysqlRoot1
create database touchbar default character set utf8;
grant all privileges on touchbar.* to
'touchbar'@'localhost' identified by 'mysqlTouchBar1';
flush privileges;
quit

* Una vez hecho se carga el script con el esquema de la BD touchbar como sigue:

SOURCE [direcctorio donde se ha descomprimido el zip]/fuentes/sql/touchbar.sql

* Con esta accion se carga el script de la BD.

*Fin

*Desplegar la aplicacion en tomcat.

* se accede al panel de administracion de aplicaciones del tomcat y cargamos:

[direcctorio donde se ha descomprimido el zip]/fuentes/touchbarWebApp.sql

*Fin

* Aplicacion Android
* 
* La plicacion android se instala accediendo a la aplicion web Touchbar y en la 
* pagina de inicio tendremos el boton de descarga, se habilitan la instalacion de 
* software de terceros en el dispositivo y se instala.
