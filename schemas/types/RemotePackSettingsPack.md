# RemotePackSettingsPack

`struct`

```mermaid
flowchart LR
  ROOT(["RemotePackSettingsPack"])
  ROOT -->|"PackId"| mce__UUID["mce__UUID"]
  ROOT -->|"PackVersion"| SemVersion["SemVersion"]
  ROOT -->|"ContentId"| string["string"]
  ROOT -->|"Name"| string["string"]
  ROOT -->|"Description"| string["string"]
  ROOT -->|"IsMarketplaceItem"| boolean["boolean"]
  ROOT -->|"IsPlatformLocked"| boolean["boolean"]
  ROOT -->|"IsAddon"| boolean["boolean"]
  ROOT -->|"SettingsDef"| LabelSetting___SliderSetting___ToggleSetting___DropdownSetting___MultiSelectSetting["LabelSetting | SliderSetting | ToggleSetting | DropdownSetting | MultiSelectSetting[]"]
  ROOT -->|"SettingsValues"| object["object"]
  ROOT -->|"LocalizationKeys"| RemotePackSettingsLocalization["RemotePackSettingsLocalization[]"]
```

