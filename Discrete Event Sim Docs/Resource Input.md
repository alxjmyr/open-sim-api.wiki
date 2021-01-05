# Resource Input
The resource input allows a user to create shared resources within the simulation environemnt. In the simulation resources may need to compete for these shared resources impacting the productivity and outputs of the processes.

The resource input as a whole is optional and does not need to be provided if the user does not wish to configure any shared resources in the simulation environment.

## Documentation
```JSON
{
    "name": "stock_picking_cart",
    "capacity": 3
}
```

* `name (required)`
    * name creates a unique reference to the resource. Processes and other simulation components will reference resouces by using the name
* `capacity (required)`
    * integer value that set the number of this resources that are available to access / use in the simulation environment.