RecoLibry-Core es una librería para crear sistemas recomendadores para JAVA. Antes de usar nuestra librería tenemos que comprobar que nuestro equipo tiene el siguiente software instalado:

- [Java SDK 8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- [Apache Maven](https://maven.apache.org/)
- IDE para Java como [Eclipse](https://www.eclipse.org/) o [IntelliJ](https://www.jetbrains.com/idea/)

Una vez que tenemos estos requisitos, podemos crear un sistema recomendador.

## Crear proyecto Maven

En esta sección, vamos a explicar como crear un nuevo proyecto Maven e incluir la librería RecoLibry-Core.

- **Eclipse**:

  Abrimos Eclipse y nos dirigimos a la opción *File>New>Project…* del menú de opciones. A continuación, se nos mostrará una ventana como la siguiente:

  ![New Project window](https://user-images.githubusercontent.com/10074365/58242810-c2775680-7d4f-11e9-9c01-035ddc55e889.png)

  Creamos un proyecto Maven seleccionando *Maven>Maven Project* y el botón *Next*. En la siguiente ventana podremos elegir la localización de nuestro proyecto. Para nuestro ejemplo lo dejaremos en *Use default Workspace location* y volvemos a pulsar el botón *Next*.

  ![Maven Project option](https://user-images.githubusercontent.com/10074365/58242855-d7ec8080-7d4f-11e9-8c36-694b270c1394.png)

  En la siguiene ventana, Eclipse nos muestra distintas plantillas de proyectos Maven que podemos crear.  Seleccionamos la plantilla cuyo artifac id. se llama *maven-archetype-quickstart*.

  ![Basic maven template option](https://user-images.githubusercontent.com/10074365/58242885-e8046000-7d4f-11e9-9694-220943934a41.png)

  Por último, tenemos que configurar nuestro *group id*, por ejemplo *com.recolibry.example*, el *artifact Id.*, por ejemplo *RecommenderSystem* y pulsamos el botón *Finish*.

  ![Maven project data](https://user-images.githubusercontent.com/10074365/58242919-f6eb1280-7d4f-11e9-88e6-142ba0090d9d.png)

  Con estos pasos, se habrá creado el proyecto como se ve en la siguiente imagen:

  ![Project structure](https://user-images.githubusercontent.com/10074365/58242946-05392e80-7d50-11e9-9e6b-75d18c385e5d.png)

- **IntelliJ IDEA**: //TODO

## Importar RecoLibry-Core

A continuación, debemos importar RecoLibry-Core como una dependencia de nuestro proyecto. Para ello, nos dirigimos al fichero `pom.xml` de nuestro proyecto y en la etiqueta `dependencies` añadimos la librería RecoLibry:

```xml
<dependency>
    <groupId>es.ucm.fdi.gaia</groupId>
    <artifactId>RecoLibry-Core</artifactId>
    <version>0.0.2</version>
</dependency>
```

Una vez añadido, actualizamos el proyecto a través de Maven para que importe todas las dependencias. Si RecoLibry-Core se ha instalado correctamente, puede continuar con la [configuración de un sistema recomendador](https://github.com/UCM-GAIA/RecoLibry-Core/wiki/Configuración-de-un-Sistema-Recomendador). 


