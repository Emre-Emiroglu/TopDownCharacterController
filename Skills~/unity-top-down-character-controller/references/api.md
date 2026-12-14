# TopDownCharacterController API reference

Package: `com.emreemiroglu.topdowncharactercontroller` · Assembly: `TopDownCharacterController.Runtime`
(auto-referenced; references `ModelViewMediatorController.Runtime` and `Unity.InputSystem`) ·
Root namespace: `TopDownCharacterController.Runtime` · Dependencies: `com.unity.inputsystem` 1.19.0,
`com.emreemiroglu.modelviewmediatorcontroller` 1.0.0+ (install from git URL first).

## Contents
- [Namespaces](#namespaces)
- [TopDownCharacterManager](#topdowncharactermanager)
- [TopDownCharacterSettings](#topdowncharactersettings)
- [Recommended starting values](#recommended-starting-values)
- [TopDownCharacterModel](#topdowncharactermodel)
- [TopDownCharacterView](#topdowncharacterview)
- [TopDownCharacterMediator](#topdowncharactermediator)
- [Input controllers](#input-controllers)
- [Movement controllers](#movement-controllers)
- [Rotation controllers](#rotation-controllers)
- [Enums](#enums)
- [Per-frame pipeline and lifecycle](#per-frame-pipeline-and-lifecycle)
- [Valid input and rotation combinations](#valid-input-and-rotation-combinations)
- [Extending without editing the package](#extending-without-editing-the-package)
- [Testing](#testing)

## Namespaces

| Namespace | Types |
|---|---|
| `TopDownCharacterController.Runtime.Managers` | `TopDownCharacterManager` |
| `TopDownCharacterController.Runtime.Data` | `TopDownCharacterSettings` |
| `TopDownCharacterController.Runtime.Models` | `TopDownCharacterModel` |
| `TopDownCharacterController.Runtime.Views` | `TopDownCharacterView`, `TopDownCharacterMediator` |
| `TopDownCharacterController.Runtime.Controllers.Input` | `InputController`, `PcInputController`, `ConsoleInputController`, `MobileInputController` |
| `TopDownCharacterController.Runtime.Controllers.Movement` | `MovementController`, `TransformMovementController`, `PhysicMovementController`, `CharacterControllerMovementController` |
| `TopDownCharacterController.Runtime.Controllers.Rotation` | `RotationController`, `DirectionBasedRotationController`, `MouseBasedRotationController`, `JoystickBasedRotationController` |
| `TopDownCharacterController.Runtime.Enums` | `InputType`, `MovementType`, `RotationType`, `InputStateType`, `TransformMovementMethod`, `PhysicMovementMethod`, `CharacterControllerMovementMethod`, `RotationMethod` |

`MovementType.Transform` and `MovementType.CharacterController` share their names with `UnityEngine`
types; always write them with the enum name (`MovementType.CharacterController`), never via `using static`.

## TopDownCharacterManager

`public sealed class TopDownCharacterManager : MonoBehaviour` — the built-in composition root.

| Serialized field (Inspector) | Type | Notes |
|---|---|---|
| `gameCamera` (*Game Camera*) | `Camera` | Only used by `MouseBased`; passed to `MouseBasedRotationController`. |
| `topDownCharacterSettings` (*Top Down Character Settings*) | `TopDownCharacterSettings` | Required. |
| `topDownCharacterView` (*Top Down Character View*) | `TopDownCharacterView` | Required. Usually on the same GameObject. |

No public members, no getters — other scripts cannot reach the model, mediator or controllers.

| Unity message | What happens |
|---|---|
| `Awake` | Creates `TopDownCharacterModel(settings)`; picks the input controller by `InputType`, the movement controller by `MovementType`, the rotation controller by `RotationType` (each `switch` throws `ArgumentOutOfRangeException` "Unsupported InputType/MovementType/RotationType…" for an undefined value); creates `TopDownCharacterMediator`. Settings null → `NullReferenceException` here and the manager stays inert (no mediator). |
| `Start` | `mediator?.Initialize()` → `SetSubscriptions(true)` → input actions enabled. |
| `Update` | `mediator?.Tick()`. |
| `OnDestroy` | `mediator?.Dispose()` → input actions disabled. |

Notes:
- There is no `OnEnable`/`OnDisable` handling: disabling the component stops `Update` (no input polling,
  no movement, no rotation) but the actions stay enabled; a Rigidbody keeps its velocity.
- Settings are read once in `Awake`. Changing `InputType`/`MovementType`/`RotationType` at runtime has
  no effect on the built controllers; numeric values (speed, smoothing, thresholds) are read every frame,
  so tweaking the asset in Play Mode changes them live (and in the Editor the change stays in the asset).
- `AddComponent<TopDownCharacterManager>()` at runtime runs `Awake` immediately with empty fields →
  `NullReferenceException`. Instantiate a prefab that already has the fields assigned, or use a custom
  root.
- A prefab cannot reference a scene camera, so a spawned `MouseBased` character needs a custom root.

## TopDownCharacterSettings

`public class TopDownCharacterSettings : ScriptableObject`,
`[CreateAssetMenu(fileName = "TopDownCharacterSettings", menuName = "TopDownCharacterController/TopDownCharacterSettings")]`.
All fields are `[SerializeField] private` with read-only getters (no setters — tests use reflection).

| Getter | Field | Type / range | Default | Used by |
|---|---|---|---|---|
| `MoveAction` | `moveAction` | `InputAction` | empty action | Passed to input controller constructors; **replaced** by all built-in input controllers. |
| `LookAction` | `lookAction` | `InputAction` | empty action | Same as above. |
| `InputType` | `inputType` | `InputType` | `PC` | Manager (`Awake`). |
| `MovementType` | `movementType` | `MovementType` | `Transform` | Manager (`Awake`). |
| `MinimumMovementMagnitude` | `minimumMovementMagnitude` | `float` `[0, 1]` | `0` | `TransformMovementController` only: input `sqrMagnitude` below it → target velocity zero. |
| `MovementSpeed` | `movementSpeed` | `float` `[0, 128]` | `0` | All movement controllers (see each backend for the unit). |
| `MovementSmoothTime` | `movementSmoothTime` | `float` `[0, 20]` | `0` | `ResolveVector3` (all backends). |
| `UseUnscaledDeltaTimeOnMovement` | `useUnscaledDeltaTimeOnMovement` | `bool` | `false` | `MovementController.GetTimeFactor/GetFixedTimeFactor`. |
| `TransformMovementMethod` | `transformMovementMethod` | `TransformMovementMethod` | `Direct` | `ResolveVector3` — the smoothing of **every** backend, not only `Transform`. |
| `PhysicMovementMethod` | `physicMovementMethod` | `PhysicMovementMethod` | `SetVelocity` | `PhysicMovementController`. |
| `PhysicMovementForceMode` | `physicMovementForceMode` | `ForceMode` | `Force` | `AddForce` / `AddRelativeForce`. |
| `CharacterControllerMovementMethod` | `characterControllerMovementMethod` | `CharacterControllerMovementMethod` | `Move` | `CharacterControllerMovementController`. |
| `RotationType` | `rotationType` | `RotationType` | `DirectionBased` | Manager (`Awake`) and mediator (`Tick`, every frame). |
| `RotationMethod` | `rotationMethod` | `RotationMethod` | `Lerp` | All rotation controllers. |
| `MinimumRotationMagnitude` | `minimumRotationMagnitude` | `float` `[0, 1]` | `0` | Rotation skipped when the look vector's `sqrMagnitude` is below it (for `MouseBased`: the squared world distance cursor ↔ character). |
| `RotationSpeed` | `rotationSpeed` | `float` `[0, 1080]` | `0` | `ApplyRotationAlgorithm`. |
| `UseUnscaledDeltaTimeOnRotation` | `useUnscaledDeltaTimeOnRotation` | `bool` | `false` | `RotationController.GetTimeFactor`. |

Inspector headers: *Input Settings*, *Movement Settings*, *Transform Movement Settings*,
*Physic Movement Settings*, *Character Controller Movement Settings*, *Rotation Settings*.

## Recommended starting values

A new asset has every number at `0` and does nothing. Good first values:

| Field | Value | Why |
|---|---|---|
| Movement Speed | `5` (`Transform` / `CharacterController`) | metres per second |
| Minimum Movement Magnitude | `0.01` | ignore stick drift (sqrMagnitude) |
| Transform Movement Method + Movement Smooth Time | `Direct` (any), or `Lerp` + `12`, or `SmoothDamp` + `0.1`, or `MoveTowards` + `40` | see the semantics below |
| Rotation Method + Rotation Speed | `Slerp` + `15`, or `RotateTowards` + `720` | |
| Minimum Rotation Magnitude | `0.01` | avoids `Look rotation viewing vector is zero` |
| Character Controller Movement Method | `Move` | gravity with ground snapping |

`MovementSmoothTime` per method (in `MovementController.ResolveVector3(current, target, dt)`):

| `TransformMovementMethod` | Formula | Meaning of `MovementSmoothTime` |
|---|---|---|
| `Direct` | `target` | unused |
| `Lerp` | `Vector3.Lerp(current, target, smoothTime * dt)` | rate per second; `0` → never moves; `≥ 1/dt` → instant |
| `SmoothDamp` | `Vector3.SmoothDamp(current, target, ref _smoothDampRef, smoothTime, Mathf.Infinity, dt)` | seconds to (approximately) reach the target |
| `MoveTowards` | `Vector3.MoveTowards(current, target, smoothTime * dt)` | maximum change of velocity per second; `0` → never moves |

`RotationSpeed` per method (in `RotationController.ApplyRotationAlgorithm`):
`Lerp` → `Quaternion.Lerp(from, to, speed * dt)`, `Slerp` → `Quaternion.Slerp(from, to, speed * dt)`
(rate per second, `t` clamped to 1), `RotateTowards` → `Quaternion.RotateTowards(from, to, speed * dt)`
(degrees per second).

## TopDownCharacterModel

`public sealed class TopDownCharacterModel : Model<TopDownCharacterSettings>`

| Member | Behaviour |
|---|---|
| `TopDownCharacterModel(TopDownCharacterSettings settings)` | Stores the settings (no null check). |
| `TopDownCharacterSettings Settings { get; }` | From MVMC `Model<TSettings>`. |
| `Vector2 MoveInput { get; private set; }` | Last move vector (`x` → world X, `y` → world Z). |
| `Vector2 LookInput { get; private set; }` | Last look vector: `MoveInput` for `DirectionBased`, otherwise the input controller's `LookInput` (mouse **pixels** on PC, stick -1..1 on gamepad). |
| `void SetMoveInput(Vector2 input)` / `void SetLookInput(Vector2 input)` | Overwrite the values. The mediator calls both each `Tick()`, so values set from outside are overwritten next frame unless you write them after `Tick()` or in a custom pipeline. |
| `LoadData()` / `SaveData()` | Empty. Nothing is persisted. |

## TopDownCharacterView

`public class TopDownCharacterView : View` (not sealed — subclass it to add e.g. an `Animator` reference).

| Member | Behaviour |
|---|---|
| `[CanBeNull] Rigidbody Rb` | Field `rb` (*Rb*). Required by `PhysicMovementController`. |
| `[CanBeNull] CharacterController CharacterController` | Field `characterController` (*Character Controller*). Required by `CharacterControllerMovementController`. |
| `Show()` / `Hide()` | From MVMC `View`: `gameObject.SetActive(true/false)`. Hiding stops the manager too if it is on the same GameObject. |

`View.transform` is the transform that is moved (`Transform` backend) and rotated (all rotation
controllers). Put the view on the character root, not on the visual child.

## TopDownCharacterMediator

`public sealed class TopDownCharacterMediator : Mediator<TopDownCharacterModel, TopDownCharacterSettings, TopDownCharacterView>`

| Member | Behaviour |
|---|---|
| `TopDownCharacterMediator(model, view, InputController, MovementController, RotationController)` | Stores the three controllers. No null checks. |
| `Initialize()` / `Dispose()` | From MVMC: `SetSubscriptions(true/false)`. No double-call guard (harmless here: enabling an enabled action is a no-op). Does **not** implement `System.IDisposable`. |
| `SetSubscriptions(bool isSubscribed)` | `inputController.Execute(isSubscribed ? InputStateType.OnEnable : InputStateType.OnDisable)`. |
| `Tick()` | `input.Execute(OnUpdate)`; `Model.SetMoveInput(input.MoveInput)`; `Model.SetLookInput(Settings.RotationType == DirectionBased ? input.MoveInput : input.LookInput)`; `movement.Execute()`; `rotation.Execute()`. |

Notes:
- `Tick()` must be called once per frame from `Update` (the controllers use `Time.deltaTime`).
- Because it is sealed, add VContainer interfaces with a small wrapper (`IStartable, ITickable, IDisposable`)
  that forwards to the mediator; see `examples.md#9-vcontainer-wiring`.
- `RotationType` is read every `Tick()`, but the rotation controller instance does not change.

## Input controllers

`public abstract class InputController : Controller<TopDownCharacterModel, TopDownCharacterSettings, TopDownCharacterView>`

| Member | Behaviour |
|---|---|
| `protected InputController(model, view, InputAction moveAction, InputAction lookAction)` | Stores both actions in the protected fields. |
| `protected InputAction MoveAction`, `protected InputAction LookAction` | Fields (not properties). Subclasses may replace them in their constructor. |
| `Vector2 MoveInput { get; private set; }`, `Vector2 LookInput { get; private set; }` | Values read on the last `OnUpdate`. |
| `Execute(params object[] parameters)` | `parameters[0]` must be an `InputStateType`: `OnEnable` → `MoveAction.Enable(); LookAction.Enable()`, `OnDisable` → `Disable()` both, `OnUpdate` → `ReadValue<Vector2>()` both. Not an `InputStateType` (or `null`) → `ArgumentException("Expected InputStateType but received {type or null}.", "parameters")`. Empty → `IndexOutOfRangeException`. Undefined enum value → `ArgumentOutOfRangeException`. |

`Execute` is not virtual-split: to change what is read, replace the actions in the constructor (or
override `Execute` completely and call `base.Execute(parameters)` for the lifecycle part).
The actions are never `Dispose()`d; a custom root that creates many characters over time may dispose
its own actions after `Dispose()`.

| Class | Sealed | Bindings created in the constructor (constructor action parameters are ignored) |
|---|---|---|
| `PcInputController` | yes | Move: two `2DVector` composites (`<Keyboard>/w,s,a,d` and `<Keyboard>/upArrow,downArrow,leftArrow,rightArrow`). Look: `<Mouse>/position` (pixels). |
| `ConsoleInputController` | **no** | Move: `<Gamepad>/leftStick`. Look: `<Gamepad>/rightStick`. |
| `MobileInputController` | yes, derives from `ConsoleInputController` | Same as console. `OnScreenStick` components whose *Control Path* is `<Gamepad>/leftStick` / `<Gamepad>/rightStick` create a virtual gamepad that feeds them (needs an `EventSystem` with `InputSystemUIInputModule`). |

Keyboard composites give normalized diagonals (`2DVector` default mode); all actions bind to every
matching device.

## Movement controllers

`public abstract class MovementController : Controller<TopDownCharacterModel, TopDownCharacterSettings, TopDownCharacterView>`

| Protected member | Behaviour |
|---|---|
| `MovementController(model, view)` | Constructor. |
| `float GetTimeFactor()` | `UseUnscaledDeltaTimeOnMovement ? Time.unscaledDeltaTime : Time.deltaTime`. |
| `float GetFixedTimeFactor()` | `UseUnscaledDeltaTimeOnMovement ? Time.fixedUnscaledDeltaTime : Time.fixedDeltaTime`. |
| `Vector3 ResolveVector3(Vector3 current, Vector3 target, float timeFactor)` | Smoothing by `Settings.TransformMovementMethod` (table above). One shared `_smoothDampRef` per controller instance — call it for one smoothed vector only. |

### TransformMovementController (sealed)
```
target = input.sqrMagnitude >= MinimumMovementMagnitude ? (x, 0, y) * MovementSpeed : zero
_currentVelocity = ResolveVector3(_currentVelocity, target, deltaTime)
if (_currentVelocity.sqrMagnitude < Mathf.Epsilon) return
View.transform.position += _currentVelocity * deltaTime
```
No collisions, no gravity; Y never changes.

### CharacterControllerMovementController (sealed)
- Returns silently if `View.CharacterController` is null/destroyed.
- `_currentHorizontal = ResolveVector3(_currentHorizontal, (x, 0, y) * MovementSpeed, deltaTime)`
  (no `MinimumMovementMagnitude` check).
- `Move`: if `isGrounded && _verticalVelocity < 0` → `_verticalVelocity = -2`; then
  `_verticalVelocity += Physics.gravity.y * deltaTime`; `Move((h.x, _verticalVelocity, h.z) * deltaTime)`.
  No jump support (write a custom controller for jumps).
- `SimpleMove`: `SimpleMove((h.x, 0, h.z))` (speed in m/s; Unity applies gravity, ignores Y).
- Undefined method → `ArgumentOutOfRangeException` "Unsupported CharacterControllerMovementMethod…".

### PhysicMovementController (sealed)
Returns silently if `View.Rb` is null. `dt = GetFixedTimeFactor()` although it runs from `Update`.
`direction = (x, 0, y)` (no `MinimumMovementMagnitude` check).

| Method | Code | Consequence |
|---|---|---|
| `SetVelocity` | `target = direction * (MovementSpeed * dt)`; `resolved = ResolveVector3(current XZ velocity, target, dt)`; `linearVelocity = (resolved.x, linearVelocity.y, resolved.z)` | Velocity is `MovementSpeed × fixedDeltaTime` m/s (speed 10 → 0.2 m/s at 50 Hz). Keeps gravity on Y. |
| `AddForce` | `_currentApplied = ResolveVector3(_currentApplied, direction * MovementSpeed, dt)`; `AddForce(_currentApplied, ForceMode)` | Called every rendered frame → force accumulates per frame (frame-rate dependent). |
| `AddRelativeForce` | Same with `AddRelativeForce` (local space — rotates with the character). | Same. |
| `MovePosition` | `_currentApplied = ResolveVector3(_currentApplied, direction * (MovementSpeed * dt), dt)`; `MovePosition(rb.position + _currentApplied)` | Moves `MovementSpeed × fixedDeltaTime` per rendered frame (frame-rate dependent). Intended for kinematic bodies. |

Undefined method → `ArgumentOutOfRangeException` "Unsupported PhysicMovementMethod…".
Freeze Rigidbody rotation (X, Y, Z) so physics does not fight the rotation controller, and set
*Interpolate* for smooth visuals.

## Rotation controllers

`public abstract class RotationController : Controller<TopDownCharacterModel, TopDownCharacterSettings, TopDownCharacterView>`

| Protected member | Behaviour |
|---|---|
| `RotationController(model, view)` | Constructor. |
| `float GetTimeFactor()` | `UseUnscaledDeltaTimeOnRotation ? Time.unscaledDeltaTime : Time.deltaTime`. |
| `static Quaternion ApplyRotationAlgorithm(Quaternion from, Quaternion to, RotationMethod algorithm, float speed, float timeFactor)` | `Lerp`/`Slerp`/`RotateTowards` as above; undefined value → `to`. |

| Class | Sealed | Behaviour |
|---|---|---|
| `DirectionBasedRotationController` | **no** | `look = Model.LookInput`; `if (look.sqrMagnitude < MinimumRotationMagnitude) return;` `target = LookRotation((look.x, 0, look.y))`; rotate `View.transform`. With threshold `0` and zero input → `LookRotation(zero)` logs `Look rotation viewing vector is zero` and returns identity. |
| `JoystickBasedRotationController` | yes, derives from `DirectionBasedRotationController` | Identical code; used for `RotationType.JoystickDelta` (the mediator feeds the right stick). |
| `MouseBasedRotationController(model, view, Camera gameCamera)` | yes | `ray = gameCamera.ScreenPointToRay((look.x, look.y, 0))`; plane through the character with normal `Vector3.up`; no hit (camera looking parallel to / away from the plane) → return; `dir = hit - position`, `dir.y = 0`; `dir.sqrMagnitude < MinimumRotationMagnitude` → return; rotate. Null camera → exception every frame. Works with orthographic and perspective cameras. |

## Enums

| Enum | Values |
|---|---|
| `InputType` | `PC`, `Console`, `Mobile` |
| `MovementType` | `Transform`, `Physic`, `CharacterController` |
| `RotationType` | `DirectionBased`, `MouseBased`, `JoystickDelta` |
| `InputStateType` | `OnEnable`, `OnDisable`, `OnUpdate` |
| `TransformMovementMethod` | `Direct`, `Lerp`, `SmoothDamp`, `MoveTowards` |
| `PhysicMovementMethod` | `SetVelocity`, `AddForce`, `AddRelativeForce`, `MovePosition` |
| `CharacterControllerMovementMethod` | `Move`, `SimpleMove` |
| `RotationMethod` | `Lerp`, `Slerp`, `RotateTowards` |

## Per-frame pipeline and lifecycle

```
Awake:     model = new TopDownCharacterModel(settings)
           input/movement/rotation = by InputType / MovementType / RotationType
           mediator = new TopDownCharacterMediator(model, view, input, movement, rotation)
Start:     mediator.Initialize()  → input.Execute(OnEnable)
Update:    mediator.Tick()        → input.Execute(OnUpdate) → model.Set… → movement.Execute() → rotation.Execute()
OnDestroy: mediator.Dispose()     → input.Execute(OnDisable)
```

A custom root should keep the same order and pair `Initialize`/`Dispose` (`Start`/`OnDestroy` or
`OnEnable`/`OnDisable`). Pausing = stop calling `Tick()` (plus zeroing a Rigidbody's velocity).

## Valid input and rotation combinations

| | `DirectionBased` | `MouseBased` | `JoystickDelta` |
|---|---|---|---|
| `PC` | ✔ faces walking direction | ✔ faces the cursor (needs camera) | ✘ mouse pixels used as a direction |
| `Console` | ✔ | ✘ stick values used as pixels | ✔ faces the right stick |
| `Mobile` | ✔ | ✘ | ✔ faces the right on-screen stick |

## Extending without editing the package

- **Custom input** — derive from `InputController` (or `ConsoleInputController`), assign `MoveAction` /
  `LookAction` in the constructor (or keep the ones passed in, e.g. the settings' actions or
  `InputActionReference.action`). `templates/InputController.cs.txt`.
- **Custom movement** — derive from `MovementController`, use `GetTimeFactor()` and `ResolveVector3`.
  Camera-relative movement, dash, jump. `templates/MovementController.cs.txt`.
- **Custom rotation** — derive from `RotationController` (or `DirectionBasedRotationController`), use
  `ApplyRotationAlgorithm`. Auto-aim, lock-on. `templates/RotationController.cs.txt`.
- **Custom root** — a `MonoBehaviour` that builds model, controllers and mediator like the manager and
  exposes what the game needs (model, pause, camera at runtime). `templates/CharacterInstaller.cs.txt`.
- **Extra view references** — subclass `TopDownCharacterView` (it is not sealed) and use the subclass in
  your root and controllers (the mediator and built-in controllers accept it as `TopDownCharacterView`).

## Testing

- Play Mode tests; derive from `InputTestFixture` (`UnityEngine.InputSystem` test framework). Its
  `Setup`/`TearDown` isolate the input system; add devices with `InputSystem.AddDevice<Gamepad>()` /
  `<Keyboard>()` and drive them with `Set(gamepad.leftStick, new Vector2(1f, 0f))`, `Press(keyboard.wKey)`.
  Like the package's tests, `yield return null` after changing a device, then call `Tick()`.
- Settings: `ScriptableObject.CreateInstance<TopDownCharacterSettings>()` and set private fields by
  reflection (names in the settings table, e.g. `"movementSpeed"`); destroy it in `[TearDown]`.
- Views: create the GameObject inactive, add `TopDownCharacterView` (+ `Rigidbody`/`CharacterController`
  set into `rb`/`characterController` by reflection), then activate.
- Manager: add it to an **inactive** GameObject, set `topDownCharacterSettings`, `topDownCharacterView`,
  `gameCamera` by reflection, then `SetActive(true)` (so `Awake` sees the fields).
- Test asmdef references: `TopDownCharacterController.Runtime`, `ModelViewMediatorController.Runtime`,
  `Unity.InputSystem`, `Unity.InputSystem.TestFramework`, `UnityEngine.TestRunner`,
  `UnityEditor.TestRunner`; `overrideReferences: true` + `nunit.framework.dll`;
  `defineConstraints: ["UNITY_INCLUDE_TESTS"]`.
- Running the package's own tests: add `"testables": ["com.emreemiroglu.topdowncharactercontroller"]`
  to `Packages/manifest.json`.
