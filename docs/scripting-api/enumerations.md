# Enumerations

An enumeration is a short list of named values, used where a number would say nothing. In C# and Lua you write the type, a dot and the value, as in `Key.Space`. In C++ the value has an `e` in front and two colons before it, as in `Key::eSpace`.

## Key

The keys of the keyboard, for [Input](input.md#keyboard). The letters are `A` to `Z`. The digits above the letters are `Alpha0` to `Alpha9`, and those of the number pad are `Keypad0` to `Keypad9`, together with `KeypadEnter`, `KeypadPlus`, `KeypadMinus`, `KeypadMultiply`, `KeypadDivide` and `KeypadPeriod`. The function keys are `F1` to `F12`.

The large keys are `Space`, `Return`, `Escape`, `Tab`, `Backspace` and `CapsLock`, and the ones you hold together with others are `LeftShift`, `RightShift`, `LeftControl`, `RightControl`, `LeftAlt` and `RightAlt`. The arrows are `LeftArrow`, `RightArrow`, `UpArrow` and `DownArrow`, and next to them are `Insert`, `Delete`, `Home`, `End`, `PageUp` and `PageDown`, with `PrintScreen` and `Pause` above.

The signs are named by where they are on an American keyboard: `Minus`, `Equals`, `LeftBracket`, `RightBracket`, `Backslash`, `Semicolon`, `Quote`, `Comma`, `Period`, `Slash` and `BackQuote`.

=== "C#"

    ```csharp
    if (Input.GetKeyDown(Key.Alpha1) || Input.GetKeyDown(Key.Keypad1))
    {
        Debug.Log("One.");
    }
    ```

=== "Lua"

    ```lua
    if Input.GetKeyDown( Key.Alpha1 ) or Input.GetKeyDown( Key.Keypad1 ) then
        Debug.Log( "One." )
    end
    ```

=== "C++"

    ```cpp
    if ( Input::GetKeyDown( Key::eAlpha1 ) || Input::GetKeyDown( Key::eKeypad1 ) ) {
        Debug::Log( "One." );
    }
    ```

## MouseButton

The buttons of the mouse.

| Value | Meaning |
| --- | --- |
| `Left` | The left button |
| `Right` | The right button |
| `Middle` | The wheel when you press it |
| `Back` | The button for going back, on the side |
| `Forward` | The button for going forward, on the side |

=== "C#"

    ```csharp
    if (Input.GetMouseButtonDown(MouseButton.Middle))
    {
        Debug.Log("The wheel was pressed.");
    }
    ```

=== "Lua"

    ```lua
    if Input.GetMouseButtonDown( MouseButton.Middle ) then
        Debug.Log( "The wheel was pressed." )
    end
    ```

=== "C++"

    ```cpp
    if ( Input::GetMouseButtonDown( MouseButton::eMiddle ) ) {
        Debug::Log( "The wheel was pressed." );
    }
    ```

## GamepadButton

The buttons of a gamepad, named by where they are.

| Value | Meaning |
| --- | --- |
| `South` | A on an Xbox controller and the cross on a PlayStation one |
| `East` | B or the circle |
| `West` | X or the square |
| `North` | Y or the triangle |
| `Back` | The small button on the left of the middle |
| `Guide` | The button with the maker's sign |
| `Start` | The small button on the right of the middle |
| `LeftStick` | Pressing the left stick |
| `RightStick` | Pressing the right stick |
| `LeftShoulder` | The upper left shoulder button |
| `RightShoulder` | The upper right shoulder button |
| `DpadUp` | Up on the cross |
| `DpadDown` | Down on the cross |
| `DpadLeft` | Left on the cross |
| `DpadRight` | Right on the cross |

=== "C#"

    ```csharp
    if (Input.GetGamepadButtonDown(GamepadButton.East))
    {
        Debug.Log("Back.");
    }
    ```

=== "Lua"

    ```lua
    if Input.GetGamepadButtonDown( GamepadButton.East ) then
        Debug.Log( "Back." )
    end
    ```

=== "C++"

    ```cpp
    if ( Input::GetGamepadButtonDown( GamepadButton::eEast ) ) {
        Debug::Log( "Back." );
    }
    ```

## GamepadAxis

The sticks and triggers for [Input.GetGamepadAxis](input.md#getgamepadaxis-and-isgamepadconnected).

| Value | Meaning |
| --- | --- |
| `LeftX` | The left stick from left to right |
| `LeftY` | The left stick from down to up |
| `RightX` | The right stick from left to right |
| `RightY` | The right stick from down to up |
| `LeftTrigger` | The left trigger |
| `RightTrigger` | The right trigger |

=== "C#"

    ```csharp
    // Fields: Arm is a SpringArm.
    Arm.Yaw += Input.GetGamepadAxis(GamepadAxis.RightX) * 120 * Time.DeltaTime;
    ```

=== "Lua"

    ```lua
    -- Fields: Arm is a SpringArm.
    self.Arm.Yaw += Input.GetGamepadAxis( GamepadAxis.RightX ) * 120 * Time.DeltaTime
    ```

=== "C++"

    ```cpp
    // Fields: Arm is a SpringArm.
    Arm->SetYaw( Arm->GetYaw() + ( Input::GetGamepadAxis( GamepadAxis::eRightX ) * 120.0f * Time::GetDeltaTime() ) );
    ```

## ComponentType

The types of component that the engine has, for the functions of an [Actor](actors-and-transforms.md#hascomponent-addenginecomponent-and-removeenginecomponent) that take a type as a value. They have the names of the types on the other pages: `Transform`, `Rigidbody`, `Collider`, `HingeJoint`, `SliderJoint`, `DistanceJoint`, `Light`, `Camera`, `AudioSource`, `Animator`, `Ragdoll`, `CharacterController`, `Vehicle`, `Canvas`, `ParticleSystem`, `Text`, `Renderer`, `SpriteRenderer`, `Tilemap`, `Decal`, `VideoPlayer`, `CameraCapture`, `ReflectionProbe`, `Spline`, `Water`, `DryArea`, `SpringArm`, `CameraShakeSource`, `Outline` and `UiDocument`.

=== "C#"

    ```csharp
    var me = Actor;
    Debug.Log(me.HasComponent(ComponentType.Rigidbody) ? "It can fall." : "It stays where it is.");
    ```

=== "Lua"

    ```lua
    local me = self.Actor
    Debug.Log( if me:HasComponent( ComponentType.Rigidbody ) then "It can fall." else "It stays where it is." )
    ```

=== "C++"

    ```cpp
    const auto me{ GetActor() };
    Debug::Log( me.HasComponent( ComponentType::eRigidbody ) ? "It can fall." : "It stays where it is." );
    ```

## AntiAliasing

How much [GameSettings](scenes-and-settings.md#gamesettings) smooths the edges of things, by the number of samples taken for each pixel. More look better and cost more.

| Value | Meaning |
| --- | --- |
| `Off` | No smoothing |
| `Msaa2x` | Two samples |
| `Msaa4x` | Four samples |
| `Msaa8x` | Eight samples |

=== "C#"

    ```csharp
    GameSettings.AntiAliasing = AntiAliasing.Msaa4x;
    ```

=== "Lua"

    ```lua
    GameSettings.AntiAliasing = AntiAliasing.Msaa4x
    ```

=== "C++"

    ```cpp
    GameSettings::SetAntiAliasing( AntiAliasing::eMsaa4x );
    ```

## BehaviourLanguage

In which language the functions of an [Actor](actors-and-transforms.md#hasbehaviour-addbehaviour-and-removebehaviour) look for a behaviour by its name.

| Value | Meaning |
| --- | --- |
| `Any` | All three, which is what you get without it |
| `CSharp` | Only C# |
| `Lua` | Only Lua |
| `Cpp` | Only C++ |

=== "C#"

    ```csharp
    var me = Actor;
    me.AddBehaviour("Spinner", BehaviourLanguage.CSharp);
    ```

=== "Lua"

    ```lua
    local me = self.Actor
    me:AddBehaviour( "Spinner", BehaviourLanguage.CSharp )
    ```

=== "C++"

    ```cpp
    const auto me{ GetActor() };
    me.AddBehaviour( "Spinner", BehaviourLanguage::eCSharp );
    ```

## CanvasElementType

The kinds of element that [Canvas.AddElement](user-interface.md#addelement-setparent-removeelement-and-haselement) can make.

| Value | Meaning |
| --- | --- |
| `Panel` | A filled rectangle |
| `Outline` | The edge of a rectangle |
| `Image` | A picture |
| `Text` | A text |
| `Line` | A line |
| `Button` | A button with its text on it |
| `Toggle` | A switch that is on or off |
| `Slider` | A slider |
| `Dropdown` | A list that opens when it is clicked, with one option on each line of its text |
| `List` | The same as a list that is always open |

=== "C#"

    ```csharp
    // Fields: Hud is a Canvas.
    Hud.AddElement("Retry", CanvasElementType.Button, new Vector2(860, 600), new Vector2(200, 60), "Try again");
    ```

=== "Lua"

    ```lua
    -- Fields: Hud is a Canvas.
    self.Hud:AddElement( "Retry", CanvasElementType.Button, Vector2( 860, 600 ), Vector2( 200, 60 ), "Try again" )
    ```

=== "C++"

    ```cpp
    // Fields: Hud is a Canvas.
    Hud->AddElement( "Retry", CanvasElementType::eButton, Vector2{ 860.0f, 600.0f }, Vector2{ 200.0f, 60.0f }, "Try again" );
    ```

## ForceMode

What the strength of [Rigidbody.AddForce](physics.md#addforce) and `AddTorque` means.

| Value | Meaning |
| --- | --- |
| `Force` | A steady push over the physics step, in newtons |
| `Acceleration` | The same without regard to the mass |
| `Impulse` | A single kick, in newton seconds |
| `VelocityChange` | A single kick without regard to the mass, so a change of the speed in metres per second |

=== "C#"

    ```csharp
    // Fields: Body is a Rigidbody.
    Body.AddForce(Vector3.Up * 3, ForceMode.VelocityChange);
    ```

=== "Lua"

    ```lua
    -- Fields: Body is a Rigidbody.
    self.Body:AddForce( Vector3.Up * 3, ForceMode.VelocityChange )
    ```

=== "C++"

    ```cpp
    // Fields: Body is a Rigidbody.
    Body->AddForce( kUp * 3.0f, ForceMode::eVelocityChange );
    ```

## JointMotorMode

What the motor of a [hinge or a slider](joints.md) does.

| Value | Meaning |
| --- | --- |
| `Off` | Nothing, the joint moves freely |
| `Velocity` | Keeps a speed |
| `Position` | Pulls to a target and holds it |

=== "C#"

    ```csharp
    // Fields: Fan is a HingeJoint.
    Fan.MotorMode = JointMotorMode.Off;
    ```

=== "Lua"

    ```lua
    -- Fields: Fan is a HingeJoint.
    self.Fan.MotorMode = JointMotorMode.Off
    ```

=== "C++"

    ```cpp
    // Fields: Fan is a HingeJoint.
    Fan->SetMotorMode( JointMotorMode::eOff );
    ```

## LightType

The kind of a [Light](rendering-and-effects.md#light).

| Value | Meaning |
| --- | --- |
| `Directional` | Comes from one direction everywhere, as the sun does |
| `Point` | Shines in all directions from a point |
| `Spot` | Shines in a cone |
| `Area` | Shines from a surface |

=== "C#"

    ```csharp
    // Fields: Lamp is a Light.
    if (Lamp.Type == LightType.Spot)
    {
        Lamp.Range = 15;
    }
    ```

=== "Lua"

    ```lua
    -- Fields: Lamp is a Light.
    if self.Lamp.Type == LightType.Spot then
        self.Lamp.Range = 15
    end
    ```

=== "C++"

    ```cpp
    // Fields: Lamp is a Light.
    if ( Lamp->GetType() == LightType::eSpot ) {
        Lamp->SetRange( 15.0f );
    }
    ```

## QualityPreset

The sets of quality values for [GameSettings](scenes-and-settings.md#qualitypreset).

| Value | Meaning |
| --- | --- |
| `Low` | For slow computers |
| `Medium` | In between |
| `High` | For good computers |
| `Ultra` | Everything as good as it gets |
| `Custom` | What it reads as once a single value has been changed |

=== "C#"

    ```csharp
    GameSettings.QualityPreset = QualityPreset.Medium;
    ```

=== "Lua"

    ```lua
    GameSettings.QualityPreset = QualityPreset.Medium
    ```

=== "C++"

    ```cpp
    GameSettings::SetQualityPreset( QualityPreset::eMedium );
    ```

## RagdollMode

Who moves a character with a [Ragdoll](animation.md#mode-and-strength).

| Value | Meaning |
| --- | --- |
| `Animated` | The animation alone |
| `Powered` | The physics, which tries to follow the animation |
| `Limp` | The physics alone, so the character falls |

=== "C#"

    ```csharp
    // Fields: Doll is a Ragdoll.
    Doll.Mode = RagdollMode.Animated;
    ```

=== "Lua"

    ```lua
    -- Fields: Doll is a Ragdoll.
    self.Doll.Mode = RagdollMode.Animated
    ```

=== "C++"

    ```cpp
    // Fields: Doll is a Ragdoll.
    Doll->SetMode( RagdollMode::eAnimated );
    ```

## RecordQuality

How much detail the [Recorder](audio-and-video.md#recorder) keeps. The file grows with it.

| Value | Meaning |
| --- | --- |
| `Low` | A small file |
| `Medium` | In between |
| `High` | A large file |

=== "C#"

    ```csharp
    Recorder.Start("Clips/Preview.mp4", 30, RecordQuality.Low);
    ```

=== "Lua"

    ```lua
    Recorder.Start( "Clips/Preview.mp4", 30, RecordQuality.Low )
    ```

=== "C++"

    ```cpp
    Recorder::Start( "Clips/Preview.mp4", 30, RecordQuality::eLow );
    ```

## ReflectionProbeMode

When a [ReflectionProbe](rendering-and-effects.md#reflectionprobe) takes its picture.

| Value | Meaning |
| --- | --- |
| `Baked` | Once, when the scene loads |
| `Realtime` | While the game runs, as its refresh mode says |

=== "C#"

    ```csharp
    // Fields: Probe is a ReflectionProbe.
    Probe.Mode = ReflectionProbeMode.Baked;
    ```

=== "Lua"

    ```lua
    -- Fields: Probe is a ReflectionProbe.
    self.Probe.Mode = ReflectionProbeMode.Baked
    ```

=== "C++"

    ```cpp
    // Fields: Probe is a ReflectionProbe.
    Probe->SetMode( ReflectionProbeMode::eBaked );
    ```

## ReflectionProbeRefreshMode

When a probe that works in real time takes a new picture.

| Value | Meaning |
| --- | --- |
| `OnAwake` | Once, when the scene loads |
| `EveryFrame` | Over and over, one side at a time |
| `ViaScripting` | Only when a script calls `RenderProbe` |

=== "C#"

    ```csharp
    // Fields: Probe is a ReflectionProbe.
    Probe.RefreshMode = ReflectionProbeRefreshMode.EveryFrame;
    ```

=== "Lua"

    ```lua
    -- Fields: Probe is a ReflectionProbe.
    self.Probe.RefreshMode = ReflectionProbeRefreshMode.EveryFrame
    ```

=== "C++"

    ```cpp
    // Fields: Probe is a ReflectionProbe.
    Probe->SetRefreshMode( ReflectionProbeRefreshMode::eEveryFrame );
    ```

## ReflectionProbeTimeSlicingMode

How a probe that works in real time spreads the six sides of its picture over several frames.

| Value | Meaning |
| --- | --- |
| `IndividualFaces` | One side in each frame, and the reflection changes when all six are done, which is the cheapest |
| `RefilterEachFace` | One side in each frame, and the reflection changes a little in every frame |
| `NoTimeSlicing` | All six sides in one frame, which costs as much as drawing the scene six times |

=== "C#"

    ```csharp
    // Fields: Probe is a ReflectionProbe.
    Probe.TimeSlicingMode = ReflectionProbeTimeSlicingMode.RefilterEachFace;
    ```

=== "Lua"

    ```lua
    -- Fields: Probe is a ReflectionProbe.
    self.Probe.TimeSlicingMode = ReflectionProbeTimeSlicingMode.RefilterEachFace
    ```

=== "C++"

    ```cpp
    // Fields: Probe is a ReflectionProbe.
    Probe->SetTimeSlicingMode( ReflectionProbeTimeSlicingMode::eRefilterEachFace );
    ```

## RenderResolution

The size at which [GameSettings](scenes-and-settings.md#gamesettings) computes the picture before it is scaled to the window.

| Value | Meaning |
| --- | --- |
| `Resolution720p` | 1280 by 720 |
| `Resolution1080p` | 1920 by 1080 |
| `Resolution1440p` | 2560 by 1440 |
| `Resolution2160p` | 3840 by 2160 |

=== "C#"

    ```csharp
    GameSettings.RenderResolution = RenderResolution.Resolution1440p;
    ```

=== "Lua"

    ```lua
    GameSettings.RenderResolution = RenderResolution.Resolution1440p
    ```

=== "C++"

    ```cpp
    GameSettings::SetRenderResolution( RenderResolution::eResolution1440p );
    ```

## SeaState

What the sea is like after [Water.BlendTo](world.md#blendto-and-blendtoasset).

| Value | Meaning |
| --- | --- |
| `Calm` | Hardly a ripple |
| `Breeze` | Small waves |
| `Rough` | High waves |
| `Storm` | Waves of about eight metres |

=== "C#"

    ```csharp
    // Fields: Sea is a Water.
    Sea.BlendTo(SeaState.Calm, 20);
    ```

=== "Lua"

    ```lua
    -- Fields: Sea is a Water.
    self.Sea:BlendTo( SeaState.Calm, 20 )
    ```

=== "C++"

    ```cpp
    // Fields: Sea is a Water.
    Sea->BlendTo( SeaState::eCalm, 20.0f );
    ```

## ShadowQuality

How fine the shadows in [GameSettings](scenes-and-settings.md#gamesettings) are.

| Value | Meaning |
| --- | --- |
| `Low` | Coarse and cheap |
| `Medium` | In between |
| `High` | Fine and expensive |

=== "C#"

    ```csharp
    GameSettings.ShadowQuality = ShadowQuality.Medium;
    ```

=== "Lua"

    ```lua
    GameSettings.ShadowQuality = ShadowQuality.Medium
    ```

=== "C++"

    ```cpp
    GameSettings::SetShadowQuality( ShadowQuality::eMedium );
    ```

## Space

Whose axes [Transform.Translate and Rotate](actors-and-transforms.md#translate-and-rotate) use.

| Value | Meaning |
| --- | --- |
| `Self` | Those of the actor |
| `World` | Those of the world |

=== "C#"

    ```csharp
    Transform.Translate(Vector3.Up * Time.DeltaTime, Space.World);
    ```

=== "Lua"

    ```lua
    self.Transform:Translate( Vector3.Up * Time.DeltaTime, Space.World )
    ```

=== "C++"

    ```cpp
    GetTransform().Translate( kUp * Time::GetDeltaTime(), Space::eWorld );
    ```

## VideoDisplayLook

The kind of screen that a [VideoPlayer](audio-and-video.md#videoplayer) or a [CameraCapture](cameras.md#cameracapture) imitates when the camera comes close.

| Value | Meaning |
| --- | --- |
| `None` | A clean picture |
| `Lcd` | The small stripes of a flat screen |
| `LedWall` | The dots of a wall of lamps |
| `Crt` | The curved glass and the lines of an old tube |

=== "C#"

    ```csharp
    // Fields: Tv is a VideoPlayer.
    Tv.Look = VideoDisplayLook.Lcd;
    ```

=== "Lua"

    ```lua
    -- Fields: Tv is a VideoPlayer.
    self.Tv.Look = VideoDisplayLook.Lcd
    ```

=== "C++"

    ```cpp
    // Fields: Tv is a VideoPlayer.
    Tv->SetLook( VideoDisplayLook::eLcd );
    ```

## WindEmitterKind

The shape of a gust from [Wind.AddEmitter](world.md#addemitter).

| Value | Meaning |
| --- | --- |
| `Radial` | Pushes outwards from its middle, for explosions |
| `Vortex` | Whirls about its direction, for the air below a helicopter |
| `Directional` | Blows along its direction |

=== "C#"

    ```csharp
    Wind.AddEmitter(WindEmitterKind.Directional, Transform.Position, 10, Transform.Forward, 5, 2);
    ```

=== "Lua"

    ```lua
    Wind.AddEmitter( WindEmitterKind.Directional, self.Transform.Position, 10, self.Transform.Forward, 5, 2 )
    ```

=== "C++"

    ```cpp
    Wind::AddEmitter( WindEmitterKind::eDirectional, GetTransform().GetPosition(), 10.0f, GetTransform().GetForward(), 5.0f, 2.0f );
    ```

## WindowMode

How the window of the game shows, for [GameSettings](scenes-and-settings.md#windowmode-setresolution-width-and-height).

| Value | Meaning |
| --- | --- |
| `Windowed` | A normal window |
| `Fullscreen` | The whole screen |
| `Borderless` | A window without an edge that covers the screen |

=== "C#"

    ```csharp
    GameSettings.WindowMode = WindowMode.Fullscreen;
    ```

=== "Lua"

    ```lua
    GameSettings.WindowMode = WindowMode.Fullscreen
    ```

=== "C++"

    ```cpp
    GameSettings::SetWindowMode( WindowMode::eFullscreen );
    ```
