* Copy constructor is used to initializing the members of a newly
created object by copying the members of an already existing object.

* assignment operator replaces the contents of existing objects.
 
* If a new object has to be created before the copying can occur, the copy constructor is used (note: this includes passing or returning objects by value).

* If a new object does not have to be created before the copying can occur, the assignment operator is used.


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

```cpp

```
</details>

<details>
  <summary> 3. canonical form </summary>

```cpp

```
</details>
