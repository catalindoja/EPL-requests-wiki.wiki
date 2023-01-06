## Modelo de desarrollo de proyectos

En el caso de la librería requests, estamos delante de un modelo de tipo Foundation, ya que detrás de este proyecto tenemos a la Python Software Foundation.

## Estructura social

Según la licencia del apache 2.0 hay miembros del proyecto que son los encargados del mantenimiento del proyecto y la toma de decisiones, en este caso los principales son [Nate Prewitt](https://www.nateprewitt.com/) , [Ian Cordasco](http://www.coglib.com/~icordasc/), [Seth Michael Larson](https://sethmlarson.dev/), entre otros.

## Organización y estructura social, toma de decisiones y política de contribución

Los "project maintaineras" tienen la última palabra sobre si una contribución es adecuada o no para el proyecto. Todas las contribuciones serán consideradas cuidadosamente, pero también existe la posibilidad de ser rechazadas porque no se ajustan a las metas o necesidades actuales del proyecto.

Las solicitudes de contribución tienen una regla muy importante que rige todas las formas de contribución, incluido el informe de errores o la solicitud de funciones. Esta regla de oro es “ [sé cordial o sigue tu camino](https://kenreitz.org/essays/2013/01/27/be-cordial-or-be-on-your-way) ”.

### Code Contributions

_Al contribuir con el código, querrá seguir esta checklist:_

_1. Fork the repository on GitHub._

_2. Ejecutar los test que hay en el repositorio para comprobar que tu código se ejecute correctamente, si en caso de haber algún bug puedes reportarlo para ser investigado._

_3. En el caso de reportar algún bug en tu código en el código ya existente escribe tests para demostrar su funciónamiento._

_4. Implementa los cambios necesarios para solventar el problema._

_5. Vuelve a ejecutar los test del repositorio github y los creados en los pasos anteriores y comprueba que pasan los test exitosamente._

_6. Envía un pull request a la rama main del proyecto._

#### Code Review
Para aceptar las contribuciones de código se tendrá que hacer un Code Review por un equipo de "mantenimiento" y transmitir el feedback de la contribución al contribuyente si es el caso de tener que modificar alguna cosa o no se ajusta a las necesidades, i finalmente se hará el merge a la rama del proyecto con la contribución si dicha es aceptada.

#### Code Style
Requests utiliza una colección de herramientas llamada [pre-commit](https://pre-commit.com/) para garantizar que el código base tenga un estilo coherente a medida que crece. 


### Documentation Contributions

¡Las mejoras en la documentación siempre son bienvenidas!

Los archivos de documentación tiene que estar escritos en [reStructuredText](http://docutils.sourceforge.net/rst.html) generados en [Sphinx](http://sphinx-doc.org)  las documentación tiene que estar escrita con límite suave de 79 caracteres de ancho en sus archivos de texto y un estilo de prosa semiformal.

### Bug Reports

En el caso de enviar un Bug Reports hay que comprobar antes en [GitHub issues](https://github.com/psf/requests/issues) para confirmar que el error no se haya informado antes, los bug reports duplicados es una gran perdida de tiempo para el equipo de "mantenimiento".

### Feature Requests

Las solicitudes están congeladas temporalmente, solo la BDFL puede agregar o aprobar nuevas funciones. El equipo de "mantenimiento" creen que Requests es una pieza de software con funciones completas en este momento.