# PackManifestDocument

`struct`

```mermaid
flowchart LR
  ROOT(["PackManifestDocument"])
  ROOT -->|"format_version"| uint8["uint8"]
  ROOT -->|"header"| Header["Header"]
  ROOT -->|"modules"| Module["Module[]"]
  ROOT -->|"dependencies"| PackDependency___NativeModuleDependency["PackDependency | NativeModuleDependency[]"]
  ROOT -->|"settings"| LabelSetting___SliderSetting___ToggleSetting___DropdownSetting___MultiSelectSetting["LabelSetting | SliderSetting | ToggleSetting | DropdownSetting | MultiSelectSetting[]"]
  ROOT -->|"subpacks"| Subpack["Subpack[]"]
  ROOT -->|"capabilities"| string["string[]"]
  ROOT -->|"metadata"| Metadata["Metadata"]
  ROOT -->|"has_education_metadata"| boolean["boolean"]
```

