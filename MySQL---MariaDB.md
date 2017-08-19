[**MySQL**](https://www.mysql.com/) es un gestores de base de datos desarrollado inicialmente por MySQL AB, luego por Sun Microsystems desde 2008, y por Oracle Corporation desde 2010, está considerado como la base datos open source más popular del mundo,​ y una de las más populares en general junto a Oracle y Microsoft SQL Server, sobre todo para entornos de desarrollo web.

[**MariaDB**](https://mariadb.org/) es un gestor de bases de datos derivado de MySQL. Es desarrollado por Michael (Monty) Widenius (fundador de MySQL). Tiene una alta compatibilidad con MySQL ya que posee las mismas órdenes, interfaces, APIs y bibliotecas, siendo su objetivo poder cambiar un servidor por otro directamente. MariaDB surge a raíz de la compra de Sun Microsystems por parte de Oracle. MariaDB es un fork directo de MySQL que asegura la existencia de una versión de este producto con licencia GPL.

![Logo MySQL y Logo MariaDB](https://github.com/cinnovacion/wiki/blob/master/img/mm.png)

***

Ambos gestores de base de datos (MySQL y MariaDB) se encuentran actualmente en desarrollo y disponible en la mayoría de las distribuciones linux, sin embargo **MariaDB** esta ganado mucha popularidad en especial en el ámbito del software libre y desarrollo libre.

## Contenido

* [MySQL](#mysql)
  - [Instalación](#instalaci%C3%B3n)
    - [Fedora](#fedora-)
 
## MySQL

### Instalación

#### Fedora ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)
 
Para Fedora en necesario agregar el repositorio comunitario oficial de **MySQL** a fedora:

fedora 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
$ wget https://dev.mysql.com/get/mysql57-community-release-fc26-10.noarch.rpm
# dnf -y install mysql57-community-release-fc26-10.noarch.rpm
```

fedora 25 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
$ wget https://dev.mysql.com/get/mysql57-community-release-fc25-10.noarch.rpm
# dnf -y install mysql57-community-release-fc25-10.noarch.rpm
```

Instalar **Mysql**:

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
# dnf -y install community-mysql community-mysql-server
```

Iniciar **MySQL** como servicio:

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
# systemctl start mysqld.service
```

Configurar inicial de **Mysql**:

```shell-script
$ mysql_secure_installation
```

Conectar con **MySQL** por primera vez:

```shell-script
$ mysql -u root -p
```

Adicionalmente se pueden instalar varios clientes gráficos para el manejo mas cómodo de las base de datos:

[phpMyAdmin](https://www.phpmyadmin.net/):

```shell-script
# dnf -y install phpMyAdmin
```

[MySQL Workbench](https://www.mysql.com/products/workbench/):

```shell-script
# dnf -y install mysql-workbench-community
```

[DBeaver](https://dbeaver.jkiss.org/):

```shell-script
$ wget https://dbeaver.jkiss.org/files/dbeaver-ce-latest-stable.x86_64.rpm
# dnf -y install dbeaver-ce-latest-stable.x86_64.rpm
```
