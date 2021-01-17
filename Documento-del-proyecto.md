## **1. Resumen ejecutivo**
El módulo presente, que se corresponde con la visualización del sistema de votación "Decide", proporciona diversas secciones, entre las que se encuentra la representación de los datos en forma de gráficos y tablas, mostrados de forma simple y funcional para que el usuario comprenda sin dificultad alguna todos los datos expuestos. Además, proporciona un sistema para compartir los resultados de las votaciones mediante "What'sApp", "Twitter", "Facebook" y un "bot" de "Telegram", adaptado para difundir la información con su círculo de conocidos; así como otras características, como el modo oscuro, los filtros de contenido, haciendo la web más interactiva. El sistema también provee de dos enlaces, uno en el pie de página para contactar con los desarrolladores vía correo electrónico y otro para obtener información sobre ellos mediante "GitHub".

## **1.1. Indicadores del proyecto**

|Miembro del equipo  | 	Horas  | Commits | LoC | Test  | Issues	| Incremento       |
| ------------------ | ------- |-------- | --- | ----- | ------ | ---------------  |
|Blasco Cuadrado, Reyes|78:15H      |25       |700   |7     |7      |Implementación de Bot en Telegram, Exportar resultados a PDF, Soporte generación de gráficas, Documentación|
|Cardenal Gamito, Pablo|61:54H      |24       |700   |11     |5	|Generación de gráficas generales, Documentación|
|Cornac Fisas, José María|53:16H      |17	 |700   |8     |5	|CSS+ HTML base + webresponsive + Modo nocturno, Exportar resultados a Excel, Documentación|
|Pradas Fernández, Vanessa|50:47H      |24  |700   |6     |5	|Generación de gráficas primarias, Documentación|
|Salado Asenjo, José|44:18H      |17	 |700   |7     |5	|CSS+ HTML base + webresponsive + Modo nocturno, Creación de vistas About Us y Contact Us, Documentación, Botones de compartir en redes sociales|
|Sola Espinosa, Fernando Luis|72:44H       |33	 |700   |7     |6	|Visualización de resultados y estadísticas, Cálculo de estadísticas en "Postprocesado" Documentación|
|TOTAL               |361:17H      |140      |4200  |46    |33     ||

Evidencias: 

* El reporte que justifica las horas dedicadas al proyecto por cada miembro se ha extraído de la herramienta "Clockify" que hemos usado y es el siguiente: ["Report" de "Clockify"](https://github.com/reyblacua/PruebaEgc/blob/main/Decide-Full-Guadalfeo-Visualizaci%C3%B3n-Clockify_Summary_Report_11_01_2020-01_18_2021.pdf)

* El miembro Fernando Luis Sola Espinosa tiene de un número de "commits" más elevado debido a la modificación de ficheros como "README.md" o las integraciones de código con otros equipos. Esto justifica que el mencionado miembro posea un mayor número de "commits". Aquí podemos ver los ["Pulse Insights"](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Visualizacion/pulse/monthly), aunque sólo mostrará un mes atrás y puede no mostrar todo el trabajo realizado.

* En cuanto a las líneas de código, se ha especificado una media aproximada de 700 líneas por miembro puesto que las herramientas de medición otorgadas por "GitHub" no han realizado un correcto seguimiento en dicho ámbito, como podemos ver en ["Colaborators Insights"](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Visualizacion/graphs/contributors).

* Los test implementados se pueden consultar en el archivo "test.py" del módulo de visualización: ["Visualizer tests"](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Visualizacion/blob/master/decide/visualizer/tests.py).

* Las incidencias registradas pueden ser fácilmente visibles en ["Listado de incidencias"](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Visualizacion/issues?q=label%3AIncidencia).

## **1.2. Integración con otros equipos**
Los equipos con los que nos hemos integrado son los siguientes:
* [Decide-Full-Guadalfeo-Autentificación](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Autentificacion)
* [Decide-Full-Guadalfeo-Cabina](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Cabina)
* [Decide-Full-Guadalfeo-Votaciones](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones)

El motivo de la integración con estos equipos específicos es el conocimiento previo de su forma de trabajo y calidad del mismo, así como las relaciones establecidas entre algunos de los miembros en años anteriores. A pesar de ser el grupo final de la cadena, lo que nos hacía depender de los datos generados en post-procesado, subsistema que no pertenece a ningún equipo, gracias a la comunicación establecida entre los distintos equipos, hemos conseguido realizar incrementos significativos requiriendo varios cambios a los subsistemas citados anteriormente.

La integración de los distintos subsistemas se realiza en un repositorio general dentro de la organización. Cada subsistema tiene una rama específica donde se han ido añadiendo cambios significativos. Una vez se ha concretado una fecha específica, los representantes de cada grupo se han reunido y, mediante "Pull-Request" han integrado el trabajo realizado en la rama develop para mitigar los posibles conflictos encontrados, y posteriormente en master.

## **2. Descripción del sistema (1.500 palabras aproximadamente)**
El presente proyecto, “Decide-Full-Guadalfeo” y, la parte que nos atañe, “visualización”, es un sistema de votaciones online orientado al mundo universitario, para facilitar las elecciones de delegados de los centros de enseñanza, los delegados de los distintos cursos de cada titulación y los candidatos a la delegación de alumnos. Se trata de un sistema de fin educativo y de aprendizaje, no nos hacemos responsables de su uso fuera de dicho ámbito. En primer lugar, se distinguirán dos tipos de votaciones que podrán generarse: por un lado, votaciones primarias dentro de candidaturas, es decir, dentro de cada suerte de “partido político educativo”, para la selección de su candidato a delegado de centro y de los distintos cursos y máster, dentro de un máximo de cuarenta personas; y, por otro lado, las votaciones de carácter general, donde participan todos los estudiantes convocados a las elecciones para que elijan a las personas que les representarán de entre los candidatos de las distintas candidaturas. Dentro de este último tipo de votación, los votantes deberán elegir a un delegado de centro, así como a los delegados de los distintos cursos y aquellos que conformarán la delegación de alumnos. Todo este proceso, tanto la concurrencia a las elecciones por parte de los candidatos, como la papeleta de votación de cada censado, estarán sujetos a una serie de restricciones que lo homogeneicen y normalicen.

Esta problemática se resuelve a través del “framework” de desarrollo de aplicaciones web en lenguaje “Python”, “Django”, que sigue el modelo “MVC” o “modelo-vista-controlador”, pero con distinto nombre de los componentes, “modelo-plantilla-vista”, pero de similar planteamiento. Cada uno de ellos tiene un cometido concreto: el modelo define los datos que se almacenan, el “template” o plantilla es, esencialmente, la página “HTML” que verá el usuario, y tomará los datos enviados por el “view” o controlador, el cual se encarga de gestionar la interacción entre los datos solicitados y los que se envían. Aparte de esto, cabe destacar la arquitectura que ofrece el “framework”, basada en “aplicaciones”, que vienen a ser módulos o subsistemas que conforman el proyecto en su totalidad y pueden interactuar entre ellos, manteniendo un nivel de aislamiento e independencia bastante alto. Este planteamiento puede ser utilizado u obviado y desarrollar la aplicación en un único módulo, pero en “Decide” se decidió apostar por él y se implementaron distintos subsistemas que colaboran para ofrecer una experiencia completa. De esta forma, cada uno de ellos puede utilizar distintos lenguajes en su “frontend”, se abre la opción de distribuir la carga de trabajo en distintas máquinas y se facilita la tarea de implementar nueva funcionalidad.

Una vez aclarada la arquitectura de “Django”, pasemos a explicar, brevemente, la función de cada uno de los subsistemas de “Decide”:
* **Autenticación**: módulo encargado de verificar la identidad del usuario que accede a la aplicación, así como permitir su registro en caso necesario. Además, permitirá la autenticación por otros medios, del estilo “Google”, “Facebook”...
* **Censo**: es el subsistema encargado de permitir o restringir el acceso a una votación concreta a los usuarios del sistema. 
* **Cabina de votación**: se encarga de permitir a los usuarios depositar su voto en la opción que consideren, mostrando una interfaz con todas las preguntas de la votación y sus candidatos a seleccionar. Además, implementa distintas restricciones según el tipo de proceso electoral del que se trate, indicando al usuario las acciones que no están permitidas.
* **Votaciones**: es el subsistema central del proyecto, pues todo el flujo de información pasa o le repercute de alguna forma. En él se definen los tipos existentes de votaciones, primarias o generales, y las preguntas de cada una de ellas, como se ha explicado anteriormente.
* **Almacenamiento de votos**: se trata del módulo que guarda los votos de los electores de forma encriptada para garantizar su secreto en todo momento.
* **Recuento o “mixnet”**: se encarga de garantizar la seguridad e integridad de los datos cuando se realiza el recuento de los votos, es decir, los mezcla, anonimiza, desligándolos de los electores y procede a su conteo.
* **“Post-procesado”**: tiene la tarea de tratar los datos del recuento de votos, generando información de valor para el usuario final.
* **Visualización**: se trata del subsistema que nos ocupa, y que permitirá mostrar los resultados finales de todo el proceso de la forma más clara, sencilla, comprensible y rica posible. Además, ofrecerá algunas funcionalidades complementarias que añaden valor a la visualización de los datos.

Una vez dadas estas pinceladas sobre el sistema, pasamos a enumerar los incrementos de funcionalidad implementados en nuestro módulo, “Visualización”:
 1. **Visualización de los resultados de la votación**: se ha implementado un “script” que muestre, en forma de tabla para facilitar su comprensión, el número de votos de cada uno de los candidatos de cada proceso, así como las distribuciones por sexo y curso de sus electores y la edad media de los mismos.
 2. **Visualización de estadísticas**: también se muestran varias tablas que contienen informaciones porcentuales y estadísticas del proceso electoral, complementando la visión que ofrecen los resultados simples. Entre los datos incluidos, encontramos porcentajes de abstención, tanto generales como por sexo; media de edad de los electores, porcentajes de votos recibidos por cada candidato, etcétera.
 3. **Generación de gráficas**: además de valores numéricos, porcentuales y estadísticos, se ofrece un conjunto de gráficas que aportan una visión transparente e ilustrativa de los resultados. Entre las gráficas generadas, se encuentran aquellas de barras que muestran los votos obtenidos por los candidatos o la media de edad de sus electores, u otras de sectores, que clasifican por el sexo de los votantes o sus cursos académicos.
 4. **Modo claro/oscuro**: se trata de una “Feature” muy extendida a día de hoy en las aplicaciones web y móvil, y añade un plus de personalización a la experiencia del usuario.
 5. **Exportación de los resultados, estadísticas y gráficas a “PDF”**: se ha añadido la opción de, mediante un botón, poder descargar toda la información mostrada en la vista en un archivo “PDF” directamente al dispositivo del usuario.
 6. **Exportación de los resultados y estadísticas a “Excel”**: de igual forma que se pueden exportar en formato “PDF”, se da la opción de guardarlos en el formato del exitoso procesador de hojas de cálculo de “Microsoft”, permitiendo también, la manipulación posterior de los datos por cualquier usuario que lo desee.
 7. **Vistas de “Contact Us” y “About Us”**: se han implementado las típicas, pero necesarias, páginas que muestran la información de la entidad desarrolladora del sistema y los datos de contacto con la misma.
 8. **“Bot” de “Telegram”**: se trata de un “chatbot” de la red social “Telegram” que permite compartir los resultados de una votación a un chat específico. Además, el mensaje que el “bot” envía con los resultados, permite compartirlos, a su vez, por otros medios.
 9. **Botones para compartir por redes sociales**: de forma conjunta al “bot” de “Telegram”, se han incluido botones que permitan compartir los resultados en distintas redes sociales.
 10. **Traducción de la vista al idioma inglés**: se ha implementado la posibilidad de traducir los menús y mensajes mostrados al idioma anglosajón a petición del usuario a través del clic en un botón. Podrá volver, lógicamente, a visualizar la página en español si lo desea.
 11. **“Web-responsiveness”**: se trata de la capacidad de la página de visualización de resultados de adaptarse al dispositivo en que se muestra, reorganizando los componentes para su correcta visualización según sus características.

Por último, comentaremos la integración de nuestro módulo con el resto de subsistemas y las adaptaciones que han sido necesario realizar. Nuestro grupo se ha integrado con el resto de forma general, en cuanto a aspectos genéricos del proyecto y, sobre todo, con el equipo de “Decide-Full-Guadalfeo-Votación”, puesto que ellos han trabajado, entre otras cosas, en el proceso de recuento de los resultados, el cual es la fase previa del flujo de información en el sistema antes de mostrar los resultados. Entonces, en base a esto, se definió una “API” entre el módulo de “mixnet” o recuento y el módulo de “post-procesado”, de forma que el primero ofreciera los datos de la votación tal y como definimos, y nuestro equipo trabajó en la recogida de los datos en el módulo vecino “post-procesado”, para, tratarlos y generar información adicional como las estadísticas del proceso electoral, y enviarla, finalmente, junto al resto de información, al módulo de “visualización” para ser mostrada.


## **3. Visión global del proceso de desarrollo (1.500 palabras aproximadamente)**
A la hora de abordar el desarrollo del proyecto debemos diferenciar las diferentes fases que hemos seguido según el acuerdo de planificación que se elaboró de primera instancia. Para definir este proceso vamos a dividirlo en las diferentes etapas de las que se compone, explicando cada una de ellas y a su vez enlazándolas con la solución tecnológica utilizada para las mismas. 

* Reuniones: Al comienzo del desarrollo del proyecto se plantean diferentes reuniones dónde se decidirán cuáles serán los incrementos que van a desarrollarse y la división de los mismos en tareas a ser asignadas a los diferentes miembros del equipo. Estas reuniones son de vital importancia, ya que todos los miembros deben asistir para ponerse de acuerdo en qué cosas serán posibles de realizar y cuáles no, dependiendo del tiempo y de los recursos disponibles. Estas reuniones se han llevado a cabo de forma virtual debido a la situación de pandemia actual, haciendo uso de dos herramientas de comunicación: Discord. Para más información de estas reuniones se puede consultar el Diario del equipo, situado en la wiki del repositorio, dónde podrán ver con mayor precisión las decisiones que se tomaron. Además a lo largo del desarrollo del proyecto se han hecho reuniones periódicas para asegurar el correcto desarrollo, asegurar la calidad del producto y que se cumplan con los plazos establecidos. 

* Creación de las Issues: Una vez decididos los incrementos a realizar, se llevará a cabo la creación de los mismos en el repositorio de GitHub asociado al equipo de trabajo. Para ello se dispone de una plantilla generada de forma conjunta por el grupo, para que todas las tareas estén estructuradas de la misma manera y sea más fácil su entendimiento. La plantilla consta de la siguiente información: Se deberá introducir un título que resuma bien la tarea a realizar. De igual manera será necesaria una descripción breve sobre la tarea que se va a llevar a cabo. De manera opcional podrá seleccionar las herramientas que van a necesitar para el desarrollo de la tarea, así como cualquier información adicional que pueda ser de ayuda. El prototipo de una tarea será: "TASK-XX:Nombre del task". 

* Creación de ramas: Una vez las tareas ya estén creadas y asignadas se procederá a trabajar individualmente en cada tarea. Cada miembro del equipo creará su propia rama dependiendo la funcionalidad en la que esté trabajando en cada momento. El nombre de la task será "TASK-XX:Nombre del desarrollador" donde TASK-XX es el numero de la task asociada a esa rama. Esto es muy útil ya que protege al proyecto frente a posibles errores durante el desarrollo, y al estar divididos por funcionalidades facilita a los miembros del equipo el poder acceder a cualquier rama en caso de necesitar una parte del código en concreto. Una vez creada la rama y se empiece a trabajar en la tarea, se deberá cambiar el estado de la tarea mediante zenhub, ya que esta pasará de ser “nueva” a estar “en progreso”.  De igual manera, toda la información acerca de estas tareas se puede ver en gestión de incidencias. Se creará una rama a partir de master llamada develop, de la cual se sacaran todas las ramas sobre las que se trabajaran, una vez que todas las ramas estén mergeadas en develop y esta funcione correctamente se procederá a realizar un merge en master, y el proyecto será finalizado en ese momento 

* Desarrollo de la funcionalidad: Una vez la rama ya esté activa, cada miembro trabajará individualmente en su rama desarrollando la funcionalidad correspondiente. Algo importante en esta fase del proceso serán los commits, es decir, las diferentes subidas que se van realizando a la rama para tener el código en el repositorio. Siguiendo el manual de buenas prácticas, los commits son una parte muy importante, ya que según cómo se realicen estos, será más fácil o más complejo entender que se está aportando con cada subida. Es por ello que también consideramos crear una plantilla para los commits, que consta de lo siguiente: "TASK-XX:Nombre del task – Nombre del usuario- Tipo", donde el tipo de la tarea podrá ser: Prueba, correcciones, funcionalidad o estilo. Además se le añadirá una descripción donde se detalle concretamente en que consiste el commit. 

* Pull-request: Una vez finalizado todo el trabajo y completada la tarea en la rama, se deberá solicitar un pull-request para realizar un merge entre la rama de desarrollo y la rama develop. Una vez la pull-request sea solicitada, un miembro del equipo deberá unirse al desarrollador de la rama para revisar que el pull request y el merge se hacen de manera correcta y que la funcionalidad desarrollada sea correcta. En caso de que algún miembro encuentre un error en la subida a develop, se deberá proceder a la gestión de errores, creando una y asignándola a otro miembro del equipo. 
Travis: Una vez se haya hecho el merge a develop, gracias a la herramienta Travis que tenemos configurada para que se active cada vez que se realice un merge a develop, se realizará un análisis para comprobar la seguridad de la subida que se acaba de realizar. Travis-CI es un sistema de Integración Continua, gratuita para proyectos Open Source y de pago para proyectos privados. Se integra sin problemas con GitHub y automáticamente ejecuta el pipeline definido en cada push o pull requests. Testea y buildea aplicaciones escritas en Ruby, Node, Objective-C, Go, Java, C# y F#, entre otras (que corran en Linux). En nuestro caso, Travis lanzará todos los tests de los que se disponga y seguidamente se volverán a lanzar realizando un coverage de toda la aplicación. Si esto no desencadena ningún error, Travis avisará a Codacy y a Heroku, que seguirán con el proceso. 

* Codacy: Se trata de una herramienta que nos proporciona una plataforma de análisis automatizado de código, capaz de integrarse con múltiples repositorios y servicios como GitHub, Bitbucket, Slack o Jira, de forma que no solo nos permite ver la calidad de nuestros proyectos sino gestionar desde un único lugar las tareas a realizar para mejorar o solucionar incidencias detectadas por la herramienta. Codacy realizará un informe completo de la aplicación, analizando los resultados obtenidos. Esto es de gran utilidad, ya que podremos analizar la calidad de nuestro código junto con mucha más información como commits, lineas de código, etc. 

* Heroku: Se trata de una plataforma como servicio de computación en la nube que soporta distintos lenguajes de programación. Ésta nos ofrece servicios de servidores y redes administrados por Heroku, donde se pueden alojar aplicaciones de diferentes lenguajes de programación como Python, Java, PHP y más. Tras el análisis de Travis, si todo ha funcionado correctamente, la aplicación será desplegada a través de Heroku y podremos acceder a ella para completar así el proceso de desarrollo. 

 

## **4. Entorno de desarrollo (800 palabras aproximadamente)**
A la hora de crear código fuente, muchas veces necesitamos un buen editor para escribir nuestro código, un compilador a mano o interprete según corresponda a nuestro lenguaje de programación y una conexión a su base de datos fácil y rápida si es que utilizamos.

Cuatro de los miembros hemos utilizado una máquina virtual con el sistema Ubuntu 20.4 Server desplegada en VirtualBox y un cliente SSH llamado PuTTY, con una carpeta compartida entre el sistema anfitrión y la maquina virtual. En cuanto al otro miembro, éste cuenta con una partición con el sistema Ubuntu 20.04.

Primero se explicará lo necesario para preparar el entorno de desarrollo en una máquina virtual.

Preparación del entorno

En primer lugar se necesita instalar una versión actualizada del programa VirtualBox, el cual se puede obtener en el siguiente enlace: https://www.virtualbox.org/wiki/Downloads

Lo siguiente sera instalar el sistema operativo antes mencionado, Ubuntu 20.04 Server,cuyo enlace es: https://ubuntu.com/download/server

Una vez instalada y desplegada la máquina se instalará un cliente SSH, en este caso se utilizará PuTTY el cual se podrá obtener aquí: https://www.putty.org/. Ya instalado el programa antes de arrancarlo debemos configurar una apertura entre la máquina virtual y la anfitriona, para ello abriremos la configuración de puertos de la máquina virtual y colocaremos lo siguiente:

Para el SSH se indica el puerto 22 en la máquina y el 2223 en el anfitrión. Para el despliegue de la aplicación decide se empleará el puerto 8000 en ambos sistemas.

A parte de estas configuraciones en la máquina virtual se deberá configurar en PuTTY lo siguiente:

Host: localhost Port: 2223

Ya conectado se nos pedirá el usuario y contraseña de nuestro sistema, una vez aceptada está listo para utilizarse.

Muchas veces necesitamos escoger para nuestro lenguaje un Entorno de Desarrollo Integrado (IDE).

Un entorno de desarrollo integrado o en inglés Integrated Development Environment (IDE) es un programa compuesto por un conjunto de herramientas para un programador.   Los IDEs proveen un marco de trabajo amigable para la mayoría de los lenguajes de programación. En algunos lenguajes, un IDE puede funcionar como un sistema en tiempo de ejecución, en donde se permite utilizar el lenguaje de programación en forma interactiva, sin necesidad del trabajo orientado a archivos de texto.

En Decide-visualización, hemos dedicado un breve espacio de tiempo a dedicir cuál entorno de desarrollo íbamos a utilizar. Esto es debido a que preferimos utilizar entre todos uno mismo, por si se producía cualquier tipo de problema, saber resolverlo, además de poder usar pluggins que nos ayuden a todos.

Teníamos una opción clara, Visual Studio Code, la cual todos ya conociamos y habímos usado antes. No solo su familiaridad nos daba una ventaja si noq ue haciendo un estudio de otros posibles IDEs vimos que Visual Studio era la que, de forma gratuita, poseí al amayor cantidad de pluggins y las mayores facilidades para usar github.

Visual Studio es un editor de código fuente desarrollado por Microsoft para Windows, Linux y macOS. Este es bastante famoso en nuestro entorno y se usa muchas veces para desarrollar código tanto en el entorno profesional como el nuestro propio en la escuela de informática. Además Visual Studio posee una gran comunidad que no para de incorporar diariamente pluggins que ayudan al desarrollador a programar de la forma mas cómoda.

Finalmente, nos decantamos por Visual Studio Code porque ofrecía una visión rápida y simple de los cambios que se hacían en los archivos de cara al uso de Github y sus correspondientes commits, pull request, etc. Esto nos ha facilitado mucho la comprobación de posibles conflictos y problemas con relación a lo encontrado en la rama “master”. Además, Visual Studio nos permitía que, una vez cambiada la rama de git en la que nos encontrábamos, se actualizasen rápidamente todos los archivos a los encontrados en esta nueva rama. Al mismo tiempo también nos permitía directamente desde el IDE anular alguno de los cambios para que no se añadieran al commit que fuéramos a realizar y de esta forma nos librarnos de algunos errores entre los archivos que van a ser subidos a github.

Gracias al uso de un IDE tenemos un editor de código fuente con herramientas de construcción automática y también herramientas para la depuración que nos pueden ser muy útiles para detectar errores en el código que el equipo desarrolle y su fácil arreglo. Estas herramientas en concreto han sido muy utilizadas por todos los integrantes del grupo y nos han ayudado a arreglar muchos de los problemas encontrados.

Es por ello, que el equipo empezó a utilizar Visual Studio Code como entorno de desarrollo. Para instalarlo, Descargamos desde la página oficial de Visual Studio el archivo ejecutable que instala el IDE para instalarlo en nuestros dispositivos, en nuestro caso todos usamos Windows. Antes de continuar, es necesario realizar una serie de pasos para poder utilizar Visual Studio y posteriormente desarrollar Decide en él:

    Tener acceso al repositorio de GitHub del equipo
    Clonar este repositorio en nuestro equipo en la carpeta compartida con la maquina virtual de ubuntu.
    Abrir, ahora sí, Visual Studio Code.
    Finalmente, para abrir la carpeta que contiene el proyecto y empezar a trabajar, seguimos la siguiente ruta: File > Open Folder…
    Ya estamos utilzando el proyecto de Decide. Para nuestro módulo, visualización, nos centraremos en el archivo visualizer.html, que está en la siguiente ruta: decide > visualizer > templates > visualizer > visualizer.html

Para trabajar en Decide, hemos utilizado los lenguajes de programación acordes a la visualización del proyecto, tales como HTML5, JavaScript, jQuery y Python. Para la exportación del pdf, hemos utilizado la librería de jsPDF. Luego, para la exportación de Excel, hemos utilizado un par de métodos hechos con Python. Para la creación de las gráficas de barras y de sectores hemos utilizado la librería de morris.js.

## **5. Gestión de incidencias (1.500 palabras aproximadamente)**

Para la gestión de todo lo relacionado con las tareas de incremento y las incidencias hacemos uso de la herramienta "Zenhub", asociada al propio repositorio de "GitHub", y lo hacemos en base a unas plantillas definidas para cada una de ellas.

Primero procederemos a definir la plantilla para las tareas de incremento, las cuales pueden ser creadas por cualquier miembro del equipo de desarrollo siempre y cuando se rellenen los campos que en la plantilla básica vienen especificados, además de dar previo aviso de la creación de la misma al equipo de desarrollo usando otros medios de comunicación como pueden ser "Discord" o "Whatsapp". Dicha plantilla contendrá los siguientes campos:

* Título: El nombre que se le dará a la tarea. Deberá ser breve y contar con la suficiente información para que no se complique el reconocer la finalidad de dicha tarea. Usará una nomenclatura como lo siguiente (Task-XX: Título) donde las "X" indican el número de tarea que registra automáticamente la herramienta "Zenhub".
* Descripción: Uno o dos párrafos de texto breve que complementen al título. Su finalidad es la de aclarar con un mayor grado de exactitud lo mencionado en el título, aportando así una información extra necesaria para aquel miembro que vaya a realizar la tarea.
* Fecha: La fecha en la que ha sido abierta la tarea, siguiendo el siguiente formato ‘dd/mm/yyyy’.
* Prioridad: Indica la importancia de solventar dicha tarea. Si esta tiene relación con muchos otros módulos y por tanto se vuelve bloqueante para el resto de tareas y puede categorizarse como prioridad alta, mientras que cuanto menor sea la dependencia y menor importancia tenga, menor será su prioridad.
* Miembro del equipo que realizará la tarea: Se nombrará a aquella persona que realizará la misma, para así poder contactar directamente con dicho miembro y así obtener más información sobre como llevó a cabo el desarrollo de la tarea en cuestión.
* Etiqueta: Se indicará a que tipo pertenece la tarea con fin de clasificarlas y poder localizarla con mayor facilidad. Estas etiquetas pueden ser:
> * Documentación: Se hará uso de esta etiqueta siempre y cuando la tarea conlleve completar partes de la documentación existente en la Wiki del proyecto.
> * Pruebas: Se hará uso de esta etiqueta siempre y cuando la tarea trate del desarrollo de pruebas para validar y verificar el sistema y sus incrementos funcionales.
> * Por defecto se entiende que si la tarea no contiene ninguna de las dos anteriores etiquetas, dicha será entendida como una tarea de desarrollo de funcionalidad.
> * Prioridad (Alta,Media,Baja): Se hará uso de estas etiquetas en todas las tareas, variará la etiqueta según el nivel de importancia y dependencias que tenga dicha tarea.
> * Épica: Se hará uso de esta etiqueta en caso de que la tarea esté conformada por un grupo de subtareas más pequeñas.

![TareaDetailed](https://github.com/reyblacua/PruebaEgc/blob/main/TareaDetailed.png)

Una incidencia será abierta una vez se detecte algún tipo de fallo, mejora realizable o asunto que deba ser atendido en alguno de los subsistemas tanto propio como adyacentes al del propio equipo de desarrollo, esta puede deberse a fallos que afecten a la experiencia del usuario final, así como también existe la posibilidad de que el fallo afecte a algún equipo de desarrollo y su respectivo subsistema.

La incidencia solo puede ser creada por nuestro equipo de desarrollo en nuestro repositorio exclusivo de "Zenhub" y deberá contar entre otras cosas con una descripción breve del problema, además de información básica como la fecha, la persona o equipo de desarrollo que ha detectado dicha incidencia y quienes son los afectados. La plantilla que será usada para gestionar estas incidencias deberá contar con los siguientes datos:

* Título: El nombre que se le dará a la tarea. Deberá ser breve y contar con la suficiente información para que no se complique el reconocer la finalidad de dicha tarea. Usará una nomenclatura como lo siguiente (Task-XX: Título) donde las "X" indican el número de incidencia que registra automáticamente la herramienta "Zenhub".
* Descripción: Uno o dos párrafos de texto breve que complementen al título. Su finalidad es la de aclarar con un mayor grado de exactitud lo mencionado en el título, aportando así una información extra necesaria para aquel miembro que vaya a solventar la incidencia o desee obtener más detalles sobre la misma.
* Fecha: La fecha en la que ha sido abierta la incidencia, siguiendo el siguiente formato ‘dd/mm/yyyy’.
* Prioridad: Indica la importancia de solventar dicha incidencia. Si esta tiene relación con muchos otros módulos (en el caso del código, dependencias; en caso de documentación, referencias), la existencia de dicha puedo generar mayor peligro por lo que la prioridad para su corrección será por ende más alta.
* Miembro o equipo de desarrollo que registra la incidencia: Se nombrará el miembro o el equipo de desarrollo que ha registrado la incidencia dentro de la herramienta "Zenhub", con el fin de poner en conocimiento sobre el problema que presenta el sistema.
* Que subsistema se ve afectado por la incidencia (Opcional): El módulo del sistema que se ve afectado por el error.
* Equipo de desarrollo encargado de resolver la incidencia (Opcional): Se nombrará a la persona que ha solventado la incidencia. Sera su responsabilidad que dicha haya sido solventada o no, sin provocar otros fallos. La asignación le corresponderá al equipo de desarrollo encargado de solucionar el error.
* Etiqueta: Se indicará a que tipo pertenece la incidencia con fin de clasificarlas y poder localizarla con mayor facilidad. Estas etiquetas pueden ser:
> * Deficiencia: Si la incidencia es producida por algún elemento importante del código que cause su mal funcionamiento en el sistema o dejándolo imperfecto.
> * Interna: Si la incidencia es registrada por un miembro del Equipo de Desarrollo encargado del subsistema que presenta errores, y además no afecta al resto de subsistemas de manera directa.
> * Externa: Si la incidencia es registrada por un miembro de un Equipo de Desarrollo ajeno al subsistema que presenta errores, y además estos afectan al resto de subsistemas de forma directa.
* Detonante: Donde se indicará exhaustivamente cada uno de los pasos y acciones a seguir para obtener dicho error.
* Resultado esperado: Se explicará en un número limitado de líneas lo que esperamos que el sistema nos devuelva de haber seguido los pasos mencionados en el detonante.
* Posibles soluciones (Opcional): Se explicará en unas breves líneas, alguna posible solución para la incidencia registrada en el sistema, de manera que se facilite la compresión y complejidad del problema para el resto de miembros del equipo de desarrollo.
* Versión navegador (Opcional): Se indicará el nombre del navegador con el cual se estará accediendo a la página, así como la versión respectiva de la cual se está haciendo uso, para evitar incompatibilidades a la hora de tratar de resolver la incidencia.
* Apuntes adicionales: Fragmentos de texto opcionales donde se podrá añadir información adicional sobre la incidencia en cuestión. No es de uso obligatorio, pero es el encargado de corregir dicha deficiencia el que decidirá si agregar o no información que el vea relevante aportar, tales como el tipo de arreglo que solucionó el contratiempo o por qué razón escogió ese de entre otras posibles opciones.

Finalmente se realizaría el "commit" con la solución aplicada para dicho error y que posteriormente el resto del equipo de desarrollo pueda ver que ya se ha solventado y cómo. También será útil para comprender fácilmente el problema en si sin haberle dedicado un exhaustivo estudio a esta puesto que solo se necesitará de una lectura de todo para su comprensión.

Cabe mencionar que, en nuestro caso específico, las incidencias serán dadas de altas en el repositorio de nuestro propio subsistema (subsistema afectado), de manera que se notificará al equipo encargado de resolver el error mediante otras vías como pueden ser "Discord", "Whatsapp" o llamadas de teléfono en el caso de que se trate de otro equipo del grupo.

![IncidenciaInternaDetailed](https://github.com/reyblacua/PruebaEgc/blob/main/IncidenciaInternaDetailed.png)

![IncidenciaExternaDetailed](https://github.com/reyblacua/PruebaEgc/blob/main/IncidenciaExternaDetailed.png)

En cuanto a los distintos estados por los que pasan las tareas e incidencias, estos vienen definidos por defecto en el tablero de la herramienta "Zenhub". Cada vez que se crea alguna de las ya mencionadas anteriormente estas se colocarán automaticamente en la "pool" de "New Issues"(Nuevas tareas), después procederemos a moverlas manualmente hasta la "pool" de "Product Backlog" donde permanecerán hasta que se identifique el "Milestone" al que pertenecen, si estas corresponde al "Milestone" actual, serán desplazadas a la "pool" de "Sprint Backlog" en la cuál esperaran a ser movidas a "In Progress" en cuanto se haya empezado a realizar lo estipulados en ellas. Por último, cuando tanto la tarea como la incidencia hayan sido terminadas se moverán "Done", donde el resto de compañeros comprobarán que cumplen con todo lo estipulado en el concepto de hecho, para cerrarlas en la "pool" de "Closed".


## **6. Gestión del código fuente (1.500 palabras aproximadamente)**
A la hora de crear una rama en el repositorio propio del subsistema “Decide-Full-Guadalfeo-Visualización”, se deberán tener en cuenta las siguientes indicaciones:
* El usuario que desea crear una rama deberá cerciorarse de la tarea que va a realizar en ese momento, y nombrar la misma como tal, es decir, si Pedro tiene que realizar la tarea “Task-024” entonces su rama para la realización de dicho incremento debe ser Task-024-Pedro, incluyendo su nombre en el nombramiento de la misma.

**Plantilla de nombramiento de ramas: Task-XX-“Nombre”**
* El usuario debe crear la nueva rama a partir de la ya existente “develop”. No se permite la creación a partir de la rama master, releases o de otra rama correspondiente a alguna tarea ya designada.

![Nombramiento de ramas](https://github.com/reyblacua/PruebaEgc/blob/main/Nombramiento%20de%20ramas.PNG)

Una vez se ha completado la tarea designada en la rama correspondiente, el usuario deberá realizar un “pull” desde develop hacia la rama de la tarea y posteriormente se hará el “commit”. El “pull” se realizará para evitar posibles fallos a la hora de subir cambios o mergear posteriormente. La plantilla comprendida para esta acción es la siguiente:

**“TASK-XX:’Nombre de la task’-‘Nombre del usuario/persona’-‘Tipo’”**
* TASK-XX: Se debe especificar el número de la tarea, la cual también se ha especificado en la creación de la rama.
* Nombre de la task: Se trata del nombre que se le ha dado en ZenHub, el cual resume el objetivo o incremento que se consigue al realizar dicha tarea.
* Nombre del usuario/persona: Se deberá especificar el nombre de la persona que ha realizado la tarea o incremento, o el usuario en el caso de la existencia nombres comunes o parecidos entre los miembros del grupo.
* Tipo: Se corresponde con el tipo de tarea. Dentro de este diferenciamos entre los siguientes: 
> * Prueba: Realización de pruebas dentro del sistema
> * Correcciones: Arreglos y mejoras del código desarrollado o ya existente.
> * Estilo: Mejoras visuales en las vistas realizadas o ya existentes.
> * Funcionalidad: Toda tarea que suponga un incremento y no se encuentre reflejada en uno de los tipos mencionados anteriormente.

![Commits](https://github.com/reyblacua/PruebaEgc/blob/main/commits.PNG)

Para terminar el proceso, al realizar el “commit”, los cambios se verán reflejados en la rama correspondiente a la tarea, pero no en develop, por lo que deberemos realizar un “merge”. Para poder “mergear” la persona que desee realizar la acción, deberá informar al resto de miembros sobre ello y, al menos un componente del grupo, tendrá que supervisarle para evitar posibles errores.
Una vez se encuentren ambos o varios miembros en llamada, se realizará un “Pull-Request” y se “mergeará” la rama de la tarea en la develop, dejando el texto especificado en el “commit” como el texto que se mostrará posteriormente al entrar en la rama develop, mostrando así una visión general de todos los cambios realizados y quiénes se han encargado de los mismos. 

![Develop con commits](https://github.com/reyblacua/PruebaEgc/blob/main/develop%20commits.PNG)

Por otro lado, el proyecto general está compuesto por 4 subsistemas los cuales han formado una organización en GitHub con el nombre “Decide-Full-Guadalfeo.” Dentro de esta, se han creado 4 repositorios correspondientes a cada uno de los subsistemas elegidos y uno general donde se incluirán los cambios de todos los grupos y poder obtener aquellos recursos necesarios para algunos subsistemas que deben proporcionarlos otros.
Los cambios que necesiten ir al repositorio general, deberán ser subidos por alguno de los representantes de un grupo y debe notificar el cambio realizado por medios de comunicación, como “Discord” o “WhatsApp”. Después de dicha notificación, los representantes del grupo deben realizar un “pull” a la rama “master” del repositorio individual del subsistema para obtener dichos cambios y mantener el repositorio lo más actualizado posible en todo momento.

Posteriormente se deberá realizar la misma acción, pero esta vez desde la rama “master” a “develop” del repositorio propio del subsistema, pudiendo los miembros así, trabajar con la última versión conocida del proyecto global.

Respecto a la gestión de nuestro subsistema, el equipo ha basado su flujo de trabajo del proyecto en GitFlow. Para la organización del trabajo, se dispondrá de las siguientes ramas indispensables para la correcta realización del proyecto:

* “Master”: Se trata de la rama principal y en la que se encontrará la versión más actualizada en cuanto al contenido general del proyecto completo, ya que, como se ha explicado anteriormente, los cambios realizados en el repositorio general de la organización se deberán “mergear” en la master del subsistema y posteriormente a “Develop”. Además, al final de cada sprint se añadirán los incrementos producidos a lo largo del mismo que se encuentran en “Develop”.
* “Develop”: se trata de la rama en la que se van introduciendo las nuevas funcionalidades (“features”), tareas o incrementos finalizados hasta el momento. Dicho código conformará la siguiente versión planificada del proyecto, como se ha comentado antes.
* Ramas de tareas: Como se ha comentado con anterioridad, se deberá crear una rama por cada tarea que se vaya a realizar. Estas deben partir de la rama “Develop”, nunca desde “Master” o cualquier otra rama ya creada. El nombramiento de las mismas viene definida al principio del presente apartado. Tras la finalización de las mismas, se deberán incluir los cambios en “Develop” y borrar la rama previa correspondiente a la tarea.
* Release: Rama destinada a la preparación y despliegue de los incrementos realizados a lo largo del “sprint”. Esta rama deberá obtener dichos cambios de “Master”, donde se habrán “mergeado” previamente desde “Develop”. Para cada “Release” que se realice, se deberá crear una “Release” dentro del mismo GitHub, siguiendo la política de versionado que describimos a continuación.

![GitFlow](https://github.com/reyblacua/PruebaEgc/blob/main/gitflow.PNG)

Para finalizar y referente a la política de versionado que se va a emplear, la siguiente nomenclatura, XX.YY.ZZ, se corresponde con la utilizada para las “releases” que surjan al finalizar cada sprint.  Estas siglas se corresponden con los siguientes conceptos:
* XX: Se corresponde con cambios que afecten a funcionalidades completas del sistema.
* YY: Aquellos cambios o incrementos que afecten de menos manera a las funcionalidades del sistema.
* ZZ: Correcciones de fallos, los conocidos “bugs” o cualquier cambio menor que no afecte a la puesta en producción del proyecto.


## **7. Gestión de la construcción e integración continua**
El proceso de construcción, integración continua del software es aquel encargado de definir qué tareas y trabajos deben llevarse a cabo a lo largo del desarrollo de un producto software para ensamblar y unir sus distintos componentes, de forma que, compongan un todo funcional y cumpla las expectativas que se pusieron en él. En los siguientes párrafos detallaremos todos sus aspectos con detenimiento, pero, en primer lugar, debemos hacer una distinción entre la integración continua a nivel de grupo de trabajo, es decir, el grupo conformado por los cuatro equipos de “Decide-Full-Guadalfeo”, que será un proceso de integración del software desarrollado por varios equipos que cooperamos para entregar un sistema completo. Por otro lado, tenemos el proceso de integración continua que nos atañe a cada uno de los equipos de forma individual, concretamente, a nosotros, el desarrollo del módulo de “Visualización” del sistema “Decide”, de forma que se combine de forma correcta con el resto de ellos, comprobando esto, de forma periódica y con el mayor nivel de automatización posible.
En primer lugar, trataremos el aspecto de la “construcción”, entendido como aquella transformación del código fuente implementado y sus partes a través de su compilación. En este proceso se distinguen tres aspectos remarcables:
* **Gestión de dependencias**: es aquella tarea de controlar las librerías, módulos y tecnologías en que nuestro proyecto o código se basa. En organizaciones y empresas, habitualmente disponen de repositorios propios que se encargan de esta labor, conocidos como repositorios de artefactos. En ellos, también se alojan las distintas versiones ejecutables que se generan de nuestro código. En el caso de nuestro proyecto, carecemos de repositorio de artefactos, y no usamos ningún sistema de gestión de dependencias más allá de delegar esta tarea en un fichero de “requirements” que recoge aquellas dependencias “Python” que deben ser instaladas antes de utilizar el proyecto y son necesarias para su ejecución. Para ello, se utiliza la herramienta “pip”, provista por “Python”, que se trata de un sistema de gestión de paquetes software para dicho lenguaje [(PIP)](https://pypi.org/project/pip/). A través de él, podemos instalar todos los paquetes necesarios para correr “Decide”, y que se encuentran alojados en el repositorio remoto ["Python Package Index (PyPI)"](https://pypi.org/).
* **Empaquetado**: Se trata de la tarea de compilar el código, de construirlo, cada vez que se realiza algún incremento en la funcionalidad. En el caso que nos ocupa, trabajamos sobre un proyecto “Django” que no necesita de ningún tipo de compilación previa a su ejecución, por tanto, es en dicho momento, cuando puede arrojar errores de importancia que impidan su funcionamiento. Esta comprobación de correcto funcionamiento del sistema y descarte de errores mayores, se realiza de dos formas: por un lado, localmente, cuando cada uno de los componentes del equipo descargamos una versión del código, bien para probarla, bien para trabajar en ella, y lanzamos el proyecto; por otro lado, mediante la ayuda de un servidor de compilación y pruebas, concretamente, el que usamos nosotros, “TravisCI”. Esta herramienta se encargará, cada vez que se realice un “commit”, “merge”, “pull” o alguna acción “git”, de descargar la versión en cuestión en una máquina virtual remota, instalar las dependencias, configurar el entorno y lanzar el proyecto y sus pruebas, de forma que nos indique, posteriormente, si todo se ha realizado de forma satisfactoria o ha habido alguna incidencia que deba ser atendida. Se darán más detalles del uso de “TravisCI” unos párrafos más abajo, cuando tratemos el tema de la “arquitectura del sistema de integración continua”.
* **Versionado de los resultados**: Se trata de aquella nomenclatura seleccionada para nombrar las distintas versiones finales que se vayan generando de nuestro producto. Son comunes aquellas basadas en “secuencias”, que tratan de varias cifras separadas por puntos, que indican la versión, y van aumentando según la importancia del cambio que ha habido; y aquellas basadas en la propia fecha de liberación del producto. En nuestro caso, nos decantamos por una política de versionado “basada en secuencias”, tal y como se detalla en la última parte de la sección “8. Gestión del código fuente” de este mismo documento.

En segundo lugar, debemos tratar el aspecto de la “integración”, es decir, aquel proceso de combinación de dos o más unidades de software, usualmente, subconjuntos del total del producto. Según la periodicidad o número de veces a lo largo del desarrollo de un proyecto que se lleve a cabo esta tarea de integración del código, podemos distinguir dos acercamientos a este proceso:
* **Integración por fases o “big bang”**: es aquella técnica de integración que aboga por que se desarrolle cada unidad de código o subsistema por separado en cada una de las fases del desarrollo, y se combinen al final de las mismas. Este acercamiento suele propiciar la generación de problemas de integración de las distintas partes del producto, al realizarse contadas veces y realizarse a través de un desarrollo poco acoplado.
* **Integración continua**: es una técnica que aboga por la combinación periódica, paulatina y automatizada de los resultados que vamos produciendo y la ejecución de las pruebas diseñadas para ellos. Esta es la que hemos seleccionado y seguido sus principios. Los enunciamos de forma breve, para, a continuación, explicar con detalle cómo los hemos aplicado a nuestro proyecto:
  1. Mantener un único repositorio de código.
  2. Automatizar los "build".
  3. Hacer que los "build" sean "auto-testeables".
  4. Todo el mundo hace "commit" a la línea principal una vez al día.
  5. Todos los "commits" deben lanzar un trabajo de integración en una máquina de integración.
  6. Haz que los "build" sean rápidos y cortos.
  7. Haz las pruebas en un "clone" del entorno de producción.
  8. Haz que sea fácil para todo el mundo acceder al último ejecutable.
  9. Todo el mundo puede ver lo que está pasando.
  10. Automatizar los despliegues.

Para ilustrar cómo hemos aplicado y llevado a cabo estas ideas, basémonos en la arquitectura de nuestro sistema de integración continua:

![arquitectura_integración_continua](https://raw.githubusercontent.com/reyblacua/PruebaEgc/main/Integracion_continua.jpg)

En primer lugar, tenemos los dispositivos de desarrollo de cada uno de los componentes, con sus respectivos entornos de desarrollo, tal y como se detalla en el apartado “6. Entorno de desarrollo” del presente documento. Desde dichos terminales, se realizarán “commits” con cambios, y toda la interacción descrita por “GitFlow” en el apartado “8. Gestión del código fuente” de este documento, de forma que se implementen las funcionalidades previstas en el código del proyecto y se incluyan en el único repositorio “git” del grupo (principio uno). A continuación, se dispone de una conexión del repositorio de “GitHub” con el servicio “TravisCI”, que ofrecerá la funcionalidad de construcción y ejecución de las pruebas de las distintas versiones del código fuente de forma automatizada cada vez que se realiza un “commit” (principios dos, tres y cinco), como ya se ha comentado. “TravisCI” realiza esto, a partir de un archivo donde se le indica la configuración necesaria para el entorno donde ejecutar el proyecto y los pasos a seguir para ello. Este servicio nos da idea del correcto funcionamiento del sistema tras su modificación y nos asegura que siga trabajando como debe, pero es a través de la herramienta de análisis de código “Codacy” mediante la cual podemos tener distintas métricas e indicaciones acerca de la calidad del propio código, de los distintos “commit” y los “build” que se generan a partir de ellos. En base a estas métricas, al final de cada “Sprint”, se realizan cambios en vistas a mejorar la calidad del código, como refactorizaciones, y partimos, principalmente de:
* **“Issues”**: Son, básicamente, problemas, mejoras, fallos leves o graves, que se detectan al analizar el código, y se recomienda sean solucionados. “Codacy” aporta, en cada “commit”, un contador con los “issues” nuevos que se han añadido y aquellos ya registrados que han sido resueltos.
* **“Complexity”**: La complejidad ciclomática del código analizado, analizando los distintos caminos posibles y el coste computacional que supondrían.
* **“Duplication”**: Aquellos archivos que se encuentran duplicados dentro del proyecto, es decir, realizan la misma funcionalidad y su existencia es innecesaria.
* **“Coverage”**: Es el porcentaje de código del proyecto que se encuentra cubierto por las pruebas, esto es, se llama o ejecuta durante la realización de las mismas. Es un indicador importante, pues puede darnos una idea, una aproximación, de lo fiable que puede ser nuestro sistema, hasta cierto punto.

En cuanto al principio número cuatro, que indica la necesidad de que todos los miembros hagan “commit” al menos una vez al día, lo hemos adaptado a nuestras necesidades en el sentido de que cada miembro haga “commit” cada vez que trabaja y realiza un incremento funcional razonable, evitando así, una marea de cambios diaria que, en nuestras circunstancias, nos desbordaría. En cuanto a los principios seis y siete, que apuestan por “build” rápidos y cortos, y pruebas en un entorno de producción, debemos decir que realizamos lo que podemos con las herramientas que tenemos, es decir, los “build” son lo más sencillo y rápido que podemos, dentro de las limitaciones de plan de uso gratuito de “TravisCI”; y las pruebas se realizan ejecutando el propio “Django” y las herramientas que ofrece, en lo que pretendemos, sea lo más parecido a un entorno final de ejecución. En lo que concierne a los principios ocho y nueve, verdaderamente, todos los miembros del equipo tenemos total acceso tanto al código fuente, como a su posible ejecución. Por último, el punto diez, se ha resuelto mediante la automatización de los despliegues en “HerokuApp” de las nuevas versiones del sistema a través del propio “build” en “TravisCI”, de forma que cada vez que se lance una nueva versión o “release”, se construya y pruebe en dicha plataforma y se lance también en “Heroku”.


## **8. Gestión de liberaciones, despliegue y entregas (1.500 palabras aproximadamente)**
Una vez se acerca la fecha de entrega del sprint y los incrementos se encuentran en la rama “Master”, podemos generar las liberaciones. Para ello, “mergearemos” los cambios en la rama “releases”, de donde crearemos la liberación gracias a la herramienta destinada para ello que nos ofrece GitHub.

![Crear Release](https://github.com/reyblacua/PruebaEgc/blob/main/hacerRelease.PNG)

Las liberaciones deberán nombrarse de la siguiente forma: **MX-XX.YY.ZZ**, donde MX es el entregable correspondiente a la liberación, es decir M2, M3 o M4, y XX.YY.ZZ es la política de versionado explicada en el apartado de gestión del código fuente. Las “releases” se deberán crear a partir de la rama “releases” previamente actualizada, y se tendrá que añadir una descripción de los incrementos realizados en el entregable dentro del campo destinado para ello, y la elección de la licencia con la que se ofrece el proyecto (“**GNU AGPLv3**”), que podemos ver su justificación a continuación.
![Release Creada](https://github.com/reyblacua/PruebaEgc/blob/main/releaseCreada.PNG)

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

Una vez se ha generado una liberación, procederemos a desplegar una versión estable del sistema en Heroku. Se ha configurado "Travis" para que realice el despliegue continuo desde la rama "releases". Esto quiere decir que cuando se haga un "commit" a la rama releases, se desplegará la aplicación en la siguiente url: [https://guadalfeo-visualizer.herokuapp.com/](https://guadalfeo-visualizer.herokuapp.com/) con unos datos base que se encuentran en la carpeta fixtures de visualización.

Por otro lado, también debemos desplegar en Docker. Para ello solo debemos estar en la carpeta de Docker dentro de nuestro repositorio en la máquina virtual, y ejecutar el comando Docker-compose up, lo que creará los contenedores de Docker y lanzará nuestra aplicación. Esto funcionará correctamente gracias a los cambios realizados en la configuración del archivo "Dockerfile", al igual que otros correspondientes al correcto despliegue de la aplicación en Heroku.

Una vez hemos creado una liberación y desplegado correctamente la aplicación, procederemos a la entrega de los incrementos. Para ello se deben entregar los incrementos del proyecto a través del formulario correspondiente.
Además, la última versión del sistema debe encontrarse siempre disponible en el siguiente [enlace](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Visualizacion), así como el sistema desplegado en este [Despliegue de Decide-Full-Guadalfeo-Visualización en Heroku](https://guadalfeo-visualizer.herokuapp.com/) y toda la documentación en la wiki del repositorio de GitHub en el siguiente [enlace](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Visualizacion/wiki/Documento-del-proyecto).

Antes de realizar la entrega, todos los miembros del grupo deberán hacer una revisión exhaustiva del correcto funcionamiento del sistema, tanto en local como en remoto, así como de la documentación del proyecto, en busca de imperfecciones o posibles mejoras. En el caso de detectar errores, se deberán corregir con la mayor brevedad posible dentro del plazo establecido, es decir, antes del 18 de Enero de 2021 a las 09:59:59.
Entendemos que la modificación posterior a esta fecha del código del sistema, como de la documentación escrita se considerará el proyecto como no presentado por defecto, lo que conlleva al demérito del mismo.

Los entregables de documentación en cuestión serán tres: 
* Portada: Donde se presentará a los miembros que componen el equipo de desarrollo en su totalidad.
* Documentación del proyecto: Donde vendrá representada la gestión de la información del proyecto en toda su duración. Como nos desenvolveremos ante cualquier posible situación quedará registrado en este documento.
* Diario del equipo: Donde se verán archivadas, junto con los miembros que forman el equipo, las distintas actas de todas las reuniones que se han ido realizando a lo largo del proyecto, junto con las tareas realizadas en todo momento y las tareas planteadas hasta la próxima reunión.


## **9. Ejercicio de propuesta de cambio**
En este apartado se realizará una completa y extensa explicación de cómo lleva a cabo un ejercicio de propuesta de cambio nuestro Equipo de Desarrollo. Tras recibir la ya mencionada, en este caso en particular “La vista de envío correcto de los resultados de Telegram no tiene ningún estilo implementado”, el primer paso sería identificar si se trata de una adición de cualquier tipo (tratada como una tarea) o, por el contrario, se trata de un cambio de algún elemento o funcionalidad ya existente en el sistema (tratada como incidencia). La expuesta en este apartado será denominada como una incidencia, puesto que la vista ya existe y solo necesita cambios de estilo en ella. A continuación, tras su clasificación se procederá a dar de alta la tarea/incidencia en la herramienta “ZenHub”, donde se seguirá el nombrado y la plantilla definida en el apartado “Gestión de incidencias”.

Así quedaría el alta de la incidencia que abordamos en este apartado:

![Incidencia del sistema.](https://github.com/reyblacua/PruebaEgc/blob/main/PropuestaDeCambioDetailed.PNG)

Después de su creación habrá que moverla entre las distintas “pools” de estado que nos otorga la herramienta, tanto para todas las tareas/incidencias como para esta en específico la ruta a seguir sería de “New Issue” a “Produck Backlog”, de esta a “Sprint Backlog”, cuando comience su desarrollo a “In Progress”, tras su finalización a “Done” (para que la herramienta generé correctamente los gráficos informativos sobre el workflow del Equipo de Desarrollo) y, por último, a “Closed” donde se dará por cerrada la tarea.

Una vez la incidencia se encontrase en la “pool” de “In Progress” se procederá a crear una nueva rama en la sección “Code” de “GitHub”, que partirá desde la rama “Develop” tal y como se indica en la explicación del “Gitflow” en “Gestión del código fuente”, a su vez la rama tendrá que cumplir con el nombrado especificado en la plantilla que se encuentra en el apartado mencionado anteriormente.

!["Pools" de "ZenHub".](https://github.com/reyblacua/PruebaEgc/blob/main/PoolPropuestaDeCambio.PNG)

![Creación de una nueva rama desde "GitHub".](https://github.com/reyblacua/PruebaEgc/blob/main/CrearRamaPropuestaDeCambio.PNG)

La creación de la rama también podría llevarse a cabo de manera alternativa haciendo uso de los comandos de “git” en la consola, para ello primero tendríamos que asegurarnos de que nos encontramos en la rama “develop”, a continuación, nos bajaríamos los cambios existentes en caso de haberlos en dicha rama y, después ya podríamos crear la rama “Task-131-Pablo” para posteriormente movernos a ella y poder trabajar. La secuencia de comandos a seguir sería la siguiente:

1.	“git checkout develop”
2.	“git pull”
3.	“git Branch Task-131-Pablo”
4.	“git checkout Task-131-Pablo”

En nuestro caso al crear la rama a través de “GitHub”, la elección de la misma para trabajar en ella tendrá lugar dentro del entorno de desarrollo que utilice cada miembro del Equipo de Desarrollo, que en nuestro caso sin excepción alguna es “Visual Studio Code”. Repetimos los mismos pasos que al realizarlo por consola, pero esta vez de forma visual.

![Selección de la rama "Develop" en "Visual Studio Code".](https://github.com/reyblacua/PruebaEgc/blob/main/CambioRamaDevelopPropuestaDeCambio.PNG)

![Actualización de la rama "Develop" para bajarnos la nueva rama.](https://github.com/reyblacua/PruebaEgc/blob/main/PullVisualCodePropuestaDeCambio.PNG)

![Acceso a la nueva rama desde el entorno de desarrollo.](https://github.com/reyblacua/PruebaEgc/blob/main/CambioRamaTask-131-PabloPropuestaDeCambio.png)

Una vez que ya tenemos el entorno de desarrollo y estamos en la rama indicada, el siguiente paso consiste en encender la maquina virtual donde correrá decide y desplegarlo de manera local. Para ello se seguirán una serie de pasos que vamos a ir exponiendo de forma visual con capturas de pantalla:

1.	Primero encendemos la máquina virtual: 

![Máquina virtual lanzada y corriendo.](https://github.com/reyblacua/PruebaEgc/blob/main/MaquinaVirtualCorriendoPropuestaDeCambio.PNG)

2.	Realizamos una conexión SSH mediante el uso del programa “PuTTY”: 

![Conexión a realizar con PuTTY.](https://github.com/reyblacua/PruebaEgc/blob/main/PuTTYPropuestaDeCambio.PNG)

3.	Entramos en el entorno virtualizado y accedemos a la carpeta compartida donde se encuentra el proyecto, y navegamos hasta donde se encuentre el archivo “manage.py”, una vez allí ejecutamos el comando para desplegar la aplicación en el puerto 8000 de “localhost”: 

![Despligue en local realizado desde la máquina virtual.](https://github.com/reyblacua/PruebaEgc/blob/main/DespliegueLocalPropuestaDeCambio.PNG)

4.	Comprobar que el despliegue en local ha sido realizado con éxito: 

![Comprobación de que el despliegue local ha sido un éxito.](https://github.com/reyblacua/PruebaEgc/blob/main/DespliegueExitosoPropuestaDeCambio.PNG)

Ahora que ya está todo el entorno montado, podemos proceder a cambiar el código y visualizar los cambios en directo simplemente recargando la página web en la que tenemos cargada la dirección “localhost:8000/…”. Además, haremos un exhaustivo control del tiempo dedicado a cada tarea/incidencia haciendo uso de la herramienta online “Clockify”.

![Página antes del cambio propuesto.](https://github.com/reyblacua/PruebaEgc/blob/main/AntesDelCambioPropuestaDeCambio.PNG)

![Cambios realizados en el código.](https://github.com/reyblacua/PruebaEgc/blob/main/CambiosEnElCodigoPropuestaDeCambio.PNG)

![Resultado depués de realizar el cambio propuesto.](https://github.com/reyblacua/PruebaEgc/blob/main/DespuesDelCambioPropuestaDeCambio.PNG)

![Control del tiempo para la realización de la propuesta con la herramienta "Clockify".](https://github.com/reyblacua/PruebaEgc/blob/main/ControlTiempoPropuestaDeCambio.PNG)

Después de llevar a cabo con éxito la tarea/incidencia se deberá añadir al área de “staging” y hacer “commit” de los cambios al repositorio local, para más tarde hacer “push” al repositorio remoto y, por último, pero no por ello menos importante, crear una “pull request” y tras la finalización de las comprobaciones automáticas pertinentes (“Codacy”, “Travis CI”), poder hacer “merge” de los cambios de dicha rama con la rama “develop”.

![Acción de "Stage" y "Commit" desde "Visual Studio Code".](https://github.com/reyblacua/PruebaEgc/blob/main/CommitPropuestaDeCambio.PNG)

![Acción de "Push" desde "Visual Studio Code".](https://github.com/reyblacua/PruebaEgc/blob/main/PushearPropuestaDeCambio.png)

![Crear una "Pull Request" desde "GitHub".](https://github.com/reyblacua/PruebaEgc/blob/main/PullRequestPropuestaDeCambio.PNG)

![Datos a rellenar a la hora de hacer una "Pull Request".](https://github.com/reyblacua/PruebaEgc/blob/main/PullRequest2PropuestaDeCambio.PNG)

![Acción de "Merge" en el que se observa como pasa las comprobaciones automáticas pertinentes.](https://github.com/reyblacua/PruebaEgc/blob/main/MergePropuestaDeCambio.PNG)

Todo este proceso también podría llevarse a cabo de manera alternativa haciendo uso de los comandos de “git” en la consola, para ello primero tendríamos que hacer “stage” de aquellos documentos que hayan sido modificados o añadidos. A continuación, deberíamos bajarnos los cambios desde el repositorio remoto haciendo “pull” y justo después realizar el “commit” con su variante que permite escribir un mensaje acompañando a dicha acción, tras esto, hacer “push” y por último “mergear” los cambios. Los comandos serían los siguientes:

1.	“git add <file>”
2.	“git commit -m ‘message’”
3.	“git pull”
4.	“git push origin <branch>” --> “git push origin develop”
5.	“git checkout <branch>” --> “git checkout develop”
6.	“git merge <branch>” --> “git merge Task-131-Pablo”

El último paso para poder terminar todo el proceso de manera satisfactoria sería mover la tarea/incidencia por los últimos dos estados o “pools” pertinentes, estos son “Done” y “Closed”.

![Incidencia en la "pool" de "Done".](https://github.com/reyblacua/PruebaEgc/blob/main/DonePropuestaDeCambio.PNG)
![Incidencia en la "pool" de "Closed".](https://github.com/reyblacua/PruebaEgc/blob/main/ClosedPropuestaDeCambio.PNG)

## **10. Conclusiones y trabajo futuro**
Tras el desarrollo y finalización de todas las actividades de los "Sprints", el grupo se ha reunido para revisar el trabajo llevado a cabo con el objetivo de extraer aquellos elementos de caracter positivo o negativo que, tras su realización, supongan una mejoría en el futuro. 

Entre los aspectos positivos, encontramos el uso de una variedad de tecnologías como "Heroku", "Codacy", "Travis CI", "Django", "PuTTy", "Virtual Box" y "Visual Studio Code". Además, consideramos que la colaboración con tres grupos más ha sido un cambio nuevo que nos proporcionará nuevas habilidades, como mayor coordinación, comunicación entre muchas personas de forma ordenada y gestionada, organización entre todos los grupos, entre las más destacadas. Todas estas mejorías han sido posibles mediante el uso de herramientas de trabajo en equipo como "GitHub", "ZenHub", "Clockify"; que nos han permitido tener un repositorio grupal para gestionar las tareas y el tiempo.

Por otro lado, consideramos que los aspectos a mejorar son la gestión del trabajo, es decir, la medición individual de cada uno de su tiempo de modo que implemente una funcionalidad al día, en lugar de varias en unos días y ninguna en otros. Además, nos gustaría de cara al futuro llevar a cabo un mejor reparto de las tareas, haciendo un estudio y evaluación más exacto de los tiempos y la carga de trabajo que puedan requerir, así todo el mundo siempre tendrá una tarea asociada y, a su vez, listar las tareas con una estimación equivalente de trabajo, para que no haya tareas cuya carga sea mucho mayor que otras. 

Y por último, y para la mejora del producto resultante, nos gustaría implementar una funcionalidad que traduzca la página a otros idiomas, una mejora para el bot de Telegram que permita selecionar a qué chat se desea enviar el chat de la votación, y otro posible cambio trataría de realizar un nuevo diseño para darle una estética más agraciada a la página web.