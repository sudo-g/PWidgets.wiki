# Function
The FSM utility is a simple, lightweight and thread-safe implementation of a UML state machine. This component is portable and can be used on any Java application.

**N.B.** From here on, "FSM" and "state machine" are used interchangably.

# Completion Status
Component is considered fully functional and fit to be used in other Phantom components. Components has passed unit testing on the following features:
+ Binding transition to a state to an event.
    + Exception thrown if transition state listens to a different event space.
    + Exception thrown if event is not a member of the event space this state listens to.
+ Performance of state actions.
+ Event signalling.
+ Nesting features.
    + Adding internal states.
        + Exception thrown when number of internal states exceeds user defined size.
        + Exception thrown if internal state listens to same event space as parent.
    + Inheritance of parent state transitions.
    + Recursively resetting internal states when parent state undergoes transtion.

Thread safety was given attention in development but not fully tested.

# Proposed Features
+ Builder class to streamline creation of FSMs, this gives a cleaner inteface for embedding internal FSMs inside another state.
+ Builder class that can create FSMs using <a href="http://www.w3.org/TR/scxml/">SCXML</a>.

# Class Files
+ <a href="https://github.com/sudo-g/PWidgets/blob/master/src/com/tronacademy/phantom/fsm/FsmState.java">`com.tronacademy.phantom.fsm.FsmState`</a>
+ <a href="https://github.com/sudo-g/PWidgets/blob/master/src/com/tronacademy/phantom/fsm/FsmEvent.java">`com.tronacademy.phantom.fsm.FsmEvent`</a>
+ <a href="https://github.com/sudo-g/PWidgets/blob/master/src/com/tronacademy/phantom/fsm/EventSpace.java">`com.tronacademy.phantom.fsm.EventSpace`</a>

# Usage Notes
## Implementation Mechanics
The `FsmState` class performs the roles of both a state and a state machine host. Because a state can act as a host, an entire state machine can be embedded inside a state, this is what gives its nesting capability. Extend `FsmState` to create a state with custom actions. An FSM is created by instantiating a singleton host state and placing all the useful states inside it. `FsmEvent` objects is used to signal events to a state.

State/event tables are used to evaluate transtion. This gives a complexity of *O(1)* with one level. If FSMs are nested, complexity becomes *O(n)* where *n* is the average number of levels. 

FSMs do not self run, `<host state>.performAction()` must be called repeatedly from the hosting thread. One state machine should only have one hosting thread. Event signalling can be asynchronous. `<host state>.signalEvent()` can be called from multiple threads. In the scope of the state machine's hosting thread, the FSM appears to only have one state, this allows the return value of `<host state>.signalEvent()` to be ignored as there is no state for the hosting state to transition to. All useful state transitions are performed by internal states.

The entry point to a state machine is the state that becomes active upon starting a state machine (occurs mostly with internal FSMs). Every state machine has an entry point, this information is held by the state hosting the state machine (the host state is automatically an entry point). Upon transitioning to another state, the currently active states of all state machines inside the current state are reset to the entry point. Internal states are inserted into a state's internal FSM via the method `addStateToInternalFsm()`. **The first state to get inserted becomes the entry point of that FSM** (the order of the remaining insertions do not matter).

For the nested FSM, ensure *all* states associated are added using `addStateToInternalFsm()`. Resetting internal state may not work properly if this is not done.

## Event Space
An event space is the set of all the possible events that can be signalled to a particular state machine instance. It is recommended to have the event space as small as possible to accommodate all events that can occur in that FSM. Hosting states should listen to an event space of size 0.

All states pertaining to the same FSM instance must operate on the same event space. The states of different FSM should listen to a different event space. Likewise internal states must never be assigned to listen to the same event space as its parent as (internal FSMs are considered a different from its parent). This is because internal states inherit the state transitions of its parent state, this makes a internal listening to the same events somewhat non-sensical.

Events should be created by using the `newEvent()` method of an `EventSpace` instance. `FsmEvent` instances created directly using their constructor are orphan events and do not belong in an event space and thus are not useful. `EventSpace` is meant to be used as declarative as possible, hence the lack of method to remove events because because it is not designed to be changed once state machine is running.

## Usage Example
The <a href="https://github.com/sudo-g/PWidgets/blob/master/src/com/tronacademy/phantom/controls/Joystick.java">`Joystick`</a> control input uses this component. See the "FSM declarations" section.

## Notes for Extension
The `FsmState` class was designed to be extended by the user to create states for their state machine. 
+ User should override the `performAction()` method to implement custom state actions.
    + However, always call `super.performAction()` inside the overriden method to maintain nesting capability.
+ Overriding `signalEvent()` allows the user to implement event and transition hooks, 
    + Event hook: Callback executed upon signalling of a particular event at a particular state.
    + Transition hook: A subset of event hooks, callback executed upon a transition of a particular state permutation.
    + Always return the result from `super.signalEvent()` to maintain state transition capability.

Internal classes are should be declared inside the class of its parent state to encapsulate internal states as much as possible.
