# Sim Def
The simulation definition contains metadata about the simulations. Some of this is directly used by the simulation. Other components are just for user reference

## Documentation
```JSON
{
    "name": "My new simulation",
    "epochs": 100,
    "time_unit": "Minutes"
}
```

* name
    * The name key is a string and identifies a name for the simulation. This is a required input but does not directly impact the simulation output
* epochs
    * The epochs key is an integer and determines the number of iterations of the simulation that should be run. Each epoch can represent any unit of "real time" that the user wishes
* time_unit
    * time unit is a reference to time unit (minute, seconds, hours, etc) that each simulation epoch represents. This input does not directly impact the sim output but is for user reference.