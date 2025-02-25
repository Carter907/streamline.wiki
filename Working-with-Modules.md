
## Module Integration

One of the Burner's goals is to have seamless integration into the Java Platform Module System (JPMS) by [Project Jigsaw](https://openjdk.org/projects/jigsaw/). I chose this because many current java build tools do not integrate well with JPMS, so starting with modules in mind from the ground up will provide a novel Java development experience. Have a module-first mindset makes the project easy for beginners to pick up as their introductory build system. While the project is still in it's infancy, there are is a great deal of development toward a module-first design. The `branch.toml` file contains properties and configuration for module management.

If you are unsure about how to use Java modules in your project, I recommend checking out [this tutorial](https://openjdk.org/projects/jigsaw/quick-start)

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