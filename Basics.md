KlumDSL consists of a number of Annotations: 

`@DSL` annotates all domain classes, i.e. classes of objects to be generated via the DSL.

`@Key` annotates the optional key field of a dsl object (see below).

`@Owner` annotates the optional owner field of a dsl object.

`@Field` is an optional field to further configure the handling of specific fields (esp. naming).

`@Validation` and `@Validate` provide automatic validation of model values.

`@PostCreate` and `@PostApply` can be used to designate lifecycle methods.
## @DSL
DSL is used to designate a DSL/Model object, which is enriched using the AST Transformation.

The DSL annotation leads to the creation of a couple of useful methods.

## factory and apply methods

A factory method named `create` is generated, using either a single closure as parameter, or, in case of a keyed
object, using a String and a closure parameter.

```groovy
@DSL
class Config {
}

@DSL
class ConfigWithKey {
    @Key String name
}
```
        
creates the following methods:
    
```groovy
static Config create(Closure c = {})

static ConfigWithKey create(String name, Closure c = {})
```

If create method does already exist, a method named `_create` is created instead.

Additionally, an `apply` method is created, which takes single closure and applies it to an existing object. As with 
`create`, if the method already exists, a `_apply` method is created.
 
```groovy
def void apply(Closure c)
```

Both `apply` and `create` also support named parameters, allowing to set values in a concise way. Every map element of
the method call is converted in a setter call (actually, any method named like the key with a single argument will be called):


```groovy
Config.create {
    name "Dieter"
    age 15
}
```

Could also be written as:
```groovy
Config.create(name: 'Dieter', age: 15)
```

Of course, named parameters and regular calls inside the closure can be combined ad lib.

## Lifecycle Methods
Lifecycle methods can are methods annotated with `@PostCreate` and `@PostApply`. These methods will be called automatically
after the creation of the object (**after afhe templatee has been applied**) and after the call to the apply method, respectively.

Lifecycle methods must not be `private`.


## Convenience Factories

since 0.16, KlumAST supports convenience factory methods that allow reading a configuration directly from a file or
String:

`MyConfig.createFrom(Class<Script>)` runs the given Script and returns the result. The script must return the
proper type, for example:

```groovy
MyConfig.create {
  value("bla")
}
```

`MyConfig.createFrom(text)` or `MyConfig.createFrom(key, text)` handles the given text as the content of the create 
closure.  and is usually used with a File or an URL as argument.

For example

```groovy
def config = Config.createFrom(new File("bla.groovy").text)
```

and the file bla.groovy
```groovy
value("blub")
```

result in the following:

```groovy
assert config.value == "blub"
```

Instead of a text, also a File or a Url can be given and in case of a keyed object, the key is derived from the filename (the first segment, in the example above, the key would 
be "bla"). By using a small dsld-snippet in your IDE, you even get complete code completion and syntax highlighting an 
specialized config files.

This allows splitting configurations into different files, which might be automatically resolved by something like:
 
```groovy
Config.create {
    environments {
        new File("envdir").eachFile { file -> 
            environment(Environment.createFrom(file)) 
        }    
    }
}
```
 
__Note__: Currently, `createFrom` does not support any polymorphic creation. This might be added later,
 see: ([#43](https://github.com/klum-dsl/klum-core/issues/43))


## copyFrom() method

Each DSLObject gets a `copyFrom()` method with its own class as parameter. This method copies fields from the given
object over to this objects, excluding key and owner fields. For non collection fields, only a reference is copied,
for Lists and Maps, shallow copies are created.

Currently, it is in discussion whether this should be deep clone instead, see: ([#36](https://github.com/klum-dsl/klum-core/issues/36))

## equals() and toString() methods

If not yet present, `equals()` and `toString()` methods are generated using the respective ASTTransformations. You
can customize them by using the original ASTTransformations.
    
## Field setter for simple fields

For each simple value field create an accessor named like the field, containing the field type as parameter 

```groovy
@DSL
class Config {
 String name
}
```

creates the following method:

```groovy
def name(String value)
```

Used by:
```groovy
Config.create {
   name "Hallo"
}
```


### Setter for simple collections
    
for each simple collection, two methods are generated:

-   a method with the collection name and a List/Vararg argument for list or a Map argument for maps. These methods
    *add* the given parameters to the collection 

-   an adder method named like the element name of the collection an containing a the element type 

```groovy
@DSL
class Config {
    List<String> roles
    Map<String, Integer> levels
}
```
    
creates the following methods:

```groovy
def roles(String... values)
def role(String value)
def levels(Map levels)
def level(String key, Integer value)
```

Usage:
```groovy
Config.create {
    roles "a", "b"
    role "another"
    levels a:5, b:10
    level "high", 8
}
```

If the collection has no initial value, it is automatically initialized.

### Setters and closures for DSL-Object Fields
    
for each dsl-object field, a closure method is generated, if the field is a keyed object, this method has an additional
String parameter. Also, a regular setter method is created for reusing an existing object.
  
```groovy
@DSL
class Config {
    UnKeyed unkeyed
    Keyed keyed
}

@DSL
class UnKeyed {
    String name
}

@DSL
class Keyed {
    @Key String name
    String value
}
```
    
creates the following methods (in Config):

```groovy
def unkeyed(UnKeyed reuse) // reuse an exiting object
Unkeyed unkeyed(@DelegatesTo(Unkeyed) Closure closure)
def keyed(UnKeyed reuse) // reuse an exiting object
Keyed keyed(String key, @DelegatesTo(Unkeyed) Closure closure)
```

Usage:
```groovy
Config.create {
    unkeyed {
        name "other"
    }
    keyed("klaus") {
        value "a Value"
    }
}

def objectForReuse = UnKeyed.create { name = "reuse" }

Config.create {
    unkeyed objectForReuse
}
```

The closure methods return the created objects, so you can also do the following:

```groovy
def objectForReuse
Config.create {
    objectForReuse = unkeyed {
        name "other"
    }
}

Config.create {
    unkeyed objectForReuse
}
```

### Collections of DSL Objects

Collections of DSL-Objects are created using a nested closure. The name of the (optional) outer closure is the field name, the
name of the inner closures the element name (which defaults to field name minus a trailing 's'). The syntax for adding
keyed members to a list and to a map is identical (obviously, only keyed objects can be added to a map).

The inner creator can also take an existing object instead of a closure, which adds that object to the collection.
In that case, **the owner field of the added object is only set, when it does not yet have an owner**.
 
This syntax is especially useful for delegating the creation of objects into a separate method.

As with simple objects, the inner closures return the existing object for reuse

```groovy
@DSL
class Config {
    List<UnKeyed> elements
    List<Keyed> keyedElements
    Map<String, Keyed> mapElements
}

@DSL
class UnKeyed {
    String name
}

@DSL
class Keyed {
    @Owner owner
    @Key String name
    String value
}

def objectForReuse = UnKeyed.create { name "reuse" }
def anotherObjectForReuse

def createAnObject(String name, String value) {
    Keyed.create(name) { value(value) }
}

Config.create {
    elements {
        element {
            name "an element"
        }
        element {
            name "another element"
        }
        element objectForReuse
    }
    keyedElements {
        anotherObjectForReuse = keyedElement ("klaus") {
            value "a Value"
        }
    }
    mapElements {
        mapElement ("dieter") {
            value "another"
        }
        mapElement anotherObjectForReuse // owner is NOT changed
        mapElement createAnObject("Hans", "Franz") // owner is set to Config instance
    }
}

// flat syntax without nested closures:
Config.create {
    element {
        name "an element"
    }
    element {
        name "another element"
    }
    element objectForReuse
    anotherObjectForReuse = keyedElement ("klaus") {
        value "a Value"
    }
    mapElement ("dieter") {
        value "another"
    }
    mapElement anotherObjectForReuse // owner is NOT changed
    mapElement createAnObject("Hans", "Franz") // owner is set to Config instance
}
```

### the @Key annotation

The key annotation is used to designate a special key field, making the annotated class a keyed class. This has the
following consequences:

- no setter method is generated for the key field
- a constructor using a single field of the key type is created (currently, only String is allowed)
- factory and apply methods get an additional key parameter
- only keyed classes are allowed as values in a Map
- keyed objects in collections get a special (experimental) shortcut creator syntax.

### The @Owner annotation

DSL-Objects can have an optional owner field, decorated with the `@Owner` annotation.

When the inner object (containing the owner) is added to another dsl-object, either directly or into a collection,
the owner-field is automatically set to the outer instance.

This has two dangers:

- no validity checks are performed during transformation time, leading to runtime ClassCastExceptions if the owner
  type is incorrect
- If an object that already has an existing owner is reused, the owner is not overridden, but silently ignored. I.e. the first
  object that an object is assigned to, is the actual owner.

```groovy
@DSL
class Foo {
    Bar bar
}

@DSL
class Bar {
    @Owner Foo owner
}

def c = Config.create {
    bar {}
}

assert c.bar.owner === c
```

Note that since 0.17.0, the `projects` closure is only optional syntactic sugar, `project` entry could also be out
directly under config.

Since complete objects are created, using the configuration is simple:

```groovy
if (config.debugMode) println "Debug mode is active!"

config.projects.each { name, project ->
    println "Running $name with '${project.mvn.goals.join(' ')}'"
}

def projectsWithoutClean = config.projects.findAll { !it.value.mvn.goals.contains("clean")}.values()

if (projectsWithoutClean) {
    println "WARNING: The following projects do not clean before build:"
    projectsWithoutClean.each {
        println it    
    }
}
```
