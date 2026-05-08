 /How do the four pillars of **OOP—Inheritance, Polymorphism, Abstraction, and Encapsulation**—help manage logic and reduce complexity in large-scale TypeScript projects?

#How OOP Pillars Help Manage Complexity in TypeScript Projects

##Introduction
In large-scale TypeScript applications, managing complex logic can become difficult. Object-Oriented Programming (OOP) provides four key principles—Inheritance, Polymorphism, Abstraction, and Encapsulation—that help organize code, reduce duplication, and improve maintainability.

##Inheritance
Inheritance allows one class to reuse properties and methods of another class. This reduces code duplication and makes it easier to extend functionality.

class Person {
  name: string;
  constructor(name: string) {
    this.name = name;
  }
}

class Student extends Person {
  grade: string;
  constructor(name: string, grade: string) {
    super(name);
    this.grade = grade;
  }
}

//Polymorphism

Polymorphism allows the same method to behave differently based on the object. This improves flexibility and scalability.

class Animal {
  speak() {
    return "Sound";
  }
}

class Dog extends Animal {
  speak() {
    return "Bark";
  }
}

//Abstraction

Abstraction hides complex implementation details and exposes only necessary functionality, making code easier to understand.

abstract class Shape {
  abstract area(): number;
}

//Encapsulation

Encapsulation protects data by restricting direct access and controlling it through methods.

class Bank {
  private balance = 0;

  deposit(amount: number) {
    this.balance += amount;
  }

  getBalance() {
    return this.balance;
  }
}
//Conclusion
The four pillars of OOP help structure code in a way that reduces complexity and improves maintainability. Inheritance promotes reuse, polymorphism adds flexibility, abstraction simplifies logic, and encapsulation protects data. Together, they make large TypeScript projects easier to manage, scale, and understand.