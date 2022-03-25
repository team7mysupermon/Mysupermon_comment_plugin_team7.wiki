# Inheritance

### Idea

Subclass extends a superclass providing a method for retrieving an object of the given class.

### Problems

When calling the method from the subclass, the object will be from the superclass’ object-method and not from the method that called it. 

### Conclusion

Not a viable solution for the problem.

# Exceptions and Threads - stacktrace

```java
// method header {
    String thread = Thread.currentThread().getStackTrace()[3].getClassName();
    return thread;                                     //  ^-Index varies
	
    String methodName = new Exception().getStackTrace()[2].getMethodName();
    return methodName;                               // ^- Index varies
}
```

### Idea

Utilizing the stacktrace on a newly generated exception or thread for getting a method or class name. 

### Problems

- Method name is unpredictable due to the unknown number of method calls between the actual query and the core method. One would have to know the client’s code for this to work
- Class name is similarly unpredictable.

### Possibilities

It is theoretically possible to get the right class or method name from the stacktrace, however it will most likely worsen performance and require a mathematical model to compute the correct position in the stacktrace.

### Conclusion

Could be viable, but requires knowledge of the clients codebase or the clients themselves have to fill in a form.

# Package and class from user input

```java
//method header {
    Class c = null;
		
    try {
        c = Class.forName(className);
    } catch (ClassNotFoundException e) {
        e.printStackTrace();
    }
    return c.getName();
}
```

### Idea

The client inserts the desired classnames for analysis, and the input is used to retrieve package and class name information.

### Problems

- It is required from the client to write all the classnames they want to be analyzed. This might not be a problem for small scale code bases, but could be for large scale.
- It is still not possible to get method name, which likely will required more client-code interaction.

### Conclusion

Must be accepted by Mikko that client-code interaction is required to a unknown extend.

# Hibernate

We will investigate if Hibernate provides functionality for retrieving class, package and method infromation.