### sub-typing polymorphism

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

