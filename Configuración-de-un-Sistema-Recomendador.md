# Configurar un Sistema Recomendador

En *RecoLibry-Core* existen dos formas para configurar un sistema recomendador. El primero de ellos es creando una clase que extienda a `RecSysConfiguration`. La segunda forma de configurar un sistema recomendador es creando un fichero de configuración en formatio `json`.

El primer método, está orientado a los usuarios que se desenvuelven mejor usando JAVA. En este caso, los enlaces de los componentes se harán a través de instrucciones de la librería [Guice]() de Google. Además, este método permite controlar mejor las instancias que creamos para nuestro sistema de recomendación. Es la mejor opción si vamos a añadir componentes que no se encuentran en la librería de RecoLibry-Core.

Por otro lado, el fichero de configuración simplifica la forma en la que se define un sistema recomendador. Es muy recomendable para aquellos sistemas que van a utilizar componentes existentes en *RecoLibry-Core*, aunque también pueden incluir componentes nuevos. También, esta forma permite crear herramientas visuales que permitan configurar un sistema recomendador, devolviendo la configuración del usuario a través de un fichero `json`.

A continuación, vamos a ver en qué consisten ambos métodos.

## Extender `RecSysConfiguration`

El primero de los métodos es creando una clase que extienda de la clase `RecSysConfiguration`. Esta clase tiene que implementar 2 funciones heredadas: `generateClass()` y `configure()`. El resultado sería:

```java
public class TestConfiguration extends RecSysConfiguration {
  
  @Override
  protected void generateClass() {
    
  }
  
  @Override
  protected void configure() {
    
  }
  
}
```

El primer método (`generateClass()`) nos permitirá crear clases auxiliares que necesite nuestro sistema recomendador. Por ejemplo, en los sistemas recomendadores basados en contenido se utiliza esta función para generar las clases beans que almacenarán la descripción de los items. Por otro lado, la función `configure()` nos permite enlazar los componentes que utilizaremos en los sistemas recomendadores.

Cuando necesitamos implementar una nueva clase, las primeras instrucciones que tenemos que añadir en la configuración son: `generateClass()` para crear la clase, `compile()` para compilarla y almacenar en una variable la clase que hemos creado. La función `compile()` es una función que heredamos de `RecSysConfiguration`. Sii hemos implementado la función `generateClass()`, nuestra configuración comenzará así:

```java
protected void configure() {
  
  //Build defined class
  generateClass();
  
  //Compile the new class
  compile();
  
  //Save the class object
  Class<?> clazz = Class.forName(PACKAGE_AND_NAME_CLASS);
  
}
```

Los siguientes pasos de la configuración será definir los enlaces de los componentes que utilizará nuestro sistema recomendador. Existen dos tipos de enlaces, dependiendo del requisito del componente: los **enlaces a clases** y los **enlaces a instancias**. El primero de ellos se utiliza para definir que una clase la sustituiremos por una clase hija. Esto se usa, por ejemplo, al definir el tipo del algoritmo del sistema recomendador:

```java
bind(RecommenderAlgorithm.class)
  .to(RecommenderJColibri.class);
```

Por otro lado, si lo que queremos enlazar va a ser un valor u objeto concreto usaremos la siguiente fórmula:

```java
Object instance = new Object()
  
bind(Object.class)
  .annotatedWith(Names.named(ANNOTATION_OF_COMPONENT))
  .toInstance(instance);
```

Como se puede observar, este tipo de enlaces llevan una anotiación. Esto es porque en muchas ocasiones tenemos enlaces que son del mismo tipo, por ejemplo, de tipo `String`. Por este motivo en *RecoLibry-Core* hemos creado anotaciones para diferenciar cada uno de los enlaces. Según el tipo de recomendador, debemos consultar la documentación para conocer la anotación y de que tipo es cada enlace.

Según el sistema recomendador que queramos diseñar, podrán necesitar más componentes. Para ello, lo mejor es consultar en esta documentación el sistema de recomendación en particular que queramos diseñar.

## Crear un fichero de configuración

Por otro lado podemos definir la configuración de un sistema recomendador utilizando un fichero `json`. El fichero de configuración debe contener dos objetos que se corresponden con las funciones vistas antes:

- `generateClass` que contiene la información de la clase auxiliar que queremos crear.
- `configure` que contiene la lista con los enlaces para construir nuestro sistema recomendador.

En el caso de que necesitemos generar una clase auxiliar, el valor para `generateClass` será un objeto JSON con los siguientes atributos:

- `packageName`: nombre del paquete donde vamos a crear la clase auxiliar.
- `className`: nombre de la clase auxiliar que vamos a crear.
- `attributes`: lista con todos los atributos de tipos simples (`Integer`, `Double`, `Float`, `String`,  `Boolean`) que tendra la clase. Cada atributo tendrá un valor `name` con el nombre del atributo y `type` con su correspondiente tipo.
- `attributesList`: lista con todos los atributos de tipo `List<>`. Igual que los atributos simples, estos tendrán un valor `name` con el nombre del atributo y un valor `type` con el tipo de lista del atributos.

El formato del objeto para generar una clase será:

```json
"generateClass": {
  "packageName": NAME_OF_PACKAGE,
  "className": NAME_OF_CLASS,
  "attributes": [
    {
      "name": ATTRIBUTE_1,
      "type": SIMPLE_TYPE
    }
  ],
  "attributesList": [
    {
      "name": ATTRIBUTE_LIST_1,
      "type": LIST_TYPE
    }
  ]
}
```

A continuación, definiremos todos los enlaces para la construcción de nuestro sistema recomendador. Estos enlaces se definen en el apartado `configure()`. Todos los enlaces irán incluidos en una lista:

```json
"configure": [
  BIND_TO_1,
  BIND_TO_2,
  ...
]
```

Cada uno de los enlaces son un objeto con los siguientes atributos:

- `type`: tipo del enlace que se está definiendo. Puede ser `Class` si es de tipo clase o `Instance` si es una instancia.
- `bind`: paquete y nombre del componente al que vamos a enlazar un elemento.
- `annotated`: anotación que tiene el enlace. Si no tiene anotación pondremos `null`.
- `to`: clase o instancia que vamos a enlazar al elemento `bind`.

Un ejemplo de enlace sería:

```json
{
  "type": "Instance",
  "bind": "java.lang.String",
  "annotated": "fileName",
  "to": "./csv/movies.csv"
}
```

Existen algunos enlaces que tienen más propiedades, por ejemplo, añadir funciones de similitud en un sistema recomendador basado en contenido. Para saber si existen enlaces distintos, es necesario consultar la documentación del tipo de sistema recomendador que se quiere diseñar.