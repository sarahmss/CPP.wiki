# Type casting

quando há a intenção de converter tipos distinto a gente precisa usar o casting. é algo que a gente ja conhece do c. e o que o casting do c faz implicitamente é testar alguns dos castings explicitos que a gente vai ver durante essa lista de cpp. mas se ja o c ja faz isso implicitamente, pq usar diferente tipos de type casting? basicamente o c-styile-cast n tenta usar o dynamic cast que é muito importante quandoa  gente ta tratando de plimorfismos entre as classes. 

C-style-cast
> can be extremely dangerous because of the ability to devolve into a reinterpret_cast, and the latter should be preferred when explicit casting is needed, unless you are sure static_cast will succeed or reinterpret_cast will fail. Even then, consider the longer, more explicit option.

static_cast -> ordinary type conversions -> perform explicit type conversions for standard data types that would otherwise happen automatically or implicitly -> allows a pointer to one object to be cast to an absolutely unrelated type without any complaint

reinterpret_cast -> low level reinterpreting of bit patterns->It is used to convert a pointer of some data type into a pointer of another data type, even if the data types before and after conversion are different. ->It does not check if the pointer type and data pointed by the pointer is same or not.

dynamic_cast -> pointer/references within an inheritance hierarchy -> uses runtime information to figure out if cast is valid (very expensive) -> can failed in runtime, so we need to build and architecture that detects the case where the dynamic cast will failed and handle it properly.-> don't know what the dynamic type of the object is. It returns a null pointer if the object referred to doesn't contain the type casted to as a base class (when you cast to a reference, a bad_cast exception is thrown in that case).

[Type casting](https://cplusplus.com/doc/oldtutorial/typecasting/)
Casting is temporarily or permanently changing the **interpretation** of an object by the compiler.

> A Cast operator is a unary operator which forces one data type to be converted into another data type.

It must be done using the following syntax:

` dest_type lhs = cast_type<dest_type> (rhs);`
Where lhs and rhs refer to left and right hand source, and the types of casting can be:

### 1. Static_cast   
* compile time cast (simplest type) <br> 
* manage implicit or explicit conversion <br> 
* it just works with public inheritance <br>

```cpp
    float f = 3.5;
    int b = static_cast<int>(f);
```

```cpp
 Derived d1;
 Base *b1 = (Base *)(&d1);
 Base *b2 = static_cast<Base *>(&d1) 
``` 
  
### 2. Reinterpret_cast
                                                            
* Used to convert a pointer of some data type into a pointer of another data type <br>
* Doesn't check if the address of pointer type or the data pointed  are the same <br> 
* used when we're working with bits <br>

```cpp
   class s;  
   int *p = reinterpret_cast<int*>(&s) 
   char *ch = reinterpret_cast<char*>(p)
```

```cpp 
   int *p = new int(65);
   char *ch = reinterpret_cast<char *>(p);
```
                
### 3. dynamic_cast<>   
* used to safe downcasting at run time<br>
* to work with it, there must be one virtual function in the base class <br> 
* works only polymorphic base since it uses this info to decide safe downcasting <br>

### 4. const_cast     
* cast away rhe constness of varaibles <br> 
* change non-const class members inside a const member function<br> 
* Pass const data to a function that doesn't receive const <br> 
* Has an undefined behavior when trying to change a value that is initially declared as const 
* safer than simple type casting<br> 
* used to cast away volatile attribute 

```cpp
class example_class {
    private:
         int roll;
    public:
       student(int r):roll(r){}
       void changing_const() const
       {           
           (const_cast<student *>(this))->roll = 5;
       } } 
```
 ```cpp
 const int *ptr1 = &something;
 int *ptr1 = const_cast<int *>ptr1 func(ptr1); 
```

***
* ex00: static cast

* ex01: reintrerpretet cast

> "an unsigned integer type with the property that any valid pointer to void can be converted to this type, then converted back to pointer to void, and the result will compare equal to the original pointer".

*ex02