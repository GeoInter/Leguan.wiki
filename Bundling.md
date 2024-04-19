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
JLink and JPackage can be used to bundle a jar, but only work if all dependencies are modular. This would require building Java 9+ jars from source, which kind of defeats the purpose of Maven and automatic dependency handling. On top the fat jar of richtext has a different name than its original. Meaning you would also need to edit the module-info file. But since there no more options here are the steps:

### RichtextFX
Download the fat jar from the Richtext repo and install the jar locally:
mvn org.apache.maven.plugins:maven-install-plugin:3.1.1:install-file  -Dfile=".\libs\richtextfx-fat-0.11.2.jar" 
                                                                              -DgroupId="org.fxmisc.richtext.fat"
                                                                              -DartifactId="richtextfx.fat" 
                                                                              -Dversion="0.11.2" 
                                                                              -Dpackaging="jar" 
                                                                              -DgeneratePom=true
Adjust the pom.xml groupId and artifactId according to the command and change the module name in the module info to richtext.fat (set name).

### ANTLR
1. Donwload the source and build module info with this command:
jdeps --generate-module-info .\src\org C:\Users\<USER>\.m2\repository\org\antlr\antlr4-runtime\4.11.1\antlr4-runtime-4.11.1.jar
2. Patch the generate module info into the jar:
javac --patch-module org.antlr.antlr4.runtime=C:\Users\Besitzer\.m2\repository\org\antlr\antlr4-runtime\4.11.1\antlr4-runtime-4.11.1.jar .\org.antlr.antlr4.runtime\module-info.java
3. Install the dependency:
mvn org.apache.maven.plugins:maven-install-plugin:3.1.1:install-file  -Dfile=".\libs\antlr4-runtime-4.13.1.jar" 
                                                                              -DgroupId="org.antlr.antlr4.runtime"
                                                                              -DartifactId="antlr4-runtime.fat" 
                                                                              -Dversion="4.13.1" 
                                                                              -Dpackaging="jar" 
                                                                              -DgeneratePom=true

### Building
With this steps done all dependencies should now be modular and compatible with jlink and jpackage.