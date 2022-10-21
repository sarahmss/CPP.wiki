### nested classes

Embarcade classes mean that we can define a class in the scope of other one

```cpp

class Cat
{
   public:
   ...
   class move
   {
       ...  
   }
}
int main()
{
   Cat someCat;
   Cat::move catMovement;
}
```

### Exceptions
a new way of handling errors, reporting `through` messages.
Exceptions are runtime anomalies or abnormal conditions that a program encounter during its execution.

1. `try`: represents a block of code that can throw an exception
2. `catch`: is executed when a particular exception is thrown
3. `throw`: used to throw an exception or to list the exceptions that a function throw but doesn't handle 

```cpp

void test1()
{
   try
   {
      // do some stuff here
      if (/* there's an error */)
      {
          throw std::exception();
      }
      else
      {
          // Do more stuff
      }
   }
   catch (std::exception())
   {
       // Handle error here
   }
}
          

```
