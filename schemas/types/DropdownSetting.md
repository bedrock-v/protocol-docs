# DropdownSetting

`struct`

```mermaid
flowchart LR
  ROOT(["DropdownSetting"])
  ROOT -->|"type"| SettingType["SettingType"]
  ROOT -->|"name"| string["string"]
  ROOT -->|"text"| string["string"]
  ROOT -->|"options"| DropdownOption["DropdownOption[]"]
  ROOT -->|"default"| string["string"]
```

