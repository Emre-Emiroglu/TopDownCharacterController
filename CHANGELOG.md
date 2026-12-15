## [1.1.1] - 2026-12-15

### Added
- N/A

### Changed
- N/A

### Fixed
- Assembly definitions and other package assets now have their own GUIDs. In 1.1.0 they reused the GUIDs of another package (Pool), so installing them in the same project made Unity resolve the GUID references to the wrong assembly (e.g. `error CS0234: The type or namespace name 'Runtime' does not exist in the namespace ...` in the Editor assembly) and log GUID conflicts

### Removed
- N/A

## [1.1.0] - 2026-12-14

### Added
- **Claude Agent Skill** (`Skills~/unity-top-down-character-controller`): teaches AI assistants how to set up the character and its settings, choose valid input / movement / rotation combinations, tune the values, extend the package with custom controllers and a custom composition root, and troubleshoot common problems
  - `SKILL.md`: rules, valid combinations, workflow, quick reference and troubleshooting table
  - `references/api.md`: every type and member, settings fields with defaults and units, exact behaviour of each movement and rotation backend, lifecycle, extending without editing the package, testing
  - `references/examples.md`: complete examples (PC twin-stick, gamepad and mobile, per-platform prefabs, spawned player with a custom composition root and camera-relative movement, Animator bridge, auto-aim, custom bindings, pausing, VContainer, tests)
  - `templates/`: starting points for a custom composition root and custom input, movement and rotation controllers
- README section on using the package with AI assistants (the skill is not part of the `.unitypackage`; copy it from the repository)
- README: install instructions for a specific version tag, ModelViewMediatorController install order, Active Input Handling requirement and recommended starting values
- `ROADMAP.md` with planned features

### Changed
- N/A

### Fixed
- Runtime and Play Mode test assembly definitions now reference `ModelViewMediatorController.Runtime` by name instead of by GUID, so they compile whether ModelViewMediatorController was installed via UPM or imported from its `.unitypackage` (which uses a different GUID)
- `.unitypackage`: the Play Mode test assembly definition now references the Runtime assembly shipped in the package (in 1.0.0 it pointed to a missing GUID, so the tests did not compile)
- README: Scene Setup did not mention adding the `TopDownCharacterView` component
- README: `Transform Movement Method` is the smoothing algorithm of all three movement backends, not only the Transform backend
- README: `Minimum Movement Magnitude` is only applied by the Transform backend
- README: the physics backend runs every frame from `Update` (scaled by `Time.fixedDeltaTime`), not each physics step
- README: documented `Movement Smooth Time` per smoothing method, the `Minimum Rotation Magnitude` meaning for Mouse-Based rotation, the unscaled delta time options and the `Move Action` / `Look Action` fields
- README: custom input controllers need a custom composition root, because `TopDownCharacterManager` only constructs the built-in controllers

### Removed
- N/A

## [1.0.0] - 2026-06-22

### Added
- Core MVMC stack: TopDownCharacterModel, TopDownCharacterView, TopDownCharacterMediator, TopDownCharacterManager.
- TopDownCharacterSettings ScriptableObject holding all runtime configuration in a single asset.
- InputController base class managing InputAction lifecycle (enable, disable, per-frame poll).
- PcInputController with WASD, arrow-key composite bindings for movement and mouse position for look.
- ConsoleInputController with left-stick movement and right-stick look bindings for gamepad.
- MobileInputController inheriting console gamepad bindings, targeted by OnScreenStick components at runtime.
- MovementController base class with time-factor helpers and a shared ResolveVector3 smoothing dispatcher.
- TransformMovementController supporting Direct, Lerp, SmoothDamp, and MoveTowards smoothing algorithms.
- PhysicMovementController supporting SetVelocity, AddForce, AddRelativeForce, and MovePosition methods.
- CharacterControllerMovementController supporting Move (manual gravity) and SimpleMove (auto gravity) methods.
- RotationController base class with time-factor helper and a shared ApplyRotationAlgorithm dispatcher.
- DirectionBasedRotationController rotating the character toward the current movement direction.
- MouseBasedRotationController rotating the character toward the mouse cursor via ground-plane raycasting.
- JoystickBasedRotationController rotating the character toward the right-stick look input direction.
- Lerp, Slerp, and RotateTowards quaternion interpolation algorithms across all rotation backends.
- MovementType enum: Transform, Physic, CharacterController.
- RotationType enum: DirectionBased, MouseBased, JoystickDelta.
- InputType enum: PC, Console, Mobile.
- InputStateType enum: OnEnable, OnDisable, OnUpdate.
- TransformMovementMethod enum: Direct, Lerp, SmoothDamp, MoveTowards.
- PhysicMovementMethod enum: SetVelocity, AddForce, AddRelativeForce, MovePosition.
- CharacterControllerMovementMethod enum: Move, SimpleMove.
- RotationMethod enum: Lerp, Slerp, RotateTowards.
- Play Mode test suite covering Model, InputController, MovementController, RotationController, Mediator, and Manager systems.
- Unity package configuration and UPM setup.
- Full XML documentation on all public classes, properties, and methods.
- MIT License.
- README with setup guide, settings reference, and usage examples.

### Changed
- N/A

### Fixed
- N/A

### Removed
- N/A