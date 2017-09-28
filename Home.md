# BOOT CAMP 1  
Week 1, Monday 7/17/17  

### Overview 
Week 1 - ch. 6,8
Week 2 - ch. 20
Week 3 - ch. 21
Week 4 - odds and ends 


# Javadoc 
* comments that go before methods 
/**  
Use this space to explain your methods to users/clients
*/    
 
Include a license header with /* */ type of comments and include the comment so graders can access code  

### Lab 1 Notes: 
   * if (i==j)
   * if (i+j = row total)  

### Classes  
   * a class represents a piece of data that goes together  
   * instance data: variables that are declared at the class level, Example: public double x; and public double y; 
   * to use instance data, you must create the object in memory. Example: Point p1 = new Point();
   * to assign the instance data value example: p1.x = 1.6; and p1.y = 1.2;
   * The minimum stuff that goes with a class: the data that will be held in it 
   * each new instance of an object has its own instance data 
   * class is the blueprint, while the object/instance is the house  


### method formats
   * accessSpecifer returnType methodName (parameterList)


### Access types 
   * set/setters/mutators 
   * get/getters/accessors  


### Data hiding
   * when the instance data is private  
   * + public interface in UML 
   * - private in UML


### Stale data
    * some data is the result of a calculation 
    * when there is redundant data, make sure that your methods maintain that data  

### Class layout
   * fields first
   * constructors next
   * methods last (accessors and mutators are usually grouped together) 

### Constructor
   * abbreviated as ctor 
   * default constructor is create if you don't make one, and they are set to zero 
   
-------------------------------------------------------------------------------------------------------------------------
Week 1, Tuesday - 7/18/17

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
Week 1, Wednesday 7/18/17

QUIZ 1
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

-to test classes:
   -sometimes people put in a main method to test the class 
   -then create a new object and test of the the class methods 


Chapter 8: a second look at classes and objects 


-Types of members in a class: 
   -fields, methods and classes (these can be private, public, protected) 
   -if you have a class (Foo) in a class (X), you call the embedded class with the .operators as such: X.Foo


-static or not? 
   -is it a class (field or method) or is it an instance (field or method)? 


-Review of instance fields and methods
   -Java Memory Model 
      -code - methods byte codes 
      -use static to access class data, one copy 
      -execution stack - constantly growing and shrinking, things "push"(method call) and "pop" (method return), holds: local variables, where I am in each method currently executing
      -heap - all objects (instances of classes), key word new   

-Static class Members
   -they don't belong to a single instance of a class
   -use the class name instead of the instance name to access 
   -"do not let this guy have access to an object"

-------------------------------------------------------------------------------------------------------------------------
Week 1, Thursday - 7/20/17


enumerated types
   aka enum
   used to list out the possible data types in a class 
   convention is to think of them like constants have them capitalized
   general format: enum ClassName { };
   enum Weekday {SUNDAY, MONDAY, TUESDAY, SATURDAY};
   Weekday X = Weekday.SUNDAY; (to differentiate from the enum SUNDAY)7878878

------------------------------------------------------------------------------------------------------------------------
Week 2, Monday - 7/24/17

- Model view controller 
   -model: do the "math" here, doesn't know about user (TicTacToe model) 
   -view: knows about model and interacts with the user (TacTacToe game) 
   -controller: main (p1.java) 

-------------------------------------------------------------------------------------------------------------------------
Week 2, Tuesday = 7/25/17

QUIZ 3

public class RockPaperScissors {
   private static enum Value {ROCK, PAPER, SCISSORS};  
   private Value next = Value.ROCK; 
   private Value value; 

   public RockPaperScissors() {
      value = next;
      if (next == Value.ROCK) 
         next = Value.PAPER;
      else if (next == Value.PAPER)
         next = Value.SCISSORS;
      else 
         next = Value.ROCK;
   }
   public Value getValue() {
      return value; 
   }
}

--------------------------------------------------------------------------------------------------------------------------
Week 3, Monday - 7/31/17

using arrays for stacks
-push: make sure the array is not already filled up
-pop: make sure the stack is not empty, throw exception if is empty 
-peek: make sure the stack is not empty, throw exception if is empty

using linked lists for stacks 

-----------------------------------------------------------------------------------------------------------------------
Week 3, Wednesday - 8/1/17

Quiz 4 
private boolean inFirstHalf(Node p) {
   int position = 0; 
   for (Node q = head; q != p && q != null; q = p.next) {
      position++; 
   }
   //what if we never found p? 
   int count = 0; 
   for (Node q  = head; q != null; q = q.next) {
      count++; 
   }
   return 2*position <= count;
}


ADT: abstract data type
-stack (operations: push, pop, peek, empty, size)
 when you pop the stack, you should set the popped item to null so the garbage collector can get it 
-queue (enqueue - at back , dequeue - in front, empty, peek, size) 
       
--------------------------------------------------------------------------------------------------------------------------
WEEK 3 - Wednesday 
Generic classes 

things to be aware of:
- don't use primitive data types (use wrapper classes instead) 
- you can't do a new E () - java won't be able to know what E is at run time 
- you can't have a static variable of type E 
- add "static <E>" before class name when you use a generic type \

------------------------------------------------------------------------------------------------------------------------
WEEK 4 - Monday
J- unit testing, Exceptions 

Testing 
- Part of the design process (very must like javadoc documentation) 
- Does it work? (does it behave as specified?) - usually the number 1 important thing 
- Software is constantly changing (new features, fixing problems) - worry about regression 
- Does this piece work? (aka unit testing) - glass box testing, would like to automate running these tests 
- Does everything work together? (integration testing) - black box testing 
- Some other tests: stress testing, volume testing, disaster testing 
   
- @Test - put before method header and the testing method will run 
- @Ignores - put before method header and the testing method will NOT run 
- @Setup, @Before, @BeforeClass, @After, @AfterClass (Avoid these guys for this class) 
- assertTrue, assertFalse, 
- assertEquals(label, expected, expression) expected == expression 
- assertSame(label, expected, expression) expected.equals(expression) - Can use assertNotSame for copy and append methods

Lab 9 
- Right click on file > new > JUnit Test Case (click generate comments, and choose JUnit 4) > next 
- @Test(expected = IllegalAgrumentException.class) 

---------------------------------------------------------------------------------------------------------------------
WEEK 4 - Tuesday 
array, linked list, arraylist implementation of stacks and queues for final!! 

QUIZ 6 array list implementation of a stack. 
import java.util.ArrayList; 
import java.util.EmptyStackException; 

public class Quiz6<E> {
   private ArrayList<E> stack; 

   public Quiz6() {
      stack = new ArrayList<E>();
   }

   public boolean empty() {
      return stack.isEmpty();
   }

   public void push(E data) {
      stack.add(data);
   }

   public E peek() {
      if (empty())
         throw new EmptyStackException();
      return stack.get(stack.size() -1);
   }

   public E pop() {
      E data = peek(); 
      stack.remove(stack.size() - 1); 
      return data; 
   } 
}

LINKED LIST IMPLEMENTATION OF QUEUE - ctor, dequeue, enqueue, peek, empty, toString, Equals 
delete/dequeue from head
add/enqueue from tail 

public class Queue<E> {
   private class Node {
      public E data; 
      public Node next; 
      public Node(E data, Node next) {
         this.data = data;
         this.next = next;
      }
   }
   private Node head, tail; 

   public Queue() {
      head = null; 
      tail = null; 
   }
   
   public E dequeue() {
      E data = peek();
      //now delete head node from linked list
      head = head.next; 
      if (head == null)
         tail = null;
      return data; 
   } 

   public void enqueue(E data) {
      if (tail != null) {
         tail.next = new Node(data, null);
         tail = tail.next;
      } else {
         tail = new Node)data, null);
         head = tail; 
      } 
   } 
 
   public E peek() {
      if (empty())
         throw new IllegalStateException("can't peek an empty stack");
      return head.data; 
   }

   public boolean empty() {
      return head==null;
   }

   public String toString() {
      Arraylist<String> dataStrings = new ArrayList<>(); //for building a string! populate with each Node element 
      for (Node p = head; p != null; p = p.next)         //parses through linked list and adds everything to arraylist
         dataStrings.add(p.data.toString());
      return String.join(", ", dataStrings);
   }

   public boolean equals(Queue <E> other) {
      if (this == other) 
         return true; 
      Node p = this.head; 
      Node q = other.head; 
      while (p != null && q != null) {
         if (!p.data.equals(q.data));
            return false; 
         p = p.next; 
         q = q.next;  
      }
      return p == null && q == null;
   }
}


   