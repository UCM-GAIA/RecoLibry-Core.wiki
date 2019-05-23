En esta sección vamos a explicar cómo crear una instancia del sistema recomendador que hemos definido anteriormente. Para separarlo de la configuración, vamos a crear una clase `TestRecSys`. Vamos a crear un método estático para crear el sistema recomendador llamado `getRecommenderSystem()`. Este método devolverá un sistema recomendador a partir de una de las configuraciones que hayamos creado. En el caso de que hayamos creado una clase para la configuración, crearíamos un objeto de esa clase y usamos el método `makeRecommender()` de la clase `RecommenderSystemFactory` para crear una instancia del sistema recomendador:

```java
public RecommenderSystem static getRecommenderSystem() {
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
public RecommenderSystem static getRecommenderSystem() {
  //Make new instance of recommender system
  RecommenderSystemFactory factory = new RecommenderSystemFactory();
  factory.makeRecommenderByJson("./configurations/configuration.json");
  
  // Return recommender system
  return factory.getRecommender();
}
```
Con esto tendríamos la instancia del sistema recomendador. Continua con [Ejecución de Sistema Recomendador](https://github.com/UCM-GAIA/RecoLibry-Core/wiki/Ejecuci%C3%B3n-del-Sistema-Recomendador).