# Summary

The `Scheduler` object controls the execution of [[Steppers|Stepper]] in the simulation. It holds an ordered list of all `Steppers` currently registered in the simulation, and ensures that `Steppers` are executed in the correct order, according to their [[priority|Stepper#p_priority]] and [[stepperQueue|Stepper#p_stepperQueue]] values. Also contains methods for adding and removing `Steppers` to the scheduler queue.

# Parameters

<a name="p_steppers" href="#wiki-p_steppers">#</a> Dictionary\<Stepper.StepperQueueOrder, Dictionary\<int, Dictionary\<int, List\<Stepper\>\>\>\> **steppers**

Dictionary structure for the scheduler queue. It holds all steppers currently registered in the simulation that **DO NOT** run every tick.

Structure by level and index type:

| **Level** | **Index key type** | **Index key description** | **Returns** |
| --- | --- | --- | --- |
| 0 | enum StepperQueueOrder | StepperQueueOrder value (EARLY, NORMAL, LATE) | Dictionary |
| 1 | int | stepper priority value (0-1000) | Dictionary |
| 2 | int | non-negative int for stepper execution delay (0: will run this frame, 1: will run next frame, etc.) | List |
| 3 | int | Index of list of steppers at this step (in random order) | Stepper |

<a name="p_steppersEveryTick" href="#wiki-p_steppersEveryTick">#</a> Dictionary\<Stepper.StepperQueueOrder, Dictionary\<int, List\<Stepper\>\>\> **steppersEveryTick**

Dictionary structure for the scheduler queue for steppers running every tick. Contains all steppers currently registered in the simulation that have a step = 1, i.e. run **every frame**. This Dict is complementary to the [steppers](#p_steppers) Dict.

Structure by level and index type:

| **Level** | **Index key type** | **Index key description** | **Returns** |
| --- | --- | --- | --- |
| 0 | enum StepperQueueOrder | StepperQueueOrder value (EARLY, NORMAL, LATE) | Dictionary |
| 1 | int | stepper priority value (0-1000) | List |
| 2 | int | Index of list of steppers at this step (in random order) | Stepper |

<a name="p_steppersCreatedThisFrame" href="#wiki-p_steppersCreatedThisFrame">#</a> List\<Stepper\> **steppersCreatedThisFrame**

List of steppers created during this frame. All steppers passed to the scheduler for registration during each frame are added to this temporary list. At the beginning of the next frame, before stepper execution, all steppers contained in this list are added to the main scheduler queue, and the list is cleared.

<a name="p_steppersToRunThisFrame" href="#wiki-p_steppersToRunThisFrame">#</a> List\<Stepper\> **steppersToRunThisFrame**

List of steppers created during this frame that should also run this frame. In cases where steppers created this frame have a priority larger than the currently executing priority value (i.e. a stepper creates a secondary stepper, with secondary stepper having a larger/later priority), the newly created stepper is added to this temporary list and executed at the appropriate time during this frame.

<a name="p_steppersDestroyedThisFrame" href="#wiki-p_steppersDestroyedThisFrame">#</a> List\<Stepper\> **steppersDestroyedThisFrame**

List of steppers flagged to be destroyed during this frame. All steppers passed to the scheduler for deregistration during each frame are added to this temporary list. If the passed stepper has a priority value larger (i.e. later) than the currently executing priority value, the sheduler ensures that the stepper will not be executed durign its normal execution time this frame. At the beginning of the next frame, before stepper execution, all steppers contained in this list are removed from the main scheduler queue, and the list is cleared.


<a name="p_currentStepperP" href="#wiki-p_currentStepperP">#</a> int **currentStepperP**

The stepper priority value currently being executed. Loops through the entirety of existing priority values in the simulation during the [Tick()](#m_Tick) method and resets at the end of the frame. Is used to establish proper execution of steppers created this tick.

# Methods

<a name="m_Init" href="#wiki-m_Init">#</a> void **Init()**

Initializer method for this scheduler. Performs stepper Dict structure and List initialization.

<a name="m_Tick" href="#wiki-m_Tick">#</a> public void **Tick()**

Loops through [steppers](#p_steppers) and [steppersEveryTick](#p_steppersEveryTick) and executes all steppers registered for execution at this update tick. Takes into account steppers registered and de-registered this frame (See also [steppersToRunThisFrame](#p_steppersToRunThisFrame), [steppersDestroyedThisFrame](#p_steppersDestroyedThisFrame)) 

Stepper execution is performed synchronously for priority-sensitive steppers by filtering by stepperQueue order and stepper priority value (i.e. steppers with lower/earlier priority values are guaranteed to execute before steppers with higher/later priority values). Stepper execution order for contemporaneous steppers may be random, i.e. for steppers with equal priority, stepper execution may happen in random order (but should generally be safe for the simulation, as the steppers with same priority values are meant to take place at the same time).

<a name="m_AdvanceSchedulerTick" href="#wiki-m_AdvanceSchedulerTick">#</a> void **AdvanceSchedulerTick()**

Advances the scheduler stepper queue by one tick, moving all steppers currently registered in [steppers](#p_steppers) dict one tick forward, i.e. one frame closer to execution. Steppers in [steppers](#p_steppers) that executed this frame are removed and re-registered to take place `stepper.step` frames into the future. This ensures that all steppers execute regularly at their correct frequency.

<a name="m_RegisterStepper" href="#wiki-m_RegisterStepper">#</a> public void **RegisterStepper(** Stepper **s )**

Adds the passed stepper to the scheduler queue.

Behind the scenes, this method adds the passed stepper to the [steppersCreatedThisFrame](#p_steppersCreatedThisFrame) list for future execution. If the passed stepper's priority value is larger than the currently executing priority value [currentStepperP](#p_currentStepperP), also schedules the stepper to execute this frame by adding to [steppersToRunThisFrame](#p_steppersToRunThisFrame). Actual addition to the scheduler queue is handled by the [RegisterSteppersCreated()](#m_RegisterSteppersCreated) method.

<a name="m_RegisterStepper" href="#wiki-m_RegisterStepper">#</a> public void **DeregisterStepper(** Stepper **s )**

Removes the passed stepper from the scheduler queue.

Behind the scenes, this method adds the passed stepper to the [steppersDestroyedThisFrame](#p_steppersDestroyedThisFrame) list. Actual removal from the scheduler queue is handled by the [DeregisterSteppersDestroyed()](#m_DeregisterSteppersDestroyed) method.

<a name="m_RegisterSteppersCreated" href="#wiki-m_RegisterSteppersCreated">#</a> void **RegisterSteppersCreated()**

Adds to the scheduler queue all steppers created this frame but not yet registered, i.e. all steppers currently contained within the [steppersCreatedThisFrame](#p_steppersCreatedThisFrame) list.

<a name="m_RegisterFutureStepperWithStepNot_1" href="#wiki-m_RegisterFutureStepperWithStepNot_1">#</a> void **RegisterFutureStepperWithStepNot_1(** Stepper **s )**

Handles actual registration of a stepper with `step > 1` (i.e. not executing every frame) to the scheduler queue.

<a name="m_RegisterFutureStepperWithStep_1" href="#wiki-m_RegisterFutureStepperWithStep_1">#</a> void **RegisterFutureStepperWithStep_1(** Stepper **s )**

Handles actual registration of a stepper with `step = 1` (i.e. executing every frame) to the scheduler queue.

<a name="m_DeregisterSteppersDestroyed" href="#wiki-m_DeregisterSteppersDestroyed">#</a> void **DeregisterSteppersDestroyed()**

Removes from the queue all steppers that have been flagged for removal this frame but are still on the queue, i.e. all steppers currently contained within the [steppersDestroyedThisFrame](#p_steppersDestroyedThisFrame) list.

<a name="m_DeregisterSteppersDestroyed" href="#wiki-m_DeregisterSteppersDestroyed">#</a> void **DeregisterDestroyedStepper(** Stepper **s )**

Handles actual removal of a stepper from the scheduler queue.

# Constructors

<a name="c_Scheduler" href="#wiki-c_Scheduler">#</a> public **Scheduler()**

Simply calls the [Init()](#m_Init) method, for proper dict and list initialization.