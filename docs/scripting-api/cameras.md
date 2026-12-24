# Cameras

## Camera

The view of the game. An actor with this component is a camera, and moving the actor moves the view.

### FieldOfView, NearClipPlane and FarClipPlane

`FieldOfView` is how much the camera sees from top to bottom, in degrees. A smaller number zooms in. `NearClipPlane` and `FarClipPlane` are the nearest and the farthest distance that is drawn, in metres. Do not make the near one much smaller than you need, or surfaces that lie close together far away may flicker.

=== "C#"

    ```csharp
    float FieldOfView { get; set; }
    float NearClipPlane { get; set; }
    float FarClipPlane { get; set; }
    ```

    ```csharp
    // Fields: View is a Camera.
    View.NearClipPlane = 0.1f;
    View.FarClipPlane = 2000;

    var wanted = Input.GetMouseButton(MouseButton.Right) ? 25 : 60;
    View.FieldOfView = Mathf.Lerp(View.FieldOfView, wanted, 10 * Time.DeltaTime);
    ```

=== "Lua"

    ```lua
    Camera.FieldOfView: number
    Camera.NearClipPlane: number
    Camera.FarClipPlane: number
    ```

    ```lua
    -- Fields: View is a Camera.
    self.View.NearClipPlane = 0.1
    self.View.FarClipPlane = 2000

    local wanted = if Input.GetMouseButton( MouseButton.Right ) then 25 else 60
    self.View.FieldOfView = Mathf.Lerp( self.View.FieldOfView, wanted, 10 * Time.DeltaTime )
    ```

=== "C++"

    ```cpp
    auto GetFieldOfView() -> float;
    auto SetFieldOfView( float value ) -> void;
    auto GetNearClipPlane() -> float;
    auto SetNearClipPlane( float value ) -> void;
    auto GetFarClipPlane() -> float;
    auto SetFarClipPlane( float value ) -> void;
    ```

    ```cpp
    // Fields: View is a Camera.
    View->SetNearClipPlane( 0.1f );
    View->SetFarClipPlane( 2000.0f );

    const auto wanted{ Input::GetMouseButton( MouseButton::eRight ) ? 25 : 60 };
    View->SetFieldOfView( Mathf::Lerp( View->GetFieldOfView(), wanted, 10.0f * Time::GetDeltaTime() ) );
    ```

### IsMain

Whether the game shows what this camera sees. It can only be read, and the main camera is chosen in the editor.

=== "C#"

    ```csharp
    bool IsMain { get; }
    ```

    ```csharp
    // Fields: View is a Camera.
    if (!View.IsMain)
    {
        Debug.LogWarning("The player does not look through this camera.");
    }
    ```

=== "Lua"

    ```lua
    Camera.IsMain: boolean  -- read-only
    ```

    ```lua
    -- Fields: View is a Camera.
    if not self.View.IsMain then
        Debug.LogWarning( "The player does not look through this camera." )
    end
    ```

=== "C++"

    ```cpp
    auto GetIsMain() -> bool;
    ```

    ```cpp
    // Fields: View is a Camera.
    if ( !View->GetIsMain() ) {
        Debug::LogWarning( "The player does not look through this camera." );
    }
    ```

### DepthOfField, FocusDistance, Aperture and FocalLength

With `DepthOfField` on, only things at a certain distance are sharp, as in a photograph. `FocusDistance` is that distance in metres. `Aperture` is the f-number of the lens, and a lower one blurs more, down to what the lens allows. `FocalLength` is the length of the lens in millimetres, and a longer one blurs more too. The last three have an effect only while the first is on.

=== "C#"

    ```csharp
    bool DepthOfField { get; set; }
    float FocusDistance { get; set; }
    float Aperture { get; set; }
    float FocalLength { get; set; }
    ```

    ```csharp
    // Fields: View is a Camera, Subject is an Actor.
    View.DepthOfField = true;
    View.Aperture = 1.8f;
    View.FocalLength = 85;
    View.FocusDistance = Vector3.Distance(View.Transform.Position, Subject.Transform.Position);
    ```

=== "Lua"

    ```lua
    Camera.DepthOfField: boolean
    Camera.FocusDistance: number
    Camera.Aperture: number
    Camera.FocalLength: number
    ```

    ```lua
    -- Fields: View is a Camera, Subject is an Actor.
    self.View.DepthOfField = true
    self.View.Aperture = 1.8
    self.View.FocalLength = 85
    self.View.FocusDistance = Vector3.Distance( self.View.Transform.Position, self.Subject.Transform.Position )
    ```

=== "C++"

    ```cpp
    auto GetDepthOfField() -> bool;
    auto SetDepthOfField( bool value ) -> void;
    auto GetFocusDistance() -> float;
    auto SetFocusDistance( float value ) -> void;
    auto GetAperture() -> float;
    auto SetAperture( float value ) -> void;
    auto GetFocalLength() -> float;
    auto SetFocalLength( float value ) -> void;
    ```

    ```cpp
    // Fields: View is a Camera, Subject is an Actor.
    View->SetDepthOfField( true );
    View->SetAperture( 1.8f );
    View->SetFocalLength( 85.0f );
    View->SetFocusDistance( Distance( View->GetTransform().GetPosition(), Subject->GetTransform()->GetPosition() ) );
    ```

### BladeCount and BladeCurvature

The shape of blurred lights in the background. `BladeCount` is the number of blades of the shutter, from 3 to 16, and so the number of corners. `BladeCurvature` rounds them, from 0 for a sharp polygon to 1 for a circle.

=== "C#"

    ```csharp
    int BladeCount { get; set; }
    float BladeCurvature { get; set; }
    ```

    ```csharp
    // Fields: View is a Camera.
    View.BladeCount = 6;
    View.BladeCurvature = 0.3f;
    ```

=== "Lua"

    ```lua
    Camera.BladeCount: number
    Camera.BladeCurvature: number
    ```

    ```lua
    -- Fields: View is a Camera.
    self.View.BladeCount = 6
    self.View.BladeCurvature = 0.3
    ```

=== "C++"

    ```cpp
    auto GetBladeCount() -> std::int32_t;
    auto SetBladeCount( std::int32_t value ) -> void;
    auto GetBladeCurvature() -> float;
    auto SetBladeCurvature( float value ) -> void;
    ```

    ```cpp
    // Fields: View is a Camera.
    View->SetBladeCount( 6 );
    View->SetBladeCurvature( 0.3f );
    ```

## SpringArm

A camera that follows a character, ready made. Put it on the actor of the camera. It holds the camera behind a target at the end of an arm, moves it closer when a wall is in the way, and lets it trail a little behind the movement. It places the camera after every `LateUpdate`, so do not move that actor yourself.

### Target, ArmLength and ShoulderOffset

`Target` is the actor to follow, and with nothing it follows nothing. `ArmLength` is how far behind the camera is, in metres, within the range set in the Inspector. `ShoulderOffset` is how far it sits to the side.

=== "C#"

    ```csharp
    Actor? Target { get; set; }
    float ArmLength { get; set; }
    float ShoulderOffset { get; set; }
    ```

    ```csharp
    // Fields: Arm is a SpringArm, Player is an Actor.
    Arm.Target = Player;
    Arm.ArmLength = 4;
    Arm.ShoulderOffset = 0.5f;
    ```

=== "Lua"

    ```lua
    SpringArm.Target: Actor?
    SpringArm.ArmLength: number
    SpringArm.ShoulderOffset: number
    ```

    ```lua
    -- Fields: Arm is a SpringArm, Player is an Actor.
    self.Arm.Target = self.Player
    self.Arm.ArmLength = 4
    self.Arm.ShoulderOffset = 0.5
    ```

=== "C++"

    ```cpp
    auto GetTarget() -> std::optional<Actor>;
    auto SetTarget( const Actor *value ) -> void;
    auto GetArmLength() -> float;
    auto SetArmLength( float value ) -> void;
    auto GetShoulderOffset() -> float;
    auto SetShoulderOffset( float value ) -> void;
    ```

    ```cpp
    // Fields: Arm is a SpringArm, Player is an Actor.
    Arm->SetTarget( &*Player );
    Arm->SetArmLength( 4.0f );
    Arm->SetShoulderOffset( 0.5f );
    ```

### Orbit, Zoom, RotationSpeed and ZoomSensitivity

`Orbit` turns the arm around the target by a movement of the mouse in pixels, so you pass it `Input.MouseDelta` in every frame. `Zoom` changes the length of the arm by steps of the wheel, and a positive number comes closer. `RotationSpeed` and `ZoomSensitivity` multiply the two, and belong in an options menu.

=== "C#"

    ```csharp
    void Orbit(Vector2 mouseDelta)
    void Zoom(float notches)
    float RotationSpeed { get; set; }
    float ZoomSensitivity { get; set; }
    ```

    ```csharp
    // Fields: Arm is a SpringArm.
    private void Start()
    {
        Arm.RotationSpeed = 1.2f;
        Arm.ZoomSensitivity = 0.5f;
    }

    private void Update()
    {
        Arm.Orbit(Input.MouseDelta);
        Arm.Zoom(Input.MouseScrollDelta.Y);
    }
    ```

=== "Lua"

    ```lua
    SpringArm:Orbit( mouseDelta: Vector2 )
    SpringArm:Zoom( notches: number )
    SpringArm.RotationSpeed: number
    SpringArm.ZoomSensitivity: number
    ```

    ```lua
    -- Fields: Arm is a SpringArm.
    function PlayerCamera:Start()
        self.Arm.RotationSpeed = 1.2
        self.Arm.ZoomSensitivity = 0.5
    end

    function PlayerCamera:Update()
        self.Arm:Orbit( Input.MouseDelta )
        self.Arm:Zoom( Input.MouseScrollDelta.Y )
    end
    ```

=== "C++"

    ```cpp
    auto Orbit( const Vector2 &mouseDelta ) -> void;
    auto Zoom( float notches ) -> void;
    auto GetRotationSpeed() -> float;
    auto SetRotationSpeed( float value ) -> void;
    auto GetZoomSensitivity() -> float;
    auto SetZoomSensitivity( float value ) -> void;
    ```

    ```cpp
    // Fields: Arm is a SpringArm.
    auto PlayerCamera::Start() -> void {
        Arm->SetRotationSpeed( 1.2f );
        Arm->SetZoomSensitivity( 0.5f );
    }

    auto PlayerCamera::Update() -> void {
        Arm->Orbit( Input::GetMouseDelta() );
        Arm->Zoom( Input::GetMouseScrollDelta().mY );
    }
    ```

### Yaw, Pitch and Roll

The direction of the arm as angles in degrees. `Yaw` is around the vertical, `Pitch` is up and down, where a negative number looks down, and `Roll` tilts the picture to the side, with a positive number leaning it to the right. Set them to place the camera at the start of a level, and read `Yaw` to make forwards mean away from the camera.

=== "C#"

    ```csharp
    float Yaw { get; set; }
    float Pitch { get; set; }
    float Roll { get; set; }
    ```

    ```csharp
    // Fields: Arm is a SpringArm, Body is a CharacterController.
    if (Input.GetKeyDown(Key.Home))
    {
        Arm.Yaw = Transform.EulerAngles.Y;
        Arm.Pitch = -15;
    }

    // Lean into the walk, and walk away from the camera.
    Arm.Roll = Input.GetAxis("Horizontal") * 2;
    var walk = new Vector3(Input.GetAxis("Horizontal"), 0, Input.GetAxis("Vertical"));
    Body.Move(Quaternion.Euler(0, Arm.Yaw, 0) * walk * 5);
    ```

=== "Lua"

    ```lua
    SpringArm.Yaw: number
    SpringArm.Pitch: number
    SpringArm.Roll: number
    ```

    ```lua
    -- Fields: Arm is a SpringArm, Body is a CharacterController.
    if Input.GetKeyDown( Key.Home ) then
        self.Arm.Yaw = self.Transform.EulerAngles.Y
        self.Arm.Pitch = -15
    end

    -- Lean into the walk, and walk away from the camera.
    self.Arm.Roll = Input.GetAxis( "Horizontal" ) * 2
    local walk = Vector3( Input.GetAxis( "Horizontal" ), 0, Input.GetAxis( "Vertical" ) )
    self.Body:Move( Quaternion.Euler( 0, self.Arm.Yaw, 0 ) * walk * 5 )
    ```

=== "C++"

    ```cpp
    auto GetYaw() -> float;
    auto SetYaw( float value ) -> void;
    auto GetPitch() -> float;
    auto SetPitch( float value ) -> void;
    auto GetRoll() -> float;
    auto SetRoll( float value ) -> void;
    ```

    ```cpp
    // Fields: Arm is a SpringArm, Body is a CharacterController.
    if ( Input::GetKeyDown( Key::eHome ) ) {
        Arm->SetYaw( GetTransform().GetEulerAngles().mY );
        Arm->SetPitch( -15.0f );
    }

    // Lean into the walk, and walk away from the camera.
    Arm->SetRoll( Input::GetAxis( "Horizontal" ) * 2.0f );
    const auto walk{ Vector3{ Input::GetAxis( "Horizontal" ), 0.0f, Input::GetAxis( "Vertical" ) } };
    Body->Move( Euler( Vector3{ 0.0f, Arm->GetYaw(), 0.0f } ) * walk * 5.0f );
    ```

### RightShoulder and SwapShoulder

`RightShoulder` is whether the camera looks over the right shoulder of the target, and false is the left. `SwapShoulder` moves it to the other side.

=== "C#"

    ```csharp
    bool RightShoulder { get; set; }
    void SwapShoulder()
    ```

    ```csharp
    // Fields: Arm is a SpringArm.
    private void Start()
    {
        Arm.RightShoulder = true;
    }

    private void Update()
    {
        if (Input.GetKeyDown(Key.V))
        {
            Arm.SwapShoulder();
        }
    }
    ```

=== "Lua"

    ```lua
    SpringArm.RightShoulder: boolean
    SpringArm:SwapShoulder()
    ```

    ```lua
    -- Fields: Arm is a SpringArm.
    function PlayerCamera:Start()
        self.Arm.RightShoulder = true
    end

    function PlayerCamera:Update()
        if Input.GetKeyDown( Key.V ) then
            self.Arm:SwapShoulder()
        end
    end
    ```

=== "C++"

    ```cpp
    auto GetRightShoulder() -> bool;
    auto SetRightShoulder( bool value ) -> void;
    auto SwapShoulder() -> void;
    ```

    ```cpp
    // Fields: Arm is a SpringArm.
    auto PlayerCamera::Start() -> void {
        Arm->SetRightShoulder( true );
    }

    auto PlayerCamera::Update() -> void {
        if ( Input::GetKeyDown( Key::eV ) ) {
            Arm->SwapShoulder();
        }
    }
    ```

### Aiming and GetAimPoint

While `Aiming` is true the camera moves in to the closer view that is set up in the Inspector for aiming. `GetAimPoint` is the place in the world under the middle of the screen, which is where a shot should go, because the camera sits beside the character and not in front of the gun. Its parameter is how far to look, 200 metres if you do not say, and with nothing in the way you get the place at that distance.

=== "C#"

    ```csharp
    bool Aiming { get; set; }
    Vector3 GetAimPoint(float maxDistance = 200)
    ```

    ```csharp
    // Fields: Arm is a SpringArm, Muzzle is a Transform.
    Arm.Aiming = Input.GetMouseButton(MouseButton.Right);

    if (Input.GetMouseButtonDown(MouseButton.Left))
    {
        var direction = Arm.GetAimPoint() - Muzzle.Position;
        Debug.DrawRay(Muzzle.Position, direction, Color.Red, 1);
    }
    ```

=== "Lua"

    ```lua
    SpringArm.Aiming: boolean
    SpringArm:GetAimPoint( maxDistance: number? ) -> Vector3
    ```

    ```lua
    -- Fields: Arm is a SpringArm, Muzzle is a Transform.
    self.Arm.Aiming = Input.GetMouseButton( MouseButton.Right )

    if Input.GetMouseButtonDown( MouseButton.Left ) then
        local direction = self.Arm:GetAimPoint() - self.Muzzle.Position
        Debug.DrawRay( self.Muzzle.Position, direction, Color.Red, 1 )
    end
    ```

=== "C++"

    ```cpp
    auto GetAiming() -> bool;
    auto SetAiming( bool value ) -> void;
    auto GetAimPoint( float maxDistance = 200.0f ) -> Vector3;
    ```

    ```cpp
    // Fields: Arm is a SpringArm, Muzzle is a Transform.
    Arm->SetAiming( Input::GetMouseButton( MouseButton::eRight ) );

    if ( Input::GetMouseButtonDown( MouseButton::eLeft ) ) {
        const auto direction{ Arm->GetAimPoint() - Muzzle->GetPosition() };
        Debug::DrawRay( Muzzle->GetPosition(), direction, Color{ 1.0f, 0.0f, 0.0f, 1.0f }, 1.0f );
    }
    ```

### FieldOfView

The field of view while not aiming, in degrees. Zero leaves the camera its own.

=== "C#"

    ```csharp
    float FieldOfView { get; set; }
    ```

    ```csharp
    // Fields: Arm is a SpringArm.
    Arm.FieldOfView = Input.GetKey(Key.LeftShift) ? 75 : 65;
    ```

=== "Lua"

    ```lua
    SpringArm.FieldOfView: number
    ```

    ```lua
    -- Fields: Arm is a SpringArm.
    self.Arm.FieldOfView = if Input.GetKey( Key.LeftShift ) then 75 else 65
    ```

=== "C++"

    ```cpp
    auto GetFieldOfView() -> float;
    auto SetFieldOfView( float value ) -> void;
    ```

    ```cpp
    // Fields: Arm is a SpringArm.
    Arm->SetFieldOfView( Input::GetKey( Key::eLeftShift ) ? 75.0f : 65.0f );
    ```

## CameraShake

Shakes the picture for hits, landings and explosions. It moves only the view and never the actor of the camera, so nothing drifts away. This one is a single ready-made jolt that you can start from anywhere. For a shake that you design yourself and that comes from a place, use [CameraShakeSource](#camerashakesource).

### Play, StopAll and IsShaking

`Play` starts a shake. The first parameter is how strong it is, where one is a firm jolt, and the second how long it lasts, in seconds of game time. Without them you get one and half a second, and a length of zero shakes until you stop it. `StopAll` lets every shake fade out, or ends them at once when you pass true. `IsShaking` is whether any is going on.

=== "C#"

    ```csharp
    static void Play(float intensity = 1, float duration = 0.5f)
    static void StopAll(bool immediately = false)
    static bool IsShaking()
    ```

    ```csharp
    private void OnCollisionEnter(Collision collision)
    {
        if (!CameraShake.IsShaking())
        {
            CameraShake.Play(collision.RelativeVelocity.Magnitude / 10, 0.3f);
        }
    }

    private void OnDisable()
    {
        CameraShake.StopAll(true);
    }
    ```

=== "Lua"

    ```lua
    CameraShake.Play( intensity: number?, duration: number? )
    CameraShake.StopAll( immediately: boolean? )
    CameraShake.IsShaking() -> boolean
    ```

    ```lua
    function Player:OnCollisionEnter( collision )
        if not CameraShake.IsShaking() then
            CameraShake.Play( collision.RelativeVelocity.Magnitude / 10, 0.3 )
        end
    end

    function Player:OnDisable()
        CameraShake.StopAll( true )
    end
    ```

=== "C++"

    ```cpp
    static auto Play( float intensity = 1.0f, float duration = 0.5f ) -> void;
    static auto StopAll( bool immediately = false ) -> void;
    static auto IsShaking() -> bool;
    ```

    ```cpp
    auto Player::OnCollisionEnter( const Collision &collision ) -> void {
        if ( !CameraShake::IsShaking() ) {
            CameraShake::Play( Magnitude( collision.mRelativeVelocity ) / 10.0f, 0.3f );
        }
    }

    auto Player::OnDisable() -> void {
        CameraShake::StopAll( true );
    }
    ```

## CameraShakeSource

A shake with its own pattern, put together in the Inspector, that comes from the place of its actor and gets weaker with the distance to the main camera.

### Play, Stop and IsPlaying

`Play` starts the shake, multiplied by a number if you give one. Shakes that are already going on continue, so several explosions add up. `Stop` fades out the shakes of this source, or ends them at once when you pass true. `IsPlaying` is whether one of them is still going on.

=== "C#"

    ```csharp
    void Play(float scale = 1)
    void Stop(bool immediately = false)
    bool IsPlaying { get; }
    ```

    ```csharp
    // Fields: Rumble is a CameraShakeSource.
    private void OnTriggerEnter(Collider other)
    {
        if (!Rumble.IsPlaying)
        {
            Rumble.Play(1.5f);
        }
    }

    private void OnTriggerExit(Collider other)
    {
        Rumble.Stop();
    }
    ```

=== "Lua"

    ```lua
    CameraShakeSource:Play( scale: number? )
    CameraShakeSource:Stop( immediately: boolean? )
    CameraShakeSource.IsPlaying: boolean  -- read-only
    ```

    ```lua
    -- Fields: Rumble is a CameraShakeSource.
    function Volcano:OnTriggerEnter( other )
        if not self.Rumble.IsPlaying then
            self.Rumble:Play( 1.5 )
        end
    end

    function Volcano:OnTriggerExit( other )
        self.Rumble:Stop()
    end
    ```

=== "C++"

    ```cpp
    auto Play( float scale = 1.0f ) -> void;
    auto Stop( bool immediately = false ) -> void;
    auto GetIsPlaying() -> bool;
    ```

    ```cpp
    // Fields: Rumble is a CameraShakeSource.
    auto Volcano::OnTriggerEnter( const Collider & ) -> void {
        if ( !Rumble->GetIsPlaying() ) {
            Rumble->Play( 1.5f );
        }
    }

    auto Volcano::OnTriggerExit( const Collider & ) -> void {
        Rumble->Stop();
    }
    ```

### Scale, Duration and PlayOnStart

`Scale` multiplies the strength of every shake of this source. `Duration` is how long one lasts, in seconds, and zero goes on until you stop it. `PlayOnStart` is whether the shake begins by itself when Play starts.

=== "C#"

    ```csharp
    float Scale { get; set; }
    float Duration { get; set; }
    bool PlayOnStart { get; set; }
    ```

    ```csharp
    // Fields: Engine is a CameraShakeSource.
    Engine.Scale = 0.2f;
    Engine.Duration = 0;
    Debug.Log(Engine.PlayOnStart ? "Shakes from the beginning." : "Waits for Play.");
    ```

=== "Lua"

    ```lua
    CameraShakeSource.Scale: number
    CameraShakeSource.Duration: number
    CameraShakeSource.PlayOnStart: boolean
    ```

    ```lua
    -- Fields: Engine is a CameraShakeSource.
    self.Engine.Scale = 0.2
    self.Engine.Duration = 0
    Debug.Log( if self.Engine.PlayOnStart then "Shakes from the beginning." else "Waits for Play." )
    ```

=== "C++"

    ```cpp
    auto GetScale() -> float;
    auto SetScale( float value ) -> void;
    auto GetDuration() -> float;
    auto SetDuration( float value ) -> void;
    auto GetPlayOnStart() -> bool;
    auto SetPlayOnStart( bool value ) -> void;
    ```

    ```cpp
    // Fields: Engine is a CameraShakeSource.
    Engine->SetScale( 0.2f );
    Engine->SetDuration( 0.0f );
    Debug::Log( Engine->GetPlayOnStart() ? "Shakes from the beginning." : "Waits for Play." );
    ```

### InnerRadius, OuterRadius and Falloff

Within `InnerRadius`, in metres, the camera feels all of the shake, and beyond `OuterRadius` nothing. An outer radius of zero reaches everywhere at full strength. `Falloff` is how it drops between the two: one is even, and a higher number drops sooner.

=== "C#"

    ```csharp
    float InnerRadius { get; set; }
    float OuterRadius { get; set; }
    float Falloff { get; set; }
    ```

    ```csharp
    // Fields: Blast is a CameraShakeSource.
    Blast.InnerRadius = 5;
    Blast.OuterRadius = 40;
    Blast.Falloff = 2;
    Blast.Play();
    ```

=== "Lua"

    ```lua
    CameraShakeSource.InnerRadius: number
    CameraShakeSource.OuterRadius: number
    CameraShakeSource.Falloff: number
    ```

    ```lua
    -- Fields: Blast is a CameraShakeSource.
    self.Blast.InnerRadius = 5
    self.Blast.OuterRadius = 40
    self.Blast.Falloff = 2
    self.Blast:Play()
    ```

=== "C++"

    ```cpp
    auto GetInnerRadius() -> float;
    auto SetInnerRadius( float value ) -> void;
    auto GetOuterRadius() -> float;
    auto SetOuterRadius( float value ) -> void;
    auto GetFalloff() -> float;
    auto SetFalloff( float value ) -> void;
    ```

    ```cpp
    // Fields: Blast is a CameraShakeSource.
    Blast->SetInnerRadius( 5.0f );
    Blast->SetOuterRadius( 40.0f );
    Blast->SetFalloff( 2.0f );
    Blast->Play();
    ```

## CameraCapture

Shows the picture of another camera on the mesh of this actor. It makes security monitors, mirrors and portals. How the screen looks is described by a video material, as for the [VideoPlayer](audio-and-video.md#videoplayer), and what you change here applies to this screen only and is not saved.

### Camera, FrameRate and PathTraced

`Camera` is the actor whose camera is shown. With nothing, the mesh shows its own material. `FrameRate` is how many pictures a second are drawn, from 1 to 120. Every one of them costs as much as drawing the scene once more, so keep it low. A monitor looks right with ten. `PathTraced` draws them with the path tracer, which is exact and slow.

=== "C#"

    ```csharp
    Actor? Camera { get; set; }
    int FrameRate { get; set; }
    bool PathTraced { get; set; }
    ```

    ```csharp
    // Fields: Monitor is a CameraCapture, Hallway is an Actor.
    Monitor.Camera = Hallway;
    Monitor.FrameRate = 10;
    Monitor.PathTraced = false;
    ```

=== "Lua"

    ```lua
    CameraCapture.Camera: Actor?
    CameraCapture.FrameRate: number
    CameraCapture.PathTraced: boolean
    ```

    ```lua
    -- Fields: Monitor is a CameraCapture, Hallway is an Actor.
    self.Monitor.Camera = self.Hallway
    self.Monitor.FrameRate = 10
    self.Monitor.PathTraced = false
    ```

=== "C++"

    ```cpp
    auto GetCamera() -> std::optional<Actor>;
    auto SetCamera( const Actor *value ) -> void;
    auto GetFrameRate() -> std::int32_t;
    auto SetFrameRate( std::int32_t value ) -> void;
    auto GetPathTraced() -> bool;
    auto SetPathTraced( bool value ) -> void;
    ```

    ```cpp
    // Fields: Monitor is a CameraCapture, Hallway is an Actor.
    Monitor->SetCamera( &*Hallway );
    Monitor->SetFrameRate( 10 );
    Monitor->SetPathTraced( false );
    ```

### Brightness, Tint, Saturation and Look

`Brightness` is how bright white is on the screen, in nits. A monitor has about 250. `Tint` multiplies the colours, `Saturation` goes from 0 for grey to 1 for the colours as they are and above, and `Look` is the kind of screen that you see when you come close, with the values of [VideoDisplayLook](enumerations.md#videodisplaylook).

=== "C#"

    ```csharp
    float Brightness { get; set; }
    Color Tint { get; set; }
    float Saturation { get; set; }
    VideoDisplayLook Look { get; set; }
    ```

    ```csharp
    // Fields: Monitor is a CameraCapture.
    Monitor.Brightness = 200;
    Monitor.Tint = new Color(0.7f, 1, 0.8f, 1);
    Monitor.Saturation = 0.2f;
    Monitor.Look = VideoDisplayLook.Crt;
    ```

=== "Lua"

    ```lua
    CameraCapture.Brightness: number
    CameraCapture.Tint: Color
    CameraCapture.Saturation: number
    CameraCapture.Look: VideoDisplayLook
    ```

    ```lua
    -- Fields: Monitor is a CameraCapture.
    self.Monitor.Brightness = 200
    self.Monitor.Tint = Color( 0.7, 1, 0.8, 1 )
    self.Monitor.Saturation = 0.2
    self.Monitor.Look = VideoDisplayLook.Crt
    ```

=== "C++"

    ```cpp
    auto GetBrightness() -> float;
    auto SetBrightness( float value ) -> void;
    auto GetTint() -> Color;
    auto SetTint( const Color &value ) -> void;
    auto GetSaturation() -> float;
    auto SetSaturation( float value ) -> void;
    auto GetLook() -> VideoDisplayLook;
    auto SetLook( VideoDisplayLook value ) -> void;
    ```

    ```cpp
    // Fields: Monitor is a CameraCapture.
    Monitor->SetBrightness( 200.0f );
    Monitor->SetTint( Color{ 0.7f, 1.0f, 0.8f, 1.0f } );
    Monitor->SetSaturation( 0.2f );
    Monitor->SetLook( VideoDisplayLook::eCrt );
    ```

### Material and ResetMaterial

`Material` is the path of the video material to use, and an empty text is the built-in screen. Setting it drops the changes made with the members above. `ResetMaterial` also drops them and goes back to the material as it was made.

=== "C#"

    ```csharp
    string Material { get; set; }
    void ResetMaterial()
    ```

    ```csharp
    // Fields: Monitor is a CameraCapture.
    if (Input.GetKeyDown(Key.M))
    {
        Monitor.Material = "Assets/Materials/OldMonitor.mktmtl";
    }

    if (Input.GetKeyDown(Key.N))
    {
        Monitor.ResetMaterial();
    }
    ```

=== "Lua"

    ```lua
    CameraCapture.Material: string
    CameraCapture:ResetMaterial()
    ```

    ```lua
    -- Fields: Monitor is a CameraCapture.
    if Input.GetKeyDown( Key.M ) then
        self.Monitor.Material = "Assets/Materials/OldMonitor.mktmtl"
    end

    if Input.GetKeyDown( Key.N ) then
        self.Monitor:ResetMaterial()
    end
    ```

=== "C++"

    ```cpp
    auto GetMaterial() -> std::string;
    auto SetMaterial( std::string_view value ) -> void;
    auto ResetMaterial() -> void;
    ```

    ```cpp
    // Fields: Monitor is a CameraCapture.
    if ( Input::GetKeyDown( Key::eM ) ) {
        Monitor->SetMaterial( "Assets/Materials/OldMonitor.mktmtl" );
    }

    if ( Input::GetKeyDown( Key::eN ) ) {
        Monitor->ResetMaterial();
    }
    ```
