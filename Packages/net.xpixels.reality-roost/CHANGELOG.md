\# Changelog



\[0.7.2] - 12/22/2026



Build Profile Updates

\- Renamed 'RR-Host' build profile to 'Reality Roost'. Updated script paths.

\- Removed RR-Client build profile.

\- Removed README.md.

\- Added EXP LAB logo as Reality Roost build profile's default icon. Removed old icon.

\- Removed code from previous SDK supported version





\[0.7.1] - 12/22/2026



Added CHANGELOG, Documentation links to SDK.



\[0.7.0] - 12/21/2026



Upgraded the project from 6000.0.60f1 to 6000.7.1f1



\## \[0.6.0] - 10/30/2026



This update adds multiplayer buttons and grabbable objects. Add the prefabs to your scene and configure their actions in the Inspector.



\### Added



\#### Networked Button prefab

\- A button users can push with their hand or controller.

\- Can be configured to work once or be pressed repeatedly.

\- Actions can be assigned in the Inspector:

&#x20; - Select: runs when the user first touches the button.

&#x20; - Deselect: runs when the user removes their hand.

&#x20; - Activate: runs when the button is fully pushed down.



\#### Networked Grabbable prefab

\- An object users can pick up, move, and release.

\- Other players can see the object moving.

\- Actions can be assigned when the object is grabbed, released,

&#x20; or activated using the controller’s Activate input.

