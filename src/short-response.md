# Short Responses

For this short response assignment, aim to write a response with the following qualities (your instructor will give you feedback on these areas):
- [] Addresses all parts of the prompt
- [] Accurately uses relevant technical terminology
- [] Is free of grammar and spelling mistakes (double check with grammarly!)
- [] Uses markdown to enhance readability (preview in VS Code with Command/Control + Shift + V)
- [] Is easy to comprehend

For each prompt below, write your response in the space provided. Aim to answer each prompt in 2-5 concise sentences. Make sure to preview your markdown to check how it is rendered before submitting.

## Prompt 1

In your own words, define what **inheritance** is in object-oriented programming. Then, explain what benefits it provides to developers who use it. Consider what problem it solves — what would be harder or messier without inheritance?

## Response 1

**Inheritance** in object-orientend programming is when a **parent class**/**superclass** passes characteristics (properties or methods) down to another class, its **child class** or **subclass**. Some of the benefits of using inheritance are, reusability, organization, and code structure. When a subclass **inherits** a property or method from its superclass, it uses them as if it was their own. Meaning the amount of code you need to write and keep up is reduced. Inheritance creates a clear class **hierarchy** that reflects real-world relationships, making the code easier to understand and maintain.

## Prompt 2

Consider these classes:

```js
class Animal {
  eat() { return "eating"; }
}

class Dog extends Animal {
  bark() { return "woof"; }
}

class Puppy extends Dog {
  play() { return "playing"; }
}

const rex = new Puppy();
```

Explain what happens when `rex.eat()` is invoked. In your answer, describe the role of **inheritance** and the **prototype chain**.

## Response 2

Rex is an instance of the ``Puppy`` class which **inherits** methods like ``bark()`` from the ``Dog`` class. The dog class inherits the ``eat()`` method from the ``Animal`` class. So when ``rex.eat()`` is invoked, Javascript uses the **prototype chain** to find where the eat method is defined.

``Puppy`` --> ``Dog`` --> ``Animal``

Javascript doesn't find the eat method in the puppy class so it then searches in the dog class, when is doesn't find it in the dog class it searches in the animal class where it does find the eat method.

## Prompt 3

Look at these classes:

```js
class Employee {
  constructor(name, salary) {
    this.name = name;
    this.salary = salary;
  }
  getDetails() {
    return `${this.name} earns $${this.salary}`;
  }
}

class Manager extends Employee {
  constructor(name, salary, department) {
    super(name, salary);
    this.department = department;
  }
  getDetails() {
  return `${super.getDetails()} working in ${this.department}`;
  }
}

```

Complete the `Manager` class by filling in the `constructor` and `getDetails` methods. Explain why you need to use `super` in each method and what would happen if you didn't use it.

## Response 3

You use **super** inside a subclass to access the parent class’s constructor or methods.
In the ``Manager`` constructor, ``super(name, salary)`` must run before accessing ``this``, or JavaScript will throw a **ReferenceError** because the ``Employee`` initialization hasn’t happened.
In ``getDetails()``, calling ``super.getDetails()`` lets you reuse the getDetails method fromn the Employee class and extend from it, you’d need to re-code the enitre method otherwise.
