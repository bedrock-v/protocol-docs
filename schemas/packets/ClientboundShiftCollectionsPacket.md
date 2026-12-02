# ClientboundShiftCollectionsPacket

`packet` - id **369**

Sent before texture shift initialization. Does not initialize or start any collection.

```mermaid
flowchart LR
  ROOT(["ClientboundShiftCollectionsPacket"])
  ROOT -->|"Collections"| ShiftCollection["ShiftCollection[]"]
```

