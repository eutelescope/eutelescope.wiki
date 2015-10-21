# Indentation, Brackets, Spaces and Newlines
We strongly encourage you to stick to the K&R style, in particular the 1TBS:

```C++
//Do!
    if(x < 0) {
        puts("Negative");
        negative(x);
    } else {
        puts("Non-negative");
        nonnegative(x);
    }
```
The _cuddled else_ `} else {` also applies for **else if** and **catch**. Do not use it for subsequent conditional statements which do not belong together, i.e. **don't do**:

```C++
//Don't!
    if(x < 5) {
        std::cout << "x is small" << std::endl;
    } if(y < 5) {
        std::cout << "y is small" << std::endl;
    }
```

As for classes, we recommend following Stroustrup's advice:

```C++
    class Vector { 
    public:
        Vector(int s) :elem(new double[s]), sz(s) { }   // construct a Vector
        double& operator[](int i) { return elem[i]; }   // element access: subscripting
        int size() { return sz; } 
    private:
        double elem[lowast];    // pointer to the elements
        int sz;                 // the number of elements
    };
```
Notice that the access modifiers (_public, private, protected_) are not indented.


Use spaces after commas and semicolons, i.e.:
`for(size_t i=0; i < 100; i++)` or `myFunction(var1, var2)`, but not in front of them.

# Namespaces
Do not declare anything in namespace `std`, not even forward declarations of standard library classes.

You **should not** use a _using-directive_ to make all names from a namespace available in a .cxx file, you **must not** do it in a .h file:
```C++
// Forbidden -- This pollutes the namespace. 
using namespace foo;
```

You may use a _using-declaration_ anywhere in a .cxx file, and in functions, methods or classes in .h files.
```C++
// OK in .cc files.
// Must be in a function, method or class in .h files.
using ::foo::bar;
```
# File extensions
C++ files should end with **.cxx** and headers with **.h**

# Comments
Note that you should _never_ describe the code itself. Assume that the person reading the code knows C++ better than you do, even though he or she does not know what you are trying to do:
```C++
// Now go through the b array and make sure that if i occurs, 
// the next element is i+1. 
... // Geez. What a useless comment.
```
# Casts
Do not use C-style casts, use C++ ones
```C++
// Don't
float f = (float) mInt;
// Do 
float f = static_cast<float>(mInt);
```
C++ style casts have several benefits: they are checked at compile time and more clearly show the intent of the programmer. It is also easier to search for them.

# Arrays
Don't use raw C style arrays. You probably want to go with a STL container, in most cases `std::vector<T>`. If you're interfacing old libraries (e.g. ROOT) and need to use arrays, use `std::array<T,size>`, `std::array<...>::data()` allows to expose the underlying array.

# Sources
Many of those examples were kindly taken from [Wikipedia](https://en.wikipedia.org/wiki/Indent_style), others from the [Google C++ Style Guide](https://google-styleguide.googlecode.com/svn/trunk/cppguide.html).