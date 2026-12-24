# Sprites and tilemaps

These are the components of a 2D game. Such a game uses the same actors, transforms, input and physics as any other, and simply leaves Z alone.

## SpriteRenderer

A picture in the world, cut out of a sprite sheet. The names of the frames and of the animations come from that sheet.

### Play, Stop, IsPlaying and Animation

`Play` starts an animation by its name. If that one is already running it just goes on, so you can call it in every frame without starting it over. It is false when the sprite has no animation of that name. `Stop` holds the current frame. `IsPlaying` is whether an animation runs, and `Animation` the name of the one that runs or ran last.

=== "C#"

    ```csharp
    bool Play(string animation)
    void Stop()
    bool IsPlaying { get; }
    string Animation { get; }
    ```

    ```csharp
    // Fields: Sprite is a SpriteRenderer, Body is a Rigidbody.
    var speed = Body.Velocity.X;

    if (speed > 0.1f || speed < -0.1f)
    {
        Sprite.Play("Walk");
    }
    else if (Sprite.IsPlaying && Sprite.Animation == "Walk")
    {
        Sprite.Stop();
    }
    ```

=== "Lua"

    ```lua
    SpriteRenderer:Play( animation: string ) -> boolean
    SpriteRenderer:Stop()
    SpriteRenderer.IsPlaying: boolean  -- read-only
    SpriteRenderer.Animation: string  -- read-only
    ```

    ```lua
    -- Fields: Sprite is a SpriteRenderer, Body is a Rigidbody.
    local speed = self.Body.Velocity.X

    if speed > 0.1 or speed < -0.1 then
        self.Sprite:Play( "Walk" )
    elseif self.Sprite.IsPlaying and self.Sprite.Animation == "Walk" then
        self.Sprite:Stop()
    end
    ```

=== "C++"

    ```cpp
    auto Play( std::string_view animation ) -> bool;
    auto Stop() -> void;
    auto GetIsPlaying() -> bool;
    auto GetAnimation() -> std::string;
    ```

    ```cpp
    // Fields: Sprite is a SpriteRenderer, Body is a Rigidbody.
    const auto speed{ Body->GetVelocity().mX };

    if ( speed > 0.1f || speed < -0.1f ) {
        Sprite->Play( "Walk" );
    }
    else if ( Sprite->GetIsPlaying() && Sprite->GetAnimation() == "Walk" ) {
        Sprite->Stop();
    }
    ```

### Frame

The name of the frame that shows while no animation plays.

=== "C#"

    ```csharp
    string Frame { get; set; }
    ```

    ```csharp
    // Fields: Sprite is a SpriteRenderer, Open is a yes or no.
    Sprite.Frame = Open ? "door_open" : "door_closed";
    ```

=== "Lua"

    ```lua
    SpriteRenderer.Frame: string
    ```

    ```lua
    -- Fields: Sprite is a SpriteRenderer, Open is a yes or no.
    self.Sprite.Frame = if self.Open then "door_open" else "door_closed"
    ```

=== "C++"

    ```cpp
    auto GetFrame() -> std::string;
    auto SetFrame( std::string_view value ) -> void;
    ```

    ```cpp
    // Fields: Sprite is a SpriteRenderer, Open is a yes or no.
    Sprite->SetFrame( Open ? "door_open" : "door_closed" );
    ```

### FlipX and FlipY

They mirror the picture from left to right and from top to bottom. A character that was drawn looking to the right is flipped to look to the left. Only the picture is mirrored, and colliders and children stay as they are.

=== "C#"

    ```csharp
    bool FlipX { get; set; }
    bool FlipY { get; set; }
    ```

    ```csharp
    // Fields: Sprite is a SpriteRenderer.
    var walk = Input.GetAxis("Horizontal");

    if (walk != 0)
    {
        Sprite.FlipX = walk < 0;
    }

    Sprite.FlipY = Physics.Gravity.Y > 0;
    ```

=== "Lua"

    ```lua
    SpriteRenderer.FlipX: boolean
    SpriteRenderer.FlipY: boolean
    ```

    ```lua
    -- Fields: Sprite is a SpriteRenderer.
    local walk = Input.GetAxis( "Horizontal" )

    if walk ~= 0 then
        self.Sprite.FlipX = walk < 0
    end

    self.Sprite.FlipY = Physics.Gravity.Y > 0
    ```

=== "C++"

    ```cpp
    auto GetFlipX() -> bool;
    auto SetFlipX( bool value ) -> void;
    auto GetFlipY() -> bool;
    auto SetFlipY( bool value ) -> void;
    ```

    ```cpp
    // Fields: Sprite is a SpriteRenderer.
    const auto walk{ Input::GetAxis( "Horizontal" ) };

    if ( walk != 0.0f ) {
        Sprite->SetFlipX( walk < 0.0f );
    }

    Sprite->SetFlipY( Physics::GetGravity().mY > 0.0f );
    ```

### Color and SortingOrder

`Color` is multiplied with the picture, so white leaves it as it is, and a lower alpha makes it transparent. `SortingOrder` decides what is in front. A higher number is drawn over a lower one, and with the same number the distance to the camera decides.

=== "C#"

    ```csharp
    Color Color { get; set; }
    int SortingOrder { get; set; }
    ```

    ```csharp
    // Fields: Sprite is a SpriteRenderer, Hurt is a yes or no.
    Sprite.Color = Hurt ? Color.Red : Color.White;
    Sprite.SortingOrder = 10;
    ```

=== "Lua"

    ```lua
    SpriteRenderer.Color: Color
    SpriteRenderer.SortingOrder: number
    ```

    ```lua
    -- Fields: Sprite is a SpriteRenderer, Hurt is a yes or no.
    self.Sprite.Color = if self.Hurt then Color.Red else Color.White
    self.Sprite.SortingOrder = 10
    ```

=== "C++"

    ```cpp
    auto GetColor() -> Color;
    auto SetColor( const Color &value ) -> void;
    auto GetSortingOrder() -> std::int32_t;
    auto SetSortingOrder( std::int32_t value ) -> void;
    ```

    ```cpp
    // Fields: Sprite is a SpriteRenderer, Hurt is a yes or no.
    Sprite->SetColor( Hurt ? Color{ 1.0f, 0.0f, 0.0f, 1.0f } : kWhite );
    Sprite->SetSortingOrder( 10 );
    ```

## Tilemap

A level made of square tiles, written as rows of characters. Each character stands for a tile of the sprite sheet, as the legend of the component says. Cells are counted from the bottom left, starting at zero, in every language.

### GetTile and SetTile

`GetTile` returns the character of a cell, given its column and its row, or a space when the cell is empty or outside of the map. `SetTile` changes a cell to another character of the legend, and a space empties it. The colliders of the map follow, so a wall that you take away is really gone.

=== "C#"

    ```csharp
    string GetTile(int x, int y)
    void SetTile(int x, int y, string symbol)
    ```

    ```csharp
    // Fields: Map is a Tilemap.
    private void OnTriggerEnter(Collider other)
    {
        // Open the wall in column 12, three cells high.
        for (int row = 1; row < 4; row++)
        {
            if (Map.GetTile(12, row) == "#")
            {
                Map.SetTile(12, row, " ");
            }
        }
    }
    ```

=== "Lua"

    ```lua
    Tilemap:GetTile( x: number, y: number ) -> string
    Tilemap:SetTile( x: number, y: number, symbol: string )
    ```

    ```lua
    -- Fields: Map is a Tilemap.
    function SecretDoor:OnTriggerEnter( other )
        -- Open the wall in column 12, three cells high.
        for row = 1, 3 do
            if self.Map:GetTile( 12, row ) == "#" then
                self.Map:SetTile( 12, row, " " )
            end
        end
    end
    ```

=== "C++"

    ```cpp
    auto GetTile( std::int32_t x, std::int32_t y ) -> std::string;
    auto SetTile( std::int32_t x, std::int32_t y, std::string_view symbol ) -> void;
    ```

    ```cpp
    // Fields: Map is a Tilemap.
    auto SecretDoor::OnTriggerEnter( const Collider & ) -> void {
        // Open the wall in column 12, three cells high.
        for ( int row{ 1 }; row < 4; ++row ) {
            if ( Map->GetTile( 12, row ) == "#" ) {
                Map->SetTile( 12, row, " " );
            }
        }
    }
    ```

### WorldToCell and CellSize

`WorldToCell` tells you which cell is under a place in the world, as a vector with the column in X and the row in Y. They are whole numbers, but they come as decimal ones, so C# and C++ need a conversion before you can pass them to `GetTile`. `CellSize` is the side of a cell in metres.

=== "C#"

    ```csharp
    Vector2 WorldToCell(Vector3 position)
    float CellSize { get; }
    ```

    ```csharp
    // Fields: Map is a Tilemap.
    var feet = Transform.Position + Vector3.Down * Map.CellSize;
    var cell = Map.WorldToCell(feet);

    if (Map.GetTile((int)cell.X, (int)cell.Y) == "~")
    {
        Debug.Log("Standing on ice.");
    }
    ```

=== "Lua"

    ```lua
    Tilemap:WorldToCell( position: Vector3 ) -> Vector2
    Tilemap.CellSize: number  -- read-only
    ```

    ```lua
    -- Fields: Map is a Tilemap.
    local feet = self.Transform.Position + Vector3.Down * self.Map.CellSize
    local cell = self.Map:WorldToCell( feet )

    if self.Map:GetTile( cell.X, cell.Y ) == "~" then
        Debug.Log( "Standing on ice." )
    end
    ```

=== "C++"

    ```cpp
    auto WorldToCell( const Vector3 &position ) -> Vector2;
    auto GetCellSize() -> float;
    ```

    ```cpp
    // Fields: Map is a Tilemap.
    const auto feet{ GetTransform().GetPosition() - kUp * Map->GetCellSize() };
    const auto cell{ Map->WorldToCell( feet ) };

    if ( Map->GetTile( static_cast<int>( cell.mX ), static_cast<int>( cell.mY ) ) == "~" ) {
        Debug::Log( "Standing on ice." );
    }
    ```

### Width and Height

How many cells the map has across and up. With them you can walk over all of it.

=== "C#"

    ```csharp
    int Width { get; }
    int Height { get; }
    ```

    ```csharp
    // Fields: Map is a Tilemap, Gems is a whole number.
    for (int row = 0; row < Map.Height; row++)
    {
        for (int column = 0; column < Map.Width; column++)
        {
            if (Map.GetTile(column, row) == "*")
            {
                Gems += 1;
            }
        }
    }
    ```

=== "Lua"

    ```lua
    Tilemap.Width: number  -- read-only
    Tilemap.Height: number  -- read-only
    ```

    ```lua
    -- Fields: Map is a Tilemap, Gems is a whole number.
    for row = 0, self.Map.Height - 1 do
        for column = 0, self.Map.Width - 1 do
            if self.Map:GetTile( column, row ) == "*" then
                self.Gems += 1
            end
        end
    end
    ```

=== "C++"

    ```cpp
    auto GetWidth() -> std::int32_t;
    auto GetHeight() -> std::int32_t;
    ```

    ```cpp
    // Fields: Map is a Tilemap, Gems is a whole number.
    for ( int row{ 0 }; row < Map->GetHeight(); ++row ) {
        for ( int column{ 0 }; column < Map->GetWidth(); ++column ) {
            if ( Map->GetTile( column, row ) == "*" ) {
                Gems += 1;
            }
        }
    }
    ```
