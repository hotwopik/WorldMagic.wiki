WorldMagic is minecraft paper world management plugin.

# FAQ
## How work async world initialization?
Async world initialization is unique feature of this plugin.

```mermaid
block-beta
    columns 5

    block:SR:1
        columns 1
        SRB["Sever"]
        space:9
    end
    style SR fill:none,stroke:none
    space

    block:LT:1
        columns 1

        LTB["Level init thread"]
        style LTB fill:none,stroke:none

        NameCheck["Check that name\nand id are unique"]
        space

        LSI["Init level folder\nsession"]
        LWD["Load world data"]

        space

        BWD["Build dimension and\nworld properties"]
        IL["Init level"]
        LSP["Load spawn pos"]

        SLL["Schedule level load"]
    end
    space

    block:MT:1
        columns 1

        MTB["Main server thread"]
        style MTB fill:none,stroke:none

        block:LLP:1
            columns 1

            LLPB["Level load process"]
            style LLPB fill:none,stroke:none

            LWB["Load world border"]
            PBC["Place bonus chest"]
            LSC["Load spawn chunks"]
            LFC["Load forced chunks"]
            DN["World loading done!"]
        end
    end

    SRB--"Start process"-->LTB
    SLL--"Wait next tick..."-->LLP
```