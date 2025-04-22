> **Group Sharp Edge** identifies and groups all sharp edges in a model, generating primitives to represent these edges. These primitives serve as guides for the PatchFace tool, helping to reconstruct faces with optimal topology.

---

### Parameters:

#### 1. **Min Edge Angle**
- **Description:** Sets the minimum angle for an edge to be considered sharp. Edges with angles greater than this value will be grouped as sharp.

#### 2. **Length**
- **Description:** Specifies the minimum length of an edge for it to be included in the sharp edge group. Only edges longer than this value are considered sharp.
