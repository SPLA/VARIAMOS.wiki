**Java source code order**  
Each class should respect the following logical order. 
In addition, other basic methods should respect the following sequence: 
1. Instance variables
2. Constructors
3. Own methods: following some logical order such as importance, use, reference between methods
4. Getters and Setters
5. toString, equals and clone methods, if they apply

**Variable declaration**  
One variable per declaration
Every variable declaration (field or local) declares only one variable: declarations such as int a, b; are not used.

**Local variables**  
Local variables should be declared close to the point they are first used (within reason), to minimize their scope. Local variable declarations typically have initializers, or are initialized immediately after declaration. Source code should not have unused local variables.
