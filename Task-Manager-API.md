## Overview


The Task Manager is responsible for managing automated tasks in the railway control software. It provides various functions for controlling locomotives, turnouts, routes, sensors, and other related operations. The following is a list of available functions and their descriptions.

### Task Creation and Loading

Tasks are created in the DCCExpress/dist/scheduler.js file. To load a task, click on the Scheduler icon in the program. This triggers a syntax check, and if the file is valid, it is loaded into the system.

### ⚠️ **Important:**
If you control a decoder or output device (e.g., a signal) using a set operation, do not attempt to immediately check its status with a condition like ifSignalIsGreen. In such cases, insert a delay of 50–100 ms to ensure the state has time to update.

## Properties

* `autoStart: boolean`

Determines whether the task should start automatically upon initialization.

* `finishOnComplete: boolean`

Specifies whether the task should finish automatically once all operations are completed.

## Locomotive Control

* `setLoco(address: number)`

Assigns a locomotive by its address to be controlled by the task.

* `forward(speed: number)`

Moves the assigned locomotive forward at the specified speed.

* ˛`reverse(speed: number)`

Moves the assigned locomotive in reverse at the specified speed.

* `stopLoco()`

Stops the assigned locomotive.

* `setFunction(fn: number, on: boolean)`

Activates or deactivates a specific function of the locomotive.

* `setFunctionMs(fn: number, on: boolean, duration: number)`

Activates the locomotive function for the specified duration

## Turnout Control

* `setTurnout(address: number, closed: boolean)`

Changes the state of a turnout (switch) to open or closed.

* `setTurnoutMs(address: number, closed: boolean, wait: number)`

Changes the state of a turnout with a specified delay.

## Timing and Waiting

* `delay(ms: number)`

Pauses the execution of the task for a specified duration in milliseconds.

* `waitMs(min: number, max: number)`

Waits for a random duration between the specified minimum and maximum milliseconds before proceeding.

* `waitForSensor(address: number, on: boolean)`

Pauses execution until a specified sensor is triggered (on or off).

## Route and Schedule Control

* `setRoute(routeName: string)`

Sets a predefined route for the locomotive.

* `startAtMinutes(minutes: number[])`

Schedules the task to start at specific minute values.

## Conditional Execution
* `ifClosed(address: number)`

Executes the following steps only if the turnout at the given address is closed.

* `ifOpen(address: number)`

Executes the following steps only if the turnout at the given address is open.

* `else()`

Defines an alternative execution path if the previous `ifClosed` or `ifOpen` condition is not met.

* `endIf()`

Marks the end of a conditional execution block.


## Flow Control
* `goto(label: string)`

Jumps to the specified labeled step within the task.

* `break(text: string = "")`

Stops execution at the current step.


## Miscellaneous

* `playSound(filename: string)`

Plays an audio file from the audio/ directory. The provided filename should match an existing file in this folder.

* `label(text: string)`

Assigns a label or comment to the task for identification or debugging purposes.


## Example
[/dist/scheduler.js](https://github.com/jungervin/DCCExpress/blob/main/dist/scheduler.js)

```js

if (!Api.tasks.getTask("Task1")) {

    const task = Api.tasks.addTask("Task1")

    task.autoStart = true
    task.finishOnComplete = true

    task.setLoco(10)
    
    // ==========================================
    //  Szfvár P3 <=== P2 <== Szabadbattyán P3
    // ==========================================
    task.label("◀️◀️ Fehérvárra")
    task.startAtMinutes([5, 15, 25, 35, 45, 55])
    task.setRoute("routeSwitch112")
    task.playSound("mav_szignal.mp3")
    task.waitMs(3000, 5000)
    

    // Whistle
    task.setFunctionMs(17, true, 500)
    task.waitMs(3000, 5000)

    // Reverse & Horn
    task.reverse(0)
    task.setFunctionMs(3, true, 500)
    task.waitMs(3000, 5000)
    task.reverse(30)

    task.waitForSensor(16, true)

    task.setFunctionMs(3, true, 500)
    task.delay(2500)
    task.stopLoco()

    // ==========================================
    //  Szfvár P3 ==> P1 ==> Szabadbattyán P3
    // ==========================================
    task.label("▶️▶️ Battyánba")
    task.startAtMinutes([0, 10, 20, 30, 40, 50])
    task.setRoute("routeSwitch113")
    task.playSound("mav_szignal.mp3")
    task.waitMs(3000, 5000)

    // Whistle
    task.setFunctionMs(17, true, 500)

    task.waitMs(3000, 5000)

    // Forward & Horn
    task.forward(0)
    task.setFunctionMs(3, true, 500)
    task.waitMs(3000, 5000)
    task.forward(30)

    task.waitForSensor(24, true)

    task.setFunctionMs(3, true, 500)

    task.delay(5000)
    task.stopLoco()

    task.waitMs(10000, 20000)

    task.restart()
}
```
