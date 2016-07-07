The `constructor` keyword allows you to specify functions to be invoked immediately on newly allocated objects.

# Example
```
class Foo extends Object;

var array<int> Values;

constructor(int Capacity)
{
    Values.Length = Capacity;
}
```
# Usage
To allocate the `Foo` class and invoke the `(int)` constructor, use the following syntax:
```
new Foo(3)
```
#Known Limitations
* Constructors of the `super` cannot be called from child classes.

# Implementation
For the example above, when the `constructor` is encountered, it is replaced with the following two functions:
```
static function Foo Foo_ctor_int(int Capacity)
{
    local Foo A;
    A = new class'Foo';
    A._Foo_ctor_int_(capacity);
    return A;
}

private function _ctor_int_(int Capacity)
{
    Values.Length = Capacity;
}
```
Then, when a constructor allocation is encountered (eg. `new Foo(3)`), it is replaced with a call to the generated `static` `ctor` function:
```
class'Foo'.static.Foo_ctor_int(3);
```