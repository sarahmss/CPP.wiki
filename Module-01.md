# Module 01

<details>
  <summary> Memory Management </summary>

In OOP allocating objects with malloc, it is not a good idea since it doesn't call the constructor of your objects. Because of that, we will be using `new` and `delete` operators.

> The new operator denotes a request for memory allocation on the Free Store. If sufficient memory is available, a new operator initializes the memory and returns the address of the newly allocated and initialized memory to the pointer variable

```cpp

Sample   static_instance = Sample();
Sample   *dinamic_instance = new Sample();
Sample   *dinamic_array_instance = new Sample[42];

       .
       .
       .
delete    dinamic_instance;
delete    [] dinamic_array_instance;
```
</details>

<details>
  <summary> References </summary>

in C we use pointers when we want to use heap memory and manipulate its address. In CPP, a reference is a pointer that is constant (it is always pointing to the same where) and never void. On the surface, both references and pointers are very similar as both are used to have one variable provide access to another.
1. A reference variable is an alias, that is, another name for an already existing variable
2. Implemented by storing the address of an object
3. A reference cannot be re-assigned, and must be assigned at initialization.
4. A reference shares the same memory address with the original variable but also takes up some space on the stack.
5. References only offer one level of indirection
6.  references are most useful in a class’s public interface.
7. References are usually preferred over pointers whenever you don’t need “reseating”.
```cpp

int   number_of_balls = 42;
int   *balls_ptr = &number_of_balls;
int   &bals_ref = number_of_balss;

std::cout <<  number_of_balls  << *balls_ptr << bals_ref ;
```
</details>

<details>
  <summary> Filestreams </summary>
There are some streams - such as `cout` and `cin` - to interact with files. They are `std::ifstream` which means input file stream and `std::ofstream` which means output file stream.

```cpp
std::ifstream   ifs("numbers);

.
.
.

ifs.close();

```
</details>

***

## 00.
 The aim of this exercise is to determine in what case it’s better to allocate the zombies on the stack or heap.

***

## 01. 

***

## 02.