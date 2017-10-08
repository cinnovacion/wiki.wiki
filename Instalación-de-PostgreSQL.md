![](https://softwareengineeringdaily.com/wp-content/uploads/2016/10/PostgreSQL.png)

#### PostgreSQL es un Sistema de gestión de bases de datos relacional orientado a objetos y libre, publicado bajo la licencia PostgreSQL.
#### Como muchos otros proyectos de código abierto, el desarrollo de PostgreSQL no es manejado por una empresa o persona, sino que es dirigido por una comunidad de desarrolladores que trabajan de forma desinteresada, altruista, libre o apoyados por organizaciones comerciales. Dicha comunidad es denominada el PGDG (PostgreSQL Global Development Group).

## Instalación
### Fedora 22 en adelante
```shell-script
$ sudo dnf install postgresql-server postgresql-contrib
```
```shell-script
$ sudo postgresql-setup --initdb --unit postgresql
```
```shell-script
$ sudo systemctl start postgresql
```
## Iniciar con usuario postgres
```shell-script
$ sudo su postgres
```
## Entrar a postgres
```shell-script
psql
```
## Cambiar contraseña 
```shell-script
ALTER USER "postgres" WITH PASSWORD 'new_password';
```
## Editar permisos de postgres
```shell-script
$ su
# vim /var/lib/pgsql/data/pg_hba.conf
```
```shell-script
# Local networks
host	all	all	        xx.xx.xx.xx/xx	md5
# Example
host	all	all     	10.20.4.0/24	md5
# Example 2
host	test	testuser	127.0.0.1/32	md5
```
```shell-script
$ systemctl restart postgresql
```
