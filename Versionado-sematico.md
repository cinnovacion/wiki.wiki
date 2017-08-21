## [Versionado sematico](http://semver.org/)

Dado un número de versión MAJOR.MINOR.PATCH, incrementar el:

MAJOR versión al realizar cambios de API incompatibles,
MINOR cuando agrega funcionalidad de una manera compatible con versiones anteriores, y
PATCH cuando haga correcciones de errores compatibles con versiones anteriores.
Las etiquetas adicionales para los metadatos de pre-lanzamiento y de compilación están disponibles como extensiones al formato MAJOR.MINOR.PATCH.

## Introducción

En el mundo de la administración de software existe un lugar de pavor llamado "infierno de dependencia". Cuanto más grande su sistema crece y más paquetes se integran en su software, más probable es que se encuentre, un día, en este pozo de desesperación.

En sistemas con muchas dependencias, la liberación de nuevas versiones de paquetes puede convertirse rápidamente en una pesadilla. Si las especificaciones de dependencia son demasiado estrictas, corre el riesgo de bloquear la versión (la imposibilidad de actualizar un paquete sin tener que liberar nuevas versiones de cada paquete dependiente). Si las dependencias se especifican demasiado libremente, inevitablemente será mordido por la promiscuidad de la versión (suponiendo compatibilidad con versiones futuras más de lo que es razonable). El infierno de la dependencia es donde estás cuando el bloqueo de la versión y / o la promiscuidad de la versión te impiden avanzar con facilidad y seguridad a tu proyecto.

Como solución a este problema, propongo un conjunto simple de reglas y requisitos que dictan cómo se asignan e incrementan los números de versión. Estas reglas se basan, pero no necesariamente, en prácticas preestablecidas y comunes en uso tanto en software cerrado como de código abierto. Para que este sistema funcione, primero debe declarar una API pública. Esto puede consistir en documentación o ser aplicado por el propio código. Independientemente, es importante que esta API sea clara y precisa. Una vez que identifique su API pública, le comunicará los cambios con incrementos específicos a su número de versión. Considere un formato de versión de X.Y.Z (Major.Minor.Patch). Las correcciones de errores que no afectan a la API incrementan la versión de revisión, las adiciones / cambios de API compatibles con versiones anteriores incrementan la versión secundaria y los cambios de API incompatibles hacia atrás incrementan la versión principal.

En este esquema, los números de versión y la forma en que cambian transmiten significado sobre el código subyacente y lo que ha sido modificado de una versión a la siguiente.

## Especificación de versiones semánticas (SemVer)

Las palabras clave "DEBE", "NO DEBE", "REQUERIDO", "DEBERÁ", "NO DEBERÁ", "DEBERÍA", "NO DEBERÍA", "RECOMENDADO", "MAYO" y "OPCIONAL" Para ser interpretado como se describe en el RFC 2119.

El software que usa la versión semántica DEBE declarar una API pública. Esta API podría ser declarada en el propio código o existir estrictamente en la documentación. Sin embargo se hace, debe ser precisa y completa.

Un número de versión normal DEBE tomar la forma X.Y.Z donde X, Y, y Z son enteros no negativos, y NO DEBE contener ceros a la izquierda. X es la versión principal, Y es la versión secundaria y Z es la versión del parche. Cada elemento DEBE aumentar numéricamente. Por ejemplo: 1.9.0 -> 1.10.0 -> 1.11.0.

Una vez que se ha liberado un paquete versionado, el contenido de esa versión NO DEBE ser modificado. Cualquier modificación DEBE ser lanzado como una nueva versión.

La versión principal cero (0.y.z) es para el desarrollo inicial. Cualquier cosa puede cambiar en cualquier momento. La API pública no debe considerarse estable.

La versión 1.0.0 define la API pública. La forma en que el número de versión se incrementa después de esta versión depende de esta API pública y de cómo cambia.

La versión del parche Z (x.y.Z | x> 0) DEBE incrementarse si sólo se introducen correcciones de errores compatibles con versiones anteriores. Una corrección de errores se define como un cambio interno que corrige un comportamiento incorrecto.

La versión menor Y (x.Y.z | x> 0) DEBE incrementarse si se introduce nueva funcionalidad compatible con versiones anteriores en la API pública. Debe ser incrementado si cualquier funcionalidad API pública está marcada como obsoleta. Se puede incrementar si se introducen nuevas funcionalidades o mejoras sustanciales en el código privado. Puede incluir cambios de nivel de parche. La versión del remiendo DEBE ser reajustada a 0 cuando la versión menor es incrementada.

La versión principal X (X.y.z | X> 0) DEBE ser incrementada si se introducen cambios incompatibles hacia atrás en la API pública. PUEDE incluir cambios menores y de nivel de parche. El parche y la versión secundaria DEBEN ser reajustados a 0 cuando la versión principal es incrementada.

Una versión de pre-lanzamiento PUEDE ser denotada agregando un guión y una serie de identificadores separados por puntos inmediatamente después de la versión del parche. Los identificadores DEBEN comprender sólo alfanuméricos ASCII y guión [0-9A-Za-z-]. Los identificadores NO DEBEN estar vacíos. Los identificadores numéricos NO DEBEN incluir ceros a la izquierda. Las versiones de pre-lanzamiento tienen una precedencia menor que la versión normal asociada. Una versión de pre-lanzamiento indica que la versión es inestable y puede que no cumpla con los requisitos de compatibilidad previstos como se indica en la versión normal asociada. Ejemplos: 1.0.0-alpha, 1.0.0-alpha.1, 1.0.0-0.3.7, 1.0.0-x.7.z.92.

Generar metadatos PUEDE denota agregando un signo más (+).


Versionado Semántico 2.0.0-rc.2

En el mundo de la gestión de software existe el temor de caer en algún momento en el llamado “infierno de las dependencias”. Mientras más grande crece tu sistema y mientras más paquetes integras en tu software, más probable es que te encuentres, un día, en este pozo de la desesperación.

En sistemas con muchas dependencias, publicar nuevas versiones de un paquete puede transformarse rápidamente en una pesadilla. Si las especificaciones de dependencia son muy estrictas está el peligro del bloqueo de versiones (la imposibilidad de actualizar un paquete sin tener que actualizar todos los que dependen de este). Si las dependencias se especifican de manera muy amplia, inevitablemente caerás en promiscuidad de versiones (asumir más compatibilidad con versiones futuras de lo razonable). El infierno de las dependencias es donde te encuentras cuando el bloqueo de versiones o la promiscuidad de versiones te impiden avanzar en tu proyecto de manera fácil y segura.

Como solución a este problema, propongo un set simple de reglas y requerimientos que dictan cómo asignar y cómo aumentar los números de versión. Para que este sistema funcione, tienes que declarar primero un API pública. Esto puede consistir en documentación o ser explicitado en el código mismo. De cualquier forma, es importante que esta API sea clara y precisa. Una vez que identificaste tu API pública, comunicas cambios a ella con aumentos específicos al número de versión. Considera un formato de versión del tipo X.Y.Z (Major.Minor.Patch) Los arreglos de bugs que no cambian el API incrementan el patch, los cambios y adiciones que no rompen la compatibilidad de las dependencias anteriores incrementan el minor, y los cambios que rompen la compatibilidad incrementan el major.

Yo llamo a este sistema “Versionamiento Semántico”. Bajo este esquema, los números de versión y la forma en que cambian entregan significado del código que está detrás y lo que fue modificado de una versión a otra.

Especificación de Versionamiento Semántico (en inglés SemVer)

En el documento original se usa el RFC 2119 para el uso de las palabras MUST, MUST NOT, SHOULD, SOULD NOT y MAY. Para que la traducción sea lo más fiel posible, he traducido siempre MUST por el verbo deber en presente (DEBE, DEBEN), SHOULD como el verbo deber en condicional (DEBERÍA, DEBERÍAN) y el verbo MAY como el verbo PODER.

El software que use Versionamiento Semántico DEBE declarar una API pública. Esta API puede ser declarada en el código mismo o existir en documentación estricta. De cualquier manera, debería ser precisa y completa.

Un número normal de versión DEBE tomar la forma X.Y.Z donde X, Y, y Z son enteros no negativos. X es la versión “major”, Y es la versión “minor”, y Z es la versión “patch”. Cada elemento DEBE incrementarse numéricamente en incrementos de 1. Por ejemplo: 1.9.0 -> 1.10.0 -> 1.11.0.

Una vez que un paquete versionado ha sido liberado (release), los contenidos de esa versión NO DEBEN ser modificadas. Cualquier modificación DEBE ser liberada como una nueva versión.

La versión major en cero (0.y.z) es para desarrollo inicial. Cualquier cosa puede cambiar en cualquier momento. El API pública no debiera ser considerada estable.

La versión 1.0.0 define el API pública. La forma en que el número de versión es incrementado después de este release depende de esta API pública y de cómo esta cambia.

La versión patch Z (x.y.Z | x > 0) DEBE incrementarse cuando se introducen solo arreglos compatibles con la versión anterior. Un arreglo de bug se define como un cambio interno que corrige un comportamiento erróneo.

La versión minor Y (x.Y.z | x > 0) DEBE ser incrementada si se introduce nueva funcionalidad compatible con la versión anterior. Se DEBE incrementar si cualquier funcionalidad de la API es marcada como deprecada. PUEDE ser incrementada si se agrega funcionalidad o arreglos considerables al código privado. Puede incluir cambios de nivel patch. La versión patch DEBE ser reseteada a 0 cuando la versión minor es incrementada.

La versión major X (X.y.z | X > 0) DEBE ser incrementada si cualquier cambio no compatible con la versión anterior es introducida a la API pública. PUEDE incluir cambios de niver minor y/o patch. Las versiones patch y minor DEBEN ser reseteadas a 0 cuando se incrementa la versión major.

Una versión pre-release PUEDE ser representada por adjuntar un guión y una serie de identificadores separados por puntos inmediatamente después de la versión patch. Los identificadores DEBEN consistir solo de caracteres ASCII alfanuméricos y el guión [0-9A-Za-z-]. Las versiones pre-release satisfacen pero tienen una menor precedencia que la versión normal asociada.Ejemplos: 1.0.0-alpha, 1.0.0-alpha.1, 1.0.0-0.3.7, 1.0.0-x.7.z.92.

La metadata de build PUEDE ser representada adjuntando un signo más y una serie de identificadores separados por puntos inmediatamente después de la versión patch o la pre-release. Los identificadores DEBEN consistir sólo de caracteres ASCII alfanuméricos y el guión [0-9A-Za-z-]. Los meta-datos de build DEBIERAN ser ignorados cuando se intenta determinar precedencia de versiones. Luego, dos paquetes con la misma versión pero distinta metadata de build se consideran la misma versión. Ejemplos: 1.0.0-alpha+001, 1.0.0+20130313144700, 1.0.0-beta+exp.sha.5114f85.

La precedencia DEBE ser calculada separando la versión en major, minor, patch e identificadores pre-release en ese orden (La metadata de build no figuran en la precedencia). Las versiones major, minor, y patch son siempre comparadas numéricamente. La precedencia de pre-release DEBE ser determinada comparando cada identificador separado por puntos de la siguiente manera: los identificadores que solo consisten de números son comparados numéricamente y los identificadores con letras o guiones son comparados de acuerdo al orden establecido por ASCII. Los identificadores numéricos siempre tienen una precedencia menor que los no-numéricos. Ejemplo: 1.0.0-alpha < 1.0.0-alpha.1 < 1.0.0-beta.2 < 1.0.0-beta.11 < 1.0.0-rc.1 < 1.0.0.

¿Por qué usar Versionamiento Semántico?

Esta no es una idea nueva o revolucionarias. De hecho, probablemente ya haces algo cercano hoy en día. El problema es que “cercano” no es suficientemente bueno. Sin un acuerdo en algun tipo de especificación formal, los números de versiones son esencialmente inútiles para el manejo de dependencias. Al darle un nombre y una definición clara a las ideas expresadas arriba, se hace facil comunicar tus intenciones a los usuarios de tu software. Una vez que estas intenciones son claras y flexibles (pero no demasiado flexibles) finalmente se pueden hacer especificaciones de dependencias.

Un ejemplo simple puede demostrar como el Versionamiento Semántico puede ayudar a que el infierno de dependencias quede en el pasado. Considera una librería llamada “CarroBomba” Requiere de un paquete Semanticamente Versionado llamado “Escalera”. En el momento en que se crea CarroBomba, Escalera está en su versión 3.1.0. Como CarroBomba usa algunas de las funcionalidades que recién se estrenaron en la versión 3.1.0, puedes tranquilamente definir la dependencia de Escalera como mayor o igual a 3.1.0, pero menor a 4.0.0. Ahora, cuando la versión 3.1.1 y 3.2.0 de Escalera sean liberadas, puedes usarlas en tu sistema de versionamiento de paquetes sabiendo que serán compatibles con el software dependiente.

Como desarrollador responsable que eres, claro, querrás verificar que cualquier actualización de paquete funcione como se anunció. El mundo real es complejo; no hay nada que podamos hacer salvo estar atentos. Lo que puedes hacer es dejar que el Versionamiento Semántico te provea de una manera sana de liberar y actualizar paquetes sin tener que entregar nuevas versiones de tus paquetes dependientes, ahorrándote tiempo y molestias.

Si todo esto suena deseable, todo lo que tienes que hacer para comenzar usando Versionamiento Semántico es declarar que lo estás haciendo y seguir las reglas. Haz un link a este sitio desde tu README para que otros conozcan las reglas y se puedan beneficiar de ellas.