[[https://github.com/cinnovacion/wiki/blob/master/img/xo.png|alt=Logo XO]]

***

> Todos lo comandos en esta pagina son ejecutados desde una laptop xo.

## Desde el codigo fuente

Acceder a la carpeta que contiene el proyecto o codigo fuente:

```shell-script
$ cd /RutaDirectorioProyecto/NombreDirectorioProyecto
```
Hacer el archivo instalador XO:

```shell-script
$ python setup.py dist_xo
$ sugar-install-bundle dist/NombreActividad.xo
```

## Desde una memoria

Acceder a la memoria:

```shell-script
$ cd /run/media/olpc/NombreMemoria
$ sugar-install-bundle NombreActividad.xo
```

## Desde internet

Descargar el archivo con el navegado, terminada la descarga dar doble click en el enlace de descarga y se instalara automaticamente.

***