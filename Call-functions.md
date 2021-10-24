## Index

- [Retrieve a function](#retrieve-a-function)
- [Call a function](#call-a-function)

All notions introduced in this section are pretty much applicable to methods and static methods as well.  
For the example, we consider this reflected function:

```cpp
FUNCTION()
int function();
```

## Retrieve a function
You can retrieve functions from the database by name, id or predicate.

```cpp
rfk::Function const* func = rfk::getDatabase().getFileLevelFunctionByName("function");
```

Sometimes, a function or method has overloads with different types. For this specific situation, an template overload exists:

```cpp
//Get the overload of the function "function" returning an int and taking a float and int as parameters
rfk::Function const* func2 = rfk::getDatabase().getFileLevelFunctionByName<int(float, int)>("function");
```

## Call a function

```cpp
//Call function and ignore result
func->invoke();

//Get result
int result = func->invoke<int>();

//Provide parameters
int result2 = func2->invoke<int>(3.14f, 42);
```

> **WARNING**: The invoke method uses template deduction to determine the type of the passed parameters. Sometimes, the template deduction will yield a different type than expected (for example const char (&)[] instead of std::string), in which case you should explicitely specify the template type.
> ```cpp
> func2->invoke<int, float, int>(3.14f, 42);
> ```