# Team Org Chart

```mermaid
flowchart TB
    subgraph TEAM["Software Engineers"]
        direction TB

        subgraph MGMT["Management"]
            direction LR
            A["Chief Architect<br/>Aiden"]
            T["Project Manager<br/>Tristan"]
            A <--> T
        end

        E["Mechanics Engineer<br/>Ethan"]
        S["User Experience Magician<br/>Spencer"]
        Q["QA and Level Design<br/>Tony"]

        MGMT --> E
        MGMT --> S
        MGMT --> Q
    end
```
