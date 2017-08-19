[**MySQL**](https://www.mysql.com/) es un gestores de base de datos desarrollado inicialmente por MySQL AB, luego por Sun Microsystems desde 2008, y por Oracle Corporation desde 2010, está considerado como la base datos open source más popular del mundo,​ y una de las más populares en general junto a Oracle y Microsoft SQL Server, sobre todo para entornos de desarrollo web.

[**MariaDB**](https://mariadb.org/) es un gestor de bases de datos derivado de MySQL. Es desarrollado por Michael (Monty) Widenius (fundador de MySQL). Tiene una alta compatibilidad con MySQL ya que posee las mismas órdenes, interfaces, APIs y bibliotecas, siendo su objetivo poder cambiar un servidor por otro directamente. MariaDB surge a raíz de la compra de Sun Microsystems por parte de Oracle. MariaDB es un fork directo de MySQL que asegura la existencia de una versión de este producto con licencia GPL.

> Asumimos que todos los paquetes mencionados son para arquitectura 64 bits.

![Logo MySQL y Logo MariaDB](https://github.com/cinnovacion/wiki/blob/master/img/mm.png)

***

Ambos gestores de base de datos (MySQL y MariaDB) se encuentran actualmente en desarrollo y disponible en la mayoría de las distribuciones linux, sin embargo **MariaDB** esta ganado mucha popularidad en especial en el ámbito del software libre y desarrollo libre.

## Contenido

* [MySQL](#mysql)
  - [Instalación](#instalaci%C3%B3n)
    - [Fedora](#fedora-)
    - [Debian](#debian--y-ubuntu-)
    - [CentOS](#centos-)
* [MariaDB](#mariadb)
  - [Instalación](#instalaci%C3%B3n-1)
    - [Mageia](#mageia-)
    - [ArchLinux](#archlinux-)
* [Entorno Gráfico](#entornografico)
  - [Fedora]()

## MySQL

### Instalación

#### [Fedora](https://getfedora.org/es/) ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)
 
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

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
$ mysql_secure_installation
```

Conectar con **MySQL** por primera vez:

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
$ mysql -u root -p
```

#### [Debian](https://www.debian.org/) ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) y [Ubuntu](https://www.ubuntu.com/) ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

Instalar **Mysql**:

debian 7, 8 y 9 ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) / Ubuntu 14.04 LTS, 16.04 LTS, 16.10 y 17.04 ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

```shell-script
# apt-get install mysql-client mysql-server
```

Adicionalmente se pueden instalar varios clientes gráficos para el manejo mas cómodo de las base de datos:

[phpMyAdmin](https://www.phpmyadmin.net/):

debian 7, 8 y 9 ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) / Ubuntu 14.04 LTS, 16.04 LTS, 16.10 y 17.04 ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

```shell-script
# dnf -y install phpmyadmin
```

[MySQL Workbench](https://www.mysql.com/products/workbench/):

debian 7, 8 y 9 ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) / Ubuntu 14.04 LTS, 16.04 LTS, 16.10 y 17.04 ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

```shell-script
# dnf -y install mysql-workbench
```

[DBeaver](https://dbeaver.jkiss.org/):

debian 7, 8 y 9 ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) / Ubuntu 14.04 LTS, 16.04 LTS, 16.10 y 17.04 ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

```shell-script
$ wget https://dbeaver.jkiss.org/files/dbeaver-ce_latest_amd64.deb
# apt-get install dbeaver-ce_latest_amd64.deb
```

#### [CentOS](https://www.centos.org/) ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

Instalar **Mysql**:

centos 6 y 7 ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

```shell-script
$ wget 
# yum install mysql-client mysql-server
```

Adicionalmente se pueden instalar varios clientes gráficos para el manejo mas cómodo de las base de datos:

[phpMyAdmin](https://www.phpmyadmin.net/):

centos 6 y 7 ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

```shell-script
# yum install epel-release
# yum install phpmyadmin
```

> Nota: **phpMyAdmin** para **CentOS** se encuentra en el repositorio EPEL por lo tanto hay que agregar este repositorio para porde instalarlo.

[MySQL Workbench](https://www.mysql.com/products/workbench/):

**MySQL Workbench** para **CentOS** se encuantra en el repositorio comunitario oficial de **MySQL** por tanto hay que agragar este repositorio para poder instalarlo.

centos 6 ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

```shell-script
$ wget https://dev.mysql.com/get/mysql57-community-release-el6-11.noarch.rpm
# yum -y install mysql57-community-release-el6-11.noarch.rpm
```

centos 7 ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

```shell-script
$ wget https://dev.mysql.com/get/mysql57-community-release-el7-11.noarch.rpm
# yum -y install mysql57-community-release-el7-11.noarch.rpm
```

centos 6 y 7 ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

```shell-script
# yum -y install mysql-workbench
```

[DBeaver](https://dbeaver.jkiss.org/):

centos 6 y 7 ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

```shell-script
$ wget https://dbeaver.jkiss.org/files/dbeaver-ce-latest-stable.x86_64.rpm
# yum -y install dbeaver-ce-latest-stable.x86_64.rpm
```

## MariaDB

### Instalación

#### [Mageia](https://www.mageia.org/es/) ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

Instalar **MariaDB**:

mageia 5 y 6 ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

```shell-script
# urpmi mariadb
```

Adicionalmente se pueden instalar varios clientes gráficos para el manejo mas cómodo de las base de datos:

[phpMyAdmin](https://www.phpmyadmin.net/):

mageia 5 y 6 ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

```shell-script
# urpmi phpmyadmin
```

[MySQL Workbench](https://www.mysql.com/products/workbench/):

mageia 5 y 6 ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

```shell-script
# urpmi mysql-workbench
```

[DBeaver](https://dbeaver.jkiss.org/):

mageia 5 y 6 ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

```shell-script
$ wget https://dbeaver.jkiss.org/files/dbeaver-ce-latest-stable.x86_64.rpm
# urpmi dbeaver-ce-latest-stable.x86_64.rpm
```

#### [ArchLinux](https://www.archlinux.org/) ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

Instalar **MariaDB**:

archlinux ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

```shell-script
# pacman -S mariadb mariadb-clients
```

## Primeros pasos

### Iniciar **MySQL** como servicio:

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
# systemctl start mysqld.service
```

### Configurar inicial de **Mysql**:

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
$ mysql_secure_installation
```

### Conectar con **MySQL** por primera vez:

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
$ mysql -u root -p
```

## Entorno Gráfico

Adicionalmente se pueden instalar varios clientes gráficos para el manejo mas cómodo de las base de datos:

#### [Fedora](https://getfedora.org/es/) ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

[phpMyAdmin](https://www.phpmyadmin.net/):

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
# dnf -y install phpMyAdmin
```

[MySQL Workbench](https://www.mysql.com/products/workbench/):

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
# dnf -y install mysql-workbench-community
```

> Nota: **MySQL Workbench** también se encuentra en el repositorio comunitario oficial de **MySQL** y es necesario agregarlo para poder instalarlo.

[DBeaver](https://dbeaver.jkiss.org/):

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
$ wget https://dbeaver.jkiss.org/files/dbeaver-ce-latest-stable.x86_64.rpm
# dnf -y install dbeaver-ce-latest-stable.x86_64.rpm
```

#### [ArchLinux](https://www.archlinux.org/) ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

[phpMyAdmin](https://www.phpmyadmin.net/):

archlinux ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

```shell-script
# pacman -S phpmyadmin
```

[MySQL Workbench](https://www.mysql.com/products/workbench/):

archlinux ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

```shell-script
# pacman -S mysql-workbench
```

[DBeaver](https://dbeaver.jkiss.org/):

archlinux ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

```shell-script
# pacman -S dbeaver
```