En esta sección vamos a explicar la configuración, despliegue y uso de un **sistema recomendador basado en filtrado colaborativo**. En la versión actual de *RecoLibry-Core*, los componentes de estos sistemas recomendadores son implementados con la librería *Apache Mahout*.

En el sistema recomendador de ejemplo, vamos a utilizar los ratings que podemos obtener del dataset [Movielens 100K](https://grouplens.org/datasets/movielens/). La entrada que recibirá este sistema recomendador será el identificador de un usuario, y se devolver una lista de las películas que se le recomienda.

## Configuración

El primer paso es la configuración del sistema recomendador. Como hemos visto en la sección [Configuración de un Sistema Recomendador](https://github.com/UCM-GAIA/RecoLibry-Core/wiki/Configuraci%C3%B3n-de-un-Sistema-Recomendador), existen dos métodos para configurar un sistema recomendador en RecoLibry-Core. En esta sección explicaremos ambos métodos para nuestro ejemplo.

### Extender `RecSysConfiguration`

En primer lugar, crearemos una clase `TestConfiguration` que extenderá a la clase `RecSysConfiguration`. Dentro de esta clase declararemos las funciones que deben ser implementadas:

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

Para este sistema recomendador no es necesario generar ninguna clase auxiliar. El motivo es que nuestro sistema tendrá un modelo donde guardará la información de los ratings que han hecho los usuarios a los items. Por este motivo, la función `generateClass()` quedará vacía.

Lo que si debemos completar es la función que define cómo se construye el sistema recomendador. Esto lo haremos generando los enlaces de cada uno de los componentes que necesitamos. El primer conjunto de enlaces que vamos a definir son los que nos permitan construir el modelo de datos. Para la configuración del modelo necesitamos: el fichero donde se almacenan los ratings y el delimitador que separa los campos del fichero `csv`:

```java
protected void configure() {
  
  //Define file object
  File file = new File(System.getProperty("user.dir") + "/csv/ratings.csv");
    
  //Link file into source parameter of DataModel
  bind(File.class)
    .annotatedWith(Names.named("source"))
    .toInstance(file);

  //Set delimiter of file
  bind(String.class)
    .annotatedWith(Names.named("delimiter"))
    .toInstance(",");
  
  ...
}
```

A continuación, vamos a definir la función de similitud que utilizaremos en nuestro sistema para determinar cuanto se parecen los usuarios entre ellos. Para definir un función de similitud entre usuario, debemos especificar 2 componentes a la clase `MahoutUserSimilarity`. Estos son: el tipo de función de similitud (que puede ser `CityBlock`, `Euclidean`, `LogLike`, `Pearson`, `Spearman`, `Tanimoto` y `UncenteredCosine`) y el `DataModel`. Añadiriamos los siguientes enlaces en nuestra configuración:

```java
protected void configure() {
  ...
   
  //Set Euclidean as similarity function
  bind(String.class)
    .annotatedWith(Names.named("TypeUserSimilarity"))
    .toInstance("Euclidean");
  
  //Set DataModel
  bind(DataModel.class)
    .to(MahoutFileDataModel.class);
    
  ...
}
```

Una vez que hemos definido la función de similitud que vamos a utilizar, tenemos que definir cómo aplicar el algoritmo *Nearest-Neighborhood* (los vecinos más cercanos). En este caso tenemos que definir: el tipo de algoritmo, ya sea por número de vecinos más próximos o por vecinos con un mínimo de similitud; el número de vecinos que queremos recuperar (solo se usa si hemos elegido esa opción), la similitud mínima de los usuarios (solo se usa si hemos elegido esa opción), la función de similitud y el modelo de datos. El último de los componentes no lo tenemos que enlazar ya que lo hemos hecho anteriormente y se aplica a todos los componentes que necesiten un modelo de datos. En nuestra configuración quedaría de la siguiente manera:

```java
protected void configure() {
  ...
   
  //Set NearestN as method to retrieve the neighborhood
  bind(String.class)
    .annotatedWith(Names.named("TypeNeighborhood"))
    .toInstance("NearestN");
  
  //Set number of neighborhood to retrieve (5)
  bind(Integer.class)
    .annotatedWith(Names.named("N-Users"))
    .toInstance(5);

  //Set threshold (It is not used.)
  bind(Double.class)
    .annotatedWith(Names.named("Threshold"))
    .toInstance(0.0);

  //Set similarity function
 bind(UserSimilarity.class)
   .to(MahoutUserSimilarity.class);  
  ...
}
```

A continuación, tenemos que definir los enlaces de los componentes necesarios en nuestro algoritmo, en este caso `RecommenderMahoutCFUser`. Nuestro algoritmo necesita conocer: el modelo de datos (enlazado anteriormente), la función de similitud (enlazada en el paso anterior), el algoritmo de vecinos más próximos y el número de resultados máximos a devolver. Añadimos estos enlaces a nuestra configuración:

```java
protected void configure() {
  ...
  
  //Set Neighborhood algorithm
  bind(UserNeighborhood.class)
  	.to(MahoutUserNeighborhood.class);
  
  //Set max. number of recommendarions to return
  bind(Integer.class)
    .annotatedWith(Names.named("numResults"))
    .toInstance(15);
  ...
}
```

Por último, ya podemos indicar a la librería que algoritmo de recomendación vamos a usar y cuál es su query asociada:

```java
protected void configure() {
  ...
  
  //Set recommender algorithm
  bind(RecommenderAlgorithm.class)
  	.to(RecommenderMahoutCFUser.class);

	//Link the query class used in the recommender system
	bind(Query.class)
		.to(MahoutCFUserQuery.class);
}
```

Nuestro método de configuración completo quedaría de la siguiente manera:

```
protected void configure() {
  //Define file object
  File file = new File(System.getProperty("user.dir") + "/csv/ratings.csv");
    
  //Link file into source parameter of DataModel
  bind(File.class)
    .annotatedWith(Names.named("source"))
    .toInstance(file);

  //Set delimiter of file
  bind(String.class)
    .annotatedWith(Names.named("delimiter"))
    .toInstance(",");
    
  //Set Euclidean as similarity function
  bind(String.class)
    .annotatedWith(Names.named("TypeUserSimilarity"))
    .toInstance("Euclidean");
  
  //Set DataModel
  bind(DataModel.class)
    .to(MahoutFileDataModel.class);
    
  //Set NearestN as method to retrieve the neighborhood
  bind(String.class)
    .annotatedWith(Names.named("TypeNeighborhood"))
    .toInstance("NearestN");
  
  //Set number of neighborhood to retrieve (5)
  bind(Integer.class)
    .annotatedWith(Names.named("N-Users"))
    .toInstance(5);

  //Set threshold (It is not used.)
  bind(Double.class)
    .annotatedWith(Names.named("Threshold"))
    .toInstance(0.0);

  //Set similarity function
 	bind(UserSimilarity.class)
   .to(MahoutUserSimilarity.class);
   
  //Set Neighborhood algorithm
  bind(UserNeighborhood.class)
  	.to(MahoutUserNeighborhood.class);
  
  //Set max. number of recommendarions to return
  bind(Integer.class)
    .annotatedWith(Names.named("numResults"))
    .toInstance(15);
  
  //Set recommender algorithm
  bind(RecommenderAlgorithm.class)
  	.to(RecommenderMahoutCFUser.class);

	//Link the query class used in the recommender system
	bind(Query.class)
		.to(MahoutCFUserQuery.class);
}
```

### Fichero de configuración

En este caso, solo necesitamos completar la lista de enlaces a través del atributo `configure`. Nuestro fichero de configuración sería el siguiente:

```json
{
  //TODO
}
```



## Despliegue

En esta sección vamos a explicar cómo crear una instancia del sistema recomendador que hemos definido anteriormente. Para separarlo de la configuración, vamos a crear una clase `TestRecSys`. Vamos a crear un método para crear el sistema recomendador llamado `getRecommenderSystem()`. Este método devolverá un sistema recomendador a partir de una de las configuraciones que hayamos creado. En el caso de que hayamos creado una clase para la configuración, crearíamos un objeto de esa clase y se la crearíamos el sistema usando el método `makeRecommender()` de la clase `RecommenderSystemFactory`:

```java
public RecommenderSystem getRecommenderSystem() {
  //Object with recommender system configuration
  RecSysConfiguration configuration = new TestConfiguration();
  
  //Make new instance of recommender system
  RecommenderSystemFactory factory = new RecommenderSystemFactory();
	factory.makeRecommender(configuration);
  
  // Return recommender system
  return factory.getRecommender();
}
```

En el caso de que hubiésemos creado un fichero de configuración, llamaríamos a la función `makeRecommenderSystemByJson()` de la clase `RecommenderSystemFactory` con la ruta del fichero de configuración:

```java
public RecommenderSystem getRecommenderSystem() {
  //Make new instance of recommender system
  RecommenderSystemFactory factory = new RecommenderSystemFactory();
	factory.makeRecommenderByJson("./configurations/configuration.json");
  
  // Return recommender system
  return factory.getRecommender();
}
```

## Ejecución

Una vez que tenemos el sistema recomendador, podemos utilizar nuestro sistema recomendador. En este ejemplo, vamos a buscar que películas que le podemos recomendador a un usuario de nuestro sistema, en el ejemplo será el usuario 414.

Lo primero que tenemos que obtener del sistema recomendador es cómo son las consultas al sistema. Para ello llamamos al método: `getQuery()` del sistema recomendador. Con este objeto podremos hacer las consultas dentro del sistema recomendador:

```java
public static void main(String[] args) {

  //Get recommender system
  RecommenderSystem recSys = getRecommenderSystem();
	
  //Get query object
  Query query = recSys.getQuery();
  
  ...
}
```

Una vez que tenemos el objeto `Query` lo primero que tenemos que hacer es inicializar la consulta. En nuestro caso, esa inicialización hará que se la query con un valor por defecto de identificador del usuario. A continuación, vamos a asignarle el identificador del usuario para obtener sus películas recomendadas:

```java
public static void main(String[] args) {
	...
  
  //Initialize query
  query.initialize();
  
  // Set user id. in the query object
  long user = 414;
  query.setAttributeValue("userId", user);
  
  ...
}
```

Con la query completa, ya podemos ejecutar nuestro sistema recomendador. Antes de usar el sistema recomendador, es necesario inicializarlo llamando a la función `initRecommender()`. A continuación, llamariamos a la función `recommend()` pasandole como parámetro la consulta. Cuando ya no tengamos que utilizar nuestro sistema recomendador, llamaremos a la función `closeRecommender()` para terminar su ejecución. En nuestro ejemplo esto sería así:

```java
public static void main(String[] args) {
	...
    
  //Initialize recommender system
  recSys.initRecommender();
  
  //Get recommendations from query
  List<RecommenderResult> results = recSys.recommend(query);

  // Close recommender system
  recSys.closeRecommender();
  
  ...
}
```

Por último, ya podemos utilizar los resultados obtenidos del sistema recomendador. En nuestro caso, vamos a imprimir los resultados. La función `main()` completa quedaría de la siguiente manera:

```java
public static void main(String[] args) {
 
 //Get recommender system 
 RecommenderSystem recSys = getRecommender();

 //Get query object
 Query query = recSys.getQuery();

 //Initialize query
 query.initialize();
  
 // Set user id. in the query object
 long user = 414;
 query.setAttributeValue("userId", user);

  //Initialize recommender system
  recSys.initRecommender();
  
  //Get recommendations from query
  List<RecommenderResult> results = recSys.recommend(query);

  // Close recommender system
  recSys.closeRecommender();

  //Print results
  for(RecommenderResult r : results)
    System.out.println(r);
}
```

El ejemplo completo de este sistema recomendador se encuentra dentro del paquete `es.ucm.fdi.gaia.recolibry.example` del proyecto *RecoLibry-Examples*. En concreto el *Test3* configura el sistema recomendador implementando una clase de configuración y el *Test4* usando un fichero de configuración.