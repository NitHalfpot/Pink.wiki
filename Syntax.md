# Comments
Comments start with a `#` followed by a space. Comments last until the end of the line. A `#` *not* followed by a space is something different.
```
# this is a comment
this is not
#neither is this
```

# Line ends
A newline is treated as an end of statement of most cases, so semicolons aren't needed. Sometimes newlines don't end the statement, but it's almost always in cases where you want the statement to continue anyway. See `Functions` below for an example.

# Names
Names (a.k.a. 'variables') follow the usual naming conventions. Start with a letter or `_` and contains letters, numbers and `_`. Use the `let` keyword to declare a name. Assign (or reassign) with the `=` operator. Names must be initialized when declared. Strings can be quoted with either `'` or `"`. Use `integer()` to make an integer.
```
let name = "Fred"
name = 'Freddy'
let age = integer(68)
let chair # error: missing assignment
```

Despite the use of `let name = value` instead of something more like `string name = value`, names are still typed. They're just inferred by the compiler instead of the programmer stating them explicitly.

```
let name = 'Fred'
name = float(1.078) # error: tried to assign a float to a string
```

If you're paranoid a type isn't what you think it is, pass it to the appropriate constructor function or use `as` (they're effectively the same). It'll either convert your value to what you want, realize it's already what you want and pretend you didn't pass it, or cause the compiler to explode violently (the latter is more likely given its current state).
```
let name = string(somethingThatShouldReturnAString())
let bankBalance = getBalance() as float
```

# Importing
Code is organized in modules. To use a module, `import()` it and assign it to a name.
```
let terminal = import(Pink.terminal)
let io = import(Pink.filesystem)
```

Importing works similarly to Python's import system. Typically, each piece (separated by dots) is a directory name, up to the last one, which is a module name inside that directory. The `Pink` root is a major exception though, coming from a magical place in compiler-land. `PinkImplementation`, `PinkExtension` and `PinkExperimental` are also magical in the same way.

> Python had a neat important system. Too bad someone stole it. -- Nit

# Functions
Functions are called in the usual way.
```
let fluffy = Cat()
let frodo = Kitten("Frodo", 2, "black tuxedo")
let receipt = buyTable(                  # example of newlines not ending statements
    "hardwood-surface-with-pine-trim",
    "black-surface-with-brown-trim",
    "power-and-usb-charging",
    "polished-chrome-supports",
    "mini-fridge",
    "antigravity-lifter",
    "chiffon-napkins",
    "fake-fur-chair-seats"
)
    
```

Functions can be made by calling `function` and assigning the result to a name. 
```
let dangerousSystemStuff = import(Pink.dangerousSystemStuff)

let entryPoint = function() {
    dangerousSystemStuff.panic("Having a functional first program is forbidden.")
}
```

Note that `entryPoint()` is a special function that is called automatically by the runtime to start your program. You don't have to have it, but the program won't compile without it, so it's highly recommended.


# If statements
`if` statements are the usual standard fare.
```
if (powderKegIsFull) {
    lightFire()
}
```

Note that the expression inside the parenthesis must be a function (see functions vs methods).

# Loops
There's only one kind of loop, but it can behave like any of the usual loops. A single boolean statement produces a while loop:
```
# while (shouldLoop)
loop (shouldLoop) {
    # do something while true
}
```

Using `in` produces a foreach loop:
```
# foreach (blade in lawn)
loop (blade in lawn) {
    # do something to each blade of grass in the lawn
}
```

Using `times` iterates a given number of times:
```
# for (int i = 0; i < n; i++)
loop (n times) {
    # do something n times
}
```

Or you can iterate over an integer (because why not?)
```
# for (int i = 0; i < n; i++)
loop (index in collection.count) {
    # do something with collection[index]
}
```

do...while loops can be constructed using `once`. `once` is always true on the first run through the loop, and false for the rest.
```
# do...while (shouldLoop)
loop (once or shouldLoop) {
    # a do...while loop
}
# equivalently
loop (shouldLoop or once) {
    # a do...while loop
}
```