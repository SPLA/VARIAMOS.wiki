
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

# Documentation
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

# Commit message guidelines
We follow Angular's message guidelines for formatting commit messages. Those rules are described here [Angular commit messages guidelines](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#rules)
