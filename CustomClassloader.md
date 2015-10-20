# Why and when you want to use the custom class loader provided here.

Sometime during the development and deployment of a Java application you will need to work with different libraries versions which not always backward compatible or from some reason you need to support multiple versions of the same library or simply you don't want to put the new libraries in the application classpath. 

Using standard Java classloaders will not solve this issue since they all use "loadClass" method to load a specific class only once. 

The classloader contained in this repository will allow you to load libraries from a different classpath that you can defined separately from the application classpath. 

# How to use the CustomClassLoader

