# Module

`struct`

```mermaid
flowchart LR
  ROOT(["Module"])
  ROOT -->|"type"| string["string"]
  ROOT -->|"uuid"| mce__UUID["mce__UUID"]
  ROOT -->|"version"| SemVersion["SemVersion"]
  ROOT -->|"description"| string["string"]
  ROOT -->|"language"| string["string"]
  ROOT -->|"entry"| string["string"]
```

