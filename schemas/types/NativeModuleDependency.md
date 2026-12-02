# NativeModuleDependency

`struct`

```mermaid
flowchart LR
  ROOT(["NativeModuleDependency"])
  ROOT -->|"module_name"| string["string"]
  ROOT -->|"version"| VersionSelectType___RelaxedSemVersion["VersionSelectType | RelaxedSemVersion"]
  ROOT -->|"optional"| boolean["boolean"]
```

