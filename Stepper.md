# Summary
The `Stepper` class is at the core of ABMU. A `Stepper` is a schematic for a behaviour that needs to be repeated over and over, for example agent behaviours, as well as other functions in a model that run at fixed intervals such as loggers, etc. It contains data regarding **what** the behaviour does, as well as **when** and **how often** it should be executed. IT is important to note that the `Stepper` class does not contain the method itself, but rather a *reference* to the method to be executed.

# Parameters

<a name="p_funcToCall" href="#wiki-p_funcToCall">#</a> ABMU.Utilities.Del **funcToCall**

Method delegate placeholder, stores the function to be called every time this stepper is executed. This is the function that is executed everytime [Step()](#m_Step) is called on this stepper.

<a name="p_step" href="#wiki-p_step">#</a> int **step**

The step frequency for this stepper, defines how often this stepper is executed (min = default = 1 is every frame, 2 is every other frame, etc).

<a name="p_startFrame" href="#wiki-p_startFrame">#</a> int **startFrame**

Frame at which the stepper should be registered and added to the [[Scheduler|Scheduler]] for subsequent execution. To be used when a stepper needs to start execution at a later frame. (default = 0 means stepper is registered and added during the frame it was created).

<a name="p_name" href="#wiki-p_name">#</a> string **name**

Steper name. It is the same as the delegate method name.

<a name="p_owner" href="#wiki-p_owner">#</a> Steppable **owner**

The [[Steppable|Steppable]] this stepper belongs to, i.e. the class that created this stepper. The stepper owner contains the actual method that is called when [funcToCall](#p_funcToCall) is called.

<a name="p_priority" href="#wiki-p_priority">#</a> int **priority**

The priority value for this stepper. Priority has a *soft* value range of [0-1000], where lower is earlier.

For example, for two Steppers `Stepper_1` and `Stepper_2` with priority values of 100 and 200 respectively, `Stepper_1` will execute first every frame.

Values outside the [0-1000] range can be used safely, however this range is set to correspond nicely to [stepperQueue](#p_stepperQueue) values as well. (See below) 

<a name="p_stepperQueue" href="#wiki-p_stepperQueue">#</a> StepperQueueOrder **stepperQueue**

A more abstract representation of stepper execution order, is essentially a substitute of [priority](#p_priority) (i.e. any one of the two may be defined by the user when a `Stepper` is created, and ABMU will automatically initialize the other as well). `StepperQueueOrder` type is an `enum` with 3 values:

```
enum StepperQueueOrder
{
    EARLY,
    NORMAL,
    LATE
}
```

These values map to [priority](#priority) values as per the following table:

| **stepperQueue** | **priority** |
| --- | --- |
| EARLY | [ 0 - 333 ) |
| NORMAL | [ 333 - 666 ) |
| LATE | [ 666 - 1000 ) |

# Methods

<a name="m_Step" href="#wiki-m_Step">#</a> public void **Step()**

`Step()` is called on a stepper everytime the associated behaviour needs to be executed. When `Step()` is called, the stepper checks whether the [owner](#p_owner) still exists and (if true) calls the method stored in [funcToCall](#p_funcToCall) on the `Steppable` owner that contains the method associated with the behaviour.

# Constructors

<a name="c_Stepper_priority" href="#wiki-c_Stepper_priority">#</a> public **Stepper(** int **_stepValue**,
                            ABMU.Utilities.Del **callback**,
                            int **_priorityValue**,
                            Steppable **_owner )**

Constructor method for the Stepper class.

* **_stepValue:** Execution frequency for this stepper. Default (1) means every frame
* **callback:** Name of method to be called. Should be provided as the method name, i.e. MethodName, not "MethodName" or MethodName()
* **_priorityValue:** Where to place the stepper in the scheduler queue, using priority values (soft range 0-1000, lower is earlier)
* **_owner:** The agent this stepper belongs to

<a name="c_Stepper_queue" href="#wiki-c_Stepper_queue">#</a> public **Stepper(** int **_stepValue**,
                            ABMU.Utilities.Del **callback**,
                            StepperQueueOrder **_stepperQueuePrompt**,
                            Steppable **_owner )**

Constructor method for the Stepper class.

* **_stepValue:** Execution frequency for this stepper. Default (1) means every frame
* **callback:** Name of method to be called. Should be provided as the method name, i.e. MethodName, not "MethodName" or MethodName()
* **_stepperQueuePrompt:** Where to place the stepper in the scheduler queue, using StepperQueueOrder values (EARLY, NORMAL, LATE)
* **_owner:** The agent this stepper belongs to