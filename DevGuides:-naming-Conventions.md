# Index
* [Coding general rules](#generalRules) 
* [Naming and conventions](#naming) 
* [Source File Structure](#srcStructure)  
* [Documentation](#documentation)  
* [FIle structure](#filestructure)  
* [Commit guidelines](#commit)  

***
# Naming and conventions <a name='naming'></a>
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

# Source file structure <a name='srcStructure'></a>
**Java source code order**  
Each class should respect the following logical order. 
1. Instance variables declaration
2. Constructors
3. Own methods: following some logical order such as importance, use, reference between methods
4. Getters and Setters
5. toString, equals and clone methods, if they apply

**Variable declaration**  
One variable per declaration
Every variable declaration (field or local) declares only one variable: declarations such as ``` int a, b; ``` are not used.

**Local variables**  
Local variables should be declared close to the point they are first used (within reason), to minimize their scope. Local variable declarations typically have initializers, or are initialized immediately after declaration. Source code should not have unused local variables.

# General rules <a name='generalRules'></a>
***
* All dependencies MUST be requested by the most generic type that is required by the client object. Ejm: List instead of ArrayList
* All non-public properties and methods SHOULD be private.
* There SHOULD be no circular dependencies between objects or modules
* All features or bug fixes must be tested (unit-tests).
* All public and protected methods must be documented. 
* We follow the Java Style Guide. The most important guidelines were summarized here: [source code standards](https://github.com/SPLA/VARIAMOS/wiki/DevGuides:-naming-Conventions)
* UTF-8 encoding for Java sources

## Braces
* Braces should be used with if, else, for, do and while statements, even when the body is empty or contains only a single statement.

*Braces will follow the Kernighan and Ritchie style ("Egyptian brackets") for nonempty blocks and block-like constructs:  

      // Generate the assigns for not ignored variables
      for (String id : config.getNotIgnored()) {
	    // Create the atom
	    if (config.stateOf(id) == (int) config.stateOf(id)) {
	      	    org.jpl7.Integer i = new org.jpl7.Integer((int) config.stateOf(id));
		    Compound assign = new Compound("=", new Term[] { vars.get(id), i });
		    parts.add(assign);
	     } else {
		   org.jpl7.Float i = new org.jpl7.Float(config.stateOf(id));
		   // Create the compound for the assign.
		   Compound assign = new Compound("=", new Term[] { vars.get(id), i });
		   parts.add(assign);
	    }
      }

# Documentation <a name='documentation'></a>
_Hint:_ Use the shortcut Alt + shift+ j to generate a comment in the javadoc format of the method or class.
### At the minimum, every public class, and every public or protected member should be documented.
**Class documentation**
Every class and method should be preceded with a descriptive comment using the "JavaDoc" notational convention. 
In the class, the comment should describe its purpose, and name the author.  
    
     /**  
     * Represents a logical exception from business logic functionalities  
     *   
     * @author Luisa Rincon - lufe089@gmail.com  
     *  
     */
     public class FunctionalException extends Exception {} 

**Method documentation**
Comments should describe the method's purpose. Comment all arguments, the return value, and any exceptions using JavaDoc keywords. If you're documenting shared classes such as utility classes, also include your name.

        /**
	 * This methods splits text into different lines for easy of viewing
	 * @param str to format
	 * @param lineLenght: maximum number of characters
	 * @return formatted string with text separated into multiple lines
	 * @author Juan C. Muñoz Fernández <jcmunoz@gmail.com>
	 */
         public static String multiLine(String str, int lineLenght) { }

# Source file structure <a name='filestructure'></a>
**Java source code order**  
Each class should respect the following logical order. 
1. Instance variables declaration
2. Constructors
3. Own methods: following some logical order such as importance, use, reference between methods
4. Getters and Setters
5. toString, equals and clone methods, if they apply

**Variable declaration**  
One variable per declaration
Every variable declaration (field or local) declares only one variable: declarations such as ``` int a, b; ``` are not used.

**Local variables**  
Local variables should be declared close to the point they are first used (within reason), to minimize their scope. Local variable declarations typically have initializers, or are initialized immediately after declaration. Source code should not have unused local variables.

# Commit message guidelines <a name='commit'></a>
We follow Angular's message guidelines for formatting commit messages. Those rules are described here [Angular commit messages guidelines](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#rules)