## [Versionado sematico](http://semver.org/)

Dado un número de versión _MAJOR_._MINOR_._PATCH_, incrementar el:

_MAJOR_ versión al realizar cambios de API incompatibles.
_MINOR_ cuando agrega funcionalidad de una manera compatible con versiones anteriores.
_PATCH_ cuando haga correcciones de errores compatibles con versiones anteriores.
Las etiquetas adicionales para los metadatos de pre-lanzamiento y de compilación están disponibles como extensiones al formato MAJOR.MINOR.PATCH.

## Introducción

En el mundo de la administración de software existe un lugar de pavor llamado "_infierno de dependencia_". Cuanto más grande su sistema crece y más paquetes se integran en su software, más probable es que se encuentre, un día, en este pozo de desesperación.

En sistemas con muchas dependencias, la liberación de nuevas versiones de paquetes puede convertirse rápidamente en una pesadilla. Si las especificaciones de dependencia son demasiado estrictas, corre el riesgo de bloquear la versión (la imposibilidad de actualizar un paquete sin tener que liberar nuevas versiones de cada paquete dependiente). Si las dependencias se especifican demasiado libremente, inevitablemente será mordido por la promiscuidad de la versión (suponiendo compatibilidad con versiones futuras más de lo que es razonable). El infierno de la dependencia es donde estás cuando el bloqueo de la versión y / o la promiscuidad de la versión te impiden avanzar con facilidad y seguridad a tu proyecto.

Como solución a este problema, propongo un conjunto simple de reglas y requisitos que dictan cómo se asignan e incrementan los números de versión. Estas reglas se basan, pero no necesariamente, en prácticas preestablecidas y comunes en uso tanto en software cerrado como de código abierto. Para que este sistema funcione, primero debe declarar una __API__ pública. Esto puede consistir en documentación o ser aplicado por el propio código. Independientemente, es importante que esta __API__ sea clara y precisa. Una vez que identifique su __API__ pública, le comunicará los cambios con incrementos específicos a su número de versión. Considere un formato de versión de _X_._Y_._Z_ (__Major.Minor.Patch__). Las correcciones de errores que no afectan a la __API__ incrementan la versión de revisión, las adiciones/cambios de __API__ compatibles con versiones anteriores incrementan la versión secundaria y los cambios de __API__ incompatibles hacia atrás incrementan la versión principal.

En este esquema, los números de versión y la forma en que cambian transmiten significado sobre el código subyacente y lo que ha sido modificado de una versión a la siguiente.

## Especificación de versiones semánticas (SemVer)

Las palabras clave "_DEBE_", "_NO DEBE_", "_REQUERIDO_", "_DEBERÁ_", "_NO DEBERÁ_", "_DEBERÍA_", "_NO DEBERÍA_", "_RECOMENDADO_", "_MAYO_" y "_OPCIONAL_" Para ser interpretado como se describe en el RFC 2119.

El software que usa la versión semántica DEBE declarar una __API__ pública. Esta __API__ podría ser declarada en el propio código o existir estrictamente en la documentación. Sin embargo se hace, debe ser precisa y completa.

Un número de versión normal DEBE tomar la forma X.Y.Z donde X, Y, y Z son enteros no negativos, y NO DEBE contener ceros a la izquierda. X es la versión principal, Y es la versión secundaria y Z es la versión del parche. Cada elemento DEBE aumentar numéricamente. Por ejemplo: 1.9.0 -> 1.10.0 -> 1.11.0.

Una vez que se ha liberado un paquete versionado, el contenido de esa versión NO DEBE ser modificado. Cualquier modificación DEBE ser lanzado como una nueva versión.

La versión principal cero (0.y.z) es para el desarrollo inicial. Cualquier cosa puede cambiar en cualquier momento. La API pública no debe considerarse estable.

La versión 1.0.0 define la API pública. La forma en que el número de versión se incrementa después de esta versión depende de esta API pública y de cómo cambia.

La versión del parche Z (x.y.Z | x> 0) DEBE incrementarse si sólo se introducen correcciones de errores compatibles con versiones anteriores. Una corrección de errores se define como un cambio interno que corrige un comportamiento incorrecto.

La versión menor Y (x.Y.z | x> 0) DEBE incrementarse si se introduce nueva funcionalidad compatible con versiones anteriores en la API pública. Debe ser incrementado si cualquier funcionalidad API pública está marcada como obsoleta. Se puede incrementar si se introducen nuevas funcionalidades o mejoras sustanciales en el código privado. Puede incluir cambios de nivel de parche. La versión del remiendo DEBE ser reajustada a 0 cuando la versión menor es incrementada.

La versión principal X (X.y.z | X> 0) DEBE ser incrementada si se introducen cambios incompatibles hacia atrás en la API pública. PUEDE incluir cambios menores y de nivel de parche. El parche y la versión secundaria DEBEN ser reajustados a 0 cuando la versión principal es incrementada.

Una versión de pre-lanzamiento PUEDE ser denotada agregando un guión y una serie de identificadores separados por puntos inmediatamente después de la versión del parche. Los identificadores DEBEN comprender sólo alfanuméricos ASCII y guión [0-9A-Za-z-]. Los identificadores NO DEBEN estar vacíos. Los identificadores numéricos NO DEBEN incluir ceros a la izquierda. Las versiones de pre-lanzamiento tienen una precedencia menor que la versión normal asociada. Una versión de pre-lanzamiento indica que la versión es inestable y puede que no cumpla con los requisitos de compatibilidad previstos como se indica en la versión normal asociada. Ejemplos: 1.0.0-alpha, 1.0.0-alpha.1, 1.0.0-0.3.7, 1.0.0-x.7.z.92.

Generar metadatos PUEDE denota agregando un signo más (+).

La precedencia DEBE ser calculada separando la versión en major, minor, patch e identificadores pre-release en ese orden (La metadata de build no figuran en la precedencia). Las versiones major, minor, y patch son siempre comparadas numéricamente. La precedencia de pre-release DEBE ser determinada comparando cada identificador separado por puntos de la siguiente manera: los identificadores que solo consisten de números son comparados numéricamente y los identificadores con letras o guiones son comparados de acuerdo al orden establecido por ASCII. Los identificadores numéricos siempre tienen una precedencia menor que los no-numéricos. Ejemplo: 1.0.0-alpha < 1.0.0-alpha.1 < 1.0.0-beta.2 < 1.0.0-beta.11 < 1.0.0-rc.1 < 1.0.0.