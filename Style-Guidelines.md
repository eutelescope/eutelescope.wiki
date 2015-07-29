We strongly encourage you to stick to the K&R style, in particular the 1TBS:

```C++
//...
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
Notice that the access modifiers (_public, private, protected_) are not intended.

(Some of those examples were kindly taken from [Wikipedia](https://en.wikipedia.org/wiki/Indent_style).)

Use spaces after commas and semicolons, i.e.:
`for(size_t i=0; i < 100; i++)` or `myFunction(var1, var2)`, but not in front of them.