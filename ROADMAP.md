# TopDownCharacterController Roadmap

Planned work after **1.1.0**. Items are grouped by target version; minor versions (1.x) stay
backward compatible, breaking changes wait for 2.0. Order inside a group is the suggested priority.

## 1.2.0 — Physics and robustness

- Run the Rigidbody backend from `FixedUpdate` (a `FixedTick()` on the mediator called by the manager) so `AddForce`, `AddRelativeForce` and `MovePosition` no longer depend on the frame rate.
- Opt-in fix for `SetVelocity` so `Movement Speed` is a velocity in metres per second (today it is multiplied by `Time.fixedDeltaTime`), keeping the current behaviour as the default for existing projects.
- Sensible defaults in a new `TopDownCharacterSettings` asset (non-zero speeds and thresholds) and `OnValidate` warnings for combinations that do not work together (e.g. `PC` + `JoystickDelta`, `Mobile` + `MouseBased`, missing camera for `MouseBased`).
- Clear error messages instead of `NullReferenceException` when the settings, view, camera, Rigidbody or CharacterController reference is missing.

## 1.3.0 — Extensibility

- Public access to the model (`TopDownCharacterManager.Model`) and a way to pause / resume control without disabling the component.
- Let the manager use custom controllers (factory hooks or `[SerializeReference]` strategies) instead of only the built-in enum values.
- Optional camera-relative movement for rotated (isometric) cameras.
- Built-in input controllers that use the settings asset's `Move Action` / `Look Action` (rebinding support) and dispose their actions on `Dispose()`.

## 1.4.0 — Gameplay features

- Dash and jump hooks for the CharacterController backend.
- Animator bridge component (speed and direction parameters).
- Per-device input for local multiplayer (`PlayerInput` / `InputUser` integration).

## 2.0.0 — Breaking changes (only when needed)

- Rename `TransformMovementMethod` to a backend-neutral name (it already drives every backend) and split `Movement Smooth Time` into clearly named values per smoothing method.

## Ongoing

- Keep the AI agent skill (`Skills~/unity-top-down-character-controller`) in sync with every API change.
- Add evaluation prompts for the skill (PC twin-stick setup, mobile sticks, spawned player with a custom root, camera-relative movement, troubleshooting a character that does not move) and check them on each release.
- Continuous integration running the Play Mode tests (e.g. GameCI).
