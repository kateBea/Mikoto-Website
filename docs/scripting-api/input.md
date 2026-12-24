# Input

`Input` reads the keyboard, the mouse and the gamepads. There are two ways to use it. You can ask for a certain key, which is quick to write, or you can ask for an action, such as Jump, whose keys and buttons are set in Project Settings, Input actions. Actions are the better choice for anything the player does in the game, because the same line then works for the keyboard and for a gamepad and the keys can be changed later without touching the script.

Everything here comes in up to three forms. The plain one is true for as long as the key is held. The one that ends in `Down` is true only in the frame in which it was pressed, and the one that ends in `Up` only in the frame in which it was released. Ask for them in `Update` and not in `FixedUpdate`, which can miss that single frame. While the game does not have the input focus, everything reads as released.

## Actions

### GetAction, GetActionDown and GetActionUp

These take the name of an action and answer whether it is held, was pressed in this frame, or was released in this frame. An action that is bound to a stick or a trigger counts as held from half of its range on.

=== "C#"

    ```csharp
    static bool GetAction(string action)
    static bool GetActionDown(string action)
    static bool GetActionUp(string action)
    ```

    ```csharp
    // Fields: Shield is an Actor.
    private void Update()
    {
        if (Input.GetActionDown("Jump"))
        {
            Debug.Log("Jump!");
        }

        Shield.SetActive(Input.GetAction("Block"));

        if (Input.GetActionUp("Fire"))
        {
            Debug.Log("Let go of the bow.");
        }
    }
    ```

=== "Lua"

    ```lua
    Input.GetAction( action: string ) -> boolean
    Input.GetActionDown( action: string ) -> boolean
    Input.GetActionUp( action: string ) -> boolean
    ```

    ```lua
    -- Fields: Shield is an Actor.
    function Player:Update()
        if Input.GetActionDown( "Jump" ) then
            Debug.Log( "Jump!" )
        end

        self.Shield:SetActive( Input.GetAction( "Block" ) )

        if Input.GetActionUp( "Fire" ) then
            Debug.Log( "Let go of the bow." )
        end
    end
    ```

=== "C++"

    ```cpp
    static auto GetAction( std::string_view action ) -> bool;
    static auto GetActionDown( std::string_view action ) -> bool;
    static auto GetActionUp( std::string_view action ) -> bool;
    ```

    ```cpp
    // Fields: Shield is an Actor.
    auto Player::Update() -> void {
        if ( Input::GetActionDown( "Jump" ) ) {
            Debug::Log( "Jump!" );
        }

        Shield->SetActive( Input::GetAction( "Block" ) );

        if ( Input::GetActionUp( "Fire" ) ) {
            Debug::Log( "Let go of the bow." );
        }
    }
    ```

### GetAxis

The value of an action as a number from -1 to 1. For two keys it is -1, 0 or 1, and for a stick it is anything in between, with the small wobble around the middle already removed. `Horizontal` and `Vertical` are the names that a new project uses for walking.

=== "C#"

    ```csharp
    static float GetAxis(string action)
    ```

    ```csharp
    // Fields: Body is a CharacterController.
    var walk = new Vector3(Input.GetAxis("Horizontal"), 0, Input.GetAxis("Vertical"));
    Body.Move(walk * 5);
    ```

=== "Lua"

    ```lua
    Input.GetAxis( action: string ) -> number
    ```

    ```lua
    -- Fields: Body is a CharacterController.
    local walk = Vector3( Input.GetAxis( "Horizontal" ), 0, Input.GetAxis( "Vertical" ) )
    self.Body:Move( walk * 5 )
    ```

=== "C++"

    ```cpp
    static auto GetAxis( std::string_view action ) -> float;
    ```

    ```cpp
    // Fields: Body is a CharacterController.
    const auto walk{ Vector3{ Input::GetAxis( "Horizontal" ), 0.0f, Input::GetAxis( "Vertical" ) } };
    Body->Move( walk * 5.0f );
    ```

## Keyboard

### GetKey, GetKeyDown and GetKeyUp

These take a [Key](enumerations.md#key) and answer whether it is held, was pressed in this frame, or was released in this frame.

=== "C#"

    ```csharp
    static bool GetKey(Key key)
    static bool GetKeyDown(Key key)
    static bool GetKeyUp(Key key)
    ```

    ```csharp
    // Fields: Speed is a number.
    if (Input.GetKeyDown(Key.LeftShift))
    {
        Speed = 8;
    }

    if (Input.GetKeyUp(Key.LeftShift))
    {
        Speed = 4;
    }

    if (Input.GetKey(Key.W))
    {
        Transform.Translate(new Vector3(0, 0, Speed * Time.DeltaTime));
    }
    ```

=== "Lua"

    ```lua
    Input.GetKey( key: Key ) -> boolean
    Input.GetKeyDown( key: Key ) -> boolean
    Input.GetKeyUp( key: Key ) -> boolean
    ```

    ```lua
    -- Fields: Speed is a number.
    if Input.GetKeyDown( Key.LeftShift ) then
        self.Speed = 8
    end

    if Input.GetKeyUp( Key.LeftShift ) then
        self.Speed = 4
    end

    if Input.GetKey( Key.W ) then
        self.Transform:Translate( Vector3( 0, 0, self.Speed * Time.DeltaTime ) )
    end
    ```

=== "C++"

    ```cpp
    static auto GetKey( Key key ) -> bool;
    static auto GetKeyDown( Key key ) -> bool;
    static auto GetKeyUp( Key key ) -> bool;
    ```

    ```cpp
    // Fields: Speed is a number.
    if ( Input::GetKeyDown( Key::eLeftShift ) ) {
        Speed = 8.0f;
    }

    if ( Input::GetKeyUp( Key::eLeftShift ) ) {
        Speed = 4.0f;
    }

    if ( Input::GetKey( Key::eW ) ) {
        GetTransform().Translate( Vector3{ 0.0f, 0.0f, Speed * Time::GetDeltaTime() } );
    }
    ```

## Mouse

### GetMouseButton, GetMouseButtonDown and GetMouseButtonUp

The same three for the buttons of the mouse, which are the values of [MouseButton](enumerations.md#mousebutton).

=== "C#"

    ```csharp
    static bool GetMouseButton(MouseButton button)
    static bool GetMouseButtonDown(MouseButton button)
    static bool GetMouseButtonUp(MouseButton button)
    ```

    ```csharp
    // Fields: View is a SpringArm.
    View.Aiming = Input.GetMouseButton(MouseButton.Right);

    if (Input.GetMouseButtonDown(MouseButton.Left))
    {
        Debug.Log("Start to draw the bow.");
    }

    if (Input.GetMouseButtonUp(MouseButton.Left))
    {
        Debug.Log("Shoot.");
    }
    ```

=== "Lua"

    ```lua
    Input.GetMouseButton( button: MouseButton ) -> boolean
    Input.GetMouseButtonDown( button: MouseButton ) -> boolean
    Input.GetMouseButtonUp( button: MouseButton ) -> boolean
    ```

    ```lua
    -- Fields: View is a SpringArm.
    self.View.Aiming = Input.GetMouseButton( MouseButton.Right )

    if Input.GetMouseButtonDown( MouseButton.Left ) then
        Debug.Log( "Start to draw the bow." )
    end

    if Input.GetMouseButtonUp( MouseButton.Left ) then
        Debug.Log( "Shoot." )
    end
    ```

=== "C++"

    ```cpp
    static auto GetMouseButton( MouseButton button ) -> bool;
    static auto GetMouseButtonDown( MouseButton button ) -> bool;
    static auto GetMouseButtonUp( MouseButton button ) -> bool;
    ```

    ```cpp
    // Fields: View is a SpringArm.
    View->SetAiming( Input::GetMouseButton( MouseButton::eRight ) );

    if ( Input::GetMouseButtonDown( MouseButton::eLeft ) ) {
        Debug::Log( "Start to draw the bow." );
    }

    if ( Input::GetMouseButtonUp( MouseButton::eLeft ) ) {
        Debug::Log( "Shoot." );
    }
    ```

### MousePosition and MouseViewportPosition

`MousePosition` is where the pointer is, in pixels of the window, counted from the top left. `MouseViewportPosition` is where it is within the picture of the game, with 0, 0 at the top left and 1, 1 at the bottom right, whatever the size of the window is. In the editor the two differ a lot, because the Game view is only a part of the window, so the second is usually the one you want. Numbers below 0 or above 1 mean that the pointer is outside.

=== "C#"

    ```csharp
    static Vector2 MousePosition { get; }
    static Vector2 MouseViewportPosition { get; }
    ```

    ```csharp
    var place = Input.MouseViewportPosition;

    if (place.X > 0.5f)
    {
        Debug.Log($"Right half of the picture, pixel {Input.MousePosition.X}.");
    }
    ```

=== "Lua"

    ```lua
    Input.MousePosition: Vector2  -- read-only
    Input.MouseViewportPosition: Vector2  -- read-only
    ```

    ```lua
    local place = Input.MouseViewportPosition

    if place.X > 0.5 then
        Debug.Log( `Right half of the picture, pixel {Input.MousePosition.X}.` )
    end
    ```

=== "C++"

    ```cpp
    static auto GetMousePosition() -> Vector2;
    static auto GetMouseViewportPosition() -> Vector2;
    ```

    ```cpp
    const auto place{ Input::GetMouseViewportPosition() };

    if ( place.mX > 0.5f ) {
        Debug::Log( "Right half of the picture, pixel " + std::to_string( Input::GetMousePosition().mX ) + "." );
    }
    ```

### MouseDelta and MouseScrollDelta

`MouseDelta` is how many pixels the mouse has moved since the last frame, and is what a camera that you turn with the mouse needs. It already belongs to this one frame, so do not multiply it by `Time.DeltaTime`. `MouseScrollDelta` is how far the wheel was turned, and its Y part is the ordinary wheel.

=== "C#"

    ```csharp
    static Vector2 MouseDelta { get; }
    static Vector2 MouseScrollDelta { get; }
    ```

    ```csharp
    // Fields: View is a SpringArm.
    private void LateUpdate()
    {
        View.Orbit(Input.MouseDelta);
        View.Zoom(Input.MouseScrollDelta.Y);
    }
    ```

=== "Lua"

    ```lua
    Input.MouseDelta: Vector2  -- read-only
    Input.MouseScrollDelta: Vector2  -- read-only
    ```

    ```lua
    -- Fields: View is a SpringArm.
    function Look:LateUpdate()
        self.View:Orbit( Input.MouseDelta )
        self.View:Zoom( Input.MouseScrollDelta.Y )
    end
    ```

=== "C++"

    ```cpp
    static auto GetMouseDelta() -> Vector2;
    static auto GetMouseScrollDelta() -> Vector2;
    ```

    ```cpp
    // Fields: View is a SpringArm.
    auto Look::LateUpdate() -> void {
        View->Orbit( Input::GetMouseDelta() );
        View->Zoom( Input::GetMouseScrollDelta().mY );
    }
    ```

### HasFocus and IsPointerOver

`HasFocus` is whether the game receives input at all, which in the editor means that the Game view is the active panel. `IsPointerOver` is whether the pointer is above the game.

=== "C#"

    ```csharp
    static bool HasFocus { get; }
    static bool IsPointerOver { get; }
    ```

    ```csharp
    // Fields: Hint is a Canvas.
    Hint.SetVisible("ClickToPlay", !Input.HasFocus && Input.IsPointerOver);
    ```

=== "Lua"

    ```lua
    Input.HasFocus: boolean  -- read-only
    Input.IsPointerOver: boolean  -- read-only
    ```

    ```lua
    -- Fields: Hint is a Canvas.
    self.Hint:SetVisible( "ClickToPlay", not Input.HasFocus and Input.IsPointerOver )
    ```

=== "C++"

    ```cpp
    static auto GetHasFocus() -> bool;
    static auto GetIsPointerOver() -> bool;
    ```

    ```cpp
    // Fields: Hint is a Canvas.
    Hint->SetVisible( "ClickToPlay", !Input::GetHasFocus() && Input::GetIsPointerOver() );
    ```

## Gamepads

### GetGamepadButton, GetGamepadButtonDown and GetGamepadButtonUp

The same three for the buttons of a gamepad. They are named by where they are and not by what is printed on them: `South` is A on an Xbox controller and the cross on a PlayStation one, and all names are under [GamepadButton](enumerations.md#gamepadbutton). The second parameter is the number of the gamepad, counted from zero in the order in which they were connected, and without it the first one is meant.

=== "C#"

    ```csharp
    static bool GetGamepadButton(GamepadButton button, int gamepad = 0)
    static bool GetGamepadButtonDown(GamepadButton button, int gamepad = 0)
    static bool GetGamepadButtonUp(GamepadButton button, int gamepad = 0)
    ```

    ```csharp
    if (Input.GetGamepadButtonDown(GamepadButton.South))
    {
        Debug.Log("The first player jumps.");
    }

    if (Input.GetGamepadButton(GamepadButton.LeftShoulder, 1))
    {
        Debug.Log("The second player blocks.");
    }

    if (Input.GetGamepadButtonUp(GamepadButton.Start))
    {
        Time.TimeScale = 0;
    }
    ```

=== "Lua"

    ```lua
    Input.GetGamepadButton( button: GamepadButton, gamepad: number? ) -> boolean
    Input.GetGamepadButtonDown( button: GamepadButton, gamepad: number? ) -> boolean
    Input.GetGamepadButtonUp( button: GamepadButton, gamepad: number? ) -> boolean
    ```

    ```lua
    if Input.GetGamepadButtonDown( GamepadButton.South ) then
        Debug.Log( "The first player jumps." )
    end

    if Input.GetGamepadButton( GamepadButton.LeftShoulder, 1 ) then
        Debug.Log( "The second player blocks." )
    end

    if Input.GetGamepadButtonUp( GamepadButton.Start ) then
        Time.TimeScale = 0
    end
    ```

=== "C++"

    ```cpp
    static auto GetGamepadButton( GamepadButton button, std::int32_t gamepad = 0 ) -> bool;
    static auto GetGamepadButtonDown( GamepadButton button, std::int32_t gamepad = 0 ) -> bool;
    static auto GetGamepadButtonUp( GamepadButton button, std::int32_t gamepad = 0 ) -> bool;
    ```

    ```cpp
    if ( Input::GetGamepadButtonDown( GamepadButton::eSouth ) ) {
        Debug::Log( "The first player jumps." );
    }

    if ( Input::GetGamepadButton( GamepadButton::eLeftShoulder, 1 ) ) {
        Debug::Log( "The second player blocks." );
    }

    if ( Input::GetGamepadButtonUp( GamepadButton::eStart ) ) {
        Time::SetTimeScale( 0.0f );
    }
    ```

### GetGamepadAxis and IsGamepadConnected

`GetGamepadAxis` reads a stick or a trigger, by the names under [GamepadAxis](enumerations.md#gamepadaxis). A stick goes from -1 to 1, with up being positive, and a trigger from 0 to 1. This is the raw value, and a stick that nobody touches is rarely at exactly zero, so ignore small values as the example does, or use `GetAxis`, which does it for you. `IsGamepadConnected` answers whether there is a gamepad with that number.

=== "C#"

    ```csharp
    static float GetGamepadAxis(GamepadAxis axis, int gamepad = 0)
    static bool IsGamepadConnected(int gamepad = 0)
    ```

    ```csharp
    // Fields: Car is a Vehicle.
    if (Input.IsGamepadConnected())
    {
        var steer = Input.GetGamepadAxis(GamepadAxis.LeftX);

        if (Mathf.Clamp(steer, -0.15f, 0.15f) == steer)
        {
            steer = 0;
        }

        Car.SetInputs(Input.GetGamepadAxis(GamepadAxis.RightTrigger), steer, Input.GetGamepadAxis(GamepadAxis.LeftTrigger));
    }
    ```

=== "Lua"

    ```lua
    Input.GetGamepadAxis( axis: GamepadAxis, gamepad: number? ) -> number
    Input.IsGamepadConnected( gamepad: number? ) -> boolean
    ```

    ```lua
    -- Fields: Car is a Vehicle.
    if Input.IsGamepadConnected() then
        local steer = Input.GetGamepadAxis( GamepadAxis.LeftX )

        if Mathf.Clamp( steer, -0.15, 0.15 ) == steer then
            steer = 0
        end

        self.Car:SetInputs( Input.GetGamepadAxis( GamepadAxis.RightTrigger ), steer, Input.GetGamepadAxis( GamepadAxis.LeftTrigger ) )
    end
    ```

=== "C++"

    ```cpp
    static auto GetGamepadAxis( GamepadAxis axis, std::int32_t gamepad = 0 ) -> float;
    static auto IsGamepadConnected( std::int32_t gamepad = 0 ) -> bool;
    ```

    ```cpp
    // Fields: Car is a Vehicle.
    if ( Input::IsGamepadConnected() ) {
        auto steer{ Input::GetGamepadAxis( GamepadAxis::eLeftX ) };

        if ( Mathf::Clamp( steer, -0.15f, 0.15f ) == steer ) {
            steer = 0.0f;
        }

        Car->SetInputs( Input::GetGamepadAxis( GamepadAxis::eRightTrigger ), steer, Input::GetGamepadAxis( GamepadAxis::eLeftTrigger ) );
    }
    ```
