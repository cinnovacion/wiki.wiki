Esta pagina contiene varios comando comunes y útiles de la terminal de la mayoría de las Distribuciones Linux.

> Nota: Los comando precedidos por `$` son ejecutas como usuario de escritorio y los comandos precedidos por `#` son comando ejecutados como usuario root.

[[https://github.com/cinnovacion/wiki/blob/master/img/tux-simple.png|alt=Logo Linux]]

***

## Contenido
* [Contenido](#contenido)
* [Cambiar usuario](#cambiar-usuario)
* [Borrar archivo](#copiar-archivos)
* [Saber la dirección ip de mi maquina](#saber-la-direcci%C3%B3n-ip-de-mi-maquina)
* [DNF](#dnf)
* [URPM](#urpm)

## Cambiar usuario

El comando `su` sirve para cambiar entre diferentes usuarios. Principalmente es usado para hacer el cambio el usuario predeterminado de la instalación actual y el usuario root (usuario con todo los privilegio o usuario de la raiz `/`):

```shell-script
$ su
$ Contraseña:
```

> Nota: Luego de ingresar el comando pedirá la contraseña de la cuenta del usuario root, por razones de seguridad la contraseña o se escribirá pero si se ingresara.

## Copiar archivos

### Copiar un archivo:

```shell-script
$ cp /RutaArchivo/NombreArchivo /RutaDestinoArchivo
```
### Copiar un directorio:

```shell-script
$ cp -r /RutaDirectorio/NombreDirectorio /RutaDestinoDirectorio
```

## Borrar archivos

### Borrar un archivo:

```shell-script
$ rm /RutaArchivo/NombreArchivo
```

### Borrar un directorio

```shell-script
$ rm -rf /RutaDirectorio/NombreDirectorio
```

## Saber la dirección ip de mi maquina

```shell-script
$ ifconfig
```

Alternativamente:

```shell-script
$ ip addr
```

## DNF

[Fedora](https://getfedora.org/es/) ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png) usa el gestor de paquetes [DNF](https://fedoraproject.org/wiki/DNF?rd=Dnf) con el cual podemos instalar, desinstalar y manejar toda la paqueteria de fedora y otras distribuciones derivadas de fedora o que adopten **DNF** como su gesotr  de paquetes.

### Instalar aplicaciones

```shell-script
# dnf -y install NombrePaquete
```

### Buscar nombres de paquetes

```shell-script
# dnf search NombrePaquete
```

### Desinstalar paquetes

```shell-script
# dnf autoremove NombrePaquete
```

## URPM

[Mageia](https://www.mageia.org/es/) ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png) usa el gestor de paquetes URPM que se encarga de instalar, eliminar, actualizar y hacer preguntas a los paquetes de software de aplicaciones.

### Instalar aplicaciones

```shell-script
# urpmi NombrePaquete
```

### Buscar nombres de paquetes

```shell-script
# urpmq NombrePaquete
```

### Desinstalar paquetes

```shell-script
# urpme NombrePaquete
```

***