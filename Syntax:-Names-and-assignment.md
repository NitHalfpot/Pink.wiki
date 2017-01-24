# Names
Names have the usual rules encountered in other C-like languages. They have to start with a letter or `_`, and they can contain letters, numbers and `_`s.

Unlike most C-like languages, names are (mostly) case insensitive, so `Cat` and `cat` refer to the same thing.

The exception to the case insensitivity rule is that if more than half the characters are capitalized, then the name must be at least 99 characters long.


# Declaring and assigning
Names are declared and assigned using `let` and `=`.
```
let name = value
```

Note that unlike some languages, you can't declare a name without assigning it. This means that `let name` all by itself is illegal.
```
let table       # syntax error: 'table' isn't assigned
readUsersMindAndDoWhatTheyWant()
```

You also can't use the desired type of the name in place of `let`, so things like `int i = 0` are illegal too. If the exact type is really important, you can pass things to the appropriate type's constructor. It'll either convert to the right type, do nothing since it's already the right type, or fail to compile.
```
let i = integer(somethingThatShouldReturnAnInteger())
```


# Reassigning
Same as everyone else.
```
let name = value        # initial assignment
name = newValue         # first reassignment
name = anotherNewValue  # second reassignment
```