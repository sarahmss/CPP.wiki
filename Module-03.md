
***

### Inheritance 

The capability of a class to derive characteristics and behaviors from another class is called inheritance.

* new class created: `derived class` `child class` `sub class `
* existing class: `base class` `parent class` `super class`
* in inheritance the derived class inherits all the properties of the based class and can add new features to its own
* access-specifier: `private ` `public` `protected`
>  When a base class is privately inherited by the derived class, public members of the base class become the private members of the derived class and therefore, the public members of the base class can only be accessed by the member functions of the derived class. 
 
* private: means that this attribute or function is accessible only for the class 
* protected: means that this attribute or function is accessible for the class and for its derived objects
* public: accessible for everywhere

![image](https://user-images.githubusercontent.com/62228465/194732320-d9b838fb-b8d0-4dc6-b22d-3176741be36c.png)

<details>
  <summary> without inheritance </summary>

````cpp
class Cat 
{
    private:
      int _numberOfLegs;
    public:
      Cat();
      Cat(Cat const &);
      Cat & operator=(Cat const &);
      ~Cat();

      void Run(int distance);
      void scornSomeone(std::string const & target);
}

class Pony 
{
    private:
      int _numberOfLegs;
    public:
      Pony();
      Pony(Pony const &);
      Pony & operator=(Pony const &);
      ~Pony();

      void Run(int distance);
      void doMagic(std::string const & target);
}
````
</details>

Two different classes with the same behavior `void Run(int distance);` are inheriting characteristics of a possible Animal class that can be written such as:

<details>
  <summary> with inheritance </summary>

````cpp

class Animal 
{
    private:
      int _numberOfLegs;
    public:
      Animal();
      Animal(Cat const &);
      Animal & operator=(Animal const &);
      ~Animal();
      void Run(int distance);
}

class Cat : public Animal
{
    public:
      Cat();
      Cat(Cat const &);
      Cat & operator=(Cat const &);
      ~Cat();

      void scornSomeone(std::string const & target);
}

class Pony : public Animal
{
    public:
      Pony();
      Pony(Pony const &);
      Pony & operator=(Pony const &);
      ~Pony();

      void Run(int distance);
      void doMagic(std::string const & target);
}
````
</details>


***

<details>
  <summary> ex03 </summary>

|           Type          |                                                      scheme                                                     |                        definition                        |
|:-----------------------:|:---------------------------------------------------------------------------------------------------------------:|:--------------------------------------------------------:|
|    Single Inheritance   | ![image](https://user-images.githubusercontent.com/62228465/194732634-ebaf75bf-c8d2-4107-90f7-46779a6b0322.png) |     one subclass is inherited by one base class only.    |
| Multilevel Inheritance: | ![image](https://user-images.githubusercontent.com/62228465/194732552-e28e0415-2293-40d7-843b-2cc532e8a0af.png) |  a derived class is created from another derived class.  |
|  Multiple Inheritances  | ![image](https://user-images.githubusercontent.com/62228465/194732571-8f76f0e3-33d7-402a-9b81-a2b01349ba16.png) | one subclass is inherited from more than one base class. |

1. **Multipath inheritance**: two base classes and these two base classes have one common base class is called multipath inheritance. Ambiguity can arise in this type of inheritance. Avoiding ambiguity using 

a) Scope resolution operator: we can manually specify the path from which data member a will be accessed

b) Virtual base class: ensure that the correct function is called for an object. Allow us to override methods in subclass. It works witha vtable, which choose the correct function to overriten ones.

![image](https://user-images.githubusercontent.com/62228465/194732988-80e479ff-391f-4c0a-8268-33fe68cae689.png)


</details>


***
### Refs
[Inheritance](https://www.geeksforgeeks.org/inheritance-in-c/#:~:text=Inheritance%20is%20a%20feature%20or,%E2%80%9D%20or%20%E2%80%9Cparent%20class%E2%80%9D.)

[Virtual Functions](https://www.geeksforgeeks.org/virtual-function-cpp/)