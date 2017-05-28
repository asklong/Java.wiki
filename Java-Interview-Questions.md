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
