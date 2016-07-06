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

```
```

# Usage
When a constructor allocation is encountered:

```
new Foo(3)
```
it is replaced with a call to the generated `static` `ctor` function.
```
class'Foo'.static.ctor_int(3);
```
For the example above, this is the 
```
class Foo extends Object;

var array<string> Values;

static function Foo ctor_int(int Capacity)
{
    local Foo A;
    A = new class'Foo';
    A._ctor_int_(capacity);
    return A;
}

private function _ctor_int_(int Capacity)
{
    Values.Length = Capacity;
}
```