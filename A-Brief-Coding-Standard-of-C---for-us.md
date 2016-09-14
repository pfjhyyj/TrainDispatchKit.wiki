# A Brief Coding Standard for C++

This is a brief C++ coding standard based on [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html) including

- naming standard for data, functions and files
- coding standard for safety, clarity of code
- usage of new features of C++11

## Naming Standard

### General Rule

> Names should be descriptive; avoid abbreviation.

Good:
```c++
int price_count_reader;    // No abbreviation.
int num_errors;            // "num" is a widespread convention.
int num_dns_connections;   // Most people know what "DNS" stands for.
```

Bad:
```c++
int n;                     // Meaningless.
int nerr;                  // Ambiguous abbreviation.
int n_comp_conns;          // Ambiguous abbreviation.
int wgc_connections;       // Only your group knows what this stands for.
int pc_reader;             // Lots of things can be abbreviated "pc".
int cstmr_id;              // Deletes internal letters.
```

### Type Name

> Type names start with a capital letter and have a capital letter for each new word, with no underscores: MyExcitingClass, MyExcitingEnum.

Examples:
```c++
// classes and structs
class UrlTable { ...
class UrlTableTester { ...
struct UrlTableProperties { ...

// typedefs
typedef hash_map<UrlTableProperties *, string> PropertiesMap;

// using aliases
using PropertiesMap = hash_map<UrlTableProperties *, string>;

// enums
enum UrlTableErrors { ...
```

### File Name

> Filenames should be all lowercase and can include underscores (_)

Like: my_useful_class.cpp and my_useful_class.h, which define a class named MyUsefulClass

### Variable Name

> The names of variables and data members are all lowercase, with underscores between words. Data members of classes (but not structs) additionally have trailing underscores. For instance: a_local_variable, a_struct_data_member, a_class_data_member_.

#### Common Variable Name

For Example:
```c++
string table_name;  // OK - uses underscore.
string tableName;   // Bad - mixed case.
```

#### Class Data Member

> Data members of classes, both static and non-static, are named like ordinary nonmember variables, but with a trailing underscore.

For Example:
```c++
class TableInfo {
  //...
 private:
  string table_name_;  // OK - underscore at end.
  static Pool<TableInfo>* pool_;  // OK.
};
```

#### Struct Data Member

> Data members of structs, both static and non-static, are named like ordinary nonmember variables. They do not have the trailing underscores that data members in classes have.

For Example:
```c++
struct UrlTableProperties {
  string name;
  int num_entries;
  static Pool<UrlTableProperties>* pool;
};
```

#### Constant Variable

> Variables declared constexpr or const, and whose value is fixed for the duration of the program, are named with a leading "k" followed by mixed case. All such variables with static storage duration (i.e. statics and globals) should be named this way.

For Example:
```c++
const int kDaysInAWeek = 7;
```

#### Function Names

> Regular functions have mixed case; "cheap" functions may use lower case with underscores.

> Ordinarily, functions should start with a capital letter and have a capital letter for each new word (a.k.a. "upper camel case" or "Pascal case"). Such names should not have underscores. Prefer to capitalize acronyms as single words (i.e. StartRpc(), not StartRPC()).

For Example:
```c++
// regular functions
AddTableEntry()
DeleteUrl()
OpenFileOrDie()

// a cheap function for a class
class MyClass {
 public:
  ...
  bool is_empty() const { return num_entries_ == 0; }

 private:
  int num_entries_;
};
```

#### Namespace Name

> Namespace names are all lower-case. Top-level namespace names are based on the project name. Avoid collisions between nested namespaces and well-known top-level namespaces.(like std or boost or something)

I'll comeback to this later

#### Enum Name

> Enumerators (for both scoped and unscoped enums) should be named either like constants or like macros: either kEnumName or ENUM_NAME.

We use ENUM_NAME for consistency, for example:
```c++
enum AlternateUrlTableErrors {
  OK = 0,
  OUT_OF_MEMORY = 1,
  MALFORMED_INPUT = 2,
};
```

#### Macro Name

Any Macro is not allowed, use `constexpr` for variable and `inline` for function instead of any macro

---

## Miscellaneous Standards

### Comments

Do necessary comments for clarity of code

> In your implementation you should have comments in **tricky**, **non-obvious**, **interesting**, or **important** parts of your code. 

> **Do not** state the **obvious**. In particular, don't literally describe what code does, unless the behavior is nonobvious to a reader who understands C++ well. Instead, provide higher level comments that describe why the code does what it does, or make the code self describing.



### Namespaces

Contain all class and functions(except for `main`) in the team namespace(XXYY)

For Example

```c++
// some_class.h
namespace XXYY {

class SomeClass {
    // ...
}

} // namespace XXYY
```

> You may not use a using-directive to make all names from a namespace available.

```c++
// never use...
using namespace std;
// or
using namespace XXYY;

// use...
using std::vector;
using XXLL::SomeClass;
```

### Header Files

#### self-contained headers

> Header files should be self-contained (compile on their own) and end in .h. Non-header files that are meant for inclusion should end in .inc.

#### the `#define` guard

> All header files should have #define guards to prevent multiple inclusion.
The format of the symbol name can be `XXYY_<PATH_NAME>_<FILE_NAME>_H_`

for example, some_class.h is in path/to/project/include/class/, then the #define guard should be

```c++
#ifndef XXYY_CLASS_SOME_CLASS_H_
#define XXYY_CLASS_SOME_CLASS_H_

// ...

#endif // XXYY_CLASS_SOME_CLASS_H_
```

### Local Variables

> Place a function's variables in the narrowest scope possible, and initialize variables in the declaration.

For Example:
```c++
int i;
// do something
i = f();      // Bad -- initialization separate from declaration.

int j = g();  // Good -- declaration has initialization.
```

### Explicit Conversion

use `static_cast<Type>(object)` instead of c-style cast `(type)object`

### Class Access Control

> Make data members private, unless they are static const

#### Declaration Order



> Use the specified order of declarations within a class: public: before private:, methods before data members (variables), etc.

> Your class definition should start with its public: section, followed by its protected: section and then its private: section. If any of these sections are empty, omit them.

> Within each section, the declarations generally should be in the following order:
  -  Using-declarations, Typedefs and Enums
  -  Constants (static const data members)
  -  Constructors and assignment operators
  -  Destructor
  -  Methods, including static methods
  -  Data Members (except static const data members)

### Functions

#### Write Short Functions

> Prefer small and focused functions.

#### Reference Arguments

> All parameters passed by reference must be labeled const.

if you insist to modify some value in a function, use pointers, for example:
```c++
void Foo(const string &input, string *output);
```

### Preincrement and Predecrement

**only** use post-increment operator **when necessary**

> Use prefix form (++i) of the increment and decrement operators with iterators and other template objects.

### Use of `const`

> const variables, data members, methods and arguments add a level of compile-time type checking; it is better to detect errors as soon as possible. Therefore we strongly recommend that you use const whenever it makes sense to do so:
- If a function guarantees that it will not modify an argument passed by reference or by pointer, the corresponding function parameter should be a reference-to-const (const T&) or pointer-to-const (const T*), respectively.
- Declare methods to be const whenever possible. Accessors should almost always be const. Other methods should be const if they do not modify any data members, do not call any non-const methods, and do not return a non-const pointer or non-const reference to a data member.
- Consider making data members const whenever they do not need to be modified after construction.

In short, use `const` whenever we can

---

## About C++11

### `auto`

> Use auto to avoid type names that are **noisy**, **obvious**, or **unimportant** - cases where the type doesn't aid in clarity for the reader. Continue to use manifest type declarations when it helps readability, and **never** use auto for **anything but local variables**.

### Braced Initializer List

For example:
```c++
vector<int> v;
v.push_back(1);  // Prefer initializing using brace initialization.
v.push_back(2);

vector<int> v2 = {1, 2};  // Good -- v starts initialized.

AcceptPair(std::make_pair(1, 2));
AcceptPair({1, 2}); // using braced initializer list
```

### Range For

use range based `for` when possible, for example:
```c++
std::vector<int> v{/* data */};

// use...
for (auto element : v) {
    // do something with element
}

// instead of...
for (auto iter = begin(v); iter != end(v); ++iter) {
    // do something with *iter
}
```

### Lambda expressions

> Use lambda expressions where appropriate. Prefer explicit captures when the lambda will escape the current scope.

### Type Aliases

We use `using` syntax for type alias for consistency, for example:
```c++
// use...
using IntVector = std::vector<int>;
// instead of...
typedef std::vector<int> IntVector;

using VoidFunction = void(*)();
// instead of...
typedef void (*VoidFunction)();
```

### 0 and nullptr/NULL

Always use `nullptr` for pointer that point to nothing, instead of `NULL` or `0`

### Integer Types

> <cstdint> defines types like int16_t, uint32_t, int64_t, etc. You should always use those in preference to short, unsigned long long and the like, when you need a guarantee on the size of an integer. Of the C integer types, only int should be used. When appropriate, you are welcome to use standard types like size_t and ptrdiff_t.

In short, use `int32_t` or `int64_t` when you want to use `int`, `uint32_t` or `uint64_t` or `size_t` when you want to use `unsigned`

### Smart Pointers

Always use std::shared_ptr<T> or std::unique_ptr<T> instead of T*

---