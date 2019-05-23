Una vez que hemos [creado una instancia del sistema recomendador](https://github.com/UCM-GAIA/RecoLibry-Core/wiki/Despliegue-Sistema-Recomendador) vamos a explicar los pasos que hay que seguir para ejecutar consultas. Existen 3 clases que debemos utilizar para ejecutar nuestro sistema recomendador:

- `Query`: clase donde se almacena la información de la consulta que se va a ejecutar en el sistema recomendador.
- `RecommenderSystem`: la instancia del sistema recomendador que hemos construido.
- `RecommenderResult`: clase que almacena un resultado del sistema recomendador. Los resultados contienen el item recomendador y un valor de recomendación.

El primer paso que debemos hacer es asignar a una variable nuestro sistema recomendador:

```java
RecommenderSystem recSys = getRecommenderSystem();
```

Una vez que tenemos nuestra instancia del sistema recomendador, podemos trabajar con los elementos que hemos visto antes. Vamos a explicar como trabajar con cada uno de estos elemento:

## `Query`

Como hemos dicho antes, un objeto de tipo `Query` se encarga de almacenar la información que enviaremos al sistema recomendador como consulta. Por ejemplo, en un sistema recomendador de filtrado colaborativo podría ser el identificador del usuario.

El propio sistema recomendador se encarga de devolvernos una instancia correcta de nuestra consulta. Para ello, ejecutaremos el método `getQuery()` del sistema recomendador:

```java
Query query = recSys.getQuery();
```

Cuando el sistema nos devuelve la query, los atributos donde podemos almacenar los datos no están inicializados. Para inicializar correctamente estos atributos ejecutaremos el método `initialize()` de nuestra query:

```java
query.initialize();
```

Cuando tenemos nuestro elemento query inicializado ya podemos trabajar con los atributos de nuestra consulta. Las acciones que podemos hacer son:

- `getAttributesName()`: nos devolvera el nombre y el tipo de todos los atributos contenidos en la query.

- `setAttributeName(name,value)`: asignamos el valor `value` al atributo con nombre `name`. Un ejemplo de asignar el identificador de un usuario a la consulta sería:

  ```
  long user = 414;
  query.setAttributeValue("userId", user);
  ```

- `getAttributeValue(name)`: devuelve el valor que tiene el atributo con nombre `name`.

Siempre que queramos borrar el contenido de la query, podemos ejecutar el método `initialize()`. Cuando tenemos la consulta preparada, ya podemos enviarla a nuestro sistema recomendador.

## `RecommenderSystem`

Para ejecutar el sistema recomendador hay que seguir los siguientes pasos:

- **Inicializar**: el primer paso es inicializar el sistema recomendador. Este método ejecutará las acciones necesarias para que el sistema recomendador esté preparado para ejecutarse. Por ejemplo, en un sistema basado en contenidos, este paso se encarga de cargar la información de los items. Este paso solo se ejecuta una vez al comenzar la ejecución.
- **Recomendar**: aquí ejecutaremos todas las consultas de las que querramos obtener una recomendación. Este paso se puede ejecutar tantas veces como se quiera. Cada vez que ejecutemos el sistema recomendador obtendremos una lista de `RecommenderResult` .
- **Cerrar**: cuando ya hemos terminado de ejecutar el sistema recomendador es necesario cerrarlo para que se cierre con seguridad. Solo es necesario ejecutarlo una vez al finalizar todas las acciones.

Un ejemplo de ejecutar una sola consulta al sistema recomendador sería:

```java
recSys.initRecommender();

List<RecommenderResult> results = recSys.recommend(Query);

recSys.closeRecommender();
```

A continuación, vamos a explicar qué metodos tenemos en los resultados de la recomendación.

## `RecommenderResult`

Los resultados de la recomendación se almacenan en un objeto de la clase `RecommenderResult`. Estos objetos almacenan dos atributos:

- **Item recomendado**: item que devuelve el sistema recomendador como resultado. La clase del item dependerá del tipo de sistema recomendador.
- **Valor de recomendación**: un valor numérico que define el grado de recomendación del item. La escala de este valor dependerá del sistema recomendador.

Además, de los métodos `get` para ambos elementos, `RecommenderResult` cuenta con un método `toString()` que devuelve el valor de ambos atributos.