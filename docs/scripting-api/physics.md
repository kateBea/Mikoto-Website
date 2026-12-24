# Physics

The physics engine moves the bodies of a scene, keeps them from going through each other and answers questions about what is where. A scene uses Jolt for 3D or Box2D for 2D, and the same functions work with both. Forces and velocities are in metres, kilograms and seconds.

## Physics

### Gravity

The pull of the world, in metres per second squared, as a vector. On earth it points down with a length of about 9.81. It applies to every body that has not turned gravity off.

=== "C#"

    ```csharp
    static Vector3 Gravity { get; set; }
    ```

    ```csharp
    if (Input.GetKeyDown(Key.G))
    {
        // Upside down.
        Physics.Gravity = -Physics.Gravity;
    }
    ```

=== "Lua"

    ```lua
    Physics.Gravity: Vector3
    ```

    ```lua
    if Input.GetKeyDown( Key.G ) then
        -- Upside down.
        Physics.Gravity = -Physics.Gravity
    end
    ```

=== "C++"

    ```cpp
    static auto GetGravity() -> Vector3;
    static auto SetGravity( const Vector3 &value ) -> void;
    ```

    ```cpp
    if ( Input::GetKeyDown( Key::eG ) ) {
        // Upside down.
        Physics::SetGravity( -Physics::GetGravity() );
    }
    ```

### Raycast

Shoots an invisible line from a point in a direction and tells you what it meets first. It is how you find out what the player looks at, whether there is ground below, or where a bullet lands. The parameters are the start, the direction, the longest distance in metres and a mask of the layers to look at. Leave out the distance and it looks as far as it can, and leave out the mask and it sees every layer except Ignore Raycast. The answer is true when something was hit, and then the [RaycastHit](#raycasthit) says what and where. In C# and C++ the hit is a parameter that the function fills in, and in Lua it is the second result. Triggers are never hit.

=== "C#"

    ```csharp
    static bool Raycast(Vector3 origin, Vector3 direction, out RaycastHit hit, float maxDistance = 1000000, int layerMask = -3)
    ```

    ```csharp
    private void Update()
    {
        if (Input.GetKeyDown(Key.E) && Physics.Raycast(Transform.Position, Transform.Forward, out var hit, 3))
        {
            Debug.Log($"In front of me: {hit.Actor.Name}");
        }
    }
    ```

=== "Lua"

    ```lua
    Physics.Raycast( origin: Vector3, direction: Vector3, maxDistance: number?, layerMask: number? ) -> ( boolean, RaycastHit )
    ```

    ```lua
    function Interact:Update()
        if not Input.GetKeyDown( Key.E ) then
            return
        end

        local found, hit = Physics.Raycast( self.Transform.Position, self.Transform.Forward, 3 )

        if found then
            Debug.Log( `In front of me: {hit.Actor.Name}` )
        end
    end
    ```

=== "C++"

    ```cpp
    static auto Raycast( const Vector3 &origin, const Vector3 &direction, RaycastHit &hit, float maxDistance = 1000000.0f, std::int32_t layerMask = -3 ) -> bool;
    ```

    ```cpp
    auto Interact::Update() -> void {
        RaycastHit hit{};
        if ( Input::GetKeyDown( Key::eE ) && Physics::Raycast( GetTransform().GetPosition(), GetTransform().GetForward(), hit, 3.0f ) ) {
            Debug::Log( "In front of me: " + Actor{ hit.mActor }.GetName() );
        }
    }
    ```

### RaycastStatic

The same as `Raycast`, but it only sees bodies that never move, which is the level itself. Characters, crates and doors do not get in its way. Use it to keep a camera out of the walls or to put feet on the ground.

=== "C#"

    ```csharp
    static bool RaycastStatic(Vector3 origin, Vector3 direction, out RaycastHit hit, float maxDistance = 1000000, int layerMask = -3)
    ```

    ```csharp
    // Fields: Shadow is a Transform.
    if (Physics.RaycastStatic(Transform.Position, Vector3.Down, out var hit, 20))
    {
        Shadow.Position = hit.Point + hit.Normal * 0.01f;
    }
    ```

=== "Lua"

    ```lua
    Physics.RaycastStatic( origin: Vector3, direction: Vector3, maxDistance: number?, layerMask: number? ) -> ( boolean, RaycastHit )
    ```

    ```lua
    -- Fields: Shadow is a Transform.
    local found, hit = Physics.RaycastStatic( self.Transform.Position, Vector3.Down, 20 )
    if found then
        self.Shadow.Position = hit.Point + hit.Normal * 0.01
    end
    ```

=== "C++"

    ```cpp
    static auto RaycastStatic( const Vector3 &origin, const Vector3 &direction, RaycastHit &hit, float maxDistance = 1000000.0f, std::int32_t layerMask = -3 ) -> bool;
    ```

    ```cpp
    // Fields: Shadow is a Transform.
    RaycastHit hit{};
    if ( Physics::RaycastStatic( GetTransform().GetPosition(), Vector3{ 0.0f, -1.0f, 0.0f }, hit, 20.0f ) ) {
        Shadow->SetPosition( hit.mPoint + hit.mNormal * 0.01f );
    }
    ```

### SphereCast

Moves a ball along a direction and tells you what it touches first. The second parameter is the radius of the ball, and the others are those of `Raycast`. A thin ray slips through gaps that a character does not fit through, and this does not.

=== "C#"

    ```csharp
    static bool SphereCast(Vector3 origin, float radius, Vector3 direction, out RaycastHit hit, float maxDistance = 1000000, int layerMask = -3)
    ```

    ```csharp
    if (Physics.SphereCast(Transform.Position, 0.4f, Transform.Forward, out var hit, 2))
    {
        Debug.Log($"No room for a dash, there is something after {hit.Distance} metres.");
    }
    ```

=== "Lua"

    ```lua
    Physics.SphereCast( origin: Vector3, radius: number, direction: Vector3, maxDistance: number?, layerMask: number? ) -> ( boolean, RaycastHit )
    ```

    ```lua
    local found, hit = Physics.SphereCast( self.Transform.Position, 0.4, self.Transform.Forward, 2 )
    if found then
        Debug.Log( `No room for a dash, there is something after {hit.Distance} metres.` )
    end
    ```

=== "C++"

    ```cpp
    static auto SphereCast( const Vector3 &origin, float radius, const Vector3 &direction, RaycastHit &hit, float maxDistance = 1000000.0f, std::int32_t layerMask = -3 ) -> bool;
    ```

    ```cpp
    RaycastHit hit{};
    if ( Physics::SphereCast( GetTransform().GetPosition(), 0.4f, GetTransform().GetForward(), hit, 2.0f ) ) {
        Debug::Log( "No room for a dash, there is something after " + std::to_string( hit.mDistance ) + " metres." );
    }
    ```

### OverlapSphere

Returns the actors whose bodies touch a ball at a given place, each of them once. The parameters are the centre, the radius and the layer mask. The usual example is an explosion. Do not forget that the actor the script is on may be among the results.

=== "C#"

    ```csharp
    static Actor[] OverlapSphere(Vector3 center, float radius, int layerMask = -3)
    ```

    ```csharp
    private void Explode()
    {
        foreach (var victim in Physics.OverlapSphere(Transform.Position, 5))
        {
            var body = victim.GetComponent<Rigidbody>();

            if (body is not null)
            {
                var away = victim.Transform.Position - Transform.Position;
                body.AddForce(away.Normalized * 12, ForceMode.Impulse);
            }
        }
    }
    ```

=== "Lua"

    ```lua
    Physics.OverlapSphere( center: Vector3, radius: number, layerMask: number? ) -> { Actor }
    ```

    ```lua
    function Bomb:Explode()
        for _, victim in Physics.OverlapSphere( self.Transform.Position, 5 ) do
            local body = victim:GetComponent( "Rigidbody" )

            if body ~= nil then
                local away = victim.Transform.Position - self.Transform.Position
                body:AddForce( away.Normalized * 12, ForceMode.Impulse )
            end
        end
    end
    ```

=== "C++"

    ```cpp
    static auto OverlapSphere( const Vector3 &center, float radius, std::int32_t layerMask = -3 ) -> std::vector<Actor>;
    ```

    ```cpp
    auto Bomb::Explode() -> void {
        for ( const auto &victim: Physics::OverlapSphere( GetTransform().GetPosition(), 5.0f ) ) {
            auto body{ victim.GetComponent<Rigidbody>() };

            if ( body ) {
                const auto away{ victim.GetTransform()->GetPosition() - GetTransform().GetPosition() };
                body->AddForce( Normalize( away ) * 12.0f, ForceMode::eImpulse );
            }
        }
    }
    ```

### IgnoreLayerCollision and GetIgnoreLayerCollision

`IgnoreLayerCollision` makes everything on one layer pass through everything on another. The third parameter is true to ignore and false to let them collide again, and true is what you get without it. The change lasts until the game or Play ends. What is ignored from the beginning is set in the table of Project Settings, Tags and layers. `GetIgnoreLayerCollision` answers how it stands between two layers.

=== "C#"

    ```csharp
    static void IgnoreLayerCollision(int layerA, int layerB, bool ignore = true)
    static bool GetIgnoreLayerCollision(int layerA, int layerB)
    ```

    ```csharp
    var player = LayerMask.NameToLayer("Player");
    var ghosts = LayerMask.NameToLayer("Ghosts");

    if (!Physics.GetIgnoreLayerCollision(player, ghosts))
    {
        Physics.IgnoreLayerCollision(player, ghosts);
    }
    ```

=== "Lua"

    ```lua
    Physics.IgnoreLayerCollision( layerA: number, layerB: number, ignore: boolean? )
    Physics.GetIgnoreLayerCollision( layerA: number, layerB: number ) -> boolean
    ```

    ```lua
    local player = LayerMask.NameToLayer( "Player" )
    local ghosts = LayerMask.NameToLayer( "Ghosts" )

    if not Physics.GetIgnoreLayerCollision( player, ghosts ) then
        Physics.IgnoreLayerCollision( player, ghosts )
    end
    ```

=== "C++"

    ```cpp
    static auto IgnoreLayerCollision( std::int32_t layerA, std::int32_t layerB, bool ignore = true ) -> void;
    static auto GetIgnoreLayerCollision( std::int32_t layerA, std::int32_t layerB ) -> bool;
    ```

    ```cpp
    const auto player{ LayerMask::NameToLayer( "Player" ) };
    const auto ghosts{ LayerMask::NameToLayer( "Ghosts" ) };

    if ( !Physics::GetIgnoreLayerCollision( player, ghosts ) ) {
        Physics::IgnoreLayerCollision( player, ghosts );
    }
    ```

## RaycastHit

What a ray or a ball has hit. `Point` is the place in the world where it touched, `Normal` the direction the surface faces there, one metre long, `Distance` how far it was from the start, and `Actor` whose body it was. In C++ the parts are `mPoint`, `mNormal`, `mDistance` and `mActor`, and the last one is a plain reference that you turn into an actor with `Actor{ hit.mActor }`.

=== "C#"

    ```csharp
    if (Physics.Raycast(Transform.Position, Transform.Forward, out var hit))
    {
        Debug.DrawRay(hit.Point, hit.Normal, Color.Red, 1);
        Debug.Log($"Hit {hit.Actor.Name} from {hit.Distance} metres.");
    }
    ```

=== "Lua"

    ```lua
    local found, hit = Physics.Raycast( self.Transform.Position, self.Transform.Forward )
    if found then
        Debug.DrawRay( hit.Point, hit.Normal, Color.Red, 1 )
        Debug.Log( `Hit {hit.Actor.Name} from {hit.Distance} metres.` )
    end
    ```

=== "C++"

    ```cpp
    RaycastHit hit{};
    if ( Physics::Raycast( GetTransform().GetPosition(), GetTransform().GetForward(), hit ) ) {
        Debug::DrawRay( hit.mPoint, hit.mNormal, Color{ 1.0f, 0.0f, 0.0f, 1.0f }, 1.0f );
        Debug::Log( "Hit " + Actor{ hit.mActor }.GetName() + " from " + std::to_string( hit.mDistance ) + " metres." );
    }
    ```

## LayerMask

A layer has a number, and a mask is a set of layers in a single number, with one bit for each. Queries take a mask so that you can ask for several layers at once.

### GetMask

Turns names into a mask. Put all the names into one text, separated by commas. A name that the project does not have adds nothing to it.

=== "C#"

    ```csharp
    static int GetMask(string layerNames)
    ```

    ```csharp
    var mask = LayerMask.GetMask("Ground, Water");

    if (Physics.Raycast(Transform.Position, Vector3.Down, out var hit, 50, mask))
    {
        Debug.Log($"Standing above {hit.Actor.Name}");
    }
    ```

=== "Lua"

    ```lua
    LayerMask.GetMask( layerNames: string ) -> number
    ```

    ```lua
    local mask = LayerMask.GetMask( "Ground, Water" )

    local found, hit = Physics.Raycast( self.Transform.Position, Vector3.Down, 50, mask )
    if found then
        Debug.Log( `Standing above {hit.Actor.Name}` )
    end
    ```

=== "C++"

    ```cpp
    static auto GetMask( std::string_view layerNames ) -> std::int32_t;
    ```

    ```cpp
    const auto mask{ LayerMask::GetMask( "Ground, Water" ) };

    RaycastHit hit{};
    if ( Physics::Raycast( GetTransform().GetPosition(), Vector3{ 0.0f, -1.0f, 0.0f }, hit, 50.0f, mask ) ) {
        Debug::Log( "Standing above " + Actor{ hit.mActor }.GetName() );
    }
    ```

### NameToLayer and LayerToName

`NameToLayer` gives the number of the layer with a name, or -1 when there is none. `LayerToName` gives the name of a number, which is empty for a layer that nobody has named.

=== "C#"

    ```csharp
    static int NameToLayer(string layerName)
    static string LayerToName(int layer)
    ```

    ```csharp
    // Fields: Target is an Actor.
    Target.Layer = LayerMask.NameToLayer("Ground");
    Debug.Log($"It is on the layer {LayerMask.LayerToName(Target.Layer)}");
    ```

=== "Lua"

    ```lua
    LayerMask.NameToLayer( layerName: string ) -> number
    LayerMask.LayerToName( layer: number ) -> string
    ```

    ```lua
    -- Fields: Target is an Actor.
    self.Target.Layer = LayerMask.NameToLayer( "Ground" )
    Debug.Log( `It is on the layer {LayerMask.LayerToName( self.Target.Layer )}` )
    ```

=== "C++"

    ```cpp
    static auto NameToLayer( std::string_view layerName ) -> std::int32_t;
    static auto LayerToName( std::int32_t layer ) -> std::string;
    ```

    ```cpp
    // Fields: Target is an Actor.
    Target->SetLayer( LayerMask::NameToLayer( "Ground" ) );
    Debug::Log( "It is on the layer " + LayerMask::LayerToName( Target->GetLayer() ) );
    ```

### Everything and DefaultRaycastLayers

Two masks that are ready to use. `Everything` has every layer in it, also the one that raycasts normally skip. `DefaultRaycastLayers` has every layer but that one, and is what the queries use when you do not give them a mask.

=== "C#"

    ```csharp
    static int Everything { get; }
    static int DefaultRaycastLayers { get; }
    ```

    ```csharp
    var all = Physics.OverlapSphere(Transform.Position, 10, LayerMask.Everything);
    var usual = Physics.OverlapSphere(Transform.Position, 10, LayerMask.DefaultRaycastLayers);
    Debug.Log($"{all.Length} things around, {usual.Length} of them on the usual layers.");
    ```

=== "Lua"

    ```lua
    LayerMask.Everything: number  -- read-only
    LayerMask.DefaultRaycastLayers: number  -- read-only
    ```

    ```lua
    local all = Physics.OverlapSphere( self.Transform.Position, 10, LayerMask.Everything )
    local usual = Physics.OverlapSphere( self.Transform.Position, 10, LayerMask.DefaultRaycastLayers )
    Debug.Log( `{#all} things around, {#usual} of them on the usual layers.` )
    ```

=== "C++"

    ```cpp
    static auto GetEverything() -> std::int32_t;
    static auto GetDefaultRaycastLayers() -> std::int32_t;
    ```

    ```cpp
    const auto all{ Physics::OverlapSphere( GetTransform().GetPosition(), 10.0f, LayerMask::GetEverything() ) };
    const auto usual{ Physics::OverlapSphere( GetTransform().GetPosition(), 10.0f, LayerMask::GetDefaultRaycastLayers() ) };
    Debug::Log( std::to_string( all.size() ) + " things around, " + std::to_string( usual.size() ) + " of them on the usual layers." );
    ```

## Rigidbody

A rigidbody hands an actor over to the physics engine. It then falls, bounces and gets pushed. Move it with forces and velocities, not by writing to its transform, because the engine has its own idea of where it is.

### Velocity and AngularVelocity

`Velocity` is how fast the body moves and in which direction, in metres per second. `AngularVelocity` is how fast it spins about each axis of the world, in radians per second, so one full turn a second is about 6.28. Setting them changes the motion at once, whatever the mass is, which feels direct and suits a platformer.

=== "C#"

    ```csharp
    Vector3 Velocity { get; set; }
    Vector3 AngularVelocity { get; set; }
    ```

    ```csharp
    // Fields: Body is a Rigidbody.
    if (Input.GetActionDown("Jump"))
    {
        var velocity = Body.Velocity;
        Body.Velocity = new Vector3(velocity.X, 6, velocity.Z);
        Body.AngularVelocity = Vector3.Zero;
    }
    ```

=== "Lua"

    ```lua
    Rigidbody.Velocity: Vector3
    Rigidbody.AngularVelocity: Vector3
    ```

    ```lua
    -- Fields: Body is a Rigidbody.
    if Input.GetActionDown( "Jump" ) then
        local velocity = self.Body.Velocity
        self.Body.Velocity = Vector3( velocity.X, 6, velocity.Z )
        self.Body.AngularVelocity = Vector3.Zero
    end
    ```

=== "C++"

    ```cpp
    auto GetVelocity() -> Vector3;
    auto SetVelocity( const Vector3 &value ) -> void;
    auto GetAngularVelocity() -> Vector3;
    auto SetAngularVelocity( const Vector3 &value ) -> void;
    ```

    ```cpp
    // Fields: Body is a Rigidbody.
    if ( Input::GetActionDown( "Jump" ) ) {
        const auto velocity{ Body->GetVelocity() };
        Body->SetVelocity( Vector3{ velocity.mX, 6.0f, velocity.mZ } );
        Body->SetAngularVelocity( Vector3{} );
    }
    ```

### AddForce

Pushes the body. The first parameter is the direction and the strength, and the second says what the strength means, with the values of [ForceMode](enumerations.md#forcemode). `Force`, which you get without it, is a steady push over the whole physics step in newtons, so call it in every `FixedUpdate` while the engine is running. `Impulse` is a single kick, for a jump or an explosion. `Acceleration` and `VelocityChange` are the same two without regard to the mass.

=== "C#"

    ```csharp
    void AddForce(Vector3 force, ForceMode mode = ForceMode.Force)
    ```

    ```csharp
    // Fields: Body is a Rigidbody.
    private void FixedUpdate()
    {
        if (Input.GetKey(Key.Space))
        {
            Body.AddForce(Transform.Up * 30);
        }
    }

    private void OnMouseDown()
    {
        Body.AddForce(Vector3.Up * 5, ForceMode.Impulse);
    }
    ```

=== "Lua"

    ```lua
    Rigidbody:AddForce( force: Vector3, mode: ForceMode? )
    ```

    ```lua
    -- Fields: Body is a Rigidbody.
    function Rocket:FixedUpdate()
        if Input.GetKey( Key.Space ) then
            self.Body:AddForce( self.Transform.Up * 30 )
        end
    end

    function Rocket:OnMouseDown()
        self.Body:AddForce( Vector3.Up * 5, ForceMode.Impulse )
    end
    ```

=== "C++"

    ```cpp
    auto AddForce( const Vector3 &force, ForceMode mode = ForceMode::eForce ) -> void;
    ```

    ```cpp
    // Fields: Body is a Rigidbody.
    auto Rocket::FixedUpdate() -> void {
        if ( Input::GetKey( Key::eSpace ) ) {
            Body->AddForce( GetTransform().GetUp() * 30.0f );
        }
    }

    auto Rocket::OnMouseDown() -> void {
        Body->AddForce( kUp * 5.0f, ForceMode::eImpulse );
    }
    ```

### AddTorque

Twists the body about its centre. The direction of the vector is the axis and its length the strength, and the second parameter is that of `AddForce`.

=== "C#"

    ```csharp
    void AddTorque(Vector3 torque, ForceMode mode = ForceMode.Force)
    ```

    ```csharp
    // Fields: Body is a Rigidbody.
    private void FixedUpdate()
    {
        Body.AddTorque(Transform.Right * Input.GetAxis("Vertical") * 15);
    }
    ```

=== "Lua"

    ```lua
    Rigidbody:AddTorque( torque: Vector3, mode: ForceMode? )
    ```

    ```lua
    -- Fields: Body is a Rigidbody.
    function Wheel:FixedUpdate()
        self.Body:AddTorque( self.Transform.Right * Input.GetAxis( "Vertical" ) * 15 )
    end
    ```

=== "C++"

    ```cpp
    auto AddTorque( const Vector3 &torque, ForceMode mode = ForceMode::eForce ) -> void;
    ```

    ```cpp
    // Fields: Body is a Rigidbody.
    auto Wheel::FixedUpdate() -> void {
        Body->AddTorque( GetTransform().GetRight() * Input::GetAxis( "Vertical" ) * 15.0f );
    }
    ```

### Mass, UseGravity and FreezeRotation

`Mass` is the weight in kilograms and decides how much a force does and who gives way in a collision. `UseGravity` is whether the body falls. `FreezeRotation` keeps it from turning over, which a character needs. That last one works in 2D scenes only for now.

=== "C#"

    ```csharp
    float Mass { get; set; }
    bool UseGravity { get; set; }
    bool FreezeRotation { get; set; }
    ```

    ```csharp
    // Fields: Balloon and Hero are Rigidbodys.
    Balloon.Mass = 0.2f;
    Balloon.UseGravity = false;
    Hero.FreezeRotation = true;
    ```

=== "Lua"

    ```lua
    Rigidbody.Mass: number
    Rigidbody.UseGravity: boolean
    Rigidbody.FreezeRotation: boolean
    ```

    ```lua
    -- Fields: Balloon and Hero are Rigidbodys.
    self.Balloon.Mass = 0.2
    self.Balloon.UseGravity = false
    self.Hero.FreezeRotation = true
    ```

=== "C++"

    ```cpp
    auto GetMass() -> float;
    auto SetMass( float value ) -> void;
    auto GetUseGravity() -> bool;
    auto SetUseGravity( bool value ) -> void;
    auto GetFreezeRotation() -> bool;
    auto SetFreezeRotation( bool value ) -> void;
    ```

    ```cpp
    // Fields: Balloon and Hero are Rigidbodys.
    Balloon->SetMass( 0.2f );
    Balloon->SetUseGravity( false );
    Hero->SetFreezeRotation( true );
    ```

### IsKinematic, MovePosition and MoveRotation

A kinematic body goes only where a script puts it. Nothing can push it, but it pushes everything else, which is right for lifts, sliding doors and moving platforms. Move it with `MovePosition` and `MoveRotation`, in `FixedUpdate`. They take the place and the rotation in the world that it should have after the step, and the engine works out how fast it had to move to get there, so that things standing on it are carried along. Writing to the transform would only make it appear somewhere else.

=== "C#"

    ```csharp
    bool IsKinematic { get; set; }
    void MovePosition(Vector3 position)
    void MoveRotation(Quaternion rotation)
    ```

    ```csharp
    // Fields: Body is a Rigidbody, Bottom is a Vector3.
    private void Start()
    {
        Body.IsKinematic = true;
        Bottom = Transform.Position;
    }

    private void FixedUpdate()
    {
        var height = Mathf.Clamp(Transform.Position.Y + Time.DeltaTime, Bottom.Y, Bottom.Y + 4);
        Body.MovePosition(new Vector3(Bottom.X, height, Bottom.Z));
        Body.MoveRotation(Transform.Rotation * Quaternion.Euler(0, 20 * Time.DeltaTime, 0));
    }
    ```

=== "Lua"

    ```lua
    Rigidbody.IsKinematic: boolean
    Rigidbody:MovePosition( position: Vector3 )
    Rigidbody:MoveRotation( rotation: Quaternion )
    ```

    ```lua
    -- Fields: Body is a Rigidbody, Bottom is a Vector3.
    function Lift:Start()
        self.Body.IsKinematic = true
        self.Bottom = self.Transform.Position
    end

    function Lift:FixedUpdate()
        local height = Mathf.Clamp( self.Transform.Position.Y + Time.DeltaTime, self.Bottom.Y, self.Bottom.Y + 4 )
        self.Body:MovePosition( Vector3( self.Bottom.X, height, self.Bottom.Z ) )
        self.Body:MoveRotation( self.Transform.Rotation * Quaternion.Euler( 0, 20 * Time.DeltaTime, 0 ) )
    end
    ```

=== "C++"

    ```cpp
    auto GetIsKinematic() -> bool;
    auto SetIsKinematic( bool value ) -> void;
    auto MovePosition( const Vector3 &position ) -> void;
    auto MoveRotation( const Quaternion &rotation ) -> void;
    ```

    ```cpp
    // Fields: Body is a Rigidbody, Bottom is a Vector3.
    auto Lift::Start() -> void {
        Body->SetIsKinematic( true );
        Bottom = GetTransform().GetPosition();
    }

    auto Lift::FixedUpdate() -> void {
        const auto height{ Mathf::Clamp( GetTransform().GetPosition().mY + Time::GetDeltaTime(), Bottom.mY, Bottom.mY + 4.0f ) };
        Body->MovePosition( Vector3{ Bottom.mX, height, Bottom.mZ } );
        Body->MoveRotation( GetTransform().GetRotation() * Euler( Vector3{ 0.0f, 20.0f * Time::GetDeltaTime(), 0.0f } ) );
    }
    ```

### IsSleeping and WakeUp

A body that has come to rest is put to sleep, which costs nothing until something touches it. `IsSleeping` tells you so, and is a good way to see whether the dice have stopped. `WakeUp` wakes it, for instance after you have taken away what it was lying on.

=== "C#"

    ```csharp
    bool IsSleeping { get; }
    void WakeUp()
    ```

    ```csharp
    // Fields: Dice is a Rigidbody.
    if (Dice.IsSleeping)
    {
        Debug.Log("The dice have come to rest.");
        Dice.WakeUp();
    }
    ```

=== "Lua"

    ```lua
    Rigidbody.IsSleeping: boolean  -- read-only
    Rigidbody:WakeUp()
    ```

    ```lua
    -- Fields: Dice is a Rigidbody.
    if self.Dice.IsSleeping then
        Debug.Log( "The dice have come to rest." )
        self.Dice:WakeUp()
    end
    ```

=== "C++"

    ```cpp
    auto GetIsSleeping() -> bool;
    auto WakeUp() -> void;
    ```

    ```cpp
    // Fields: Dice is a Rigidbody.
    if ( Dice->GetIsSleeping() ) {
        Debug::Log( "The dice have come to rest." );
        Dice->WakeUp();
    }
    ```

## Collider

The shape or the shapes with which an actor touches others, whether they are boxes, balls, capsules or meshes. The trigger messages hand you one, and its `Actor` is usually all you need from it.

### IsTrigger and AttachedRigidbody

`IsTrigger` is whether the shapes only report what goes through them instead of stopping it. It can only be read, and is set in the Inspector. `AttachedRigidbody` is the body that the shapes belong to, which may sit on a parent when a body is made of several parts. It is nothing for shapes that never move.

=== "C#"

    ```csharp
    bool IsTrigger { get; }
    Rigidbody? AttachedRigidbody { get; }
    ```

    ```csharp
    private void OnTriggerStay(Collider other)
    {
        var body = other.AttachedRigidbody;

        if (body is not null && !other.IsTrigger)
        {
            body.AddForce(Transform.Up * 20);
        }
    }
    ```

=== "Lua"

    ```lua
    Collider.IsTrigger: boolean  -- read-only
    Collider.AttachedRigidbody: Rigidbody?  -- read-only
    ```

    ```lua
    function Fan:OnTriggerStay( other )
        local body = other.AttachedRigidbody

        if body ~= nil and not other.IsTrigger then
            body:AddForce( self.Transform.Up * 20 )
        end
    end
    ```

=== "C++"

    ```cpp
    auto GetIsTrigger() -> bool;
    auto GetAttachedRigidbody() -> std::optional<Rigidbody>;
    ```

    ```cpp
    auto Fan::OnTriggerStay( const Collider &other ) -> void {
        auto body{ other.GetAttachedRigidbody() };

        if ( body && !other.GetIsTrigger() ) {
            body->AddForce( GetTransform().GetUp() * 20.0f );
        }
    }
    ```

## Collision

What the collision messages tell you. `Actor` is the other actor, `Point` the place in the world where the two touch, `Normal` the direction from this actor towards the other one at that place, and `RelativeVelocity` how fast the other one moves as seen from this one. The length of that last one is how hard the impact was.

=== "C#"

    ```csharp
    // Fields: Sound is an AudioSource.
    private void OnCollisionEnter(Collision collision)
    {
        var impact = collision.RelativeVelocity.Magnitude;

        if (impact > 3)
        {
            Sound.Volume = Mathf.Clamp01(impact / 10);
            Sound.Play();
            Debug.DrawRay(collision.Point, collision.Normal, Color.Red, 2);
            Debug.Log($"{collision.Actor.Name} broke the glass.");
        }
    }
    ```

=== "Lua"

    ```lua
    -- Fields: Sound is an AudioSource.
    function Glass:OnCollisionEnter( collision )
        local impact = collision.RelativeVelocity.Magnitude

        if impact > 3 then
            self.Sound.Volume = Mathf.Clamp01( impact / 10 )
            self.Sound:Play()
            Debug.DrawRay( collision.Point, collision.Normal, Color.Red, 2 )
            Debug.Log( `{collision.Actor.Name} broke the glass.` )
        end
    end
    ```

=== "C++"

    ```cpp
    // Fields: Sound is an AudioSource.
    auto Glass::OnCollisionEnter( const Collision &collision ) -> void {
        const auto impact{ Magnitude( collision.mRelativeVelocity ) };

        if ( impact > 3.0f ) {
            Sound->SetVolume( Mathf::Clamp01( impact / 10.0f ) );
            Sound->Play();
            Debug::DrawRay( collision.mPoint, collision.mNormal, Color{ 1.0f, 0.0f, 0.0f, 1.0f }, 2.0f );
            Debug::Log( Actor{ collision.mActor }.GetName() + " broke the glass." );
        }
    }
    ```

## CharacterController

A body for characters that walk. It does not tumble or bounce as a rigidbody does. You tell it where to go, and it takes care of gravity, climbs steps and slopes, stops at walls and stands on what it lands on.

### Move and IsGrounded

`Move` sets the velocity to walk with, in metres per second and in the world. Gravity comes on top of it, so leave Y at zero. The second parameter is a speed to jump with, upwards, and it has an effect only when the character stands on something. Call `Move` once in every frame, also when the player does not press anything, because the character keeps the last velocity it was given. `IsGrounded` is whether it stands on something at the moment.

=== "C#"

    ```csharp
    void Move(Vector3 velocity, float jumpSpeed = 0)
    bool IsGrounded { get; }
    ```

    ```csharp
    // Fields: Body is a CharacterController.
    private void Update()
    {
        var walk = new Vector3(Input.GetAxis("Horizontal"), 0, Input.GetAxis("Vertical"));
        var jump = 0.0f;

        if (Body.IsGrounded && Input.GetActionDown("Jump"))
        {
            jump = 6;
        }

        Body.Move(walk * 5, jump);
    }
    ```

=== "Lua"

    ```lua
    CharacterController:Move( velocity: Vector3, jumpSpeed: number? )
    CharacterController.IsGrounded: boolean  -- read-only
    ```

    ```lua
    -- Fields: Body is a CharacterController.
    function Player:Update()
        local walk = Vector3( Input.GetAxis( "Horizontal" ), 0, Input.GetAxis( "Vertical" ) )
        local jump = 0.0

        if self.Body.IsGrounded and Input.GetActionDown( "Jump" ) then
            jump = 6
        end

        self.Body:Move( walk * 5, jump )
    end
    ```

=== "C++"

    ```cpp
    auto Move( const Vector3 &velocity, float jumpSpeed = 0.0f ) -> void;
    auto GetIsGrounded() -> bool;
    ```

    ```cpp
    // Fields: Body is a CharacterController.
    auto Player::Update() -> void {
        const auto walk{ Vector3{ Input::GetAxis( "Horizontal" ), 0.0f, Input::GetAxis( "Vertical" ) } };
        auto jump{ 0.0f };

        if ( Body->GetIsGrounded() && Input::GetActionDown( "Jump" ) ) {
            jump = 6.0f;
        }

        Body->Move( walk * 5.0f, jump );
    }
    ```

## ControllerHit

What `OnControllerColliderHit` tells you. `Actor` is what the character touches, `Point` is where, `Normal` points from that surface towards the character, and `MoveDirection` is the way the character was going.

=== "C#"

    ```csharp
    private void OnControllerColliderHit(ControllerHit hit)
    {
        // A surface that faces sideways is a wall.
        if (hit.Normal.Y < 0.3f && hit.MoveDirection.Magnitude > 0)
        {
            Debug.DrawRay(hit.Point, hit.Normal, Color.Green);
            Debug.Log($"Walking against {hit.Actor.Name}");
        }
    }
    ```

=== "Lua"

    ```lua
    function Player:OnControllerColliderHit( hit )
        -- A surface that faces sideways is a wall.
        if hit.Normal.Y < 0.3 and hit.MoveDirection.Magnitude > 0 then
            Debug.DrawRay( hit.Point, hit.Normal, Color.Green )
            Debug.Log( `Walking against {hit.Actor.Name}` )
        end
    end
    ```

=== "C++"

    ```cpp
    auto Player::OnControllerColliderHit( const ControllerHit &hit ) -> void {
        // A surface that faces sideways is a wall.
        if ( hit.mNormal.mY < 0.3f && Magnitude( hit.mMoveDirection ) > 0.0f ) {
            Debug::DrawRay( hit.mPoint, hit.mNormal, Color{ 0.0f, 1.0f, 0.0f, 1.0f } );
            Debug::Log( "Walking against " + Actor{ hit.mActor }.GetName() );
        }
    }
    ```

## Vehicle

A car or anything else with wheels and an engine. Its wheels, gears and suspension are set up in the Inspector, and a script is only its driver.

### SetInputs

Presses the pedals and turns the wheel. The throttle and the steering go from -1 to 1, where a negative throttle is reverse and a positive steering is to the right. The brake and the hand brake go from 0 to 1, and you can leave out the hand brake. The vehicle keeps what it was told, so call it in every frame.

=== "C#"

    ```csharp
    void SetInputs(float throttle, float steering, float brake, float handBrake = 0)
    ```

    ```csharp
    // Fields: Car is a Vehicle.
    var brake = Input.GetKey(Key.S) ? 1.0f : 0.0f;
    var handBrake = Input.GetKey(Key.Space) ? 1.0f : 0.0f;
    Car.SetInputs(Input.GetAxis("Vertical"), Input.GetAxis("Horizontal"), brake, handBrake);
    ```

=== "Lua"

    ```lua
    Vehicle:SetInputs( throttle: number, steering: number, brake: number, handBrake: number? )
    ```

    ```lua
    -- Fields: Car is a Vehicle.
    local brake = if Input.GetKey( Key.S ) then 1.0 else 0.0
    local handBrake = if Input.GetKey( Key.Space ) then 1.0 else 0.0
    self.Car:SetInputs( Input.GetAxis( "Vertical" ), Input.GetAxis( "Horizontal" ), brake, handBrake )
    ```

=== "C++"

    ```cpp
    auto SetInputs( float throttle, float steering, float brake, float handBrake = 0.0f ) -> void;
    ```

    ```cpp
    // Fields: Car is a Vehicle.
    const auto brake{ Input::GetKey( Key::eS ) ? 1.0f : 0.0f };
    const auto handBrake{ Input::GetKey( Key::eSpace ) ? 1.0f : 0.0f };
    Car->SetInputs( Input::GetAxis( "Vertical" ), Input::GetAxis( "Horizontal" ), brake, handBrake );
    ```

### ForwardSpeed and Velocity

`ForwardSpeed` is what the speedometer shows, in metres per second, and is negative in reverse. Multiply it by 3.6 for kilometres per hour. `Velocity` is the full movement of the body, which also has a part to the side when the car drifts.

=== "C#"

    ```csharp
    float ForwardSpeed { get; }
    Vector3 Velocity { get; }
    ```

    ```csharp
    // Fields: Car is a Vehicle, Hud is a Canvas.
    var speed = Car.ForwardSpeed * 3.6f;
    Hud.SetText("Speed", $"{speed} km/h");
    Hud.SetVisible("Drifting", Car.Velocity.Magnitude > Car.ForwardSpeed + 2);
    ```

=== "Lua"

    ```lua
    Vehicle.ForwardSpeed: number  -- read-only
    Vehicle.Velocity: Vector3  -- read-only
    ```

    ```lua
    -- Fields: Car is a Vehicle, Hud is a Canvas.
    local speed = self.Car.ForwardSpeed * 3.6
    self.Hud:SetText( "Speed", `{speed} km/h` )
    self.Hud:SetVisible( "Drifting", self.Car.Velocity.Magnitude > self.Car.ForwardSpeed + 2 )
    ```

=== "C++"

    ```cpp
    auto GetForwardSpeed() -> float;
    auto GetVelocity() -> Vector3;
    ```

    ```cpp
    // Fields: Car is a Vehicle, Hud is a Canvas.
    const auto speed{ Car->GetForwardSpeed() * 3.6f };
    Hud->SetText( "Speed", std::to_string( speed ) + " km/h" );
    Hud->SetVisible( "Drifting", Magnitude( Car->GetVelocity() ) > Car->GetForwardSpeed() + 2.0f );
    ```

### ResetPose

Puts the vehicle somewhere else, stops it and lets go of the controls. The parameters are the place in the world and the rotation as three angles in degrees. Use it when the car lies on its roof or has fallen out of the world.

=== "C#"

    ```csharp
    void ResetPose(Vector3 position, Vector3 eulerAngles)
    ```

    ```csharp
    // Fields: Car is a Vehicle.
    if (Input.GetKeyDown(Key.R))
    {
        var place = Car.Transform.Position + Vector3.Up * 2;
        Car.ResetPose(place, new Vector3(0, Car.Transform.EulerAngles.Y, 0));
    }
    ```

=== "Lua"

    ```lua
    Vehicle:ResetPose( position: Vector3, eulerAngles: Vector3 )
    ```

    ```lua
    -- Fields: Car is a Vehicle.
    if Input.GetKeyDown( Key.R ) then
        local place = self.Car.Transform.Position + Vector3.Up * 2
        self.Car:ResetPose( place, Vector3( 0, self.Car.Transform.EulerAngles.Y, 0 ) )
    end
    ```

=== "C++"

    ```cpp
    auto ResetPose( const Vector3 &position, const Vector3 &eulerAngles ) -> void;
    ```

    ```cpp
    // Fields: Car is a Vehicle.
    if ( Input::GetKeyDown( Key::eR ) ) {
        const auto place{ Car->GetTransform().GetPosition() + kUp * 2.0f };
        Car->ResetPose( place, Vector3{ 0.0f, Car->GetTransform().GetEulerAngles().mY, 0.0f } );
    }
    ```
