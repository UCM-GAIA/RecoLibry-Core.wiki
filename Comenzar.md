*RecoLibry-Core* es una librería para crear sistemas recomendadores. La principal ventaja de *RecoLibry-Core* es la utilización de inyección de dependencias para construir los sistemas recomendadores. Este framework cuanta con un conjunto de componentes que se pueden unir para construir un sistema final. En esta wiki, explicaremos cómo utilizar *RecoLibry-Core*.# Comenzar

RecoLibry-Core es una librería para crear sistemas recomendadores para JAVA. Antes de usar nuestra librería tenemos que comprobar que nuestro equipo tiene el siguiente software instalado:

- [Java SDK 8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- [Apache Maven](https://maven.apache.org/)
- IDE para Java como [Eclipse](https://www.eclipse.org/) o [IntelliJ](https://www.jetbrains.com/idea/)

Una vez que tenemos estos requisitos, podemos crear un sistema recomendador.

## Crear proyecto Maven

En esta sección, vamos a explicar como crear un nuevo proyecto Maven e incluir la librería RecoLibry-Core.

- **Eclipse**:

  Abrimos Eclipse y nos dirigimos a la opción *File>New>Project…* del menú de opciones. A continuación, se nos mostrará una ventana como la siguiente:

  ![New Project window](/Users/jljorro/Desktop/Captura de pantalla 2019-05-23 a las 11.09.10.png)

  Creamos un proyecto Maven seleccionando *Maven>Maven Project* y el botón *Next*. En la siguiente ventana podremos elegir la localización de nuestro proyecto. Para nuestro ejemplo lo dejaremos en *Use default Workspace location* y volvemos a pulsar el botón *Next*.

  ![Maven Project option](/Users/jljorro/Desktop/Captura de pantalla 2019-05-23 a las 11.12.06.png)

  En la siguiene ventana, Eclipse nos muestra distintas plantillas de proyectos Maven que podemos crear.  Seleccionamos la plantilla cuyo artifac id. se llama *maven-archetype-quickstart*.

  ![Basic maven template option](/Users/jljorro/Desktop/Captura de pantalla 2019-05-23 a las 11.15.35.png)

  Por último, tenemos que configurar nuestro *group id*, por ejemplo *com.recolibry.example*, el *artifact Id.*, por ejemplo *RecommenderSystem* y pulsamos el botón *Finish*.

  ![Maven project data](/Users/jljorro/Desktop/Captura de pantalla 2019-05-23 a las 11.19.00.png)

  Con estos pasos, se habrá creado el proyecto como se ve en la siguiente imagen:

  ![Project structure](/Users/jljorro/Desktop/Captura de pantalla 2019-05-23 a las 11.21.06.png)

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


