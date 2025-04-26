> Defines the work context. This tool allows you to select the current asset, assembly, or shot, specify whether you're working on an individual model or a larger composition, and import existing assets already linked to this context.

### Parameters:
|||
|:--------------------|:----------------------------------------------------------------------------------------------------------------| 
| **Select Context**  | Selects or creates a context (asset or render). This parameter is crucial for defining the work environment specific to an asset or render.<br>**Possible Values:** Asset, Render |
| **Toggle Thumbnail**| Displays or creates a thumbnail next to the node. This parameter allows you to quickly visualize a representation of the selected asset or render.<br>**Possible Values:** Enabled, Disabled |
| **Version**         | Specifies the asset version. This parameter helps manage different versions of the same asset, making it easier to track modifications and updates.<br>**Possible Values:** Version number (e.g., 1.0, 1.1, 2.0, etc.) |
| **Layer Break**     | Determines whether to retrieve the USD assets from the parents. This parameter controls the import of linked assets, which can be useful for managing dependencies between assets.<br>**Possible Values:** Yes, No |
