### **General rules**
* Use descriptive names for all variables, function names, constants, and other identifiers. 
* Use single letter identifiers only for the counter in loops.
* Variable names start with lower case.
* Multi-word identifiers are internally capitalized.
* Do not use hyphens or underscores to separate multi-word identifiers.

### **Constants**
To name constants use uppercase for each word and separate each pair of words with an underscore. 
Define constants as static and final because "constants have contents which are deeply immutable and whose methods have no detectable side effects. This includes primitives, Strings, immutable types, and immutable collections of immutable types. If any of the instance's observable state can change, it is not a constant" [1].  
Example:   ```java static final String GENERIC_CONSTRAINTS_SYMBOLS  ```

### **Variables**
* Capitalize all letters in acronyms.  
  ```java int iPDANumber; //instead of iPdaNumber ```
* For variable names use lowercase for the first word and capitalize only the first letter of each of the remaining words. * Use nouns as names for variables.  
    ```java protected float lowerValue ```

### **Classes, interfaces and methods**
* Capitalize the first letter of each word that appears in a class or interface name.  
  ```java public class HlclProgram ```
* Use nouns when naming classes
* Use nouns or adjectives when naming interfaces.
* For method names use lowercase for the first word and capitalize only the first letter of each of the remaining words.  
* Use verbs as names for methods.  
    ```java public void parseDomain(String str, int precision)  ```

[1] https://google.github.io/styleguide/javaguide.html#s3-source-file-structure