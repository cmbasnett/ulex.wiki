Welcome to the `ulex` wiki!

`ulex` is a pre-processor for the ucc compiler packaged with Red Orchestra: Ostfront. It aims to augment UnrealScript with a variety of modern compiler features such as [generic programming](https://en.wikipedia.org/wiki/Generic_programming) and [reflection](https://en.wikipedia.org/wiki/Reflection_(computer_programming)).

# [[Keywords]]

#template
An additional `class` modifier keyword to allow compile-time generation of template classes.

For example, we could define a generic `Stack` class that would allow us to push generic.

    class Stack extends Object
        template(ItemType);

    var array<ItemType> Items;

    function ItemType Pop()
    {
        local ItemType Item;
        Item = Items[Items.Length - 1];
        Items.Length = Items.Length - 1;
        return Item;
    }

    function Push(ItemType Item)
    {
        Items[Items.Length] = Item;
    }

### Usage:

    local Stack<string> Strings;
    local Stack<int>    Integers;
    local Stack<Object> Objects;

    Strings = new class'Stack<string>';
    Strings.Push("ulex");
    Log(Strings.Pop()); # ScriptLog: ulex

    Integers= new class'Stack<int>';
    Integers.Push(42);
    Log(Integers.Pop()); # ScriptLog: 42

#typeof

#arraycopy

Copies the contents of one static array to another. Compiler will perform a check to ensure that the lengths of the arrays are the same.

# [[sizeof]]
# Ternary operators