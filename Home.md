# Welcome to the infinite-state-machine wiki!

## What is an 'infinite' state machine?

### Finite State Machines

Finite state machines are probably the best design pattern for implementing event driven code. Although they can require a shift of your mindset the first time you try developing one. Writing code that is asynchronous and event driven can make debugging a challenge, as you never know the run order within the state machine itself.

One drawback with state machines is that they take some time to develop, and when complete, they tend to be very much a dedicated application that doesn't express much in the way of portable code. i.e It's tricky and time consuming to lift and shift the code into another state machine you are developing.

The number of states that the machine can express are necessarily finite and are defined by the application's requirements.

### Infinite State Machines

The "Infinite State Machine" being developed here is an attempt to bring state machine development more into line with the development principles of writing modular, packaged code, that is easy to import and configure. Thereby making the development of state machines more familiar to developers with experience of writing synchronous applications.

A finite state machine has a finite number of states, those required by the application it expresses. While the Infinite State Machine is so named because there is no theoretical limit to the number of states it can exhibit. You just import an "Action Pack" that contains the actions triggered by each state change. So in reality, the finite limit on the states you can express is determined by the number of action packs currently available to you. 

Hopefully that number will keep on growing over time if the project garners the attention of the open source community.

At the time of writing, only one action pack exists in the project - [ISM Comms](https://github.com/kaliklipper/infinite-state-machine-comms)

The ISM Comms project will contain a number of action packs that express the functionality required to give the InfiniteState Machine communication capabilities, either across distributed networks of servers or via more conventional API's etc. At the time of writing, the only action pack in the project is [ism_comms.file](https://github.com/kaliklipper/infinite-state-machine-comms/tree/main/ism_comms/file). This pack implements a file base messaging system using JSON message files via inbound and outbound directories. 

Packs within the comms project will include:

* File IO
* API IO
* ZeroMQ IO
* SSH (In conjunction with File IO allows for secure message files)

## ISM Features

* Modular imports
* Data Access Layer supports multiple RDBMS for the control database, (at present SQLITE3 and MySql)
* Simple structure of the action packs facilitates rapid development of new functionality. See the Development section of the Wiki for examples of creating action packs.
* Capable of managing multiple state transitions asynchronously.
