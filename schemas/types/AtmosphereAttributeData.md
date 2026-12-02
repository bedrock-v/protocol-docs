# AtmosphereAttributeData

`struct`

```mermaid
flowchart LR
  ROOT(["AtmosphereAttributeData"])
  ROOT -->|"skyZenithColor"| Color255RGB["Color255RGB"]
  ROOT -->|"skyHorizonColor"| Color255RGB["Color255RGB"]
  ROOT -->|"horizonBlendMin"| float["float"]
  ROOT -->|"horizonBlendStart"| float["float"]
  ROOT -->|"horizonBlendMieStart"| float["float"]
  ROOT -->|"horizonBlendMax"| float["float"]
  ROOT -->|"rayleighStrength"| float["float"]
  ROOT -->|"sunMieStrength"| float["float"]
  ROOT -->|"moonMieStrength"| float["float"]
  ROOT -->|"sunGlareShape"| float["float"]
  ROOT -->|"operation"| CompositeAttributeOperation["CompositeAttributeOperation"]
```

