### The problem.

Sometime during the development and deployment of a Java application you will need to work with different libraries versions which not always backward compatible or from some reason you need to support multiple versions of the same library or simply you don't want to put the new libraries in the application classpath. 

Using standard Java classloaders will not solve this issue since they all use "loadClass" method to load a specific class only once. 

All classes in a Java application are loaded using some subclass of `java.lang.ClassLoader`. Loading classes dynamically must therefore also be done using a `java.lang.ClassLoader` subclass.

When a class is loaded, all classes it references are loaded too. This class loading pattern happens recursively, until all classes needed are loaded. This may not be all classes in the application. Unreferenced classes are not loaded until the time they are referenced.

### The ClassLoader Hierarchy

Class loaders in Java are organized into a hierarchy. When you create a new standard Java ClassLoader you must provide it with a parent ClassLoader. If a ClassLoader is asked to load a class, it will ask its parent class loader to load it. If the parent class loader can't find the class, the child class loader then tries to load it itself.

### Class Loading

The steps a given class loader uses when loading classes are:

1. Check if the class was already loaded.
2. If not loaded, ask parent class loader to load the class.
3. If parent class loader cannot load class, attempt to load it in this class loader.

### How to use the `CustomClassLoader`

The classloader contained in this repository will allow you to load libraries from a different classpath that you can defined separately from the application classpath.


