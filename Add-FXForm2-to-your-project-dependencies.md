#### maven
The FXForm2 library is available in the [Maven Central](http://mvnrepository.com/artifact/com.dooapp.fxform2/FXForm2/).

    <dependency>
        <groupId>com.dooapp.fxform2</groupId>
        <artifactId>core</artifactId>
        <version>0.2.0</version>
    </dependency>

#### others
[Download](http://repo1.maven.org/maven2/com/dooapp/fxform2/core/0.2.0/core-0.2.0.jar) the latest version of the core library and add it manually to your project dependencies.

To enable bean validation, FXForm2 requires some external libs that you will also have to add to your classpath:
- slf4j api [Download slf4j-api 1.6.1](http://repo1.maven.org/maven2/org/slf4j/slf4j-api/1.6.1/slf4j-api-1.6.1.jar)
- slf4j implementation - for example slf4j-log4j12 [Download slf4j-log4j12 1.6.1](http://repo1.maven.org/maven2/org/slf4j/slf4j-log4j12/1.6.1/slf4j-log4j12-1.6.1.jar) (optional)
- javax.validation.validation-api [Download validation-api 1.0.0.GA](http://repo1.maven.org/maven2/javax/validation/validation-api/1.0.0.GA/validation-api-1.0.0.GA.jar)
- (optional) an implementation of the validation api if you want to enable bean validation [Download hibernate-validator 4.1.9.Final](http://repo1.maven.org/maven2/org/hibernate/hibernate-validator/4.1.0.Final/hibernate-validator-4.1.0.Final.jar)