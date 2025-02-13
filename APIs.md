## Brancher API

## Java programming language compiler framework.

This project will use the java compiler framework to compile source files, manage modules, and project activities. Usage helps with performance and simplifies compilation as we won't need to run the `javac` through the use of auxiliary APIs like Process.

- To become familiar with the base APIs used by this project, please refer to [javax.tools](https://docs.oracle.com/en/java/javase/23/docs/api/java.compiler/javax/tools/package-summary.html).

## Module Integration

One of the Brancher project's goals is to have seamless integration into the JDK java 9 module system. I wanted this because I think modules are pain point for a lot of new developers. Have a module-first mindset makes the project easy for beginners to pick up as their introductory build system. While the project is still in it's infancy, there are is a great deal of development toward a module-first design. The `branch.toml` file contains properties and configuration for module management.

### Configuring modules

```toml

# ...

[modules]
moduleSrc="src"
modulePath="build"
mainModule="client"
```
At the very basic level, modules are configured through settings in the `branch.toml` file. You can set the module source path, which allows you to specify where modules are located prior to compilation. 

The module path is used to locate modules at runtime or to package into an executable jar file.

