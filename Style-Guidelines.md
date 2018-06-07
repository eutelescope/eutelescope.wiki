# About this guide

This is an attempt to write a guide which should help you develop good quality code. Instead of only telling you what _not_ to do, I will try to give you a collection of simple rules which you should try to stick to to improve your code. However, having some standardisation across our codebase is a necessity, so there will be some _old-school_ guidelines as well.

# What you should do

The next few items should give you easy to remember, simple patterns which you should make your default.

## Use owning smart pointers, use non-owning raw pointers and references
### Use owning smart pointers 
Whenever you create an object and want to manage ownership, use a smart pointer. By default this should be `unique_ptr`. If it's obvious that ownership will be shared use `shared_ptr`, when in doubt use `unique_ptr` and move it via `move()` to a `shared_ptr` when needed. The reason for this is that the reference count overhead is not present in `unique_ptr` and moving it to a `shared_ptr` when needed is typically much more efficient.

Thus, a factory should always return a `unique_ptr` (or `smart_ptr` when needed). Make use of `make_unique` (or `make_shared`), this means if you type `new` (and also `delete`) somewhere, you're probably doing it wrong.

### Passing Smart Pointers
Passing a smart pointer means you're participating in its ownership - this is the only case when you want to do this. An example is the factory which should return a `unique_ptr` (`smart_ptr` when needed):

```C++
unique_ptr<widget> factory();  //produce widget
void sink(unique_ptr<widget>);  //consumes widget
void reseat(unique_ptr<widget>&); //will or might reseat ptr
void dont(const unique_ptr<widget>&); //why would you want this?
```

Pass a `unique_ptr` by value if want to transfer ownership to the called function, this is a so-called sink. If a function will or might change to where a `unique_ptr` points to, pass it by reference. You will never want to pass a const reference of a `unique_ptr`. If you pass a const reference you will not participate in the ownership, therefore use raw pointers or references. (For  `shared_ptr` this is slightly different, check Herb Sutter's talk [LINK])

### Use non owning raw pointers and references

Here you can stick to what you've been doing all the time already:

```C++
void f(widget& w){  //if required
  use(w);
}

void f(widget* w){  //if optional
  if(w) use(w);
}

```
To pass a smart pointer to such a function, you simply call get() on it (or dereference it):
```C++
auto u = make_unique<widget>();
f(u.get()); //or f(*u);
```
## Use auto
`auto` can do two things: it can track a type and it can stick to a type. There are several reasons to use `auto`: it will always use the correct type. Remember the times you got a compilation error because you used an `iterator` instead of a `const_iterator`? Good news - those times are over. Tracking a type will also ensure correctness when maintaining code. Think of a case where you change `int i = anotherInt*42` to `int i = anotherInt*42.0`. The updated code will still compile, but you probably didn't want the silent narrowing. The same goes with silent conversions. Or think of the case where you change a `map` to an `unordered_map`, you can call (e.g.) begin() on both of them, but the return type is different. Last and also least, auto usually is less typing (think of all your fancy templated class iterators). 

Using auto doesn't change how C++ is typed - it still is a statically typed language. At compile-time all the types are known. Simply put, your compiler is smart enough to deduce the type.

### Left-to-right auto style

Below is a table on how to use auto, you'll see the similarity at first glance:
```C++
//deduce type
auto s = "Hello";
auto w = get_widget();
//commit to stick
auto e = employee{empid};
auto w = widget{12,34};
//heap allocation
auto w = make_unique<widget>();
```
If you stick to this, there is no chance of uninitialised variables - how could the compiler deduce a type of an uninitialised variable?
A special case is `base* bp = new derived();` there are several ways to solve this, how about:
```C++
auto bp = unique_ptr<base>{ make_unique<derived>() };
```
See the similarity? Smart, huh? 

## Use the `nullptr` keyword
There is a pointer literal for a null-pointer. Use it. Don't use the value `0` or the `NULL` macro. The reasons might not be so obvious, maybe the following lines clarify why `nullptr` is better:

```C++
void f(char const *ptr); //#1
void f(int v); //#2

f(0); //will call #2
f(NULL); //will call #2
f(nullptr); //will call #1
```
## const-correctness: make use of the `const` keyword
Const-correctness is a concept which is usually confusing at first. It's basically there to save yourself from your own stupidity as well as that of you co-developers or library users. Very simply put, if you'd remove all the `const` from your code, it would still work and do the same (to be fair, you need the change your `const_iterators` and stuff like that - remember `auto` :smile:).

Using `const` is like stating your intentions to the compiler as well as to other developers. If you pass something via a const reference, you say "I want you to use this object, but you may not change it!". Very simply put, you should opt for as much `const` as possible, unless you want to change the (state of an) object.

A function which takes a non-const reference has the intention of modifying the referenced variable. If the function doesn't want to do this, this is a design flaw. Introduce const-correctness as early as possible. See [IsoCPP](https://isocpp.org/wiki/faq/const-correctness) for more info.

## Use range-based loops

Range-based loops are awesome. Use them. 

```C++
auto myList = get_list();
for(auto item: myList) {
   use(item);
}
```
Keep in mind that the above example well create a copy of the objects in your vector. If you don't want or need this use a reference instead: `auto&`. If the object is not modified, don't forget the `const`:
* `auto x` for copies
* `auto& x` for original items with modification
* `auto const & x` original items w/o modification

## User STL containers
Make use of the standard template library (STL), in particular of the container classes. Your default container should be the `vector<T>` and never use C-style arrays. If you stick to this, you're probably doing it right! Below are some tricks which you might not know yet:

### `vector<T>`
You can call `reserve()` to allocate memory for your vector. If you either know or have a rough estimate of your vector's required capacity this might be a good idea. However, don't overthink this - typically the performance boost is not noticeable.
You can access elements in a vector with either the `operator[]` or `at()`. The difference is the bound checking, i.e. since a vector knowns about its size it can check if you want to access an out of bounds element. `at()` does this bound check and will throw an exception if such happens, while `operator[]` will not do this and result in undefined behaviour. Therefore, if an out of bounds access might happen use `at()` while if performance really matters go for `operator[]`. Code which runs only once (e.g. during some initialisation or set-up), always use `at()` - in those cases the performance argument never holds true.


# Syntax Guidelines
## Indentation, Brackets, Spaces and Newlines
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

## Namespaces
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
## File extensions
C++ files should end with **.cxx** and headers with **.h**

## Comments
Note that you should _never_ describe the code itself. Assume that the person reading the code knows C++ better than you do, even though he or she does not know what you are trying to do:
```C++
// Now go through the b array and make sure that if i occurs, 
// the next element is i+1. 
... // Geez. What a useless comment.
```
Consider following example:
```C++
//Check if the account is eligible for bonus program
if(userAccount.previousPurchaseCount >= 3 && (userAccount.flags & BONUS_PROGRAM_FLAG)){ //do something
```
While the comment definitely is usefull (it doesn't explain what the code does, but why it does it) there are better ways to express yourself:
```C++
if(userAccount.isEligibleForBonusProgram()){ //do something
```
Writing good code is a lot about learning to express your intentions in the programming language. Try to minimise your comments in implementation code and comment a lot at library header, i.e. for the header where the class and the `isEligibleForBonusProgram()` method is declared, you should have something like:
```C++
class account{
...
\*!Returns true if the user account is eligible for the bonus program.
 * This is the case if they choose to sign up for the bonus program, 
 * indicated by the BONUS_PROGRAM_FLAG and have made at least 3 purchases*\
bool isEligibleForBonusProgram();
...
}

```
As a simple rule of thumb: whenever you write a comment, think about if the comment describes what the code does or why the code does something. The latter case is fine, while in the initial case the comment is probably unnecessary.

## Casts
Do not use C-style casts, use C++ ones
```C++
// Don't
float f = (float) mInt;
// Do 
float f = static_cast<float>(mInt);
```
C++ style casts have several benefits: they are checked at compile time and more clearly show the intent of the programmer. It is also easier to search for them.

## Arrays
Don't use raw C style arrays. You probably want to go with a STL container, in most cases `std::vector<T>`. If you're interfacing old libraries (e.g. ROOT) and need to use arrays, use `std::array<T,size>`, `std::array<...>::data()` allows to expose the underlying array.

# Framework Specific Guidelines

## Preprocessor `if` Statements

Many old parts of the code have parts like:

```
#if defined(USE_ROOT) || defined(MARLIN_USE_ROOT)
#include "TMatrixD.h"
#else
#error *** You need ROOT to compile this code.  ***
#endif
```

Nowadays we only build with `ROOT` and `AIDA` - these checks are not required and only obscure code. Remove them if you stumble over them and don't include new ones. The only `#define` checks and statements should be for header guards!

# Sources
Many of those examples were kindly taken from [Wikipedia](https://en.wikipedia.org/wiki/Indent_style), others from the [Google C++ Style Guide](https://google-styleguide.googlecode.com/svn/trunk/cppguide.html).