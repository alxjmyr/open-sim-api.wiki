# Queue Input
The queue input sets up the backlogs / holding queues that are used in the simulation. Processes in the simuilation will move volume between these backlogs / holding queues. A queue can have an upper capacity limit that will prevent a process from adding more to a queue untill there is sufficient space below its upper capacity.

## Documentation
```JSON
{
    "name": "ship_staging",
    "capacity": 200,
    "inital_value": 30,
    "queue_type": "continuous"
}
```

* `name (required)`
    * The name parameter is a string and creates a reference to the queue. Processes and other simulation components will reference the queues using this name. It must be unique within the simulation.
* `capacity (required)`
    * Capacity can be used to set an upper ceiling on the amount that can be held in a queue at any given moment. If you want to have a queue with unlimited capacity set this parameter to `-1`
* `inital_value (required)`
    * this sets the starting level of the queue at iteration 0 of the simulation
* `queue_type (required)`
    * queue type set the type of queue that should be created and used. Currently this only support continuous queues.
