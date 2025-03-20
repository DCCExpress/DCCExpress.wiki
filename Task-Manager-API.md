# Task Manager API Documentation

## Overview

The Task Manager is responsible for managing automated tasks in the railway control software. It provides various functions for controlling locomotives, turnouts, routes, sensors, and other related operations. The following is a list of available functions and their descriptions.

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

* `setFunctionMs(fn: number, on: boolean, wait: number)`

Activates or deactivates a function of the locomotive with a specified delay.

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

* `setRoute(route: string)`

Sets a predefined route for the locomotive.

* `startAtMinutes(minutes: number[])`

Schedules the task to start at specific minute values.

## Miscellaneous

* `playSound(filename: string)`

Plays an audio file from the audio/ directory. The provided filename should match an existing file in this folder.

* `label(text: string)`

Assigns a label or comment to the task for identification or debugging purposes.