You need to add the FXForm2 core library as dependency to your project.

#### maven
The FXForm2 library is available in the [Sonatype OSS repository](https://oss.sonatype.org/content/repositories/snapshots/com/dooapp/fxform2/FXForm2/).

    <dependency>
        <groupId>com.dooapp.fxform2</groupId>
        <artifactId>core</artifactId>
        <version>0.0.1-SNAPSHOT</version>
    </dependency>

_**Note 1**: FXForm2 requires the JavaFX runtime to compile. Since the jfxrt.jar is not available in a maven repository yet, you have to install it manually in your local repository running the following command from your JavaFX installation directory:_

    mvn install:install-file -DartifactId=jfxrt -DgroupId=com.sun -DgeneratePom=true -Dpackaging=jar -Dversion=2.0-SNAPSHOT -Dfile=jfxrt.jar

_**Note 2**: Since FXForm2 is not sync'd yet with the Maven Central Repository, make sure that the Sonatype OSS snapshot repository is defined in your settings.xml or in your project pom.xml:_

     <repositories>
        <repository>
          <id>sonatype-oss-public</id>
          <url>https://oss.sonatype.org/content/groups/public/</url>
          <releases>
            <enabled>true</enabled>
          </releases>
          <snapshots>
            <enabled>true</enabled>
          </snapshots>
        </repository>
      </repositories>

#### others
[Download](https://oss.sonatype.org/content/repositories/snapshots/com/dooapp/fxform2/core/0.0.1-SNAPSHOT/) the latest version of the core library and add it manually to your project dependencies.