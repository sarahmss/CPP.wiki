This first module of C++ is designed to help you understand the specificities of the language when compared to C. Time to dive into Object Oriented Programming!

***
### ex02

<details>
  <summary> Time </summary>
 paying attention to the log file we can see the time [y.m.d_h.mm.s] at the beginning of each line:

> [19920104_091532]

` _displayTimestamp( void ) ` function will format it. To do so, we need [`std::time`](https://en.cppreference.com/w/cpp/chrono/c/time) structure and [`localtime()`](https://www.programiz.com/cpp-programming/library-function/ctime/localtime) function.

```cpp 
# include <ctime>
{
	std::time_t	        timestamp = std::time(NULL);
	tm			*time = localtime(&timestamp);
}
```
</details>

<details>
  <summary> Deposit </summary>

for deposits functions

* [19920104_091532] index:0;p_amount:42;deposit:5;amount:47;nb_deposits:1
* p_amount: previous amount
* Deposit: received parameter
* Amount: amount in the account
* nb_deposits: number of deposits in the account

</details>

***

<details>
  <summary>00.Namespaces </summary>

Defines a scope where every variable or function placed there can be assigned the same as an existing one without conflict.
 `namespace [NamespaceName]{}` In CPP, all the names in the global scope belong to the namespace. When a name in the global scope does not explicitly belong to a namespace, then automatically the name belongs to the global namespace. To indicate that a name in the global scope belongs to a namespace, we need to give the name of the namespace to which this name belongs.       
*  A namespace is a declarative region that provides a  scope to the identifiers (names of elements) inside it.
* it allows us to create two variables or member functions having the same name. 
*  `::` - scope operator (used to qualify hidden names so that you can still use them) 

```cpp 
namespace first_space
{
    void    func()
    {
        std::cout << "inside first_space" << endl;
    }
}

namespace second_space
{
    void    func()
    {
        std::cout << "inside second_space" << endl;
    }
}

int main(void)
{
    first_space::func();
    second_space::func();    
}
```
</details>

<details>
  <summary>01.Stdio streams</summary>  

      std namespace gives to us access to std input and std output through use of: 

       1. cin and cout: objects which allow us to print in standard output and read from standard input.

       2. \>\> and <<: operands that control the access of stdio files.

       3. endl: simplified object to put a \n independent of OS. 

```cpp 
      int    main(void)
      {
          char   buff[200];

          std::cout << "Hello, input a word" << std::endl;
          std>>cin >> buff;
          std::cout << buff << std::endl;
      }
```
</details>

<details>
  <summary>02.Class and instance</summary>  

 2. `class [ClassName]{};` When a class is defined, only the specification for the object is defined. This means that no memory or storage is allocated.  to use the data and access functions in the class you need an object created with `ClassName ObjectName`
*  it is a user-defined data type
* hold its own data members and member functions
* Data members are the data variables
* `.` dot operator can be used to access class members such as data and functions
> 
	Class method:
		1. it is basically a function that defines the behavior of a class
		2. Constructor: it is a class method
			default constructor: automatically creates a constructor
			it follows some rules:
				a. it does not have a return type
				b. it has the same name as the class
				c. it must be public
<details>
  <summary> in .hpp file we declare our class</summary>  
  
```cpp
          #ifndef SAMPLE_CLASS_H
          # define SAMPLE_CLASS_H

          class Sample // identifier of a class
          {
             public:
                 Sample(void); // Construction function
                 ~Sample(void); //  Destruction function
          };
```
</details>

<details>
  <summary> in .cpp  file we define the attributes of our class </summary>  
  
  a constructor and a detructor in cpp do not return.
  
```cpp
    #include <iostrem>
    #include "Sample.class.hpp"

    Sample::Sample(void)
    {
       std::cout << "Constructor called" << std::endl;
    }

    Sample::~Sample(void)
    {
       std::cout << "Destructor called" << std::endl;
    }
```
</details>
</details>



<details>
  <summary>03.Member attributes and Member functions</summary>  
in CPP we have the possibility to declare a function directly in our class.
  * functions used to manipulate variables in a class <br> *along with the data members, defines the properties and behavior of the objects in a class


<details>
  <summary> .hpp</summary>  
  
```cpp
          #ifndef SAMPLE_CLASS_H
          # define SAMPLE_CLASS_H

          class Sample 
          {
             private:
                 int foo; // attribute member
             public:
                 Sample(void); 
                 ~Sample(void); 
                 void    bar(void); // function member
          };
```
</details>

<details>
  <summary>.cpp </summary>  
  
```cpp
    #include <iostrem>
    #include "Sample.class.hpp"

    ... 

    void Sample::bar(void)
    {
       std::cout << "Member function called bar" << "endl";
    }
```
</details>
</details>
  
<details>
     <summary> 04.this </summary> 
  
  this is a self keywolrd which corresponds to a pointer in the current instance.
  
     <details>
  <summary>.cpp </summary>  
  
```cpp
    #include <iostrem>
    #include "Sample.class.hpp"

    ... 

    void Sample::bar(void)
    {
       std::cout << "Constructor called" << "std::endl";
       this->foo = 42;
       std::cout << "this->foo:" << this->foo << std::endl;
    }
```
</details>

</details>


  <details>
  <summary>05.initialization list</summary>  
    To classes with multiple attributes we can initiliaze all of then usin this keyworld and assinging a value to it.
    but is quite simple to use a initialization list which follows the syntax in .cpp file.
   <details>
  <summary> .hpp</summary>  
  
```cpp
          #ifndef SAMPLE_CLASS_H
          # define SAMPLE_CLASS_H

          class Sample 
          {
             public:
                 char a1;
                 int  a2;
                 float a3;
     
                 Sample(char p1, int p2, float p3); 
                 ~Sample(void); 
                 void    bar(void); // function member
          };
```
</details>
  
 <details>
  <summary>.cpp</summary> 
   
```cpp
    #include <iostrem>
    #include "Sample.class.hpp"

    ...
    void Sample::Sample(char p1, int p2, float p3) : a1(p1), a2(p2), a3(p3) // Initialization list syntax
    {
          std::cout << "Constructor called" << "std::endl";
          std::cout << "this->a1:" << this->a1 << std::endl;
          std::cout << "this->a2:" << this->a2 << std::endl;
          std::cout << "this->a3:" << this->a3 << std::endl;
       
    }
```
</details>
   
 </details>
 
  <details>
  <summary>06.Const </summary> 
  </details>
  
  <details>
  <summary>07.Visibility </summary> 

	Access modifiers:
		1. What is private in your class will be hidden, this means that can't be accessed out of it. by default, everything inside our class is private.
		2. Protected means that
		3. Public allow us to access info outside of the class

  </details>
  
  <details>
  <summary>08.Class vs Struct </summary> 
  The principle of structs was extended in CPP. this way structs and classes work exactly the same way in CPP. The difference is that the scope of a class is private by default.
  
   <details>
  <summary> struct.hpp</summary>  
  
```cpp
          #ifndef SAMPLE_CLASS_H
          # define SAMPLE_CLASS_H

          struct Sample 
          {
                 int foo;
                 Sample(void); 
                 ~Sample(void); 
                 void    bar(void) const; 
          };
```
</details>
  
 <details>
  <summary>class.hpp</summary> 
   
```cpp
          #ifndef SAMPLE_CLASS_H
          # define SAMPLE_CLASS_H

          class Sample 
          {
                 int foo;
                 Sample(void); 
                 ~Sample(void); 
                 void    bar(void) const; 
          };
```
</details>
 </details>

 <details>
 <summary>09.Accessors</summary> 
   in our class often we have private attributes, however, we want to know the value of these attributes without changing their value.
   Because getter will access on read-only mod we must define it as const function;


  <details>
  <summary>class.hpp</summary> 
   
```cpp
          #ifndef SAMPLE_CLASS_H
          # define SAMPLE_CLASS_H

          class Sample 
          {
              private:
                 int foo;
      
              public:
                 Sample(void); 
                 ~Sample(void);
                void  SetFoo(int value);
                int   GetFoo(void);
                  
      };
```
 </details>
   
<details>
  <summary> class.cpp </summary> 
   
```cpp
  Sample::GetFoo(void) const
  {
      return (this->foo);
  }
      
  Sample::SetFoo(int value)
  {
      this->foo = value;
  }
```
 </details>
 </details>
    
 <details>
 <summary>10.Comparisons</summary> 
 
 in C, 2 structs with the same values but different addresses will return a failing comparison through (==) operator.
 phisical equality or struct equality
 
   <details>
  <summary>class.hpp</summary> 
   
```cpp
          #ifndef SAMPLE_CLASS_H
          # define SAMPLE_CLASS_H

          class Sample 
          {
              private:
                 int foo;
      
              public:
                 Sample(void); 
                 ~Sample(void);
                void  SetFoo(int value);
                int   GetFoo(void);
                int compare(Sample *other) const;
                  
      };
```
 </details>
 
 <details>
  <summary> class.cpp </summary> 
   
```cpp
  Sample::Compare(Sample *other) const
  {
    if (this->foo < other->foo)
      return (-1);
     if (this->foo > other->foo)
      return (1);
    return(0);
      }
```
 </details>
 </details>
   
  <details>
 <summary>11.Non member attributes and non member functions </summary> 

* Since we have member attributes and functions inside of a class, outside of it, we can also have nonmember attributes and functions.  

* This means that we will have variables and functions existing at the class level and not at the instance level.

* Member functions get called on instances and have this pointer available; non-members don't.

* A member function is invoked on an object and has access to the fields of the class.

* Member functions can be polymorphic (via the virtual keyword) which is essential for OOP.

* Static Function: It is a member function that is used to access only static data members. It cannot access non-static data members not even call non-static member functions. It can be called even if no objects of the class exist. It is also used to maintain a single copy of the class member function across different objects of the class.

```cpp
class Sample
{
  static int getnbbInst();
  void f();
private:
  static int nbInst;
};

void g();
```


 </details>    
 <details>
 <summary>12.Pointers to members </summary> 
 </details>
    

***

source
* [std::cout](https://pt.stackoverflow.com/questions/151604/diferen%C3%A7a-entre-stdcout-e-cout)
***

