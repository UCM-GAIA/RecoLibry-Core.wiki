En esta sección, vamos a explicar cómo hacer un sistema recomendador basado en contenido usando **RecoLibry-Core**. En esta sección construiremos un sistema recomendador de películas que utilizará los géneros de las películas para buscar películas que le puedan gustar a un usuario según los géneros que le han gustado antes. Para este recomendador usaremos el dataset de [Movielens 100K](https://grouplens.org/datasets/movielens/), en concreto el fichero `movies.csv`.

## Configuración

En primer lugar, vamos a explicar cómo configurar nuestro sistema recomendador. En esta sección, explicaremos las dos formas que existen para configurar nuestro sistema.

### Extender `RecSysConfiguration`

Comenzaremos creando la clase para configurar el sistema recomendador. Esto se hace creando una clase que extienda a la clase abstracta `RecSysConfiguration`. Para nuestro ejemplo la llamaremos `TestConfiguration`.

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

Como podemos observar, nuestra clase debe implementar 2 funciones `generateClass()` y `configure()`. En este caso, implementaremos `generateClass()` para crear una clase llamada `MovieDescription` donde se guardará la información de todas las películas. Esta clase tendrá tres atributos según el fichero `movies.csv`:

- `id`: Identificador de la película, de tipo `Integer`.
- `title`: Nombre de la película, de tipo `String`.
- `genres`: Lista de géneros que contiene la película, de tipo `List<String>` 

A continuación, veremos los pasos para configurar el sistema recomendador.

#### Generar una nueva clase

Para definir la nueva clase, debemos definir en que paquete la va a crear el sistema y que nombre le vamos a dar. Para ello vamos a crear 2 atributos estáticos en `TestConfiguration` donde guardaremos esta información:

```java
public class TestConfiguration extends RecSysConfiguration {

  private static final String PACKAGE_NAME = "es.ucm.fdi.gaia.recolibry.test";
  private static final String CLASS_NAME = "MovieDescription"; 

  ...
}
```

A continuación, tenemos que definir los atributos que tendrá nuestra nueva clase. Para ello tenemos que: 1) definir el nombre del atributo; y 2) añadir el atributo a la lista de atributos. Para el primer paso, debemos crear un array de tipo `String` con 2 posiciones. La primera de las posiciones tendrá el nombre del atributo y la segunda posición el tipo:

```java
String[] attribute = new String[] {name_attribute, type_attribute}
```

Los tipos permitidos son: `Integer`, `Double`, `Float`, `String`,  `Boolean` y `List<>`. Al definir el tipo `List<>`, solo es necesario especificar el tipo del que será la lista. Una vez definidos los atributos, los añadimos en 2 listas: una para atributos de tipos simples y otra lista para los atributos de tipo lista. Vamos a ver esto con el sistema recomendador del ejemplo.

Definimos los atributos de tipo simple que, en nuestro caso, son `id` que es de tipo `Integer` y `title` que es de tipo `String`. Además, guardamos estos atributos en una lista que pasaremos más adelante al constructor de la clase. Escribimos las siguientes instrucciones en la función `generateClass`:

```java
@Override
protected void generateClass() {

  // Define single type attributes with their names and types.
  String[] attr1 = new String[] {"id", "Integer"};
  String[] attr2 = new String[] {"title", "String"};
  
  // Add single type attributes in a list
  List<String[]> attributes = new ArrayList<>();
  attributes.add(attr1);
  attributes.add(attr2);
  
  ...
}
```

Repetimos el proceso con los atributos de tipo lista. Como hemos dicho antes, solo es necesario especificar el tipo del que será la lista, en nuestro caso `String`. Estos atributos se añaden en una lista diferente:

```java
@Override
protected void generateClass() {
  ...
  
  // Define list type attributes with their names and types.
  String[] attr3 = new String[] {"genres", "String"};
  
  // Add list type attributes in a different list.
  List<String[]> attributesList = new ArrayList<>();
  attributesList.add(attr3);
  
  ...
}
```

A continuación, pasamos esta información a un objeto de tipo `ClassGenerator`. Esta clase funciona con la librería *Jiowa Code Generator*. Por este motivo, cargamos una configuración que viene incluido en *RecoLibry-Core*. Una vez que creamos un objeto `ClassGenerator` con la configuración de *Jiowa*, le pasamos la información de la clase que queremos crear:

```java
@Override
protected void generateClass() {
  ...
  
  // Load Jiowa configuration included in RecoLibry-Core.
  JiowaCodeGenConfig config = new JiowaCodeGenConfig("codegen.properties");
  
  // Add all information to ClassGenerator object.
  ClassGenerator classGenerator = new ClassGenerator(config);
  classGenerator.setClassName(CLASS_NAME);
  classGenerator.setPackageName(PACKAGE_NAME);
  classGenerator.setAttributes(attributes);
  classGenerator.setAttributesList(attributesList);
  
  ...
}
```

Por último, configuramos el motor de *Jiowa* para que cree una nueva clase a partir de la configuración que le hemos pasado. Además, definimos la ruta donde queremos que cree el fichero `.java`:

```java
@Override
protected void generateClass() {
	...
    
  // Build the new class with Jiowa engine and the class configuration.
  JiowaCodeGeneratorEngine engine = new JiowaCodeGeneratorEngine(classGenerator);
  engine.start();

  // Save the java file in our project.
  file = System.getProperty("user.dir").replace("\\","/") + "/src/main/java/" + PACKAGE_NAME.replace(".", "/") + "/" + CLASS_NAME + ".java";
  file.replace("/", System.getProperty("path.separator"));
}
```

Con esto habríamos definido la clase que almacenará la información de las películas. A continuación, completaremos la configuración del sistema recomendador.

#### Configurar componentes

La configuración del sistema recomendador consiste en definir qué componentes vamos a utilizar en nuestro sistema recomendador. *RecoLibry-Core* utiliza la librería *Guice* de Google que facilita la construcción del sistema recomendador.

Para construir el sistema recomendador tendremos 2 instrucciones principales. La primera es definir que un componente del sistema recomendador será enlazar un componente del sistema recomendador a través de una clase. Por ejemplo, si queremos enlazar que nuestro algoritmo de recomendación será la clase `RecommenderJColibri`, la instrucción necesaria será:

```java
bind(RecommenderAlgorithm.class).to(RecommenderJColibri.class);
```

Como vemos en la función `bind()` ponemos el componente del recomendador que queremos definir. En nuestro caso es `RecommenderAlgorithm`. A continuación, utilizamos la función `to()` para indicar con qué clase la vamos a enlazar. Esta forma se utiliza si queremos enlazar una clase. En cambio, si queremos enlazar una instancia deberemos usar la siguiente instrucción:

```java
String path = System.getProperty("user.dir") + "/csv/movies.csv"
  
bind(String.class)
  .annotatedWith(Names.named("fileName"))
  .toInstance(path);
```

En este caso, queremos enlazar un componente usando un objeto concreto. Para ello debemos crear el objeto que enlazaremos, en este caso la ruta del fichero `path`. A continuación, usaremos la función `bind()` con el tipo del objeto que vamos a enlazar, en este caso es `String`. Además, usamos la instrucción `annotedWith()` para indicar qué componente vamos a enlazar. En el ejemplo vamos a enlazar el componente `fileName`. Y por último, le enlazamos el objeto que hemos creado con la instrucción `toInstance()`.

Estos son los 2 tipos de enlaces que vamos a utilizar al construir nuestro sistema recomendador. El uso de unos u otros dependerá de cómo hay que construir el componente del sistema. Para ello, es necesario consultar la documentación del componente que queremos crear.

Vamos a configurar nuestro sistema recomendador. En primer lugar, llamaremos a las funciones para que generen la clase `MovieDescription` y la compile. Además, guardaremos en una variable la clase para poder enlazarla con el componente correspondiente:

```java
protected void configure() {
  //Build MovieDescription class
  generateClass();
  
  //Compile the class
  compile();
  
  //Save the class object in a variable
  Class<?> clazz = Class.forName(PACKAGE_NAME + "." + CLASS_NAME);
  ...  
}
```

El algoritmo que vamos a utilizar es `RecommenderJColibri`. Este algoritmo necesita de otros componentes extras como son un conector y funciones de similitud. Comenzaremos definiendo el conector. Para este ejemplo, todas las películas están en un fichero CSV. Por lo que vamos a construir un conector de CSV (`CSVConnector`). Este conector necesita 3 elementos: un `BeansFactory` que convierte los datos del CSV en objetos Java Bean, el nombre del fichero y un valor de tipo `boolean` que indica si el fichero CSV tiene una fila con los nombres de las columnas. Los 3 elementos van a ser enlaces a objetos, por lo que tendremos el siguiente código:

```java
protected void configure() {
  ...
  
  //Configure BeansFactory to make MovieDescription objects
  BeansFactory factory = new BeansFactory(clazz);
  
  //Add BeanFactory to CSVConnector
  bind(BeansFactory.class)
    .annotatedWith(Names.named("beansFactory"))
    .toInstace(factory);
  
  //Define the file path
  String path = System.getProperty("user.dir") + "/csv/movies.csv"
  
  bind(String.class)
    .annotatedWith(Names.named("fileName"))
    .toInstance(path);
  
  //Set that movies.csv contains title row
   bind(Boolean.class)
     .annotatedWith(Names.named("existTitleRow"))
     .toInstance(true);
   
  ...  
}
```

Como podemos observar, ya tendríamos definidos todos los elementos que necesita el `CSVConnector`. Ahora, enlazaremos el conector del `RecommenderJColibri`  a la clase `CSVConnector`:

```java
protected void configure() {
  ...

  //Link CSVConnector with Connector of RecommenderJColibri
  bind(Connector.class)
    .to(CSVConnector.class);
  
  ...  
}
```

Otro de los elementos que necesita nuestro recomendador son funciones de similitud. En jCOLIBRI se definen 2 tipos de similitud: una similitud global, que devuelve la similitud entre 2 objetos; y una o varias similitudes locales, que devuelven la similitud entre el mismo atributo de 2 objetos. Para nuestro ejemplo, queremos definir una función de similitud entre la lista de géneros de una película y la lista de géneros del perfil del usuario. Esta función de similitud no existe por defecto en la librería de jCOLIBRI. Por este motivo, hemos creado una clase llamada `GenresSimilarity` que implementa la interfaz `LocalSimilarityFunction` para comparar la similitud entre 2 listas de géneros. La clase resultante es la siguiente:

```java
public class GenresSimilarity implements LocalSimilarityFunction {
	
	public double compute(Object caseObject, Object queryObject) throws NoApplicableSimilarityFunctionException {
		List<String> caseGenres = (List<String>) caseObject;
		List<String> queryGenres = (List<String>) queryObject;
		
		double equal = 0;
		double totalGenres = 0;
		
		for(int i=0; i<caseGenres.size(); i++)
			for(int j=0; j<queryGenres.size(); j++)
				if (caseGenres.get(i).equals(queryGenres.get(j)))
					equal++;
		
		totalGenres = caseGenres.size() + queryGenres.size() - equal;
		
		return equal / totalGenres;
	}

	public boolean isApplicable(Object caseObject, Object queryObject) {
		if (caseObject != null && queryObject != null && 
				caseObject instanceof List && queryObject instanceof List)
			return true;
		else
			return false;
	}

}
```

Esta será la única función de similitud local que usaremos en nuestro sistema recomendador. Para enlazar las funciones de similitud local se utiliza la clase `LocalSimilarityConfiguration`. Este objeto necesita 3 parámetros: el atributo al que se aplica la similitud, el objeto java bean al que se aplica la similitud y la función local de similitud. Todas estas configuraciones se almacenan en una lista que será enlazada al algoritmo:

```java
protected void configure() {
  ...
    
  //Configure the list of local similarity functions
  List<LocalSimilarityConfiguration> configurations = new ArrayList<LocalSimilarityConfiguration>();
	LocalSimilarityConfiguration conf = new LocalSimilarityConfiguration("genres", clazz, new GenresSimilarity());
	configurations.add(conf);
  
  //Link local similarity functions
  bind(new TypeLiteral<List<LocalSimilarityConfiguration>>() {})
		.toInstance(configurations);
  
  ...
}
```

Para la función de similitud global, usaremos la clase `Average` incluida en jCOLIBRI. Este enlace será a través de la clase:

```java
protected void configure() {
  ...
    
  //Link global similarity function
  bind(GlobalSimilarityFunction.class)
		.to(Average.class);
    
  ...
}
```

El último elemento que necesitamos definir en el sistema recomendador es cuántas películas queremos recuperar para la recomendación. Esto se hace enlazando el número de películas del algoritmo:

```java
protected void configure() {
  ...
  
  //Link the number of results to recover
  bind(Integer.class)
    .annotatedWith(Names.named("N-Results"))
    .toInstance(10);
    
  ...
}
```

Una vez que hemos definido todos los componentes auxiliares del algoritmo `RecommenderJColibri` enlazaremos este algoritmo al componente `RecommenderAlgorithm` del sistema recomendador:

```java
protected void configure() {
  ...
  
  //Link the algorithm to use in RecoLibry
  bind(RecommenderAlgorithm.class)
    .to(RecommenderJColibri.class);
    
  ...
}
```

Por último, tenemos que definir la `Query` que va a utilizar el sistema recomendador. En este caso será la clase `QueryJColibri`. Este tipo de query necesita conocer que tipo de objeto Bean va a contener. Por este motivo, le enlazamos el nombre de la clase `MovieDescription` como instancia:

```java
protected void configure() {
  ...
  
  //Link the name of Java Bean Class (MovieDescription)
  bind(String.class)
    .annotatedWith(Names.named("BeanClass"))
    .toInstance(PACKAGE_NAME + "." + CLASS_NAME);

  //Link the query class used in the recommender system
  bind(Query.class)
    .to(QueryJColibri.class);
}
```

Todas las instrucciones del método `configure()` estarán dentro de un bloque try-catch para poder capturar las 2 excepciones que nos puede devolver el código: `ClassNotFoundException` y `IOException`. El resultado final será el siguiente:

```java
protected void configure() {
  
  try {
    
    //Build MovieDescription class
    generateClass();

    //Compile the class
    compile();

    //Save the class object in a variable
    Class<?> clazz = Class.forName(PACKAGE_NAME + "." + CLASS_NAME);
    
    //Configure BeansFactory to make MovieDescription objects
    BeansFactory factory = new BeansFactory(clazz);

    //Add BeanFactory to CSVConnector
    bind(BeansFactory.class)
      .annotatedWith(Names.named("beansFactory"))
      .toInstance(factory);

    //Define the file path
    String path = System.getProperty("user.dir") + "/csv/movies.csv";

    bind(String.class)
      .annotatedWith(Names.named("fileName"))
      .toInstance(path);

    //Set that movies.csv contains title row
     bind(Boolean.class)
       .annotatedWith(Names.named("existTitleRow"))
       .toInstance(true);
    
    //Link CSVConnector with Connector of RecommenderJColibri
    bind(Connector.class)
      .to(CSVConnector.class);
    
    //Configure the list of local similarity functions
    List<LocalSimilarityConfiguration> configurations = new ArrayList<LocalSimilarityConfiguration>();
    LocalSimilarityConfiguration conf = new LocalSimilarityConfiguration("genres", clazz, new GenresSimilarity());
    configurations.add(conf);

    //Link local similarity functions
    bind(new TypeLiteral<List<LocalSimilarityConfiguration>>() {})
      .toInstance(configurations);
    
    //Link global similarity function
    bind(GlobalSimilarityFunction.class)
      .to(Average.class);
    
    //Link the number of results to recover
    bind(Integer.class)
      .annotatedWith(Names.named("N-Results"))
      .toInstance(10);
    
    //Link the algorithm to use in RecoLibry
    bind(RecommenderAlgorithm.class)
      .to(RecommenderJColibri.class);
    
    //Link the name of Java Bean Class (MovieDescription)
  	bind(String.class)
    	.annotatedWith(Names.named("BeanClass"))
    	.toInstance(PACKAGE_NAME + "." + CLASS_NAME);

  	//Link the query class used in the recommender system
  	bind(Query.class)
    	.to(QueryJColibri.class);
    
  } catch (ClassNotFoundException e) {
    e.printStackTrace();
  } catch (IOException e) {
    e.printStackTrace();
  }

}
```

Esta configuración se puede hacer utilizando un fichero JSON. A continuación, explicamos cómo construir el fichero de configuración.

### Fichero de configuración

Otra opción, en vez de crear una clase para configurar el sistema recomendador, es crear un fichero de configuración de tipo *JSON*. El fichero contendrá 2 elementos principales: `generateClass` y `configuration`. Cada elemento permite definir las funciones `generateClass()` y `configure()` vistas en el apartado anterior.

Para generar una clase nueva debemos definir el elemento `generateClass` con un objeto con los siguientes atributos:

- `packageName`: String con el nombre del paquete donde se creará la clase.
- `className`: nombre de la clase que se va a crear.
- `attributes`: lista con todos los atributos de tipos simples. Cada atributo se define con un objeto con 2 datos:
  - `name`: nombre del atributo.
  - `type`: tipo del atributo.
- `attributeList`: lista con todos los atributos de tipo lista. Los datos que hay que definir por cada atributo son:
  - `name`: nombre del atributo.
  - `type`: tipo de la lista del atributo.

Para nuestro ejemplo, tendremos lo siguiente:

```json
{
  "generateClass": {
		"packageName": "es.ucm.fdi.gaia.recolibry.examples.test2",
		"className": "MovieDescription",
		"attributes": [
			{
				"name": "id",
				"type": "Integer"
			},
			{
				"name": "title",
				"type": "String"
			}
		],
		"attributeList": [
			{
				"name": "genres",
				"type": "String"
			}
		]
	},
  ...
}
```

Para la configuración, tendremos que definir todos los enlaces. Todos los enlaces se hacen definiendo objetos con los siguientes atributos:

- `type`: tipo del enlace que se está definiendo. Puede ser `Class` si es de tipo clase o `Instance` si es una instancia.
- `bind`: paquete y nombre del componente al que vamos a enlazar un elemento.
- `annotated`: anotación que tiene el enlace. Si no tiene anotación pondremos `null`.
- `to`: clase o instancia que vamos a enlazar al elemento `bind`.

Todos los enlaces que pongamos estarán dentro de una lista. Además, en este sistema recomendador, tenemos que definir la las configuraciones de las funciones de similitud local. Para ello, el enlace tiene un atributo más: `similarities` que contiene una lista con objetos con los siguientes atributos:

- `attribute`: nombre del atributo al que se le va a aplicar la función de similitud.
- `class`: paquete y clase a la que pertenece ese atributo.
- `similarities`: paquete y clase donde está definida la función de similitud.

En nuestro ejemplo, la configuración sería la siguiente:

```json
{
	...
	"configure": [
		{
			"type": "Class",
			"bind": "es.ucm.fdi.gaia.recolibry.api.RecommenderAlgorithm",
			"annotated": null,
			"to": "es.ucm.fdi.gaia.recolibry.implementations.jcolibri.RecommenderJColibri"
		},
		{
			"type": "Class",
			"bind": "es.ucm.fdi.gaia.recolibry.api.Query",
			"annotated": null,
			"to": "es.ucm.fdi.gaia.recolibry.implementations.jcolibri.QueryJColibri"
		},
		{
			"type": "Instance",
			"bind": "java.lang.String",
			"annotated": "fileName",
			"to": "./csv/movies.csv"
		},
		{
			"type": "Instance",
			"bind": "java.lang.Boolean",
			"annotated": "existTitleRow",
			"to": true
		},
		{
			"type": "Class",
			"bind": "es.ucm.fdi.gaia.jcolibri.cbrcore.Connector",
			"annotated": null,
			"to": "es.ucm.fdi.gaia.recolibry.implementations.jcolibri.CSVConnector"
		},
		{
			"type": "Instance",
			"bind": "java.lang.Integer",
			"annotated": null,
			"to": 10
		},
		{
			"type": "Class",
			"bind": "es.ucm.fdi.gaia.jcolibri.method.retrieve.NNretrieval.similarity.GlobalSimilarityFunction",
			"annotated": null,
			"to": "es.ucm.fdi.gaia.jcolibri.method.retrieve.NNretrieval.similarity.global.Average"
		},
		{
			"type": "LocalSimilarity",
			"bind": "LocalSimilarityConfiguration",
			"annotated": null,
			"to": null,
			"similarities": [{
				"attribute": "genres",
				"class": "es.ucm.fdi.gaia.recolibry.examples.test2.MovieDescription",
				"similarities": "es.fdi.ucm.gaia.recolibry.examples.test1.GenresSimilarity"
			}]
		}
	]
}
```

El fichero de configuración resultante sería:

```json
{
	"generateClass": {
		"packageName": "es.ucm.fdi.gaia.recolibry.examples.test2",
		"className": "MovieDescription",
		"attributes": [
			{
				"name": "id",
				"type": "Integer"
			},
			{
				"name": "title",
				"type": "String"
			}
		],
		"attributeList": [
			{
				"name": "genres",
				"type": "String"
			}
		]
	},
	"configure": [
		{
			"type": "Class",
			"bind": "es.ucm.fdi.gaia.recolibry.api.RecommenderAlgorithm",
			"annotated": null,
			"to": "es.ucm.fdi.gaia.recolibry.implementations.jcolibri.RecommenderJColibri"
		},
		{
			"type": "Class",
			"bind": "es.ucm.fdi.gaia.recolibry.api.Query",
			"annotated": null,
			"to": "es.ucm.fdi.gaia.recolibry.implementations.jcolibri.QueryJColibri"
		},
		{
			"type": "Instance",
			"bind": "java.lang.String",
			"annotated": "fileName",
			"to": "./csv/movies.csv"
		},
		{
			"type": "Instance",
			"bind": "java.lang.Boolean",
			"annotated": "existTitleRow",
			"to": true
		},
		{
			"type": "Class",
			"bind": "es.ucm.fdi.gaia.jcolibri.cbrcore.Connector",
			"annotated": null,
			"to": "es.ucm.fdi.gaia.recolibry.implementations.jcolibri.CSVConnector"
		},
		{
			"type": "Instance",
			"bind": "java.lang.Integer",
			"annotated": null,
			"to": 10
		},
		{
			"type": "Class",
			"bind": "es.ucm.fdi.gaia.jcolibri.method.retrieve.NNretrieval.similarity.GlobalSimilarityFunction",
			"annotated": null,
			"to": "es.ucm.fdi.gaia.jcolibri.method.retrieve.NNretrieval.similarity.global.Average"
		},
		{
			"type": "LocalSimilarity",
			"bind": "LocalSimilarityConfiguration",
			"annotated": null,
			"to": null,
			"similarities": [{
				"attribute": "genres",
				"class": "es.ucm.fdi.gaia.recolibry.examples.test2.MovieDescription",
				"similarities": "es.fdi.ucm.gaia.recolibry.examples.test1.GenresSimilarity"
			}]
		}
	]
}
```

Una vez que hemos configurado el sistema recomendador, ya sea extendiendo la clase `RecSysConfiguration` o creando un fichero de configuración, podemos construir una instancia de dicho sistema.

## Crear instancia del sistema

En esta sección vamos a explicar como crear una instancia del sistema recomendador que hemos definido anteriormente. Para separarlo de la configuración, vamos a crear una clase `TestRecSys`. Vamos a crear un método para crear el sistema recomendador llamado `getRecommenderSystem()`. Este método devolverá un sistema recomendador a partir de una de las configuraciones que hayamos creado. En el caso de que hayamos creado una clase para la configuración, crearíamos un objeto de esa clase y se la crearíamos el sistema usando el método `makeRecommender()` de la clase `RecommenderSystemFactory`:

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

En el caso de que hubiésemos creado un fichero de configuración, llamariamos a la función `makeRecommenderSystemByJson()` de la clase `RecommenderSystemFactory` con la ruta del fichero de configuración:

```java
public RecommenderSystem getRecommenderSystem() {
  //Make new instance of recommender system
  RecommenderSystemFactory factory = new RecommenderSystemFactory();
	factory.makeRecommenderByJson("./configurations/configuration.json");
  
  // Return recommender system
  return factory.getRecommender();
}
```

## Ejecutar sistema recomendador

Una vez que tenemos el sistema recomendador, podemos utilizar nuestro sistema recomendador. En este ejemplo, vamos a buscar qué películas le podemos recomendar a un usuario que le gustan las películas con los géneros de: *Aventuras*, *Fantasia* y *Infantil*.

Lo primero que tenemos que obtener del sistema recomendador es como son las consultas al sistema. Para ello llamamos al método: `getQuery()` del sistema recomendador. Con este objeto podremos hacer consultas dentro del sistema recomendador:

```java
public static void main(String[] args) {

  //Get recommender system
  RecommenderSystem recSys = getRecommenderSystem();
	
  //Get query object
  Query query = recSys.getQuery();
  
  ...
}
```

Una vez que tenemos el objeto `Query` lo primero que tenemos que hacer es inicializar la consulta. En nuestro caso, esa inicialización hará que se inicialice un objeto `MovieDescription` vacio dentro de la query. A continuación, vamos a añadir esos generos al atributo `genres` de la consulta:

```java
public static void main(String[] args) {
	...
  
  //Initialize query
  query.initialize();
  
  //Add genres in our query
  String[] genresArray = new String[]{"Adventure", "Children", "Fantasy"};
  List<String> genres = new ArrayList<>(Arrays.asList(genresArray));
  query.setAttributeValue("genres", genres);
  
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
	RecommenderSystem recSys = getRecommenderSystem();
	
	//Get query object
	Query query = recSys.getQuery();
  
  //Initialize query
  query.initialize();
  
  //Add genres in our query
  String[] genresArray = new String[]{"Adventure", "Children", "Fantasy"};
  List<String> genres = new ArrayList<>(Arrays.asList(genresArray));
  query.setAttributeValue("genres", genres);
    
  //Initialize recommender system
  recSys.initRecommender();
  
  //Get recommendations from query
  List<RecommenderResult> results = recSys.recommend(query);

  // Close recommender system
  recSys.closeRecommender();
  
  // Print the result of recommender system
  for(RecommenderResult r : results)
    System.out.println(r);
}
```

El ejemplo completo de este sistema recomendador se encuentra dentro del paquete `es.ucm.fdi.gaia.recolibry.example` del proyecto *RecoLibry-Examples*. En concreto el *Test1* configura el sistema recomendador implementando una clase de configuración y el *Test2* usando un fichero de configuración.