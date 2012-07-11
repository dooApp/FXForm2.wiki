#### maven
The FXForm2 library is available in the [Maven Central](http://mvnrepository.com/artifact/com.dooapp.fxform2/FXForm2/).

    <dependency>
        <groupId>com.dooapp.fxform2</groupId>
        <artifactId>core</artifactId>
        <version>0.1.7</version>
    </dependency>

_**Note 1**: FXForm2 requires the JavaFX runtime to compile. Since the jfxrt.jar is not available in a maven repository yet, you have to install it manually in your local repository running the following command from your JavaFX installation directory:_

    mvn install:install-file -DartifactId=javafx-runtime -DgroupId=com.oracle -DgeneratePom=true -Dpackaging=jar -Dversion=2.0-beta -Dfile=jfxrt.jar

#### others
[Download](http://repo1.maven.org/maven2/com/dooapp/fxform2/core/0.1.7/core-0.1.7.jar) the latest version of the core library and add it manually to your project dependencies.

FXForm2 uses some external libs that you will also have to add to your classpath:
- slf4j api [Download slf4j-api 1.6.1](http://repo1.maven.org/maven2/org/slf4j/slf4j-api/1.6.1/slf4j-api-1.6.1.jar)
- slf4j implementation - for example slf4j-log4j12 [Download slf4j-log4j12 1.6.1](http://repo1.maven.org/maven2/org/slf4j/slf4j-log4j12/1.6.1/slf4j-log4j12-1.6.1.jar)
- javax.validation.validation-api [Download validation-api 1.0.0.GA](http://repo1.maven.org/maven2/javax/validation/validation-api/1.0.0.GA/validation-api-1.0.0.GA.jar)
- (optional) an implementation of the validation api if you want to enable bean validation [Download hibernate-validator 4.1.9.Final](http://repo1.maven.org/maven2/org/hibernate/hibernate-validator/4.1.0.Final/hibernate-validator-4.1.0.Final.jar)