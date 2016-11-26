# Code convention

## Summary
These rules exist to keep the code base manageable while still allowing coders to use C++ language features productively. This code style is strongly inspired by [Google’s C++ Style Guide](https://google.github.io/styleguide/cppguide.html).  


In addition to few exception made for this project, the most important parts will be copy in this wiki.

## Formatting
Coding style and formatting are pretty arbitrary, but a project is much easier to follow if everyone uses the same style. Individuals may not agree with every aspect of the formatting rules, and some of the rules may take some getting used to, but it is important that all project contributors follow the style rules so that they can all read and understand everyone's code easily.

#### Line Length
Each line of text in your code should be at most 80 characters long. Few exceptions may be made. 


#### Spaces vs. Tabs

Use only spaces, and indent 2 spaces at a time.

We use spaces for indentation. Do not use tabs in your code. You should set your editor to emit spaces when you hit the tab key.

#### Braces

Braces are used with `if`, `else`, `for`, `do` and `while` statements, even when the body is empty or contains only a single statement.

* No line break before the opening brace except for function declaration.
* Line break after the opening brace.
* Line break before the closing brace.
*Line break after the closing brace except for if / else or if that brace terminates a statement.

Example:
```c++
if (condition) {                
  ...  
} else if (...) { 
  ...
} else {
  ...
}

for (auto const& it : vec) {
  ...
}

while (true) {
 ...
}

void funDeclaration(int nb)
{
  ...
}

void emptyFunction(void)
{
```
}

## Classes

#### Doing Work in Constructors
Avoid virtual method calls in constructors, and avoid initialization that can fail if you can't signal an error.

#### Structs vs. Classes
Use a struct only for passive objects that carry data; everything else is a class. For consistency with STL, you can use struct instead of class for functors and traits.

#### Declaration Order
Use the specified order of declarations within a class: public: before private:, methods before data members (variables), etc.  
Your class definition should start with its public: section, followed by its protected: section and then its private: section. If any of these sections are empty, omit them.  
Within each section, the declarations generally should be in the following order:
1. Using-declarations, Typedefs and Enum.
2. Constants (static const data members)
3. Constructors
4. Destructor
5. Methods, including static methods
6. Data Members (except static const data members)

Example:

```c++
//.hpp:
class MyClass : public OtherClass
{
public:
  static const int StaticIntVariable = 0;
  static void StaticFunction(void);

public:
  MyClass(void);  
  MyClass(int var);
  ~MyClass(void);

  void SomeFunction(void);

public:
  typedef uint32_t Time;
  enum class ErrorType : int
  {
    ET_BASIC = 0,
    ET_CRITIC = 1
  };

private:
  bool someInternalFunction();

  int _someVar;
  int _someOtherVar;
};

//.cpp:
  MyClass::MyClass(void)
     : _someVar(0), someOtherVar(1)
  {
  }

  MyClass::MyClass(int var)
     : _someVar(var), _someOtherVar(1)
  {
  }

  MyClass::~MyClass(void)
  {
  }

  // ...

```
**The method declaration in .cpp file must follow the prototype order.**

## Includes

Except exceptions, the #includes must be in the .hpp of the class.

## Naming
#### File Names
Filenames should be all lowercase and use underscores (_) as delimiter.   
C++ files should end in .cpp and header files should end in .hpp. In general, make your filenames very specific. For example, use http_server_logs.h rather than logs.h. A very common case is to have a pair of files called, e.g., foo_bar.h and foo_bar.cc, defining a class called FooBar.

#### Function Names
Ordinarily, functions should start with a capital letter and have a capital letter for each new word (a.k.a. "upper camel case" or "Pascal case"). Such names should not have underscores. Prefer to capitalize acronyms as single words

#### private member attribute
All private member attribute's name must start with an underscore

#### keyword this
All object member have to be explicitly marks using `this->` keyword

## Other C++ Features
#### Casting
Do not use C-style casts. Instead, use these C++-style casts when explicit type conversion is necessary. 

* static_cast is used for cases where you basically want to reverse an implicit conversion, with a few restrictions and additions. static_cast performs no runtime checks. This should be used if you know that you refer to an object of a specific type, and thus a check would be unnecessary. 
* dynamic_cast is used for cases where you don't know what the dynamic type of the object is. You cannot use dynamic_cast if you downcast and the argument type is not polymorphic
* reinterpret_cast disregards all kind of type safety, allowing you to try to cast anything to anything else. It allows the underlying bit pattern of the source type to be reinterpreted as the destination type. This is done by casting to a reference or pointer variable then 'interpreting' the latter. reinterpret_cast can be very dangerous unless you know what you are doing

#### Preincrement and Predecrement
For simple scalar (non-object) values there is no reason to prefer one form and we allow either. For iterators and other template types, use pre-increment.

#### Integer Types
``<stdint.h>`` defines types like ``int16_t``, ``uint32_t``, ``int64_t``, etc. You should always use those in preference to short, unsigned long long and the like, when you need a guarantee on the size of an integer. Of the C integer types, only int should be used. 

#### 0 and nullptr/NULL
Use 0 for integers, NULL for pointers, and '\0' for chars.

#### Sizeof
Prefer sizeof(varname) to sizeof(type).

Use sizeof(varname) when you take the size of a particular variable. sizeof(varname) will update appropriately if someone changes the variable type either now or later.


#### Auto
Use auto to avoid type names that are just clutter. Continue to use manifest type declarations when it helps readability, and never use auto for anything but local variables.