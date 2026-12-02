# Header

`struct`

```mermaid
flowchart LR
  ROOT(["Header"])
  ROOT -->|"name"| string["string"]
  ROOT -->|"description"| string["string"]
  ROOT -->|"uuid"| mce__UUID["mce__UUID"]
  ROOT -->|"version"| SemVersion["SemVersion"]
  ROOT -->|"min_engine_version"| string["string"]
  ROOT -->|"base_game_version"| string["string"]
  ROOT -->|"pack_scope"| string["string"]
  ROOT -->|"platform_locked"| boolean["boolean"]
  ROOT -->|"allow_random_seed"| boolean["boolean"]
  ROOT -->|"lock_template_options"| boolean["boolean"]
  ROOT -->|"pack_optimization_version"| RelaxedSemVersion["RelaxedSemVersion"]
```

