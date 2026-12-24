# World

## Terrain

These functions work with the ground at a place in the world, whichever terrain that belongs to. Only the X and the Z of the place count, so it can be above the ground or below it.

### IsAt, GetHeight, GetNormal and GetLayer

`IsAt` is whether there is a terrain at that place, and not a hole in one. `GetHeight` is the height of the ground in the world, which puts things on it without a raycast. `GetNormal` is the direction the ground faces, one metre long, so a Y of nearly 1 is flat. `GetLayer` is the name of the material that shows most there, such as `Grass`, for the sound of footsteps. Where there is no terrain, the height is that of the place you passed, the direction is straight up and the name is empty.

=== "C#"

    ```csharp
    static bool IsAt(Vector3 position)
    static float GetHeight(Vector3 position)
    static Vector3 GetNormal(Vector3 position)
    static string GetLayer(Vector3 position)
    ```

    ```csharp
    // Fields: Steps is an AudioSource.
    private void Update()
    {
        var place = Transform.Position;

        if (Terrain.IsAt(place))
        {
            Transform.Position = new Vector3(place.X, Terrain.GetHeight(place), place.Z);
        }

        if (Terrain.GetNormal(place).Y < 0.7f)
        {
            Debug.Log("Too steep.");
        }
    }

    private void OnAnimationEvent(string name)
    {
        Steps.PlayClip(Terrain.GetLayer(Transform.Position) == "Grass" ? "Assets/Audio/Grass.wav" : "Assets/Audio/Gravel.wav");
    }
    ```

=== "Lua"

    ```lua
    Terrain.IsAt( position: Vector3 ) -> boolean
    Terrain.GetHeight( position: Vector3 ) -> number
    Terrain.GetNormal( position: Vector3 ) -> Vector3
    Terrain.GetLayer( position: Vector3 ) -> string
    ```

    ```lua
    -- Fields: Steps is an AudioSource.
    function Sheep:Update()
        local place = self.Transform.Position

        if Terrain.IsAt( place ) then
            self.Transform.Position = Vector3( place.X, Terrain.GetHeight( place ), place.Z )
        end

        if Terrain.GetNormal( place ).Y < 0.7 then
            Debug.Log( "Too steep." )
        end
    end

    function Sheep:OnAnimationEvent( name )
        self.Steps:PlayClip( if Terrain.GetLayer( self.Transform.Position ) == "Grass" then "Assets/Audio/Grass.wav" else "Assets/Audio/Gravel.wav" )
    end
    ```

=== "C++"

    ```cpp
    static auto IsAt( const Vector3 &position ) -> bool;
    static auto GetHeight( const Vector3 &position ) -> float;
    static auto GetNormal( const Vector3 &position ) -> Vector3;
    static auto GetLayer( const Vector3 &position ) -> std::string;
    ```

    ```cpp
    // Fields: Steps is an AudioSource.
    auto Sheep::Update() -> void {
        const auto place{ GetTransform().GetPosition() };

        if ( Terrain::IsAt( place ) ) {
            GetTransform().SetPosition( Vector3{ place.mX, Terrain::GetHeight( place ), place.mZ } );
        }

        if ( Terrain::GetNormal( place ).mY < 0.7f ) {
            Debug::Log( "Too steep." );
        }
    }

    auto Sheep::OnAnimationEvent( std::string_view ) -> void {
        Steps->PlayClip( Terrain::GetLayer( GetTransform().GetPosition() ) == "Grass" ? "Assets/Audio/Grass.wav" : "Assets/Audio/Gravel.wav" );
    }
    ```

### Sculpt

Digs a pit into the ground. The parameters are the middle, the radius and the depth in metres, and a negative depth makes a hill. The last one is a grey picture that gives the pit its shape, as a path relative to the project, and an empty text makes a round one. Everything sees the change at once, and bodies that lie there move with the ground. It lasts until the scene is loaded again.

=== "C#"

    ```csharp
    static void Sculpt(Vector3 position, float radius, float depth, string mask)
    ```

    ```csharp
    private void OnCollisionEnter(Collision collision)
    {
        Terrain.Sculpt(collision.Point, 4, 1.5f, "");
    }
    ```

=== "Lua"

    ```lua
    Terrain.Sculpt( position: Vector3, radius: number, depth: number, mask: string )
    ```

    ```lua
    function Meteor:OnCollisionEnter( collision )
        Terrain.Sculpt( collision.Point, 4, 1.5, "" )
    end
    ```

=== "C++"

    ```cpp
    static auto Sculpt( const Vector3 &position, float radius, float depth, std::string_view mask ) -> void;
    ```

    ```cpp
    auto Meteor::OnCollisionEnter( const Collision &collision ) -> void {
        Terrain::Sculpt( collision.mPoint, 4.0f, 1.5f, "" );
    }
    ```

### Paint

Paints one of the materials of the terrain, given by its name, with a radius in metres and a strength from 0 to 1 that fades towards the edge.

=== "C#"

    ```csharp
    static void Paint(Vector3 position, float radius, string layer, float strength)
    ```

    ```csharp
    private void OnCollisionEnter(Collision collision)
    {
        Terrain.Paint(collision.Point, 6, "Burnt", 1);
    }
    ```

=== "Lua"

    ```lua
    Terrain.Paint( position: Vector3, radius: number, layer: string, strength: number )
    ```

    ```lua
    function Meteor:OnCollisionEnter( collision )
        Terrain.Paint( collision.Point, 6, "Burnt", 1 )
    end
    ```

=== "C++"

    ```cpp
    static auto Paint( const Vector3 &position, float radius, std::string_view layer, float strength ) -> void;
    ```

    ```cpp
    auto Meteor::OnCollisionEnter( const Collision &collision ) -> void {
        Terrain::Paint( collision.mPoint, 6.0f, "Burnt", 1.0f );
    }
    ```

## Water

A sea, a lake or a river. `Sample` belongs to the type and asks any water of the scene, and everything else is about the waves of one actor.

### Sample

Finds the surface of the water straight above or below a place, with its waves as they are at this moment. It is false where there is no water. The [WaterSample](#watersample) it gives you is filled in like the hit of a raycast, and in Lua it is the second result.

=== "C#"

    ```csharp
    static bool Sample(Vector3 position, out WaterSample sample)
    ```

    ```csharp
    // Fields: Cork is a Transform.
    if (Water.Sample(Cork.Position, out var sample))
    {
        Cork.Position = sample.Point;
    }
    ```

=== "Lua"

    ```lua
    Water.Sample( position: Vector3 ) -> ( boolean, WaterSample )
    ```

    ```lua
    -- Fields: Cork is a Transform.
    local found, sample = Water.Sample( self.Cork.Position )
    if found then
        self.Cork.Position = sample.Point
    end
    ```

=== "C++"

    ```cpp
    static auto Sample( const Vector3 &position, WaterSample &sample ) -> bool;
    ```

    ```cpp
    // Fields: Cork is a Transform.
    WaterSample sample{};
    if ( Water::Sample( Cork->GetPosition(), sample ) ) {
        Cork->SetPosition( sample.mPoint );
    }
    ```

### BlendTo and BlendToAsset

`BlendTo` changes the whole sea to one of the states of [SeaState](enumerations.md#seastate), from calm to storm, within a number of seconds and without a jump. Without the seconds it changes at once. `BlendToAsset` does the same with a sea that you described yourself in a file.

=== "C#"

    ```csharp
    void BlendTo(SeaState state, float seconds = 0)
    void BlendToAsset(string path, float seconds = 0)
    ```

    ```csharp
    // Fields: Sea is a Water.
    private void OnTriggerEnter(Collider other)
    {
        Sea.BlendTo(SeaState.Storm, 30);
    }

    private void OnTriggerExit(Collider other)
    {
        Sea.BlendToAsset("Assets/Water/Harbour.mktsea", 15);
    }
    ```

=== "Lua"

    ```lua
    Water:BlendTo( state: SeaState, seconds: number? )
    Water:BlendToAsset( path: string, seconds: number? )
    ```

    ```lua
    -- Fields: Sea is a Water.
    function Storm:OnTriggerEnter( other )
        self.Sea:BlendTo( SeaState.Storm, 30 )
    end

    function Storm:OnTriggerExit( other )
        self.Sea:BlendToAsset( "Assets/Water/Harbour.mktsea", 15 )
    end
    ```

=== "C++"

    ```cpp
    auto BlendTo( SeaState state, float seconds = 0.0f ) -> void;
    auto BlendToAsset( std::string_view path, float seconds = 0.0f ) -> void;
    ```

    ```cpp
    // Fields: Sea is a Water.
    auto Storm::OnTriggerEnter( const Collider & ) -> void {
        Sea->BlendTo( SeaState::eStorm, 30.0f );
    }

    auto Storm::OnTriggerExit( const Collider & ) -> void {
        Sea->BlendToAsset( "Assets/Water/Harbour.mktsea", 15.0f );
    }
    ```

### WindSpeed and WindDirection

The wind that makes the waves of this water. The speed is in metres per second, and changing it changes the waves at once. The direction is where it blows to, in degrees from the X axis of the water towards its Z axis.

=== "C#"

    ```csharp
    float WindSpeed { get; set; }
    float WindDirection { get; set; }
    ```

    ```csharp
    // Fields: Sea is a Water.
    Sea.WindSpeed = 9;
    Sea.WindDirection = 45;
    ```

=== "Lua"

    ```lua
    Water.WindSpeed: number
    Water.WindDirection: number
    ```

    ```lua
    -- Fields: Sea is a Water.
    self.Sea.WindSpeed = 9
    self.Sea.WindDirection = 45
    ```

=== "C++"

    ```cpp
    auto GetWindSpeed() -> float;
    auto SetWindSpeed( float value ) -> void;
    auto GetWindDirection() -> float;
    auto SetWindDirection( float value ) -> void;
    ```

    ```cpp
    // Fields: Sea is a Water.
    Sea->SetWindSpeed( 9.0f );
    Sea->SetWindDirection( 45.0f );
    ```

### SwellHeight, SwellPeriod and SwellDirection

Swell is made of the long, even waves that come from far away. These are its height in metres, the seconds from one wave to the next, and the direction it runs to, measured like that of the wind.

=== "C#"

    ```csharp
    float SwellHeight { get; set; }
    float SwellPeriod { get; set; }
    float SwellDirection { get; set; }
    ```

    ```csharp
    // Fields: Sea is a Water.
    Sea.SwellHeight = 1.2f;
    Sea.SwellPeriod = 9;
    Sea.SwellDirection = 80;
    ```

=== "Lua"

    ```lua
    Water.SwellHeight: number
    Water.SwellPeriod: number
    Water.SwellDirection: number
    ```

    ```lua
    -- Fields: Sea is a Water.
    self.Sea.SwellHeight = 1.2
    self.Sea.SwellPeriod = 9
    self.Sea.SwellDirection = 80
    ```

=== "C++"

    ```cpp
    auto GetSwellHeight() -> float;
    auto SetSwellHeight( float value ) -> void;
    auto GetSwellPeriod() -> float;
    auto SetSwellPeriod( float value ) -> void;
    auto GetSwellDirection() -> float;
    auto SetSwellDirection( float value ) -> void;
    ```

    ```cpp
    // Fields: Sea is a Water.
    Sea->SetSwellHeight( 1.2f );
    Sea->SetSwellPeriod( 9.0f );
    Sea->SetSwellDirection( 80.0f );
    ```

### Choppiness, Spray, TimeScale and WaveHeight

`Choppiness` is how sharp the crests are, from 0 to 2. `Spray` multiplies the drops that fly off them. `TimeScale` is how fast the waves move, where one is as in nature and zero holds them still. `WaveHeight` can only be read, and is about how far the highest waves rise above still water, in metres.

=== "C#"

    ```csharp
    float Choppiness { get; set; }
    float Spray { get; set; }
    float TimeScale { get; set; }
    float WaveHeight { get; }
    ```

    ```csharp
    // Fields: Sea is a Water.
    Sea.Choppiness = 1.4f;
    Sea.Spray = Sea.WaveHeight > 2 ? 1.5f : 0.5f;
    Sea.TimeScale = 0.8f;
    ```

=== "Lua"

    ```lua
    Water.Choppiness: number
    Water.Spray: number
    Water.TimeScale: number
    Water.WaveHeight: number  -- read-only
    ```

    ```lua
    -- Fields: Sea is a Water.
    self.Sea.Choppiness = 1.4
    self.Sea.Spray = if self.Sea.WaveHeight > 2 then 1.5 else 0.5
    self.Sea.TimeScale = 0.8
    ```

=== "C++"

    ```cpp
    auto GetChoppiness() -> float;
    auto SetChoppiness( float value ) -> void;
    auto GetSpray() -> float;
    auto SetSpray( float value ) -> void;
    auto GetTimeScale() -> float;
    auto SetTimeScale( float value ) -> void;
    auto GetWaveHeight() -> float;
    ```

    ```cpp
    // Fields: Sea is a Water.
    Sea->SetChoppiness( 1.4f );
    Sea->SetSpray( Sea->GetWaveHeight() > 2.0f ? 1.5f : 0.5f );
    Sea->SetTimeScale( 0.8f );
    ```

## WaterSample

What the water is like at a place. `Point` is on the surface, `Normal` is the direction it faces there, `Flow` is the current of a river in metres per second, and `Foam` how white it is, from 0 to 1.

=== "C#"

    ```csharp
    // Fields: Boat is a Rigidbody.
    private void FixedUpdate()
    {
        if (Water.Sample(Transform.Position, out var sample))
        {
            // Drift with the river.
            Boat.AddForce(sample.Flow * Boat.Mass);
            Debug.DrawRay(sample.Point, sample.Normal, Color.Blue);

            if (sample.Foam > 0.8f)
            {
                CameraShake.Play(0.2f);
            }
        }
    }
    ```

=== "Lua"

    ```lua
    -- Fields: Boat is a Rigidbody.
    function Raft:FixedUpdate()
        local found, sample = Water.Sample( self.Transform.Position )
        if found then
            -- Drift with the river.
            self.Boat:AddForce( sample.Flow * self.Boat.Mass )
            Debug.DrawRay( sample.Point, sample.Normal, Color.Blue )

            if sample.Foam > 0.8 then
                CameraShake.Play( 0.2 )
            end
        end
    end
    ```

=== "C++"

    ```cpp
    // Fields: Boat is a Rigidbody.
    auto Raft::FixedUpdate() -> void {
        WaterSample sample{};
        if ( Water::Sample( GetTransform().GetPosition(), sample ) ) {
            // Drift with the river.
            Boat->AddForce( sample.mFlow * Boat->GetMass() );
            Debug::DrawRay( sample.mPoint, sample.mNormal, Color{ 0.0f, 0.0f, 1.0f, 1.0f } );

            if ( sample.mFoam > 0.8f ) {
                CameraShake::Play( 0.2f );
            }
        }
    }
    ```

## DryArea

A space that water stays out of and that moves with its actor, so that the sea does not run through the hull of a boat.

### Enabled, HalfExtents and FitsMesh

`Enabled` is whether it keeps the water out. Switch it off when the boat springs a leak. `HalfExtents` is half of the size of its box in metres, in the space of the actor. `FitsMesh` uses a simple shape around the actor's mesh in place of the box.

=== "C#"

    ```csharp
    bool Enabled { get; set; }
    Vector3 HalfExtents { get; set; }
    bool FitsMesh { get; set; }
    ```

    ```csharp
    // Fields: Hull is a DryArea.
    private void Start()
    {
        Hull.FitsMesh = false;
        Hull.HalfExtents = new Vector3(1, 0.6f, 2.5f);
    }

    private void OnCollisionEnter(Collision collision)
    {
        if (collision.RelativeVelocity.Magnitude > 5)
        {
            Hull.Enabled = false;
        }
    }
    ```

=== "Lua"

    ```lua
    DryArea.Enabled: boolean
    DryArea.HalfExtents: Vector3
    DryArea.FitsMesh: boolean
    ```

    ```lua
    -- Fields: Hull is a DryArea.
    function Boat:Start()
        self.Hull.FitsMesh = false
        self.Hull.HalfExtents = Vector3( 1, 0.6, 2.5 )
    end

    function Boat:OnCollisionEnter( collision )
        if collision.RelativeVelocity.Magnitude > 5 then
            self.Hull.Enabled = false
        end
    end
    ```

=== "C++"

    ```cpp
    auto GetEnabled() -> bool;
    auto SetEnabled( bool value ) -> void;
    auto GetHalfExtents() -> Vector3;
    auto SetHalfExtents( const Vector3 &value ) -> void;
    auto GetFitsMesh() -> bool;
    auto SetFitsMesh( bool value ) -> void;
    ```

    ```cpp
    // Fields: Hull is a DryArea.
    auto Boat::Start() -> void {
        Hull->SetFitsMesh( false );
        Hull->SetHalfExtents( Vector3{ 1.0f, 0.6f, 2.5f } );
    }

    auto Boat::OnCollisionEnter( const Collision &collision ) -> void {
        if ( Magnitude( collision.mRelativeVelocity ) > 5.0f ) {
            Hull->SetEnabled( false );
        }
    }
    ```

## Wind

### AddEmitter

Adds a gust of wind that moves grass, hair, cloth and particles and fades away by itself. The first parameter is its shape, one of [WindEmitterKind](enumerations.md#windemitterkind): it can push outwards, whirl about a direction or blow along it. Then come the place, the radius in metres, the direction, the strength and how many seconds it lasts.

=== "C#"

    ```csharp
    static void AddEmitter(WindEmitterKind kind, Vector3 position, float radius, Vector3 direction, float strength, float duration)
    ```

    ```csharp
    private void Update()
    {
        Wind.AddEmitter(WindEmitterKind.Vortex, Transform.Position + Vector3.Down * 3, 8, Vector3.Up, 6, 0.2f);
    }

    private void OnDestroy()
    {
        Wind.AddEmitter(WindEmitterKind.Radial, Transform.Position, 12, Vector3.Up, 15, 0.5f);
    }
    ```

=== "Lua"

    ```lua
    Wind.AddEmitter( kind: WindEmitterKind, position: Vector3, radius: number, direction: Vector3, strength: number, duration: number )
    ```

    ```lua
    function Helicopter:Update()
        Wind.AddEmitter( WindEmitterKind.Vortex, self.Transform.Position + Vector3.Down * 3, 8, Vector3.Up, 6, 0.2 )
    end

    function Helicopter:OnDestroy()
        Wind.AddEmitter( WindEmitterKind.Radial, self.Transform.Position, 12, Vector3.Up, 15, 0.5 )
    end
    ```

=== "C++"

    ```cpp
    static auto AddEmitter( WindEmitterKind kind, const Vector3 &position, float radius, const Vector3 &direction, float strength, float duration ) -> void;
    ```

    ```cpp
    auto Helicopter::Update() -> void {
        Wind::AddEmitter( WindEmitterKind::eVortex, GetTransform().GetPosition() + Vector3{ 0.0f, -1.0f, 0.0f } * 3.0f, 8.0f, kUp, 6.0f, 0.2f );
    }

    auto Helicopter::OnDestroy() -> void {
        Wind::AddEmitter( WindEmitterKind::eRadial, GetTransform().GetPosition(), 12.0f, kUp, 15.0f, 0.5f );
    }
    ```

## Spline

A smooth curve through points that you draw in the editor, for roads, rails and the paths of cameras. A place on it is a number: 0 is the first point, 1 is the second, and 1.5 is half way between the second and the third. That is not a distance, since the points can be close together or far apart.

### GetPosition, GetDirection and Advance

`GetPosition` is where a place is in the world, and `GetDirection` the way the curve runs there, one metre long. `Advance` takes a place and a distance in metres and gives you the place that far along, so that something moves at an even speed. A negative distance goes back. At the end it goes around when the curve is closed, and otherwise stops.

=== "C#"

    ```csharp
    Vector3 GetPosition(float place)
    Vector3 GetDirection(float place)
    float Advance(float place, float distance)
    ```

    ```csharp
    // Fields: Track is a Spline, Place is a number.
    private void Update()
    {
        Place = Track.Advance(Place, 6 * Time.DeltaTime);
        Transform.Position = Track.GetPosition(Place);
        Transform.Rotation = Quaternion.LookRotation(Track.GetDirection(Place));
    }
    ```

=== "Lua"

    ```lua
    Spline:GetPosition( place: number ) -> Vector3
    Spline:GetDirection( place: number ) -> Vector3
    Spline:Advance( place: number, distance: number ) -> number
    ```

    ```lua
    -- Fields: Track is a Spline, Place is a number.
    function Train:Update()
        self.Place = self.Track:Advance( self.Place, 6 * Time.DeltaTime )
        self.Transform.Position = self.Track:GetPosition( self.Place )
        self.Transform.Rotation = Quaternion.LookRotation( self.Track:GetDirection( self.Place ) )
    end
    ```

=== "C++"

    ```cpp
    auto GetPosition( float place ) -> Vector3;
    auto GetDirection( float place ) -> Vector3;
    auto Advance( float place, float distance ) -> float;
    ```

    ```cpp
    // Fields: Track is a Spline, Place is a number.
    auto Train::Update() -> void {
        Place = Track->Advance( Place, 6.0f * Time::GetDeltaTime() );
        GetTransform().SetPosition( Track->GetPosition( Place ) );
        GetTransform().SetRotation( LookRotation( Track->GetDirection( Place ) ) );
    }
    ```

### End and IsClosed

`End` is the place at which the curve ends. `IsClosed` is whether its last point leads back to the first. The end of a closed curve is its first point again.

=== "C#"

    ```csharp
    float End { get; }
    bool IsClosed { get; set; }
    ```

    ```csharp
    // Fields: Track is a Spline, Place is a number.
    if (!Track.IsClosed && Place >= Track.End)
    {
        Debug.Log("The end of the line.");
        Place = 0;
    }
    ```

=== "Lua"

    ```lua
    Spline.End: number  -- read-only
    Spline.IsClosed: boolean
    ```

    ```lua
    -- Fields: Track is a Spline, Place is a number.
    if not self.Track.IsClosed and self.Place >= self.Track.End then
        Debug.Log( "The end of the line." )
        self.Place = 0
    end
    ```

=== "C++"

    ```cpp
    auto GetEnd() -> float;
    auto GetIsClosed() -> bool;
    auto SetIsClosed( bool value ) -> void;
    ```

    ```cpp
    // Fields: Track is a Spline, Place is a number.
    if ( !Track->GetIsClosed() && Place >= Track->GetEnd() ) {
        Debug::Log( "The end of the line." );
        Place = 0.0f;
    }
    ```

### FindNearest

The place on the curve that is nearest to a point in the world. It finds out how far a racing car has come around the track, or where a character steps onto a path.

=== "C#"

    ```csharp
    float FindNearest(Vector3 position)
    ```

    ```csharp
    // Fields: Track is a Spline, Car is an Actor.
    var place = Track.FindNearest(Car.Transform.Position);
    Debug.Log($"{100 * place / Track.End} percent of the lap");
    ```

=== "Lua"

    ```lua
    Spline:FindNearest( position: Vector3 ) -> number
    ```

    ```lua
    -- Fields: Track is a Spline, Car is an Actor.
    local place = self.Track:FindNearest( self.Car.Transform.Position )
    Debug.Log( `{100 * place / self.Track.End} percent of the lap` )
    ```

=== "C++"

    ```cpp
    auto FindNearest( const Vector3 &position ) -> float;
    ```

    ```cpp
    // Fields: Track is a Spline, Car is an Actor.
    const auto place{ Track->FindNearest( Car->GetTransform()->GetPosition() ) };
    Debug::Log( std::to_string( 100.0f * place / Track->GetEnd() ) + " percent of the lap" );
    ```
