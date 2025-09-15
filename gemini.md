# Project Summary: State Pattern Implementation - Gumball Machine

## Overview
This project demonstrates the State Design Pattern using a Gumball Machine simulation. The State Pattern allows an object to alter its behavior when its internal state changes, promoting loose coupling and easier state management.

## Core Concepts and Classes

- **`State` Interface**: Defines the common methods (`insertQuarter()`, `ejectQuarter()`, `turnCrank()`, `dispense()`) that each concrete state must implement.
- **Concrete State Classes**:
  - `NoQuarterState`: Machine is waiting for a coin.
  - `HasQuarterState`: Coin has been inserted; waiting for crank turn.
  - `SoldState`: Dispensing a gumball.
  - `SoldOutState`: No more gumballs available.
  - `HasQuarterState`, `NoQuarterState`, `SoldState`, `SoldOutState` manage transitions and actions specific to each state.
- **`GumballMachine` Class**: Maintains the current state and the count of gumballs. Delegates state-specific behavior to the current `State` instance and handles state transitions.

## Project Structure
```
StatePattern/
├── src/
│   ├── State.java
│   ├── NoQuarterState.java
│   ├── HasQuarterState.java
│   ├── SoldState.java
│   ├── SoldOutState.java
│   ├── GumballMachine.java
│   └── GumballMachineTest.java
└── bin/
    └── (Compiled `.class` files)
```

## Building and Running

1. **Compile**:
   ```cmd
   javac -d bin src\*.java
   ```
2. **Run**:
   ```cmd
   java -cp bin GumballMachineTest
   ```

## Testing
The `GumballMachineTest` class contains a simple test harness that simulates different user interactions (insert quarter, turn crank, eject quarter) and prints the state and gumball count after each action. Use this to verify state transitions.

## Key Takeaways
- Demonstrates how to encapsulate behavior for different states into separate classes.
- Shows how the context (`GumballMachine`) and states collaborate to change behavior at runtime.
- Provides a template for applying the State Pattern in other scenarios (e.g., media players, ATM machines).
