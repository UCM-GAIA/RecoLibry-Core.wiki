The complete example is implemented in the [test3](https://github.com/UCM-GAIA/RecoLibry-Examples/tree/master/src/main/java/es/ucm/fdi/gaia/examples/test3) of [RecoLibry-Example](https://github.com/UCM-GAIA/RecoLibry-Examples) repository.
***

In this section, we explain how to configure, deploy and execute a **collaborative filtering recommender system** with *RecoLibry-Core*. This example uses a configuration class to define the recommender system. This example implements a recommender system for movies. To build this recommender system, it is necessary to download the file `ratings.csv` from [Movielens 100K](https://grouplens.org/datasets/movielens/) dataset and insert it in your project.

---
**NOTE**

You have to remove the first line of the `ratings.csv` file.

---

The schema of our project will be as follow:

![Project structure](https://user-images.githubusercontent.com/10074365/58552127-f05a1080-8211-11e9-8867-d603def26c39.png)

Next, we add the RecoLibry-Core in our project adding the dependency in our `pom.xml` file. To remember that you can visit the [Start section](https://github.com/UCM-GAIA/RecoLibry-Core/wiki/Start).

## Configuration

First, we are going to configure the recommender system. This example configures the system implementing a JAVA class. We create a new class called `TestConfiguration` that extends the `RecSysConfiguration` class. It must to implement `generateClass()` and `configure()`:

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

In this example, we don't need to create an auxiliary class. For this reason, the `generateClass()` method will be empty. However, we must define the components to build the collaborative filtering recommender system. To do that, we will implement the `configure()` method.

In RecoLibry-Core, the recommender system configuration consists on to define the components that we will use. RecoLibry-Core uses the library [Guice](https://github.com/google/guice) from Google to build the recommender system. If you need more information about how it works in RecoLibry-Core, you can visit the [Configuration section](https://github.com/UCM-GAIA/RecoLibry-Core/wiki/Configure-Recommender-System).

In our example, we will use the `RecommenderMahoutCFUser` algorithm. This algorithm needs other components that we must define before. These components are a data model, a user similarity function, a neighbourhood component and the number of results to return. We start defining the data model.

Our data model is a `MahoutFileDataModel`. This component needs two attributes that we will bind in the configuration: a file where is saved the ratings and the delimiter used in our CSV file. We write these bindings in our configuration method:

```java
protected void configure() {
  
  //Define file object
  File file = new File(System.getProperty("user.dir") + "/data/ratings.csv");
    
  //Bind file into source parameter of DataModel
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

With these instructions, we have defined all components from `DataModel`. Next, we add an instruction to define that our `DataModel` is a `MahoutFileDataModel`:

```java
protected void configure() {
  ...
    
  //Set DataModel
  bind(DataModel.class)
    .to(MahoutFileDataModel.class);
  
  ...
}
```

In Mahout algorithms, some components are used in many other components. However, we define the binding once. It is because the Guice library will reuse the first binding and it not necessary to define it again.

In Mahout algorithms, some components are used in many other components. However, we define the binding once. It is because the Guice library will reuse the first binding and it not necessary to define it again. For example, DataModel is used in the similarity function, neighbourhood method and the final system. In this case, we only define one binding.

Next, we will complete the user similarity function. We will use the MahoutUserSimilarity component. However, this component needs a DataModel (defined before) and what type of similarity function used. To define the function, we must indicate the name of the function in `TypeUserSimilarity` attribute. This function could be:  `CityBlock`, `Euclidean`, `LogLike`, `Pearson`, `Spearman`, `Tanimoto` y `UncenteredCosine`. In this example, we will use the Euclidean function. When we implement this, we can define the binding of the User similarity function:

```java
protected void configure() {
  ...
   
  //Set Euclidean as similarity function
  bind(String.class)
    .annotatedWith(Names.named("TypeUserSimilarity"))
    .toInstance("Euclidean");
      
 	//Set similarity function
 	bind(UserSimilarity.class)
   .to(MahoutUserSimilarity.class);
  ...
}
```

After the definition of the similarity function, we must define how to apply the Nearest-Neighborhood algorithm. In this example, we use the `MahoutUserNeighborhood` and it needs 5 components: a similarity function, a data model, type of algorithm, number of users to return and a threshold. The first two components are defined before. We must define the other three components. Our type of algorithm will be a `NearestN`, it's mean, the algorithm will calculate the recommendation using the N nearest users. Next, we define how many users we want to use. In this case 5 users. Our example doesn't use the last component. For this reason, we define it with a value 0. Then, we write the next code:

```java
protected void configure() {
  ...
 
  //Set NearestN as a method to retrieve the neighborhood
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
    
	...
}
```

Next, we can define the neighborhood component that we will use in our system:

```java
protected void configure() {
  ...
  
  //Set Neighborhood algorithm
  bind(UserNeighborhood.class)
  	.to(MahoutUserNeighborhood.class);
  
  ...
}
```

The next step is to define the maximum number of recommendations that we want to obtain from the system. We set this value in 15. Finally, we can define the algorithm and the query that the recommender system will use:

```java
protected void configure() {
  ...
  
  //Set max. number of recommendarions to return
  bind(Integer.class)
    .annotatedWith(Names.named("numResults"))
    .toInstance(15);
  
  //Set recommender algorithm
  bind(RecommenderAlgorithm.class)
  	.to(RecommenderMahoutCFUser.class);

	//Bind the query class used in the recommender system
	bind(Query.class)
		.to(MahoutCFUserQuery.class);
}
```

We complete all the configuration of our recommender system. If you need to check your configuration, in the [RecoLibry-Examples](https://github.com/jljorro/RecoLibry-Examples) repository you have the complete configuration. Next, we can create a new instance of our recommender system.

## Build a recommender system

For the next steps, we will create a new class called Main. This class will contain a static method to get an instance of our recommender system and the main method to execute it:

```java
public class Main {

	public static RecommenderSystem getRecommender() {
	
	}
	
	public static void main(String[] args) {
	
	}

}
```

In this section, we will complete the method to obtain an instance of the system. In this method, we will create an object of the `TestConfiguration` class. Next, we will create the recommender system using the `RecommenderSystemFactory`. To do that, we call the method `makeRecommender()` with our configuration. Finally, we return the system created:

```java
public static RecommenderSystem getRecommenderSystem() {
  //Object with recommender system configuration
  RecSysConfiguration configuration = new TestConfiguration();
  
  //Make new instance of recommender system
  RecommenderSystemFactory factory = new RecommenderSystemFactory();
	factory.makeRecommender(configuration);
  
  // Return recommender system
  return factory.getRecommender();
}
```

Now, we can execute our recommender system.

## Execute a recommender system

Finally, we can run our recommender system configured before. In this example, we will ask our system which movies recommend to the user with identity number 414.

First, we call the method to obtain the recommender system that we will execute. Next, we call the method `getQuery()` in our recommender system. It returns the query object that can use in our system:

```java
public static void main(String[] args) {

  //Get recommender system
  RecommenderSystem recSys = getRecommenderSystem();
	
  //Get query object
  Query query = recSys.getQuery();
  
  ...
}
```

Next, we need to prepare our query before to execute in our recommender system. To do that, we call the query method initialize(). After that, we add the user identity in the attribute `userId` of the query:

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

At this moment, our query contains all information and we can send it to the recommender system. Before executing the recommender system, we must call the function `initRecommender()`. Next, we execute the method `recommend()` with the query object completed before. Finally, if we don't need to execute the recommender system again, we can finish its execution calling the method `closeRecommender()`. Our example has the next instructions:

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

Finally, we print the result of our recommender system:

```java
public static void main(String[] args) {
  ...
  
  // Print the result of recommender system
  for(RecommenderResult r : results)
    System.out.println(r);
}
```