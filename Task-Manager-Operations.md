## Task States

A task can be in one of the following states:

🚂 Running – The task is actively executing commands.

🛑 Stopped – The task has been stopped and is not running.

🏁 FINISH – The task will stop automatically at the last step, regardless of the restart setting.

## Controls

`START`

Starts the task from the beginning.

Resets progress and executes from the first step.

`STOP`

Stops the currently running task.

The task remains in memory and can be resumed later.

`RESUME`

Continues execution from where the task was last stopped.

`FINISH`

Determines whether the task should complete automatically at the last step.

When enabled, the task does not allow continuation beyond its final action.

## Selection

Double-clicking on a task allows you to select a different execution sequence.

This can be used to modify or restart a task in a different way without reloading the entire scheduler.

![Picture](https://github.com/jungervin/DCCExpress/blob/main/web/DCCExpreesImages/TaskMan.png)