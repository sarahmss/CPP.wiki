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
