There are 2 techniques to create a recommender system in RecoLibry-Core.   The first one is creating a new class that extends the `RecSysConfiguration` class. The second technique is creating a configuration file in JSON format.

The first method is the best option for users who prefer to work with JAVA. In this case, all links of components will implement using Google´s framework called [Guice](https://github.com/google/guice). Moreover, this option allows for better control of the instances created in a recommender system. It is the best option if we want to implement components not included in RecoLibry-Core.

On the other hand, the configuration file simplifies the way to define a recommender system. It is the best way to make a recommender system using components of *RecoLibry-Core*. Moreover, if we made a visual tool to build recommender systems, it can return this configuration file and send to RecoLibry-Core.

Next, we explain how to configure a recommender system with both methods.

## Extend `RecSysConfiguration`

As we explained before, the first method is making a class that extends the RecSysConfiguration class. This class must implement 2 methods from RecSysConfiguration: generateClass and configure. The class template is:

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

The main goal of `generateClass()` is building an auxiliary class for the recommender system. For example, we can implement this function to build a bean class that saves the items´ descriptions. It is usefully in content-based recommender systems. On the other hand, we declare the components to link for the recommender system in `configure()`.

If we need to implement a new class, the first instructions to add in configure is: `compile()` to build the class, `compile()` to compile the new class, and save the new class in a variable. The compile function is inherited from `RecSysConfiguration` class. If we implemented the generated class function, our configure method should start as follow:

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

The next steps to add in configure is to define all links between components used in our recommender systems. There are two link types, depending on the component requirement: class links and instance links. The first one is used to define that one class will substitute a parent class. For example, this is used to specify the algorithm of the recommender system:

```java
bind(RecommenderAlgorithm.class)
  .to(RecommenderJColibri.class);
```

On the other hand, if we want to link a concrete object or value, we will use the instance link as follow:

```java
Object instance = new Object()
  
bind(Object.class)
  .annotatedWith(Names.named(ANNOTATION_OF_COMPONENT))
  .toInstance(instance);
```

As we can observe, these links type contains an annotation. The reason for that is because many of these links are the same type, for example, `String` type. For this reason, we tagged all instances links to difference each link in *RecoLibry-Core*. We should read the documentation to know the type and annotation of each link because it depends on each component of the recommender system.

In addition, some components could need other components. It depends on the recommender algorithm selected. The best way is looking up the documentation of each component that we want to add.

## Make a configuration file

Another option to configure a recommender system is using a `json` file. The configuration file should contain two elements to define the functions explained before:

- `generateClass` it contains the information of the auxiliary class to create.
- `configure` it contains a list of all components links to build the recommender system.

In case to build a new class, the generate class object will be a JSON object with the next attributes:

- `packageName`: package name where will be created the new auxiliary class.
- `className`: class name of the auxiliary class to create.
- `attributes`: a list that contains all attributes with a simple type (`Integer`, `Double`, `Float`, `String`, `Boolean`) included in the auxiliary class. Each attribute will contain a `name` value and a `type` value.
- `attributesList`: a list that contains all attributes with `List<>` type. Just like simple attributes, the list attributes has a `name` value, with the name of the attribute, and `type` value with the type of the `List<>`.

The `generateClass` format to make a new class is:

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

Next, we define all links to build the recommender system. These links are defining in configure object. Every link is included in a list:

```json
"configure": [
  BIND_TO_1,
  BIND_TO_2,
  ...
]
```

Each link is an object with the following attributes:

- `type`: link type. Its value can be `Class` to define a link class or `Instance` if define an instance link.
- `bind`: package and class that will be replaced.
- `annotated`: link annotation. If the link hasn't got an annotation, the value must be `null`.
- `to`: class or instance that we will link to `bind` element.

There are some links that contain more properties, for example links to define similarity functions in content-based recommender systems. To know what attributes are in a component, you should review this component in the Javadoc.