BOOT CAMP 1  
Week 1, Monday 6/17/17  

Week 1 - ch. 6,8
Week 2 - ch. 20
Week 3 - ch. 21
Week 4 - odds and ends 

Javadoc comments that go before methods 
/**  
Use this space to explain your methods to users/clients
*/    
 
Include a license header with /* */ type of comments and include the comment so graders can access code  

Lab 1 Notes: 
if (i==j)
if (i+j = row total)  

Classes  
   a class represents a piece of data that goes together  
   instance data: variables that are declared at the class level, Example: public double x; and public double y; 
   to use instance data, you must create the object in memory. Example: Point p1 = new Point();
   to assign the instance data value example: p1.x = 1.6; and p1.y = 1.2;
   The minimum stuff that goes with a class: the data that will be held in it 
   each new instance of an object has its own instance data 
   class is the blueprint, while the object/instance is the house  

method formats
   accessSpecifer returnType methodName (parameterList)

Access types 
   set/setters/mutators 
   get/getters/accessors  

Data hiding
   when the instance data is private  
   + public interface in UML 
   - private in UML

Stale data
    some data is the result of a calculation 
    when there is redundant data, make sure that your methods maintain that data  

Class layout
   fields first
   constructors next
   methods last (accessors and mutators are usually grouped together) 

Constructor
   abbreviated as ctor 
   default constructor is create if you don't make one, and they are set to zero 
   
-------------------------------------------------------------------------------------------------------------------------
Week 1, Tuesday - 6/18/17

constructor/shadowing questions 
   public Point ( double x, double y)
      this.x = x;
      this.y = y;  

Constructors
   usually it is public
   starts with public then name of the file 
   the constructor is always called in the paren after the new 
   Every object has a constructor, and if you don't write one, all of the values will automatically set to zero/false   
   a default constructor is written for you only if you do not write one
   if you write a constructor, the program does not write one for you
   so, if you want a constructor that will accept arguments and some with no arguments, you must write two constructors  

Passing objects as arguments
   you can pass the reference to an object as an argument 
   allows you to manipulate the object that the variable is pointing to
   it doesn't change the variable, but the object that it references  

How to save zip from from modules  to eclipse 
   file > import > find zip file > general > archive file > browse for it and open it > choose which file to save it as   

Overloading methods and constructors 
   when two more more methods in a class have the same name as long as their parameter lists are different 
   ex: public int add(int num1, int num2) AND public int add(String str1, String str2) <-- two data types  
   "binding" - when java find the correct overloaded method, by finding the correct signature   

Working on the point example:   
   the methods that are not static can be called whenever
   examples of overloading methods in case user puts in points in different formats 

toString method
   write a toString method example: 
   public String toString() {
      return "Point(x=" + getX() + ", y = " + getY() + ")");
   }
   
Static methods
   anyone can call it even without an object
   use the class name to access it  

-------------------------------------------------------------------------------------------------------------------------
Week 1, Wednesday 6/18/17

Quiz1 
public class Name {
   private String first; 
   private string last;

   public Name() {
      first = ""; 
      last = ""; 
   }
   public Name(String f, String l) {
      first = f; 
      land = l;
   }

   public String getFirst() {
      return first; 
   }
   public void setFirst(String f) {
      first = f; 
   }
   public getLast() {
      return last; 
   }
   public setLast(String l) {
      last = l;
   }
   public String getFullName() {
      return first + "" + last; 
   }
}
   