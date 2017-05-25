* Java finally block is a block that is used to execute important code such as closing connection, stream etc. Java finally block is always executed whether exception is handled or not. **Java finally block follows try or catch block**.

* Yes, finally will be called.

* The only times finally won't be called are:  
>     If you call System.exit()  
>     If the JVM crashes first  
>     If there is an infinite loop in the try block  
>     If the power turns off  

