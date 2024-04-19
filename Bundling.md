With the introduction of Java 9, the bundling and deployment of Java applications has changed. For the Leguan Simulator, non-modular dependencies make building executables more difficult. The dependencies in question are ANTLR and RichtextFX. The following explains how bundling is currently handled.

## Shaded/ fat jar [works partly]
Basically, leave the dependencies/modules as they are and generate a shaded/fat jar with the maven-shade plugin. Executables are built from this jar. The downside is that the jar has to contain all JavaFX dependencies for all platforms and all their architectures. For the pom.xml you would need to specify the dependencies like this:

`
...
<dependency>
    <groupId>org.openjfx</groupId>
    <artifactId>javafx-graphics</artifactId>
    <version>${javafx.version}</version>
    <classifier>win</classifier>
</dependency>
...
`

**Note**: You would need to specify all platforms + architectures as stated in [JavaFX parent pom.](https://repo1.maven.org/maven2/org/openjfx/javafx/19/javafx-19.pom)
But that will not even work on all platforms since most classes in these modules overlap each other.


## JLink/ JPackage [not used]
JLink and JPackage can be used to bundle a jar, but only work if all dependencies are modular. This would require building Java 9+ jars from source, which kind of defeats the purpose of Maven and automatic dependency handling. On top the fat jar of richtext has a different name than its original. Meaning you would also need to edit the module-info file.
