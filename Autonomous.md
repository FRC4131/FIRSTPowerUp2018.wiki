# Introduction

Autonomous is not built on the traditional "extends Command" paradigm that is used for building teleoperated mode.

The main ideas are:

  1. Increase control and tighter looping over procedures
  2. Create a set of correctly built components that can be put together to create more reliable procedures

This page basically goes over how to write autonomous procedures. I have design decisions that I've made over on a separate page if needed.

---

# `Procedure`s

A `Procedure` is a large unit of work consisting of a set number of predetermined actions. A `Procedure` should be considered static and will be added to a `SendableChooser` in order to allow operators to select an autonomous pathway to travel.

This is the basic structure of a procedure:

``` java
public class SampleProcedure implements Procedure {
    @Override
    public int estimateLen() {
    }

    @Override
    public void populate(SubsystemProvider provider, List<Side> data, List<Action> procedure) {
    }
}
```

An `estimateLen` method is provided to prevent the internal procedure list from being resized during population. While it is not necessary to override, its default is 16 and should be reduced if possible.

The functionality of the procedure derives from the `populate` method, which is called upon `autonomousInit`. This method should `add` items to the `procedure` list in the order that they should be executed.

For example:

``` java
public class SampleProcedure implements Procedure {
    @Override
    public int estimateLen() {
        return 2;
    }

    @Override
    public void populate(SubsystemProvider provider, List<Side> data, List<Action> procedure) {
        DriveBaseSubsystem drive = new DriveBaseSubsystem();
        procedure.add(new DistanceMoveAction(drive, 12));
        procedure.add(new TurnAction(drive, 90));
    }
}
```

This procedure has a procedure length of `2` actions, returned from the `estimatedLen` method. It `populate`s the `procedure` list with a `DistanceMoveAction` that will drive 12 inches forward, and then perform a `TurnAction` 90 degrees to the right.

The actions that may be added is currently `DistanceMoveAction` in order to move either forwards and backwards, and `TurnAction`, which will turn a specific angle up to either `-180` or `180` degrees relative to the current orientation of the robot.

DO NOT call `doAction` from within the `populate` method. The purpose of `populate` is **expressly** provided to add `Action` items to the `procedure` list.

---

# `Action`s

For the most part, you should not be writing `Action`s. The point of the entire framework is to create a higher-level autonomous procedure infrastructure that uses `Action` components that are correctly written such that these `Actions` can be used with confidence without having to deal with the lower-level details of controlling the PID constants and movement loops.

`Action`s are specific, discrete movements of the robot, such as moving forwards a certain distance or turning a specific number of degrees. An action is NOT a set of smaller discrete movements.

This is the basic structure of an `Action`:

``` java
public class SampleAction implements Action {
    @Override
    public void doAction() {
    }
}
```

It consists of a single method that is called by the `autonomousInit` if the action has been added by a `populate` method.

Because `Action` implementations are constantly being improved and previous commits may have erroneously written code, sample `Action` items may be found [here](https://github.com/FRC4131/FIRSTPowerUp2018/tree/testing/src/org/usfirst/frc/team4131/robot/auto/action).

Beware that `Action`s are a discrete movement. Some commands do not finish completing before `doAction` exits, which means that a loop must be run to recheck and poll the status of action in order to make sure that the entire action completes before exiting the `doAction` method.