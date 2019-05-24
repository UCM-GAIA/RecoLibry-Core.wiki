RecoLibry-Core is a library to build recommender systems in JAVA. Before to develop a new recommender system, you should check that your computer has the following software:

- [Java SDK 8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- [Apache Maven](https://maven.apache.org/)
- IDE for Java like [Eclipse](https://www.eclipse.org/) o [IntelliJ](https://www.jetbrains.com/idea/)

When we check that our computer applies these requirements, we can create a project to build a recommender system.

## Create Maven project

In this section, we explain how create a new Maven project and how we can include the *RecoLibry-Core* library in our project.

- **Eclipse**:

  Open Eclipse IDE and go to *File>New>Project…* option in the menu. Next, it shows a window like this:

  ![New Project window](https://user-images.githubusercontent.com/10074365/58242810-c2775680-7d4f-11e9-9c01-035ddc55e889.png)

  In this window, we select *Maven>Maven Project* and the button *Next* to make a new maven project. In the next window, we can select the project location in our computer. For this example, we select th *Use default Workspace location* option and we press the *Next* button.

  ![Maven Project option](https://user-images.githubusercontent.com/10074365/58242855-d7ec8080-7d4f-11e9-8c36-694b270c1394.png)

  Now, Eclipse show us diferents Maven projetcs templates that we can create. To create a simple project, we will select the template with the value  of artifact id. is *maven-archetype-quickstart*. Then, we press the *Next* button.

  ![Basic maven template option](https://user-images.githubusercontent.com/10074365/58242885-e8046000-7d4f-11e9-9694-220943934a41.png)

  Finally, we insert the *Group Id* and *Artifact Id* values for our project. Insert this information and press the *Finish* button.

  ![Maven project data](https://user-images.githubusercontent.com/10074365/58242919-f6eb1280-7d4f-11e9-88e6-142ba0090d9d.png)

  When the project is created, you can watch a project structure like this:

  ![Project structure](https://user-images.githubusercontent.com/10074365/58242946-05392e80-7d50-11e9-9e6b-75d18c385e5d.png)

- **IntelliJ IDEA:**

## Import RecoLibry-Core in project

Next, we need to add RecoLibry-Core as a dependency of our project. To do that, we edit the `pom.xml` file and, into `dependencies` tag, we include the next code:

```xml
<dependency>
    <groupId>es.ucm.fdi.gaia</groupId>
    <artifactId>RecoLibry-Core</artifactId>
    <version>0.0.2</version>
</dependency>
```

When we add the dependency, we save the project and we update using Maven. Maven add all dependencies added in `pom.xml` file. If RecoLibry-Core is added correctly, you can continue with the [recommender system configuration]().