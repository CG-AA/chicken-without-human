# 5/14 checkpoint
## Goal
Philosophy: demo we can feed video from simulated camara into H1V1 and do HPE on it.
all mojor decisions needs to have a simple ADR
1. hardware price list
2. HIL demo:
```mermaid
flowchart TB
    Terminal["control input terminal(WASD)"] -->|Websocket| Drone
    subgraph Sim ["Issac Sim world"]
        Drone --- Camara
    end
    Camara -->|Websocket| HPE
    subgraph H1V1["H1V1"]
        HPE["HPE Program"]
    end
    HPE -->|HDMI| Screen

    Camara ~~~ HPE
    Camara ~~~ HPE
    Terminal ~~~ Drone
    Terminal ~~~ Drone
    Terminal ~~~ Drone
    Terminal ~~~ Drone
    Terminal ~~~ Drone
    Terminal ~~~ Drone
    Terminal ~~~ Drone
    Terminal ~~~ Drone
```
## TODOs (non-strict-goal)
- ADR for why we choose Isaac
- 
## Lanes
### Hardware
`@Sam` `@Pikmin`
- a list of drone required components and their price
- (optional) a visual demo of what the drone will look like and the dimensions
### Isaac Sim
`@Polo` `@TheLamb`
- send control for drone into the sim via a web socket
    - basic movement, at least WASD and turn
- send drone's live camara feed out via a web socket
### HPE
`@Salmon` `@TheLamb`
- can identify a person's pose/skelenton
- (optional) the name of the pose (at least laying and standing)
### Converge
`@TheLamb`
- glue everything together
    - sockets
    - H1V1
