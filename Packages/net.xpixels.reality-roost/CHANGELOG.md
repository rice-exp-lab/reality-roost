## Reality Roost Changelog


#### [0.8.0] - 12/23/2026

##### Changed

- Reorganized the SDK folder structure.
- Consolidated runtime assembly definitions into `RealityRoost.Runtime`.
- Updated script namespaces to `RealityRoost.Runtime`.
- Renamed the `RR-Host` build profile to Reality Roost.
- Updated shader and material paths to match the new folder structure.
- Standardized SDK typography using the `Inter-Regular SDF` font asset.
- Reorganized and reduced SDK dependencies.

##### Added

- XR Device Simulator support in the sample setup.
- Materials for the controllers.

##### Removed

- Legacy Roost Rig prefab and unused hand menu presets.
- Unused haptic scripts and extOSC dependencies.
- Unused VIVE tracker offsets and input action references.
- Unused fonts, materials, shaders, and UI assets.

##### Fixed

- Incorrect avatar prefab reference in Roost Network Manager.
- External asset references in Roost Origin, Scene Slot, and Networked Button.

##### Breaking Changes

- Existing scripts referencing `RealityRoost.Shared`, `RealityRoost.Host`, or `RealityRoost.Client` must be updated to the new runtime namespaces.
- Custom assembly definitions referencing previous runtime assemblies must be updated to reference `RealityRoost.Runtime`.

#### [0.7.2] - 12/22/2026

##### Changed

- Renamed the `RR-Host` build profile to Reality Roost and updated script paths.
- Removed compatibility code for the previously supported SDK version.

##### Added

- The EXP LAB logo as the Reality Roost build profile's default icon.

##### Removed

- `RR-Client` build profile.
- `README.md`.
- The previous default build profile icon.

#### [0.7.1] - 12/22/2026

##### Added

- Links to the changelog and SDK documentation.

#### [0.7.0] - 12/21/2026

##### Changed

- Upgraded the project from `6000.0.60f1` to `6000.7.1f1`.

#### [0.6.0] - 10/30/2026

##### Added

- Created prefabs for multiplayer buttons and grabbable objects.

To use, add the prefabs to your scene and configure their actions in the Inspector.

###### Networked Button prefab

- A button users can push with their hand or controller.
- Can be configured to work once or be pressed repeatedly.
- Actions can be assigned in the Inspector:
  - **Select** runs when the user first touches the button.
  - **Deselect** runs when the user removes their hand.
  - **Activate** runs when the button is fully pushed down.

###### Networked Grabbable prefab

- An object users can pick up, move, and release.
- Other players can see the object moving.
- Actions can be assigned when the object is grabbed, released, or activated using the controllerâ€™s Activate input.
