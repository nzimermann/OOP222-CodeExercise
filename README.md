# ⚽ World Cup 2022 - OOP Exercise

A small World Cup themed Java project for practicing object-oriented programming concepts.

![UML class diagram](docs/uml.png)

## 📖 About

The project models Croatia's national team, including its players, technical staff and press officer. The `Croacia` class implements an interface shared by all teams, which provides squad data and counts how many times it is requested.

Concepts practiced:

- Interfaces and polymorphism
- Encapsulation and input validation
- Composition and collections
- Data persistence with serialization

## 🚀 Getting Started

Built with Java 11 and Maven.

```bash
git clone https://github.com/nzimermann/OOP222-CodeExercise.git
cd OOP222-CodeExercise
mvn clean package
```

## 💻 Usage

This is a library, so it has no main class. Create a `Croacia` object to query the team:

```java
import module_croacia.Croacia;

public class Main {
    public static void main(String[] args) {
        Croacia team = new Croacia();

        System.out.println(team.getPlayer(10));
        System.out.println(team.getAverageAge());
    }
}
```
