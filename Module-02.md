
<details>
  <summary> ex00 </summary>
First of all, we need to understand fixed point numbers.  it is a representation with a specific number of bits reserved for the integer part and (a non-necessary equal) for the fractional part.

> For example, if your fixed point format was in decimal `IIIII.FFFFF` then the largest number you could represent would be `99999.99999` and the smallest non-zero number would be `00000.00001`

 Every bit of code that processes such a number has to have built-in knowledge of where the decimal point is

![image](https://user-images.githubusercontent.com/62228465/193960988-379e7e1b-a1c3-49f5-8bd8-9967aaa287a2.png)

A fixed point number just means that there are a fixed number of digits after the decimal point. A floating point number allows for a varying number of digits after the decimal point. The decimal part is stored in a fixed amount of bits, or the number is multiplied by how many digits of decimal precision is needed.

* Fixed point is a simple yet very powerful way to represent fractional numbers in computer.
* fixed point arithmetic is orders of magnitude faster than floating point arithmetic
*  it lacks the range and precision that floating point number representation offers

* Copy constructor is used to initializing the members of a newly
created object by copying the members of an already existing object.

* assignment operator replaces the contents of existing objects.
 
* If a new object has to be created before the copying can occur, the copy constructor is used (note: this includes passing or returning objects by value).

* If a new object does not have to be created before the copying can occur, the assignment operator is used.
</details>

<details>
  <summary> ex01 </summary>


[Simple Fixed-Point Conversion in C](https://embeddedartistry.com/blog/2018/07/12/simple-fixed-point-conversion-in-c/)

1.  `Fixed(const int int_num)`: as long as a fixed-point number is represented like `IIIIIII.FFFFFFF` <br>
		we shift left the int number <br>
			ex: 5	==	0000000000000101 <br>
			5 << 8	==	0000010100000000 <br>
2. `Fixed(const float float_num)`:


</details>


<details>
  <summary> ex02 </summary>

### Operator overloading

| Cause               | Operators                 |    Behavior   |
| ------------------- | ------------------------- | ------------- |
| Relational           |    `>` `<`  `==` `<=` `>=`| Compare lhs (hidden paramater indicated by ->this) with rhs|
| Assignment          |  `=` `+=` `*=` `/=` `-= ` `%=` | replaces the contents of existing objects after executing an action ex: lhs = (lhs + rhs) |
| Binary Arithmetic | `+` `-` `*` `/` `%` |  |
| Unary Arithmetic | `+` `--` `++` `-` |  |

> There is a problem when defining both the prefix and postfix operators because both of these versions use the same symbols, meaning that the overloaded versions of these operators have the same name. Moreover, they also have the same number and type of operands.
So to solve this problem, the postfix version take an extra parameter of type int. And when we use the postfix operator, the compiler automatically/implicitly supplies 0 as the argument for this parameter.

***
### Refs
[Overloading unary operator](https://www.geeksforgeeks.org/types-of-operator-overloading-in-c/#:~:text=Overloading%20Unary%20Operator%3A%20Let%20us,operating%20on%20a%20single%20operand.)

[Post fix increment/decrement](https://stackoverflow.com/questions/71317624/how-to-apply-operator-overloading-for-unary-postfix-operator)



</details>

<details>
  <summary> 1. Ad hoc polymorphism </summary>

Allow you to define many functions having the same name with different parameters per overload
```cpp
class Sample
{
   Sample(void);
   ~Sample(void);
   
   void bar( char const c ) const;
   void bar( int const n ) const;
   void bar( float const z ) const;
   void bar( Sample const & i ) const;
}
```
</details>

<details>
  <summary> 2. operator_overload </summary>

* Redefine the behavior of some operators to use in our class.

*  Here you are required to tell the compiler how the operators should be executed for the datatype you create.

* In a binary operator, we have two sides

* a) rhs expanding to “right-hand side”, similarly indicating that it is on the right of the = operator.

* b) lhs "left-hand side" it is an implicit pointer called with this



```cpp

```
</details>

<details>
  <summary> 3. canonical form </summary>

it is like a norm and it is a good practice to use it.

Composed by:

1. Default constructors
2. Copy constructor    ---> Creates a new instance
3. Destructors
4. Equal constructor  ---> Update current instance

```cpp

class Sample
{
   public:
      Sample( void ); // default
      Sample( int const n ); // parametric
      Sample( Sample const & src ); // copy
      ~Sample( void );
   private:
      int  _foo;
};

std::ostream & operator<<(std::ostream & o, Sample const & i);

```
</details>
