# NoiseTransitionAttributeData

`struct`

```mermaid
flowchart LR
  ROOT(["NoiseTransitionAttributeData"])
  ROOT -->|"FromAttribute"| BoolAttributeData___FloatAttributeData___ColorAttributeData___StringAttributeData___LightingAttributeData___AtmosphereAttributeData["BoolAttributeData | FloatAttributeData | ColorAttributeData | StringAttributeData | LightingAttributeData | AtmosphereAttributeData"]
  ROOT -->|"ToAttribute"| BoolAttributeData___FloatAttributeData___ColorAttributeData___StringAttributeData___LightingAttributeData___AtmosphereAttributeData["BoolAttributeData | FloatAttributeData | ColorAttributeData | StringAttributeData | LightingAttributeData | AtmosphereAttributeData"]
  ROOT -->|"Settings"| NoiseTransitionSettingsData["NoiseTransitionSettingsData"]
```

