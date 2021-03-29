# Development
You are welcome to develop your own action packs for the state machine or to become a contributor to the main project itself and have them hosted here. Your action packs can of course be either private or public and open source. However, if private, you will need to host them yourself.

This section of the Wiki walks you through the process of creating your own action pack and uses the existing [ism_comms.file](https://github.com/kaliklipper/infinite-state-machine-comms/tree/main/ism_comms/file) package as an example.

## Prerequisites

You will need:
* Either or both of SQLITE3 and MySql installed on your development machine.
* A python development environment.
* Git or similar SCM if hosting your own project privately.

# Structure
The Infinite State Machine (ISM) expects to be passed the name of a locally installed package when importing your action pack. It uses introspection to discover the files you will create within and then imports them. See the [Actions](https://github.com/kaliklipper/infinite-state-machine/wiki/How-Actions-Work) and [Control Database](https://github.com/kaliklipper/infinite-state-machine/wiki/Control-Database) sections of the Wiki for an example.

