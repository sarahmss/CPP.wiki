# Templates

1. Generics: allows the usage of the same code with different data types. when we talk of functions, types of parameters must be known beforehand. with the idea of generics, we can pass the "Type" itself to the functions.

```cpp
template <typename T> // generic data type
void swap(T &arg1, T &arg2)
{
	T temp = arg1;
	arg1 = arg2;
	arg2 = temp;
}
```
