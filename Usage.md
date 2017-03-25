KlumAST is a Library for enhancing quasi static models with DSL methods. This is done using a Groovy Compile Time AST 
Transformations which are activated by annotation the model classes with the `@DSL` annotation, the AST transformation
 is then automatically picked up and applied during compilation.
 
So the only necessary step is to include KlumAST in the classpath during compilation. Since the modifications are
done directly during the compilation, the KlumAST is does not need to be present during runtime, thus the dependency
can either be marked as `optional` for Maven or be part of the `compileOnly` configuration for Gradle.

Use the following snippet to include KlumAST in your project:
 
## Maven
```xml
<dependencies>
    <dependency>
        <groupId>com.blackbuild.klum.ast</groupId>
        <artifactId>klum-ast</artifactId>
        <version>0.97.5</version>
    </dependency>
    ...
</dependencies>
```

Of course you need to setup compilation for Groovy and the Groovy dependency as well (for example using the GMavenPlus
plugin). See the example projects for a more detailed setup.


## Gradle
For Gradle, setup is similar:  

```groovy
dependencies {
    compileOnly 'com.blackbuild.klum.ast:klum-ast:0.97.5'
    compileOnly 'org.codehaus.groovy:groovy-all:2.4.9'
}
```

