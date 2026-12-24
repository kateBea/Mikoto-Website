# Time and debugging

## Time

There are two clocks. Game time is what the game sees: it can be slowed down, and it stands still during a pause. Real time ignores all of that, and is called unscaled here.

### DeltaTime and UnscaledDeltaTime

`DeltaTime` is the number of seconds since the last frame, in game time. Multiply by it whatever should happen at a certain rate, and the game behaves the same on a fast computer and on a slow one: a speed in metres per second times the seconds since the last frame is the distance for this frame. Inside `FixedUpdate` it is the length of the physics step. `UnscaledDeltaTime` is the same in real time, for things that must go on during a pause, such as the animation of a menu.

=== "C#"

    ```csharp
    static float DeltaTime { get; }
    static float UnscaledDeltaTime { get; }
    ```

    ```csharp
    // Fields: Cursor is a Transform.
    Transform.Position += Vector3.Right * 3 * Time.DeltaTime;

    // Keeps turning while the game is paused.
    Cursor.Rotate(new Vector3(0, 180 * Time.UnscaledDeltaTime, 0));
    ```

=== "Lua"

    ```lua
    Time.DeltaTime: number  -- read-only
    Time.UnscaledDeltaTime: number  -- read-only
    ```

    ```lua
    -- Fields: Cursor is a Transform.
    self.Transform.Position += Vector3.Right * 3 * Time.DeltaTime

    -- Keeps turning while the game is paused.
    self.Cursor:Rotate( Vector3( 0, 180 * Time.UnscaledDeltaTime, 0 ) )
    ```

=== "C++"

    ```cpp
    static auto GetDeltaTime() -> float;
    static auto GetUnscaledDeltaTime() -> float;
    ```

    ```cpp
    // Fields: Cursor is a Transform.
    GetTransform().SetPosition( GetTransform().GetPosition() + ( kRight * 3.0f * Time::GetDeltaTime() ) );

    // Keeps turning while the game is paused.
    Cursor->Rotate( Vector3{ 0.0f, 180.0f * Time::GetUnscaledDeltaTime(), 0.0f } );
    ```

### FixedDeltaTime

The length of one step of the physics engine, in seconds of game time. `FixedUpdate` runs once for each step.

=== "C#"

    ```csharp
    static float FixedDeltaTime { get; }
    ```

    ```csharp
    Debug.Log($"The physics runs {1 / Time.FixedDeltaTime} times a second.");
    ```

=== "Lua"

    ```lua
    Time.FixedDeltaTime: number  -- read-only
    ```

    ```lua
    Debug.Log( `The physics runs {1 / Time.FixedDeltaTime} times a second.` )
    ```

=== "C++"

    ```cpp
    static auto GetFixedDeltaTime() -> float;
    ```

    ```cpp
    Debug::Log( "The physics runs " + std::to_string( 1.0f / Time::GetFixedDeltaTime() ) + " times a second." );
    ```

### Elapsed and UnscaledElapsed

The number of seconds since Play started, in game time and in real time. They are handy for anything that repeats, and for remembering when something happened. Both have double precision, so in C# and C++ you convert them to a `float` before using them with most other functions.

=== "C#"

    ```csharp
    static double Elapsed { get; }
    static double UnscaledElapsed { get; }
    ```

    ```csharp
    private void Update()
    {
        // At most four shots a second.
        if (Input.GetMouseButton(MouseButton.Left) && Time.Elapsed - _lastShot > 0.25)
        {
            _lastShot = Time.Elapsed;
            Debug.Log($"Bang, {Time.UnscaledElapsed} seconds after the start.");
        }
    }
    ```

=== "Lua"

    ```lua
    Time.Elapsed: number  -- read-only
    Time.UnscaledElapsed: number  -- read-only
    ```

    ```lua
    function Gun:Update()
        -- At most four shots a second.
        if Input.GetMouseButton( MouseButton.Left ) and Time.Elapsed - ( self.lastShot or 0 ) > 0.25 then
            self.lastShot = Time.Elapsed
            Debug.Log( `Bang, {Time.UnscaledElapsed} seconds after the start.` )
        end
    end
    ```

=== "C++"

    ```cpp
    static auto GetElapsed() -> double;
    static auto GetUnscaledElapsed() -> double;
    ```

    ```cpp
    auto Gun::Update() -> void {
        // At most four shots a second.
        if ( Input::GetMouseButton( MouseButton::eLeft ) && Time::GetElapsed() - mLastShot > 0.25 ) {
            mLastShot = Time::GetElapsed();
            Debug::Log( "Bang, " + std::to_string( Time::GetUnscaledElapsed() ) + " seconds after the start." );
        }
    }
    ```

### TimeScale

How fast game time runs. One is normal, one half is slow motion, and zero pauses the game: the physics stops, and `DeltaTime` is zero. `Update` still runs, so that a script can notice the key that ends the pause.

=== "C#"

    ```csharp
    static float TimeScale { get; set; }
    ```

    ```csharp
    if (Input.GetKeyDown(Key.P))
    {
        Time.TimeScale = Time.TimeScale > 0 ? 0 : 1;
    }
    ```

=== "Lua"

    ```lua
    Time.TimeScale: number
    ```

    ```lua
    if Input.GetKeyDown( Key.P ) then
        Time.TimeScale = if Time.TimeScale > 0 then 0 else 1
    end
    ```

=== "C++"

    ```cpp
    static auto GetTimeScale() -> float;
    static auto SetTimeScale( float value ) -> void;
    ```

    ```cpp
    if ( Input::GetKeyDown( Key::eP ) ) {
        Time::SetTimeScale( Time::GetTimeScale() > 0.0f ? 0.0f : 1.0f );
    }
    ```

### FrameCount

The number of frames since Play started. Use it to do something expensive only in every tenth frame, or to see whether two things happened in the same one.

=== "C#"

    ```csharp
    static uint FrameCount { get; }
    ```

    ```csharp
    if (Time.FrameCount % 10 == 0)
    {
        Debug.Log("Every tenth frame.");
    }
    ```

=== "Lua"

    ```lua
    Time.FrameCount: number  -- read-only
    ```

    ```lua
    if Time.FrameCount % 10 == 0 then
        Debug.Log( "Every tenth frame." )
    end
    ```

=== "C++"

    ```cpp
    static auto GetFrameCount() -> std::uint32_t;
    ```

    ```cpp
    if ( Time::GetFrameCount() % 10 == 0 ) {
        Debug::Log( "Every tenth frame." );
    }
    ```

## Debug

### Log, LogWarning and LogError

These write a line to the Console. The three differ in how the Console marks and filters them: an ordinary message, something that looks wrong, and something that is wrong. In C#, Lua and C++ alike the message is a text, so put numbers into it as the example does.

=== "C#"

    ```csharp
    static void Log(string message)
    static void LogWarning(string message)
    static void LogError(string message)
    ```

    ```csharp
    // Fields: Ammo is a whole number.
    Debug.Log($"{Ammo} shots left.");

    if (Ammo < 5)
    {
        Debug.LogWarning("Running low.");
    }

    if (Ammo < 0)
    {
        Debug.LogError("There should never be fewer than none.");
    }
    ```

=== "Lua"

    ```lua
    Debug.Log( message: string )
    Debug.LogWarning( message: string )
    Debug.LogError( message: string )
    ```

    ```lua
    -- Fields: Ammo is a whole number.
    Debug.Log( `{self.Ammo} shots left.` )

    if self.Ammo < 5 then
        Debug.LogWarning( "Running low." )
    end

    if self.Ammo < 0 then
        Debug.LogError( "There should never be fewer than none." )
    end
    ```

=== "C++"

    ```cpp
    static auto Log( std::string_view message ) -> void;
    static auto LogWarning( std::string_view message ) -> void;
    static auto LogError( std::string_view message ) -> void;
    ```

    ```cpp
    // Fields: Ammo is a whole number.
    Debug::Log( std::to_string( Ammo ) + " shots left." );

    if ( Ammo < 5 ) {
        Debug::LogWarning( "Running low." );
    }

    if ( Ammo < 0 ) {
        Debug::LogError( "There should never be fewer than none." );
    }
    ```

### DrawLine and DrawRay

These draw a line into the scene so that you can see what a script is thinking. `DrawLine` goes from one point to another, and `DrawRay` from a point along a direction, as far as the direction is long. Then come the colour, white if you leave it out, and how many seconds of game time the line should stay. Without a time it is there for this frame only, so call it in every frame to keep it. Lines are hidden by what is in front of them. All drawing works in the editor, in the Scene view and in the Game view, and a built game skips it.

=== "C#"

    ```csharp
    static void DrawLine(Vector3 start, Vector3 end, Color color = new Color(1, 1, 1, 1), float duration = 0)
    static void DrawRay(Vector3 start, Vector3 direction, Color color = new Color(1, 1, 1, 1), float duration = 0)
    ```

    ```csharp
    // Fields: Target is an Actor.
    Debug.DrawLine(Transform.Position, Target.Transform.Position, Color.Green);

    // Stays for two seconds.
    Debug.DrawRay(Transform.Position, Transform.Forward * 5, Color.Red, 2);
    ```

=== "Lua"

    ```lua
    Debug.DrawLine( start: Vector3, end: Vector3, color: Color?, duration: number? )
    Debug.DrawRay( start: Vector3, direction: Vector3, color: Color?, duration: number? )
    ```

    ```lua
    -- Fields: Target is an Actor.
    Debug.DrawLine( self.Transform.Position, self.Target.Transform.Position, Color.Green )

    -- Stays for two seconds.
    Debug.DrawRay( self.Transform.Position, self.Transform.Forward * 5, Color.Red, 2 )
    ```

=== "C++"

    ```cpp
    static auto DrawLine( const Vector3 &start, const Vector3 &end, const Color &color = Color{ 1.0f, 1.0f, 1.0f, 1.0f }, float duration = 0.0f ) -> void;
    static auto DrawRay( const Vector3 &start, const Vector3 &direction, const Color &color = Color{ 1.0f, 1.0f, 1.0f, 1.0f }, float duration = 0.0f ) -> void;
    ```

    ```cpp
    // Fields: Target is an Actor.
    Debug::DrawLine( GetTransform().GetPosition(), Target->GetTransform()->GetPosition(), Color{ 0.0f, 1.0f, 0.0f, 1.0f } );

    // Stays for two seconds.
    Debug::DrawRay( GetTransform().GetPosition(), GetTransform().GetForward() * 5.0f, Color{ 1.0f, 0.0f, 0.0f, 1.0f }, 2.0f );
    ```

### DrawBox and DrawSphere

`DrawBox` draws the edges of a box from its centre and its full size in metres, turned by a rotation if you give one. `DrawSphere` draws a ball as three circles from its centre and radius, which is the quickest way to see how far a trigger or an explosion reaches. The colour and the time work as above.

=== "C#"

    ```csharp
    static void DrawBox(Vector3 center, Vector3 size, Quaternion rotation = new Quaternion(0, 0, 0, 1), Color color = new Color(1, 1, 1, 1), float duration = 0)
    static void DrawSphere(Vector3 center, float radius, Color color = new Color(1, 1, 1, 1), float duration = 0)
    ```

    ```csharp
    // Fields: Reach is a number.
    Debug.DrawBox(Transform.Position, new Vector3(1, 2, 1), Transform.Rotation, Color.Blue);
    Debug.DrawSphere(Transform.Position, Reach, Color.Red);
    ```

=== "Lua"

    ```lua
    Debug.DrawBox( center: Vector3, size: Vector3, rotation: Quaternion?, color: Color?, duration: number? )
    Debug.DrawSphere( center: Vector3, radius: number, color: Color?, duration: number? )
    ```

    ```lua
    -- Fields: Reach is a number.
    Debug.DrawBox( self.Transform.Position, Vector3( 1, 2, 1 ), self.Transform.Rotation, Color.Blue )
    Debug.DrawSphere( self.Transform.Position, self.Reach, Color.Red )
    ```

=== "C++"

    ```cpp
    static auto DrawBox( const Vector3 &center, const Vector3 &size, const Quaternion &rotation = Quaternion{ 0.0f, 0.0f, 0.0f, 1.0f }, const Color &color = Color{ 1.0f, 1.0f, 1.0f, 1.0f }, float duration = 0.0f ) -> void;
    static auto DrawSphere( const Vector3 &center, float radius, const Color &color = Color{ 1.0f, 1.0f, 1.0f, 1.0f }, float duration = 0.0f ) -> void;
    ```

    ```cpp
    // Fields: Reach is a number.
    Debug::DrawBox( GetTransform().GetPosition(), Vector3{ 1.0f, 2.0f, 1.0f }, GetTransform().GetRotation(), Color{ 0.0f, 0.0f, 1.0f, 1.0f } );
    Debug::DrawSphere( GetTransform().GetPosition(), Reach, Color{ 1.0f, 0.0f, 0.0f, 1.0f } );
    ```
