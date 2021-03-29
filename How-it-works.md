# Actions
The key component in the Infinite State Machine (ISM) is the action. Actions are grouped together to express a specific and distinct functionality. [Such as implementing a file based messaging system](https://github.com/kaliklipper/infinite-state-machine-comms/tree/main/ism_comms/file) ...

Each action is expressed as a class, one that inherits from a BaseAction class that provides it with the methods needed to interact with the ISM and its underlying control database. Each action can interact with any other action by activating or deactivating it and optionally setting its payload.

For example, the action pack that implements JSON message file IO contains these actions:

![Package Structure for an action pack](https://github.com/kaliklipper/infinite-state-machine/blob/main/documentation/ism_comms.file.png)

## action_before_io_file
This action creates the inbound and outbound directories for the message files as well as a security token for optional use by the actions.

Because this action has a name that begins "action_before_", this action will be run as the ISM starts up and all so named actions must complete before the ISM switches from STARTING to RUNNING phase. See [action_confirm_ready_to_run](https://github.com/kaliklipper/infinite-state-machine/blob/main/ism/core/action_confirm_ready_to_run.py) from the ISM core action pack for details on how this is implemented.

All actions have an execute() method that is called by the state machine. Within that method a call is made to 
```python
  self.active()
```
to confirm that it is activated. If not, the method just returns and the next action's execute method is called.

