# TopDownCharacterController
TopDownCharacterController is a modular, cross-platform top-down character controller package built on the MVMC architecture. It decouples input handling, movement, and rotation into independent controller layers so each can be swapped or extended without touching the others. The package supports PC, console, and mobile input out of the box and offers multiple locomotion and rotation backends selectable entirely from the Inspector.

## Features
TopDownCharacterController offers the following capabilities:

* Input System Integration: Platform-specific input controllers built on Unity's Input System. PC uses WASD and arrow keys for movement and the mouse position for look. Console uses the left stick for movement and the right stick for look. Mobile reuses the console bindings, targeting gamepad paths that OnScreenStick components map to at runtime.
* Transform Movement: Moves the character by directly offsetting the Transform position each frame. Supports four smoothing algorithms: Direct (no smoothing), Lerp, SmoothDamp, and MoveTowards, each configurable via the settings asset.
* Physics Movement: Applies locomotion to a Rigidbody each frame (driven from `Update`, scaled by `Time.fixedDeltaTime`). Supports four methods: SetVelocity (sets linearVelocity directly, preserving the Y component), AddForce (world-space force), AddRelativeForce (local-space force), and MovePosition (suitable for kinematic rigidbodies).
* CharacterController Movement: Drives Unity's CharacterController component. Move mode accumulates vertical velocity manually for gravity simulation. SimpleMove mode applies gravity automatically and ignores the Y axis of the provided velocity.
* Direction-Based Rotation: Rotates the character Transform toward the current movement direction. The mediator routes move input into the look input so no separate look axis is required.
* Mouse-Based Rotation: Raycasts from the mouse screen position onto the character's ground plane and rotates the Transform toward the resulting world point. Requires a Camera reference assigned in the Inspector.
* Joystick-Based Rotation: Rotates the character toward the right-stick look input direction, sharing execution logic with direction-based rotation but reading a dedicated look axis.
* Rotation Methods: All rotation backends support three quaternion interpolation algorithms selectable from settings: Lerp, Slerp, and RotateTowards.
* MVMC Architecture: Clean separation between Model (runtime state), View (MonoBehaviour entry point and component references), Mediator (per-frame pipeline orchestrator), and Controllers (platform-specific input, movement, and rotation implementations).
* AI Agent Skill: A Claude skill (`Skills~/unity-top-down-character-controller`) that teaches AI coding assistants how to set up, tune, extend and debug the controller (see [Using with AI assistants](#using-with-ai-assistants-claude-skill)).

## Getting Started
Install via UPM with git URL

`https://github.com/Emre-Emiroglu/TopDownCharacterController.git`

To install a specific version, append its tag, e.g. `https://github.com/Emre-Emiroglu/TopDownCharacterController.git#TopDownCharacterController-1.1.0`.

ModelViewMediatorController is not available from a package registry, so Unity cannot resolve it automatically: install it first via git URL (`https://github.com/Emre-Emiroglu/ModelViewMediatorController.git`), otherwise the Package Manager reports that `com.emreemiroglu.modelviewmediatorcontroller` cannot be found.

Clone the repository
```bash
git clone https://github.com/Emre-Emiroglu/TopDownCharacterController.git
```

### Dependencies
* com.unity.inputsystem: 1.19.0
* com.emreemiroglu.modelviewmediatorcontroller: 1.0.0

This project is developed using Unity version 6000.3.18f1.

Set *Project Settings → Player → Active Input Handling* to *Input System Package (New)* or *Both*; the controller reads all input through the Input System.

## Usage

### Scene Setup
* Add a `TopDownCharacterView` component to your character GameObject.
* Add a `TopDownCharacterManager` component to the same GameObject.
* Create a `TopDownCharacterSettings` asset via the Asset menu: `TopDownCharacterController / TopDownCharacterSettings`.
* Assign the settings asset and the `TopDownCharacterView` component in the Manager's Inspector fields.
* Assign the game camera if you intend to use Mouse-Based rotation.
* Give the settings non-zero values (a new asset has every value at 0, so the character neither moves nor rotates). For example: Movement Speed 5, Minimum Movement Magnitude 0.01, Rotation Method Slerp, Rotation Speed 15, Minimum Rotation Magnitude 0.01.

### Settings Configuration
Open the `TopDownCharacterSettings` asset and configure the fields for your use case.

Input Settings:
* `Move Action` / `Look Action`: Passed to the input controller constructors. The built-in PC, Console, and Mobile controllers replace them with their own bindings (see [Custom Input Actions](#custom-input-actions)).
* `Input Type`: Select `PC`, `Console`, or `Mobile`. This determines which input controller is constructed at runtime. Pair `PC` with `DirectionBased` or `MouseBased` rotation, and `Console` / `Mobile` with `DirectionBased` or `JoystickDelta` rotation.

Movement Settings:
* `Movement Type`: Select `Transform`, `Physic`, or `CharacterController` to choose the locomotion backend.
* `Movement Speed`: Units per second applied to the character.
* `Minimum Movement Magnitude`: Input sqrMagnitude threshold below which the target velocity is zero. Only applied by the Transform backend.
* `Movement Smooth Time`: Lerp: blend rate per second (higher is snappier). SmoothDamp: approximate time in seconds to reach the target speed. MoveTowards: maximum change of velocity per second. Unused by Direct.
* `Use Unscaled Delta Time On Movement`: Uses `Time.unscaledDeltaTime` instead of `Time.deltaTime`, so movement continues while `Time.timeScale` is 0.
* `Transform Movement Method`: Smoothing algorithm (Direct, Lerp, SmoothDamp, MoveTowards). Despite its name it is used by all three movement backends.
* `Physic Movement Method`: API used by the Physics backend (SetVelocity, AddForce, AddRelativeForce, MovePosition).
* `Physic Movement Force Mode`: ForceMode passed to AddForce and AddRelativeForce calls.
* `Character Controller Movement Method`: API used by the CharacterController backend (Move, SimpleMove).

Rotation Settings:
* `Rotation Type`: Select `DirectionBased`, `MouseBased`, or `JoystickDelta`.
* `Rotation Method`: Quaternion interpolation algorithm (Lerp, Slerp, RotateTowards).
* `Rotation Speed`: Degrees per second for RotateTowards; blend factor for Lerp and Slerp.
* `Minimum Rotation Magnitude`: Look-direction sqrMagnitude threshold below which rotation is skipped (for Mouse-Based rotation: the squared world distance between the cursor point and the character). Keep it above 0 (e.g. 0.01); at 0 a released input logs "Look rotation viewing vector is zero" and turns the character back to world forward.
* `Use Unscaled Delta Time On Rotation`: Uses `Time.unscaledDeltaTime` instead of `Time.deltaTime` for rotation.

### Physics-Based Movement
Attach a `Rigidbody` to the character GameObject and assign it to the `TopDownCharacterView` Rb field in the Inspector. Select `Physic` as the Movement Type in settings. Freeze the Rigidbody rotation (X, Y, Z) so physics does not fight the rotation controller.

The physics backend runs once per rendered frame from `Update` and scales by `Time.fixedDeltaTime`: `SetVelocity` sets a velocity of `Movement Speed × fixedDeltaTime`, while `MovePosition`, `AddForce`, and `AddRelativeForce` are applied every rendered frame and therefore depend on the frame rate. For player characters, the CharacterController backend is usually the better choice.

```csharp
// TopDownCharacterManager.Awake() builds the full MVMC stack automatically.
// No additional code is required beyond Inspector configuration.
```

### CharacterController Movement
Attach a `CharacterController` to the character GameObject and assign it to the `TopDownCharacterView` Character Controller field in the Inspector. Select `CharacterController` as the Movement Type in settings. The movement controller does nothing while that field is empty.

### Mobile Input
Add OnScreenStick components to your canvas for the movement and look sticks. Set their control paths to the following:

* Movement stick: `<Gamepad>/leftStick`
* Look stick: `<Gamepad>/rightStick`

The scene needs an EventSystem with an `InputSystemUIInputModule`. Set the Input Type in settings to `Mobile`. The MobileInputController reuses the console gamepad bindings, so OnScreenStick components that map to those paths are recognized automatically at runtime.

```csharp
// No code required. The binding between OnScreenStick and MobileInputController
// is handled by the Input System's virtual gamepad device at runtime.
```

### Custom Input Actions

If you need to supply your own InputAction configuration instead of using the built-in platform bindings, assign the Move Action and Look Action fields directly on the `TopDownCharacterSettings` asset. Note that the built-in platform controllers (PC, Console, Mobile) replace these with their own bindings at construction time; the fields serve as a starting point for custom controller subclasses. `TopDownCharacterManager` only constructs the built-in controllers, so a custom controller needs its own composition root that creates the model, the controllers, and the `TopDownCharacterMediator` and calls `Initialize`, `Tick`, and `Dispose` (the AI agent skill contains a template).

```csharp
// Extend InputController and override the constructor to bind any custom device or action.
public sealed class CustomInputController : InputController
{
    public CustomInputController(TopDownCharacterModel model, TopDownCharacterView view,
        InputAction moveAction, InputAction lookAction) : base(model, view, moveAction, lookAction)
    {
        MoveAction = new InputAction("Move");
        LookAction = new InputAction("Look");
        // Add your custom bindings here.
    }
}
```

## Using with AI assistants (Claude Skill)
The package ships an [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) in
`Skills~/unity-top-down-character-controller/` that teaches AI coding assistants (Claude Code, Claude.ai, etc.) how to
set up the character and its settings, choose valid input / movement / rotation combinations, tune the values, extend the
package with custom controllers and a custom composition root, and troubleshoot common problems.
(The `~` suffix makes Unity ignore the folder, so it adds nothing to your project build.)

The skill contains:
- `SKILL.md` – rules, valid combinations, workflow, quick reference and troubleshooting
- `references/api.md` – every type and member, settings fields with defaults and units, backend behaviour, lifecycle and testing
- `references/examples.md` – complete examples (PC twin-stick, gamepad and mobile, per-platform prefabs, spawned player with camera-relative movement, Animator bridge, auto-aim, custom bindings, pausing, VContainer, tests)
- `templates/` – starting points for a custom composition root and custom input, movement and rotation controllers

**Claude Code** – copy the folder into your Unity project's skills directory:

```bash
mkdir -p .claude/skills && cp -r Packages/com.emreemiroglu.topdowncharactercontroller/Skills~/unity-top-down-character-controller .claude/skills/
```

If the package was installed via git URL, it lives in `Library/PackageCache/com.emreemiroglu.topdowncharactercontroller@<hash>/` instead;
or clone this repository and copy the folder from there. Use `~/.claude/skills/` to make it available in all projects.

> **Installed from a `.unitypackage`?** The skill is not included there: Unity does not import or export folders ending
> with `~`. Copy `Skills~/unity-top-down-character-controller` from this repository instead.

**Claude.ai / Claude Desktop** – zip the `unity-top-down-character-controller` folder and upload it under *Settings → Capabilities → Skills*.

Then just ask, e.g. *"Set up a twin-stick player that faces the mouse"*, *"Make WASD move relative to my 45° isometric camera"*,
*"Spawn the player from a prefab and pause it when the menu opens"* or *"Why does my character snap back to facing forward?"*.

## Roadmap
Planned features for upcoming versions are listed in [ROADMAP.md](ROADMAP.md).

## Acknowledgments
Special thanks to the Unity community for their invaluable resources and tools.

For more information, visit the GitHub repository.