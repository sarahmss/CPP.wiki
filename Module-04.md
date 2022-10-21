# sub-typing polymorphism

* Runtime Polymorphism is achieved by function overriding. here the compiler determines which function call to bind to the object after deducing it at runtime.
* A virtual function is a member function that is declared in the base class using the keyword virtual and is re-defined (Overriden) in the derived class
* Virtual function are always declared with a base class and overridden in a child class

in inheritance, we can redefine in a child class the behavior of the main class which is called function overriding.
Virtual means that the link will be dynamic and not static. 
<details>
  <summary> example </summary>

````cpp
class Character 
{
    public:
      Character();
      Character(Character const &);
      Character & operator=(Character const &);
      ~Character();

      void SayHello(std::string const & target);
}

class Warrior: public Character 
{
    public:
      Warrior();
      Warrior(Warrior const &);
      Warrior & operator=(Warrior const &);
      ~Warrior();

      void SayHello(std::string const & target);
}
````
void Character::SayHello(std::string const & target)
{

}
void Warrior::SayHello(std::string const & target)
{

}

int main()
{
     Warrior *   a = new Warrior; // Ok because Warrior is a Warrior
     Character * b = new Warrior;  // Ok because Character is a Warrior
     Warrior *   c = new Character; // not ok because Warrior is not a character
}
</details>

> In case of an `Undefined reference to vtable` error, The solution is to ensure that all virtual methods that are not pure are defined. Note that a destructor must be defined even if it is declared pure-virtual. 

# Pure virtual functions and Abstract classes

* We cannot create objects of abstract classes
* A pure virtual function is a virtual function for which we can have an implementation, but we must override that function in the derived class
* A pure virtual function is declared by assigning 0 in the declaration ` virtual void MakeSound() = 0;`
* A class is abstract if it has at least one pure virtual function. 

In synthesis, we declare in the parent class that the function exists but the behavior will be seted in each child class. 
> For example, let Shape be a base class. We cannot provide implementation of function draw() in Shape, but we know every derived class must have implementation of draw()