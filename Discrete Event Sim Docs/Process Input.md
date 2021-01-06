# Process Input
The process input allows a user to configure process in the simulation environment. Processes execute based on a duration (frequency / length of execution) and a rate (how much) to determine the frequency and quantity of the changes to the simulation environment that a process creates. A process must always "move" volumes between configured queues. A process does not necessarily need to take volume from an input queue and can only produce output which in effect introduces new volume / objects in to the environment. Additionally, a process an take input from multiple queues or output to multiple queues or any combination. Finally there are mecanisms to process multiple queues in a prioritized order as well as to process multiple queues based on arbitraty user defined logic.

In addition processes can be scheduled or inerrupted. This allows a process to start or stop part way through a simulation or to be paused in the middle of executing a task for a defined period of time in the simulation.

Finally, processes can access shared resources in the environment. This will require a process to stop and wait untill a constrained shared resource is available to use before executing.

## Documentation
Subsections below will give detail on each of the possible configuation options show in this example

```JSON
{
    "name": "example",
    "duration": 2,
    "schedule_params": {
        "interruptable": Talse,
        "start_time": 0,
        "stop_time": 100,
        "interrupt_schedule": [
            {
                "start_time": 10,
                "stop_time": 15,
                "in_progress" = False
            }
        ]
    },
    "input_queue_selection": {
        "type": "all",
        "expression": "",
        "kwargs": {}
    },
    "input_queues": [
        {
            "name": "input_queue",
            "rate": {
                "type": "static",
                "static_value": 5,
                "expression": "",
                "kwargs": {}
            }
        }
    ],
    "output_queue_selection": {
        "type": "all",
        "expression": "",
        "kwargs": {}
    },
    "output_queues": [
        {
            "name": "output_queue",
            "rate": {
                "type": "static",
                "static_value": 5,
                "expression": "",
                "kwargs": {}
            }
        }
    ],
    "required_resource": "necessary_resource"
}
```
