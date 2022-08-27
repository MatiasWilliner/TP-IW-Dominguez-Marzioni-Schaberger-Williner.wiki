# Entrega 1

**Lavaderos Online**

Se trata de un sitio web en el que se concentrará información acerca de los distintos lavaderos de autos y su disponibilidad, en un principio para la ciudad de Rafaela.
La idea principal en la que se basa el proyecto es en que los usuarios interesados puedan encontrar de manera rápida y sencilla un lavadero que se adecúe a sus necesidades del momento y pueda decidir entre las diferentes opciones, como así también se espera lograr que los lavaderos de autos que publican su servicio lleguen a nuevos clientes y también facilitar a gente que lava vehículos de manera particular darse a conocer.

De forma general, el sitio web tendrá funcionalidades diferenciadas entre las clases de usuario que se detallarán más adelante.
Por un lado, nos encontraremos con los lavaderos, que podrán publicar información de su negocio (contacto, dirección, ubicación, etc), además de los turnos disponibles y precios. Estos usuarios tendrán que estar registrados y se le pedirá información extra respecto a la otra clase de usuario.
Por otro lado, nos encontramos con los posibles clientes de los lavaderos, quienes no necesariamente tendrán que estar registrados en el sitio para poder acceder a la información de quienes prestan el servicio. Estos tendrán acceso a la mayoría de funcionalidades del sitio, pero estarán limitados en otras, como pueden ser dar _upvotes_ a los lavaderos y marcarlos como favoritos.

La motivación de la idea e implementación del sitio surge de la situación en que nos podemos encontrar muchas veces de querer lavar nuestro vehículo de manera rápida, ya sea porque nos acordamos a último momento o porque tenemos poca disponibilidad horaria, y justamente se puede complicar el encontrar un lavadero con disponibilidad contactando uno por uno.

### Análisis competitivo

_Como alternativas online a este proyecto, podemos mencionar:_

_Smart lavadero inteligente_: sitio web de un lavadero para sacar turnos online. https://smartlavaderointelig.ahoramiturno.com/

Ventajas:
* Tiene una sección con novedades
* Permite ver los turnos disponibles por día y horario
* Permite reservar el turno deseado

Desventajas:
* Solo permite sacar turnos para una sola empresa
* Contiene una sección de preguntas incompleta
* Para el registro pide datos innecesarios para el caso

_Lavadero acqua_: sitio web de un lavadero donde en el que se pueden pedir cotizaciones para las tareas de lavado del vehículo. https://lavadero-acqua-car-wash.negocio.site/ 

Ventajas:
* Permite solicitar cotizaciones sin necesidad de registrarse
* Muestra reseñas de usuario
* Diseño simple

Desventajas:
* Solo se puede pedir cotizaciones, no se pueden reservar turnos
* No brinda información sobre los horarios de los turnos
* Información y elementos de navegación mal distribuidos y confusos

_Páginas amarillas web_: buscador de productos a donde los usuarios pueden recurrir para buscar empresas de diversos rubros. https://www.paginasamarillas.com.ar/ 

Ventajas: 
* Se puede contactar con varios lavaderos
* El registro de una nueva empresa cuenta con la ayuda de un asesor digital
* No se requiere de ningún tipo de registro por parte de los clientes

Desventajas: 
* No permite reservar turnos
* El sitio no esta dedicado únicamente a el rubro de lavaderos
* Se da poca información sobre los lavaderos

_Grupos de facebook de compra/venta_: grupos de la red social mencionada en los que los usuarios pueden publicar sus servicios.

Ventajas: 
* Permite contactar con diversos lavaderos
* Permite conocer existencia de nuevos lavaderos
* Permite conocer opiniones sobre las distintas opciones

Desventajas:
* No permite ver turnos disponibles
* Puede ser que en el grupo se compartan cosas que no interesen
* Se depende de los servicios y las capacidades de Facebook

_Google - Google Maps_: Plataforma utilizada mundialmente para buscar lo que el usuario quiera, en este caso lavaderos disponibles por la zona.

Ventajas:
* Super conocida y utilizada
* La mayoría de los celulares tienen integrada la plataforma
* Fácil de acceder

Desventajas
* Una vez que se cargan los lavaderos pueden quedar desactualizados
* Debido a lo anterior se puede ir hasta el lugar y perder el tiempo
* Puede saturar de información al usuario

_Como alternativas offline, podemos mencionar:_

_Páginas amarillas_: guía donde se puedan encontrar los números de teléfono de los distintos lavaderos.

Ventajas:
* Permite contactar con varios lavaderos
* Permite conocer nuevos lavaderos
* Fácil uso para personas sin mucho conocimiento de computadoras

Desventajas: 
* Se da poca información sobre cada lavadero
* No se proporciona información sobre los turnos disponibles
* Se requiere de una edición actualizada de dicha revista
* Puede tomar mucho tiempo encontrar lo buscado

_Boca a boca_: entre conocidos se puede recomendar lavaderos a los que fueron.

Ventajas:
* Te lo recomienda un conocido
* Se puede tener una idea de la calidad del servicio por la experiencia del conocido
* Si te lo recomiendan seguramente tenga buen servicio

Desventajas:
* No te dan las indicaciones del horario de trabajo o disponibilidad
* Se tendría que buscar en internet el contacto
* No te recomiendan todos los lavaderos posibles de la zona

_Publicidad en diarios_: nos podemos encontrar pequeños espacios en los diarios para promocionar negocios, lavaderos en este caso, con un poco de información de este.

Ventajas:
* Muestra la información necesaria para el contacto
* Resulta confiable que aparezca en el diario
* Permite atraer nuevos clientes

Desventajas:
* Obviamente no muestra la disponibilidad del día
* No permite ver todas las opciones de lavaderos de la ciudad
* Puede tomar bastante tiempo encontrar la información

### Identificación de usuarios

_Clases de usuarios:_

**Usuario cliente**: Viene al sitio a buscar un lavadero disponible de la ciudad. Le gusta llevarlo a un lugar de confianza así que mira las reseñas de otros usuarios, y le da _upvote_ a los lavaderos que le brindaron buen servicio. Otra de las características que buscan algunos son precios, como así también los más cercanos o por tipo de vehículos que lavan. 

**Usuario que presta servicio**: Viene a mostrar su negocio y tratar de llegar a más clientes. Actualiza la disponibilidad de su negocio e información para que los posibles clientes tengan la información al día.

**Usuario Admin**: Viene a administrar las features de la página. A moderar y a mantener estable el sitio. Con su disposición podrá resolver y hacerse cargo de aspectos de la página que ésta de forma automatizada no puede resolver y a detectar mejoras del servicio que se presta. Administra las entidades claves del sitio como validaciones de usuarios. 

### Perfiles de usuarios:

_Pedro, 35 años. Ingeniero Químico._
Tiene un auto del año 2021, que cuida mucho. Detesta tener el auto sucio.
Por su trabajo es un hombre muy ocupado, por ello y por su gusto de andar en su auto impecable llega a nuestro sitio.
No tiene tantos conocimientos en páginas web, pero frecuenta aplicaciones de celular para algunas tareas. Accede al sitio desde su celular a travésde un navegador.

_Herminio, 66 años. Hombre de campo._
Trabaja durante la semana en el campo ubicado en Susana. Los fines de semana viene con su esposa a pasear a la ciudad donde vive parte de su familia. 
En esos días que viene a la ciudad encarga a su nieto de 20 años que saque un turno para que lave su camioneta 4X4. A través de este último llega Herminio a nuestro servicio. Herminio quisiera poder hacerlo solo. Desea tener alguna forma simple de poder hacerlo con su smartphone.

_Nicolás, 29 años. Estudiante Ing. Informática  y empleado en sistemas._
Nicolás tiene buenos conocimientos en uso de la informática.
Cuenta con poco tiempo en la semana debido a su disponibilidad horaria. Por ello recurre a nuestro sitio web desde su PC para acceder a un turno y dejar su auto impecable para pasear los días libres.

_Juan, 23 años. Estudiante de turismo._
Juan maneja muy bien los sitios Web y usa muchas aplicaciones de celulares.
Tiene su Chevrolet Cruze regalo de sus padres pero a pesar de tener tiempo, no le gusta lavarlo. Por ello recurre al sitio de lavaderos para solicitar su turno desde su Mac.
Le gusta salir los fines de semana con su auto bien limpio.

_Matías, 32 años. Tiene un lavadero desde hace 2 años._
Puso el lavadero después de quedar sin trabajo. Tiene su galponcito en la periferia de la ciudad.
Matías hace muy bien su trabajo pero no llega a muchos clientes. Por ello recurre a nuestro sitio desde su PC de escritorio para poder llegar a más lados de la ciudad y aumentar su clientela.

_Emiliano, 24 años._
Tiene su propio lavadero, todos los fines de semana sucede lo mismo, la mayoría de gente pasa al mismo horario a ver si se lo pueden lavar en el día. El problema es que su carga laboral es muy desproporcionada debido a que no posee una gestión que le permita balancear y administrar mejor los tiempos durante el día. Emiliano utiliza su celular para poder poner su lavadero a disposición y poder gestionar los tiempos adecuadamente.

### Escenarios de uso

**Consultar disponibilidad en lavaderos**

Un usuario con auto quiere obtener un turno para lavar el vehículo. Para satisfacer necesidad entra a nuestro sitio, ingresa a la sección “Consultar Lavaderos”, y posteriormente elige uno. Una vez hecha su elección accede a la ficha con información del lavadero y ve la información junto con el estado de ocupación del mismo en el día.

**Dar a conocer su negocio**

Un usuario que presta servicio quiere dar a conocer su negocio en nuestra aplicación para obtener nuevos clientes. Por esto se va a registrar en el sitio para poder crear un perfil y cargar sus datos de contacto, el estado de ocupación en el día y otra información relacionada al negocio que considere importante. Para actualizar su estado de ocupación va a tener que dirigirse a su perfil y seleccionar actualizar estado.

**Informarse sobre lavaderos en la zona**

Un usuario quiere consultar qué opciones tiene en sus cercanías al momento de lavar su auto. Para satisfacer su necesidad entra a nuestro sitio, ingresa a la sección “Consultar Lavaderos”, y realiza un filtrado para buscar por ubicación. Una vez aquí, selecciona un lavadero y de esa forma va a poder acceder al perfil del lavadero y, en consecuencia, a sus datos de contacto para comunicarse con el mismo en caso de que tenga alguna duda.