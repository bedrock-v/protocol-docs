# MultiSelectSetting

`struct`

```mermaid
flowchart LR
  ROOT(["MultiSelectSetting"])
  ROOT -->|"type"| SettingType["SettingType"]
  ROOT -->|"name"| string["string"]
  ROOT -->|"text"| string["string"]
  ROOT -->|"options"| DropdownOption["DropdownOption[]"]
  ROOT -->|"defaults"| string["string[]"]
  ROOT -->|"selection_text"| string["string"]
```

