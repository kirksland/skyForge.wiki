> Defines the work context. This tool allows you to select the current asset, assembly, or shot, specify whether you're working on an individual model or a larger composition, and import existing assets already linked to this context.

---

### Parameters:

#### 1. **Select Context**
- **Description:** Selects or creates a context (asset or render). This parameter is crucial for defining the work environment specific to an asset or render.
- **Possible Values:** Asset, Render

#### 2. **Toggle Thumbnail**
- **Description:** Displays or creates a thumbnail next to the node. This parameter allows you to quickly visualize a representation of the selected asset or render.
- **Possible Values:** Enabled, Disabled

#### 3. **Version**
- **Description:** Specifies the asset version. This parameter helps manage different versions of the same asset, making it easier to track modifications and updates.
- **Possible Values:** Version number (e.g., 1.0, 1.1, 2.0, etc.)

#### 4. **Layer Break**
- **Description:** Determines whether to retrieve the USD assets from the parents. This parameter controls the import of linked assets, which can be useful for managing dependencies between assets.
- **Possible Values:** Yes, No
