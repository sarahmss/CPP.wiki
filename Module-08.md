## STL (standard template library)
* It is a set of c++template classes to provide common programming data structures - lists, stacks, arrays, maps...- and functions.
* It is composed of 4 components.

### 1. Algorithms: 
* Defines a collection of functions designed to be used on a range of elements.

### 2. Containers:
* store objects and data.

### 3. Functions:
* In classes where the function call operator has been overloaded, we call its instances of "function objects" or "functors".

### 4. Iterators: equivalent to pointers, used for working upon a sequence of values.
* 
Containers: 
Algorithms: collection of functions 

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


 