# Calling
Calling things uses the usual syntax.
```
sayMeow()
sayHello(latinAccent, highPitchVoice, snakelikeHissing)
```


# Defining functions and methods
Functions and methods can be made by calling `function()` and `method()` respectively. The syntax for both is identical.
```
function(x, y) {
    return(x + y)
}

method(x, y) {
    saveToDisk(x + y)
}
```

Note that returning something uses the same syntax as calling a function. Functions and methods with missing or empty `return()`s are forbidden. Relevant: [What should be done about empty/missing `return()`s?](https://github.com/NitHalfpot/Pink/issues/1)

Both `function()` and `method()` return anonymous blocks of code, effectively making them lambdas. If you actually want to refer to them later, you'll need to assign the result to a name.


# Functions vs methods
Functions and methods are both blocks of code that can be called and executed multiple times. Functions can't access global state (not even for reading) or do any input or output. They also can't call methods (they can call other functions though). Methods are the opposite: They can access global state, do input and output, and call anything they want.

The restricted nature of functions makes them less powerful, but easier to reason about. Some parts of the language and a lot of the standard library also require functions specifically.


# Conditional blocks
The usual fare, using `if`:
```
if (shouldWork) {
    # make it work
}
```

Note that the conditional expression has to be something you could put in a function. In fact, if you can't rewrite the condition as a call to a single function, it's an error. In other words, conditions can't have side effects.

More complicated conditions can be formed using `and`, `or`, `not`, and parenthesis as needed for readability.
```
if ((shouldWork or executiveOverride) and not emergencyShutdown) {
    # make it work
}
```


# While loops
Use `loop` with a single boolean expression.
```
loop (shouldLoop) {
    # do something over and over until
    # shouldLoop stops being true
}
```

Note that the condition in this loop form has the same restrictions as in `if` blocks.


# Foreach loops
Use `loop` with `in`.
```
loop (cow in pasture) {
    # do something with the cow
}
```


# For loops
If you just need to do something a certain number of times, use `loop` with an integer and `times`.
```
loop (n times) {
    # this will run n times
}
```

If you actually need the number for some reason, you'll have to figure that out for yourself. See: [Equivalent to for loop](https://github.com/NitHalfpot/Pink/issues/3).


# Do...while loops
`do...while` loops can be built by using `once` in a `while` loop.
```
loop (once or shouldLoop) {
    # do something over and over until
    # shouldLoop stops being true
}
```

`once` evaluates to `true` on the first time through the loop, and false every time thereafter. This ensures the loop always runs at least the first time. It's functionally equivalent to the following:
```
let once = true
loop (once or shouldLoop) {
    once = false
    # do something over and over until
    # shouldLoop stops being true
}
```

... except that you're a lot less likely to forget the `once = false` bit.

Using `shouldLoop or once` as the condition instead also works, but it's ugly, so not recommended.

> I declare this to be a "once in a while" loop. -- Nit