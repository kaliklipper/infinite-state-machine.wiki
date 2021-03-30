# The Control Database
Infinite State Machine (ISM) "Actions" interact with the underlying control database. For example the first line in each execute method of each action is:
```python
  if self.active()
```
Everything within the execute method is only run if this condition is true. The active() method is defined in the BaseAction class and it queries the control database 'actions' table to see if this action is flagged as active and set to run in the current run phase.

```sql
CREATE TABLE actions (
  id INTEGER NOT NULL PRIMARY KEY,
  action TEXT, -- The textual name. e.g. ActionConfirmReadyToRun
  execution_phase TEXT NOT NULL DEFAULT 'STARTING', -- The execution phase this action is valid in
  payload TEXT, -- Any JSON payload required for action
  active BOOLEAN NOT NULL DEFAULT '0' -- Is this action active or not?
);
```

Similarly, if an action has been activated in response to an external event, such as the arrival of a message addressed to it, then its payload (actions.payload field) will probably have been set as well.

The majority of action packs will define their own tables to effect their own control mechanisms, and optionally insert standing data if required. At a minimum, every action requires a record in the actions table if it is to be controlled effectively. So every action pack must define one insert statement at least.

This is effected by the use of two additional files within the action pack package:

* schema.json
* data.json

## schema.json
Use the schema.json file to define any tables you require in your action pack. 

Here is the file from the ism_comms.file pack:

```sql
{
    "mysql": {
        "tables": [
            "CREATE TABLE IF NOT EXISTS messages ( message_id INTEGER NOT NULL AUTO_INCREMENT COMMENT 'Record ID in recipient messages table', recipient TEXT COMMENT 'Used for outbound messages', sender TEXT NOT NULL COMMENT 'Return address of sender', sender_id INTEGER NOT NULL COMMENT 'Record ID in sender messages table', action TEXT NOT NULL COMMENT 'Name of the action that handles this message', payload TEXT COMMENT 'Json body of msg payload', sent TEXT NOT NULL COMMENT 'Timestamp msg sent by sender', received TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT 'Time ism loaded message into database', direction TEXT NOT NULL COMMENT 'In or outbound message', processed BOOLEAN NOT NULL DEFAULT '0' COMMENT 'Has the message been processed?', PRIMARY KEY(message_id) );"
        ]
    },
    "sqlite3": {
        "tables": [
            "CREATE TABLE IF NOT EXISTS messages (\nmessage_id INTEGER NOT NULL PRIMARY KEY, -- Record ID in recipient messages table\nrecipient TEXT, --Used for outbound messages \nsender TEXT NOT NULL, -- Return address of sender\nsender_id INTEGER NOT NULL, -- Record ID in sender messages table\naction TEXT NOT NULL, -- Name of the action that handles this message\npayload TEXT, -- Json body of msg payload\nsent TEXT NOT NULL, -- Timestamp msg sent by sender\nreceived TEXT NOT NULL DEFAULT (strftime('%s', 'now')), -- Timestamp ism loaded message into database\ndirection TEXT NOT NULL DEFAULT 'inbound', -- In or outbound message\nprocessed BOOLEAN NOT NULL DEFAULT '0' -- Has the message been processed\n);"
        ]
    }
}
```

This file creates a table called "messages" and is used by the actions that load inbound message files in the database and create outbound message files. Notice that it is a json file that contains the SQL statements required to create the table either for a SQLITE3 database or a MySql database.

More readably:
```sql
  CREATE TABLE messages (
    message_id INTEGER NOT NULL PRIMARY KEY, -- Record ID in recipient messages table
    recipient TEXT, --Used for outbound messages
    sender TEXT NOT NULL, -- Return address of sender
    sender_id INTEGER NOT NULL, -- Record ID in sender messages table
    action TEXT NOT NULL, -- Name of the action that handles this message
    payload TEXT, -- Json body of msg payload
    sent TEXT NOT NULL, -- Timestamp msg sent by sender
    received TEXT NOT NULL DEFAULT (strftime('%s', 'now')), -- Timestamp ism loaded message into database
    direction TEXT NOT NULL DEFAULT 'inbound', -- In or outbound message
    processed BOOLEAN NOT NULL DEFAULT '0' -- Has the message been processed
  );
);
```

When the action pack is imported, the ISM uses introspection to find this file and create any tables required by the action pack. 

This file is optional as an action pack might be so simple that it doesn't require any tables at all.

## data.json
This file contains any inserts of standing data required by the action pack. At a minimum, it contains an insert statement for each action in the pack.

This file is not optional as an action pack that defines no actions and inserts no data has no function.

```sql
{
    "mysql": {
        "inserts": [
            "INSERT INTO actions VALUES(NULL,'ActionBeforeIoFile','STARTING','null',1)",
            "INSERT INTO actions VALUES(NULL,'ActionIoFileInbound','RUNNING','null',1)",
            "INSERT INTO actions VALUES(NULL,'ActionIoFileOutbound','RUNNING','null',1)"
        ]
    },
    "sqlite3": {
        "inserts": [
            "INSERT INTO actions VALUES(NULL,'ActionBeforeIoFile','STARTING','null',1)",
            "INSERT INTO actions VALUES(NULL,'ActionIoFileInbound','RUNNING','null',1)",
            "INSERT INTO actions VALUES(NULL,'ActionIoFileOutbound','RUNNING','null',1)"
        ]
    }
}
```

This JSON file uses the same technique of defining statements for MySql and for SQLITE3, even though in this case they are identical entries. This is so that going forward, we can support RDBMS that don't use standard SQL syntax if required.

Note that the entries define if the action is active, (final field set to 1 instead of 0) and that they also define the execution phase that the action will run in. This is something you will need to consider when defining your own action pack.

* ActionBeforeIoFile - Runs when the ISM is in the STARTING phase and then deactivates itself.
* ActionIoFileInbound / ActionIoFileOutbound - Both run constantly during the RUNNING phase.

Another common scenario is to set your action to inactive and only have it activated by another action in the pack.