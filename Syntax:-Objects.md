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


# Defining an object
Object definitions are a sort of hybrid between function syntax, JavaScript's class definitions, and Python's `self` keyword.

```
let Cat = object(name, age, coloring) {
    self.name = name
    self.age = age
    self.coloring = coloring
    self.sleep = function() {
        terminal.writeLine(self.name + " is going to sleep")
    }
    self.eat = function(food) {
        terminal.writeLine(self.name + " is eating " + food)
    }
}
```

An interesting property of objects is that functions don't have to be defined internally. The above could just as easily have been the following.
```
let Cat = class(name, age, coloring) {
    self.name = name
    self.age = age
    self.coloring = coloring
    self.sleep = goToSleep
    self.eat = eatFood
}

let goToSleep = function() {
    terminal.writeLine(self.name + " is going to sleep")
}

let eatFood = function(food) {
    terminal.writeLine(self.name + " is eating " + food)
}
```

This method, though a little more verbose, is preferred since it separates the object's interface from its implementation and makes it easier to find out what it does without getting distracted by how it does it.

A sort of inheritance can also be created by "borrowing" the functions of other objects.

```
let Kitten = class(name, age, coloring) {
    self.name = name
    self.age = age
    self.coloring = coloring
    self.sleep = Cat.sleep
    self.eat = Cat.eat
}
```