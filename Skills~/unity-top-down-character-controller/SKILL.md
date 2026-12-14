---
name: unity-top-down-character-controller
description: Set up, tune, extend and debug player movement in a Unity project that uses the TopDownCharacterController package (com.emreemiroglu.topdowncharactercontroller), a top-down character controller built on ModelViewMediatorController (MVMC) and the Unity Input System. Use whenever the user wants a top-down / isometric / twin-stick player that moves with WASD, arrow keys, a gamepad or on-screen mobile sticks, faces the mouse cursor, the movement direction or the right stick, wants to choose or tune Transform / Rigidbody (Physic) / CharacterController movement, smoothing (Lerp, SmoothDamp, MoveTowards) or rotation (Lerp, Slerp, RotateTowards), create or fill the TopDownCharacterSettings asset, spawn the player from a prefab, use camera-relative movement, custom input bindings, auto-aim or other custom controllers, drive an Animator from movement, pause the player, wire the stack with VContainer, or write tests for it. Also use when the character does not move or rotate, moves very slowly or at a frame-rate dependent speed, snaps back to facing forward with "Look rotation viewing vector is zero" logs, spins or faces a screen corner, ignores the settings' Move/Look actions, or throws UnassignedReferenceException / NullReferenceException in TopDownCharacterManager or MouseBasedRotationController, ArgumentException "Expected InputStateType but received ...", or "Package com.emreemiroglu.modelviewmediatorcontroller cannot be found", and when the code references TopDownCharacterManager, TopDownCharacterSettings, TopDownCharacterModel, TopDownCharacterView, TopDownCharacterMediator, InputController, PcInputController, ConsoleInputController, MobileInputController, MovementController, TransformMovementController, PhysicMovementController, CharacterControllerMovementController, RotationController, DirectionBasedRotationController, MouseBasedRotationController, JoystickBasedRotationController, InputType, MovementType, RotationType, InputStateType or the TopDownCharacterController.Runtime namespace.
---

# Unity TopDownCharacterController

TopDownCharacterController (`com.emreemiroglu.topdowncharactercontroller`, Unity 6000.3+) moves and
rotates a top-down character. It is built on the ModelViewMediatorController (MVMC) package and the
Unity Input System, and everything is chosen in **one `TopDownCharacterSettings` asset**:

| Setting | Options | Built class |
|---|---|---|
| `InputType` | `PC`, `Console`, `Mobile` | `PcInputController`, `ConsoleInputController`, `MobileInputController` |
| `MovementType` | `Transform`, `Physic`, `CharacterController` | `TransformMovementController`, `PhysicMovementController`, `CharacterControllerMovementController` |
| `RotationType` | `DirectionBased`, `MouseBased`, `JoystickDelta` | `DirectionBasedRotationController`, `MouseBasedRotationController`, `JoystickBasedRotationController` |

| Piece | Type | Responsibility |
|---|---|---|
| `TopDownCharacterManager` | `sealed MonoBehaviour` | Composition root: builds everything in `Awake`, `Initialize` in `Start`, `Tick` in `Update`, `Dispose` in `OnDestroy` |
| `TopDownCharacterSettings` | `ScriptableObject` | All configuration (*Assets → Create → TopDownCharacterController → TopDownCharacterSettings*) |
| `TopDownCharacterModel` | `Model<TopDownCharacterSettings>` | `MoveInput` / `LookInput` of the current frame |
| `TopDownCharacterView` | `View` (`MonoBehaviour`) | Optional `Rigidbody` / `CharacterController` references; its `transform` is what moves |
| `TopDownCharacterMediator` | `sealed Mediator<…>` | `SetSubscriptions` enables/disables input; `Tick()` = input → model → movement → rotation |
| `InputController` / `MovementController` / `RotationController` | abstract `Controller<…>` | Extension points (protected constructors and helpers) |

```
Manager.Update ─► Mediator.Tick()
   InputController.Execute(OnUpdate) ─► Model.SetMoveInput(move)
   Model.SetLookInput(RotationType == DirectionBased ? move : look)
   MovementController.Execute() ─► Transform / Rigidbody / CharacterController
   RotationController.Execute() ─► View.transform.rotation
```

Your job with this skill: set up the scene and settings correctly, pick a valid combination, tune the
values, and — when the built-in `TopDownCharacterManager` is not enough — write project-side
controllers and a composition root in the package's style.

## Hard rules

1. **Check installation and assembly references first.**
   - `Packages/manifest.json` must contain `com.emreemiroglu.topdowncharactercontroller`,
     **`com.emreemiroglu.modelviewmediatorcontroller`** and `com.unity.inputsystem` (or the
     `Assets/TopDownCharacterController/` + `Assets/ModelViewMediatorController/` folders when imported
     as `.unitypackage`s). MVMC is not on a registry: add it **first** via *Package Manager → Add package
     from git URL* → `https://github.com/Emre-Emiroglu/ModelViewMediatorController.git`, then
     `https://github.com/Emre-Emiroglu/TopDownCharacterController.git`. Otherwise UPM fails with
     `Package [com.emreemiroglu.modelviewmediatorcontroller@1.0.0] cannot be found`.
   - *Project Settings → Player → Active Input Handling* must be **Input System Package (New)** or
     **Both**; with *Input Manager (Old)* the actions never receive input (the character just stands).
   - The assembly `TopDownCharacterController.Runtime` is auto-referenced (`Assembly-CSharp` sees it).
     Code in its **own asmdef** must reference `TopDownCharacterController.Runtime`,
     `ModelViewMediatorController.Runtime` (needed as soon as you touch `Model`, `View`, `Settings`,
     `Execute` — otherwise `CS0012: The type 'Controller<,,>' is defined in an assembly that is not
     referenced`) and `Unity.InputSystem` (for `InputAction`).
   - Namespaces: `TopDownCharacterController.Runtime.{Managers, Data, Models, Views, Enums,
     Controllers.Input, Controllers.Movement, Controllers.Rotation}`.
2. **Never edit the package.** `TopDownCharacterManager` and the mediator are `sealed`, the manager's
   fields are private and it only knows the built-in enum values. For anything it cannot do (custom
   controllers, a camera found at runtime, access to the model, pausing), write a **project-side
   composition root** that builds the same stack (`templates/CharacterInstaller.cs.txt`) and derive
   from `InputController` / `MovementController` / `RotationController`.
3. **A new settings asset does nothing.** Every number defaults to `0`: `MovementSpeed = 0` → no
   movement, `RotationSpeed = 0` → no rotation, `MovementSmoothTime = 0` with `Lerp`/`MoveTowards`
   → no movement. Always give the user concrete values (see the table in
   `references/api.md#recommended-starting-values`). Set `MinimumRotationMagnitude` to at least
   `0.01`: with `0`, releasing the input calls `Quaternion.LookRotation(Vector3.zero)`, Unity logs
   `Look rotation viewing vector is zero` every frame and the character turns back to world forward.
4. **`MovementSmoothTime` means something different per method** (it is used by *all* movement
   backends through `TransformMovementMethod`, despite the name):
   `Direct` ignores it · `Lerp` → rate per second (higher = snappier, `10`–`15`) · `SmoothDamp` →
   seconds to reach the target (lower = snappier, `0.05`–`0.2`) · `MoveTowards` → max velocity change
   per second, i.e. acceleration (`20`–`60`). `RotationSpeed` likewise: `Lerp`/`Slerp` → rate per
   second (`10`–`20`), `RotateTowards` → degrees per second (`360`–`1080`).
5. **Only some input/rotation pairs make sense.** `LookInput` is the mouse position in **pixels** for
   `PC` and a stick vector in **-1..1** for `Console`/`Mobile`.
   - `PC` → `DirectionBased` or `MouseBased`. (`PC` + `JoystickDelta` faces a fixed up-right direction.)
   - `Console` / `Mobile` → `DirectionBased` or `JoystickDelta`. (`MouseBased` with a stick aims at the
     bottom-left screen corner.)
   - `MouseBased` needs the **`Game Camera`** field of the manager. A prefab cannot reference a scene
     camera → spawned characters need a custom composition root (`Camera.main`) or a scene object.
6. **Movement is in world axes, not camera-relative.** Input `x` → world `+X`, input `y` → world `+Z`.
   With a camera yawed (e.g. 45° isometric) "up" no longer goes up the screen: keep the camera's yaw at
   0 or write a camera-relative `MovementController` (`references/examples.md#4-spawned-player-with-a-custom-composition-root`).
7. **Know what each backend really does** (all run from `Update`, once per rendered frame):
   - `Transform`: `transform.position += velocity * dt`. No collisions. Only backend that honours
     `MinimumMovementMagnitude` (a **sqrMagnitude** threshold).
   - `CharacterController`: needs a `CharacterController` component **assigned to the view's field**
     (a component on the GameObject alone is not enough — the controller silently does nothing when
     the field is null). `Move` adds gravity itself; `SimpleMove` lets Unity apply gravity.
   - `Physic` (Rigidbody): also silently does nothing without the view's `Rb` field. It is called from
     `Update` but scales with `Time.fixedDeltaTime`: `SetVelocity` sets a velocity of
     `MovementSpeed × fixedDeltaTime` (speed `10` → `0.2` m/s at the default 0.02 s step; the field's
     range ends at 128), `MovePosition` moves `MovementSpeed × fixedDeltaTime` **per rendered frame**
     and `AddForce`/`AddRelativeForce` add force every frame (both frame-rate dependent). Prefer
     `CharacterController` or `Transform` for player characters; if a Rigidbody is required, use
     `SetVelocity` with a high speed and tell the user about the scaling.
   - Rotation writes `View.transform.rotation` directly. With a non-kinematic Rigidbody, freeze rotation
     X/Y/Z in its constraints so physics does not fight it.
8. **The settings' `Move Action` / `Look Action` are ignored by the built-in input controllers**: `Pc`,
   `Console` and `Mobile` controllers create their own actions with fixed bindings (WASD + arrows +
   mouse position; `<Gamepad>/leftStick` + `<Gamepad>/rightStick`). Custom bindings need a custom
   `InputController` and a custom composition root. Code-created actions listen to **all** devices
   (every connected gamepad drives the character).
9. **`InputController.Execute` needs exactly one `InputStateType` argument.** `Execute()` →
   `IndexOutOfRangeException`; any other value → `ArgumentException: Expected InputStateType but
   received String.` Movement and rotation controllers ignore their parameters (`Execute()`).
10. **Follow the package's code style** in code you write next to it: `sealed` classes,
    `#region Fields / ReadonlyFields / Getters / Properties / Constructor / Core / Executes` blocks,
    `[SerializeField] private` camelCase fields with read-only getters, `_camelCase` private fields,
    expression bodies for one-liners, XML `<summary>` on public members.

## Workflow

1. **Explore.** Check the manifest (rule 1), Active Input Handling, existing `TopDownCharacterSettings`
   assets (`grep -rl "TopDownCharacterSettings" Assets --include=*.asset`), existing managers in scenes
   or prefabs, the camera setup (yaw, orthographic or perspective) and the target platforms.
2. **Choose the combination** with the user's game in mind: input per platform, `CharacterController` +
   `Move` for most players (collisions + gravity), `Transform` for no-physics games, `Physic` only when
   needed; `MouseBased` for PC twin-stick, `DirectionBased` for "face where you walk", `JoystickDelta`
   for gamepad twin-stick. Check rule 5.
3. **No code needed?** Give the editor steps (`references/examples.md#1-pc-twin-stick-player-no-code`)
   and concrete settings values.
4. **Need code?** Start from `templates/` (placeholders in `templates/README.md`). Typical cases: a
   spawned prefab (camera at runtime), camera-relative movement, custom bindings / rebinding,
   auto-aim, animation or pause access to the model, VContainer. Check that files don't exist yet;
   never overwrite user code. Use **either** the manager **or** a custom root on a character, never
   both (two stacks would move it twice).
5. **Finish with the editor steps** for the user: components to add and assign (view fields, manager
   or installer fields, camera), the settings asset and its values, Rigidbody constraints / Character
   Controller size, OnScreenSticks for mobile.

Full examples (PC twin-stick, gamepad and mobile, per-platform prefabs, spawned player with a custom
root and camera-relative movement, Animator bridge, auto-aim, pause, VContainer, tests):
`references/examples.md`. Exact behaviour of every type and member: `references/api.md`.

## Quick reference

```csharp
using TopDownCharacterController.Runtime.Controllers.Input;
using TopDownCharacterController.Runtime.Controllers.Movement;
using TopDownCharacterController.Runtime.Controllers.Rotation;
using TopDownCharacterController.Runtime.Models;
using TopDownCharacterController.Runtime.Views;

// What TopDownCharacterManager does (build it yourself when you need more control):
TopDownCharacterModel model = new(settings);
InputController input = new PcInputController(model, view, settings.MoveAction, settings.LookAction);
MovementController movement = new CharacterControllerMovementController(model, view);
RotationController rotation = new MouseBasedRotationController(model, view, Camera.main);
TopDownCharacterMediator mediator = new(model, view, input, movement, rotation);

mediator.Initialize();   // Start / OnEnable  → enables the input actions
mediator.Tick();         // Update            → input → model → movement → rotation
mediator.Dispose();      // OnDestroy / OnDisable → disables the input actions

// Custom controllers derive from the abstract bases (protected constructors/helpers):
public sealed class MyMovementController : MovementController
{
    private Vector3 _velocity;
    public MyMovementController(TopDownCharacterModel model, TopDownCharacterView view) : base(model, view) { }
    public override void Execute(params object[] parameters)
    {
        Vector2 input = Model.MoveInput;
        Vector3 target = new Vector3(input.x, 0f, input.y) * Model.Settings.MovementSpeed;
        float dt = GetTimeFactor();                          // deltaTime or unscaledDeltaTime
        _velocity = ResolveVector3(_velocity, target, dt);   // Direct / Lerp / SmoothDamp / MoveTowards
        View.transform.position += _velocity * dt;
    }
}
```

## Troubleshooting

| Symptom | Cause → fix |
|---|---|
| Character doesn't move at all | `MovementSpeed` 0; `Lerp`/`MoveTowards` with `MovementSmoothTime` 0; Active Input Handling set to old Input Manager; view's `Rb` / `Character Controller` field empty for `Physic` / `CharacterController`; manager's `Top Down Character View` not assigned; game window not focused; `MinimumMovementMagnitude` too high (sqrMagnitude, keep ≤ `0.05`). |
| Character doesn't rotate | `RotationSpeed` 0; `MinimumRotationMagnitude` too high; wrong input/rotation pair (rule 5); `JoystickDelta` with `PC`. |
| `Look rotation viewing vector is zero` logged, character turns back to face +Z when input stops | `MinimumRotationMagnitude` is `0` → set `0.01`. |
| Faces a fixed direction / a screen corner | `PC` + `JoystickDelta` (mouse pixels used as a direction) or `Console`/`Mobile` + `MouseBased` (stick values used as pixels). |
| `UnassignedReferenceException: The variable gameCamera of TopDownCharacterManager has not been assigned` (Editor) / `NullReferenceException` in `MouseBasedRotationController.Execute` (player) | `MouseBased` without a camera on the manager. Assign it, or use a custom root with `Camera.main`. |
| `NullReferenceException` in `TopDownCharacterManager.ModelBindings` (Awake) | Settings asset not assigned, or the manager was added with `AddComponent` at runtime (Awake runs before anything can be assigned). Use a prefab with assigned fields or a custom root. |
| Rigidbody moves extremely slowly (`SetVelocity`) | Velocity is `MovementSpeed × fixedDeltaTime`; raise the speed (and see rule 7) or switch to `CharacterController`. |
| Speed changes with frame rate (`MovePosition`, `AddForce`) | These run once per rendered frame; use `SetVelocity`, `CharacterController` or `Transform`. |
| Rigidbody character tips over / wobbles while turning | Freeze rotation X/Y/Z on the Rigidbody. |
| Walks through walls | `Transform` backend has no collisions; use `CharacterController` (or `Physic`). |
| "Up" moves diagonally on screen | Camera is yawed; movement is world-relative (rule 6). |
| Settings' Move/Look actions have no effect | Built-in input controllers replace them (rule 8). |
| Teleport (`transform.position = …`) is undone with `CharacterController` | Disable the `CharacterController`, set the position, enable it again (or call `Physics.SyncTransforms()`). |
| Keeps sliding after disabling the manager (`Physic`) | The Rigidbody keeps its last velocity; set `linearVelocity = Vector3.zero` when pausing. |
| Moves during `Time.timeScale = 0` | `Use Unscaled Delta Time On Movement/Rotation` is on. |
| Two gamepads both move the player | Code-created actions use all devices; write a custom `InputController` with device filtering. |
| `ArgumentException: Expected InputStateType but received …` / `IndexOutOfRangeException` in `InputController.Execute` | Call `Execute(InputStateType.OnEnable/OnDisable/OnUpdate)` with exactly one enum value. |
| `CS0012 … 'Model<>'/'Controller<,,>' is defined in an assembly that is not referenced` | Own asmdef lacks `ModelViewMediatorController.Runtime`. |
| `CS0246 'TopDownCharacterController' / 'InputAction' could not be found` | Own asmdef lacks `TopDownCharacterController.Runtime` / `Unity.InputSystem`. |
| `Package [com.emreemiroglu.modelviewmediatorcontroller@1.0.0] cannot be found` | Install MVMC via git URL first (rule 1). |
| Character moves twice as fast / input enabled twice | Both a `TopDownCharacterManager` and a custom root build a stack for the same view. |

## Tests

The package's own tests are Play Mode tests (`TopDownCharacterController.Tests.PlayMode`) built on
`InputTestFixture` (Input System test framework). To run them from a project add
`"testables": ["com.emreemiroglu.topdowncharactercontroller"]` to `Packages/manifest.json`. Project
tests should do the same: derive from `InputTestFixture`, add a virtual `Gamepad`/`Keyboard` with
`InputSystem.AddDevice<T>()`, drive it with `Set(...)`/`Press(...)`, build the stack by hand and call
`mediator.Tick()`. Settings fields are private → set them through reflection in tests. Test asmdef
references: `TopDownCharacterController.Runtime`, `ModelViewMediatorController.Runtime`,
`Unity.InputSystem`, `Unity.InputSystem.TestFramework`, `UnityEngine.TestRunner`,
`UnityEditor.TestRunner`; `overrideReferences: true` with `nunit.framework.dll`;
`defineConstraints: ["UNITY_INCLUDE_TESTS"]`. See `references/examples.md#10-tests`.
