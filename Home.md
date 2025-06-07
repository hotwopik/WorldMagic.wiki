WorldMagic is minecraft paper world management plugin.

# FAQ
## How work async world initialization?
Async world initialization is unique feature of this plugin.

```mermaid
---
config:
  look: neo
  layout: elk
  theme: neo-dark
---
flowchart LR
 subgraph LLP["Level load process"]
    direction TB
        LWB("Load world border")
        PBC("Place bonus chest")
        LSC("Load spawn chunks")
        LFC("Load forced chunks")
  end
 subgraph MT["Main server thread"]
        LLP
  end
 subgraph LT["Level init thread"]
        CH("Check level
            id and name")
        IFS("Init level
            folder seesion")
        LWD("Load world data")
        BD("Build dimension and
            world properties")
        IL("Init level")
        LSP("Load spawn pos")
        SLL("Schedule level load")
  end
    LWB -.-> PBC
    PBC -.-> LSC
    LSC -.-> LFC
    CH -.-> IFS
    IFS -.-> LWD
    LWD -.-> BD
    BD -.-> IL
    IL -.-> LSP
    LSP -.-> SLL
    SLL -. "Wait next tick..." .-> LLP
    SR("Server") -- Start process --> LT
    LFC -.-> DN("Done!")
```