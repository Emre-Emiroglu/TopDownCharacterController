# TopDownCharacterController examples

Complete, copy-ready examples (package 1.1.0+). Each one lists the **editor steps** that cannot be
done from code — always pass these on to the user. Code examples follow the package's style and live in
the project's own assembly (see SKILL.md rule 1 for the asmdef references).

## Contents
- [1. PC twin-stick player (no code)](#1-pc-twin-stick-player-no-code)
- [2. Gamepad and mobile players](#2-gamepad-and-mobile-players)
- [3. One prefab per platform](#3-one-prefab-per-platform)
- [4. Spawned player with a custom composition root](#4-spawned-player-with-a-custom-composition-root)
- [5. Driving an Animator](#5-driving-an-animator)
- [6. Auto-aim rotation](#6-auto-aim-rotation)
- [7. Custom bindings from the settings asset](#7-custom-bindings-from-the-settings-asset)
- [8. Pausing the player](#8-pausing-the-player)
- [9. VContainer wiring](#9-vcontainer-wiring)
- [10. Tests](#10-tests)

## 1. PC twin-stick player (no code)

WASD moves, the character faces the mouse cursor, walls block it.

Editor steps:
1. *Project Settings → Player → Active Input Handling* = **Input System Package (New)** (or **Both**).
2. *Assets → Create → TopDownCharacterController → TopDownCharacterSettings*, name it `PlayerSettings`:

   | Field | Value |
   |---|---|
   | Input Type | `PC` |
   | Movement Type | `CharacterController` |
   | Minimum Movement Magnitude | `0.01` |
   | Movement Speed | `6` |
   | Movement Smooth Time | `0.08` |
   | Transform Movement Method | `SmoothDamp` (smoothing for **every** backend) |
   | Character Controller Movement Method | `Move` |
   | Rotation Type | `MouseBased` |
   | Rotation Method | `RotateTowards` |
   | Minimum Rotation Magnitude | `0.01` |
   | Rotation Speed | `900` |

3. Player root GameObject (capsule mesh as a child, pivot at the feet or centre):
   - Add **Character Controller** (e.g. Center `(0, 1, 0)`, Radius `0.4`, Height `2`).
   - Add **TopDownCharacterView** → drag the Character Controller into its *Character Controller* field.
   - Add **TopDownCharacterManager** → *Game Camera* = the scene camera, *Top Down Character Settings* =
     `PlayerSettings`, *Top Down Character View* = the view above.
4. Camera: rotation e.g. `(60, 0, 0)` — **yaw 0**, because movement is in world axes (input up = world +Z).
   Any follow script works; the package does not move the camera.
5. Enter Play Mode and click the Game view so it has keyboard focus.

No code is needed. If the player is spawned at runtime instead of placed in the scene, the prefab cannot
reference the scene camera → use [example 4](#4-spawned-player-with-a-custom-composition-root).

A minimal follow camera that keeps the yaw at 0:

```csharp
using UnityEngine;

namespace Game.Cameras
{
    /// <summary>
    /// Keeps the camera at a fixed offset from the target without rotating it (movement stays screen-aligned).
    /// </summary>
    public sealed class TopDownFollowCamera : MonoBehaviour
    {
        #region Fields
        [Header("Top Down Follow Camera Fields")]
        [SerializeField] private Transform target;
        [SerializeField] private Vector3 offset = new(0f, 12f, -7f);
        [SerializeField, Min(0f)] private float smoothTime = 0.15f;
        private Vector3 _velocity;
        #endregion

        #region Getters
        public Transform Target => target;
        #endregion

        #region Core
        private void LateUpdate()
        {
            if (!target)
                return;

            transform.position = Vector3.SmoothDamp(transform.position, target.position + offset, ref _velocity,
                smoothTime);
        }
        #endregion

        #region Executes
        public void SetTarget(Transform newTarget) => target = newTarget;
        #endregion
    }
}
```

## 2. Gamepad and mobile players

**Gamepad twin-stick** (left stick moves, right stick aims): same as example 1 with
`Input Type = Console`, `Rotation Type = JoystickDelta`, `Rotation Method = Slerp`,
`Rotation Speed = 15`. *Game Camera* can stay empty (only `MouseBased` uses it).

**Gamepad "face where you walk"**: `Input Type = Console`, `Rotation Type = DirectionBased`.

**Mobile** with two on-screen sticks:
1. Settings: `Input Type = Mobile`, `Rotation Type = JoystickDelta` (or `DirectionBased` with a single stick).
2. Canvas (*Screen Space – Overlay*) with an **EventSystem** that uses **Input System UI Input Module**
   (click *Replace with InputSystemUIInputModule* if it shows the old module).
3. Left stick image → add **On-Screen Stick**, *Control Path* = `<Gamepad>/leftStick`.
   Right stick image → **On-Screen Stick**, *Control Path* = `<Gamepad>/rightStick`.
4. Rest as in example 1. The on-screen sticks create a virtual gamepad that `MobileInputController`
   (same bindings as console) reads. A real gamepad connected to the phone drives the character too.

Never combine `Console`/`Mobile` with `MouseBased`, or `PC` with `JoystickDelta` (see SKILL.md rule 5).

## 3. One prefab per platform

The manager reads the settings once in `Awake` and cannot switch `InputType` at runtime. Make one
settings asset and one prefab variant per platform and spawn the right one.

Editor steps:
1. Create `PlayerSettings_PC` (`PC` + `MouseBased`), `PlayerSettings_Gamepad` (`Console` + `JoystickDelta`),
   `PlayerSettings_Mobile` (`Mobile` + `JoystickDelta`).
2. Make a `Player` prefab with `CharacterController`, `TopDownCharacterView`, `TopDownCharacterManager`
   and two variants; assign the matching settings asset in each. For `MouseBased`, put the player and its
   camera in the **same prefab** (a prefab can reference its own child camera), or use example 4.
3. Add `PlayerSpawner` to the scene and assign the prefabs, spawn point and follow camera.

```csharp
using Game.Cameras;
using UnityEngine;
using UnityEngine.InputSystem;

namespace Game.Player
{
    /// <summary>
    /// Spawns the player prefab that matches the current platform / connected devices.
    /// </summary>
    public sealed class PlayerSpawner : MonoBehaviour
    {
        #region Fields
        [Header("Player Spawner Fields")]
        [SerializeField] private GameObject pcPlayerPrefab;
        [SerializeField] private GameObject gamepadPlayerPrefab;
        [SerializeField] private GameObject mobilePlayerPrefab;
        [SerializeField] private Transform spawnPoint;
        [SerializeField] private TopDownFollowCamera followCamera;
        #endregion

        #region Core
        private void Start()
        {
            GameObject player = Instantiate(SelectPrefab(), spawnPoint.position, spawnPoint.rotation);

            if (followCamera)
                followCamera.SetTarget(player.transform);
        }
        #endregion

        #region Executes
        private GameObject SelectPrefab()
        {
            if (Application.isMobilePlatform)
                return mobilePlayerPrefab;

            return Gamepad.current != null ? gamepadPlayerPrefab : pcPlayerPrefab;
        }
        #endregion
    }
}
```

## 4. Spawned player with a custom composition root

The common "real game" case: the player is a prefab spawned at runtime, the camera is an isometric
camera **yawed 45°**, other systems need the input values, and a pause menu must stop the player. The
built-in manager can do none of this, so the project gets its own root (from
`templates/CharacterInstaller.cs.txt`) plus a camera-relative movement controller.

Editor steps:
1. Player prefab root: `CharacterController`, `TopDownCharacterView` (assign *Character Controller*),
   `PlayerInstaller` (assign the settings asset and the view; *Game Camera* may stay empty). **No**
   `TopDownCharacterManager`.
2. Settings: `PC` + `CharacterController` + `MouseBased` (or `Console` + `JoystickDelta`), values as in
   example 1.
3. The scene camera is tagged **MainCamera** (any yaw).

```csharp
// CameraRelativeMovementController.cs
using TopDownCharacterController.Runtime.Controllers.Movement;
using TopDownCharacterController.Runtime.Data;
using TopDownCharacterController.Runtime.Models;
using TopDownCharacterController.Runtime.Views;
using UnityEngine;

namespace Game.Player
{
    /// <summary>
    /// CharacterController movement relative to the camera's yaw: stick/WASD "up" always moves up the screen.
    /// Gravity works like the package's <c>Move</c> method.
    /// </summary>
    public sealed class CameraRelativeMovementController : MovementController
    {
        #region Constants
        private const float GroundedVerticalVelocity = -2f;
        #endregion

        #region ReadonlyFields
        private readonly Transform _cameraTransform;
        #endregion

        #region Fields
        private Vector3 _currentHorizontal;
        private float _verticalVelocity;
        #endregion

        #region Getters
        /// <summary>Smoothed horizontal velocity of the last frame (world space).</summary>
        public Vector3 CurrentHorizontalVelocity => _currentHorizontal;
        #endregion

        #region Constructor
        /// <summary>
        /// Initializes the controller.
        /// </summary>
        /// <param name="model">Shared runtime state providing move input and settings.</param>
        /// <param name="view">View whose CharacterController is moved.</param>
        /// <param name="cameraTransform">Camera whose yaw defines "up" on the screen.</param>
        public CameraRelativeMovementController(TopDownCharacterModel model, TopDownCharacterView view,
            Transform cameraTransform) : base(model, view) => _cameraTransform = cameraTransform;
        #endregion

        #region Executes
        /// <summary>
        /// Applies one frame of camera-relative movement and gravity.
        /// </summary>
        /// <param name="parameters">Not used.</param>
        public override void Execute(params object[] parameters)
        {
            CharacterController characterController = View.CharacterController;

            if (!characterController)
                return;

            TopDownCharacterSettings settings = Model.Settings;

            float timeFactor = GetTimeFactor();

            Vector2 moveInput = Model.MoveInput;

            Vector3 target = moveInput.sqrMagnitude >= settings.MinimumMovementMagnitude
                ? ToCameraSpace(moveInput) * settings.MovementSpeed
                : Vector3.zero;

            _currentHorizontal = ResolveVector3(_currentHorizontal, target, timeFactor);

            if (characterController.isGrounded && _verticalVelocity < 0f)
                _verticalVelocity = GroundedVerticalVelocity;

            _verticalVelocity += Physics.gravity.y * timeFactor;

            characterController.Move(new Vector3(_currentHorizontal.x, _verticalVelocity, _currentHorizontal.z) *
                timeFactor);
        }
        private Vector3 ToCameraSpace(Vector2 input)
        {
            if (!_cameraTransform)
                return new Vector3(input.x, 0f, input.y);

            Vector3 forward = Vector3.ProjectOnPlane(_cameraTransform.forward, Vector3.up).normalized;
            Vector3 right = Vector3.ProjectOnPlane(_cameraTransform.right, Vector3.up).normalized;

            return forward * input.y + right * input.x;
        }
        #endregion
    }
}
```

```csharp
// PlayerInstaller.cs
using TopDownCharacterController.Runtime.Controllers.Input;
using TopDownCharacterController.Runtime.Controllers.Movement;
using TopDownCharacterController.Runtime.Controllers.Rotation;
using TopDownCharacterController.Runtime.Data;
using TopDownCharacterController.Runtime.Enums;
using TopDownCharacterController.Runtime.Models;
using TopDownCharacterController.Runtime.Views;
using UnityEngine;

namespace Game.Player
{
    /// <summary>
    /// Composition root of the spawned player: camera from Camera.main, camera-relative movement,
    /// public model and a pause switch. Replaces TopDownCharacterManager on this prefab.
    /// </summary>
    public sealed class PlayerInstaller : MonoBehaviour
    {
        #region Fields
        [Header("Player Installer Fields")]
        [SerializeField] private TopDownCharacterSettings settings;
        [SerializeField] private TopDownCharacterView view;
        [SerializeField] private Camera gameCamera;
        private TopDownCharacterModel _model;
        private TopDownCharacterMediator _mediator;
        private CameraRelativeMovementController _movementController;
        private bool _isControlEnabled = true;
        #endregion

        #region Getters
        public TopDownCharacterModel Model => _model;
        public TopDownCharacterView View => view;
        public bool IsControlEnabled => _isControlEnabled;
        /// <summary>Smoothed horizontal velocity (world space), e.g. for animations.</summary>
        public Vector3 HorizontalVelocity => _movementController?.CurrentHorizontalVelocity ?? Vector3.zero;
        #endregion

        #region Core
        private void Awake()
        {
            if (!gameCamera)
                gameCamera = Camera.main;

            _model = new TopDownCharacterModel(settings);

            InputController inputController = settings.InputType switch
            {
                InputType.Console => new ConsoleInputController(_model, view, settings.MoveAction, settings.LookAction),
                InputType.Mobile => new MobileInputController(_model, view, settings.MoveAction, settings.LookAction),
                _ => new PcInputController(_model, view, settings.MoveAction, settings.LookAction)
            };

            _movementController = new CameraRelativeMovementController(_model, view,
                gameCamera ? gameCamera.transform : null);

            RotationController rotationController = settings.RotationType switch
            {
                RotationType.MouseBased => new MouseBasedRotationController(_model, view, gameCamera),
                RotationType.JoystickDelta => new JoystickBasedRotationController(_model, view),
                _ => new DirectionBasedRotationController(_model, view)
            };

            _mediator = new TopDownCharacterMediator(_model, view, inputController, _movementController,
                rotationController);
        }
        private void OnEnable() => _mediator?.Initialize();
        private void OnDisable() => _mediator?.Dispose();
        private void Update()
        {
            if (_isControlEnabled)
                _mediator?.Tick();
        }
        #endregion

        #region Executes
        /// <summary>
        /// Turns player control on or off (pause menu, cutscene, death).
        /// </summary>
        /// <param name="isEnabled">True to react to input again.</param>
        public void SetControlEnabled(bool isEnabled) => _isControlEnabled = isEnabled;
        #endregion
    }
}
```

Notes:
- `DirectionBased` rotation still uses the raw (world-axis) input. With a yawed camera, pair this
  movement with `MouseBased` / `JoystickDelta`, or write a camera-relative rotation controller the same way.
- `MouseBased` without a `MainCamera` throws every frame; the installer could also fall back to
  `DirectionBased` when `gameCamera` is null.

## 5. Driving an Animator

The built-in manager hides the model. Read the movement from the physics component (works with the
manager) or from the custom installer of example 4.

Editor steps: Animator Controller with a float parameter `Speed` (blend tree idle → run) on the visual
child; add `PlayerAnimatorBridge` to the root, assign the animator and the view.

```csharp
using TopDownCharacterController.Runtime.Views;
using UnityEngine;

namespace Game.Player
{
    /// <summary>
    /// Feeds the character's horizontal speed (m/s) into the Animator. Works with any movement backend,
    /// because it measures how far the view actually moved.
    /// </summary>
    public sealed class PlayerAnimatorBridge : MonoBehaviour
    {
        #region ReadonlyFields
        private static readonly int SpeedHash = Animator.StringToHash("Speed");
        #endregion

        #region Fields
        [Header("Player Animator Bridge Fields")]
        [SerializeField] private Animator animator;
        [SerializeField] private TopDownCharacterView view;
        [SerializeField, Min(0f)] private float dampTime = 0.1f;
        private Vector3 _lastPosition;
        #endregion

        #region Core
        private void Start() => _lastPosition = view.transform.position;
        private void LateUpdate()
        {
            Vector3 position = view.transform.position;
            Vector3 delta = position - _lastPosition;
            delta.y = 0f;

            _lastPosition = position;

            float speed = Time.deltaTime > 0f ? delta.magnitude / Time.deltaTime : 0f;

            animator.SetFloat(SpeedHash, speed, dampTime, Time.deltaTime);
        }
        #endregion
    }
}
```

With `PlayerInstaller` from example 4 you can use `installer.HorizontalVelocity.magnitude` or
`installer.Model.MoveInput.magnitude` (0–1, "input strength") instead.

## 6. Auto-aim rotation

Gamepad players in a shooter: face the right stick when it is used, otherwise snap to the nearest enemy
in range, otherwise face the walking direction.

```csharp
using TopDownCharacterController.Runtime.Controllers.Rotation;
using TopDownCharacterController.Runtime.Data;
using TopDownCharacterController.Runtime.Models;
using TopDownCharacterController.Runtime.Views;
using UnityEngine;

namespace Game.Player
{
    /// <summary>
    /// Rotation for gamepad shooters: right stick first, then the nearest target on <c>targetMask</c>,
    /// then the movement direction. Use with RotationType.JoystickDelta (the mediator puts the right stick into LookInput).
    /// </summary>
    public sealed class AutoAimRotationController : RotationController
    {
        #region Constants
        private const int MaxTargets = 16;
        #endregion

        #region ReadonlyFields
        private readonly Collider[] _hits = new Collider[MaxTargets];
        private readonly LayerMask _targetMask;
        private readonly float _range;
        #endregion

        #region Constructor
        /// <summary>
        /// Initializes the controller.
        /// </summary>
        /// <param name="model">Shared runtime state providing look/move input and settings.</param>
        /// <param name="view">View whose Transform rotation is updated.</param>
        /// <param name="targetMask">Layers of aim targets (enemies).</param>
        /// <param name="range">Auto-aim radius in metres.</param>
        public AutoAimRotationController(TopDownCharacterModel model, TopDownCharacterView view, LayerMask targetMask,
            float range) : base(model, view)
        {
            _targetMask = targetMask;
            _range = range;
        }
        #endregion

        #region Executes
        /// <summary>
        /// Applies one frame of rotation.
        /// </summary>
        /// <param name="parameters">Not used.</param>
        public override void Execute(params object[] parameters)
        {
            TopDownCharacterSettings settings = Model.Settings;
            Transform viewTransform = View.transform;

            float threshold = Mathf.Max(settings.MinimumRotationMagnitude, 0.01f);

            Vector3 direction = ToFlat(Model.LookInput);

            if (direction.sqrMagnitude < threshold && !TryGetNearestTarget(viewTransform.position, out direction))
                direction = ToFlat(Model.MoveInput);

            if (direction.sqrMagnitude < threshold)
                return;

            viewTransform.rotation = ApplyRotationAlgorithm(viewTransform.rotation, Quaternion.LookRotation(direction),
                settings.RotationMethod, settings.RotationSpeed, GetTimeFactor());
        }
        private bool TryGetNearestTarget(Vector3 origin, out Vector3 direction)
        {
            direction = Vector3.zero;

            int count = Physics.OverlapSphereNonAlloc(origin, _range, _hits, _targetMask);

            float bestSqrDistance = float.MaxValue;

            for (int i = 0; i < count; i++)
            {
                Vector3 toTarget = _hits[i].transform.position - origin;
                toTarget.y = 0f;

                float sqrDistance = toTarget.sqrMagnitude;

                if (sqrDistance >= bestSqrDistance)
                    continue;

                bestSqrDistance = sqrDistance;
                direction = toTarget;
            }

            return count > 0;
        }
        private static Vector3 ToFlat(Vector2 input) => new(input.x, 0f, input.y);
        #endregion
    }
}
```

Plug it into the installer of example 4 (add `[SerializeField] private LayerMask enemyMask;` and
`[SerializeField] private float autoAimRange = 8f;`):

```csharp
RotationController rotationController = new AutoAimRotationController(_model, view, enemyMask, autoAimRange);
```

## 7. Custom bindings from the settings asset

The built-in input controllers ignore the asset's *Move Action* / *Look Action*. This controller uses
them, so designers can bind any device (and rebinding UIs work on the same actions). It is
`templates/InputController.cs.txt` with `__INPUT__ = Rebindable`.

Editor steps: in the settings asset, open *Move Action* (gear icon → *Action Type* `Value`, *Control
Type* `Vector2`), add bindings (e.g. *Add Up/Down/Left/Right Composite* with WASD, plus `Left Stick
[Gamepad]`); do the same for *Look Action* (`Right Stick [Gamepad]`, or `Position [Mouse]` for
`MouseBased`).

```csharp
using TopDownCharacterController.Runtime.Controllers.Input;
using TopDownCharacterController.Runtime.Models;
using TopDownCharacterController.Runtime.Views;
using UnityEngine.InputSystem;

namespace Game.Player
{
    /// <summary>
    /// Uses the Move/Look actions configured on the settings asset; falls back to WASD + gamepad sticks
    /// when an action has no bindings.
    /// </summary>
    public sealed class RebindableInputController : InputController
    {
        #region Constructor
        /// <summary>
        /// Keeps the given actions; falls back to new actions with default bindings when they are null or unbound.
        /// </summary>
        /// <param name="model">Shared runtime state of the character.</param>
        /// <param name="view">MonoBehaviour providing component references.</param>
        /// <param name="moveAction">Value/Vector2 action for movement.</param>
        /// <param name="lookAction">Value/Vector2 action for look.</param>
        public RebindableInputController(TopDownCharacterModel model, TopDownCharacterView view,
            InputAction moveAction, InputAction lookAction) : base(model, view, moveAction, lookAction)
        {
            if (MoveAction is not { bindings: { Count: > 0 } })
            {
                MoveAction = new InputAction("Move", InputActionType.Value);
                MoveAction.AddCompositeBinding("2DVector").With("Up", "<Keyboard>/w").With("Down", "<Keyboard>/s")
                    .With("Left", "<Keyboard>/a").With("Right", "<Keyboard>/d");
                MoveAction.AddBinding("<Gamepad>/leftStick");
            }

            if (LookAction is not { bindings: { Count: > 0 } })
            {
                LookAction = new InputAction("Look", InputActionType.Value);
                LookAction.AddBinding("<Gamepad>/rightStick");
            }
        }
        #endregion
    }
}
```

In the installer: `InputController inputController = new RebindableInputController(_model, view,
settings.MoveAction, settings.LookAction);`. The actions live on the shared asset: two characters
using the same asset read the same devices, and in the Editor rebinding changes are saved into the
asset. For split-screen/local co-op, give each player its own actions (e.g. from a `PlayerInput`
component's `actions`) instead.

## 8. Pausing the player

With the built-in manager (no API): disable the component — `Update` (and so `Tick`) stops.

```csharp
using TopDownCharacterController.Runtime.Managers;
using TopDownCharacterController.Runtime.Views;
using UnityEngine;

namespace Game.Player
{
    /// <summary>
    /// Freezes / unfreezes a manager-driven player (pause menu, dialogue).
    /// </summary>
    public sealed class PlayerControlLock : MonoBehaviour
    {
        #region Fields
        [Header("Player Control Lock Fields")]
        [SerializeField] private TopDownCharacterManager manager;
        [SerializeField] private TopDownCharacterView view;
        #endregion

        #region Executes
        public void SetLocked(bool isLocked)
        {
            manager.enabled = !isLocked;

            // A Rigidbody keeps sliding with its last velocity, because nothing writes it any more.
            if (isLocked && view.Rb && !view.Rb.isKinematic)
                view.Rb.linearVelocity = Vector3.zero;
        }
        #endregion
    }
}
```

`Time.timeScale = 0` also stops the character, unless *Use Unscaled Delta Time On Movement/Rotation*
is enabled. With the custom installer use `SetControlEnabled(false)`.

## 9. VContainer wiring

For projects that compose everything with VContainer (`jp.hadashikick.vcontainer`). The mediator is
sealed, so a tiny entry point forwards the lifecycle. Do **not** also add a `TopDownCharacterManager`.

```csharp
// TopDownCharacterEntryPoint.cs
using System;
using TopDownCharacterController.Runtime.Views;
using VContainer.Unity;

namespace Game.Player
{
    /// <summary>
    /// Drives the TopDownCharacterMediator from VContainer's player loop.
    /// </summary>
    public sealed class TopDownCharacterEntryPoint : IStartable, ITickable, IDisposable
    {
        #region ReadonlyFields
        private readonly TopDownCharacterMediator _mediator;
        #endregion

        #region Constructor
        public TopDownCharacterEntryPoint(TopDownCharacterMediator mediator) => _mediator = mediator;
        #endregion

        #region Core
        public void Start() => _mediator.Initialize();
        public void Tick() => _mediator.Tick();
        public void Dispose() => _mediator.Dispose();
        #endregion
    }
}
```

```csharp
// PlayerScope.cs
using TopDownCharacterController.Runtime.Controllers.Input;
using TopDownCharacterController.Runtime.Controllers.Movement;
using TopDownCharacterController.Runtime.Controllers.Rotation;
using TopDownCharacterController.Runtime.Data;
using TopDownCharacterController.Runtime.Models;
using TopDownCharacterController.Runtime.Views;
using UnityEngine;
using VContainer;
using VContainer.Unity;

namespace Game.Player
{
    /// <summary>
    /// Registers the top-down character stack for the player in the scene.
    /// </summary>
    public sealed class PlayerScope : LifetimeScope
    {
        #region Fields
        [Header("Player Scope Fields")]
        [SerializeField] private TopDownCharacterSettings settings;
        [SerializeField] private TopDownCharacterView view;
        [SerializeField] private Camera gameCamera;
        #endregion

        #region Core
        protected override void Configure(IContainerBuilder builder)
        {
            builder.RegisterInstance(settings);
            builder.RegisterInstance(view);
            builder.Register<TopDownCharacterModel>(Lifetime.Singleton);

            // The input controllers take two InputActions → register with a factory.
            builder.Register<InputController>(
                _ => new PcInputController(Resolve<TopDownCharacterModel>(_), view, settings.MoveAction,
                    settings.LookAction), Lifetime.Singleton);
            builder.Register<MovementController, CharacterControllerMovementController>(Lifetime.Singleton);
            builder.Register<RotationController>(
                _ => new MouseBasedRotationController(Resolve<TopDownCharacterModel>(_), view, gameCamera),
                Lifetime.Singleton);

            builder.Register<TopDownCharacterMediator>(Lifetime.Singleton);
            builder.RegisterEntryPoint<TopDownCharacterEntryPoint>();
        }
        private static T Resolve<T>(IObjectResolver resolver) => resolver.Resolve<T>();
        #endregion
    }
}
```

Editor steps: add `PlayerScope` to a scene object (not the player), assign the settings asset, the
player's `TopDownCharacterView` and the camera. Swap the concrete controllers in `Configure` to match
the settings (or switch on `settings.InputType` / `MovementType` / `RotationType` as the manager does).

## 10. Tests

Play Mode tests, written like the package's own suite. Test asmdef (`Tests/PlayMode/Game.Tests.PlayMode.asmdef`):

```json
{
    "name": "Game.Tests.PlayMode",
    "references": [
        "UnityEngine.TestRunner",
        "UnityEditor.TestRunner",
        "Unity.InputSystem",
        "Unity.InputSystem.TestFramework",
        "ModelViewMediatorController.Runtime",
        "TopDownCharacterController.Runtime",
        "Game.Runtime"
    ],
    "overrideReferences": true,
    "precompiledReferences": ["nunit.framework.dll"],
    "autoReferenced": false,
    "defineConstraints": ["UNITY_INCLUDE_TESTS"]
}
```

(`Game.Runtime` = the project's asmdef that contains `CameraRelativeMovementController` and
`AutoAimRotationController`.)

```csharp
using System.Collections;
using System.Collections.Generic;
using System.Reflection;
using Game.Player;
using NUnit.Framework;
using TopDownCharacterController.Runtime.Controllers.Input;
using TopDownCharacterController.Runtime.Controllers.Rotation;
using TopDownCharacterController.Runtime.Data;
using TopDownCharacterController.Runtime.Enums;
using TopDownCharacterController.Runtime.Models;
using TopDownCharacterController.Runtime.Views;
using UnityEngine;
using UnityEngine.InputSystem;
using UnityEngine.TestTools;
using Object = UnityEngine.Object;

namespace Game.Tests.PlayMode
{
    public sealed class PlayerMovementTests : InputTestFixture
    {
        #region Fields
        private readonly List<Object> _created = new();
        #endregion

        #region Core
        [TearDown]
        public override void TearDown()
        {
            foreach (Object created in _created)
                if (created)
                    Object.Destroy(created);

            _created.Clear();

            base.TearDown();
        }
        #endregion

        #region Mocaps
        private TopDownCharacterSettings MakeSettings(InputType inputType, RotationType rotationType)
        {
            TopDownCharacterSettings settings = ScriptableObject.CreateInstance<TopDownCharacterSettings>();

            _created.Add(settings);

            SetPrivateField(settings, "inputType", inputType);
            SetPrivateField(settings, "movementType", MovementType.CharacterController);
            SetPrivateField(settings, "rotationType", rotationType);
            SetPrivateField(settings, "movementSpeed", 5f);
            SetPrivateField(settings, "minimumMovementMagnitude", 0.01f);
            SetPrivateField(settings, "transformMovementMethod", TransformMovementMethod.Direct);
            SetPrivateField(settings, "rotationMethod", RotationMethod.RotateTowards);
            SetPrivateField(settings, "rotationSpeed", 100000f);
            SetPrivateField(settings, "minimumRotationMagnitude", 0.01f);
            SetPrivateField(settings, "moveAction", new InputAction("Move"));
            SetPrivateField(settings, "lookAction", new InputAction("Look"));

            return settings;
        }
        private TopDownCharacterView MakeView()
        {
            GameObject go = new("Player");

            _created.Add(go);

            go.SetActive(false);

            TopDownCharacterView view = go.AddComponent<TopDownCharacterView>();
            CharacterController characterController = go.AddComponent<CharacterController>();

            SetPrivateField(view, "characterController", characterController);

            go.SetActive(true);

            return view;
        }
        private Transform MakeCamera(float yaw)
        {
            GameObject go = new("Camera");

            _created.Add(go);

            go.transform.rotation = Quaternion.Euler(60f, yaw, 0f);

            return go.transform;
        }
        private static void SetPrivateField(object target, string fieldName, object value)
        {
            for (System.Type type = target.GetType(); type != null; type = type.BaseType)
            {
                FieldInfo field = type.GetField(fieldName, BindingFlags.NonPublic | BindingFlags.Instance);

                if (field == null)
                    continue;

                field.SetValue(target, value);

                return;
            }
        }
        #endregion

        #region Tests
        [UnityTest]
        public IEnumerator CameraRelativeMovement_StickUp_MovesAlongCameraForward()
        {
            Gamepad gamepad = InputSystem.AddDevice<Gamepad>();

            TopDownCharacterSettings settings = MakeSettings(InputType.Console, RotationType.JoystickDelta);
            TopDownCharacterModel model = new(settings);
            TopDownCharacterView view = MakeView();

            TopDownCharacterMediator mediator = new(model, view,
                new ConsoleInputController(model, view, settings.MoveAction, settings.LookAction),
                new CameraRelativeMovementController(model, view, MakeCamera(90f)),
                new JoystickBasedRotationController(model, view));

            mediator.Initialize();

            Set(gamepad.leftStick, new Vector2(0f, 1f));

            yield return null;

            Vector3 start = view.transform.position;

            for (int i = 0; i < 10; i++)
            {
                mediator.Tick();

                yield return null;
            }

            mediator.Dispose();

            Vector3 moved = view.transform.position - start;

            Assert.That(moved.x, Is.GreaterThan(0.01f)); // camera yaw 90° → screen-up is world +X
            Assert.That(Mathf.Abs(moved.z), Is.LessThan(0.01f));
        }
        [UnityTest]
        public IEnumerator JoystickRotation_RightStick_FacesStickDirection()
        {
            Gamepad gamepad = InputSystem.AddDevice<Gamepad>();

            TopDownCharacterSettings settings = MakeSettings(InputType.Console, RotationType.JoystickDelta);
            TopDownCharacterModel model = new(settings);
            TopDownCharacterView view = MakeView();

            TopDownCharacterMediator mediator = new(model, view,
                new ConsoleInputController(model, view, settings.MoveAction, settings.LookAction),
                new CameraRelativeMovementController(model, view, null),
                new JoystickBasedRotationController(model, view));

            mediator.Initialize();

            Set(gamepad.rightStick, new Vector2(1f, 0f));

            yield return null;

            mediator.Tick();
            mediator.Dispose();

            Assert.That(Vector3.Angle(view.transform.forward, Vector3.right), Is.LessThan(1f));
        }
        #endregion
    }
}
```

Run them in *Window → General → Test Runner → PlayMode*. Keep the rotation speed very high (or use
`RotateTowards` with a large value) when a single `Tick()` must reach the target rotation.
