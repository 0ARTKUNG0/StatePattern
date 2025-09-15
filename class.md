# Class Diagram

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
