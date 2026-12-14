# Templates

Starting points for extending TopDownCharacterController without editing the package. Replace the
placeholders, rename each file to `{ClassName}.cs` (e.g. `MovementController.cs.txt` →
`CameraRelativeMovementController.cs`) and move it to the project's folder and namespace.

| Placeholder | Meaning | Example |
|---|---|---|
| `__NAMESPACE__` | The project's namespace (match neighbouring files) | `MyGame.Runtime.Player` |
| `__FEATURE__` | Character name, PascalCase | `Player` |
| `__INPUT__` | Input controller name, PascalCase | `Rebindable` |
| `__MOVEMENT__` | Movement controller name, PascalCase | `CameraRelative` |
| `__ROTATION__` | Rotation controller name, PascalCase | `AutoAim` |

| File | Becomes | Notes |
|---|---|---|
| `CharacterInstaller.cs.txt` | `{Feature}Installer` (`MonoBehaviour`) | Replaces `TopDownCharacterManager`: camera from `Camera.main`, `Model` getter, `SetControlEnabled(bool)`, custom controllers in the `Create…` methods |
| `InputController.cs.txt` | `{Input}InputController : InputController` | Uses the actions passed in (settings asset or `InputActionReference`), default bindings otherwise |
| `MovementController.cs.txt` | `{Movement}MovementController : MovementController` | Uses `GetTimeFactor()` + `ResolveVector3` like the built-in backends |
| `RotationController.cs.txt` | `{Rotation}RotationController : RotationController` | Uses `ApplyRotationAlgorithm`; guards against zero directions |

Custom controllers are only used by a custom root (the manager can't build them): return them from the
installer's `CreateInputController` / `CreateMovementController` / `CreateRotationController`.
Use either the installer or a `TopDownCharacterManager` on a character, never both.

Remember to tell the user the editor steps: add `TopDownCharacterView` (and assign `Rb` / `Character
Controller` if used) and the installer to the character root, assign the settings asset (with non-zero
speeds) and the view, and keep a camera tagged `MainCamera` in the scene for `MouseBased` rotation.
