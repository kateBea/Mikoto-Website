# Scenes and settings

This page covers what is around a level: the program itself, loading and unloading scenes, the actors that outlive a level, and the graphics and sound settings that a player can change.

## Application

### ProjectPath and IsEditor

`ProjectPath` is the folder of the project on this computer. All the paths that scripts and fields hold are relative to it, so you need it only when you open a file by yourself. `IsEditor` is true while the game runs in the editor and false in a built game, and is good for shortcuts that only you should have.

=== "C#"

    ```csharp
    static string ProjectPath { get; }
    static bool IsEditor { get; }
    ```

    ```csharp
    if (Application.IsEditor && Input.GetKeyDown(Key.F1))
    {
        Debug.Log($"The project is in {Application.ProjectPath}");
    }
    ```

=== "Lua"

    ```lua
    Application.ProjectPath: string  -- read-only
    Application.IsEditor: boolean  -- read-only
    ```

    ```lua
    if Application.IsEditor and Input.GetKeyDown( Key.F1 ) then
        Debug.Log( `The project is in {Application.ProjectPath}` )
    end
    ```

=== "C++"

    ```cpp
    static auto GetProjectPath() -> std::string;
    static auto GetIsEditor() -> bool;
    ```

    ```cpp
    if ( Application::GetIsEditor() && Input::GetKeyDown( Key::eF1 ) ) {
        Debug::Log( "The project is in " + Application::GetProjectPath() );
    }
    ```

### Quit

Closes the game after the current frame. In the editor it only writes a message to the Console and Play goes on, so that you do not lose your place by pressing the wrong button.

=== "C#"

    ```csharp
    static void Quit()
    ```

    ```csharp
    // Fields: Menu is a Canvas.
    if (Menu.WasClicked("Quit"))
    {
        Application.Quit();
    }
    ```

=== "Lua"

    ```lua
    Application.Quit()
    ```

    ```lua
    -- Fields: Menu is a Canvas.
    if self.Menu:WasClicked( "Quit" ) then
        Application.Quit()
    end
    ```

=== "C++"

    ```cpp
    static auto Quit() -> void;
    ```

    ```cpp
    // Fields: Menu is a Canvas.
    if ( Menu->WasClicked( "Quit" ) ) {
        Application::Quit();
    }
    ```

## SceneManager

One scene is the level, and others can be loaded beside it as sub-scenes. Paths are relative to the project. Loading happens in the background while the game goes on, and the switch comes at a later frame, so the lines after a call still run in the old level.

### LoadScene

Replaces the level, and all sub-scenes with it, by the scene at the path. The second parameter is the time in seconds in which the screen fades to black before the switch and back again after it. Leave it out to switch without a fade.

=== "C#"

    ```csharp
    static void LoadScene(string path, float fadeSeconds = 0)
    ```

    ```csharp
    private void OnTriggerEnter(Collider other)
    {
        if (other.Actor.CompareTag("Player"))
        {
            SceneManager.LoadScene("Assets/Scenes/Level2.mktscn", 0.5f);
        }
    }
    ```

=== "Lua"

    ```lua
    SceneManager.LoadScene( path: string, fadeSeconds: number? )
    ```

    ```lua
    function Exit:OnTriggerEnter( other )
        if other.Actor:CompareTag( "Player" ) then
            SceneManager.LoadScene( "Assets/Scenes/Level2.mktscn", 0.5 )
        end
    end
    ```

=== "C++"

    ```cpp
    static auto LoadScene( std::string_view path, float fadeSeconds = 0.0f ) -> void;
    ```

    ```cpp
    auto Exit::OnTriggerEnter( const Collider &other ) -> void {
        if ( other.GetActor().CompareTag( "Player" ) ) {
            SceneManager::LoadScene( "Assets/Scenes/Level2.mktscn", 0.5f );
        }
    }
    ```

### LoadSceneWithLoadingScreen, IsLoading and LoadingProgress

For a large level you can show another scene in the meantime. The first parameter is the level to load, the second is the scene that plays until it is ready, and the third is the fade. The scripts of the loading scene run like any others, and can read `LoadingProgress`, which goes from 0 to 1. It moves in a few larger steps and not smoothly, because it counts the stages of loading. `IsLoading` is true while a level or a sub-scene is on its way.

=== "C#"

    ```csharp
    static void LoadSceneWithLoadingScreen(string path, string loadingScene, float fadeSeconds = 0)
    static bool IsLoading { get; }
    static float LoadingProgress { get; }
    ```

    ```csharp
    // Fields: Screen is a Canvas.
    private void OnMouseDown()
    {
        SceneManager.LoadSceneWithLoadingScreen("Assets/Scenes/City.mktscn", "Assets/Scenes/Loading.mktscn", 0.3f);
    }

    private void Update()
    {
        if (SceneManager.IsLoading)
        {
            Screen.SetValue("Bar", SceneManager.LoadingProgress);
        }
    }
    ```

=== "Lua"

    ```lua
    SceneManager.LoadSceneWithLoadingScreen( path: string, loadingScene: string, fadeSeconds: number? )
    SceneManager.IsLoading: boolean  -- read-only
    SceneManager.LoadingProgress: number  -- read-only
    ```

    ```lua
    -- Fields: Screen is a Canvas.
    function LoadingBar:OnMouseDown()
        SceneManager.LoadSceneWithLoadingScreen( "Assets/Scenes/City.mktscn", "Assets/Scenes/Loading.mktscn", 0.3 )
    end

    function LoadingBar:Update()
        if SceneManager.IsLoading then
            self.Screen:SetValue( "Bar", SceneManager.LoadingProgress )
        end
    end
    ```

=== "C++"

    ```cpp
    static auto LoadSceneWithLoadingScreen( std::string_view path, std::string_view loadingScene, float fadeSeconds = 0.0f ) -> void;
    static auto GetIsLoading() -> bool;
    static auto GetLoadingProgress() -> float;
    ```

    ```cpp
    // Fields: Screen is a Canvas.
    auto LoadingBar::OnMouseDown() -> void {
        SceneManager::LoadSceneWithLoadingScreen( "Assets/Scenes/City.mktscn", "Assets/Scenes/Loading.mktscn", 0.3f );
    }

    auto LoadingBar::Update() -> void {
        if ( SceneManager::GetIsLoading() ) {
            Screen->SetValue( "Bar", SceneManager::GetLoadingProgress() );
        }
    }
    ```

### LoadSceneAdditive, UnloadScene and IsSceneLoaded

`LoadSceneAdditive` loads a scene next to the level without removing anything, which is how you stream in the next part of a large world. It stays until you call `UnloadScene` with the same path or load another level. `IsSceneLoaded` answers whether a scene is the level or one of the loaded sub-scenes. Two scenes that are loaded together must not contain actors with the same ids. The editor gives out random ids, so scenes made there are fine, but a scene and a copy of its file are not.

=== "C#"

    ```csharp
    static void LoadSceneAdditive(string path)
    static void UnloadScene(string path)
    static bool IsSceneLoaded(string path)
    ```

    ```csharp
    private void OnTriggerEnter(Collider other)
    {
        if (!SceneManager.IsSceneLoaded("Assets/Scenes/Cave.mktscn"))
        {
            SceneManager.LoadSceneAdditive("Assets/Scenes/Cave.mktscn");
        }
    }

    private void OnTriggerExit(Collider other)
    {
        SceneManager.UnloadScene("Assets/Scenes/Cave.mktscn");
    }
    ```

=== "Lua"

    ```lua
    SceneManager.LoadSceneAdditive( path: string )
    SceneManager.UnloadScene( path: string )
    SceneManager.IsSceneLoaded( path: string ) -> boolean
    ```

    ```lua
    function CaveEntrance:OnTriggerEnter( other )
        if not SceneManager.IsSceneLoaded( "Assets/Scenes/Cave.mktscn" ) then
            SceneManager.LoadSceneAdditive( "Assets/Scenes/Cave.mktscn" )
        end
    end

    function CaveEntrance:OnTriggerExit( other )
        SceneManager.UnloadScene( "Assets/Scenes/Cave.mktscn" )
    end
    ```

=== "C++"

    ```cpp
    static auto LoadSceneAdditive( std::string_view path ) -> void;
    static auto UnloadScene( std::string_view path ) -> void;
    static auto IsSceneLoaded( std::string_view path ) -> bool;
    ```

    ```cpp
    auto CaveEntrance::OnTriggerEnter( const Collider & ) -> void {
        if ( !SceneManager::IsSceneLoaded( "Assets/Scenes/Cave.mktscn" ) ) {
            SceneManager::LoadSceneAdditive( "Assets/Scenes/Cave.mktscn" );
        }
    }

    auto CaveEntrance::OnTriggerExit( const Collider & ) -> void {
        SceneManager::UnloadScene( "Assets/Scenes/Cave.mktscn" );
    }
    ```

### ActiveScene

The path of the scene that is the level now. Passing it back to `LoadScene` starts the level again.

=== "C#"

    ```csharp
    static string ActiveScene { get; }
    ```

    ```csharp
    if (Input.GetKeyDown(Key.R))
    {
        SceneManager.LoadScene(SceneManager.ActiveScene, 0.3f);
    }
    ```

=== "Lua"

    ```lua
    SceneManager.ActiveScene: string  -- read-only
    ```

    ```lua
    if Input.GetKeyDown( Key.R ) then
        SceneManager.LoadScene( SceneManager.ActiveScene, 0.3 )
    end
    ```

=== "C++"

    ```cpp
    static auto GetActiveScene() -> std::string;
    ```

    ```cpp
    if ( Input::GetKeyDown( Key::eR ) ) {
        SceneManager::LoadScene( SceneManager::GetActiveScene(), 0.3f );
    }
    ```

### FadeOut, FadeIn and FadeAmount

`FadeOut` covers the whole screen with a colour within the given number of seconds, black if you do not name one, and `FadeIn` takes the colour away again. They lie above every canvas and do not care about the time scale, so they also work while the game is paused. `FadeAmount` is how far the screen is covered right now, from 0 to 1, and tells you when a fade has finished.

=== "C#"

    ```csharp
    static void FadeOut(float seconds, Color color = new Color(0, 0, 0, 1))
    static void FadeIn(float seconds)
    static float FadeAmount { get; }
    ```

    ```csharp
    // Fields: Bed is a Transform, Player is an Actor.
    private void OnMouseDown()
    {
        SceneManager.FadeOut(1, new Color(0.02f, 0.02f, 0.1f, 1));
    }

    private void Update()
    {
        if (SceneManager.FadeAmount >= 1)
        {
            Player.Transform.Position = Bed.Position;
            SceneManager.FadeIn(1);
        }
    }
    ```

=== "Lua"

    ```lua
    SceneManager.FadeOut( seconds: number, color: Color? )
    SceneManager.FadeIn( seconds: number )
    SceneManager.FadeAmount: number  -- read-only
    ```

    ```lua
    -- Fields: Bed is a Transform, Player is an Actor.
    function Sleep:OnMouseDown()
        SceneManager.FadeOut( 1, Color( 0.02, 0.02, 0.1, 1 ) )
    end

    function Sleep:Update()
        if SceneManager.FadeAmount >= 1 then
            self.Player.Transform.Position = self.Bed.Position
            SceneManager.FadeIn( 1 )
        end
    end
    ```

=== "C++"

    ```cpp
    static auto FadeOut( float seconds, const Color &color = Color{ 0.0f, 0.0f, 0.0f, 1.0f } ) -> void;
    static auto FadeIn( float seconds ) -> void;
    static auto GetFadeAmount() -> float;
    ```

    ```cpp
    // Fields: Bed is a Transform, Player is an Actor.
    auto Sleep::OnMouseDown() -> void {
        SceneManager::FadeOut( 1.0f, Color{ 0.02f, 0.02f, 0.1f, 1.0f } );
    }

    auto Sleep::Update() -> void {
        if ( SceneManager::GetFadeAmount() >= 1.0f ) {
            Player->GetTransform()->SetPosition( Bed->GetPosition() );
            SceneManager::FadeIn( 1.0f );
        }
    }
    ```

## Game

### InstanceActor and LevelActor

These are the two hidden actors that carry the [game classes](scripts.md#game-classes). `InstanceActor` holds the game instance and its subsystems and lives from the start of the game to its end. `LevelActor` holds the game mode, the game state and the world subsystems, and is made anew with every level. C# and C++ have shorter ways to the objects on them, but Lua uses these two. Outside of Play there is no `InstanceActor`.

=== "C#"

    ```csharp
    static Actor? InstanceActor { get; }
    static Actor? LevelActor { get; }
    ```

    ```csharp
    var game = Game.InstanceActor;
    var level = Game.LevelActor;

    if (game is not null && game.HasBehaviour("Score"))
    {
        var points = game.GetBehaviourFloat("Score", "Points");
        Debug.Log($"Points: {points}");
    }

    if (level is not null)
    {
        level.SetBehaviourEnabled("Rules", true);
    }
    ```

=== "Lua"

    ```lua
    Game.InstanceActor: Actor?  -- read-only
    Game.LevelActor: Actor?  -- read-only
    ```

    ```lua
    local game = Game.InstanceActor
    local level = Game.LevelActor

    if game ~= nil and game:HasBehaviour( "Score" ) then
        local points = game:GetBehaviourFloat( "Score", "Points" )
        Debug.Log( `Points: {points}` )
    end

    if level ~= nil then
        level:SetBehaviourEnabled( "Rules", true )
    end
    ```

=== "C++"

    ```cpp
    static auto GetInstanceActor() -> std::optional<Actor>;
    static auto GetLevelActor() -> std::optional<Actor>;
    ```

    ```cpp
    auto game{ Game::GetInstanceActor() };
    auto level{ Game::GetLevelActor() };

    if ( game && game->HasBehaviour( "Score" ) ) {
        const auto points{ game->GetBehaviourFloat( "Score", "Points" ) };
        Debug::Log( "Points: " + std::to_string( points ) );
    }

    if ( level ) {
        level->SetBehaviourEnabled( "Rules", true );
    }
    ```

## GameSettings

These are the settings of the player and not of the project, which means the things you find in the options menu of a game. A change takes effect at once, and `Save` keeps it for the next start. They are stored for each user of the computer and for each project. In the editor, the window, the vertical sync and the frame cap are remembered but not applied, so that your game cannot resize the editor.

### WindowMode, SetResolution, Width and Height

`WindowMode` chooses between a normal window, the full screen, and a window without a border that covers the screen, with the values of [WindowMode](enumerations.md#windowmode). `SetResolution` sets the size in pixels that the game has as a normal window, and `Width` and `Height` read that size.

=== "C#"

    ```csharp
    static WindowMode WindowMode { get; set; }
    static void SetResolution(int width, int height)
    static int Width { get; }
    static int Height { get; }
    ```

    ```csharp
    if (Input.GetKeyDown(Key.F11))
    {
        GameSettings.WindowMode = GameSettings.WindowMode == WindowMode.Windowed ? WindowMode.Borderless : WindowMode.Windowed;
        GameSettings.SetResolution(1600, 900);
        Debug.Log($"The window is {GameSettings.Width} by {GameSettings.Height}.");
    }
    ```

=== "Lua"

    ```lua
    GameSettings.WindowMode: WindowMode
    GameSettings.SetResolution( width: number, height: number )
    GameSettings.Width: number  -- read-only
    GameSettings.Height: number  -- read-only
    ```

    ```lua
    if Input.GetKeyDown( Key.F11 ) then
        GameSettings.WindowMode = if GameSettings.WindowMode == WindowMode.Windowed then WindowMode.Borderless else WindowMode.Windowed
        GameSettings.SetResolution( 1600, 900 )
        Debug.Log( `The window is {GameSettings.Width} by {GameSettings.Height}.` )
    end
    ```

=== "C++"

    ```cpp
    static auto GetWindowMode() -> WindowMode;
    static auto SetWindowMode( WindowMode value ) -> void;
    static auto SetResolution( std::int32_t width, std::int32_t height ) -> void;
    static auto GetWidth() -> std::int32_t;
    static auto GetHeight() -> std::int32_t;
    ```

    ```cpp
    if ( Input::GetKeyDown( Key::eF11 ) ) {
        GameSettings::SetWindowMode( GameSettings::GetWindowMode() == WindowMode::eWindowed ? WindowMode::eBorderless : WindowMode::eWindowed );
        GameSettings::SetResolution( 1600, 900 );
        Debug::Log( "The window is " + std::to_string( GameSettings::GetWidth() ) + " by " + std::to_string( GameSettings::GetHeight() ) + "." );
    }
    ```

### ResolutionCount, GetResolutionWidth and GetResolutionHeight

A list of window sizes that make sense on this computer, for a menu to offer. `ResolutionCount` is how many there are, and the two functions give the width and the height of one of them by its number, starting at zero.

=== "C#"

    ```csharp
    static int ResolutionCount { get; }
    static int GetResolutionWidth(int index)
    static int GetResolutionHeight(int index)
    ```

    ```csharp
    for (int i = 0; i < GameSettings.ResolutionCount; i++)
    {
        Debug.Log($"{i}: {GameSettings.GetResolutionWidth(i)} x {GameSettings.GetResolutionHeight(i)}");
    }
    ```

=== "Lua"

    ```lua
    GameSettings.ResolutionCount: number  -- read-only
    GameSettings.GetResolutionWidth( index: number ) -> number
    GameSettings.GetResolutionHeight( index: number ) -> number
    ```

    ```lua
    for i = 0, GameSettings.ResolutionCount - 1 do
        Debug.Log( `{i}: {GameSettings.GetResolutionWidth( i )} x {GameSettings.GetResolutionHeight( i )}` )
    end
    ```

=== "C++"

    ```cpp
    static auto GetResolutionCount() -> std::int32_t;
    static auto GetResolutionWidth( std::int32_t index ) -> std::int32_t;
    static auto GetResolutionHeight( std::int32_t index ) -> std::int32_t;
    ```

    ```cpp
    for ( int i{ 0 }; i < GameSettings::GetResolutionCount(); ++i ) {
        Debug::Log( std::to_string( i ) + ": " + std::to_string( GameSettings::GetResolutionWidth( i ) ) + " x " + std::to_string( GameSettings::GetResolutionHeight( i ) ) );
    }
    ```

### VSync and FrameCap

With `VSync` on, a new frame waits until the display is ready for it, which avoids torn pictures. `FrameCap` is the highest number of frames per second the game may reach, and 0 means there is no limit. A limit keeps a laptop cool and quiet.

=== "C#"

    ```csharp
    static bool VSync { get; set; }
    static int FrameCap { get; set; }
    ```

    ```csharp
    GameSettings.VSync = false;
    GameSettings.FrameCap = 120;
    ```

=== "Lua"

    ```lua
    GameSettings.VSync: boolean
    GameSettings.FrameCap: number
    ```

    ```lua
    GameSettings.VSync = false
    GameSettings.FrameCap = 120
    ```

=== "C++"

    ```cpp
    static auto GetVSync() -> bool;
    static auto SetVSync( bool value ) -> void;
    static auto GetFrameCap() -> std::int32_t;
    static auto SetFrameCap( std::int32_t value ) -> void;
    ```

    ```cpp
    GameSettings::SetVSync( false );
    GameSettings::SetFrameCap( 120 );
    ```

### QualityPreset

Sets all the quality values below in one go, to low, medium, high or ultra. When one of them is changed afterwards, the preset reads as `Custom`. A new game also starts with `Custom`, because it begins with the quality that the project was made with.

=== "C#"

    ```csharp
    static QualityPreset QualityPreset { get; set; }
    ```

    ```csharp
    if (GameSettings.QualityPreset == QualityPreset.Custom)
    {
        GameSettings.QualityPreset = QualityPreset.High;
    }
    ```

=== "Lua"

    ```lua
    GameSettings.QualityPreset: QualityPreset
    ```

    ```lua
    if GameSettings.QualityPreset == QualityPreset.Custom then
        GameSettings.QualityPreset = QualityPreset.High
    end
    ```

=== "C++"

    ```cpp
    static auto GetQualityPreset() -> QualityPreset;
    static auto SetQualityPreset( QualityPreset value ) -> void;
    ```

    ```cpp
    if ( GameSettings::GetQualityPreset() == QualityPreset::eCustom ) {
        GameSettings::SetQualityPreset( QualityPreset::eHigh );
    }
    ```

### Shadows, ShadowQuality, RayTracedShadows and IsRayTracingSupported

`Shadows` is whether the sun casts shadows at all, and `ShadowQuality` how fine they are. `RayTracedShadows` computes them by tracing rays, which looks better and costs more, and only works on a graphics card that can do it. `IsRayTracingSupported` tells you whether this one can, so that the menu can leave the option out.

=== "C#"

    ```csharp
    static bool Shadows { get; set; }
    static ShadowQuality ShadowQuality { get; set; }
    static bool RayTracedShadows { get; set; }
    static bool IsRayTracingSupported { get; }
    ```

    ```csharp
    GameSettings.Shadows = true;
    GameSettings.ShadowQuality = ShadowQuality.High;

    if (GameSettings.IsRayTracingSupported)
    {
        GameSettings.RayTracedShadows = true;
    }
    ```

=== "Lua"

    ```lua
    GameSettings.Shadows: boolean
    GameSettings.ShadowQuality: ShadowQuality
    GameSettings.RayTracedShadows: boolean
    GameSettings.IsRayTracingSupported: boolean  -- read-only
    ```

    ```lua
    GameSettings.Shadows = true
    GameSettings.ShadowQuality = ShadowQuality.High

    if GameSettings.IsRayTracingSupported then
        GameSettings.RayTracedShadows = true
    end
    ```

=== "C++"

    ```cpp
    static auto GetShadows() -> bool;
    static auto SetShadows( bool value ) -> void;
    static auto GetShadowQuality() -> ShadowQuality;
    static auto SetShadowQuality( ShadowQuality value ) -> void;
    static auto GetRayTracedShadows() -> bool;
    static auto SetRayTracedShadows( bool value ) -> void;
    static auto GetIsRayTracingSupported() -> bool;
    ```

    ```cpp
    GameSettings::SetShadows( true );
    GameSettings::SetShadowQuality( ShadowQuality::eHigh );

    if ( GameSettings::GetIsRayTracingSupported() ) {
        GameSettings::SetRayTracedShadows( true );
    }
    ```

### AmbientOcclusion, Bloom, AntiAliasing and RenderResolution

`AmbientOcclusion` darkens corners and creases, and `Bloom` makes bright areas glow into their surroundings. `AntiAliasing` smooths the edges of things, with more samples looking better and costing more. `RenderResolution` is the size the picture is computed at before it is scaled to the window, and lowering it is the setting that helps a slow graphics card the most.

=== "C#"

    ```csharp
    static bool AmbientOcclusion { get; set; }
    static bool Bloom { get; set; }
    static AntiAliasing AntiAliasing { get; set; }
    static RenderResolution RenderResolution { get; set; }
    ```

    ```csharp
    // Something for a slow computer.
    GameSettings.AmbientOcclusion = false;
    GameSettings.Bloom = false;
    GameSettings.AntiAliasing = AntiAliasing.Off;
    GameSettings.RenderResolution = RenderResolution.Resolution720p;
    ```

=== "Lua"

    ```lua
    GameSettings.AmbientOcclusion: boolean
    GameSettings.Bloom: boolean
    GameSettings.AntiAliasing: AntiAliasing
    GameSettings.RenderResolution: RenderResolution
    ```

    ```lua
    -- Something for a slow computer.
    GameSettings.AmbientOcclusion = false
    GameSettings.Bloom = false
    GameSettings.AntiAliasing = AntiAliasing.Off
    GameSettings.RenderResolution = RenderResolution.Resolution720p
    ```

=== "C++"

    ```cpp
    static auto GetAmbientOcclusion() -> bool;
    static auto SetAmbientOcclusion( bool value ) -> void;
    static auto GetBloom() -> bool;
    static auto SetBloom( bool value ) -> void;
    static auto GetAntiAliasing() -> AntiAliasing;
    static auto SetAntiAliasing( AntiAliasing value ) -> void;
    static auto GetRenderResolution() -> RenderResolution;
    static auto SetRenderResolution( RenderResolution value ) -> void;
    ```

    ```cpp
    // Something for a slow computer.
    GameSettings::SetAmbientOcclusion( false );
    GameSettings::SetBloom( false );
    GameSettings::SetAntiAliasing( AntiAliasing::eOff );
    GameSettings::SetRenderResolution( RenderResolution::eResolution720p );
    ```

### MasterVolume, GetVolume and SetVolume

`MasterVolume` is the loudness of everything, from 0 to 1. A menu usually has more sliders than that, for music and for effects, and for those you can keep volumes under any name. `SetVolume` stores one and `GetVolume` reads it, giving 1 for a name that was never set. These are only kept for you, so multiply them into the volume of your audio sources yourself.

=== "C#"

    ```csharp
    static float MasterVolume { get; set; }
    static float GetVolume(string name)
    static void SetVolume(string name, float value)
    ```

    ```csharp
    // Fields: Music is an AudioSource.
    GameSettings.MasterVolume = 0.8f;
    GameSettings.SetVolume("Music", 0.5f);
    Music.Volume = GameSettings.GetVolume("Music");
    ```

=== "Lua"

    ```lua
    GameSettings.MasterVolume: number
    GameSettings.GetVolume( name: string ) -> number
    GameSettings.SetVolume( name: string, value: number )
    ```

    ```lua
    -- Fields: Music is an AudioSource.
    GameSettings.MasterVolume = 0.8
    GameSettings.SetVolume( "Music", 0.5 )
    self.Music.Volume = GameSettings.GetVolume( "Music" )
    ```

=== "C++"

    ```cpp
    static auto GetMasterVolume() -> float;
    static auto SetMasterVolume( float value ) -> void;
    static auto GetVolume( std::string_view name ) -> float;
    static auto SetVolume( std::string_view name, float value ) -> void;
    ```

    ```cpp
    // Fields: Music is an AudioSource.
    GameSettings::SetMasterVolume( 0.8f );
    GameSettings::SetVolume( "Music", 0.5f );
    Music->SetVolume( GameSettings::GetVolume( "Music" ) );
    ```

### Save, Load and ResetToDefaults

`Save` writes the settings to the user's file and is false when that did not work. `Load` reads the file again and applies it, which throws away changes that were not saved and is what a Cancel button should do. `ResetToDefaults` puts everything back to how it was in the beginning. That is not saved until you call `Save`.

=== "C#"

    ```csharp
    static bool Save()
    static void Load()
    static void ResetToDefaults()
    ```

    ```csharp
    // Fields: Menu is a Canvas.
    if (Menu.WasClicked("Apply") && !GameSettings.Save())
    {
        Debug.LogWarning("The settings could not be saved.");
    }

    if (Menu.WasClicked("Cancel"))
    {
        GameSettings.Load();
    }

    if (Menu.WasClicked("Defaults"))
    {
        GameSettings.ResetToDefaults();
    }
    ```

=== "Lua"

    ```lua
    GameSettings.Save() -> boolean
    GameSettings.Load()
    GameSettings.ResetToDefaults()
    ```

    ```lua
    -- Fields: Menu is a Canvas.
    if self.Menu:WasClicked( "Apply" ) and not GameSettings.Save() then
        Debug.LogWarning( "The settings could not be saved." )
    end

    if self.Menu:WasClicked( "Cancel" ) then
        GameSettings.Load()
    end

    if self.Menu:WasClicked( "Defaults" ) then
        GameSettings.ResetToDefaults()
    end
    ```

=== "C++"

    ```cpp
    static auto Save() -> bool;
    static auto Load() -> void;
    static auto ResetToDefaults() -> void;
    ```

    ```cpp
    // Fields: Menu is a Canvas.
    if ( Menu->WasClicked( "Apply" ) && !GameSettings::Save() ) {
        Debug::LogWarning( "The settings could not be saved." );
    }

    if ( Menu->WasClicked( "Cancel" ) ) {
        GameSettings::Load();
    }

    if ( Menu->WasClicked( "Defaults" ) ) {
        GameSettings::ResetToDefaults();
    }
    ```
