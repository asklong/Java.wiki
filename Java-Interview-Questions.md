https://www.javacodegeeks.com/2014/04/java-interview-questions-and-answers.html

1. What is JVM? Why is Java called the “Platform Independent Programming Language”?   
* A Java virtual machine (JVM) is a virtual machine that can execute **Java bytecode**.   
* Each Java source file is compiled into a bytecode file, which is executed by the JVM.
the JVM can run any compiled code, the compiled code is platform independent.  
2. What is the Difference between JDK and JRE?   
* The **Java Runtime Environment** (JRE) is basically the Java Virtual Machine (JVM) where your Java programs are being executed. It also includes browser plugins for applet execution.   
* The Java Development Kit (JDK) is the full-featured Software Development Kit for Java, including the **JRE, the compilers, and tools** (like JavaDoc, and Java Debugger), in order for a user to develop, compile and execute Java applications.  
3. What does the “static” keyword mean?   
Can you override a private or static method in Java?  
* The static keyword denotes that a member variable or method can be accessed, **without requiring** an instantiation of the class to which it belongs.  
* A user cannot override static methods in Java because method **overriding is based upon dynamic binding at runtime** and static methods are **statically binded at compile time**. A static method is not associated with any instance of a class so the concept is not applicable.  
4. Can you access non static variable in a static context?   
* A static method cannot be used to reference non-static data members of the class. Also, you cannot call non-static methods from within a static method. 
* That's because the non-static methods and the non-static instance variables don't exist **until you create an object**.
5. What are the Data Types supported by Java ? What is Autoboxing and Unboxing ? The eight primitive data types supported by the Java programming language are:

    byte
    short
    int
    long
    float
    double
    boolean
    char

* Autoboxing is the **automatic conversion made by the Java compiler** between the primitive types and their corresponding object wrapper classes. For example, the compiler converts an int to an Integer, a double to a Double, and so on. If the conversion goes the other way, this operation is called unboxing.
6. What is Function Overriding and Overloading in Java ?  
* Method overloading in Java occurs when two or more methods **in the same class** have the exact **same name**, but **different parameters**. 
* method overriding is defined as the case **when a child class redefines the same method as a parent class**. Overridden methods must have the **same name, argument list, and return type**. The overriding method may not limit the access of the method it overrides.
8. Does Java support multiple inheritance ?   
* No, Java does not support multiple inheritance. 
* Each class is able to extend only on one class, but is able to implement **more than one interfaces**.
7. What is a Constructor, Constructor Overloading in Java and Copy-Constructor?   
* A constructor gets invoked when a new object is created. Every class has a constructor. In case the programmer does not provide a constructor for a class, the Java compiler (Javac) creates a default constructor for that class. The constructor overloading is similar to method overloading in Java. Different constructors can be created for a single class. **Each constructor must have its own unique parameter list**. Finally, Java does support copy constructors like C++, but the difference lies in the fact that Java doesn’t create a default copy constructor if you don’t write your own.  
8. an Interface and an Abstract class  

- Abstract class is one which can't be instantiated, i.e. its object cannot be created.

- Abstract method are method's declaration without its definition.

- A Non-abstract class can only have Non-abstract methods.

- An Abstract class can have both the Non-abstract as well as Abstract methods.

- If the Class has an Abstract method then the class must also be Abstract.

- An Abstract method must be implemented by the very first Non-Abstract sub-class.

- Abstract class in Design patterns are used to encapsulate the behaviors that keeps changing.

An interface is an empty shell. There are only the signatures of the methods, which implies that the methods do not have a body. The interface can't do anything. It's just a pattern.
