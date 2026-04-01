```mermaid
---
config:
  look: handDrawn
---
sequenceDiagram
Actor A as Membre du Bureau
Participant F as FrontEnd
Participant BL as Layout
Participant BC as Conector
Participant BM as Model
participant DB@{ "type": "database", "alias": "DB" }

A->> F: default.php
```