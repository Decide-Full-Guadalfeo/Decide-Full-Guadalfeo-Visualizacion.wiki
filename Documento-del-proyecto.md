El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases.

Debe tener claramente identificados los nombres y apellidos de cada componente, grupo al que pertenecen (1 o 2, mañana o tarde), curso académico, nombre del proyecto (deliberaciones, almacenamiento,...) e ID de ópera. Use este modelo de portada para el documento del proyecto y alójelo en su repositorio o en una página del wiki de la asignatura.

Debe ser un documento elaborado en formato [wiki].

Debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

Este curso se recomienda que el documento se aloje o bien en el wiki de la asignatura o bien en el repositorio del proyecto usando para ello el lenguaje de markdown que ofrece github.

Tenga en cuenta los siguientes comentarios generales:

* Siempre diferencie claramente las secciones y subsecciones y para ello use etiquetas de encabezado como las que se disponen en los lenguajes tipo markdown

* Todas las figuras deben tener una leyenda y deben ser referenciadas y explicadas en el cuerpo del texto del documento

* Evitar repetir la misma información en varios sitios. En un informe técnico se debe intentar contar las cosas en un solo sitio salvo el resumen, introducción y conclusiones en donde es frecuente repetir información y, en caso de tener que repetir algo para aclarar la lectura del texto se debe poner una referencia al sitio principal donde se dan detalles del asunto en cuestión. Ejemplo: Como se explica en la Sección X, el entorno de desarrollo que se usa en el proyecto es ZZZZ.

* Debe quedar clara, en cada bloque, la diferencia entre:

> el proceso abstracto de gestión definido
> la herramienta que da soporte e implementa dicho proceso y cómo se usa dicha herramienta
> la posible descripción de la instalación de dicha herramienta si es que fuera relevante y necesario. En muchos casos podría ser más práctico poner un vídeo y poner un enlace al mismo describiendo estos pasos.
> evidencias de que ha seguido el proceso descrito con las herramientas descritas en su propio proyecto
> lecciones aprendidas si las hubiera. En este apartado se pueden poner reflexiones y lecciones aprendidas. Se hizo algo de una forma y se ha visto que, tal vez, hubiera sido mejor hacerlo de otro modo, por ejemplo.
En el proceso abstracto se define la norma de uso del proceso sin especificar nada concreto con respecto a una herramienta determinada (e.g. Git). En la parte de cómo dar soporte a ese proceso con una herramienta determinada se especifican detalles de cómo dar soporte al proceso abstracto con la herramienta. Por último, en las evidencias se deben enlazar a partes del repositorio de su proyecto donde se pueda ver que ha seguido los procesos y herramientas descritos. Recuerde que Las herramientas son medios que dan soporte a un proceso, no son el proceso.

* Pensar en todo momento que el documento debería ser comprensible por otros compañeros vuestros que no hayan hecho el trabajo. En muchos los casos esto no suele ser así y el documento suele dar por asumidos muchos conocimientos y no pone referencias a dónde buscar más información.
# **Apartados del documento**
El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:

## **1. Resumen ejecutivo (800 palabras aproximadamente)**
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información:

## **2. Indicadores del proyecto**
(debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces)

Miembro del equipo	Horas	Commits	LoC	Test	Issues	Incremento
Apellidos, nombre	HH	XX	YY	ZZ	II	Descripción breve
Apellidos, nombre	HH	XX	YY	ZZ	II	Descripción breve
Apellidos, nombre	HH	XX	YY	ZZ	II	Descripción breve
TOTAL	tHH	tXX	tYY	tZZ	tII	Descripción breve
La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

* Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
* LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* Test: solo contar los test realizados por el equipo nuevos
* Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
* Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto
## **3. Integración con otros equipos**
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:

* Nombre-del-equipo: breve descripción de la integración
* Nombre-del-equipo: breve descripción de la integración
* Nombre-del-equipo: breve descripción de la integración
## **4. Descripción del sistema (1.500 palabras aproximadamente)**
se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

## **5. Visión global del proceso de desarrollo (1.500 palabras aproximadamente)**
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción.

## **6. Entorno de desarrollo (800 palabras aproximadamente)**
debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí.

## **7. Gestión de incidencias (1.500 palabras aproximadamente)**
se describirá el proceso de gestión de incidencias que ha seguido en el proyecto. También deberá enlazar partes de su proyectos donde se evidencie que ha seguido ese proceso.

La gestión de incidencias debería contener explícitamente dos apartados. Uno de cómo se han gestionado la incidencias internas y otro el cómo se han gestionado y se ofrece protocolo para gestionar las incidencias externas tanto las recibidas como las que se reporten a otros subsistemas. Las internas son aquellas incidencias relacionadas con el propio equipo, las externas son aquellas que se gestionan con el resto de equipos del proyecto.

Cuando una incidencia esté relacionada con un commit, señalar el commit dentro de la propia incidencia y viceversa.

Céntrese en los aspectos particulares de su proyecto en concreto:

* Guía de cómo y cuándo crear incidencias: dé enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías.
* Plantilla(s) que ha usado para la gestión de incidencias
* Elementos de las incidencias: prioridad, estado, tipo, roles
En este apartado sería ideal que pudiera tener un ejemplo de una incidencia que haya gestionado y que haya dado lugar a un proceso de depuración y cómo, usando el proceso definido, pudo solventarla.

## **8. Gestión del código fuente (1.500 palabras aproximadamente)**
se explicarán los procesos, técnicas y herramientas para la gestión del código del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

* Guía de cómo y cuándo hacer commits: dé enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías.
* Usage model del repositorio: ¿cómo se gestiona el repositorio tanto del proyecto general como de su subproyecto?

## **9. Gestión de la construcción e integración continua (1.500 palabras aproximadamente)**
Se explicarán los procesos, técnicas y herramientas para la gestión de la construcción e integración continua del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

* Proceso de integración continua que usa
* Herramientas que está usando para dar soporte a ese proceso
* Cuáles son los (al menos) 5 indicadores de calidad de los builds que ha utilizado para guiar su proceso. De detalles sobre este aspecto.
## **10. Gestión de liberaciones, despliegue y entregas (1.500 palabras aproximadamente)**
Se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

* Proceso definido para las liberaciones con un apartado explícito de cómo ha elegido la licencia de software para su proyecto
* Proceso definido para el despliegue
* Proceso definido para las entregas
* Política de nombrado e identificación de los entregables
## **11. Ejercicio de propuesta de cambio**
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

## **12. Conclusiones y trabajo futuro**
se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega

## **13. Elección de la licencia con la que se ofrecerá el proyecto**
Para la elección de una licencia debemos partir de ciertas consideraciones consensuadas entre todos los miembros del grupo. En primer lugar, hemos estimado que, al tratarse de un proyecto educativo, basado en uno ya desarrollado, y su único fin es el de aprender, se elija una licencia de uso poco restrictiva, que permita descargar el código fuente, su ejecución y modificación, pero siempre mostrando estas modificaciones por el interés de aprender y mejorar nuestras habilidades. Además, no perseguimos ningún tipo de monetización en base al código que desarrollemos, pero tampoco cerramos la puerta a que otras personas pudieran lucrarse del mismo, o de las modificaciones que pudieran realizarle, siempre bajo su propia responsabilidad pues, como hemos dicho, es un proyecto educativo del que no nos hacemos responsables si se emplea en un ámbito distinto a este. Según estas ideas, la licencia a seleccionar debería ser del tipo permisiva, "GPL-like" o "copyleft".

En este punto, expliquemos brevemente el tipo de licencias que podemos encontrar a día de hoy dentro de aquellas de tipo FLOSS (software libre):
* **Restrictivas (BSD-like)**: promueve las libertades del usuario individual, sin obligarle a compartir las aportaciones que realice al software en cuestión.
* **Permisivas (GPL-like o copyleft)**: abogan por las libertades colectivas, de forma que obliga al usuario a devolver las mejoras que realiza a la comunidad.

Teniendo en cuenta todas estas ideas, hemos considerado distintas licencias a elegir, gracias a la ayuda de la web del siguiente enlace:
[Choose a License](https://choosealicense.com/). En primer lugar, investigamos acerca de la licencia "MIT", una de contenido escueto, pero simple y efectivo, pero de carácter final restrictivo, en el sentido de que no contempla en ningún momento la necesidad de los usuarios finales de aportar a la comunidad las modificaciones y mejoras que realicen, algo que, como hemos mencionado anteriormente, nos interesa por el fin de aprender y mejorar como profesionales del software. 

Descartada esta licencia, investigamos acerca de la licencia "GNU GPLv3", que como su propio nombre indica, es una licencia "GPL", "General Public License" o permisiva y, verdaderamente, es el máximo exponente de este tipo, pues es una propuesta de la "FSF" o "Free Software Foundation". Básicamente, esta licencia aboga por un fuerte sentido "copyleft" que se cimenta en hacer disponible todo el código fuente y las posibles modificaciones que se le realicen y permiso de uso comercial del software y su distribución; a cambio de citar la fuente, mencionar la autoría de la base del código, mantener la licencia y compartir los cambios realizados. Sin embargo, deja a la responsabilidad de cada usuario la fiabilidad y garantía del código provisto.

Como podemos ver por este breve resumen de la licencia, encaja en todos los sentidos con lo que nuestro grupo busca y pensamos es la correcta elección. Debemos apuntar aquí que, el proyecto base "Decide" que usamos, ya dispone de una licencia, esta es, "AGPLv3", una modificación ligera de "GPLv3" que simplemente añade un aspecto que no contemplaba la licencia base y que consiste en que si tu software desarrollado da un servicio online, también debes publicar su código fuente. En el resto, son exactamente la misma licencia. Por ello, decidimos que queremos mantenerla por lo anteriormente explicado y pasamos, a continuación, a resumir brevemente los puntos de mayor importancia de la misma, de la licencia seleccionada, "**GNU AGPLv3**":
1. **Permisos básicos**: todos los derechos de esta licencia están cedidos por los términos de "Copyright" del código fuente. Se permite modificar, ejecutar y distribuir aportaciones bajo la propia responsabilidad de uno mismo. La "relicenciación" no está permitida, la sección 9 la hace innecesaria.
2. **Protección de los derechos legales de los usuarios**: se prohíbe la limitación de la ejecución, descarga o modificación del código.
3. **Transmisión de copias literales**: se permite la distribución de copias literales del código fuente por cualquier medio, pudiendo pudiendo cobrar un importe o no por ello, ofreciendo el vendedor garantía o no.
4. **Transmisión de versiones modificadas**: el usuario puede distribuir trabajo o modificaciones del código, bajo las condiciones del punto 3 y bajo las siguientes condiciones: las modificaciones deben ser publicadas con una fecha de relevancia, debe indicar claramente que se encuentra bajo la presente licencia y si el trabajo posee interfaces de usuario, debe mostrar avisos legales apropiados que den a conocer estos hechos.
5. **Transmisión en formatos distintos a código**: las secciones 3 y 4 cubren la distribución de la obra en formato de código fuente, pero también debe recogerse los términos cuando el proyecto se distribuya dentro de un producto físico, quedando a responsabilidad del usuario.
6. **Condiciones adicionales**: el usuario puede añadir distintos aspectos a las copias que posea o distribuya, como garantías, avisos legales, limitación de los derechos publicitarios, prohibición de su uso por marcas comerciales o requerir indemnizaciones en caso de venta, sujetas al contrato de compraventa en cuestión.
7. **Conclusión**: no se debe propagar o modificar código a excepción de los términos expresados en esta licencia. Su no cumplimiento finaliza de forma automática los derechos del usuario bajo esta licencia.
8. **No necesidad de aceptación**: no es obligatorio aceptar esta licencia para recibir o ejecutar una copia del código, pero de forma implícita, haciendo esto, el usuario la acepta.
9. **Licencia automática de versiones derivadas**: toda aquella versión modificada o copia que venga de un proyecto con esta licencia, la tendrá aplicada de forma automática.