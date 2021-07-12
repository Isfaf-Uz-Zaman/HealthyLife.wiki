## Naming Conventions: 
## Variable Name:
Variable names should be in Camel Casing convention. <br/> <br/>
 **Example:**
 <br/>
listOfValues <br/> <br/>
For Boolean type variables start with “is”. (if it’s not necessary then you can use a general naming convention). <br/> <br/>
**Example:**
 <br/> 
isUser = True 
 <br/> <br/>
## Constants Name:
Constants are usually defined on a module level and written in all capital letters with underscores separating words. <br/> <br/>
**Examples:** <br/>
MAX_OVERFLOW
 <br/>
 <br/>
## Method Name: <br/>
 <br/>
Method name should be in pascal casing.  <br/> <br/>

**Example:** <br/> 
public void MyMethod() <br/>
   { <br/>
     System.out.printf(“This recipe has saved”); <br/>
   } <br/>
## Class Name: <br/>
Class names should normally use the Pascal Casing convention. <br/> <br/>
**Example:** <br/> 
class DietChart <br/>

## Exception Names:
Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (if the exception actually is an error).
## Indentation:
Use 1 tab per indentation level. <br/> <br/>
**Example:** <br/> 
if (thisThing and anotherThing) <br/>
{ <br/>
DoSomething(); <br/>
}
