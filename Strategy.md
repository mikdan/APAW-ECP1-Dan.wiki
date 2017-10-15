# Patrón Strategy
![imagen](http://www.juntadeandalucia.es/servicios/madeja/sites/default/files/imagecache/wysiwyg_imageupload_big/wysiwyg_imageupload/10/PatronEstrategia.jpg)

Este patrón de diseño que permite el objeto tener uno cierto comportamiento, en diferentes escenarios el comportamiento tiene una implementación diferente que depende las necesidades. el patron que encapsula una serie de algoritmos en las clases correspondientes, y estas clases implementan la misma interfaz, que se puede reemplazar entre sí. La estrategia es generalmente una interfaz y el objetivo es definir la especificación, que generalmente no contiene lógica. Para evitar la duplicación de código, usamos a menudo clases abstractas para servir como el rol de Estrategia, en el cual el código público está encapsulado, por lo que en muchos escenarios.

### La estructura de patrón 

* Clase de encapsulación: también llamado contexto, el segundo paquete de la estrategia, el propósito es evitar el módulo de alto nivel en la llamada directa a la estrategia.
* Estrategia abstracta: usualmente una interfaz, cuando la implementación de las diferentes clases en la existencia de la lógica de repetición, luego usa la clase abstracta para encapsular esta parte del código público, esta vez, el modelo de estrategia se parece más a un modo de método de plantilla.
* Estrategias específicas: los roles de políticas específicos suelen ser atendidos por un conjunto de clases que encapsulan algoritmos que pueden reemplazarse libremente según sea necesario.

### Las ventajas de patrón

* Las clases de política pueden ser libres para cambiar entre ellas, porque la clase de estrategia logra la misma abstracción, por lo que pueden cambiar libremente entre ellas.
* Fácil de ampliar, agregar una nueva estrategia en el modelo de estrategia es muy fácil, básicamente no se puede cambiar el código original sobre la base de la expansión.
* Evite el uso de múltiples condiciones, si no utiliza el modo de política, para todos los algoritmos, debe usar la declaración condicional para conectarse, a través de las condiciones para determinar qué algoritmo usar.

### Las desventajas de patrón

* El mantenimiento de las diversas clases de políticas traerá una sobrecarga adicional al desarrollo. 
* Debe exponer todas las clases de política al cliente porque la política está determinada por el cliente, por lo que el cliente debe saber qué estrategia es y comprender las diferencias entre las distintas políticas.

