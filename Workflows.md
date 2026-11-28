This is currently in development, subject to change

## What is a workflow

A workflow is a series of steps that run automatically when something happens. The trigger is the beginning of the workflow. Some examples can be an email arrives with a specific label, a form is submitted to a connected database, a defined schedule that fires at 9am every Monday, and so on. Then there are actions, the automations themselves. These can be an automated email, writing a row to a spreadsheet, posting a notification to a chat service (slack, discord, etc). Some actions rely on what are called connections, which are the external accounts and services the steps use. Two examples would be a Gmail connection lets a step read or send email and a Google Sheets connection would allow step write data to a spread sheet.  

Inside of Pivot, the user drag nodes onto the canvas, draw edges between them, and the platform handles the rest. No code, just "when X happens, do Y, then Z." until the workflow is complete. 

## How a workflow works

Lots goes on behind the scenes to make workflows work seamlessly. These are still in development so the following are the current plans of development and are subject to change

Each workflow is really a directed acyclic graph **(DAG)**. So, when each workflow runs, a graph traversal algorithm is needed to visit each vertex (workflow node) to ensure it has ran, ran in order, and is a valid graph. A validation function is ran by the backend every time a graph is saved. It will check for duplicate nodes, orphan edges or nodes (they are not connected to anything), or a cycle. The cycle detection uses a DFS algorithm to confirm the graph is a DAG. If not, the save fails as graphs need to be a DAG in order for the execution process to run properly.  


## Execution Engine

The execution engine will run a workflow synchronously by validating the graph, resolving execution order, running each node, handling branching, until all nodes are executed. 

### Workflow validation / execution order

Currently, validation execution runs off of Kahn's Algorithm. When a workflow is triggered, a topological sort algorithm runs to determine the proper order of execution. The algorithm Pivot uses is called **Kahn's Algorithm**. At a high level, the algorithm follows five steps.

***

1. Find steps with no dependencies. Identify all nodes (vertices) that don't need output from another node before they can run. These are our triggers or other potential root nodes.
2. Add all independent starting nodes to a queue.
3. Process each node. Take the next node from the queue and add it to the execution order.
4. This will unlock the dependent steps. For each step that depends on the completed node, (if it needs data from an email trigger, database trigger, etc), remove that dependency. If a step no longer has any dependencies, add it to the queue so it can now run safely with the needed data.
5. Continue this process until all nodes are processed. Repeat until every node has been added to the execution order exactly once (excluding loop nodes). This includes disconnected nodes that aren't connected to the main workflow.

### Workflow Execution

More information to come!

### Data Propagation

There are some nodes (dependent nodes) that rely on a previous node's data. This could be it needs an email that caused the workflow, a row that was inserted into a connected database, or any other trigger or previous output in the workflow. So, there needs to be a proper way to move data around throughout the graph

Each node receives inputted data through a dictonary keyed by its predecessors node id. For example, if node a1 follows node t1, its inputs are `{"t1": {"triggered": true, "triggered_by": "uuid"}}`. Executors can read any predecessor's output by key.

More information to come!

### Branching (if/else, approval/denial, parallel workflows, etc.)

Current branching is set up for the if/else node. It uses an inputted field against a value using an operator (eq, ne, gt, contains, is_empty, etc.) and returns `{"result": true/false, "branch": "yes"/"no"}`. The runner then preforms the following

1.  Looks at all outgoing edges from the condition node.
2.  Deactivates edges whose source_handle doesn't match the branch value.
3.  For each downstream node, checks if ALL incoming edges are inactive. If so, skips it and propagates the skip to its own successors.

This means in a simple workflow, a trigger gets fired, which hits a condition node (if/else) which can output two different nodes, and only one branch execute.

More information to come when other logic nodes are implemented