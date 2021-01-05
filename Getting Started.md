# Getting Started
Below will be a brief walk through of the structure of how to create a `JSON` input for the API. A sucecssfully created `JSON` object 
can be posted to a running instance of the open sim api and will return the outputs of the simulation with a `201` status code if successful. 

## Running Simulations Locally
1. Clone this repo 
2. From inside the repo `docker build -t opensim:latest .`
3. `docker run -i -p 5000:80 opensim:latest`
4. Make a `POST` request to the api with a correctly configured `JSON` body
    * Scroll to the bottom of this page for a working example

## Open API Docs
Documentation of input / output requirements can be found @ `/docs` on a running instance of the Open Sim

## Input Structure
Below is a high level overview of the structure of the open sim discrete event simulation input.

The process array will define the processes that run in the simulation environment. The queues array will define the queues / backlogs that processes take from and output to. The resources array defines shared resources that processes must compete for. The sim def defines other metadata about the simulation such as number of iterations to execute and simulation name.
```JSON
{
    "processes": [],
    "queues": [],
    "resources": [],
    "sim_def": {}
}
```

For detailed docs on each component of the input look here:
* [Processes](https://github.com/alexjmeyer92/open-sim-api/wiki/Process-Input)
* [Queues](https://github.com/alexjmeyer92/open-sim-api/wiki/Queue-Input)
* [Resources](https://github.com/alexjmeyer92/open-sim-api/wiki/Resource-Input)
* [Sim Def](https://github.com/alexjmeyer92/open-sim-api/wiki/Sim-Def-Input)

### Working Example
Below is a very basic working example of building a simple simulation input for open sim.

This simulation is a basic simulation of a warehouse that picks products from storage and then ships them. This simulation is set to run for 100 iterations.

```JSON
{
  "processes": [
    {
      "name": "Pick",
      "duration": 1,
      "output_queue_selection": {
        "type": "all"
      },
      "output_queues": [
        {
          "name": "ship_staging",
          "rate": {
            "type": "static",
            "static_value": 3
          }
        }
      ]
    },
    {
      "name": "Ship",
      "duration": 1,
      "input_queue_selection": {
        "type": "all"
      },
      "input_queues": [
        {
          "name": "ship_staging",
          "rate": {
            "type": "static",
            "static_value": 3
          }
        }
      ],
      "output_queue_selection": {
        "type": "all"
      },
      "output_queues": [
        {
          "name": "shipped",
          "rate": {
            "type": "static",
            "static_value": 3
          }
        }
      ]
    }
  ],
  "queues": [
    {
      "name": "shipped",
      "capacity": 10000,
      "inital_value": 0,
      "queue_type": "continuous"
    },
    {
      "name": "ship_staging",
      "capacity": 200,
      "inital_value": 30,
      "queue_type": "continuous"
    }
  ],
  "sim_def": {
    "name": "Pick and Ship Simulation",
    "epochs": 100,
    "time_unit": "seconds"
  }
}
```