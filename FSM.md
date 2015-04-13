# Function
The `phantom.fsm` utility is a simple, lightweight and thread-safe implementation of a UML-like state machine. `phantom.fsm` has all of the features of UML state machines but does not follow the standard exactly; differences are documented <a href="#differences">below</a>. Some terminology is borrowed from UML. 

This component is portable and can be used on any Java application.

**N.B.** From here on, "FSM" and "state machine" are used interchangably.

# Comparison to UML State Machines
## Similarities
+ Nested state machines
+ Orthogonal regions
+ State entry and exit hooks
+ Event transitions are run to completion executions

## <a name="differences">Differences</a>
+ `phantom.fsm` evaluates external transitions from the outermost hierarchy first whereas UML evaluates from the innermost.
+ In `phantom.fsm`, events are grouped by <a href="#event-space">event space</a> and states can only listen to one event space.
+ UML has guard conditions, `phantom.fsm` does not have this feature directly but can be achieved by using event signal hooks.
+ UML has local transtions, `phantom.fsm` does not have this feature directly but can be achieved by using event signal hooks.
+ `phantom.fsm` does not allow internal states to listen to the same event space as its immediate parent, UML has no such restriction.

# Completion Status
Component is considered fully functional and fit to be used in other Phantom components. 

# Proposed Features
+ Builder class to streamline creation of FSMs, this gives a cleaner inteface for embedding internal FSMs inside another state.
+ Builder class that can create FSMs using <a href="http://www.w3.org/TR/scxml/">SCXML</a>.

# Class Files
## States Types
+ <a href="https://github.com/sudo-g/PWidgets/blob/master/src/com/tronacademy/phantom/fsm/FsmState.java">`com.tronacademy.phantom.fsm.FsmState`</a>
+ <a href="https://github.com/sudo-g/PWidgets/blob/master/src/com/tronacademy/phantom/fsm/FsmStateOrtho.java">`com.tronacademy.phantom.FsmStateOrtho`</a>

## Event
+ <a href="https://github.com/sudo-g/PWidgets/blob/master/src/com/tronacademy/phantom/fsm/FsmEvent.java">`com.tronacademy.phantom.fsm.FsmEvent`</a>
+ <a href="https://github.com/sudo-g/PWidgets/blob/master/src/com/tronacademy/phantom/fsm/EventSpace.java">`com.tronacademy.phantom.fsm.EventSpace`</a>

## Custom Exceptions
+ <a href="https://github.com/sudo-g/PWidgets/blob/master/src/com/tronacademy/phantom/fsm/EventSpaceConflictException.java">`com.tronacademy.phantom.fsm.EventSpaceConflictException`</a>
+ <a href="https://github.com/sudo-g/PWidgets/blob/master/src/com/tronacademy/phantom/fsm/EventSpaceFullException.java">`com.tronacademy.phantom.fsm.EventSpaceFullException`</a>
+ <a href="https://github.com/sudo-g/PWidgets/blob/master/src/com/tronacademy/phantom/fsm/EventSpaceMismatchException.java">`com.tronacademy.phantom.fsm.EventSpaceMismatchException`</a>

# Implementation Notes
## Runnning the State Machine
`phantom.fsm` state machines do not self-run and have no distinctive stopped/started states. A thread must continously call the `performAction()` method of the <a href="#host-state">host state</a>. Only one thread should call `performAction()`. Event signalling however can occur from any thread.

## Nesting
The `FsmState` class performs the dual role of being a state and an FSM <a href="#host-state">"host</a>. This is what gives the nesting functionality. 

The `FsmState` class has a field which references the current state of its internal `FsmState`. The path of states starting from the outermost current state then recursively tracing the internal current state will be referred to as the *current state stack*. The bottom of this stack is the outermost state and the top is the innermost.

The entire current state stack is executed concurrently. When `performAction()` or `signalEvent()` of the <a href="#host-state">host state</a> is called, the respective methods are recursively called from the bottom of the current state stack and traverses upwards.

## <a name="transition-tables">Transition Evaluation</a>
Transitions are evaluated via state transition tables. This allows for fast evaluation times, with a worst case complexity of just *O(1)* per layer.

# How to Use
## <a name="host-state">Create a Host State</a>
The host state is the root of the state machine. Declare all working states inside this state. This `FsmState` instance is the interface for the interaction of the entire state machine. Genreally, state classes are singletons. This makes it viable to make a constructor that takes no arguments, the class already knows what to set as the string name and the event space.

The event space that a state listens to must be declared. Since a host state doesn't evaluate events directly (it delegates them to internal states), an anonymous event space of size 0 is given as an argument. There is no need to refer to this event space again so it can be anonymous.
```
class MyHostState extends FsmState {
    public MyHostState() {
        super("MyHostState", new EventSpace(0));
    }
}
```

## <a name="event-space">Create Necessary Event Spaces</a>
For an event to be used in an FSM, it must belong to an event space. An event space is simply a group of events, user can freely specify what events are members of event spaces. All states belonging to the same FSM must listen to the same event space, so place all events that can be signalled to a particular FSM instance into the corresponding event space.

The size of the event space is specified in the event space's constructor. The size is never enforced and adding events beyond the size of the constructor does not cause any errors. To avoid excess allocation and re-allocation of memory, specify the size exactly. The <a href="#transition-tables">state transition tables</a> are only as large as the number of events added on the event space.

```
// create an event space with 2 events
EventSpace myEventSpace = new EventSpace(2);
```

## Creating a state
Declare internal state classes inside their parent parent state to encapsulate them. Custom entry, exit and state actions are accomplished by overriding their corresponding methods. As this is a Mealy state machine implementation, inputs are provided for all the actions. Any object can be passed as an input but they must be cast in the correct type before usage.

Entry and exit actions can be achieved with the `signalEvent()` hook, but it is best to avoid to overriding `signalEvent()` unless it is absolutely required for the custom action to be implemented.

For both the `performAction()` and `signalEvent()` hooks, ensure that the parent method is called to maintain nesting functionality.

```
class MyHostState extends FsmState {

    // declare state instances
    MyState myState = new MyState();
    ToState toState = new ToState();

    class MyState extends FsmState {
        public MyState() {
            super("MyState", myEventSpace);
        }

        protected void entryAction(Object... context) {
            // custom entry hook action
        }

        protected void exitAction(Object... context) {
            // custom exit hook action
        }

        public void performAction(Object... context) {
            // custom state action
            super.performAction(context);
        }

        public FsmState signalEvent(FsmEvent event, Object... context) {
            // signalEvent hook action
            return super.signalEvent(event, context);
        }
    }
}
```

UML state machine guard conditions can be achieved by signal hooks as shown below:
```
@Override
public FsmState signalEvent(FsmEvent event, Object... context) {
    FsmState newState = super.signalEvent(event, context);

    if (!guardConditionBoolean) {
        // returning null from this method means no transtion occurs
        newState = null;
    }
    return newState;
}
```

## Create Events that are Members of an Event Space

Do not construct events directly with their constructor. They will be orphan events unusable with an FSM. Create events like below:
```
// an event with the alias 'MY_EVENT' is created and assigned membership inside the myEventSpace event space.
FsmEvent MY_EVENT = myEventSpace.newEvent("MyEvent");
```

## Create External Transitions
As the `bindEventToTransition()` method is protected, it cannot be called from outer states. Create a public method that fully declares all the transition of that state and call this method from the immediate parent's state constructor. Do *not* call `bindEventToTransition()` inside the constructor of the state whose transition is to be declared. The state it transits to may not be instantiated and an exception will be thrown.

```
class MyHostState extends FsmState {

    // declare state instances
    MyState myState = new MyState();
    ToState toState = new ToState();
    

    public MyHostState() {
        // after host state constructor stuff...

        myState.setupTransitions();
        
    }

    class MyState extends FsmState {

        public void setupTransitions() {
            // when [MY_EVENT] is signalled to this state, it will perform an external transition to 'toState'
            bindEventToTranstion(toState, MY_EVENT);
        }
    }
}
```

Self-transitions can be achieved by passing `this` as the destination state.

## Add Internal FSM
Call `configInternalFsm()` to set the initial state of the internal FSM. The argument of `configInternalFsm()` is the initial state of the internal FSM. It is best to call this function *after* the external transitions of the internal FSM states have been configured.
```
class MyHostState extends FsmState {

    // declare state instances
    MyState myState = new MyState();
    ToState toState = new ToState();


    public MyHostState() {
        // after host state constructor stuff...

        // sets the initial state of the internal FSM to 'myState'
        configInternalFsm(myState);
    }
}
```

## Orthogonal Region
`FsmStateOrtho` instances are states with internal orthogonal region. The `configInternalFsm()` method is invalid for this class, use `addParallelFsm()` to insert FSMs into orthogonal regions. The argument for `addParallelFsm()` should be an `FsmState` instance with an internal FSM. `FsmStateOrtho` do not have a current state field as the current state of the FSMs in the orthogonal regions are all simultaneously current states. The current state of each of the orthogonal FSMs are stored in their parent state. Calling `getInnerCurrentState()` will return null.

The constructor for `FsmStateOrtho` has an argument to specify the number of orthogonal regions allowed, however, like `EventSpace`, this does not limit the number of parallel FSMs that can be added. Again, it is recommended that this value is accurate however.

```
class MyOrthoState extends FsmStateOrtho {

// declare state instances
    MyState myState = new MyState();
    ToState toState = new ToState();

    public MyOrthoState() {
        super("MyOrthoState", myEventSpace, 2);

        addParallelFsm(myState);
        addParallelFsm(toState);
    }
}
```


## Usage Example
The <a href="https://github.com/sudo-g/PWidgets/blob/master/src/com/tronacademy/phantom/controls/Joystick.java">`Joystick`</a> control input uses this component. See the "FSM declarations" section.
