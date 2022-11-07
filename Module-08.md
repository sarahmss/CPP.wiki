## STL (standard template library)

* It is a set of c++template classes to provide common programming data structures - lists, stacks, arrays, maps...- and functions.
* Strongly based on templates usage
* simplify data structure management
> All in all, the STL gives C++ a new level of abstraction. Forget programming dynamic arrays, linked lists, and binary trees; forget programming different search algorithms. To use the appropriate kind of collection, you simply define the appropriate container and call the member functions and algorithms to process the data.
The STL's flexibility, however, has a price, chief of which is that it is not self-explanatory. Therefore, the subject of the STL fills several chapters in this book.

* It has 4 components.

### 1. Containers:

![image](https://user-images.githubusercontent.com/62228465/200206871-b5f61296-00a9-47b6-8ea1-6e3d976def2e.png)


* store objects and data.
```cpp
template <typename T, typename Container = <T>>
```

1. Vector:   
     a) serial container type which supports iterators of random access. <br>
     b) They can be instantiated as primitive types -int, float, char- or with user-defined types (classes).<br>
     c) To remain contiguous in memory it moves the entire block place to place:<br>
![image](https://user-images.githubusercontent.com/62228465/199979281-cd6f21fb-c463-4e40-964c-bd3e9df7c9d0.png)

2. Lists:

3. Deque:
     a) linked lists of arrays <br>
     b) it is not as fast as a vector <br>
     c) local blocks of memory allow insertion without relocating all memory <br>
     d) indexing an element in a deque is twice more cost then in a standard vector.
![image](https://user-images.githubusercontent.com/62228465/199988967-c076b5be-22c2-4b5b-9999-e6a56caa2c0b.png)


4. Sets:

5. Map:


### 2. Algorithms: 
* manipulating data in containers
* Defines a collection of functions designed to be used on a range of elements.


### 3. Functions:
* In classes where the function call operator has been overloaded, we call its instances of "function objects" or "functors".

### 4. Iterators: 
* Access data in containers
* equivalent to pointers, used for working upon a sequence of values.
*  store specific types of information which means that they must be implemented with the same type of target container.
* Containers offer the `begin()`, `end()`, `rbegin()` and `rend()` methods to allow the use of iterators. 



***

1. ex00: `template <typename T> easyfind(T &container, int toFind)` find the first occurrence of the second parameter in the first parameter. no occurrence -> throw an exception.

2. ex01: 


3. ex02:
Stack it is a container derived from deque and defined: 

```cpp

Defined in header <stack>
template<
    class T,  //type of the stored elements
    class Container = std::deque<T> // type of underlying container used to store elements
> class stack;

```
> The std::stack class is a container adaptor that gives the programmer the functionality of a stack - specifically, a LIFO (last-in, first-out) data structure.
The class template acts as a wrapper to the underlying container - only a specific set of functions is provided. The stack pushes and pops the element from the back of the underlying container, known as the top of the stack.

* Container c (protected member object): the underlying container
            
* why do you want an iterable stack and not, say, a straight deque?

***

 ### Refs

* [Back to Basics c++ containers](https://www.youtube.com/watch?v=6OoSgY6NVVk&t=1346s&ab_channel=javidx9)

* [std::find](https://en.cppreference.com/w/cpp/algorithm/find)

* [stl tutorial](http://tinf2.vub.ac.be/~dvermeir/c++/stl-tutorial/tutorial_9.html)