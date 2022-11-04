## STL (standard template library)
* It is a set of c++template classes to provide common programming data structures - lists, stacks, arrays, maps...- and functions.
* Strongly based on templates usage
* simplify data structure management
> All in all, the STL gives C++ a new level of abstraction. Forget programming dynamic arrays, linked lists, and binary trees; forget programming different search algorithms. To use the appropriate kind of collection, you simply define the appropriate container and call the member functions and algorithms to process the data.
The STL's flexibility, however, has a price, chief of which is that it is not self-explanatory. Therefore, the subject of the STL fills several chapters in this book.

* It has 4 components.
### 1. Algorithms: 
* Defines a collection of functions designed to be used on a range of elements.

### 2. Containers:
* store objects and data.
1. Vector:   
     a) serial container type which supports iterators of random access.
     b) They can be instantiated as primitive types -int, float, char- or with user-defined types (classes).

### 3. Functions:
* In classes where the function call operator has been overloaded, we call its instances of "function objects" or "functors".

### 4. Iterators: 
* equivalent to pointers, used for working upon a sequence of values.
*  store specific types of information which means that they must be implemented with the same type of target container.
* Containers offer the `begin()` and `end()` methods to allow the use of iterators. 
```cpp
	std::list<int>						lst1; // list containing ints
	std::map<std::string, IOperation *>	map1; // cpp hash table
	std::vector<int>					v1;
	std::vector<int>					v2(42, 100);
	
	lst1.push_back(1); // 1->17->42
	lst1.push_back(17);
	lst1.push_back(42);

	map1["opA"] = new OperationA;
	map1["opb"] = new OperationB;

	std::list<int>::const_iterator		it; // iterator is the stl equivalent to pointers 
	std::list<int>::const_iterator		ite = lst.end(); //pointer to the last member of the list 
	for (it = lst1.begin(); it != ite; ++it)
	{
		std::cout << *it << std::endl;
	}
	return 0;
```


 