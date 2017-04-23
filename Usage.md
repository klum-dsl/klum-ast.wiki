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
        <version>0.98.0</version>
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
    compileOnly 'com.blackbuild.klum.ast:klum-ast:0.98.0'
    compileOnly 'org.codehaus.groovy:groovy-all:2.4.9'
}
```

# Project setup

In a typical scenario, you will have two or three disjunct projects.

## Schema - Model - Consumer

This is a typical scenario for Unifying DevOps Models. In this scenario, three distinct projects are created:

### Schema

The schema contains the 'Schema' of the model (comparable to an XSD file), i.e. all the classes annotated with `@DSL`.
Usally, this model will also contain unit tests. It will end by uploading the complete schema as a jar file into some
kind of artifact repository.

### Model

The schema usually consists of one or more script files containing either a `Model.create` statement or, even more 
 convenient, only the content of the `create` closure (see [[Convenience Factories#delegating-scripts]])