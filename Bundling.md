With the introduction of Java 9, the bundling and deployment of Java applications has changed. For the Leguan Simulator, non-modular dependencies make building executables more difficult. The dependencies in question are ANTLR and RichtextFX. The following explains how bundling is currently handled.

## Shaded/ fat jar
Basically, leave the dependencies/modules as they are and generate a shaded/fat jar with the maven-shade plugin. Executables are built from this jar. The downside is that the jar has to contain all dependencies for all platforms.

## JLink/ JPackage [not used]
JLink and JPackage can be used to bundle a jar, but only work if all dependencies are modular. This would require building Java 9+ jars from source, which kind of defeats the purpose of Maven and automatic dependency handling.
