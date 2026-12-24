# Rendering and effects

## Light

### Intensity, Color and Range

`Intensity` is how bright the light is. The unit depends on the kind: lux for a directional light such as the sun, lumens for a point or a spot light, and nits for an area light. A household bulb has about 800 lumens, and the midday sun about 100 000 lux. Zero switches the light off. `Color` is its colour, and alpha does not count. `Range` is how far a point, a spot or an area light reaches, in metres. A directional light reaches everywhere and has none.

=== "C#"

    ```csharp
    float Intensity { get; set; }
    Color Color { get; set; }
    float Range { get; set; }
    ```

    ```csharp
    // Fields: Lamp is a Light.
    private void Start()
    {
        Lamp.Color = new Color(1, 0.7f, 0.3f, 1);
        Lamp.Range = 6;
    }

    private void Update()
    {
        // Flickers a little.
        var wave = Mathf.Repeat(Lamp.Intensity * 7.3f, 1);
        Lamp.Intensity = 120 + wave * 40;
    }
    ```

=== "Lua"

    ```lua
    Light.Intensity: number
    Light.Color: Color
    Light.Range: number
    ```

    ```lua
    -- Fields: Lamp is a Light.
    function Candle:Start()
        self.Lamp.Color = Color( 1, 0.7, 0.3, 1 )
        self.Lamp.Range = 6
    end

    function Candle:Update()
        -- Flickers a little.
        local wave = Mathf.Repeat( self.Lamp.Intensity * 7.3, 1 )
        self.Lamp.Intensity = 120 + wave * 40
    end
    ```

=== "C++"

    ```cpp
    auto GetIntensity() -> float;
    auto SetIntensity( float value ) -> void;
    auto GetColor() -> Color;
    auto SetColor( const Color &value ) -> void;
    auto GetRange() -> float;
    auto SetRange( float value ) -> void;
    ```

    ```cpp
    // Fields: Lamp is a Light.
    auto Candle::Start() -> void {
        Lamp->SetColor( Color{ 1.0f, 0.7f, 0.3f, 1.0f } );
        Lamp->SetRange( 6.0f );
    }

    auto Candle::Update() -> void {
        // Flickers a little.
        const auto wave{ Mathf::Repeat( Lamp->GetIntensity() * 7.3f, 1.0f ) };
        Lamp->SetIntensity( 120.0f + wave * 40.0f );
    }
    ```

### Type and Direction

`Type` is the kind of light, one of [LightType](enumerations.md#lighttype), and can only be read. `Direction` is where a directional or a spot light points, before the rotation of the actor is added. It is usually easier to leave it alone and turn the actor.

=== "C#"

    ```csharp
    LightType Type { get; }
    Vector3 Direction { get; set; }
    ```

    ```csharp
    // Fields: Sun is a Light.
    if (Sun.Type == LightType.Directional)
    {
        Sun.Direction = new Vector3(0.3f, -1, 0.2f);
    }
    ```

=== "Lua"

    ```lua
    Light.Type: LightType  -- read-only
    Light.Direction: Vector3
    ```

    ```lua
    -- Fields: Sun is a Light.
    if self.Sun.Type == LightType.Directional then
        self.Sun.Direction = Vector3( 0.3, -1, 0.2 )
    end
    ```

=== "C++"

    ```cpp
    auto GetType() -> LightType;
    auto GetDirection() -> Vector3;
    auto SetDirection( const Vector3 &value ) -> void;
    ```

    ```cpp
    // Fields: Sun is a Light.
    if ( Sun->GetType() == LightType::eDirectional ) {
        Sun->SetDirection( Vector3{ 0.3f, -1.0f, 0.2f } );
    }
    ```

## Renderer

The surface of the actor's mesh. The first time you change it, the actor gets a copy of its material for itself, so the others that use the same material keep their look.

### Color and EmissionColor

`Color` is the base colour, which is multiplied with the texture if there is one. `EmissionColor` is the light that the surface gives off by itself, with black for none. Numbers above 1 make it glow when bloom is on.

=== "C#"

    ```csharp
    Color Color { get; set; }
    Color EmissionColor { get; set; }
    ```

    ```csharp
    // Fields: Surface is a Renderer.
    private void OnMouseEnter()
    {
        Surface.EmissionColor = new Color(0.2f, 0.4f, 2, 1);
    }

    private void OnMouseExit()
    {
        Surface.EmissionColor = Color.Black;
    }

    private void OnMouseDown()
    {
        Surface.Color = Color.Green;
    }
    ```

=== "Lua"

    ```lua
    Renderer.Color: Color
    Renderer.EmissionColor: Color
    ```

    ```lua
    -- Fields: Surface is a Renderer.
    function Button:OnMouseEnter()
        self.Surface.EmissionColor = Color( 0.2, 0.4, 2, 1 )
    end

    function Button:OnMouseExit()
        self.Surface.EmissionColor = Color.Black
    end

    function Button:OnMouseDown()
        self.Surface.Color = Color.Green
    end
    ```

=== "C++"

    ```cpp
    auto GetColor() -> Color;
    auto SetColor( const Color &value ) -> void;
    auto GetEmissionColor() -> Color;
    auto SetEmissionColor( const Color &value ) -> void;
    ```

    ```cpp
    // Fields: Surface is a Renderer.
    auto Button::OnMouseEnter() -> void {
        Surface->SetEmissionColor( Color{ 0.2f, 0.4f, 2.0f, 1.0f } );
    }

    auto Button::OnMouseExit() -> void {
        Surface->SetEmissionColor( kBlack );
    }

    auto Button::OnMouseDown() -> void {
        Surface->SetColor( Color{ 0.0f, 1.0f, 0.0f, 1.0f } );
    }
    ```

## MaterialParameters

A parameter collection is a file with a few named values that any number of material graphs can read. Change one of them and every surface that uses it changes, which is the way to make a whole city wet or a forest turn brown. What a script changes lasts until Play ends.

### SetFloat, SetVector and ClearValues

`SetFloat` changes a single number and `SetVector` a vector or a colour. The first parameter is the path of the collection, the second the name of the entry, and an entry that does not exist is an error. `ClearValues` puts all collections back to what is saved in their files.

=== "C#"

    ```csharp
    static void SetFloat(string collection, string entry, float value)
    static void SetVector(string collection, string entry, Vector4 value)
    static void ClearValues()
    ```

    ```csharp
    // Fields: Wetness is a number.
    private void Update()
    {
        Wetness = Mathf.MoveTowards(Wetness, 1, Time.DeltaTime / 20);
        MaterialParameters.SetFloat("Assets/Materials/Weather.mpc", "Wetness", Wetness);
        MaterialParameters.SetVector("Assets/Materials/Weather.mpc", "PuddleColor", new Vector4(0.1f, 0.1f, 0.15f, 1));
    }

    private void OnDisable()
    {
        MaterialParameters.ClearValues();
    }
    ```

=== "Lua"

    ```lua
    MaterialParameters.SetFloat( collection: string, entry: string, value: number )
    MaterialParameters.SetVector( collection: string, entry: string, value: Vector4 )
    MaterialParameters.ClearValues()
    ```

    ```lua
    -- Fields: Wetness is a number.
    function Weather:Update()
        self.Wetness = Mathf.MoveTowards( self.Wetness, 1, Time.DeltaTime / 20 )
        MaterialParameters.SetFloat( "Assets/Materials/Weather.mpc", "Wetness", self.Wetness )
        MaterialParameters.SetVector( "Assets/Materials/Weather.mpc", "PuddleColor", Vector4( 0.1, 0.1, 0.15, 1 ) )
    end

    function Weather:OnDisable()
        MaterialParameters.ClearValues()
    end
    ```

=== "C++"

    ```cpp
    static auto SetFloat( std::string_view collection, std::string_view entry, float value ) -> void;
    static auto SetVector( std::string_view collection, std::string_view entry, const Vector4 &value ) -> void;
    static auto ClearValues() -> void;
    ```

    ```cpp
    // Fields: Wetness is a number.
    auto Weather::Update() -> void {
        Wetness = Mathf::MoveTowards( Wetness, 1.0f, Time::GetDeltaTime() / 20.0f );
        MaterialParameters::SetFloat( "Assets/Materials/Weather.mpc", "Wetness", Wetness );
        MaterialParameters::SetVector( "Assets/Materials/Weather.mpc", "PuddleColor", Vector4{ 0.1f, 0.1f, 0.15f, 1.0f } );
    }

    auto Weather::OnDisable() -> void {
        MaterialParameters::ClearValues();
    }
    ```

## Outline

A line around an actor and everything below it, which is also visible through walls if you like. It marks what can be picked up or what is selected.

### Enabled, Color and Width

`Enabled` switches the line on and off, and is the thing to change while the game runs, instead of adding and removing the component. `Color` is its colour, and a lower alpha makes it fainter. `Width` is how thick it is, in pixels of the picture, from 1 to 64.

=== "C#"

    ```csharp
    bool Enabled { get; set; }
    Color Color { get; set; }
    float Width { get; set; }
    ```

    ```csharp
    // Fields: Edge is an Outline.
    private void Start()
    {
        Edge.Color = new Color(1, 0.8f, 0.2f, 1);
        Edge.Width = 4;
        Edge.Enabled = false;
    }

    private void OnMouseEnter()
    {
        Edge.Enabled = true;
    }

    private void OnMouseExit()
    {
        Edge.Enabled = false;
    }
    ```

=== "Lua"

    ```lua
    Outline.Enabled: boolean
    Outline.Color: Color
    Outline.Width: number
    ```

    ```lua
    -- Fields: Edge is an Outline.
    function Pickup:Start()
        self.Edge.Color = Color( 1, 0.8, 0.2, 1 )
        self.Edge.Width = 4
        self.Edge.Enabled = false
    end

    function Pickup:OnMouseEnter()
        self.Edge.Enabled = true
    end

    function Pickup:OnMouseExit()
        self.Edge.Enabled = false
    end
    ```

=== "C++"

    ```cpp
    auto GetEnabled() -> bool;
    auto SetEnabled( bool value ) -> void;
    auto GetColor() -> Color;
    auto SetColor( const Color &value ) -> void;
    auto GetWidth() -> float;
    auto SetWidth( float value ) -> void;
    ```

    ```cpp
    // Fields: Edge is an Outline.
    auto Pickup::Start() -> void {
        Edge->SetColor( Color{ 1.0f, 0.8f, 0.2f, 1.0f } );
        Edge->SetWidth( 4.0f );
        Edge->SetEnabled( false );
    }

    auto Pickup::OnMouseEnter() -> void {
        Edge->SetEnabled( true );
    }

    auto Pickup::OnMouseExit() -> void {
        Edge->SetEnabled( false );
    }
    ```

### BehindObjects and Group

`BehindObjects` is how strongly the line shows where something stands in front of it, from 0 for hidden to 1 for as clear as in the open. `Group` is a number. Actors with the same number get one line around all of them together, and actors with different numbers get a line each, with that of the higher number on top.

=== "C#"

    ```csharp
    float BehindObjects { get; set; }
    uint Group { get; set; }
    ```

    ```csharp
    // Fields: Edge is an Outline.
    Edge.BehindObjects = 0.3f;
    Edge.Group = 2;
    ```

=== "Lua"

    ```lua
    Outline.BehindObjects: number
    Outline.Group: number
    ```

    ```lua
    -- Fields: Edge is an Outline.
    self.Edge.BehindObjects = 0.3
    self.Edge.Group = 2
    ```

=== "C++"

    ```cpp
    auto GetBehindObjects() -> float;
    auto SetBehindObjects( float value ) -> void;
    auto GetGroup() -> std::uint32_t;
    auto SetGroup( std::uint32_t value ) -> void;
    ```

    ```cpp
    // Fields: Edge is an Outline.
    Edge->SetBehindObjects( 0.3f );
    Edge->SetGroup( 2 );
    ```

## Text

Letters in the world or on the screen, on an actor of their own. Sizes that belong to the letters, such as the thickness of a line around them, are measured in font sizes, so 0.05 is a twentieth of the size of the text and stays right when you make the text larger.

### Value and Color

`Value` is what the text says. A line break in it starts a new line. `Color` is its colour.

=== "C#"

    ```csharp
    string Value { get; set; }
    Color Color { get; set; }
    ```

    ```csharp
    // Fields: Label is a Text, Score is a whole number.
    Label.Value = $"Score: {Score}";
    Label.Color = Score > 100 ? Color.Green : Color.White;
    ```

=== "Lua"

    ```lua
    Text.Value: string
    Text.Color: Color
    ```

    ```lua
    -- Fields: Label is a Text, Score is a whole number.
    self.Label.Value = `Score: {self.Score}`
    self.Label.Color = if self.Score > 100 then Color.Green else Color.White
    ```

=== "C++"

    ```cpp
    auto GetValue() -> std::string;
    auto SetValue( std::string_view value ) -> void;
    auto GetColor() -> Color;
    auto SetColor( const Color &value ) -> void;
    ```

    ```cpp
    // Fields: Label is a Text, Score is a whole number.
    Label->SetValue( "Score: " + std::to_string( Score ) );
    Label->SetColor( Score > 100 ? Color{ 0.0f, 1.0f, 0.0f, 1.0f } : kWhite );
    ```

### OutlineWidth and OutlineColor

A line around the letters keeps a text readable on any background. `OutlineWidth` is how thick it is, in font sizes, and zero draws none. `OutlineColor` is its colour.

=== "C#"

    ```csharp
    float OutlineWidth { get; set; }
    Color OutlineColor { get; set; }
    ```

    ```csharp
    // Fields: Label is a Text.
    Label.OutlineWidth = 0.06f;
    Label.OutlineColor = Color.Black;
    ```

=== "Lua"

    ```lua
    Text.OutlineWidth: number
    Text.OutlineColor: Color
    ```

    ```lua
    -- Fields: Label is a Text.
    self.Label.OutlineWidth = 0.06
    self.Label.OutlineColor = Color.Black
    ```

=== "C++"

    ```cpp
    auto GetOutlineWidth() -> float;
    auto SetOutlineWidth( float value ) -> void;
    auto GetOutlineColor() -> Color;
    auto SetOutlineColor( const Color &value ) -> void;
    ```

    ```cpp
    // Fields: Label is a Text.
    Label->SetOutlineWidth( 0.06f );
    Label->SetOutlineColor( kBlack );
    ```

### ShadowColor, ShadowOffset and ShadowBlur

A shadow behind the letters. It is there as soon as `ShadowColor` has an alpha above zero. `ShadowOffset` moves it to the right and down, and `ShadowBlur` makes its edge soft, both in font sizes.

=== "C#"

    ```csharp
    Color ShadowColor { get; set; }
    Vector2 ShadowOffset { get; set; }
    float ShadowBlur { get; set; }
    ```

    ```csharp
    // Fields: Label is a Text.
    Label.ShadowColor = new Color(0, 0, 0, 0.6f);
    Label.ShadowOffset = new Vector2(0.05f, 0.05f);
    Label.ShadowBlur = 0.04f;
    ```

=== "Lua"

    ```lua
    Text.ShadowColor: Color
    Text.ShadowOffset: Vector2
    Text.ShadowBlur: number
    ```

    ```lua
    -- Fields: Label is a Text.
    self.Label.ShadowColor = Color( 0, 0, 0, 0.6 )
    self.Label.ShadowOffset = Vector2( 0.05, 0.05 )
    self.Label.ShadowBlur = 0.04
    ```

=== "C++"

    ```cpp
    auto GetShadowColor() -> Color;
    auto SetShadowColor( const Color &value ) -> void;
    auto GetShadowOffset() -> Vector2;
    auto SetShadowOffset( const Vector2 &value ) -> void;
    auto GetShadowBlur() -> float;
    auto SetShadowBlur( float value ) -> void;
    ```

    ```cpp
    // Fields: Label is a Text.
    Label->SetShadowColor( Color{ 0.0f, 0.0f, 0.0f, 0.6f } );
    Label->SetShadowOffset( Vector2{ 0.05f, 0.05f } );
    Label->SetShadowBlur( 0.04f );
    ```

### GlowColor and GlowRadius

A light around the letters, as on a neon sign. It is there as soon as `GlowColor` has an alpha above zero, and `GlowRadius` is how far it reaches, in font sizes.

=== "C#"

    ```csharp
    Color GlowColor { get; set; }
    float GlowRadius { get; set; }
    ```

    ```csharp
    // Fields: Sign is a Text.
    Sign.GlowColor = new Color(1, 0.2f, 0.6f, 1);
    Sign.GlowRadius = 0.25f;
    ```

=== "Lua"

    ```lua
    Text.GlowColor: Color
    Text.GlowRadius: number
    ```

    ```lua
    -- Fields: Sign is a Text.
    self.Sign.GlowColor = Color( 1, 0.2, 0.6, 1 )
    self.Sign.GlowRadius = 0.25
    ```

=== "C++"

    ```cpp
    auto GetGlowColor() -> Color;
    auto SetGlowColor( const Color &value ) -> void;
    auto GetGlowRadius() -> float;
    auto SetGlowRadius( float value ) -> void;
    ```

    ```cpp
    // Fields: Sign is a Text.
    Sign->SetGlowColor( Color{ 1.0f, 0.2f, 0.6f, 1.0f } );
    Sign->SetGlowRadius( 0.25f );
    ```

### Depth, Bevel, SetMaterials and CastShadows

These are for text in the world. With a `Depth` above zero the letters become solid, that many metres thick, and `Bevel` is the width of the slanted edge around them. Solid letters are real meshes, so the line, the shadow and the glow from above do not apply to them. `SetMaterials` gives them surfaces, one material for the fronts and one for the sides, as paths relative to the project. An empty path is a plain surface in the colour of the text. `CastShadows` is whether the letters throw a shadow on the world.

=== "C#"

    ```csharp
    float Depth { get; set; }
    float Bevel { get; set; }
    void SetMaterials(string front, string side)
    bool CastShadows { get; set; }
    ```

    ```csharp
    // Fields: Title is a Text.
    Title.Depth = 0.3f;
    Title.Bevel = 0.02f;
    Title.SetMaterials("Assets/Materials/Gold.mktmtl", "");
    Title.CastShadows = true;
    ```

=== "Lua"

    ```lua
    Text.Depth: number
    Text.Bevel: number
    Text:SetMaterials( front: string, side: string )
    Text.CastShadows: boolean
    ```

    ```lua
    -- Fields: Title is a Text.
    self.Title.Depth = 0.3
    self.Title.Bevel = 0.02
    self.Title:SetMaterials( "Assets/Materials/Gold.mktmtl", "" )
    self.Title.CastShadows = true
    ```

=== "C++"

    ```cpp
    auto GetDepth() -> float;
    auto SetDepth( float value ) -> void;
    auto GetBevel() -> float;
    auto SetBevel( float value ) -> void;
    auto SetMaterials( std::string_view front, std::string_view side ) -> void;
    auto GetCastShadows() -> bool;
    auto SetCastShadows( bool value ) -> void;
    ```

    ```cpp
    // Fields: Title is a Text.
    Title->SetDepth( 0.3f );
    Title->SetBevel( 0.02f );
    Title->SetMaterials( "Assets/Materials/Gold.mktmtl", "" );
    Title->SetCastShadows( true );
    ```

## ParticleSystem

A particle effect on an actor: fire, smoke, sparks. The effect is made in the editor. Every call here goes to all the emitters it consists of.

### Play, Pause, Stop and Restart

`Play` starts the effect or lets it go on, and `Pause` freezes the particles where they are. `Stop` ends it. Without a parameter the particles vanish at once, and with false no new ones come and those that are there live out their life, which is how a fire should go out. `Restart` clears everything and begins again. When the last particle is gone, the actor gets [OnParticleSystemStopped](scripts.md#onaudiofinished-onvideofinished-and-onparticlesystemstopped).

=== "C#"

    ```csharp
    void Play()
    void Pause()
    void Stop(bool clear = true)
    void Restart()
    ```

    ```csharp
    // Fields: Fire is a ParticleSystem.
    if (Input.GetKeyDown(Key.F))
    {
        Fire.Play();
    }

    if (Input.GetKeyDown(Key.G))
    {
        // Let the last flames burn out.
        Fire.Stop(false);
    }

    if (Input.GetKeyDown(Key.P))
    {
        Fire.Pause();
    }

    if (Input.GetKeyDown(Key.R))
    {
        Fire.Restart();
    }
    ```

=== "Lua"

    ```lua
    ParticleSystem:Play()
    ParticleSystem:Pause()
    ParticleSystem:Stop( clear: boolean? )
    ParticleSystem:Restart()
    ```

    ```lua
    -- Fields: Fire is a ParticleSystem.
    if Input.GetKeyDown( Key.F ) then
        self.Fire:Play()
    end

    if Input.GetKeyDown( Key.G ) then
        -- Let the last flames burn out.
        self.Fire:Stop( false )
    end

    if Input.GetKeyDown( Key.P ) then
        self.Fire:Pause()
    end

    if Input.GetKeyDown( Key.R ) then
        self.Fire:Restart()
    end
    ```

=== "C++"

    ```cpp
    auto Play() -> void;
    auto Pause() -> void;
    auto Stop( bool clear = true ) -> void;
    auto Restart() -> void;
    ```

    ```cpp
    // Fields: Fire is a ParticleSystem.
    if ( Input::GetKeyDown( Key::eF ) ) {
        Fire->Play();
    }

    if ( Input::GetKeyDown( Key::eG ) ) {
        // Let the last flames burn out.
        Fire->Stop( false );
    }

    if ( Input::GetKeyDown( Key::eP ) ) {
        Fire->Pause();
    }

    if ( Input::GetKeyDown( Key::eR ) ) {
        Fire->Restart();
    }
    ```

### SetFloat, SetInt, SetBool, SetVector and SetColor

An effect can have parameters that you named yourself, and these functions give this one actor its own value for them. There is one function for each kind of parameter. What a parameter controls decides when you see the change: settings for the birth of a particle count for the new ones, and settings for its life count for all of them at once.

=== "C#"

    ```csharp
    void SetFloat(string name, float value)
    void SetInt(string name, int value)
    void SetBool(string name, bool value)
    void SetVector(string name, Vector3 value)
    void SetColor(string name, Color value)
    ```

    ```csharp
    // Fields: Smoke is a ParticleSystem, Heat is a number.
    Smoke.SetFloat("Rate", Heat * 100);
    Smoke.SetInt("Burst", 20);
    Smoke.SetBool("Sparks", Heat > 0.5f);
    Smoke.SetVector("Wind", new Vector3(2, 0, 0));
    Smoke.SetColor("Tint", Color.Lerp(Color.Black, Color.White, Heat));
    ```

=== "Lua"

    ```lua
    ParticleSystem:SetFloat( name: string, value: number )
    ParticleSystem:SetInt( name: string, value: number )
    ParticleSystem:SetBool( name: string, value: boolean )
    ParticleSystem:SetVector( name: string, value: Vector3 )
    ParticleSystem:SetColor( name: string, value: Color )
    ```

    ```lua
    -- Fields: Smoke is a ParticleSystem, Heat is a number.
    self.Smoke:SetFloat( "Rate", self.Heat * 100 )
    self.Smoke:SetInt( "Burst", 20 )
    self.Smoke:SetBool( "Sparks", self.Heat > 0.5 )
    self.Smoke:SetVector( "Wind", Vector3( 2, 0, 0 ) )
    self.Smoke:SetColor( "Tint", Color.Lerp( Color.Black, Color.White, self.Heat ) )
    ```

=== "C++"

    ```cpp
    auto SetFloat( std::string_view name, float value ) -> void;
    auto SetInt( std::string_view name, std::int32_t value ) -> void;
    auto SetBool( std::string_view name, bool value ) -> void;
    auto SetVector( std::string_view name, const Vector3 &value ) -> void;
    auto SetColor( std::string_view name, const Color &value ) -> void;
    ```

    ```cpp
    // Fields: Smoke is a ParticleSystem, Heat is a number.
    Smoke->SetFloat( "Rate", Heat * 100.0f );
    Smoke->SetInt( "Burst", 20 );
    Smoke->SetBool( "Sparks", Heat > 0.5f );
    Smoke->SetVector( "Wind", Vector3{ 2.0f, 0.0f, 0.0f } );
    Smoke->SetColor( "Tint", Lerp( kBlack, kWhite, Heat ) );
    ```

### GetFloat, GetInt, GetBool, GetVector and GetColor

They read what a parameter is now, which is the value of this actor if it has one and otherwise that of the effect.

=== "C#"

    ```csharp
    float GetFloat(string name)
    int GetInt(string name)
    bool GetBool(string name)
    Vector3 GetVector(string name)
    Color GetColor(string name)
    ```

    ```csharp
    // Fields: Smoke is a ParticleSystem, Lamp is a Light.
    if (Smoke.GetBool("Sparks") && Smoke.GetInt("Burst") > 10)
    {
        Lamp.Color = Smoke.GetColor("Tint");
        Lamp.Intensity = Smoke.GetFloat("Rate") * 10;
    }

    Debug.DrawRay(Transform.Position, Smoke.GetVector("Wind"));
    ```

=== "Lua"

    ```lua
    ParticleSystem:GetFloat( name: string ) -> number
    ParticleSystem:GetInt( name: string ) -> number
    ParticleSystem:GetBool( name: string ) -> boolean
    ParticleSystem:GetVector( name: string ) -> Vector3
    ParticleSystem:GetColor( name: string ) -> Color
    ```

    ```lua
    -- Fields: Smoke is a ParticleSystem, Lamp is a Light.
    if self.Smoke:GetBool( "Sparks" ) and self.Smoke:GetInt( "Burst" ) > 10 then
        self.Lamp.Color = self.Smoke:GetColor( "Tint" )
        self.Lamp.Intensity = self.Smoke:GetFloat( "Rate" ) * 10
    end

    Debug.DrawRay( self.Transform.Position, self.Smoke:GetVector( "Wind" ) )
    ```

=== "C++"

    ```cpp
    auto GetFloat( std::string_view name ) -> float;
    auto GetInt( std::string_view name ) -> std::int32_t;
    auto GetBool( std::string_view name ) -> bool;
    auto GetVector( std::string_view name ) -> Vector3;
    auto GetColor( std::string_view name ) -> Color;
    ```

    ```cpp
    // Fields: Smoke is a ParticleSystem, Lamp is a Light.
    if ( Smoke->GetBool( "Sparks" ) && Smoke->GetInt( "Burst" ) > 10 ) {
        Lamp->SetColor( Smoke->GetColor( "Tint" ) );
        Lamp->SetIntensity( Smoke->GetFloat( "Rate" ) * 10.0f );
    }

    Debug::DrawRay( GetTransform().GetPosition(), Smoke->GetVector( "Wind" ) );
    ```

### HasParameter and ResetParameter

`HasParameter` is whether the effect has a parameter with a name, whatever its kind. `ResetParameter` takes the value of this actor away, so that the one of the effect counts again.

=== "C#"

    ```csharp
    bool HasParameter(string name)
    void ResetParameter(string name)
    ```

    ```csharp
    // Fields: Smoke is a ParticleSystem.
    if (Smoke.HasParameter("Tint"))
    {
        Smoke.ResetParameter("Tint");
    }
    ```

=== "Lua"

    ```lua
    ParticleSystem:HasParameter( name: string ) -> boolean
    ParticleSystem:ResetParameter( name: string )
    ```

    ```lua
    -- Fields: Smoke is a ParticleSystem.
    if self.Smoke:HasParameter( "Tint" ) then
        self.Smoke:ResetParameter( "Tint" )
    end
    ```

=== "C++"

    ```cpp
    auto HasParameter( std::string_view name ) -> bool;
    auto ResetParameter( std::string_view name ) -> void;
    ```

    ```cpp
    // Fields: Smoke is a ParticleSystem.
    if ( Smoke->HasParameter( "Tint" ) ) {
        Smoke->ResetParameter( "Tint" );
    }
    ```

## Decal

A picture that is laid over whatever surfaces are inside a box, such as dirt on a wall or a sign on the road. The box is projected downwards along the actor's own Y axis.

### Asset, Size and Color

`Asset` is the path of the decal file whose look is used, and an empty text uses the settings of the component itself. `Size` is the box in metres: X is across, Y is how deep it reaches and Z is along. `Color` multiplies the colours, and its alpha makes the decal fade.

=== "C#"

    ```csharp
    string Asset { get; set; }
    Vector3 Size { get; set; }
    Color Color { get; set; }
    ```

    ```csharp
    // Fields: Mark is a Decal, Fade is a number.
    Mark.Asset = "Assets/Decals/Puddle.mktdecal";
    Mark.Size = new Vector3(2, 0.5f, 2);

    Fade = Mathf.MoveTowards(Fade, 0, Time.DeltaTime);
    Mark.Color = new Color(1, 1, 1, Fade);
    ```

=== "Lua"

    ```lua
    Decal.Asset: string
    Decal.Size: Vector3
    Decal.Color: Color
    ```

    ```lua
    -- Fields: Mark is a Decal, Fade is a number.
    self.Mark.Asset = "Assets/Decals/Puddle.mktdecal"
    self.Mark.Size = Vector3( 2, 0.5, 2 )

    self.Fade = Mathf.MoveTowards( self.Fade, 0, Time.DeltaTime )
    self.Mark.Color = Color( 1, 1, 1, self.Fade )
    ```

=== "C++"

    ```cpp
    auto GetAsset() -> std::string;
    auto SetAsset( std::string_view value ) -> void;
    auto GetSize() -> Vector3;
    auto SetSize( const Vector3 &value ) -> void;
    auto GetColor() -> Color;
    auto SetColor( const Color &value ) -> void;
    ```

    ```cpp
    // Fields: Mark is a Decal, Fade is a number.
    Mark->SetAsset( "Assets/Decals/Puddle.mktdecal" );
    Mark->SetSize( Vector3{ 2.0f, 0.5f, 2.0f } );

    Fade = Mathf::MoveTowards( Fade, 0.0f, Time::GetDeltaTime() );
    Mark->SetColor( Color{ 1.0f, 1.0f, 1.0f, Fade } );
    ```

### SortOrder, Layers and Frame

`SortOrder` decides who is on top where decals overlap, and the higher number wins. `Layers` is which meshes it lands on, with one bit for each decal layer, so 1 is the first layer, 2 the second and 3 both. `Frame` picks one picture out of a texture with several, or the one that its animation starts with, and -1 leaves that to the asset.

=== "C#"

    ```csharp
    int SortOrder { get; set; }
    uint Layers { get; set; }
    int Frame { get; set; }
    ```

    ```csharp
    // Fields: Mark is a Decal.
    Mark.SortOrder = 5;
    Mark.Layers = 1;
    Mark.Frame = 3;
    ```

=== "Lua"

    ```lua
    Decal.SortOrder: number
    Decal.Layers: number
    Decal.Frame: number
    ```

    ```lua
    -- Fields: Mark is a Decal.
    self.Mark.SortOrder = 5
    self.Mark.Layers = 1
    self.Mark.Frame = 3
    ```

=== "C++"

    ```cpp
    auto GetSortOrder() -> std::int32_t;
    auto SetSortOrder( std::int32_t value ) -> void;
    auto GetLayers() -> std::uint32_t;
    auto SetLayers( std::uint32_t value ) -> void;
    auto GetFrame() -> std::int32_t;
    auto SetFrame( std::int32_t value ) -> void;
    ```

    ```cpp
    // Fields: Mark is a Decal.
    Mark->SetSortOrder( 5 );
    Mark->SetLayers( 1 );
    Mark->SetFrame( 3 );
    ```

### FadeDistance and FadeLength

A decal far away costs time and is hardly seen. From `FadeDistance` metres from the camera on it fades out, over the next `FadeLength` metres. A distance of zero never fades.

=== "C#"

    ```csharp
    float FadeDistance { get; set; }
    float FadeLength { get; set; }
    ```

    ```csharp
    // Fields: Mark is a Decal.
    Mark.FadeDistance = 30;
    Mark.FadeLength = 5;
    ```

=== "Lua"

    ```lua
    Decal.FadeDistance: number
    Decal.FadeLength: number
    ```

    ```lua
    -- Fields: Mark is a Decal.
    self.Mark.FadeDistance = 30
    self.Mark.FadeLength = 5
    ```

=== "C++"

    ```cpp
    auto GetFadeDistance() -> float;
    auto SetFadeDistance( float value ) -> void;
    auto GetFadeLength() -> float;
    auto SetFadeLength( float value ) -> void;
    ```

    ```cpp
    // Fields: Mark is a Decal.
    Mark->SetFadeDistance( 30.0f );
    Mark->SetFadeLength( 5.0f );
    ```

## Decals

Decals without an actor, for things that appear by the dozen and vanish again: bullet holes, footprints, scorch marks. They fade out in the last second of their life, and all of them are gone when Play ends.

### Spawn

Lays a decal on a surface. The first parameter is the decal file, and the next two are the place and the direction the surface faces, which you take from a [RaycastHit](physics.md#raycasthit). Then come the size in metres, half a metre if you do not say, a turn about the direction of the surface in degrees, and how many seconds it lives. A life of zero lasts until its place is needed. The function returns a number that stands for this decal, or 0 when none was made.

=== "C#"

    ```csharp
    static uint Spawn(string asset, Vector3 position, Vector3 normal, float size = 0.5f, float rotation = 0, float lifetime = 10)
    ```

    ```csharp
    // Fields: View is a Camera.
    private void Update()
    {
        if (Input.GetMouseButtonDown(MouseButton.Left) && Physics.Raycast(View.Transform.Position, View.Transform.Forward, out var hit, 100))
        {
            Decals.Spawn("Assets/Decals/BulletHole.mktdecal", hit.Point, hit.Normal, 0.1f, 0, 20);
        }
    }
    ```

=== "Lua"

    ```lua
    Decals.Spawn( asset: string, position: Vector3, normal: Vector3, size: number?, rotation: number?, lifetime: number? ) -> number
    ```

    ```lua
    -- Fields: View is a Camera.
    function Gun:Update()
        if not Input.GetMouseButtonDown( MouseButton.Left ) then
            return
        end

        local found, hit = Physics.Raycast( self.View.Transform.Position, self.View.Transform.Forward, 100 )

        if found then
            Decals.Spawn( "Assets/Decals/BulletHole.mktdecal", hit.Point, hit.Normal, 0.1, 0, 20 )
        end
    end
    ```

=== "C++"

    ```cpp
    static auto Spawn( std::string_view asset, const Vector3 &position, const Vector3 &normal, float size = 0.5f, float rotation = 0.0f, float lifetime = 10.0f ) -> std::uint32_t;
    ```

    ```cpp
    // Fields: View is a Camera.
    auto Gun::Update() -> void {
        RaycastHit hit{};
        if ( Input::GetMouseButtonDown( MouseButton::eLeft ) && Physics::Raycast( View->GetTransform().GetPosition(), View->GetTransform().GetForward(), hit, 100.0f ) ) {
            Decals::Spawn( "Assets/Decals/BulletHole.mktdecal", hit.mPoint, hit.mNormal, 0.1f, 0.0f, 20.0f );
        }
    }
    ```

### SpawnBox

The same with more to say. The size is a box as for a [Decal](#decal), so that it does not have to be square, and after it comes a colour that multiplies that of the decal, with its alpha for how solid it is. The last parameter picks a picture out of a texture with several, and -1 leaves that to the asset.

=== "C#"

    ```csharp
    static uint SpawnBox(string asset, Vector3 position, Vector3 normal, Vector3 size, Color color, float rotation = 0, float lifetime = 10, int frame = -1)
    ```

    ```csharp
    // Fields: Foot is a Transform.
    if (Physics.RaycastStatic(Foot.Position, Vector3.Down, out var hit, 0.3f))
    {
        var size = new Vector3(0.12f, 0.1f, 0.3f);
        Decals.SpawnBox("Assets/Decals/Footprint.mktdecal", hit.Point, hit.Normal, size, new Color(0.4f, 0.3f, 0.2f, 0.8f), Transform.EulerAngles.Y, 30);
    }
    ```

=== "Lua"

    ```lua
    Decals.SpawnBox( asset: string, position: Vector3, normal: Vector3, size: Vector3, color: Color, rotation: number?, lifetime: number?, frame: number? ) -> number
    ```

    ```lua
    -- Fields: Foot is a Transform.
    local found, hit = Physics.RaycastStatic( self.Foot.Position, Vector3.Down, 0.3 )
    if found then
        local size = Vector3( 0.12, 0.1, 0.3 )
        Decals.SpawnBox( "Assets/Decals/Footprint.mktdecal", hit.Point, hit.Normal, size, Color( 0.4, 0.3, 0.2, 0.8 ), self.Transform.EulerAngles.Y, 30 )
    end
    ```

=== "C++"

    ```cpp
    static auto SpawnBox( std::string_view asset, const Vector3 &position, const Vector3 &normal, const Vector3 &size, const Color &color, float rotation = 0.0f, float lifetime = 10.0f, std::int32_t frame = -1 ) -> std::uint32_t;
    ```

    ```cpp
    // Fields: Foot is a Transform.
    RaycastHit hit{};
    if ( Physics::RaycastStatic( Foot->GetPosition(), Vector3{ 0.0f, -1.0f, 0.0f }, hit, 0.3f ) ) {
        const auto size{ Vector3{ 0.12f, 0.1f, 0.3f } };
        Decals::SpawnBox( "Assets/Decals/Footprint.mktdecal", hit.mPoint, hit.mNormal, size, Color{ 0.4f, 0.3f, 0.2f, 0.8f }, GetTransform().GetEulerAngles().mY, 30.0f );
    }
    ```

### Remove, Clear, Count and Capacity

`Remove` takes away the decal with the number that `Spawn` returned, and does nothing when it is already gone. `Clear` takes away all of them. `Count` is how many there are, and `Capacity` how many there can be at once. When that is reached, the oldest make room for new ones.

=== "C#"

    ```csharp
    static void Remove(uint handle)
    static void Clear()
    static uint Count { get; }
    static uint Capacity { get; set; }
    ```

    ```csharp
    Decals.Capacity = 200;
    var mark = Decals.Spawn("Assets/Decals/Scorch.mktdecal", Transform.Position, Vector3.Up, 3);
    Debug.Log($"{Decals.Count} marks in the world.");

    if (Input.GetKeyDown(Key.C))
    {
        Decals.Remove(mark);
    }

    if (Input.GetKeyDown(Key.X))
    {
        Decals.Clear();
    }
    ```

=== "Lua"

    ```lua
    Decals.Remove( handle: number )
    Decals.Clear()
    Decals.Count: number  -- read-only
    Decals.Capacity: number
    ```

    ```lua
    Decals.Capacity = 200
    local mark = Decals.Spawn( "Assets/Decals/Scorch.mktdecal", self.Transform.Position, Vector3.Up, 3 )
    Debug.Log( `{Decals.Count} marks in the world.` )

    if Input.GetKeyDown( Key.C ) then
        Decals.Remove( mark )
    end

    if Input.GetKeyDown( Key.X ) then
        Decals.Clear()
    end
    ```

=== "C++"

    ```cpp
    static auto Remove( std::uint32_t handle ) -> void;
    static auto Clear() -> void;
    static auto GetCount() -> std::uint32_t;
    static auto GetCapacity() -> std::uint32_t;
    static auto SetCapacity( std::uint32_t value ) -> void;
    ```

    ```cpp
    Decals::SetCapacity( 200 );
    const auto mark{ Decals::Spawn( "Assets/Decals/Scorch.mktdecal", GetTransform().GetPosition(), kUp, 3.0f ) };
    Debug::Log( std::to_string( Decals::GetCount() ) + " marks in the world." );

    if ( Input::GetKeyDown( Key::eC ) ) {
        Decals::Remove( mark );
    }

    if ( Input::GetKeyDown( Key::eX ) ) {
        Decals::Clear();
    }
    ```

## ReflectionProbe

A probe takes a picture of its surroundings in all directions, and shiny surfaces near it show that picture as their reflection in place of the sky.

### Mode, RefreshMode, TimeSlicingMode and RenderProbe

`Mode` is whether the probe takes its picture once, when the scene loads, or again while the game runs. For the second case, `RefreshMode` says when: once at the start, all the time, or only when a script calls `RenderProbe`. `TimeSlicingMode` says how the work is spread, because a picture has six sides and each costs as much as drawing the scene. Their values are under [Enumerations](enumerations.md#reflectionprobemode). `RenderProbe` takes a new picture within the next frames, whatever the mode is, and is right after a door has opened or the lights have gone out.

=== "C#"

    ```csharp
    ReflectionProbeMode Mode { get; set; }
    ReflectionProbeRefreshMode RefreshMode { get; set; }
    ReflectionProbeTimeSlicingMode TimeSlicingMode { get; set; }
    void RenderProbe()
    ```

    ```csharp
    // Fields: Probe is a ReflectionProbe.
    private void Start()
    {
        Probe.Mode = ReflectionProbeMode.Realtime;
        Probe.RefreshMode = ReflectionProbeRefreshMode.ViaScripting;
        Probe.TimeSlicingMode = ReflectionProbeTimeSlicingMode.IndividualFaces;
    }

    private void OnMouseDown()
    {
        Probe.RenderProbe();
    }
    ```

=== "Lua"

    ```lua
    ReflectionProbe.Mode: ReflectionProbeMode
    ReflectionProbe.RefreshMode: ReflectionProbeRefreshMode
    ReflectionProbe.TimeSlicingMode: ReflectionProbeTimeSlicingMode
    ReflectionProbe:RenderProbe()
    ```

    ```lua
    -- Fields: Probe is a ReflectionProbe.
    function LightSwitch:Start()
        self.Probe.Mode = ReflectionProbeMode.Realtime
        self.Probe.RefreshMode = ReflectionProbeRefreshMode.ViaScripting
        self.Probe.TimeSlicingMode = ReflectionProbeTimeSlicingMode.IndividualFaces
    end

    function LightSwitch:OnMouseDown()
        self.Probe:RenderProbe()
    end
    ```

=== "C++"

    ```cpp
    auto GetMode() -> ReflectionProbeMode;
    auto SetMode( ReflectionProbeMode value ) -> void;
    auto GetRefreshMode() -> ReflectionProbeRefreshMode;
    auto SetRefreshMode( ReflectionProbeRefreshMode value ) -> void;
    auto GetTimeSlicingMode() -> ReflectionProbeTimeSlicingMode;
    auto SetTimeSlicingMode( ReflectionProbeTimeSlicingMode value ) -> void;
    auto RenderProbe() -> void;
    ```

    ```cpp
    // Fields: Probe is a ReflectionProbe.
    auto LightSwitch::Start() -> void {
        Probe->SetMode( ReflectionProbeMode::eRealtime );
        Probe->SetRefreshMode( ReflectionProbeRefreshMode::eViaScripting );
        Probe->SetTimeSlicingMode( ReflectionProbeTimeSlicingMode::eIndividualFaces );
    }

    auto LightSwitch::OnMouseDown() -> void {
        Probe->RenderProbe();
    }
    ```

### Size, BlendDistance, BoxProjection, Importance and Intensity

`Size` is the box in metres in which the probe counts, before the scale of the actor. A probe with the shape of a ball takes half of the longest side as its radius. `BlendDistance` is how many metres inside the box it takes to reach its full strength, so that you do not see the edge. `BoxProjection` corrects the reflection for a room with straight walls. Where several probes overlap, the one with the higher `Importance` is used first. `Intensity` multiplies the brightness.

=== "C#"

    ```csharp
    Vector3 Size { get; set; }
    float BlendDistance { get; set; }
    bool BoxProjection { get; set; }
    int Importance { get; set; }
    float Intensity { get; set; }
    ```

    ```csharp
    // Fields: Probe is a ReflectionProbe.
    Probe.Size = new Vector3(8, 3, 6);
    Probe.BlendDistance = 0.5f;
    Probe.BoxProjection = true;
    Probe.Importance = 2;
    Probe.Intensity = 0.9f;
    ```

=== "Lua"

    ```lua
    ReflectionProbe.Size: Vector3
    ReflectionProbe.BlendDistance: number
    ReflectionProbe.BoxProjection: boolean
    ReflectionProbe.Importance: number
    ReflectionProbe.Intensity: number
    ```

    ```lua
    -- Fields: Probe is a ReflectionProbe.
    self.Probe.Size = Vector3( 8, 3, 6 )
    self.Probe.BlendDistance = 0.5
    self.Probe.BoxProjection = true
    self.Probe.Importance = 2
    self.Probe.Intensity = 0.9
    ```

=== "C++"

    ```cpp
    auto GetSize() -> Vector3;
    auto SetSize( const Vector3 &value ) -> void;
    auto GetBlendDistance() -> float;
    auto SetBlendDistance( float value ) -> void;
    auto GetBoxProjection() -> bool;
    auto SetBoxProjection( bool value ) -> void;
    auto GetImportance() -> std::int32_t;
    auto SetImportance( std::int32_t value ) -> void;
    auto GetIntensity() -> float;
    auto SetIntensity( float value ) -> void;
    ```

    ```cpp
    // Fields: Probe is a ReflectionProbe.
    Probe->SetSize( Vector3{ 8.0f, 3.0f, 6.0f } );
    Probe->SetBlendDistance( 0.5f );
    Probe->SetBoxProjection( true );
    Probe->SetImportance( 2 );
    Probe->SetIntensity( 0.9f );
    ```
