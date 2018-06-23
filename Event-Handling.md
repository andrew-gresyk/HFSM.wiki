# Event handling

Even though [HFSM](..) does not rely on events for its basic operation (state transitions are requested directly), they can be used to delegate the reaction to the changes in the environment to the currently active states.

## Use cases

In the context of video games, events can be used for:

* Damage handling, eventually transitioning into 'dead' state when the damage taken exceeds 'health'.
* Reactions to physics collision
* AI reactions to the changed tactical situation

## Example code walkthrough

Source code: [basic event example](../blob/master/examples/basic_event/main.cpp)

### [Includes](Tutorial#includes), [Context](Tutorial#context) and [`M::` typedef](Tutorial#m-namespace)

```cpp
#include <hfsm/machine_single.hpp>
#include <iostream>

struct Context {};

using M = hfsm::Machine<Context>;
```

### Event declarations

An event can be any C++ type:

```cpp
struct PrimaryEvent {};
struct SecondaryEvent { int payload; };

using TransitionEvent = char;
```

`Reactive` is a top-level class, showcasing event reaction subsequently causing state transition:

```cpp
// forward declared for Reactive::transition()
struct Target;

struct Reactive
    : M::Base
{
```

`react()` method, just line `transition()` receives `Control&` parameter, that provides an API for a state to initiate a transition:

```cpp
    // handle a single event type - TransitionEvent
    void react(const TransitionEvent&, Control& control, Context&)  {
        std::cout << "  Reactive: reacting to TransitionEvent\n";

        control.changeTo<Target>();
    }

    // and ignore the other event types
    using M::Base::react;
```

Since `react()` methods (just like all other state methods) are completely optional, it's ok for the `NonHandler` state to not provide any:

```cpp
    struct NonHandler
        : M::Base
    {
        // events are totally opt-in
    };
```

`ConcreteHandler` illustrates the first option for handling events - provide one ore more `react()` methods accepting concrete event types as their first argument:

```cpp
    struct ConcreteHandler
        : M::Base
    {
        // handle two event types - PrimaryEvent
        void react(const PrimaryEvent&, Control&, Context&)  {
            std::cout << "  ConcreteHandler: reacting to PrimaryEvent\n";
        }

        // and SecondaryEvent
        void react(const SecondaryEvent&, Control&, Context&)  {
            std::cout << "  ConcreteHandler: reacting to SecondaryEvent\n";
        }
```

Whenever a state has at least one `react()` method, it **has** to cover all possible event types the entire state machine has to handle.
This can be achieved either by

* declaring empty `react()` methods for the remaining event types
* or bringing `M::Base::react()` method (which will do this for you) into the scope of the state:

```cpp
        // and ignore the other event types
        using M::Base::react;
    };
```

`TemplateHandler` illustrates the second option for handling events - provide a templated `react()` method, which will 'catch' all possible events:

```cpp
    struct TemplateHandler
        : M::Base
    {
        // handle all possible event types
        template <typename TEvent>
        void react(const TEvent&, Control&, Context&)  {
            std::cout << "  TemplateHandler: reacting to TEvent\n";
        }
    };
```

As `EnableIfHandler` does, a state can also define multiple templated `react()` methods for different groups of types using `std::enable_if<>`.
Like before, a state still has to cover all possible event types:

```cpp
    struct EnableIfHandler
        : M::Base
    {
        // use std::enable_if to build more complex conditional event handling
        template <typename TEvent>
        typename std::enable_if<std::is_class<TEvent>::value>::type
        react(const TEvent&, Control&, Context&)  {
            std::cout << "  EnableIfHandler: reacting to a <class event>\n";
        }

        // but remember to cover all the remaining cases
        template <typename TEvent>
        typename std::enable_if<!std::is_class<TEvent>::value>::type
        react(const TEvent&, Control&, Context&)  {
            std::cout << "  EnableIfHandler: reacting to a <non-class event>\n";
        }
    };
};
```

`Target` is a trivial transition destination state:

```cpp
struct Target
    : M::Base
{
    void enter(Context&) {
        std::cout << "    changed to Target\n";
    }
};

int main() {
    Context context;

    M::PeerRoot<
        M::Orthogonal<Reactive,
            Reactive::NonHandler,
            Reactive::ConcreteHandler,
            Reactive::TemplateHandler,
            Reactive::EnableIfHandler
        >,
        Target
    > machine(context);
```

Events will only be processed by the active states.

```cpp
    std::cout << "sending PrimaryEvent:\n";
    machine.react(PrimaryEvent{});
```

Output:

>```none
> sending PrimaryEvent:
>   ConcreteHandler: reacting to PrimaryEvent
>   TemplateHandler: reacting to TEvent
>   EnableIfHandler: reacting to a <class event>

```cpp
    std::cout << "\nsending SecondaryEvent:\n";
    machine.react(SecondaryEvent{});
```

Output:

>```none
> sending SecondaryEvent:
>   ConcreteHandler: reacting to SecondaryEvent
>   TemplateHandler: reacting to TEvent
>   EnableIfHandler: reacting to a &lt;class event&gt;

```cpp
    std::cout << "\nsending TransitionEvent (aka 'char'):\n";
    machine.react(TransitionEvent{});
```

Output:

>```none
> sending TransitionEvent:
>   Reactive: reacting to TransitionEvent (aka 'char')
>   TemplateHandler: reacting to TEvent
>   EnableIfHandler: reacting to a &lt;non-class event&gt;
>     changed to Target

```cpp
    std::cout<< std::endl;
    return 0;
};
```