# Gumball Machine - State Pattern Demo

This project implements the State Design Pattern through a simulation of a Gumball Machine. It demonstrates how an object can change its behavior when its internal state changes, promoting clean separation of concerns and easier maintenance.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Compile](#compile)
  - [Run](#run)
  - [Test](#test)
- [How It Works](#how-it-works)
- [Class Diagram](#class-diagram)
- [License](#license)

## Prerequisites

- Java JDK 8 or higher
- A command-line shell (e.g., cmd.exe on Windows)

## Project Structure

```
StatePattern/
├── src/                      # Java source files
│   ├── State.java
│   ├── NoQuarterState.java
│   ├── HasQuarterState.java
│   ├── SoldState.java
│   ├── SoldOutState.java
│   ├── GumballMachine.java
│   └── GumballMachineTest.java
├── bin/                      # Compiled .class files
├── class.md                  # Mermaid class diagram
├── gemini.md                 # English project summary
├── gemini-th.md              # Thai project summary
└── readme.md                 # This README file
```

## Getting Started

### Compile

```cmd
javac -d bin src\*.java
```

### Run

```cmd
java -cp bin GumballMachineTest
```

### Test

The `GumballMachineTest` class serves as a simple test harness that simulates user actions (insert quarter, turn crank, eject quarter) and prints the machine’s state and gumball count after each action.

## How It Works

1. **State Interface**: Defines common actions for all states: `insertQuarter()`, `ejectQuarter()`, `turnCrank()`, `dispense()`.
2. **Concrete States**:
   - `NoQuarterState`: Awaiting quarter.
   - `HasQuarterState`: Quarter inserted.
   - `SoldState`: Dispensing a gumball.
   - `SoldOutState`: Gumballs sold out.
3. **GumballMachine Context**: Maintains references to each state object and the current count of gumballs. Delegates incoming requests to the current state instance, which handles the request and may trigger a state transition.

## Class Diagram

```mermaid
classDiagram
    class GumballMachine {
        -State noQuarterState
        -State hasQuarterState
        -State soldState
        -State soldOutState
        -State state
        -int count
        +insertQuarter()
        +ejectQuarter()
        +turnCrank()
        +releaseBall()
        +setState(State state)
        +getCount()
    }

    class State {
        <<interface>>
        +insertQuarter()
        +ejectQuarter()
        +turnCrank()
        +dispense()
    }

    class NoQuarterState {
        -GumballMachine gumballMachine
        +insertQuarter()
        +ejectQuarter()
        +turnCrank()
        +dispense()
    }

    class HasQuarterState {
        -GumballMachine gumballMachine
        +insertQuarter()
        +ejectQuarter()
        +turnCrank()
        +dispense()
    }

    class SoldState {
        -GumballMachine gumballMachine
        +insertQuarter()
        +ejectQuarter()
        +turnCrank()
        +dispense()
    }

    class SoldOutState {
        -GumballMachine gumballMachine
        +insertQuarter()
        +ejectQuarter()
        +turnCrank()
        +dispense()
    }

    GumballMachine o-- State : currentState
    GumballMachine --> NoQuarterState : noQuarterState
    GumballMachine --> HasQuarterState : hasQuarterState
    GumballMachine --> SoldState : soldState
    GumballMachine --> SoldOutState : soldOutState
    State <|.. NoQuarterState
    State <|.. HasQuarterState
    State <|.. SoldState
    State <|.. SoldOutState
```

## License

This project is open-source and available for any educational or demonstration purposes.
