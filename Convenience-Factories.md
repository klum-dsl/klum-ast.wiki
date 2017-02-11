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

