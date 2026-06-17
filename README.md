# Object-Oriented Programming

## Table of Contents

1. [What is Object-Oriented Programming?](#what-is-object-oriented-programming)

   1. [Clean Code](#clean-code)
2. [Classes](#classes)

   1. [What are Classes and Objects?](#what-are-classes-and-objects)
   2. [How to Create a Class](#how-to-create-a-class)
3. [Methods](#methods)

   1. [The Special `self` Value](#the-special-self-value)
   2. [Methods Can Return Values](#methods-can-return-values)
   3. [Method vs Function](#method-vs-function)
4. [Constructors or Initializers](#constructors-or-initializers)
5. [Multiple Objects](#multiple-objects)
6. [Class Variables vs Instance Variables](#class-variables-vs-instance-variables)

   1. [Instance Variables](#instance-variables)
   2. [Class Variables](#class-variables)
   3. [Which Should I Use?](#which-should-i-use)
7. [Things to Remember](#things-to-remember)

---

## Resource

📖 [**Object Oriented Programming in Python – Full Crash Course**](https://www.freecodecamp.org/news/crash-course-object-oriented-programming-in-python/#classes-allow-for-even-more-reusability)

---

## Basic Idea

**Data** = attributes/properties

**Behaviors** = methods

**4 Pillars of OOP**

---

# What is Object-Oriented Programming?

> A method of **structuring a program** by **bundling related properties and behaviors** into **individual object**.

> 💡 **Example of car:**
>
> **OOP works** by **bundling properties** like wheel, seat, window, and **methods/behaviors** like moving and stopping into **an individual object: a car.**

> 🔑 The main benefit is to structure your program into simple, reusable pieces of code, also known as **clean code**.

---

## Clean Code

> OOP and other paradigms are all about making code easier to work with and understand.

> 💡 Clean code by writing DRY code is:
>
> * Designed to make code easier to work with in many situations
> * Something that helps humans model the real world
> * A way to make finding and fixing bugs easier

---

# Classes

## What are Classes and Objects?

> A class is a special type of value just like a string, integer, or float.

> Class is the blueprint of objects.

> 🔑 “Object is an instance of a class” means it is a specific copy of a class with its own data and behavior (**contoh dari class**).

### Example

Suppose we have the `Car` class:

```python
class Car:
    def __init__(self, name, color):
        self.name = name
        self.color = color
```

Then we have some instances of the class (**contoh dari class**):

```python
car_1 = Car("polo", "green")
car_2 = Car("mini", "blue")
car_3 = Car("beetle", "red")
```

![Untitled](./Untitled.png)

More: [Multiple Objects](#multiple-objects)

---

## How to Create a Class

```python
class Soldier:
    health = 5
```

Then to create **an instance** of a `Soldier`, we simply call the class.

```python
first_soldier = Soldier()
print(first_soldier.health)
# prints "5"
```

---

# Methods

> Function associating with a class.

* Method has access to all the properties of the object.

```python
class Soldier:
    health = 5

    def take_damage(self, damage):
        self.health -= damage

soldier_one = Soldier()
soldier_one.take_damage(2)
print(soldier_one.health)
# prints "3"
```

> 🔑 Methods always take a special parameter as their first argument called `self`.

---

## The Special `self` Value

> `self` variable is a reference to the **object itself**, so by using it you can *read and update the properties of the object.*

Notice that methods are called directly on an object using the dot operator.

```python
object.method()
```

> 🔑 For example:
>
> ```python
> self.armor = 2
> ```
>
> is the same as:
>
> ```python
> object = Wall() # instance of wall
> object.armor = 2
> ```

---

## Methods Can Return Values

> Methods often don't return anything explicitly because they often *mutate the properties of the object instead.*

> However, they *can* return values as well!

```python
class Soldier:
    armor = 2
    num_weapons = 2

    def get_speed(self):
        speed = 10
        speed -= self.armor
        speed -= self.num_weapons
        return speed

soldier_one = Soldier()
print(soldier_one.get_speed())
# prints "6"
```

---

## Method vs Function

> Method within the *scope of a class* whereas function within the *global scope.*

> 🔑 Two key differences:
>
> 1. We need to pass *the data explicitly to the function* through the parameters, whereas a method does not.
> 2. A method can operate on data that is contained within the class.
>
> In other words, you won't see all the outputs in the `return` statement.

---

# Constructors or Initializers

> The constructor is the `__init__()` **method** and it is called when a new object is created.

> 💡 It is practical to *define properties* by using a constructor.

Instead of this:

```python
class Soldier:
    armor = 2
    num_weapons = 2
```

We use a constructor:

```python
class Soldier:
    def __init__(self):
        self.armor = 2
        self.num_weapons = 2
```

Since it is *a method*, we can make the starting properties configurable with some parameters.

```python
class Soldier:
    def __init__(self, armor, num_weapons):
        self.armor = armor
        self.num_weapons = num_weapons

soldier = Soldier(5, 10)
print(soldier.armor)
# prints "5"
print(soldier.num_weapons)
# prints "10"
```

---

# Multiple Objects

> “An object is an instance of a class” means it is a specific copy of a class with its own data and behavior (**contoh dari class**).

> 🔑 So for our `Wall` class, I create *three different instances of the class*, or in other words, I create *three separate objects.*

```python
south_wall = Wall(1, 2, 3)
north_wall = Wall(4, 5, 6)
east_wall = Wall(9, 8, 7)
```

> Class is just a type and object is just a value.

So `Wall` is type and **each variable** is an **instance of the type/object**.

---

# Class Variables vs Instance Variables

## Instance Variables

> Instance variables are specific to each object.

* Declared inside the constructor.

```python
class Wall:
    def __init__(self):
        self.height = 10

south_wall = Wall()
south_wall.height = 20 # only updates this instance of a wall
print(south_wall.height)
# prints "20"

north_wall = Wall()
print(north_wall.height)
# prints "10"
```

---

## Class Variables

> Class variables are the same for all object.

* Declared at the top level of a class definition.

```python
class Wall:
    material = "wood"

south_wall = Wall()
print(south_wall.material)
# prints "wood"

Wall.material = "iron" # updates all instances of a Wall

print(south_wall.material)
# prints "iron"
```

> It makes sense because the `material` is usually *standard*, but the `height` is *specific* to each wall.

---

## Which Should I Use?

> Generally speaking, *stay away from class variables*. Just like global variables, class variables are usually a bad idea.

* They make it hard to keep track of which parts of your program are making data updates.

> 🔑 However, in class variables, one assignment will **do the job for every instance**, instead of changing it in each instance.

---

# Things to Remember

![class](./class.png)

> Class is the blueprint of objects.

> “Object is an instance of a class” means it is a specific copy of a class with its own data and behavior (**contoh dari class**).

> A method is a function associating with a class.

> It is practical to *define properties* by using a constructor `__init__()` method.

> Instance variables are *specific to each object* and class variables are *the same for all object*.

> In class variables, one assignment will **do the job for every instance**, instead of changing it in each instance.
