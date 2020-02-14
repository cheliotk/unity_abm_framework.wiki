# Summary
The `Stepper` class is at the core of ABMU. A `Stepper` is a schematic for a behaviour that needs to be repeated over and over, for example agent behaviours, as well as other functions in a model that run at fixed intervals such as loggers, etc. It contains data regarding **what** the behaviour does, as well as **when** and **how often** it should be executed. IT is important to note that the `Stepper` class does not contain the method itself, but rather a *reference* to the method to be executed.

# Parameters

<a name="funcToCall" href="#wiki-funcToCall">#</a> delegate void **funcToCall**

Method delegate placeholder, stores the function to be called every time this stepper is executed.

<a name="step" href="#wiki-step">#</a> int **step**

The step frequency for this stepper, defines how often this stepper is executed (min = default = 1 is every frame, 2 is every other frame, etc).

<a name="startFrame" href="#wiki-startFrame">#</a> int **startFrame**

Frame at which the stepper should be registered and added to the `Scheduler` for subsequent execution. To be used when a stepper needs to start execution at a later frame. (default = 0 means stepper is registered and added during the frame it was created).

<a name="name" href="#wiki-name">#</a> string **name**

Steper name. It is the same as the delegate method name.

<a name="owner" href="#wiki-owner">#</a> Steppable **owner**

The Steppable this stepper belongs to, i.e. the class that created this stepper. The stepper owner contains the actual method that is called when [funcToCall](#funcToCall) is called.

<a name="priority" href="#wiki-priority">#</a> int **priority**

The priority value for this stepper. Priority has a *soft* value range of [0-1000], where lower is earlier.

For example, for two Steppers `Stepper_1` and `Stepper_2` with priority values of 100 and 200 respectively, `Stepper_1` will execute first every frame.

Values outside the [0-1000] range can be used safely, however this range is set to correspond nicely to [stepperQueue](#stepperQueue) values as well. (See below) 

<a name="stepperQueue" href="#wiki-stepperQueue">#</a> StepperQueueOrder **stepperQueue**

A more abstract representation of stepper execution order, is essentially a substitute of [priority](#priority) (i.e. any one of the two may be defined by the user when a `Stepper` is created, and ABMU will automatically initialize the other as well). `StepperQueueOrder` type is an `enum` with 3 values:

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