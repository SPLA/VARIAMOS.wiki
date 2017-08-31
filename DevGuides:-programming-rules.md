* All dependencies MUST be requested by the most generic type that is required by the client object. Ex: List instead of ArrayList
* All non-public properties and methods SHOULD be private.
* There SHOULD be no circular dependencies between objects or modules

# Documentation
_Hint:_ Use the shortcut Alt + shift+ j to generate a comment in the javadoc format of the method or class.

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


    
