# Joints

A joint ties two bodies together and leaves them only a certain freedom: a hinge lets them turn, a slider lets them slide, and a distance joint keeps them within a certain distance. You add a joint to an actor in the Inspector, and a script can then change it while the game runs. A change takes effect at the next step of the physics.

The three have the same first part. It is described once here, with a hinge as the example, and works in the same way for the other two.

## What all joints have

### Enabled and BreakForce

`Enabled` is whether the joint holds. A joint that is switched off lets its bodies go. `BreakForce` is how much it can take, in newtons. When it would have to hold more, it switches itself off and the actor gets the message [OnJointBreak](scripts.md#onjointbreak). Zero means that it never breaks. To repair a broken joint, set `Enabled` to true again.

=== "C#"

    ```csharp
    bool Enabled { get; set; }
    float BreakForce { get; set; }
    bool Enabled { get; set; }
    float BreakForce { get; set; }
    bool Enabled { get; set; }
    float BreakForce { get; set; }
    ```

    ```csharp
    // Fields: Hinge is a HingeJoint, Drawer is a SliderJoint, Rope is a DistanceJoint.
    Hinge.BreakForce = 800;
    Drawer.BreakForce = 0;
    Rope.BreakForce = 1500;

    if (Input.GetKeyDown(Key.X))
    {
        // Cut the rope, and hold the rest.
        Rope.Enabled = false;
        Hinge.Enabled = true;
        Drawer.Enabled = true;
    }
    ```

=== "Lua"

    ```lua
    HingeJoint.Enabled: boolean
    HingeJoint.BreakForce: number
    SliderJoint.Enabled: boolean
    SliderJoint.BreakForce: number
    DistanceJoint.Enabled: boolean
    DistanceJoint.BreakForce: number
    ```

    ```lua
    -- Fields: Hinge is a HingeJoint, Drawer is a SliderJoint, Rope is a DistanceJoint.
    self.Hinge.BreakForce = 800
    self.Drawer.BreakForce = 0
    self.Rope.BreakForce = 1500

    if Input.GetKeyDown( Key.X ) then
        -- Cut the rope, and hold the rest.
        self.Rope.Enabled = false
        self.Hinge.Enabled = true
        self.Drawer.Enabled = true
    end
    ```

=== "C++"

    ```cpp
    auto GetEnabled() -> bool;
    auto SetEnabled( bool value ) -> void;
    auto GetBreakForce() -> float;
    auto SetBreakForce( float value ) -> void;
    auto GetEnabled() -> bool;
    auto SetEnabled( bool value ) -> void;
    auto GetBreakForce() -> float;
    auto SetBreakForce( float value ) -> void;
    auto GetEnabled() -> bool;
    auto SetEnabled( bool value ) -> void;
    auto GetBreakForce() -> float;
    auto SetBreakForce( float value ) -> void;
    ```

    ```cpp
    // Fields: Hinge is a HingeJoint, Drawer is a SliderJoint, Rope is a DistanceJoint.
    Hinge->SetBreakForce( 800.0f );
    Drawer->SetBreakForce( 0.0f );
    Rope->SetBreakForce( 1500.0f );

    if ( Input::GetKeyDown( Key::eX ) ) {
        // Cut the rope, and hold the rest.
        Rope->SetEnabled( false );
        Hinge->SetEnabled( true );
        Drawer->SetEnabled( true );
    }
    ```

### BodyA and BodyB

The two actors that are tied together, each with a rigidbody. A joint needs the first one. When the second one is empty, the first is tied to the world, as a lamp is to the ceiling. In C++ you set them with a pointer.

=== "C#"

    ```csharp
    Actor? BodyA { get; set; }
    Actor? BodyB { get; set; }
    Actor? BodyA { get; set; }
    Actor? BodyB { get; set; }
    Actor? BodyA { get; set; }
    Actor? BodyB { get; set; }
    ```

    ```csharp
    // Fields: Hook and Crate are Actors, Rope is a DistanceJoint, Door is a HingeJoint, Drawer is a SliderJoint.
    Rope.BodyA = Hook;
    Rope.BodyB = Crate;

    // Tied to the world.
    Door.BodyB = null;
    Drawer.BodyB = null;

    if (Door.BodyA is null || Drawer.BodyA is null)
    {
        Debug.LogWarning("A joint needs its first body.");
    }
    ```

=== "Lua"

    ```lua
    HingeJoint.BodyA: Actor?
    HingeJoint.BodyB: Actor?
    SliderJoint.BodyA: Actor?
    SliderJoint.BodyB: Actor?
    DistanceJoint.BodyA: Actor?
    DistanceJoint.BodyB: Actor?
    ```

    ```lua
    -- Fields: Hook and Crate are Actors, Rope is a DistanceJoint, Door is a HingeJoint, Drawer is a SliderJoint.
    self.Rope.BodyA = self.Hook
    self.Rope.BodyB = self.Crate

    -- Tied to the world.
    self.Door.BodyB = nil
    self.Drawer.BodyB = nil

    if self.Door.BodyA == nil or self.Drawer.BodyA == nil then
        Debug.LogWarning( "A joint needs its first body." )
    end
    ```

=== "C++"

    ```cpp
    auto GetBodyA() -> std::optional<Actor>;
    auto SetBodyA( const Actor *value ) -> void;
    auto GetBodyB() -> std::optional<Actor>;
    auto SetBodyB( const Actor *value ) -> void;
    auto GetBodyA() -> std::optional<Actor>;
    auto SetBodyA( const Actor *value ) -> void;
    auto GetBodyB() -> std::optional<Actor>;
    auto SetBodyB( const Actor *value ) -> void;
    auto GetBodyA() -> std::optional<Actor>;
    auto SetBodyA( const Actor *value ) -> void;
    auto GetBodyB() -> std::optional<Actor>;
    auto SetBodyB( const Actor *value ) -> void;
    ```

    ```cpp
    // Fields: Hook and Crate are Actors, Rope is a DistanceJoint, Door is a HingeJoint, Drawer is a SliderJoint.
    Rope->SetBodyA( &*Hook );
    Rope->SetBodyB( &*Crate );

    // Tied to the world.
    Door->SetBodyB( nullptr );
    Drawer->SetBodyB( nullptr );

    if ( !Door->GetBodyA() || !Drawer->GetBodyA() ) {
        Debug::LogWarning( "A joint needs its first body." );
    }
    ```

### AnchorA and AnchorB

The points where the joint holds the two bodies, each in the space of its body, in metres and without its scale. When the second body is empty, `AnchorB` is a place in the world.

=== "C#"

    ```csharp
    Vector3 AnchorA { get; set; }
    Vector3 AnchorB { get; set; }
    Vector3 AnchorA { get; set; }
    Vector3 AnchorB { get; set; }
    Vector3 AnchorA { get; set; }
    Vector3 AnchorB { get; set; }
    ```

    ```csharp
    // Fields: Rope is a DistanceJoint, Door is a HingeJoint, Drawer is a SliderJoint.
    // From the bottom of the hook to the lid of the crate.
    Rope.AnchorA = new Vector3(0, -0.5f, 0);
    Rope.AnchorB = new Vector3(0, 0.5f, 0);

    // The edge of the door, and the frame it hangs in.
    Door.AnchorA = new Vector3(-0.5f, 0, 0);
    Door.AnchorB = new Vector3(3, 1, 0);

    Drawer.AnchorA = Vector3.Zero;
    Drawer.AnchorB = Drawer.AnchorA;
    ```

=== "Lua"

    ```lua
    HingeJoint.AnchorA: Vector3
    HingeJoint.AnchorB: Vector3
    SliderJoint.AnchorA: Vector3
    SliderJoint.AnchorB: Vector3
    DistanceJoint.AnchorA: Vector3
    DistanceJoint.AnchorB: Vector3
    ```

    ```lua
    -- Fields: Rope is a DistanceJoint, Door is a HingeJoint, Drawer is a SliderJoint.
    -- From the bottom of the hook to the lid of the crate.
    self.Rope.AnchorA = Vector3( 0, -0.5, 0 )
    self.Rope.AnchorB = Vector3( 0, 0.5, 0 )

    -- The edge of the door, and the frame it hangs in.
    self.Door.AnchorA = Vector3( -0.5, 0, 0 )
    self.Door.AnchorB = Vector3( 3, 1, 0 )

    self.Drawer.AnchorA = Vector3.Zero
    self.Drawer.AnchorB = self.Drawer.AnchorA
    ```

=== "C++"

    ```cpp
    auto GetAnchorA() -> Vector3;
    auto SetAnchorA( const Vector3 &value ) -> void;
    auto GetAnchorB() -> Vector3;
    auto SetAnchorB( const Vector3 &value ) -> void;
    auto GetAnchorA() -> Vector3;
    auto SetAnchorA( const Vector3 &value ) -> void;
    auto GetAnchorB() -> Vector3;
    auto SetAnchorB( const Vector3 &value ) -> void;
    auto GetAnchorA() -> Vector3;
    auto SetAnchorA( const Vector3 &value ) -> void;
    auto GetAnchorB() -> Vector3;
    auto SetAnchorB( const Vector3 &value ) -> void;
    ```

    ```cpp
    // Fields: Rope is a DistanceJoint, Door is a HingeJoint, Drawer is a SliderJoint.
    // From the bottom of the hook to the lid of the crate.
    Rope->SetAnchorA( Vector3{ 0.0f, -0.5f, 0.0f } );
    Rope->SetAnchorB( Vector3{ 0.0f, 0.5f, 0.0f } );

    // The edge of the door, and the frame it hangs in.
    Door->SetAnchorA( Vector3{ -0.5f, 0.0f, 0.0f } );
    Door->SetAnchorB( Vector3{ 3.0f, 1.0f, 0.0f } );

    Drawer->SetAnchorA( Vector3{} );
    Drawer->SetAnchorB( Drawer->GetAnchorA() );
    ```

## HingeJoint

Doors, wheels, flaps and pendulums. The second body turns against the first about a single axis. All angles are in degrees and are those of the second body, as seen from the first.

### Angle, MinAngle and MaxAngle

`Angle` is how far the hinge is turned now, and can only be read. `MinAngle` and `MaxAngle` are how far it can turn in either direction, between -180 and 180. With -180 and 180 it turns freely, as a wheel does.

=== "C#"

    ```csharp
    float Angle { get; }
    float MinAngle { get; set; }
    float MaxAngle { get; set; }
    ```

    ```csharp
    // Fields: Door is a HingeJoint.
    Door.MinAngle = 0;
    Door.MaxAngle = 110;

    if (Door.Angle > 100)
    {
        Debug.Log("The door is wide open.");
    }
    ```

=== "Lua"

    ```lua
    HingeJoint.Angle: number  -- read-only
    HingeJoint.MinAngle: number
    HingeJoint.MaxAngle: number
    ```

    ```lua
    -- Fields: Door is a HingeJoint.
    self.Door.MinAngle = 0
    self.Door.MaxAngle = 110

    if self.Door.Angle > 100 then
        Debug.Log( "The door is wide open." )
    end
    ```

=== "C++"

    ```cpp
    auto GetAngle() -> float;
    auto GetMinAngle() -> float;
    auto SetMinAngle( float value ) -> void;
    auto GetMaxAngle() -> float;
    auto SetMaxAngle( float value ) -> void;
    ```

    ```cpp
    // Fields: Door is a HingeJoint.
    Door->SetMinAngle( 0.0f );
    Door->SetMaxAngle( 110.0f );

    if ( Door->GetAngle() > 100.0f ) {
        Debug::Log( "The door is wide open." );
    }
    ```

### MotorMode, MotorSpeed, TargetAngle and MaxMotorTorque

A hinge can turn by itself. `MotorMode` says how, with the values of [JointMotorMode](enumerations.md#jointmotormode). With `Velocity` the motor keeps turning at `MotorSpeed`, in degrees per second, and backwards when that is negative. With `Position` it turns to `TargetAngle` and stays there. `Off` lets the hinge swing. `MaxMotorTorque` is the strength of the motor in newton metres, so a weak one can be held back by hand. In 2D scenes that limit does not apply to the `Position` motor.

=== "C#"

    ```csharp
    JointMotorMode MotorMode { get; set; }
    float MotorSpeed { get; set; }
    float TargetAngle { get; set; }
    float MaxMotorTorque { get; set; }
    ```

    ```csharp
    // Fields: Mill and Gate are HingeJoints.
    Mill.MotorMode = JointMotorMode.Velocity;
    Mill.MotorSpeed = 45;
    Mill.MaxMotorTorque = 500;

    Gate.MotorMode = JointMotorMode.Position;
    Gate.TargetAngle = Input.GetKey(Key.E) ? 90 : 0;
    ```

=== "Lua"

    ```lua
    HingeJoint.MotorMode: JointMotorMode
    HingeJoint.MotorSpeed: number
    HingeJoint.TargetAngle: number
    HingeJoint.MaxMotorTorque: number
    ```

    ```lua
    -- Fields: Mill and Gate are HingeJoints.
    self.Mill.MotorMode = JointMotorMode.Velocity
    self.Mill.MotorSpeed = 45
    self.Mill.MaxMotorTorque = 500

    self.Gate.MotorMode = JointMotorMode.Position
    self.Gate.TargetAngle = if Input.GetKey( Key.E ) then 90 else 0
    ```

=== "C++"

    ```cpp
    auto GetMotorMode() -> JointMotorMode;
    auto SetMotorMode( JointMotorMode value ) -> void;
    auto GetMotorSpeed() -> float;
    auto SetMotorSpeed( float value ) -> void;
    auto GetTargetAngle() -> float;
    auto SetTargetAngle( float value ) -> void;
    auto GetMaxMotorTorque() -> float;
    auto SetMaxMotorTorque( float value ) -> void;
    ```

    ```cpp
    // Fields: Mill and Gate are HingeJoints.
    Mill->SetMotorMode( JointMotorMode::eVelocity );
    Mill->SetMotorSpeed( 45.0f );
    Mill->SetMaxMotorTorque( 500.0f );

    Gate->SetMotorMode( JointMotorMode::ePosition );
    Gate->SetTargetAngle( Input::GetKey( Key::eE ) ? 90.0f : 0.0f );
    ```

### MotorFrequency and MotorDamping

These describe how a `Position` motor gets to its target, as if a spring pulled it there. `MotorFrequency` is how stiff the spring is, in swings per second, and zero does not pull at all. `MotorDamping` is how fast it comes to rest: with one it arrives without going past the target, and with less it swings to and fro first.

=== "C#"

    ```csharp
    float MotorFrequency { get; set; }
    float MotorDamping { get; set; }
    ```

    ```csharp
    // Fields: Gate is a HingeJoint.
    // Swings a little before it stops, like a saloon door.
    Gate.MotorFrequency = 2;
    Gate.MotorDamping = 0.2f;
    ```

=== "Lua"

    ```lua
    HingeJoint.MotorFrequency: number
    HingeJoint.MotorDamping: number
    ```

    ```lua
    -- Fields: Gate is a HingeJoint.
    -- Swings a little before it stops, like a saloon door.
    self.Gate.MotorFrequency = 2
    self.Gate.MotorDamping = 0.2
    ```

=== "C++"

    ```cpp
    auto GetMotorFrequency() -> float;
    auto SetMotorFrequency( float value ) -> void;
    auto GetMotorDamping() -> float;
    auto SetMotorDamping( float value ) -> void;
    ```

    ```cpp
    // Fields: Gate is a HingeJoint.
    // Swings a little before it stops, like a saloon door.
    Gate->SetMotorFrequency( 2.0f );
    Gate->SetMotorDamping( 0.2f );
    ```

## SliderJoint

Lifts, pistons, drawers and sliding doors. The second body moves along a single line and cannot turn. Positions are in metres and are those of the second body, as seen from the first.

### Position, MinDistance and MaxDistance

`Position` is how far along the line the slider is now, and can only be read. `MinDistance` and `MaxDistance` are the two ends. The first is zero or less and the second zero or more, because the slider starts between them.

=== "C#"

    ```csharp
    float Position { get; }
    float MinDistance { get; set; }
    float MaxDistance { get; set; }
    ```

    ```csharp
    // Fields: Drawer is a SliderJoint.
    Drawer.MinDistance = 0;
    Drawer.MaxDistance = 0.6f;

    if (Drawer.Position > 0.5f)
    {
        Debug.Log("The drawer is open.");
    }
    ```

=== "Lua"

    ```lua
    SliderJoint.Position: number  -- read-only
    SliderJoint.MinDistance: number
    SliderJoint.MaxDistance: number
    ```

    ```lua
    -- Fields: Drawer is a SliderJoint.
    self.Drawer.MinDistance = 0
    self.Drawer.MaxDistance = 0.6

    if self.Drawer.Position > 0.5 then
        Debug.Log( "The drawer is open." )
    end
    ```

=== "C++"

    ```cpp
    auto GetPosition() -> float;
    auto GetMinDistance() -> float;
    auto SetMinDistance( float value ) -> void;
    auto GetMaxDistance() -> float;
    auto SetMaxDistance( float value ) -> void;
    ```

    ```cpp
    // Fields: Drawer is a SliderJoint.
    Drawer->SetMinDistance( 0.0f );
    Drawer->SetMaxDistance( 0.6f );

    if ( Drawer->GetPosition() > 0.5f ) {
        Debug::Log( "The drawer is open." );
    }
    ```

### MotorMode, MotorSpeed, TargetPosition and MaxMotorForce

The motor of a slider works as that of a hinge does. With `Velocity` it moves at `MotorSpeed`, in metres per second, and with `Position` it goes to `TargetPosition`, in metres. `MaxMotorForce` is its strength in newtons. To lift something, it has to be more than the weight, which is the mass times 9.81.

=== "C#"

    ```csharp
    JointMotorMode MotorMode { get; set; }
    float MotorSpeed { get; set; }
    float TargetPosition { get; set; }
    float MaxMotorForce { get; set; }
    ```

    ```csharp
    // Fields: Lift and Piston are SliderJoints.
    Lift.MotorMode = JointMotorMode.Position;
    Lift.TargetPosition = Input.GetKey(Key.UpArrow) ? 5 : 0;
    Lift.MaxMotorForce = 20000;

    Piston.MotorMode = JointMotorMode.Velocity;
    Piston.MotorSpeed = -0.5f;
    ```

=== "Lua"

    ```lua
    SliderJoint.MotorMode: JointMotorMode
    SliderJoint.MotorSpeed: number
    SliderJoint.TargetPosition: number
    SliderJoint.MaxMotorForce: number
    ```

    ```lua
    -- Fields: Lift and Piston are SliderJoints.
    self.Lift.MotorMode = JointMotorMode.Position
    self.Lift.TargetPosition = if Input.GetKey( Key.UpArrow ) then 5 else 0
    self.Lift.MaxMotorForce = 20000

    self.Piston.MotorMode = JointMotorMode.Velocity
    self.Piston.MotorSpeed = -0.5
    ```

=== "C++"

    ```cpp
    auto GetMotorMode() -> JointMotorMode;
    auto SetMotorMode( JointMotorMode value ) -> void;
    auto GetMotorSpeed() -> float;
    auto SetMotorSpeed( float value ) -> void;
    auto GetTargetPosition() -> float;
    auto SetTargetPosition( float value ) -> void;
    auto GetMaxMotorForce() -> float;
    auto SetMaxMotorForce( float value ) -> void;
    ```

    ```cpp
    // Fields: Lift and Piston are SliderJoints.
    Lift->SetMotorMode( JointMotorMode::ePosition );
    Lift->SetTargetPosition( Input::GetKey( Key::eUpArrow ) ? 5.0f : 0.0f );
    Lift->SetMaxMotorForce( 20000.0f );

    Piston->SetMotorMode( JointMotorMode::eVelocity );
    Piston->SetMotorSpeed( -0.5f );
    ```

### MotorFrequency and MotorDamping

How stiffly the `Position` motor of the slider pulls, in swings per second, and how fast it comes to rest, exactly as for the [hinge](#motorfrequency-and-motordamping).

=== "C#"

    ```csharp
    float MotorFrequency { get; set; }
    float MotorDamping { get; set; }
    ```

    ```csharp
    // Fields: Lift is a SliderJoint.
    Lift.MotorFrequency = 1;
    Lift.MotorDamping = 1;
    ```

=== "Lua"

    ```lua
    SliderJoint.MotorFrequency: number
    SliderJoint.MotorDamping: number
    ```

    ```lua
    -- Fields: Lift is a SliderJoint.
    self.Lift.MotorFrequency = 1
    self.Lift.MotorDamping = 1
    ```

=== "C++"

    ```cpp
    auto GetMotorFrequency() -> float;
    auto SetMotorFrequency( float value ) -> void;
    auto GetMotorDamping() -> float;
    auto SetMotorDamping( float value ) -> void;
    ```

    ```cpp
    // Fields: Lift is a SliderJoint.
    Lift->SetMotorFrequency( 1.0f );
    Lift->SetMotorDamping( 1.0f );
    ```

## DistanceJoint

Ropes, rods and springs. It keeps the two anchors no closer than one distance and no farther apart than another. Give both the same value for a stiff rod, zero and a length for a rope, and a frequency for something that stretches.

### Distance, MinDistance and MaxDistance

`Distance` is how far apart the anchors are now, and can only be read. The other two are the limits, in metres. Changing the longest distance while the game runs is how a winch pulls something in.

=== "C#"

    ```csharp
    float Distance { get; }
    float MinDistance { get; set; }
    float MaxDistance { get; set; }
    ```

    ```csharp
    // Fields: Rope is a DistanceJoint.
    Rope.MinDistance = 0;

    if (Input.GetKey(Key.R) && Rope.MaxDistance > 1)
    {
        Rope.MaxDistance -= 2 * Time.DeltaTime;
    }

    Debug.Log($"The rope is stretched to {Rope.Distance} metres.");
    ```

=== "Lua"

    ```lua
    DistanceJoint.Distance: number  -- read-only
    DistanceJoint.MinDistance: number
    DistanceJoint.MaxDistance: number
    ```

    ```lua
    -- Fields: Rope is a DistanceJoint.
    self.Rope.MinDistance = 0

    if Input.GetKey( Key.R ) and self.Rope.MaxDistance > 1 then
        self.Rope.MaxDistance -= 2 * Time.DeltaTime
    end

    Debug.Log( `The rope is stretched to {self.Rope.Distance} metres.` )
    ```

=== "C++"

    ```cpp
    auto GetDistance() -> float;
    auto GetMinDistance() -> float;
    auto SetMinDistance( float value ) -> void;
    auto GetMaxDistance() -> float;
    auto SetMaxDistance( float value ) -> void;
    ```

    ```cpp
    // Fields: Rope is a DistanceJoint.
    Rope->SetMinDistance( 0.0f );

    if ( Input::GetKey( Key::eR ) && Rope->GetMaxDistance() > 1.0f ) {
        Rope->SetMaxDistance( Rope->GetMaxDistance() - ( 2.0f * Time::GetDeltaTime() ) );
    }

    Debug::Log( "The rope is stretched to " + std::to_string( Rope->GetDistance() ) + " metres." );
    ```

### Frequency and Damping

With a `Frequency` the joint gives way and pulls back like a spring, and the number is how stiff it is, in swings per second. Zero does not stretch. `Damping` is how fast the swinging dies down, where one stops without a swing.

=== "C#"

    ```csharp
    float Frequency { get; set; }
    float Damping { get; set; }
    ```

    ```csharp
    // Fields: Bungee is a DistanceJoint.
    Bungee.Frequency = 0.8f;
    Bungee.Damping = 0.1f;
    ```

=== "Lua"

    ```lua
    DistanceJoint.Frequency: number
    DistanceJoint.Damping: number
    ```

    ```lua
    -- Fields: Bungee is a DistanceJoint.
    self.Bungee.Frequency = 0.8
    self.Bungee.Damping = 0.1
    ```

=== "C++"

    ```cpp
    auto GetFrequency() -> float;
    auto SetFrequency( float value ) -> void;
    auto GetDamping() -> float;
    auto SetDamping( float value ) -> void;
    ```

    ```cpp
    // Fields: Bungee is a DistanceJoint.
    Bungee->SetFrequency( 0.8f );
    Bungee->SetDamping( 0.1f );
    ```
