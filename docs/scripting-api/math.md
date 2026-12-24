# Math

The values that everything else is made of: vectors for places and directions, quaternions for rotations, colours, and `Mathf` with the functions for plain numbers.

The three languages differ more here than elsewhere. C# has the full set, Lua has nearly all of it, and C++ has the part that games use most, as functions that stand alone, so `Vector3.Cross(a, b)` is `Cross( a, b )` there. Where C++ lacks something, the example does the same with what there is.

## Vector3

Three numbers called X, Y and Z, in metres when they are a place. You make one by naming the type and giving the numbers. In C++ use braces, and the parts are `mX`, `mY` and `mZ`.

In C# and C++ you can change a part of a vector that is in a variable of yours. In Lua a `Vector3` is a plain value like a number and cannot be changed, so make a new one: `v = Vector3( v.X, 2, v.Z )`. In any language, changing the vector that a property gave you changes only your copy, so write it back, as the example does.

=== "C#"

    ```csharp
    new Vector3(float x, float y, float z)
    float X, Y, Z
    ```

    ```csharp
    var place = Transform.Position;
    place.Y = 0;
    Transform.Position = place + new Vector3(0, 1.5f, 0);
    ```

=== "Lua"

    ```lua
    Vector3( X: number?, Y: number?, Z: number? ) -> Vector3
    Vector3.X, Vector3.Y, Vector3.Z: number
    ```

    ```lua
    local place = self.Transform.Position
    place = Vector3( place.X, 0, place.Z )
    self.Transform.Position = place + Vector3( 0, 1.5, 0 )
    ```

=== "C++"

    ```cpp
    Vector3{ float mX, float mY, float mZ }
    ```

    ```cpp
    auto place{ GetTransform().GetPosition() };
    place.mY = 0.0f;
    GetTransform().SetPosition( place + Vector3{ 0.0f, 1.5f, 0.0f } );
    ```

### Operators

Vectors are added and subtracted part by part. The difference between two places is the way from the second to the first, so `target - here` points at the target. Multiplying or dividing by a number changes the length and keeps the direction, and a minus in front turns the direction around.

=== "C#"

    ```csharp
    // Fields: Target is an Actor.
    var toTarget = Target.Transform.Position - Transform.Position;
    var halfway = Transform.Position + toTarget / 2;
    var behind = Transform.Position - toTarget * 0.5f;
    Debug.DrawLine(behind, halfway);
    Debug.DrawRay(halfway, -toTarget, Color.Red);
    ```

=== "Lua"

    ```lua
    -- Fields: Target is an Actor.
    local toTarget = self.Target.Transform.Position - self.Transform.Position
    local halfway = self.Transform.Position + toTarget / 2
    local behind = self.Transform.Position - toTarget * 0.5
    Debug.DrawLine( behind, halfway )
    Debug.DrawRay( halfway, -toTarget, Color.Red )
    ```

=== "C++"

    ```cpp
    // Fields: Target is an Actor.
    const auto toTarget{ Target->GetTransform()->GetPosition() - GetTransform().GetPosition() };
    const auto halfway{ GetTransform().GetPosition() + toTarget / 2.0f };
    const auto behind{ GetTransform().GetPosition() - toTarget * 0.5f };
    Debug::DrawLine( behind, halfway );
    Debug::DrawRay( halfway, -toTarget, Color{ 1.0f, 0.0f, 0.0f, 1.0f } );
    ```

### Zero, One, Up, Down, Left, Right, Forward and Back

Vectors that come up all the time, so that you do not have to write out the numbers. `Zero` and `One` have the same number in all three parts, and the others are one metre long and point along an axis: X is right, Y is up and Z is forward. C++ has `kUp`, `kRight` and `kForward`, and you get the opposite directions with a minus.

=== "C#"

    ```csharp
    static Vector3 Zero, One, Up, Down, Left, Right, Forward, Back { get; }
    ```

    ```csharp
    // Fields: Body is a Rigidbody.
    Body.Velocity = Vector3.Zero;
    Body.AddForce(Vector3.Up * 5 + Vector3.Back * 2, ForceMode.Impulse);
    Transform.LocalScale = Vector3.One;
    ```

=== "Lua"

    ```lua
    Vector3.Zero, Vector3.One, Vector3.Up, Vector3.Down: Vector3
    Vector3.Left, Vector3.Right, Vector3.Forward, Vector3.Back: Vector3
    ```

    ```lua
    -- Fields: Body is a Rigidbody.
    self.Body.Velocity = Vector3.Zero
    self.Body:AddForce( Vector3.Up * 5 + Vector3.Back * 2, ForceMode.Impulse )
    self.Transform.LocalScale = Vector3.One
    ```

=== "C++"

    ```cpp
    inline constexpr Vector3 kUp, kRight, kForward;
    ```

    ```cpp
    // Fields: Body is a Rigidbody.
    Body->SetVelocity( Vector3{} );
    Body->AddForce( kUp * 5.0f - kForward * 2.0f, ForceMode::eImpulse );
    GetTransform().SetLocalScale( Vector3{ 1.0f, 1.0f, 1.0f } );
    ```

### Magnitude, SqrMagnitude and Normalized

`Magnitude` is the length of a vector. `SqrMagnitude` is the length multiplied by itself, which is cheaper to work out and just as good for comparing two lengths. `Normalized` is the same direction with a length of one, and stays zero for a vector that has no length. Use it when you want only the direction, for example so that walking diagonally is not faster. In C++ the first and the last are the functions `Magnitude( v )` and `Normalize( v )`, and the square of the length is `Dot( v, v )`.

=== "C#"

    ```csharp
    float Magnitude { get; }
    float SqrMagnitude { get; }
    Vector3 Normalized { get; }
    ```

    ```csharp
    // Fields: Target is an Actor, Speed is a number.
    var toTarget = Target.Transform.Position - Transform.Position;

    if (toTarget.SqrMagnitude > 2 * 2)
    {
        Transform.Position += toTarget.Normalized * Speed * Time.DeltaTime;
        Debug.Log($"{toTarget.Magnitude} metres to go");
    }
    ```

=== "Lua"

    ```lua
    Vector3.Magnitude: number
    Vector3.SqrMagnitude: number
    Vector3.Normalized: Vector3
    ```

    ```lua
    -- Fields: Target is an Actor, Speed is a number.
    local toTarget = self.Target.Transform.Position - self.Transform.Position

    if toTarget.SqrMagnitude > 2 * 2 then
        self.Transform.Position += toTarget.Normalized * self.Speed * Time.DeltaTime
        Debug.Log( `{toTarget.Magnitude} metres to go` )
    end
    ```

=== "C++"

    ```cpp
    auto Magnitude( const Vector3 &value ) -> float;
    auto Normalize( const Vector3 &value ) -> Vector3;
    ```

    ```cpp
    // Fields: Target is an Actor, Speed is a number.
    const auto toTarget{ Target->GetTransform()->GetPosition() - GetTransform().GetPosition() };

    if ( Dot( toTarget, toTarget ) > 2.0f * 2.0f ) {
        GetTransform().SetPosition( GetTransform().GetPosition() + Normalize( toTarget ) * Speed * Time::GetDeltaTime() );
        Debug::Log( std::to_string( Magnitude( toTarget ) ) + " metres to go" );
    }
    ```

### Distance

How far apart two places are, in metres.

=== "C#"

    ```csharp
    static float Distance(Vector3 a, Vector3 b)
    ```

    ```csharp
    // Fields: Player is an Actor.
    if (Vector3.Distance(Transform.Position, Player.Transform.Position) < 3)
    {
        Debug.Log("The player is close.");
    }
    ```

=== "Lua"

    ```lua
    Vector3.Distance( a: Vector3, b: Vector3 ) -> number
    ```

    ```lua
    -- Fields: Player is an Actor.
    if Vector3.Distance( self.Transform.Position, self.Player.Transform.Position ) < 3 then
        Debug.Log( "The player is close." )
    end
    ```

=== "C++"

    ```cpp
    auto Distance( const Vector3 &a, const Vector3 &b ) -> float;
    ```

    ```cpp
    // Fields: Player is an Actor.
    if ( Distance( GetTransform().GetPosition(), Player->GetTransform()->GetPosition() ) < 3.0f ) {
        Debug::Log( "The player is close." );
    }
    ```

### Dot and Cross

`Dot` compares two directions. For two vectors of length one it is 1 when they point the same way, 0 when they are at a right angle and -1 when they are opposite, which answers questions such as whether an enemy looks at the player. `Cross` makes a vector that is at a right angle to both of the ones you give it, for example the direction to the side from the directions forwards and up.

=== "C#"

    ```csharp
    static float Dot(Vector3 a, Vector3 b)
    static Vector3 Cross(Vector3 a, Vector3 b)
    ```

    ```csharp
    // Fields: Player is an Actor.
    var toPlayer = (Player.Transform.Position - Transform.Position).Normalized;

    if (Vector3.Dot(Transform.Forward, toPlayer) > 0.7f)
    {
        Debug.Log("I can see you.");
    }

    var side = Vector3.Cross(Vector3.Up, toPlayer);
    Debug.DrawRay(Transform.Position, side);
    ```

=== "Lua"

    ```lua
    Vector3.Dot( a: Vector3, b: Vector3 ) -> number
    Vector3.Cross( a: Vector3, b: Vector3 ) -> Vector3
    ```

    ```lua
    -- Fields: Player is an Actor.
    local toPlayer = ( self.Player.Transform.Position - self.Transform.Position ).Normalized

    if Vector3.Dot( self.Transform.Forward, toPlayer ) > 0.7 then
        Debug.Log( "I can see you." )
    end

    local side = Vector3.Cross( Vector3.Up, toPlayer )
    Debug.DrawRay( self.Transform.Position, side )
    ```

=== "C++"

    ```cpp
    auto Dot( const Vector3 &a, const Vector3 &b ) -> float;
    auto Cross( const Vector3 &a, const Vector3 &b ) -> Vector3;
    ```

    ```cpp
    // Fields: Player is an Actor.
    const auto toPlayer{ Normalize( Player->GetTransform()->GetPosition() - GetTransform().GetPosition() ) };

    if ( Dot( GetTransform().GetForward(), toPlayer ) > 0.7f ) {
        Debug::Log( "I can see you." );
    }

    const auto side{ Cross( kUp, toPlayer ) };
    Debug::DrawRay( GetTransform().GetPosition(), side );
    ```

### Lerp, LerpUnclamped and MoveTowards

`Lerp` gives a place between two others. The third parameter says where: 0 is the first, 1 is the second and 0.5 is the middle. A number outside of that is brought back into it, and `LerpUnclamped` leaves it as it is, so that 1.5 goes past the end. `MoveTowards` goes from one place towards another by at most the distance you give it, and stops exactly there, so the speed stays the same all the way. C++ has no unclamped version, and you write the sum out.

=== "C#"

    ```csharp
    static Vector3 Lerp(Vector3 a, Vector3 b, float t)
    static Vector3 LerpUnclamped(Vector3 a, Vector3 b, float t)
    static Vector3 MoveTowards(Vector3 current, Vector3 target, float maxDistanceDelta)
    ```

    ```csharp
    // Fields: Target is an Actor, Speed is a number.
    var here = Transform.Position;
    var there = Target.Transform.Position;
    Debug.DrawSphere(Vector3.Lerp(here, there, 0.5f), 0.1f);
    Debug.DrawSphere(Vector3.LerpUnclamped(here, there, 1.5f), 0.1f, Color.Red);

    Transform.Position = Vector3.MoveTowards(here, there, Speed * Time.DeltaTime);
    ```

=== "Lua"

    ```lua
    Vector3.Lerp( a: Vector3, b: Vector3, t: number ) -> Vector3
    Vector3.LerpUnclamped( a: Vector3, b: Vector3, t: number ) -> Vector3
    Vector3.MoveTowards( current: Vector3, target: Vector3, maxDistanceDelta: number ) -> Vector3
    ```

    ```lua
    -- Fields: Target is an Actor, Speed is a number.
    local here = self.Transform.Position
    local there = self.Target.Transform.Position
    Debug.DrawSphere( Vector3.Lerp( here, there, 0.5 ), 0.1 )
    Debug.DrawSphere( Vector3.LerpUnclamped( here, there, 1.5 ), 0.1, Color.Red )

    self.Transform.Position = Vector3.MoveTowards( here, there, self.Speed * Time.DeltaTime )
    ```

=== "C++"

    ```cpp
    auto Lerp( const Vector3 &a, const Vector3 &b, float t ) -> Vector3;
    auto MoveTowards( const Vector3 &current, const Vector3 &target, float maxDistanceDelta ) -> Vector3;
    ```

    ```cpp
    // Fields: Target is an Actor, Speed is a number.
    const auto here{ GetTransform().GetPosition() };
    const auto there{ Target->GetTransform()->GetPosition() };
    Debug::DrawSphere( Lerp( here, there, 0.5f ), 0.1f );
    Debug::DrawSphere( here + ( there - here ) * 1.5f, 0.1f, Color{ 1.0f, 0.0f, 0.0f, 1.0f } );

    GetTransform().SetPosition( MoveTowards( here, there, Speed * Time::GetDeltaTime() ) );
    ```

### SmoothDamp

Moves a value towards a target as if a soft spring pulled it: it starts gently, slows down before it arrives and never goes past. It is the best way to let a camera follow something. It has to remember how fast it is moving, so you give it a variable for the velocity that it reads and changes, and you keep that variable in a field between the frames. The number after it is about how many seconds it takes to arrive, and the last one is the time of this frame. In Lua the function returns the new velocity as a second result, and you store it yourself.

=== "C#"

    ```csharp
    static Vector3 SmoothDamp(Vector3 current, Vector3 target, ref Vector3 velocity, float smoothTime, float deltaTime)
    ```

    ```csharp
    // Fields: Target is an Actor.
    private void LateUpdate()
    {
        var goal = Target.Transform.Position + new Vector3(0, 3, -6);
        Transform.Position = Vector3.SmoothDamp(Transform.Position, goal, ref _velocity, 0.3f, Time.DeltaTime);
    }
    ```

=== "Lua"

    ```lua
    Vector3.SmoothDamp( current: Vector3, target: Vector3, velocity: Vector3, smoothTime: number, deltaTime: number ) -> ( Vector3, Vector3 )
    ```

    ```lua
    -- Fields: Target is an Actor.
    function Follow:Start()
        self.velocity = Vector3.Zero
    end

    function Follow:LateUpdate()
        local goal = self.Target.Transform.Position + Vector3( 0, 3, -6 )
        self.Transform.Position, self.velocity = Vector3.SmoothDamp( self.Transform.Position, goal, self.velocity, 0.3, Time.DeltaTime )
    end
    ```

=== "C++"

    ```cpp
    auto SmoothDamp( const Vector3 &current, const Vector3 &target, Vector3 &velocity, float smoothTime, float deltaTime ) -> Vector3;
    ```

    ```cpp
    // Fields: Target is an Actor.
    auto Follow::LateUpdate() -> void {
        const auto goal{ Target->GetTransform()->GetPosition() + Vector3{ 0.0f, 3.0f, -6.0f } };
        GetTransform().SetPosition( SmoothDamp( GetTransform().GetPosition(), goal, mVelocity, 0.3f, Time::GetDeltaTime() ) );
    }
    ```

### Project, ProjectOnPlane and Reflect

`Project` is the part of a vector that goes along a given direction, and `ProjectOnPlane` is what is left when that part is taken away, so the vector as it slides along a surface with that normal. `Reflect` is the direction in which something bounces off a surface. C++ has only the second one, and the other two follow from `Dot`.

=== "C#"

    ```csharp
    static Vector3 Project(Vector3 vector, Vector3 normal)
    static Vector3 ProjectOnPlane(Vector3 vector, Vector3 normal)
    static Vector3 Reflect(Vector3 direction, Vector3 normal)
    ```

    ```csharp
    // Fields: Body is a Rigidbody.
    private void OnCollisionEnter(Collision collision)
    {
        var velocity = Body.Velocity;
        var into = Vector3.Project(velocity, collision.Normal);
        var along = Vector3.ProjectOnPlane(velocity, collision.Normal);
        Debug.Log($"{into.Magnitude} into the wall, {along.Magnitude} along it");

        Body.Velocity = Vector3.Reflect(velocity, collision.Normal);
    }
    ```

=== "Lua"

    ```lua
    Vector3.Project( vector: Vector3, normal: Vector3 ) -> Vector3
    Vector3.ProjectOnPlane( vector: Vector3, normal: Vector3 ) -> Vector3
    Vector3.Reflect( direction: Vector3, normal: Vector3 ) -> Vector3
    ```

    ```lua
    -- Fields: Body is a Rigidbody.
    function Example:OnCollisionEnter( collision )
        local velocity = self.Body.Velocity
        local into = Vector3.Project( velocity, collision.Normal )
        local along = Vector3.ProjectOnPlane( velocity, collision.Normal )
        Debug.Log( `{into.Magnitude} into the wall, {along.Magnitude} along it` )

        self.Body.Velocity = Vector3.Reflect( velocity, collision.Normal )
    end
    ```

=== "C++"

    ```cpp
    auto ProjectOnPlane( const Vector3 &vector, const Vector3 &normal ) -> Vector3;
    ```

    ```cpp
    // Fields: Body is a Rigidbody.
    auto Example::OnCollisionEnter( const Collision &collision ) -> void {
        const auto velocity{ Body->GetVelocity() };
        const auto into{ collision.mNormal * Dot( velocity, collision.mNormal ) };
        const auto along{ ProjectOnPlane( velocity, collision.mNormal ) };
        Debug::Log( std::to_string( Magnitude( into ) ) + " into the wall, " + std::to_string( Magnitude( along ) ) + " along it" );

        Body->SetVelocity( along - into );
    }
    ```

### Angle, ClampMagnitude and Scale

`Angle` is the angle between two directions in degrees, from 0 to 180. `ClampMagnitude` shortens a vector that is longer than a limit and leaves the others alone, which is what you want for the two axes of a stick. `Scale` multiplies two vectors part by part. C++ has only `Scale`.

=== "C#"

    ```csharp
    static float Angle(Vector3 from, Vector3 to)
    static Vector3 ClampMagnitude(Vector3 vector, float maxLength)
    static Vector3 Scale(Vector3 a, Vector3 b)
    ```

    ```csharp
    // Fields: Body is a CharacterController, Player is an Actor.
    var stick = new Vector3(Input.GetAxis("Horizontal"), 0, Input.GetAxis("Vertical"));
    Body.Move(Vector3.ClampMagnitude(stick, 1) * 5);

    var toPlayer = Player.Transform.Position - Transform.Position;
    Debug.Log($"{Vector3.Angle(Transform.Forward, toPlayer)} degrees off");

    var flat = Vector3.Scale(toPlayer, new Vector3(1, 0, 1));
    Debug.DrawRay(Transform.Position, flat);
    ```

=== "Lua"

    ```lua
    Vector3.Angle( from: Vector3, to: Vector3 ) -> number
    Vector3.ClampMagnitude( vector: Vector3, maxLength: number ) -> Vector3
    Vector3.Scale( a: Vector3, b: Vector3 ) -> Vector3
    ```

    ```lua
    -- Fields: Body is a CharacterController, Player is an Actor.
    local stick = Vector3( Input.GetAxis( "Horizontal" ), 0, Input.GetAxis( "Vertical" ) )
    self.Body:Move( Vector3.ClampMagnitude( stick, 1 ) * 5 )

    local toPlayer = self.Player.Transform.Position - self.Transform.Position
    Debug.Log( `{Vector3.Angle( self.Transform.Forward, toPlayer )} degrees off` )

    local flat = Vector3.Scale( toPlayer, Vector3( 1, 0, 1 ) )
    Debug.DrawRay( self.Transform.Position, flat )
    ```

=== "C++"

    ```cpp
    auto Scale( const Vector3 &a, const Vector3 &b ) -> Vector3;
    ```

    ```cpp
    // Fields: Body is a CharacterController, Player is an Actor.
    const Vector3 stick{ Input::GetAxis( "Horizontal" ), 0.0f, Input::GetAxis( "Vertical" ) };
    Body->Move( ( Magnitude( stick ) > 1.0f ? Normalize( stick ) : stick ) * 5.0f );

    const auto toPlayer{ Player->GetTransform()->GetPosition() - GetTransform().GetPosition() };
    const auto cosine{ Dot( GetTransform().GetForward(), Normalize( toPlayer ) ) };
    Debug::Log( std::to_string( std::acos( cosine ) * Mathf::Rad2Deg ) + " degrees off" );

    const auto flat{ Scale( toPlayer, Vector3{ 1.0f, 0.0f, 1.0f } ) };
    Debug::DrawRay( GetTransform().GetPosition(), flat );
    ```

## Vector2

Two numbers, X and Y, for places on the screen, movements of the mouse and sizes. In C# and Lua it has the operators of `Vector3` and also `Zero`, `One`, `Up`, `Right`, `Magnitude`, `SqrMagnitude`, `Normalized`, `Dot`, `Distance`, `Lerp`, `LerpUnclamped` and `Scale`, which all do the same with two numbers. In C++ it has the operators and nothing more. Unlike a `Vector3`, a `Vector2` in Lua can be changed part by part.

=== "C#"

    ```csharp
    new Vector2(float x, float y)
    static Vector2 Zero, One, Up, Right { get; }
    float Magnitude, SqrMagnitude { get; }
    Vector2 Normalized { get; }
    static float Dot(Vector2 a, Vector2 b)
    static float Distance(Vector2 a, Vector2 b)
    static Vector2 Lerp(Vector2 a, Vector2 b, float t)
    static Vector2 LerpUnclamped(Vector2 a, Vector2 b, float t)
    static Vector2 Scale(Vector2 a, Vector2 b)
    ```

    ```csharp
    // Fields: Hud is a Canvas.
    var centre = new Vector2(0.5f, 0.5f);
    var pointer = Input.MouseViewportPosition;

    if (Vector2.Distance(pointer, centre) < 0.1f)
    {
        Hud.SetPosition("Marker", Vector2.Lerp(centre, pointer, 0.5f) * 1000);
    }
    ```

=== "Lua"

    ```lua
    Vector2( X: number?, Y: number? ) -> Vector2
    Vector2.Zero, Vector2.One, Vector2.Up, Vector2.Right: Vector2
    Vector2.Magnitude, Vector2.SqrMagnitude: number
    Vector2.Normalized: Vector2
    Vector2.Dot( a: Vector2, b: Vector2 ) -> number
    Vector2.Distance( a: Vector2, b: Vector2 ) -> number
    Vector2.Lerp( a: Vector2, b: Vector2, t: number ) -> Vector2
    Vector2.LerpUnclamped( a: Vector2, b: Vector2, t: number ) -> Vector2
    Vector2.Scale( a: Vector2, b: Vector2 ) -> Vector2
    ```

    ```lua
    -- Fields: Hud is a Canvas.
    local centre = Vector2( 0.5, 0.5 )
    local pointer = Input.MouseViewportPosition

    if Vector2.Distance( pointer, centre ) < 0.1 then
        self.Hud:SetPosition( "Marker", Vector2.Lerp( centre, pointer, 0.5 ) * 1000 )
    end
    ```

=== "C++"

    ```cpp
    Vector2{ float mX, float mY }
    ```

    ```cpp
    // Fields: Hud is a Canvas.
    const Vector2 centre{ 0.5f, 0.5f };
    const auto pointer{ Input::GetMouseViewportPosition() };
    const auto offset{ pointer - centre };

    if ( std::hypot( offset.mX, offset.mY ) < 0.1f ) {
        Hud->SetPosition( "Marker", ( centre + offset * 0.5f ) * 1000.0f );
    }
    ```

## Vector4

Four numbers, X, Y, Z and W. You need it for the parameters of materials, which are often four numbers or a colour. In C# and Lua it has the operators and `Zero`, `One`, `Magnitude`, `SqrMagnitude`, `Normalized`, `Dot` and `Lerp`, and Lua adds `Distance`, `LerpUnclamped` and `Scale`. In C++ it is only the four numbers, without operators.

=== "C#"

    ```csharp
    new Vector4(float x, float y, float z, float w)
    static Vector4 Zero, One { get; }
    float Magnitude, SqrMagnitude { get; }
    Vector4 Normalized { get; }
    static float Dot(Vector4 a, Vector4 b)
    static Vector4 Lerp(Vector4 a, Vector4 b, float t)
    ```

    ```csharp
    var dry = Vector4.One;
    var wet = new Vector4(0.2f, 0.3f, 0.4f, 1);
    MaterialParameters.SetVector("Assets/Materials/Weather.mpc", "Tint", Vector4.Lerp(dry, wet, 0.5f));
    ```

=== "Lua"

    ```lua
    Vector4( X: number?, Y: number?, Z: number?, W: number? ) -> Vector4
    Vector4.Zero, Vector4.One: Vector4
    Vector4.Magnitude, Vector4.SqrMagnitude: number
    Vector4.Normalized: Vector4
    Vector4.Dot( a: Vector4, b: Vector4 ) -> number
    Vector4.Distance( a: Vector4, b: Vector4 ) -> number
    Vector4.Lerp( a: Vector4, b: Vector4, t: number ) -> Vector4
    Vector4.LerpUnclamped( a: Vector4, b: Vector4, t: number ) -> Vector4
    Vector4.Scale( a: Vector4, b: Vector4 ) -> Vector4
    ```

    ```lua
    local dry = Vector4.One
    local wet = Vector4( 0.2, 0.3, 0.4, 1 )
    MaterialParameters.SetVector( "Assets/Materials/Weather.mpc", "Tint", Vector4.Lerp( dry, wet, 0.5 ) )
    ```

=== "C++"

    ```cpp
    Vector4{ float mX, float mY, float mZ, float mW }
    ```

    ```cpp
    // Half way between white and a wet blue.
    const Vector4 tint{ Mathf::Lerp( 1.0f, 0.2f, 0.5f ), Mathf::Lerp( 1.0f, 0.3f, 0.5f ), Mathf::Lerp( 1.0f, 0.4f, 0.5f ), 1.0f };
    MaterialParameters::SetVector( "Assets/Materials/Weather.mpc", "Tint", tint );
    ```

## Quaternion

A rotation, kept as four numbers that you never have to look at. Make one with the functions below, combine two by multiplying them, and turn a vector by multiplying the rotation with it.

### Identity, Euler, AngleAxis and the operator

`Identity` is no rotation at all. `Euler` makes a rotation from three angles in degrees, about X, Y and Z, as the Inspector shows them. `AngleAxis` turns by an angle in degrees about an axis of your choice. Multiplying two rotations does one after the other, and multiplying a rotation with a vector gives the turned vector. In C++, `Euler` takes the angles as one `Vector3`, and `Identity` is `kIdentity`.

=== "C#"

    ```csharp
    static Quaternion Identity { get; }
    static Quaternion Euler(float x, float y, float z)
    static Quaternion Euler(Vector3 angles)
    static Quaternion AngleAxis(float angle, Vector3 axis)
    static Quaternion operator *(Quaternion a, Quaternion b)
    static Vector3 operator *(Quaternion rotation, Vector3 point)
    ```

    ```csharp
    Transform.Rotation = Quaternion.Identity;

    // A quarter turn to the right, then tilted back.
    Transform.Rotation = Quaternion.Euler(0, 90, 0) * Quaternion.AngleAxis(-15, Vector3.Right);

    // Three metres away, 45 degrees to the side.
    var offset = Quaternion.AngleAxis(45, Vector3.Up) * new Vector3(0, 0, 3);
    Debug.DrawRay(Transform.Position, offset);
    ```

=== "Lua"

    ```lua
    Quaternion.Identity: Quaternion
    Quaternion.Euler( x: number, y: number, z: number ) -> Quaternion
    Quaternion.Euler( angles: Vector3 ) -> Quaternion
    Quaternion.AngleAxis( angle: number, axis: Vector3 ) -> Quaternion
    ```

    ```lua
    self.Transform.Rotation = Quaternion.Identity

    -- A quarter turn to the right, then tilted back.
    self.Transform.Rotation = Quaternion.Euler( 0, 90, 0 ) * Quaternion.AngleAxis( -15, Vector3.Right )

    -- Three metres away, 45 degrees to the side.
    local offset = Quaternion.AngleAxis( 45, Vector3.Up ) * Vector3( 0, 0, 3 )
    Debug.DrawRay( self.Transform.Position, offset )
    ```

=== "C++"

    ```cpp
    inline constexpr Quaternion kIdentity;
    auto Euler( const Vector3 &angles ) -> Quaternion;
    auto AngleAxis( float angle, const Vector3 &axis ) -> Quaternion;
    auto operator*( const Quaternion &a, const Quaternion &b ) -> Quaternion;
    auto operator*( const Quaternion &rotation, const Vector3 &point ) -> Vector3;
    ```

    ```cpp
    GetTransform().SetRotation( kIdentity );

    // A quarter turn to the right, then tilted back.
    GetTransform().SetRotation( Euler( Vector3{ 0.0f, 90.0f, 0.0f } ) * AngleAxis( -15.0f, kRight ) );

    // Three metres away, 45 degrees to the side.
    const auto offset{ AngleAxis( 45.0f, kUp ) * Vector3{ 0.0f, 0.0f, 3.0f } };
    Debug::DrawRay( GetTransform().GetPosition(), offset );
    ```

### LookRotation and FromToRotation

`LookRotation` is the rotation of something that looks in a direction. The second parameter is which way is up, and you can leave it out. `FromToRotation` is the shortest turn that takes one direction to another, for example from straight up to the way the ground faces, so that a thing stands flat on a slope. C++ does not have the second one, and `LookRotation` with the normal of the ground as its up direction does that job.

=== "C#"

    ```csharp
    static Quaternion LookRotation(Vector3 forward)
    static Quaternion LookRotation(Vector3 forward, Vector3 up)
    static Quaternion FromToRotation(Vector3 from, Vector3 to)
    ```

    ```csharp
    if (Physics.Raycast(Transform.Position, Vector3.Down, out var hit, 2))
    {
        // Stand flat on the slope.
        Transform.Rotation = Quaternion.FromToRotation(Transform.Up, hit.Normal) * Transform.Rotation;
    }
    else
    {
        Transform.Rotation = Quaternion.LookRotation(Vector3.Forward);
    }
    ```

=== "Lua"

    ```lua
    Quaternion.LookRotation( forward: Vector3, up: Vector3? ) -> Quaternion
    Quaternion.FromToRotation( from: Vector3, to: Vector3 ) -> Quaternion
    ```

    ```lua
    local found, hit = Physics.Raycast( self.Transform.Position, Vector3.Down, 2 )

    if found then
        -- Stand flat on the slope.
        self.Transform.Rotation = Quaternion.FromToRotation( self.Transform.Up, hit.Normal ) * self.Transform.Rotation
    else
        self.Transform.Rotation = Quaternion.LookRotation( Vector3.Forward )
    end
    ```

=== "C++"

    ```cpp
    auto LookRotation( const Vector3 &forward, const Vector3 &up = kUp ) -> Quaternion;
    ```

    ```cpp
    RaycastHit hit{};

    if ( Physics::Raycast( GetTransform().GetPosition(), -kUp, hit, 2.0f ) ) {
        // Stand flat on the slope.
        const auto forward{ ProjectOnPlane( GetTransform().GetForward(), hit.mNormal ) };
        GetTransform().SetRotation( LookRotation( forward, hit.mNormal ) );
    }
    else {
        GetTransform().SetRotation( LookRotation( kForward ) );
    }
    ```

### Slerp, Lerp and RotateTowards

`Slerp` gives a rotation between two others, with 0 for the first and 1 for the second, and turns evenly on the way. `Lerp` does nearly the same with less work and is good enough for small turns. `RotateTowards` turns from one towards the other by at most the given number of degrees, which gives a steady speed. C# also has `SlerpUnclamped`, which does not stop at 0 and 1. C++ has `Slerp`.

=== "C#"

    ```csharp
    static Quaternion Slerp(Quaternion a, Quaternion b, float t)
    static Quaternion SlerpUnclamped(Quaternion a, Quaternion b, float t)
    static Quaternion Lerp(Quaternion a, Quaternion b, float t)
    static Quaternion RotateTowards(Quaternion from, Quaternion to, float maxDegreesDelta)
    ```

    ```csharp
    // Fields: Target is an Actor.
    var wanted = Quaternion.LookRotation(Target.Transform.Position - Transform.Position);

    if (Input.GetKey(Key.LeftShift))
    {
        // Ninety degrees a second, always the same.
        Transform.Rotation = Quaternion.RotateTowards(Transform.Rotation, wanted, 90 * Time.DeltaTime);
    }
    else
    {
        // Fast at first, then slower and slower.
        Transform.Rotation = Quaternion.Slerp(Transform.Rotation, wanted, 6 * Time.DeltaTime);
    }
    ```

=== "Lua"

    ```lua
    Quaternion.Slerp( a: Quaternion, b: Quaternion, t: number ) -> Quaternion
    Quaternion.Lerp( a: Quaternion, b: Quaternion, t: number ) -> Quaternion
    Quaternion.RotateTowards( from: Quaternion, to: Quaternion, maxDegreesDelta: number ) -> Quaternion
    ```

    ```lua
    -- Fields: Target is an Actor.
    local wanted = Quaternion.LookRotation( self.Target.Transform.Position - self.Transform.Position )

    if Input.GetKey( Key.LeftShift ) then
        -- Ninety degrees a second, always the same.
        self.Transform.Rotation = Quaternion.RotateTowards( self.Transform.Rotation, wanted, 90 * Time.DeltaTime )
    else
        -- Fast at first, then slower and slower.
        self.Transform.Rotation = Quaternion.Slerp( self.Transform.Rotation, wanted, 6 * Time.DeltaTime )
    end
    ```

=== "C++"

    ```cpp
    auto Slerp( const Quaternion &a, Quaternion b, float t ) -> Quaternion;
    ```

    ```cpp
    // Fields: Target is an Actor.
    const auto wanted{ LookRotation( Target->GetTransform()->GetPosition() - GetTransform().GetPosition() ) };

    // Fast at first, then slower and slower.
    GetTransform().SetRotation( Slerp( GetTransform().GetRotation(), wanted, 6.0f * Time::GetDeltaTime() ) );
    ```

### Inverse, Angle, Dot, EulerAngles and Normalized

`Inverse` is the turn that undoes another. `Angle` is how many degrees lie between two rotations, and `Dot` is a quick measure of the same, near 1 or -1 when they are alike. `EulerAngles` gives the three angles of a rotation in degrees, and `Normalized` cleans up a rotation that has become inexact after many multiplications. C++ has `Inverse`, and the angles of a transform are its own `GetEulerAngles`.

=== "C#"

    ```csharp
    static Quaternion Inverse(Quaternion value)
    static float Angle(Quaternion a, Quaternion b)
    static float Dot(Quaternion a, Quaternion b)
    Vector3 EulerAngles { get; }
    Quaternion Normalized { get; }
    ```

    ```csharp
    // Fields: Door is a Transform.
    // How the door is turned, seen from this actor.
    var relative = Quaternion.Inverse(Transform.Rotation) * Door.Rotation;
    Debug.Log($"Yaw: {relative.Normalized.EulerAngles.Y}");

    if (Quaternion.Angle(Transform.Rotation, Door.Rotation) < 1)
    {
        Debug.Log("Both face the same way.");
    }
    ```

=== "Lua"

    ```lua
    Quaternion.Inverse( value: Quaternion ) -> Quaternion
    Quaternion.Angle( a: Quaternion, b: Quaternion ) -> number
    Quaternion.Dot( a: Quaternion, b: Quaternion ) -> number
    Quaternion.EulerAngles: Vector3
    Quaternion.Normalized: Quaternion
    ```

    ```lua
    -- Fields: Door is a Transform.
    -- How the door is turned, seen from this actor.
    local relative = Quaternion.Inverse( self.Transform.Rotation ) * self.Door.Rotation
    Debug.Log( `Yaw: {relative.Normalized.EulerAngles.Y}` )

    if Quaternion.Angle( self.Transform.Rotation, self.Door.Rotation ) < 1 then
        Debug.Log( "Both face the same way." )
    end
    ```

=== "C++"

    ```cpp
    auto Inverse( const Quaternion &value ) -> Quaternion;
    ```

    ```cpp
    // Fields: Door is a Transform.
    // Where the door looks, seen from this actor.
    const auto relative{ Inverse( GetTransform().GetRotation() ) * Door->GetRotation() };
    const auto direction{ relative * kForward };
    Debug::Log( "Yaw: " + std::to_string( std::atan2( direction.mX, direction.mZ ) * Mathf::Rad2Deg ) );

    if ( Dot( GetTransform().GetForward(), Door->GetForward() ) > 0.999f ) {
        Debug::Log( "Both face the same way." );
    }
    ```

## Color

Red, green, blue and alpha, called R, G, B and A, from 0 to 1. Alpha is how solid the colour is, and in C# it is 1 when you leave it out. Colours are linear, so 0.5 looks brighter here than the middle of a colour picker in a paint program. For something that glows, go above 1. In C++ always give all four numbers.

### White, Black, Red, Green, Blue, Clear and Yellow

Colours that are ready to use. `Clear` is fully transparent. `Yellow` exists only in C#, and C++ has just `kWhite` and `kBlack`.

=== "C#"

    ```csharp
    new Color(float r, float g, float b, float a = 1)
    static Color White, Black, Red, Green, Blue, Yellow, Clear { get; }
    ```

    ```csharp
    // Fields: Surface is a Renderer.
    Surface.Color = Color.White;
    Surface.Color = new Color(0.9f, 0.4f, 0.1f);
    ```

=== "Lua"

    ```lua
    Color( R: number?, G: number?, B: number?, A: number? ) -> Color
    Color.White, Color.Black, Color.Red, Color.Green, Color.Blue, Color.Clear: Color
    ```

    ```lua
    -- Fields: Surface is a Renderer.
    self.Surface.Color = Color.White
    self.Surface.Color = Color( 0.9, 0.4, 0.1, 1 )
    ```

=== "C++"

    ```cpp
    Color{ float mR, float mG, float mB, float mA }
    inline constexpr Color kWhite, kBlack;
    ```

    ```cpp
    // Fields: Surface is a Renderer.
    Surface->SetColor( kWhite );
    Surface->SetColor( Color{ 0.9f, 0.4f, 0.1f, 1.0f } );
    ```

### Lerp and the operators

`Lerp` blends two colours, with 0 for the first and 1 for the second. Multiplying a colour by a number makes it brighter or darker, which is how you make something glow. In C# and Lua that multiplies alpha as well, and in C++ alpha stays as it is. In C# and Lua you can also add two colours or multiply one by another, which works part by part.

=== "C#"

    ```csharp
    static Color Lerp(Color a, Color b, float t)
    static Color operator *(Color a, float b)
    static Color operator *(Color a, Color b)
    static Color operator +(Color a, Color b)
    ```

    ```csharp
    // Fields: Surface is a Renderer, Health is a number.
    Surface.Color = Color.Lerp(Color.Red, Color.Green, Health / 100);
    Surface.EmissionColor = Color.Red * 4;
    ```

=== "Lua"

    ```lua
    Color.Lerp( a: Color, b: Color, t: number ) -> Color
    ```

    ```lua
    -- Fields: Surface is a Renderer, Health is a number.
    self.Surface.Color = Color.Lerp( Color.Red, Color.Green, self.Health / 100 )
    self.Surface.EmissionColor = Color.Red * 4
    ```

=== "C++"

    ```cpp
    auto Lerp( const Color &a, const Color &b, float t ) -> Color;
    auto operator*( const Color &a, float b ) -> Color;
    ```

    ```cpp
    // Fields: Surface is a Renderer, Health is a number.
    const Color red{ 1.0f, 0.0f, 0.0f, 1.0f };
    const Color green{ 0.0f, 1.0f, 0.0f, 1.0f };
    Surface->SetColor( Lerp( red, green, Health / 100.0f ) );
    Surface->SetEmissionColor( red * 4.0f );
    ```

## Mathf

Functions for plain numbers. What a language already has in its own library is not repeated everywhere: Lua has `math.abs`, `math.sin`, `math.floor` and the like, C++ has the functions of `<cmath>`, and C# finds its versions of them in `Mathf` as well.

### PI, Deg2Rad, Rad2Deg and Epsilon

`PI` is what you expect. Multiply degrees by `Deg2Rad` to get radians, which sine and cosine want, and radians by `Rad2Deg` to get degrees, which everything else in the engine wants. `Epsilon` is a very small number, below which a length counts as zero.

=== "C#"

    ```csharp
    const float PI, Deg2Rad, Rad2Deg, Epsilon
    ```

    ```csharp
    var height = Mathf.Sin(30 * Mathf.Deg2Rad);
    Debug.Log($"{height} is {Mathf.Atan2(height, 1) * Mathf.Rad2Deg} degrees up. A circle has {2 * Mathf.PI} radians.");
    ```

=== "Lua"

    ```lua
    Mathf.PI, Mathf.Deg2Rad, Mathf.Rad2Deg, Mathf.Epsilon: number
    ```

    ```lua
    local height = math.sin( 30 * Mathf.Deg2Rad )
    Debug.Log( `{height} is {math.atan2( height, 1 ) * Mathf.Rad2Deg} degrees up. A circle has {2 * Mathf.PI} radians.` )
    ```

=== "C++"

    ```cpp
    inline constexpr float Mathf::PI, Mathf::Deg2Rad, Mathf::Rad2Deg, Mathf::Epsilon;
    ```

    ```cpp
    const auto height{ std::sin( 30.0f * Mathf::Deg2Rad ) };
    Debug::Log( std::to_string( height ) + " is " + std::to_string( std::atan2( height, 1.0f ) * Mathf::Rad2Deg ) + " degrees up. A circle has " +
                std::to_string( 2.0f * Mathf::PI ) + " radians." );
    ```

### Clamp and Clamp01

`Clamp` keeps a number between a lowest and a highest value, and `Clamp01` keeps it between 0 and 1. C# also has a `Clamp` for whole numbers.

=== "C#"

    ```csharp
    static float Clamp(float value, float min, float max)
    static int Clamp(int value, int min, int max)
    static float Clamp01(float value)
    ```

    ```csharp
    // Fields: Health is a number, Bar is a Canvas.
    Health = Mathf.Clamp(Health - 10, 0, 100);
    Bar.SetValue("Health", Mathf.Clamp01(Health / 100));
    ```

=== "Lua"

    ```lua
    Mathf.Clamp( value: number, min: number, max: number ) -> number
    Mathf.Clamp01( value: number ) -> number
    ```

    ```lua
    -- Fields: Health is a number, Bar is a Canvas.
    self.Health = Mathf.Clamp( self.Health - 10, 0, 100 )
    self.Bar:SetValue( "Health", Mathf.Clamp01( self.Health / 100 ) )
    ```

=== "C++"

    ```cpp
    auto Mathf::Clamp( float value, float min, float max ) -> float;
    auto Mathf::Clamp01( float value ) -> float;
    ```

    ```cpp
    // Fields: Health is a number, Bar is a Canvas.
    Health = Mathf::Clamp( Health - 10.0f, 0.0f, 100.0f );
    Bar->SetValue( "Health", Mathf::Clamp01( Health / 100.0f ) );
    ```

### Lerp, LerpUnclamped, InverseLerp and SmoothStep

`Lerp` is the number that lies between two others at a place from 0 to 1, and `LerpUnclamped` allows places outside of that. `InverseLerp` is the question the other way round: where between the two does this number lie, from 0 to 1. The two together turn one range into another, for example a distance into a loudness. `SmoothStep` is a `Lerp` that starts and ends gently. C++ has `Lerp` and `InverseLerp`.

=== "C#"

    ```csharp
    static float Lerp(float a, float b, float t)
    static float LerpUnclamped(float a, float b, float t)
    static float InverseLerp(float a, float b, float value)
    static float SmoothStep(float from, float to, float t)
    ```

    ```csharp
    // Fields: Player is an Actor, Sound is an AudioSource.
    var distance = Vector3.Distance(Transform.Position, Player.Transform.Position);

    // Full at two metres, a tenth at twenty.
    var far = Mathf.InverseLerp(2, 20, distance);
    Sound.Volume = Mathf.Lerp(1, 0.1f, far);
    Sound.Pitch = Mathf.SmoothStep(1.2f, 0.8f, far);
    ```

=== "Lua"

    ```lua
    Mathf.Lerp( a: number, b: number, t: number ) -> number
    Mathf.LerpUnclamped( a: number, b: number, t: number ) -> number
    Mathf.InverseLerp( a: number, b: number, value: number ) -> number
    Mathf.SmoothStep( from: number, to: number, t: number ) -> number
    ```

    ```lua
    -- Fields: Player is an Actor, Sound is an AudioSource.
    local distance = Vector3.Distance( self.Transform.Position, self.Player.Transform.Position )

    -- Full at two metres, a tenth at twenty.
    local far = Mathf.InverseLerp( 2, 20, distance )
    self.Sound.Volume = Mathf.Lerp( 1, 0.1, far )
    self.Sound.Pitch = Mathf.SmoothStep( 1.2, 0.8, far )
    ```

=== "C++"

    ```cpp
    auto Mathf::Lerp( float a, float b, float t ) -> float;
    auto Mathf::InverseLerp( float a, float b, float value ) -> float;
    ```

    ```cpp
    // Fields: Player is an Actor, Sound is an AudioSource.
    const auto distance{ Distance( GetTransform().GetPosition(), Player->GetTransform()->GetPosition() ) };

    // Full at two metres, a tenth at twenty.
    const auto far{ Mathf::InverseLerp( 2.0f, 20.0f, distance ) };
    Sound->SetVolume( Mathf::Lerp( 1.0f, 0.1f, far ) );
    Sound->SetPitch( Mathf::Lerp( 1.2f, 0.8f, far * far * ( 3.0f - 2.0f * far ) ) );
    ```

### MoveTowards and SmoothDamp

`MoveTowards` brings a number closer to a target by at most a certain amount, so that it changes at a steady rate. `SmoothDamp` brings it closer as a soft spring would, and works like that of [Vector3](#smoothdamp), with a velocity that you keep in a field.

=== "C#"

    ```csharp
    static float MoveTowards(float current, float target, float maxDelta)
    static float SmoothDamp(float current, float target, ref float velocity, float smoothTime, float deltaTime)
    ```

    ```csharp
    // Fields: View is a Camera, Fade is a number.
    private void Update()
    {
        // Two seconds from 0 to 1.
        Fade = Mathf.MoveTowards(Fade, 1, Time.DeltaTime / 2);

        var wanted = Input.GetMouseButton(MouseButton.Right) ? 30.0f : 60.0f;
        View.FieldOfView = Mathf.SmoothDamp(View.FieldOfView, wanted, ref _velocity, 0.15f, Time.DeltaTime);
    }
    ```

=== "Lua"

    ```lua
    Mathf.MoveTowards( current: number, target: number, maxDelta: number ) -> number
    Mathf.SmoothDamp( current: number, target: number, velocity: number, smoothTime: number, deltaTime: number ) -> ( number, number )
    ```

    ```lua
    -- Fields: View is a Camera, Fade is a number.
    function Zoom:Start()
        self.velocity = 0
    end

    function Zoom:Update()
        -- Two seconds from 0 to 1.
        self.Fade = Mathf.MoveTowards( self.Fade, 1, Time.DeltaTime / 2 )

        local wanted = if Input.GetMouseButton( MouseButton.Right ) then 30 else 60
        self.View.FieldOfView, self.velocity = Mathf.SmoothDamp( self.View.FieldOfView, wanted, self.velocity, 0.15, Time.DeltaTime )
    end
    ```

=== "C++"

    ```cpp
    auto Mathf::MoveTowards( float current, float target, float maxDelta ) -> float;
    auto Mathf::SmoothDamp( float current, float target, float &velocity, float smoothTime, float deltaTime ) -> float;
    ```

    ```cpp
    // Fields: View is a Camera, Fade is a number.
    auto Zoom::Update() -> void {
        // Two seconds from 0 to 1.
        Fade = Mathf::MoveTowards( Fade, 1.0f, Time::GetDeltaTime() / 2.0f );

        const auto wanted{ Input::GetMouseButton( MouseButton::eRight ) ? 30.0f : 60.0f };
        View->SetFieldOfView( Mathf::SmoothDamp( View->GetFieldOfView(), wanted, mVelocity, 0.15f, Time::GetDeltaTime() ) );
    }
    ```

### Repeat and PingPong

`Repeat` keeps a growing number within a length by starting again at zero, as the hours of a clock do. `PingPong` lets it run to the length and back again. Both turn the time since the start into something that goes on forever. C++ has `Repeat`.

=== "C#"

    ```csharp
    static float Repeat(float value, float length)
    static float PingPong(float value, float length)
    ```

    ```csharp
    var time = (float)Time.Elapsed;
    Transform.LocalPosition = new Vector3(Mathf.PingPong(time, 3), 0, 0);
    Transform.LocalEulerAngles = new Vector3(0, Mathf.Repeat(time * 90, 360), 0);
    ```

=== "Lua"

    ```lua
    Mathf.Repeat( value: number, length: number ) -> number
    Mathf.PingPong( value: number, length: number ) -> number
    ```

    ```lua
    local time = Time.Elapsed
    self.Transform.LocalPosition = Vector3( Mathf.PingPong( time, 3 ), 0, 0 )
    self.Transform.LocalEulerAngles = Vector3( 0, Mathf.Repeat( time * 90, 360 ), 0 )
    ```

=== "C++"

    ```cpp
    auto Mathf::Repeat( float value, float length ) -> float;
    ```

    ```cpp
    const auto time{ static_cast<float>( Time::GetElapsed() ) };
    const auto toAndFro{ 3.0f - std::abs( Mathf::Repeat( time, 6.0f ) - 3.0f ) };
    GetTransform().SetLocalPosition( Vector3{ toAndFro, 0.0f, 0.0f } );
    GetTransform().SetLocalEulerAngles( Vector3{ 0.0f, Mathf::Repeat( time * 90.0f, 360.0f ), 0.0f } );
    ```

### DeltaAngle and LerpAngle

Angles start again after 360 degrees, so the way from 350 to 10 is 20 degrees and not 340. `DeltaAngle` gives that shortest difference, with a sign for the direction, and `LerpAngle` blends two angles along the shorter way. Lua has only the first, which is enough to do the second.

=== "C#"

    ```csharp
    static float DeltaAngle(float current, float target)
    static float LerpAngle(float a, float b, float t)
    ```

    ```csharp
    // Fields: Heading and Wanted are numbers.
    if (Mathf.Abs(Mathf.DeltaAngle(Heading, Wanted)) > 1)
    {
        Heading = Mathf.LerpAngle(Heading, Wanted, 5 * Time.DeltaTime);
    }
    ```

=== "Lua"

    ```lua
    Mathf.DeltaAngle( current: number, target: number ) -> number
    ```

    ```lua
    -- Fields: Heading and Wanted are numbers.
    local difference = Mathf.DeltaAngle( self.Heading, self.Wanted )

    if math.abs( difference ) > 1 then
        self.Heading += difference * 5 * Time.DeltaTime
    end
    ```

=== "C++"

    ```cpp
    auto Mathf::DeltaAngle( float current, float target ) -> float;
    auto Mathf::LerpAngle( float a, float b, float t ) -> float;
    ```

    ```cpp
    // Fields: Heading and Wanted are numbers.
    if ( std::abs( Mathf::DeltaAngle( Heading, Wanted ) ) > 1.0f ) {
        Heading = Mathf::LerpAngle( Heading, Wanted, 5.0f * Time::GetDeltaTime() );
    }
    ```

### Sign and Approximately

`Sign` is 1 for a positive number and for zero, and -1 for a negative one. `Approximately` is whether two decimal numbers are as good as equal, because after some arithmetic they are rarely equal to the last digit. Lua has `Sign`, C# has both, and in the others you write the comparison yourself.

=== "C#"

    ```csharp
    static float Sign(float value)
    static bool Approximately(float a, float b)
    ```

    ```csharp
    // Fields: Body is a Rigidbody.
    var speed = Body.Velocity.X;

    if (!Mathf.Approximately(speed, 0))
    {
        Transform.LocalScale = new Vector3(Mathf.Sign(speed), 1, 1);
    }
    ```

=== "Lua"

    ```lua
    Mathf.Sign( value: number ) -> number
    ```

    ```lua
    -- Fields: Body is a Rigidbody.
    local speed = self.Body.Velocity.X

    if math.abs( speed ) > 0.0001 then
        self.Transform.LocalScale = Vector3( Mathf.Sign( speed ), 1, 1 )
    end
    ```

=== "C++"

    ```cpp
    // Fields: Body is a Rigidbody.
    const auto speed{ Body->GetVelocity().mX };

    if ( std::abs( speed ) > 0.0001f ) {
        GetTransform().SetLocalScale( Vector3{ speed < 0.0f ? -1.0f : 1.0f, 1.0f, 1.0f } );
    }
    ```

### Rounding, roots and trigonometry

These are the usual functions, gathered in `Mathf` so that they work with `float` in C# without a conversion. `Floor`, `Ceil` and `Round` give a decimal number without its fraction, downwards, upwards or to the nearest, and the versions that end in `ToInt` give a whole number. `Sin`, `Cos` and `Tan` take radians, and `Atan2` gives radians. In Lua use the `math` library, where the names are in small letters, and in C++ use `<cmath>`.

=== "C#"

    ```csharp
    static float Abs(float value)
    static float Min(float a, float b)
    static float Max(float a, float b)
    static float Sqrt(float value)
    static float Pow(float value, float power)
    static float Floor(float value)
    static float Ceil(float value)
    static float Round(float value)
    static int FloorToInt(float value)
    static int CeilToInt(float value)
    static int RoundToInt(float value)
    static float Sin(float radians)
    static float Cos(float radians)
    static float Tan(float radians)
    static float Atan2(float y, float x)
    ```

    ```csharp
    // Fields: Coins is a number, Gem is a Transform.
    var angle = (float)Time.Elapsed;
    Gem.LocalPosition = new Vector3(Mathf.Cos(angle), 0, Mathf.Sin(angle)) * 2;

    Coins = Mathf.Max(Coins, 0);
    Debug.Log($"Level {Mathf.FloorToInt(Mathf.Sqrt(Coins))}, next at {Mathf.Pow(Mathf.Ceil(Mathf.Sqrt(Coins)), 2)}");
    ```

=== "Lua"

    ```lua
    -- Fields: Coins is a number, Gem is a Transform.
    local angle = Time.Elapsed
    self.Gem.LocalPosition = Vector3( math.cos( angle ), 0, math.sin( angle ) ) * 2

    self.Coins = math.max( self.Coins, 0 )
    Debug.Log( `Level {math.floor( math.sqrt( self.Coins ) )}, next at {math.pow( math.ceil( math.sqrt( self.Coins ) ), 2 )}` )
    ```

=== "C++"

    ```cpp
    // Fields: Coins is a number, Gem is a Transform.
    const auto angle{ static_cast<float>( Time::GetElapsed() ) };
    Gem->SetLocalPosition( Vector3{ std::cos( angle ), 0.0f, std::sin( angle ) } * 2.0f );

    Coins = std::max( Coins, 0.0f );
    const auto level{ static_cast<int>( std::floor( std::sqrt( Coins ) ) ) };
    Debug::Log( "Level " + std::to_string( level ) + ", next at " + std::to_string( std::pow( std::ceil( std::sqrt( Coins ) ), 2.0f ) ) );
    ```
