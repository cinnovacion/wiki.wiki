[**MySQL**](https://www.mysql.com/) es un gestores de base de datos desarrollado inicialmente por MySQL AB, luego por Sun Microsystems desde 2008, y por Oracle Corporation desde 2010, está considerado como la base datos open source más popular del mundo,​ y una de las más populares en general junto a Oracle y Microsoft SQL Server, sobre todo para entornos de desarrollo web.

[**MariaDB**](https://mariadb.org/) es un gestor de bases de datos derivado de MySQL. Es desarrollado por Michael (Monty) Widenius (fundador de MySQL). Tiene una alta compatibilidad con MySQL ya que posee las mismas órdenes, interfaces, APIs y bibliotecas, siendo su objetivo poder cambiar un servidor por otro directamente. MariaDB surge a raíz de la compra de Sun Microsystems por parte de Oracle. MariaDB es un fork directo de MySQL que asegura la existencia de una versión de este producto con licencia GPL.

> Asumimos que todos los paquetes mencionados son para arquitectura 64 bits.

![Logo MySQL y Logo MariaDB](https://github.com/cinnovacion/wiki/blob/master/img/mm.png)

***

Ambos gestores de base de datos (MySQL y MariaDB) se encuentran actualmente en desarrollo y disponible en la mayoría de las distribuciones linux, sin embargo **MariaDB** esta ganado mucha popularidad en especial en el ámbito del software libre y desarrollo libre.

## Contenido

* [Instalación](#instalaci%C3%B3n)
  - [MySQL](#mysql)
    - [Fedora](#fedora-)
    - [Debian - Ubuntu](#debian--y-ubuntu-)
    - [CentOS](#centos-)
  - [MariaDB](#mariadb)
    - [Fedora](#fedora--1)
    - [Mageia](#mageia-)
    - [ArchLinux](#archlinux-)
    - [Debian - Ubuntu](#debian--y-ubuntu--1)
    - [CentOS](#centos--1)
* [Primeros Pasos](#primeros-pasos)
  - [Iniciar como servicio](#iniciar-mysql-como-servicio)
    - [MySQL](#mysql-1)
    - [MariaDB](#mariadb-1)
  - [Configurar inicial](#configurar-inicial)
    - [MySQL](#mysql-2)
    - [MariaDB](#mariadb-2)
  - [Conectar por primera vez](#conectar-con-mysql-por-primera-vez)
    - [MySQL](#mysql-3)
    - [MariaDB](#mariadb-3)
* [Entorno Gráfico](#entorno-gr%C3%A1fico)
  - [phpMyAdmin](#phpmyadmin)
    - [Fedora](#fedora--3)
    - [Mageia](#mageia--1)
    - [ArchLinux](#archlinux--1)
    - [Debian - Ubuntu](#archlinux--1)
    - [CentOS](#centos--2)
  - [MySQL Workbench](#mysql-workbench)
    - [Fedora](#fedora--4)
    - [Mageia](#mageia--2)
    - [ArchLinux](#archlinux--2)
    - [Debian - Ubuntu](#debian--y-ubuntu--3)
    - [CentOS](#centos--3)
  - [DBeaver](#dbeaver)
    - [Fedora](#fedora--5)
    - [Mageia](#mageia--3)
    - [ArchLinux](#archlinux--3)
    - [Debian - Ubuntu](#debian--y-ubuntu--4)
    - [CentOS](#centos--4)

## Instalación

### MySQL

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

#### [Debian](https://www.debian.org/) ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) y [Ubuntu](https://www.ubuntu.com/) ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

Instalar **Mysql**:

debian 7, 8 y 9 ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) / Ubuntu 14.04 LTS, 16.04 LTS, 16.10 y 17.04 ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

```shell-script
# apt-get install mysql-client mysql-server
```

#### [CentOS](https://www.centos.org/) ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

Instalar **Mysql**:

centos 6 y 7 ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

```shell-script
$ wget 
# yum install mysql-client mysql-server
```

### MariaDB

#### [Fedora](https://getfedora.org/es/) ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

Instalar **MariaDB**:

```shell-script
# dnf -y install mariadb mariadb-server
```

#### [Mageia](https://www.mageia.org/es/) ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

Instalar **MariaDB**:

mageia 5 y 6 ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

```shell-script
# urpmi mariadb
```

#### [ArchLinux](https://www.archlinux.org/) ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

Instalar **MariaDB**:

archlinux ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

```shell-script
# pacman -S mariadb mariadb-clients
```

#### [Debian](https://www.debian.org/) ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) y [Ubuntu](https://www.ubuntu.com/) ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

Instalar **MariaDB**:

debian 7, 8 y 9 ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) / Ubuntu 14.04 LTS, 16.04 LTS, 16.10 y 17.04 ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

```shell-script
# apt-get install mariadb-client mariadb-server
```

#### [CentOS](https://www.centos.org/) ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

Instalar **MariaDB**:

centos 6 y 7 ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

```shell-script
$ wget 
# yum install mariadb mariadb-server
```

## Primeros pasos

### Iniciar como servicio:

#### MySQL

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
# systemctl start mysqld.service
```

mageia 5 y 6 ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

```shell-script
# systemctl start mysqld.service
```

archlinux ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

```shell-script
# systemctl start mysqld.service
```

debian 7, 8 y 9 ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) / Ubuntu 14.04 LTS, 16.04 LTS, 16.10 y 17.04 ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

```shell-script
# systemctl start mysqld.service
```

centos 6 y 7 ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

```shell-script
# systemctl start mysqld.service
```

#### MariaDB

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
# systemctl start mariadb.service
```

mageia 5 y 6 ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

```shell-script
# systemctl start mysqld.service
```

archlinux ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

```shell-script
# systemctl start mariadb.service
```

debian 7, 8 y 9 ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) / Ubuntu 14.04 LTS, 16.04 LTS, 16.10 y 17.04 ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

```shell-script
# systemctl start mariadb.service
```

centos 6 y 7 ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

```shell-script
# systemctl start mariadb.service
```

### Configurar inicial

#### MySQL

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
$ mysql_secure_installation
```

mageia 5 y 6 ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

```shell-script
$ mysql_secure_installation
```

archlinux ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

```shell-script
$ mysql_secure_installation
```

debian 7, 8 y 9 ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) / Ubuntu 14.04 LTS, 16.04 LTS, 16.10 y 17.04 ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

```shell-script
$ mysql_secure_installation
```

centos 6 y 7 ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

```shell-script
$ mysql_secure_installation
```

#### MariaDB

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
$ mysql_secure_installation
```

mageia 5 y 6 ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

```shell-script
$ mysql_secure_installation
```

archlinux ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

```shell-script
$ mysql_secure_installation
```

debian 7, 8 y 9 ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) / Ubuntu 14.04 LTS, 16.04 LTS, 16.10 y 17.04 ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

```shell-script
$ mysql_secure_installation
```

centos 6 y 7 ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

```shell-script
$ mysql_secure_installation
```

### Conectar por primera vez

#### MySQL

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
$ mysql -u root -p
```

mageia 5 y 6 ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

```shell-script
$ mysql -u root -p
```

archlinux ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

```shell-script
$ mysql -u root -p
```

debian 7, 8 y 9 ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) / Ubuntu 14.04 LTS, 16.04 LTS, 16.10 y 17.04 ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

```shell-script
$ mysql -u root -p
```

centos 6 y 7 ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

```shell-script
$ mysql -u root -p
```

#### MariaDB

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
$ mysql -u root -p
```

mageia 5 y 6 ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

```shell-script
$ mysql -u root -p
```

archlinux ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

```shell-script
$ mysql -u root -p
```

debian 7, 8 y 9 ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) / Ubuntu 14.04 LTS, 16.04 LTS, 16.10 y 17.04 ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

```shell-script
$ mysql -u root -p
```

centos 6 y 7 ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

```shell-script
$ mysql -u root -p
```

## Entorno Gráfico

Adicionalmente se pueden instalar varios clientes gráficos para el manejo mas cómodo de las base de datos:

### [phpMyAdmin](https://www.phpmyadmin.net/):

#### [Fedora](https://getfedora.org/es/) ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
# dnf -y install phpMyAdmin
```

#### [Mageia](https://www.mageia.org/es/) ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

mageia 5 y 6 ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

```shell-script
# urpmi phpmyadmin
```

#### [ArchLinux](https://www.archlinux.org/) ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

archlinux ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

```shell-script
# pacman -S phpmyadmin
```

#### [Debian](https://www.debian.org/) ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) y [Ubuntu](https://www.ubuntu.com/) ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

debian 7, 8 y 9 ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) / Ubuntu 14.04 LTS, 16.04 LTS, 16.10 y 17.04 ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

```shell-script
# dnf -y install phpmyadmin
```

#### [CentOS](https://www.centos.org/) ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

centos 6 y 7 ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

```shell-script
# yum install epel-release
# yum install phpmyadmin
```

> Nota: **phpMyAdmin** para **CentOS** se encuentra en el repositorio EPEL por lo tanto hay que agregar este repositorio para porde instalarlo.


### [MySQL Workbench](https://www.mysql.com/products/workbench/):

#### [Fedora](https://getfedora.org/es/) ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
# dnf -y install mysql-workbench-community
```

> Nota: **MySQL Workbench** también se encuentra en el repositorio comunitario oficial de **MySQL** y es necesario agregarlo para poder instalarlo.

#### [Mageia](https://www.mageia.org/es/) ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

mageia 5 y 6 ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

```shell-script
# urpmi mysql-workbench
```

#### [ArchLinux](https://www.archlinux.org/) ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

archlinux ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

```shell-script
# pacman -S mysql-workbench
```

#### [Debian](https://www.debian.org/) ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) y [Ubuntu](https://www.ubuntu.com/) ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

debian 7, 8 y 9 ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) / Ubuntu 14.04 LTS, 16.04 LTS, 16.10 y 17.04 ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

```shell-script
# dnf -y install mysql-workbench
```

#### [CentOS](https://www.centos.org/) ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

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

### [DBeaver](https://dbeaver.jkiss.org/):

#### [Fedora](https://getfedora.org/es/) ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

fedora 25 y 26 ![Fedora Logo](https://github.com/cinnovacion/wiki/blob/master/img/fedora-min.png)

```shell-script
$ wget https://dbeaver.jkiss.org/files/dbeaver-ce-latest-stable.x86_64.rpm
# dnf -y install dbeaver-ce-latest-stable.x86_64.rpm
```

#### [Mageia](https://www.mageia.org/es/) ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

mageia 5 y 6 ![Mageia Logo](https://github.com/cinnovacion/wiki/blob/master/img/mageia-min.png)

```shell-script
$ wget https://dbeaver.jkiss.org/files/dbeaver-ce-latest-stable.x86_64.rpm
# urpmi dbeaver-ce-latest-stable.x86_64.rpm
```

#### [ArchLinux](https://www.archlinux.org/) ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

archlinux ![ArchLinux Logo](https://github.com/cinnovacion/wiki/blob/master/img/arch-min.png)

```shell-script
# pacman -S dbeaver
```

#### [Debian](https://www.debian.org/) ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) y [Ubuntu](https://www.ubuntu.com/) ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

debian 7, 8 y 9 ![Debian Logo](https://github.com/cinnovacion/wiki/blob/master/img/debian-min.png) / Ubuntu 14.04 LTS, 16.04 LTS, 16.10 y 17.04 ![Ubuntu Logo](https://github.com/cinnovacion/wiki/blob/master/img/ubuntu.png)

```shell-script
$ wget https://dbeaver.jkiss.org/files/dbeaver-ce_latest_amd64.deb
# apt-get install dbeaver-ce_latest_amd64.deb
```

#### [CentOS](https://www.centos.org/) ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

centos 6 y 7 ![CentOS Logo](https://github.com/cinnovacion/wiki/blob/master/img/centos-min.png)

```shell-script
$ wget https://dbeaver.jkiss.org/files/dbeaver-ce-latest-stable.x86_64.rpm
# yum -y install dbeaver-ce-latest-stable.x86_64.rpm
```