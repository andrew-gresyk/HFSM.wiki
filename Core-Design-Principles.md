HFSM has been designed around the following core principles:

## Practical Approach

- #### Design driven by practical problems rather than abstract theory

Any abstract theory is reductionist by nature, which is both good and bad.
A design based on such early abstraction has a high chance to suffer from the 'broken phone' effect:
Said theory might abstract away details deemed 'unimportant' in the context of the theory.

The importance of said detail in the context of the practical design might turn out to be of much higher importance, yet be left out of the software being designed due to blind conformance urge.

Examples:

- Classes might not always be the best way to represent 'events' in finite state machine. They can be implemented in a variety of ways, e.g. function calls.
- Abstract 'set of state transitions' doesn't always have to be provided explicitly. It will be provided by the user at least once implicitly in client code initiating state transitions.

- #### Not constrained by conformance to any existing models

UML StateChart has been considered early in the development, and subsequently rejected, due to not adding much value beyond  being supposedly well-understood by many programmers. The cost of that benefit was strongly offset by the severe limitations in design.

## No Artificial Limitations

- #### Transitions to any state within hierarchy

There's no substitute to programmer's knowing what they are doing.

- #### No limitations imposed on the states

On the contrary - states opt-in to respond to FSM logic, by implementing state methods.
And only those they need, but not more.

## Run-Time Performance

- #### Template metaprogramming

HFSM uses compile-time polymorphism, sacrificing compile times for run-time performance.
Originally created for videogames, known to have strong frame time and budgets.

This also opens the possibility for the compiler to inline more freely.

- #### Modern C++

HFSM leverages the power of modern C++ language constructs to minimize the overhead required to build a running state machine from the user code.

## Convenience

- #### Minimal boilerplate

There's not a lot of code not directly mapped to useful functionality (a.k.a. 'boilerplate') required to use HFSM.
Other than `M::Bare' required state base, there aren't many useless lines of code one needs to type.

- #### Type safety

State transitions are implemented as template functions taking target state type as a template argument.
This approach ensures one can't easily mis-spell the name of the state to transition into.

```cpp
struct SourceState : M::Base {
	void transition(Control& control, Context&) {
		control.changeTo<TargetState>();
	}
}
```

- #### Debug helpers

`#define HFSM_ENABLE_STRUCTURE_REPORT` causes HFSM to automatically generate a structure report for an arbitrary FSM:

![magic](https://andrew-gresyk.github.io/attachments/magic.gif)

## Productivity

All of the above results in a surprising emerging property of HFSM-driven code.
It allows you to just write your code the way you want it, gently supporting you along the way.

Try it for yourself!