#### maven
The FXForm2 library is available in the [Maven Central](http://mvnrepository.com/artifact/com.dooapp.fxform2/FXForm2/).

    <dependency>
        <groupId>com.dooapp.fxform2</groupId>
        <artifactId>FXForm2</artifactId>
        <version>0.0.4</version>
    </dependency>

_**Note 1**: FXForm2 requires the JavaFX runtime to compile. Since the jfxrt.jar is not available in a maven repository yet, you have to install it manually in your local repository running the following command from your JavaFX installation directory:_

    mvn install:install-file -DartifactId=javafx-runtime -DgroupId=com.oracle -DgeneratePom=true -Dpackaging=jar -Dversion=2.0-beta -Dfile=jfxrt.jar

#### others
[Download](http://repo1.maven.org/maven2/com/dooapp/fxform2/core/0.0.4/core-0.0.4.jar) the latest version of the core library and add it manually to your project dependencies.