### Inheritance 
 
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

Two different classes with the same behavior `void Run(int distance);`

````
<details>
  <summary> ex00 </summary>
</details>