# Scripting API

This section documents everything a script can call. It is grouped by what you are trying to do, so everything about bodies, rays and triggers is on the [Physics](physics.md) page, and everything about menus is on the [User interface](user-interface.md) page. Each entry says what the function does, what its parameters mean and what it gives back, shows its exact declaration, and then shows it in use, in C#, Lua and C++. Pick a language in any of the tabs and the whole page follows.

If you have not written a script for Mikoto yet, start with [Your first 2D game](../getting-started/your-first-2d-game.md) or [Your first 3D game](../getting-started/your-first-3d-game.md) and come back here when you need a detail. The [Scripts and messages](scripts.md) page explains the parts that every script has: the messages the engine sends, the fields the Inspector shows, coroutines and data assets.

## The same function in three languages

There is one API, and the three languages use the same names for it. Once you know that a rigidbody has a `Mass` and an `AddForce`, you know it for all three, and only the spelling around the name changes. In C#, a member is written as it is documented. In Lua, a property is read and written with a dot, and a function that belongs to an object is called with a colon, while the functions of a type such as `Physics` are called with a dot. In C++, a property called `Mass` becomes the two functions `GetMass` and `SetMass`, the values of an enumeration get an `e` in front, as in `Key::eSpace`, and the parts of a value such as a vector get an `m`, as in `position.mX`.

=== "C#"

    ```csharp
    float Mass { get; set; }
    void AddForce(Vector3 force, ForceMode mode = ForceMode.Force)
    ```

    ```csharp
    // Fields: Body is a Rigidbody.
    if (Input.GetKeyDown(Key.Space))
    {
        Body.Mass = 2.0f;
        Body.AddForce(new Vector3(0, 5, 0), ForceMode.Impulse);
    }
    ```

=== "Lua"

    ```lua
    Rigidbody.Mass: number
    Rigidbody:AddForce( force: Vector3, mode: ForceMode? )
    ```

    ```lua
    -- Fields: Body is a Rigidbody.
    if Input.GetKeyDown( Key.Space ) then
        self.Body.Mass = 2.0
        self.Body:AddForce( Vector3( 0, 5, 0 ), ForceMode.Impulse )
    end
    ```

=== "C++"

    ```cpp
    auto GetMass() -> float;
    auto SetMass( float value ) -> void;
    auto AddForce( const Vector3 &force, ForceMode mode = ForceMode::eForce ) -> void;
    ```

    ```cpp
    // Fields: Body is a Rigidbody.
    if ( Input::GetKeyDown( Key::eSpace ) ) {
        Body->SetMass( 2.0f );
        Body->AddForce( Vector3{ 0.0f, 5.0f, 0.0f }, ForceMode::eImpulse );
    }
    ```

The upper part of every box is the declaration. A parameter followed by an equals sign, or by a question mark in Lua, can be left out, and the value after the sign is what you get then. A Lua function that has more than one result returns them side by side, so a raycast returns whether it hit and what it hit.

## Reading the examples

The examples are short on purpose. Most of them are a few lines that belong inside `Update` or `Start`, and when it matters which message they belong in, the example shows it. When an example uses a field of the script, a comment on its first line says so. To use such a line in your own script, declare the field the way [Scripts and messages](scripts.md#fields) shows and fill it in the Inspector.

The C++ examples leave out the namespace. Everything lives in `mikoto::script` and comes with a single header, so either write the names in full, as the tutorials do, or put a `using namespace mikoto::script;` at the top of the `.cpp` file, below `#include <MikotoScript.hh>`.

## When something is not there

Looking for something can fail: an actor may have no rigidbody, and a scene may have no actor called Door. C# gives you `null` then, Lua gives you `nil`, and C++ gives you an empty `std::optional`, or a null pointer when you asked for one of your own behaviours. Check before you use the result whenever the thing may be missing. The examples leave the check out where it would hide what they are showing.

=== "C#"

    ```csharp
    var door = Actor.Find("Door");

    if (door is null)
    {
        Debug.LogWarning("This scene has no door.");
        return;
    }

    door.SetActive(false);
    ```

=== "Lua"

    ```lua
    local door = Actor.Find( "Door" )

    if door == nil then
        Debug.LogWarning( "This scene has no door." )
        return
    end

    door:SetActive( false )
    ```

=== "C++"

    ```cpp
    auto door{ Actor::Find( "Door" ) };

    if ( !door ) {
        Debug::LogWarning( "This scene has no door." );
        return;
    }

    door->SetActive( false );
    ```

A variable that holds an actor does not keep the actor alive. When the actor has been destroyed, using the variable is an error that shows in the Console, and the rest of that message does not run. Clear the variable when you destroy what it refers to.

## Units

Distances are in metres, masses in kilograms, times in seconds and angles in degrees, unless an entry says something else. The X axis points right, Y points up and Z points forward. Colours are linear and their parts go from 0 to 1, and a light or a glowing surface can go above 1. Paths, such as the one you pass to load a scene, are relative to the project's folder and use forward slashes, as in `Assets/Scenes/Level1.mktscn`.
