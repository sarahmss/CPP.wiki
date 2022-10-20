### sub-typing polymorphism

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

> In case of an `Undefined reference to vtable` error, The solution is to ensure that all virtual methods that are not pure are defined. Note that a destructor must be defined even if it is declared pure-virtual