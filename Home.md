WorldMagic is minecraft paper world management plugin.

# FAQ
## How work async world initialization?

### Async initialization process
<p align="center"><img alt="Async World Load" src="https://github.com/user-attachments/assets/a394120a-6330-4417-b23f-1e8e46834ad3" width="640" height="480" /></p>

### Sync initialization process
<p align="center"><img alt="Sync World Load" src="https://github.com/user-attachments/assets/14e86e4c-0082-4d90-871c-2dc57ebb2aa1" width="640" height="480" /></p>

## Why worldgen and dimension types can't be reloaded?
Apposite levels dimension types and worldgen requires specific registration in minecraft and becouse minecraft logic doesn't assume that it can be done while players is on a server, such actions would require plugin to send all players to reconfig mode and unload all plugin worlds so it's easier to server owners just restart their servers in such situation.