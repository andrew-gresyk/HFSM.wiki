## TL;DR

Even though [HFSM](..) does not rely on events for its basic operation (state transitions are requested directly), they can be used to delegate the reaction to the changes in the environment to the currently active states.

## Example use cases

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

The requirements for an event

```cpp
struct PrimaryEvent {};
struct SecondaryEvent {};

using TransitionEvent = char;
```

```cpp
struct Target;

struct Reactive
	: M::Base
{
	// handle a single event type - TransitionEvent
	void react(const TransitionEvent&, Control& control, Context&)  {
		std::cout << "  Reactive: reacting to TransitionEvent\n";

		control.changeTo<Target>();
	}

	// and ignore the other event types
	using M::Base::react;

	struct NonHandler
		: M::Base
	{
		// events are totally opt-in
	};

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

		// and ignore the other event types
		using M::Base::react;
	};

	struct TemplateHandler
		: M::Base
	{
		// handle all possible event types
		template <typename TEvent>
		void react(const TEvent&, Control&, Context&)  {
			std::cout << "  TemplateHandler: reacting to TEvent\n";
		}
	};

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

struct Target
	: M::Base
{
	void enter(Context&) {
		std::cout << "    changed to Target\n";
	}
};

int
main() {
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

	std::cout << "sending PrimaryEvent:\n";
	machine.react(PrimaryEvent{});

	std::cout << "\nsending SecondaryEvent:\n";
	machine.react(SecondaryEvent{});

	std::cout << "\nsending TransitionEvent (aka 'char'):\n";
	machine.react(TransitionEvent{});

	std::cout<< std::endl;
	return 0;
};
```