[Markdown](https://guides.github.com/features/mastering-markdown/) es una sintaxis ligera y fácil de usar para diseñar todas las formas de escritura en la plataforma GitHub.

## ¿Qué es Markdown?

Markdown es una forma de estilo de texto en la web. Controla la visualización del documento; Formatear palabras como negrita o cursiva, agregar imágenes y crear listas son sólo algunas de las cosas que podemos hacer con Markdown. Principalmente, Markdown es sólo texto regular con algunos caracteres no alfabéticos arrojados, como `#` o `*`.

## Guía de sintaxis
Aquí está una descripción de la sintaxis de Markdown que puede utilizar en cualquier lugar de GitHub.com o en sus propios archivos de texto.

### Encabezados

```markdown
# Esta es una etiqueta <h1>
## Esta es una etiqueta <h2>
###### Esta es una etiqueta <h6>
```

### Énfasis

```markdown
*Este texto estará en cursiva*
_Esto también será en cursiva_

**Este texto será en negrita**
__Esto también será negrito__

_Tu **puedes** combinarlas_
```

### Listas

#### No ordenado

```markdown
* Artículo 1
* Punto 2
  * Punto 2a
  * Punto 2b
```

#### Ordenado

```markdown
1. Punto 1
1. Punto 2
1. Punto 3
   1. Punto 3 bis
   1. Punto 3b
```

### Imágenes

```markdown
! [Logo de GitHub] (/ images / logo.png)
Formato:! [Alt Texto] (url)
```

### Links

```markdown
Http://github.com - automático!
[GitHub] (http://github.com)
```

### Citas en bloque

```markdown
Como decía Kanye West:
 
> Estamos viviendo el futuro así
> El presente es nuestro pasado.
```

### Código en línea

```markdown
Creo que deberías usar una
`<Addr>` elemento aquí en su lugar.
```

## GitHub sabor a la baja
GitHub.com utiliza su propia versión de la sintaxis Markdown que proporciona un conjunto adicional de características útiles, muchas de las cuales facilitan trabajar con contenido en GitHub.com.

Tenga en cuenta que algunas de las características de GitHub Flavored Markdown sólo están disponibles en las descripciones y comentarios de las solicitudes de problemas y retirada. Estos incluyen @mentions, así como referencias a SHA-1 hashes, Issues y Pull Solicitudes. Las listas de tareas también están disponibles en comentarios Gist y en archivos Gist Markdown.

### Resaltado de sintaxis

He aquí un ejemplo de cómo puede utilizar el resaltado de sintaxis con GitHub Flavored Markdown:

```markdown
```javascript
function fancyAlert(arg) {
  if(arg) {
    $.facebox({div:'#foo'})
  }
}
```
```

También puede simplemente sangrar su código por cuatro espacios:

    Función fancyAlert (arg) {
      Si (arg) {
        $ .facebox ({div: '# foo'})
      }
    }

He aquí un ejemplo de código Python sin resaltado de sintaxis:

```
Def foo ():
    Si no barra:
        Devolver verdadero
```

### Listas de tareas

```javascript
- [x] @mentions, #refs, [links] (), **formateo**, y <del> etiquetas </del> soportadas
- [x] lista de sintaxis requerida (cualquier lista desordenada o ordenada compatible)
- [x] este es un elemento completo
- [] se trata de un elemento incompleto
```

Si incluye una lista de tareas en el primer comentario de un problema, obtendrá un indicador de progreso útil en su lista de problemas. También funciona en Pull Requests!

### Tablas

Puede crear tablas reuniendo una lista de palabras y dividiéndolas con guiones (para la primera fila) y separando cada columna con un pipe `|` :

```javascript
Primer encabezado | Segundo encabezado
------------ | -------------
Contenido de la celda 1 | Contenido de la celda 2
Contenido en la primera columna | Contenido en la segunda columna
```

Se convertiría:

Primer encabezado | Segundo encabezado
------------ | -------------
Contenido de la celda 1 | Contenido de la celda 2
Contenido en la primera columna | Contenido en la segunda columna

Referencias SHA

Cualquier referencia al hash SHA-1 de un commit se convertirá automáticamente en un enlace a ese commit en GitHub.

```javascript
16c999e8c71134401a78d4d46435517b2271d6ac
Mojombo @ 16c999e8c71134401a78d4d46435517b2271d6ac
Mojombo / github-aromatizado-markdown @ 16c999e8c71134401a78d4d46435517b2271d6ac
```

### Hacer referencias dentro de un repositorio

Cualquier número que se refiera a una solicitud de problema o extracción se convertirá automáticamente en un enlace.

```javascript
# 1
Mojombo # 1
Mojombo / github-flavored-markdown # 1
```

### Nombre de usuario @mentions

Escribiendo un símbolo `@`, seguido por un nombre de usuario, notificará a esa persona para que venga y vea el comentario. Esto se llama un "@ mention", porque usted está mencionando al individuo. También puede @mention equipos dentro de una organización.

### Enlace automático para URL

Cualquier URL (como `http://www.github.com/`) se convertirá automáticamente en un enlace que se puede hacer clic.

### Tachado

Cualquier palabra envuelta con dos tildes (como `~~ este ~~`) aparecerá tachada.

### Emoji

GitHub soporta emoji! : Chispas:: camello:: auge:

Para ver una lista de cada imagen que apoyamos, echa un vistazo a la hoja de trucos de Emoji.