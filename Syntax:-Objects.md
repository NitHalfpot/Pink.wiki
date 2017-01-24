# Creating objects
To create an object, call the name of the object like a function.
```
let version = integer(5)
```

Depending on the object, you may need to pass more or less parameters than just one.


# Accessing an object
Objects' members can be accessed with `.`.
```
let version = integer(5)
let printableVersion = version.toString()
terminal.writeLine(printableVersion.length)
```