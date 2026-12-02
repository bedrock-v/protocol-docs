# LightingAttributeData

`struct`

```mermaid
flowchart LR
  ROOT(["LightingAttributeData"])
  ROOT -->|"sunIlluminance"| float["float"]
  ROOT -->|"sunColor"| Color255RGB["Color255RGB"]
  ROOT -->|"moonIlluminance"| float["float"]
  ROOT -->|"moonColor"| Color255RGB["Color255RGB"]
  ROOT -->|"orbitalOffsetDegrees"| float["float"]
  ROOT -->|"flashIlluminance"| float["float"]
  ROOT -->|"flashColor"| Color255RGB["Color255RGB"]
  ROOT -->|"emissiveDesaturation"| float["float"]
  ROOT -->|"ambientIlluminance"| float["float"]
  ROOT -->|"ambientColor"| Color255RGB["Color255RGB"]
  ROOT -->|"skyIntensity"| float["float"]
  ROOT -->|"operation"| CompositeAttributeOperation["CompositeAttributeOperation"]
```

