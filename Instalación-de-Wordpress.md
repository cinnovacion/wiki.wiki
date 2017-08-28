![](https://github.com/cinnovacion/wiki/blob/master/img/WordPress.png?raw=true)

# ¿Qué es Wordpress?
##### Es un software (CMS-Content Management System) de código abierto que puedes utilizar para crear fantásticas webs, blogs o aplicaciones.

## Instalación de Apache
#### [Fedora](https://getfedora.org/es/) ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
$ su
# dnf install httpd
```
##### Encender Servicio. 
```shell-script
# systemctl start httpd
```
## Instalación de MariaDB
[Instalación de MariaDB](https://github.com/cinnovacion/wiki/wiki/MySQL---MariaDB "Instalar MariaDB")

## Descargar Wordpress
[Descargar Wordpress](https://wordpress.org/ "Wordpress.org")

## Descomprimir .zip
```shell-script
# unzip wordpress.zip
```
## Copiar Wordpress en Apache
Copia el contenido de la carpeta WordPress (no la carpeta sino el contenido de la misma) descomprimida a tu servidor /var/www/html.

## Crear Base de Datos
1. Entrar a MariaDB
2. Crear Base de datos
```shell-script
MariaDB [(none)]> create database wordpress;
```
## Dar permiso de lectura y escritura
```shell-script
# chmod -R 775 /var/www/html/
```

## Configurar Wordpress
[Entrar a wordpress](http://localhost/ "localhost")
sigue los pasos de instalación, indicando el nombre de la base de datos, servidor y contraseña.Con esto deberán crearse las tablas necesarias para tu sitio.

Si hay algún error, haz el favor de revisar tu archivo wp-config.php y probar de nuevo.
