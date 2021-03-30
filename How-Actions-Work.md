# Actions
The key component in the Infinite State Machine (ISM) is the action. Actions are grouped together to express a specific and distinct functionality. [Such as implementing a file based messaging system](https://github.com/kaliklipper/infinite-state-machine-comms/tree/main/ism_comms/file) ...

Each action is expressed as a class, one that inherits from a BaseAction class that provides it with the methods needed to interact with the ISM and its underlying control database. Each action can interact with any other action by activating or deactivating it and optionally setting its payload.

Each action pack is imported by the ISM and added to a list. When running, the ISM iterates over this list, calling the execute method of each one.

For example, the action pack that implements JSON message file IO contains these actions:

![Package Structure for an action pack](https://github.com/kaliklipper/infinite-state-machine/blob/main/documentation/ism_comms.file.png)

## action_before_io_file
This action creates the inbound and outbound directories for the message files as well as a security token for optional use by the actions.

Because this action has a name that begins "ActionBefore", this action will be run as the ISM starts up and all so-named actions must complete before the ISM switches from STARTING to RUNNING phase. See [action_confirm_ready_to_run](https://github.com/kaliklipper/infinite-state-machine/blob/main/ism/core/action_confirm_ready_to_run.py) from the ISM core action pack for details on how this is implemented.

All actions have an execute() method that is called by the state machine. Within that method a call is made to 
```python
  self.active()
```
to confirm that it is activated. If not, the method just returns and the next action's execute method is called.

```python
"""Create the messaging directories before running the messaging actions"""

# Standard library imports
import os
from pathlib import Path
import secrets

# Application imports
from ism.core.base_action import BaseAction


class ActionBeforeIoFile(BaseAction):
    """Create the prerequisites for the file io system such as the inbound and outbound directories
    for the message files etc.

    Directories are defined in the properties file.
    If:
        1) The paths are absolute, then they are created as defined.
        2) The paths are relative, then they are created under the run root.
    """

    def execute(self):

        if self.active():

            #  Get the directory paths from the properties
            try:
                paths = {
                    'inbound': self.properties['comms']['file']['inbound'],
                    'outbound': self.properties['comms']['file']['outbound'],
                    'archive': self.properties['comms']['file']['archive']
                }
            except KeyError as err:
                self.logger.error(f'Failed to read directory entries from properties. KeyError ({err})')
                raise KeyError(err)

            # Are they relative or absolute?
            path_type = 'Abs'
            for path in paths:
                if not os.path.isabs(path):
                    path_type = 'Rel'

            # Create the directories
            try:
                if path_type == 'Rel':
                    run_dir = self.properties["runtime"]["run_dir"]
                    sep = os.path.sep
                    for name, path in paths.items():
                        directory = f'{run_dir}{sep}comms{sep}file{sep}{path}'
                        Path(directory).mkdir(parents=True)
                        # Update the properties to show the absolute path now it's been resolved and created
                        self.properties['comms']['file'][name] = directory
                else:
                    for path in paths:
                        Path(path).mkdir(parents=True, exist_ok=True)
            except OSError as err:
                self.logger.error(f'Error creating directory for ({path}). Error message: ({err})')
                raise
            except KeyError as err:
                self.logger.error(f'Error reading key during messaging dir creation ({err}).')
                raise

            # Create the security token
            num_bytes = self.properties.get('security', {}).get('token_bytes', 16)
            BaseAction.security_token = {
                'token_bytes': secrets.token_bytes,
                'token_hex': secrets.token_hex,
                'token_urlsafe': secrets.token_urlsafe
            }[self.properties.get('security', {}).get('token_type', 'token_hex').lower()](num_bytes)

            """  Job done so disable this action. As this is a "Before" action,
            this must happen before the ISM switches state to RUNNING or we will be 
            stuck in the STARTING phase.
            """
            self.deactivate()

```
## action_io_file_inbound
Another action in the pack checks for inbound messages and if found, reads them into the database "messages" table.
```python
"""Action finds and loads any inbound message files, then archives them"""

# Standard library imports
import json
import os

# Application imports
from ism.core.base_action import BaseAction
from ism.exceptions.exceptions import OrphanedSemaphoreFile


class ActionIoFileInbound(BaseAction):
    """Scan the inbound message directory and read any
    found messages into the database messages table.

    MSG Format:

    CREATE TABLE messages (
        message_id INTEGER NOT NULL PRIMARY KEY, -- Record ID in recipient messages table
        sender TEXT NOT NULL, -- Return address of sender
        sender_id INTEGER NOT NULL, -- Record ID in sender messages table
        recipient TEXT NOT NULL, -- Address of recipient
        action TEXT NOT NULL, -- Name of the action that handles this message
        payload TEXT, -- Json body of msg payload
        sent TEXT NOT NULL, -- Timestamp msg sent by sender
        received TEXT NOT NULL DEFAULT (strftime('%s', 'now')), -- Timestamp ism loaded message into database
        direction TEXT NOT NULL DEFAULT 'inbound', -- In or outbound message
        processed BOOLEAN NOT NULL DEFAULT '0' -- Has the message been processed
    );

    """

    def execute(self):

        if self.active():

            #  Get the directory paths from the properties
            try:
                inbound = self.properties['comms']['file']['inbound']
                archive = self.properties['comms']['file']['archive']
                smp = self.properties['comms']['file'].get('semaphore_extension', 'smp')
                msg = self.properties['comms']['file'].get('message_extension', 'msg')
            except KeyError as err:
                self.logger.error(f'Failed to read [comms][file] entries from properties. KeyError ({err})')
                raise KeyError(err)

            # Are there any inbound files?
            for file in os.listdir(inbound):
                if file.endswith(smp):
                    file_name = os.path.splitext(file)[0]
                    smp_file = f'{inbound}{os.path.sep}{file_name}{smp}'
                    msg_file = f'{inbound}{os.path.sep}{file_name}{msg}'
                    if not os.path.exists(msg_file):
                        raise OrphanedSemaphoreFile(f'Semaphore file ({file}) without associated message file.')

                    # Message file found so read it into the DB test messages table
                    with open(msg_file, 'r') as message_file:
                        message = json.loads(message_file.read())
                        sql = self.dao.prepare_parameterised_statement(
                            f'INSERT INTO messages '
                            f'(message_id, sender, sender_id, action, payload, sent)'
                            f' VALUES (?, ?, ?, ?, ?, ?)'
                        )
                        self.dao.execute_sql_statement(
                            sql,
                            (
                                message['message_id'],
                                message['sender'],
                                message['sender_id'],
                                message['action'],
                                json.dumps(message['payload']),
                                message['sent']
                            )
                        )

                    # Archive the file so we don't process it again
                    destination_path = f'{archive}{os.path.sep}{file_name}'
                    os.rename(msg_file, f'{destination_path}{msg}')
                    os.rename(smp_file, f'{destination_path}{smp}')
```

## action_io_file_outbound
This action checks the messages table for outbound messages and if found, creates a message file in the outbound directory and sets the message in the table as 'processed'.

```python
# Standard library imports
import time
import json
import os

# Application imports
from ism.core.base_action import BaseAction


class ActionIoFileOutbound(BaseAction):
    """Scan the messages table in the control DB for
    outbound messages and create an outbound file if any found.

    MSG Format:

        CREATE TABLE messages (
            message_id INTEGER NOT NULL PRIMARY KEY, -- Record ID in recipient messages table
            sender TEXT NOT NULL, -- Return address of sender
            sender_id INTEGER NOT NULL, -- Record ID in sender messages table
            action TEXT NOT NULL, -- Name of the action that handles this message
            payload TEXT, -- Json body of msg payload
            sent TEXT NOT NULL, -- Timestamp msg sent by sender
            received TEXT NOT NULL DEFAULT (strftime('%s', 'now')), -- Timestamp ism loaded message into database
            direction TEXT NOT NULL DEFAULT 'inbound', -- In or outbound message
            processed BOOLEAN NOT NULL DEFAULT '0' -- Has the message been processed
        );

    File Name Format:
        <recipient>_<sender_id>.json
    """

    def execute(self):

        if self.active():

            #  Get the directory paths from the properties
            try:
                outbound = str(self.properties['comms']['file']['outbound'])
                smp = self.properties['comms']['file'].get('semaphore_extension', 'smp')
                msg = self.properties['comms']['file'].get('message_extension', 'msg')
            except KeyError as err:
                self.logger.error(f'Failed to read [comms][file] entries from properties. KeyError ({err})')
                raise KeyError(err)

            # Query the messages table for outbound messages that aren't 'processed'
            sql = self.dao.prepare_parameterised_statement(
                f'SELECT message_id, recipient, sender, sender_id, action, payload '
                f'FROM messages WHERE processed = ? AND  direction = ?'
            )
            results = self.dao.execute_sql_query(
                sql,
                (
                    0,
                    'outbound'
                )
            )

            if not results:
                return

            # Create the message files in the outbound directory
            for record in results:
                # Create a dict of the values
                send_time = int(time.time())
                message = {
                    "message_id": record[0],
                    "recipient": record[1],
                    "sender": record[2],
                    "sender_id": record[3],
                    "action": record[4],
                    "payload": json.dumps(record[5]),
                    "sent": send_time
                }

                # Create the file
                with open(f'{outbound}{os.path.sep}{record[1]}_{record[3]}{msg}', 'w') as file:
                    file.write(json.dumps(message))
                # Create the semaphore
                with open(f'{outbound}{os.path.sep}{record[1]}_{record[3]}{smp}', 'w') as file:
                    file.write('')

                # Mark the message as processed and update the sent field with timestamp of epoch seconds
                sql = self.dao.prepare_parameterised_statement(
                    'UPDATE messages SET sent = ?, processed = ?'
                )
                self.dao.execute_sql_statement(
                    sql,
                    (
                        send_time,
                        1
                    )
                )
```

Notice that each action does not deactivate itself as they need to run for every iteration of the state machine. Whereas the Before action did deactivate itself as it only needed to run once. Some actions deactivate themselves and are then reactivated by other actions in response to events.

Indeed, the messages themselves in this example all set actions to active and optionally set the payload for the action as well. For more information on that, see the [ism_comms project](https://github.com/kaliklipper/infinite-state-machine-comms/tree/main/ism_comms).


## Control Database
The ISM maintains a Control Database with an "actions" table that records the state of each action. This is queried by the self.active() method to see if the action is active and if the run phase is correct. e.g. RUNNING or STARTING etc.

