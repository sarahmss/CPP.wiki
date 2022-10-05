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
````

Two different classes with the same behavior `void Run(int distance);` are inheriting characteristics of a possible Animal class that can be written such as:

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

* private: means that this attribute or function is accessible only for the class 
* protected: means that this attribute or function is accessible for the class and for its derived objects
* public: accessible for everywhere

<details>
  <summary> ex00 </summary>
</details>