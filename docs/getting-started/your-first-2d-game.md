# Your first 2D game

In this tutorial you will make a small platform game from an empty project. A round green alien runs and jumps through two levels, picks up coins, avoids spikes, flattens slimes by landing on them, and finishes a level by reaching a flag. There are three lives, a pause menu, a game over screen, a main menu, sounds, and at the end a folder you can give to someone else to play. Nothing here is a throwaway exercise: every piece is something you will do again in your next game, and the finished project is a good one to keep changing.

You do not need to have used Mikoto before. It helps if you have written a little code in some language, but each script is given in full and explained. The page is long, because it takes the time to say why each step is done, so treat it as an afternoon's work. The game can be played from the moment the player moves, which is about a third of the way through, and every part after that adds one thing you can try straight away.

![The finished game running: the player, some coins, a slime, and the coin and life counters](../images/your-first-2d-game/01-finished-game.png)

Every script is shown in C#, Lua and C++. The three languages use the same engine functions, so choose the one you like and stay with it for the whole tutorial. **Do not mix them in this project**, because the scripts here call each other, and a script can only call another one written in the same language. If you have no preference, Lua needs nothing installed and reloads as soon as you save. C# needs the [.NET 10 SDK](https://dotnet.microsoft.com/download), and C++ needs CMake and a C++ compiler, which you already have if you built the engine yourself.

## Get the art and the sounds

All the pictures and sounds come from the **New Platformer Pack** by [Kenney](https://kenney.nl), who makes game assets and gives them away. Open the [New Platformer Pack page](https://kenney.nl/assets/new-platformer-pack), press **Download**, and unzip the file somewhere you can find it. The pack is released under [Creative Commons CC0](https://creativecommons.org/publicdomain/zero/1.0/), which means you can use it in any project, including one you sell, without asking and without giving credit. Kenney lives from donations and bundles, so a mention in your credits is still a kind thing to do.

![The New Platformer Pack page on kenney.nl with the Download button](../images/your-first-2d-game/02-kenney-download.png)

Inside the unzipped folder, look at `Spritesheets`. A *sprite sheet* is one big image that holds many small pictures, and beside each sheet there is an `.xml` file with the same name that lists where every small picture is and what it is called. Mikoto reads that `.xml` file directly, so you never have to cut the image up yourself. You will ask for a picture by its name, such as `coin_gold`, and the engine finds it. The pack has each sheet in two sizes. This tutorial uses the ones that end in `-default`.

The sounds need one small step. Kenney's sounds are `.ogg` files, and Mikoto plays `.wav`, `.mp3` and `.flac`, so they have to be converted. If you have the Mikoto source, this is already done: the folder `Mikoto-Editor/Resources/Demos/Kenney_Platformer_2D/Assets/Audio` holds the same sounds as `.wav` files, and you can copy them from there. Otherwise open each file in a sound editor such as [Audacity](https://www.audacityteam.org) and export it as WAV. If you have [FFmpeg](https://ffmpeg.org), you can convert the whole folder at once by opening PowerShell in the pack's `Sounds` folder and running this:

```powershell
Get-ChildItem *.ogg | ForEach-Object { ffmpeg -i $_.FullName "$($_.BaseName).wav" }
```

Keep the names as they are. The game uses `sfx_jump`, `sfx_coin`, `sfx_hurt`, `sfx_bump`, `sfx_magic` and `sfx_select`, and you can leave the others out.

## Create the project

Start the editor and choose **File > New Project**. Give the project a name, for example `MyPlatformer`, and pick the folder it should be created in. Under **Starting template**, choose **Sunlit cube**. Both templates are made for 3D games, and this is the one with the least in it to clear away. Under **Asset options**, leave **Compress starter scene** off, so that your scene files end in `.mktscn` and match the names in this tutorial. Then press **Create project**.

![The New Project window with the Sunlit cube template chosen](../images/your-first-2d-game/03-new-project.png)

The editor opens the new project with a cube on a grey floor. Take a moment to find four panels, because you will move between them all the time. The **Hierarchy** lists everything in the scene. Each thing in it is called an *actor*. The **Inspector** shows the actor you have selected, and it is where you give an actor its abilities, which are called *components*: a picture, a shape to collide with, a script. The **Explorer** shows the files of your project. The large view in the middle is the scene itself, and it is also where the game runs when you press **Play**. If one of these panels is missing, you can open it from **Window > Panels**.

![The editor after creating the project, with the Hierarchy, the scene view, the Inspector and the Explorer visible](../images/your-first-2d-game/04-editor-overview.png)

Now bring in the files. In the Explorer, press **Browse** to open the current folder in Windows, and go to your project's `Assets` folder. Create a folder called `Kenney` in it and copy the pack's `Spritesheets` folder into that. Then create a folder called `Audio` in `Assets` and copy the `.wav` files into it. Back in the editor, press **Refresh** in the Explorer. You should now have `Assets/Kenney/Spritesheets` with the sheets and their `.xml` files, and `Assets/Audio` with the sounds. The folder names matter, because the scripts later look for the sounds in `Assets/Audio`.

![The Explorer showing the Kenney and Audio folders inside Assets](../images/your-first-2d-game/05-explorer-assets.png)

## Turn the scene into a 2D scene

A scene in Mikoto is always a 3D space, and a 2D game is one where everything sits on the same flat sheet in that space and the camera looks straight at it. X goes right, Y goes up, and Z points towards the camera. You will put everything at Z = 0 and only think about X and Y. One unit is one metre, and in this game one tile of the level is one unit wide, which makes positions easy to read: an actor at X = 5 stands on the sixth tile.

First clear the starter scene. Click any actor in the Hierarchy, press ++ctrl+a++ to select them all, and press ++delete++. The view goes empty, which is what you want.

Next, tell the scene to use 2D physics. Open **Physics > Simulation Settings** from the menu bar. Set **Dimension** to **2D** and **Engine** to **Box2D**. This choice is saved with the scene, and it decides which colliders work: 2D colliders only do something in a 2D scene. Leave **Gravity of** on **Earth** and close the window.

![The Simulation Settings window with Dimension set to 2D and Engine set to Box2D](../images/your-first-2d-game/06-simulation-settings.png)

The scene needs a camera. Right-click an empty part of the Hierarchy and choose **Camera**. With the new actor selected, look at its Transform in the Inspector and set **Translation** to `10, 5.5, 10` and **Rotation** to `0, 0, 0`. The camera now stands ten metres in front of the sheet and looks straight at it. In the Camera component, set **Projection Type** to **Orthographic**. An orthographic camera has no perspective, so a thing keeps its size however far away it is, and that is what makes a game look flat. Set **View height** to `11`, which means the screen shows eleven tiles from bottom to top. Turn **Main camera** on, since the game is seen through the main camera. Finally set **Clear flags** to **Clear color** and pick a light blue. The background will cover it, but it is nicer than black if a gap ever shows.

![The camera selected, with its position, Orthographic projection, View height 11 and Main camera on](../images/your-first-2d-game/07-camera.png)

The view you work in has a camera of its own, separate from the one you just made, and it is still looking down at an angle. In the corner of the scene view there is a small set of coloured arms for the X, Y and Z axes. Click the **Z** arm to look at the scene from the front, then switch the view from **Perspective** to **Orthographic** in the toolbar above it. This only changes how you see the scene while editing. If you ever get lost in the view, click **Z** again.

![The scene view from the front, with the axis arms and the Orthographic button pointed out](../images/your-first-2d-game/08-front-view.png)

Save now, before going further. Choose **File > Save Scene As...**, go to your project's `Assets/Scenes` folder, and call the scene `Level 1.mktscn`. From here on ++ctrl+s++ saves it.

## Build the level

You could make a level by placing one sprite for every piece of ground, but it would take hundreds of actors. A **tile map** is made for this. It is one actor that draws a whole grid of pictures, and you describe the grid with text: each character stands for one tile, and each line is one row. The list that says which character means which picture is called the *legend*.

Start with the sky, because it is the simplest tile map there is. Right-click the Hierarchy, choose **Create empty**, press ++f2++ and rename the actor to `Background`. Set its **Translation** to `-4, -2, -1`, which puts it slightly behind everything else. In the Inspector press **Add component**, and choose **Rendering > Tilemap**. The search box at the top of that menu is a quick way to find any component by typing a part of its name.

The first field of the tile map is **Source**, the path of the sheet to use. In the Explorer, open `Assets/Kenney/Spritesheets`, right-click `spritesheet-backgrounds-default.xml` and choose **Copy path**. Click into **Source**, paste the path, and press ++enter++. The field only takes the path when you press ++enter++, so do not skip that. Be careful to pick the `.xml` file and not the `.png` beside it: the image alone does not know where its pictures begin and end. Set **Cell size** to `8`, because each background picture should cover eight metres, and set **Sorting order** to `-100`. Sprites and tile maps are drawn in sorting order, from the lowest number to the highest, so a very low number stays behind everything.

Then fill in the two text boxes. **Legend** has one line for each symbol: the character, the name of the picture, and the word `solid` or `decor`. Solid tiles can be stood on, and decor tiles are only there to look at. **Rows** is the grid itself, with the top row first.

```text title="Legend"
c background_clouds decor
h background_color_hills decor
```

```text title="Rows"
ccccccccc
hhhhhhhhh
```

![The Background actor with the tile map's Source, Cell size, Sorting order, Legend and Rows filled in](../images/your-first-2d-game/09-background.png)

The ground works the same way, only with more symbols. Create another empty actor, name it `Ground`, and leave it at `0, 0, 0`. Add a **Tilemap** to it, and set its **Source** to `spritesheet-tiles-default.xml` in the same way as before. Leave **Cell size** at `1` and **Sorting order** at `0`. The bottom left corner of the grid sits where the actor is, so with the actor at zero, the column and row of a tile are also its position in the world.

```text title="Legend"
G terrain_grass_block_top solid
D terrain_grass_block_center solid
L terrain_grass_block_top_left solid
R terrain_grass_block_top_right solid
W terrain_grass_block_left solid
E terrain_grass_block_right solid
l terrain_grass_horizontal_left solid
m terrain_grass_horizontal_middle solid
r terrain_grass_horizontal_right solid
< terrain_grass_cloud_left solid
= terrain_grass_cloud_middle solid
> terrain_grass_cloud_right solid
X bricks_brown solid
C block_planks solid
b bush decor
g grass decor
s sign_right decor
f fence decor
x sign_exit decor
```

```text title="Rows"
                                                            
                                                            
                                                            
                                                            
                                       lmmr                 
         lmr                   lmmr                         
                            X                               
    s  g      b       g    XX       b       g   ff       x  
LGGGGGGGGGGGGGGGGR   LGGGGGGGGGGGGGGGGR    LGGGGGGGGGGGGGGGR
WDDDDDDDDDDDDDDDDE   WDDDDDDDDDDDDDDDDE    WDDDDDDDDDDDDDDDE
```

Copy the rows with the button at the corner of the box rather than by hand, because the spaces count: a space is an empty cell, and one space too few moves everything after it to the left. If you look at the text for a moment you can already see the level in it. The two lowest lines are three pieces of ground with gaps between them, the line above holds the plants, signs and bricks that stand on the ground, and the short pieces higher up are floating platforms. The cloud symbols are not used yet, but they will be in the second level.

![The Ground actor with its Legend and Rows, and the level visible in the scene view](../images/your-first-2d-game/10-ground.png)

At this point the ground is only a picture, and the player would fall through it. With `Ground` still selected, press **Add component** and choose **Physics > TilemapCollider2D**. It has nothing to set up. It reads the tile map, makes every tile marked `solid` something you can stand on, and follows along when you change the rows later. That is the reason for the word at the end of each legend line.

The level also needs invisible walls, so that the player cannot run out at the ends. Create an empty actor called `Left wall`, set its **Translation** to `-0.5, 15, 0`, add **Physics > BoxCollider2D**, and set the collider's **Size** to `1, 30`. Press ++ctrl+d++ to duplicate it, rename the copy to `Right wall`, and move it to `60.5, 15, 0`. A collider on an actor without a rigid body never moves, which is exactly what a wall should do.

This is the layout you are building, with everything you will add in the next parts already in place. The numbers along the bottom are X positions, and they will help you place things.

![A drawing of the finished first level, with X positions along the bottom](../images/your-first-2d-game/layout-level-1.png)

## Write the script that keeps the score

Before the player there is one script to write that belongs to no actor at all. Coins and lives have to be remembered while the player moves from one level to the next, but loading a scene throws the old scene away, along with every actor and script in it. Mikoto has a kind of script for this, called a **game instance subsystem**. The engine creates one of each when you press Play, keeps it until you stop, and does not touch it when scenes change. You do not add it to an actor and there is no setting to switch on. It is enough that the script exists.

To create a script, press **Add** in the Explorer, open **Script**, and choose your language: **Native (C++)**, **C# script** or **Lua script**. Call this one `PlatformerGame`. The editor puts it in the right folder by itself, which is `Assets/Scripts/CSharp`, `Assets/Scripts/Lua` or `Assets/Scripts/Cpp`. The name of the file must be the same as the name of the class inside it. For C++ you get two files, a header ending in `.hh` and a source file ending in `.cpp`. Open the script from the Explorer, delete what the template put there, and replace it with this:

![The Explorer's Add menu open at Script, showing the three languages](../images/your-first-2d-game/11-create-script.png)

=== "C#"

    ```csharp title="PlatformerGame.cs"
    using Mikoto;

    /// <summary>Coins, lives and level changes. One exists from Play to Stop, across every scene.</summary>
    public sealed class PlatformerGame : GameInstanceSubsystem
    {
        private const int StartLives = 3;
        private const float FadeSeconds = 0.4f;

        private int _coinsAtLevelStart;

        public int Coins { get; private set; }
        public int Lives { get; private set; } = StartLives;
        public bool LevelFinished { get; private set; }

        public void NewGame(string firstLevel)
        {
            Coins = 0;
            Lives = StartLives;
            LoadLevel(firstLevel);
        }

        public void LoadLevel(string scene)
        {
            _coinsAtLevelStart = Coins;
            LevelFinished = false;
            SceneManager.LoadScene(scene, FadeSeconds);
        }

        public void RetryLevel()
        {
            Coins = _coinsAtLevelStart;
            Lives = StartLives;
            LoadLevel(SceneManager.ActiveScene);
        }

        public void AddCoins(int amount) => Coins += amount;

        public void LoseLife() => Lives = Math.Max(0, Lives - 1);

        public void FinishLevel() => LevelFinished = true;

        /// <summary>Plays Assets/Audio/&lt;name&gt;.wav on the scene's Sounds actor.</summary>
        public void PlaySound(string name)
        {
            Actor.Find("Sounds")?.GetComponent<AudioSource>()?.PlayClip($"Assets/Audio/{name}.wav");
        }
    }
    ```

=== "Lua"

    ```lua title="PlatformerGame.lua"
    -- Coins, lives and level changes. One exists from Play to Stop, across every scene.
    local START_LIVES = 3
    local FADE_SECONDS = 0.4

    local PlatformerGame = {
        Kind = "GameInstanceSubsystem",
    }

    function PlatformerGame:Awake()
        self.Coins = 0
        self.Lives = START_LIVES
        self.LevelFinished = false
        self.coinsAtLevelStart = 0
    end

    function PlatformerGame:NewGame( firstLevel )
        self.Coins = 0
        self.Lives = START_LIVES
        self:LoadLevel( firstLevel )
    end

    function PlatformerGame:LoadLevel( scene )
        self.coinsAtLevelStart = self.Coins
        self.LevelFinished = false
        SceneManager.LoadScene( scene, FADE_SECONDS )
    end

    function PlatformerGame:RetryLevel()
        self.Coins = self.coinsAtLevelStart
        self.Lives = START_LIVES
        self:LoadLevel( SceneManager.ActiveScene )
    end

    function PlatformerGame:AddCoins( amount )
        self.Coins += amount
    end

    function PlatformerGame:LoseLife()
        self.Lives = math.max( 0, self.Lives - 1 )
    end

    function PlatformerGame:FinishLevel()
        self.LevelFinished = true
    end

    -- Plays Assets/Audio/<name>.wav on the scene's Sounds actor.
    function PlatformerGame:PlaySound( name )
        local sounds = Actor.Find( "Sounds" )

        if sounds then
            sounds:GetComponent( "AudioSource" ):PlayClip( "Assets/Audio/" .. name .. ".wav" )
        end
    end

    return PlatformerGame
    ```

=== "C++"

    ```cpp title="PlatformerGame.hh"
    #ifndef PLATFORMERGAME_HH
    #define PLATFORMERGAME_HH

    #include <string>

    #include <MikotoScript.hh>

    // Coins, lives and level changes. One exists from Play to Stop, across every scene.
    MKT_CLASS()
    class PlatformerGame final : public mikoto::script::GameInstanceSubsystem {
        MKT_GENERATED_BODY()

    public:
        auto NewGame( const std::string &firstLevel ) -> void;
        auto LoadLevel( const std::string &scene ) -> void;
        auto RetryLevel() -> void;

        auto AddCoins( int amount ) -> void;
        auto LoseLife() -> void;
        auto FinishLevel() -> void;

        // Plays Assets/Audio/<name>.wav on the scene's Sounds actor.
        auto PlaySound( const std::string &name ) -> void;

        auto GetCoins() const -> int { return mCoins; }
        auto GetLives() const -> int { return mLives; }
        auto IsLevelFinished() const -> bool { return mLevelFinished; }

    private:
        static constexpr int kStartLives{ 3 };

        int mCoins{};
        int mCoinsAtLevelStart{};
        int mLives{ kStartLives };
        bool mLevelFinished{};
    };

    #endif// PLATFORMERGAME_HH
    ```

    ```cpp title="PlatformerGame.cpp"
    #include "PlatformerGame.hh"

    #include <algorithm>

    using namespace mikoto::script;

    static constexpr float kFadeSeconds{ 0.4f };

    auto PlatformerGame::NewGame( const std::string &firstLevel ) -> void {
        mCoins = 0;
        mLives = kStartLives;
        LoadLevel( firstLevel );
    }

    auto PlatformerGame::LoadLevel( const std::string &scene ) -> void {
        mCoinsAtLevelStart = mCoins;
        mLevelFinished = false;
        SceneManager::LoadScene( scene, kFadeSeconds );
    }

    auto PlatformerGame::RetryLevel() -> void {
        mCoins = mCoinsAtLevelStart;
        mLives = kStartLives;
        LoadLevel( SceneManager::GetActiveScene() );
    }

    auto PlatformerGame::AddCoins( int amount ) -> void {
        mCoins += amount;
    }

    auto PlatformerGame::LoseLife() -> void {
        mLives = std::max( 0, mLives - 1 );
    }

    auto PlatformerGame::FinishLevel() -> void {
        mLevelFinished = true;
    }

    auto PlatformerGame::PlaySound( const std::string &name ) -> void {
        if ( const auto sounds{ Actor::Find( "Sounds" ) } ) {
            if ( auto source{ sounds->GetComponent<AudioSource>() } ) {
                source->PlayClip( "Assets/Audio/" + name + ".wav" );
            }
        }
    }
    ```

Read through it once from the top. The script remembers three things: how many coins have been collected, how many lives are left, and whether the player has reached the flag. Everything else in the game changes those through small functions such as `AddCoins` and `LoseLife`, and no other script keeps a count of its own. That is worth copying in your own games, because when the number on the screen is wrong there is only one place to look.

`LoadLevel` is what moves the game on. `SceneManager.LoadScene` takes the path of a scene inside the project and the number of seconds the screen should take to fade out and in again. The coins you had when the level began are stored first, so that `RetryLevel` can give you back exactly that number after a game over, instead of letting you collect the same coins again and again.

`PlaySound` looks for an actor called `Sounds` and plays a file on it. You have not made that actor yet, and that is fine: until you do, nothing is found and the function does nothing.

If you work in C# or C++, the editor builds your scripts in the background each time you save. **Graphics > Compiler Status (C# / Shaders)** shows whether the build worked, and if it did not, which line the mistake is on. Lua scripts are not built, but the same window shows mistakes it finds in them.

## Make the player

Create an empty actor, name it `Player`, and set its **Translation** to `2.5, 2.05, 0`. The top of the ground is at Y = 2, so this puts the player just above it.

Add **Rendering > Sprite renderer**. This component draws one picture from a sheet, and can also play animations. Set its **Source** to `spritesheet-characters-default.xml`, with **Copy path** and ++enter++ as before, and choose `character_green_idle` as the **Frame**. The alien appears, a little too big. **Pixels per unit** says how many pixels of the picture make one metre. The picture is 128 pixels tall, so at `80` the character becomes 1.6 metres, which looks right beside tiles of one metre. Set **Pivot** to `0.5, 0`. The pivot is the point of the picture that sits at the actor's position, and this one is the middle of the bottom edge, so the player's position is where its feet are. That makes everything about standing and landing easier to think about. Set **Sorting order** to `10`, so the player is drawn in front of the level.

Below that is the box for **Animations**. Like the tile map, it uses text, with one line for each animation: a name, how many pictures to show per second, `loop` or `once`, and then the pictures in order. Type these three lines, and set **Default animation** to `idle`.

```text title="Animations"
idle 1 loop character_green_idle
walk 10 loop character_green_walk_a character_green_walk_b
jump 1 loop character_green_jump
```

![The Player's sprite renderer with its frame, pixels per unit, pivot and animations](../images/your-first-2d-game/12-player-sprite.png)

For the player to fall, land and be stopped by walls, it needs a body and a shape. Add **Physics > Rigid body**. Set **Body Type** to **Dynamic**, which means the physics engine moves it, and turn **Freeze rotation** on, or the alien will topple over the first time it touches an edge. Set **Friction** to `0`. This sounds odd for something that has to walk, but the script sets the player's speed directly and does not need friction, while with friction the player would stick to the side of a platform whenever you push against it in the air.

Then add **Physics > CapsuleCollider2D**, set its **Size** to `0.7, 1.15` and its **Offset** to `0, 0.6`. The offset moves the shape up, because the actor's position is at the feet and the shape should cover the body. A capsule is a good shape for a character, since its round bottom slides over the small corners that a box would catch on. It is a bit narrower than the picture on purpose. Players feel cheated when something hits them that did not seem to touch them, and nobody complains about the opposite. To see the shape, turn on **Physics > Show Physics Debug** and **Collider Wireframes**.

![The Player's rigid body and capsule collider, with the collider outline visible in the scene view](../images/your-first-2d-game/13-player-physics.png)

Now give it a script. Create one called `Player`:

=== "C#"

    ```csharp title="Player.cs"
    using Mikoto;

    [RequireComponent(typeof(Rigidbody))]
    public sealed class Player : Behaviour
    {
        [Tooltip("Metres per second.")]
        public float RunSpeed = 7.0f;

        [Tooltip("Upward speed at the start of a jump.")]
        public float JumpSpeed = 12.0f;

        [Tooltip("Upward speed after landing on an enemy.")]
        public float BounceSpeed = 9.0f;

        [Tooltip("Falling below this height costs a life.")]
        public float FallLimit = -6.0f;

        private const float JumpCut = 0.45f;
        private const float CoyoteSeconds = 0.1f;
        private const float SafeSeconds = 1.5f;

        private Rigidbody _body = null!;
        private SpriteRenderer _sprite = null!;
        private Vector3 _spawn;
        private float _sinceGround = CoyoteSeconds;
        private float _safeTime;

        private static PlatformerGame? Game => GameInstance.GetSubsystem<PlatformerGame>();

        private void Start()
        {
            _body = GetComponent<Rigidbody>()!;
            _sprite = GetComponent<SpriteRenderer>()!;
            _spawn = Transform.Position;
        }

        private void Update()
        {
            // A menu stops the clock; the player waits with it.
            if (Time.TimeScale == 0.0f)
            {
                return;
            }

            bool grounded = Probe(-0.28f) || Probe(0.0f) || Probe(0.28f);
            _sinceGround = grounded ? 0.0f : _sinceGround + Time.DeltaTime;

            float input = Input.GetAxis("Horizontal");
            Vector3 velocity = _body.Velocity;
            velocity.X = input * RunSpeed;

            if (Input.GetActionDown("Jump") && _sinceGround < CoyoteSeconds)
            {
                velocity.Y = JumpSpeed;
                _sinceGround = CoyoteSeconds;
                Game?.PlaySound("sfx_jump");
            }

            // Letting go of the button early makes a small jump.
            if (Input.GetActionUp("Jump") && velocity.Y > 0.0f)
            {
                velocity.Y *= JumpCut;
            }

            _body.Velocity = velocity;

            if (input != 0.0f)
            {
                _sprite.FlipX = input < 0.0f;
            }

            _sprite.Play(!grounded ? "jump" : input != 0.0f ? "walk" : "idle");

            // Blink while safe.
            _safeTime = MathF.Max(0.0f, _safeTime - Time.DeltaTime);
            bool faded = _safeTime > 0.0f && (int)(_safeTime * 10.0f) % 2 == 0;
            _sprite.Color = new Color(1.0f, 1.0f, 1.0f, faded ? 0.4f : 1.0f);

            if (Transform.Position.Y < FallLimit)
            {
                Die();
            }
        }

        /// <summary>Called by enemies and spikes.</summary>
        public void Hurt()
        {
            if (_safeTime <= 0.0f)
            {
                Die();
            }
        }

        /// <summary>Called by an enemy the player landed on.</summary>
        public void Bounce()
        {
            Vector3 velocity = _body.Velocity;
            velocity.Y = BounceSpeed;
            _body.Velocity = velocity;
        }

        private void Die()
        {
            Game?.LoseLife();
            Game?.PlaySound("sfx_hurt");
            _safeTime = SafeSeconds;
            _body.Velocity = Vector3.Zero;
            Transform.Position = _spawn;
        }

        // A short ray down from just above the feet. Only things that never move count as ground.
        private bool Probe(float x)
        {
            Vector3 origin = Transform.Position + new Vector3(x, 0.1f, 0.0f);
            return Physics.RaycastStatic(origin, Vector3.Down, out _, 0.22f);
        }
    }
    ```

=== "Lua"

    ```lua title="Player.lua"
    local JUMP_CUT = 0.45
    local COYOTE_SECONDS = 0.1
    local SAFE_SECONDS = 1.5

    local Player = {
        RequireComponent = { "Rigidbody" },
        Properties = {
            RunSpeed = { Default = 7, Tooltip = "Metres per second.", Order = 1 },
            JumpSpeed = { Default = 12, Tooltip = "Upward speed at the start of a jump.", Order = 2 },
            BounceSpeed = { Default = 9, Tooltip = "Upward speed after landing on an enemy.", Order = 3 },
            FallLimit = { Default = -6, Tooltip = "Falling below this height costs a life.", Order = 4 },
        },
    }

    function Player:Start()
        self.game = Game.InstanceActor:GetBehaviour( "PlatformerGame" )
        self.body = self.Actor:GetComponent( "Rigidbody" )
        self.sprite = self.Actor:GetComponent( "SpriteRenderer" )
        self.spawn = self.Transform.Position
        self.sinceGround = COYOTE_SECONDS
        self.safeTime = 0
    end

    function Player:Update()
        -- A menu stops the clock; the player waits with it.
        if Time.TimeScale == 0 then
            return
        end

        local grounded = self:Probe( -0.28 ) or self:Probe( 0 ) or self:Probe( 0.28 )
        self.sinceGround = if grounded then 0 else self.sinceGround + Time.DeltaTime

        local input = Input.GetAxis( "Horizontal" )
        local up = self.body.Velocity.Y

        if Input.GetActionDown( "Jump" ) and self.sinceGround < COYOTE_SECONDS then
            up = self.JumpSpeed
            self.sinceGround = COYOTE_SECONDS
            self.game:PlaySound( "sfx_jump" )
        end

        -- Letting go of the button early makes a small jump.
        if Input.GetActionUp( "Jump" ) and up > 0 then
            up *= JUMP_CUT
        end

        self.body.Velocity = Vector3( input * self.RunSpeed, up, 0 )

        if input ~= 0 then
            self.sprite.FlipX = input < 0
        end

        self.sprite:Play( if not grounded then "jump" elseif input ~= 0 then "walk" else "idle" )

        -- Blink while safe.
        self.safeTime = math.max( 0, self.safeTime - Time.DeltaTime )
        local faded = self.safeTime > 0 and math.floor( self.safeTime * 10 ) % 2 == 0
        self.sprite.Color = Color( 1, 1, 1, if faded then 0.4 else 1 )

        if self.Transform.Position.Y < self.FallLimit then
            self:Die()
        end
    end

    -- Called by enemies and spikes.
    function Player:Hurt()
        if self.safeTime <= 0 then
            self:Die()
        end
    end

    -- Called by an enemy the player landed on.
    function Player:Bounce()
        self.body.Velocity = Vector3( self.body.Velocity.X, self.BounceSpeed, 0 )
    end

    function Player:Die()
        self.game:LoseLife()
        self.game:PlaySound( "sfx_hurt" )
        self.safeTime = SAFE_SECONDS
        self.body.Velocity = Vector3.Zero
        self.Transform.Position = self.spawn
    end

    -- A short ray down from just above the feet. Only things that never move count as ground.
    function Player:Probe( x )
        local origin = self.Transform.Position + Vector3( x, 0.1, 0 )
        local found = Physics.RaycastStatic( origin, Vector3.Down, 0.22 )
        return found
    end

    return Player
    ```

=== "C++"

    ```cpp title="Player.hh"
    #ifndef PLAYER_HH
    #define PLAYER_HH

    #include <optional>

    #include <MikotoScript.hh>

    MKT_CLASS( RequireComponent = ( "Rigidbody" ) )
    class Player final : public mikoto::script::Behaviour {
        MKT_GENERATED_BODY()

    public:
        auto Start() -> void override;
        auto Update() -> void override;

        // Called by enemies and spikes.
        auto Hurt() -> void;

        // Called by an enemy the player landed on.
        auto Bounce() -> void;

        MKT_PROPERTY( Tooltip = "Metres per second." )
        float RunSpeed{ 7.0f };

        MKT_PROPERTY( Tooltip = "Upward speed at the start of a jump." )
        float JumpSpeed{ 12.0f };

        MKT_PROPERTY( Tooltip = "Upward speed after landing on an enemy." )
        float BounceSpeed{ 9.0f };

        MKT_PROPERTY( Tooltip = "Falling below this height costs a life." )
        float FallLimit{ -6.0f };

    private:
        static constexpr float kCoyoteSeconds{ 0.1f };

        auto Die() -> void;
        auto Probe( float x ) -> bool;

        std::optional<mikoto::script::Rigidbody> mBody{};
        std::optional<mikoto::script::SpriteRenderer> mSprite{};
        mikoto::script::Vector3 mSpawn{};
        float mSinceGround{ kCoyoteSeconds };
        float mSafeTime{};
    };

    #endif// PLAYER_HH
    ```

    ```cpp title="Player.cpp"
    #include "Player.hh"

    #include <algorithm>

    #include "PlatformerGame.hh"

    using namespace mikoto::script;

    static constexpr float kJumpCut{ 0.45f };
    static constexpr float kSafeSeconds{ 1.5f };

    auto Player::Start() -> void {
        mBody = GetActor().GetComponent<Rigidbody>();
        mSprite = GetActor().GetComponent<SpriteRenderer>();
        mSpawn = GetTransform().GetPosition();
    }

    auto Player::Update() -> void {
        // A menu stops the clock; the player waits with it.
        if ( Time::GetTimeScale() == 0.0f || !mBody || !mSprite ) {
            return;
        }

        const bool grounded{ Probe( -0.28f ) || Probe( 0.0f ) || Probe( 0.28f ) };
        mSinceGround = grounded ? 0.0f : mSinceGround + Time::GetDeltaTime();

        const auto input{ Input::GetAxis( "Horizontal" ) };
        auto velocity{ mBody->GetVelocity() };
        velocity.mX = input * RunSpeed;

        if ( Input::GetActionDown( "Jump" ) && mSinceGround < kCoyoteSeconds ) {
            velocity.mY = JumpSpeed;
            mSinceGround = kCoyoteSeconds;

            if ( auto *game{ GetSubsystem<PlatformerGame>() } ) {
                game->PlaySound( "sfx_jump" );
            }
        }

        // Letting go of the button early makes a small jump.
        if ( Input::GetActionUp( "Jump" ) && velocity.mY > 0.0f ) {
            velocity.mY *= kJumpCut;
        }

        mBody->SetVelocity( velocity );

        if ( input != 0.0f ) {
            mSprite->SetFlipX( input < 0.0f );
        }

        mSprite->Play( !grounded ? "jump" : input != 0.0f ? "walk" : "idle" );

        // Blink while safe.
        mSafeTime = std::max( 0.0f, mSafeTime - Time::GetDeltaTime() );
        const bool faded{ mSafeTime > 0.0f && static_cast<int>( mSafeTime * 10.0f ) % 2 == 0 };
        mSprite->SetColor( Color{ 1.0f, 1.0f, 1.0f, faded ? 0.4f : 1.0f } );

        if ( GetTransform().GetPosition().mY < FallLimit ) {
            Die();
        }
    }

    auto Player::Hurt() -> void {
        if ( mSafeTime <= 0.0f ) {
            Die();
        }
    }

    auto Player::Bounce() -> void {
        auto velocity{ mBody->GetVelocity() };
        velocity.mY = BounceSpeed;
        mBody->SetVelocity( velocity );
    }

    auto Player::Die() -> void {
        if ( auto *game{ GetSubsystem<PlatformerGame>() } ) {
            game->LoseLife();
            game->PlaySound( "sfx_hurt" );
        }

        mSafeTime = kSafeSeconds;
        mBody->SetVelocity( Vector3{} );
        GetTransform().SetPosition( mSpawn );
    }

    // A short ray down from just above the feet. Only things that never move count as ground.
    auto Player::Probe( float x ) -> bool {
        const auto origin{ GetTransform().GetPosition() + Vector3{ x, 0.1f, 0.0f } };
        RaycastHit hit{};
        return Physics::RaycastStatic( origin, Vector3{ 0.0f, -1.0f, 0.0f }, hit, 0.22f );
    }
    ```

There are a few ideas in here that are worth knowing, because you will meet them in almost every platform game. `Update` runs once per frame, and each time it takes the body's current speed, changes the sideways part to match what you are pressing, and gives it back. The upward part is left alone unless you jump, so gravity keeps doing its work. `Input.GetAxis("Horizontal")` gives a number from -1 to 1, and it already understands ++a++ and ++d++, the arrow keys and a gamepad stick. **Horizontal** and **Jump** are *input actions* that every new project has. You can see and change them in **Edit > Preferences...**, on the **Assets** page under **Input actions**.

The player may only jump when it stands on something, and `Probe` finds that out. It sends a short, invisible ray straight down from just above the feet and asks whether it hit anything that does not move. It does this three times, at the left, the middle and the right, because with a single ray in the middle the player could stand with half a foot over an edge and not be able to jump.

Two small touches make the jump feel good, and players notice them only when they are missing. The first is that you can still jump for a tenth of a second after running off an edge, since most people press the button slightly too late. The second is that letting go of the button early cuts the jump short, so a tap is a hop and a long press is a full jump.

`Hurt` and `Bounce` are not used by the player itself. The spikes and the slimes will call them later. When the player is hurt, it loses a life and goes back to where it started, and for a second and a half it blinks and cannot be hurt again.

To put the script on the player, select the `Player` actor, press **Add component**, open **Scripting**, and choose your `Player` script. C# and C++ scripts only show up in this menu once they have been built without errors, so if yours is not there, look at the Compiler Status window first. The script's public fields appear in the Inspector, and you can change **Run Speed** or **Jump Speed** there without touching the code, even while the game is running. Changes you make while it runs are forgotten when you stop, so write down the numbers you like.

![The Add component menu open at Scripting, with the Player script in the list](../images/your-first-2d-game/14-add-script.png)

Save the scene and press **Play**, the green triangle above the scene view. Click once inside the view so that the keyboard goes to the game, and try it: ++a++ and ++d++ or the arrow keys to run, ++space++ to jump. You can already run and jump along the first part of the level. If you fall into a gap, you start again at the beginning. Press the red square to stop.

![The game running with the player in the air](../images/your-first-2d-game/15-first-play.png)

## Make the camera follow

You will have noticed that the player simply runs out of the picture. The camera has to follow, but it should stop at both ends of the level so that it never shows the emptiness outside. Create a script called `FollowCamera`:

=== "C#"

    ```csharp title="FollowCamera.cs"
    using Mikoto;

    public sealed class FollowCamera : Behaviour
    {
        public Actor? Target;

        [Tooltip("The camera's centre stays between these.")]
        public float MinX = 10.0f;
        public float MaxX = 62.0f;

        [Tooltip("How quickly it catches up.")]
        public float Sharpness = 6.0f;

        private void LateUpdate()
        {
            if (Target?.Transform is not Transform target)
            {
                return;
            }

            Vector3 position = Transform.Position;
            float goal = Math.Clamp(target.Position.X, MinX, MaxX);
            position.X += (goal - position.X) * (1.0f - MathF.Exp(-Sharpness * Time.DeltaTime));
            Transform.Position = position;
        }
    }
    ```

=== "Lua"

    ```lua title="FollowCamera.lua"
    local FollowCamera = {
        Properties = {
            Target = { Type = "Actor", Order = 1 },
            MinX = { Default = 10, Tooltip = "The camera's centre stays between these.", Order = 2 },
            MaxX = { Default = 62, Order = 3 },
            Sharpness = { Default = 6, Tooltip = "How quickly it catches up.", Order = 4 },
        },
    }

    function FollowCamera:LateUpdate()
        if not self.Target then
            return
        end

        local position = self.Transform.Position
        local goal = math.clamp( self.Target.Transform.Position.X, self.MinX, self.MaxX )
        local step = ( goal - position.X ) * ( 1 - math.exp( -self.Sharpness * Time.DeltaTime ) )
        self.Transform.Position = position + Vector3( step, 0, 0 )
    end

    return FollowCamera
    ```

=== "C++"

    ```cpp title="FollowCamera.hh"
    #ifndef FOLLOWCAMERA_HH
    #define FOLLOWCAMERA_HH

    #include <optional>

    #include <MikotoScript.hh>

    MKT_CLASS()
    class FollowCamera final : public mikoto::script::Behaviour {
        MKT_GENERATED_BODY()

    public:
        auto LateUpdate() -> void override;

        MKT_PROPERTY()
        std::optional<mikoto::script::Actor> Target{};

        MKT_PROPERTY( Tooltip = "The camera's centre stays between these." )
        float MinX{ 10.0f };

        MKT_PROPERTY()
        float MaxX{ 62.0f };

        MKT_PROPERTY( Tooltip = "How quickly it catches up." )
        float Sharpness{ 6.0f };
    };

    #endif// FOLLOWCAMERA_HH
    ```

    ```cpp title="FollowCamera.cpp"
    #include "FollowCamera.hh"

    #include <algorithm>
    #include <cmath>
    #include <optional>

    using namespace mikoto::script;

    auto FollowCamera::LateUpdate() -> void {
        const auto target{ Target ? Target->GetTransform() : std::nullopt };

        if ( !target ) {
            return;
        }

        auto position{ GetTransform().GetPosition() };
        const auto goal{ std::clamp( target->GetPosition().mX, MinX, MaxX ) };
        position.mX += ( goal - position.mX ) * ( 1.0f - std::exp( -Sharpness * Time::GetDeltaTime() ) );
        GetTransform().SetPosition( position );
    }
    ```

It uses `LateUpdate` in place of `Update`. The engine runs every script's `Update` first and every `LateUpdate` after that, so by the time the camera looks for the player, the player has finished moving for this frame. If the camera moved first it would always be one frame behind, which you would see as a slight shake. The camera also does not jump straight to the player. It covers a part of the distance each frame, which gives it a soft start and a soft stop.

Add the script to the `Camera` actor. In the Inspector it has an empty field called **Target**. Drag the `Player` actor from the Hierarchy onto it. **Min X** and **Max X** are the limits for the middle of the picture. The screen shows a little under twenty tiles from side to side, so with the middle at 10 the left edge of the picture is at the start of the level. The level is 60 tiles long, so set **Max X** to `50`. Press **Play** and run through the whole level.

![The camera's Follow Camera script with the Player set as its Target](../images/your-first-2d-game/16-follow-camera.png)

## Add coins

A coin is a picture with a round shape around it that notices when the player touches it. Create an empty actor called `Coin` at `9.5, 5.6, 0` and add a **Sprite renderer**. Its **Source** is `spritesheet-tiles-default.xml`, its **Frame** is `coin_gold`, **Pixels per unit** is `64`, and **Sorting order** is `5`. Leave the pivot in the middle. Set **Default animation** to `spin` and type one line into **Animations**, which switches between the front and the side of the coin to make it turn:

```text title="Animations"
spin 5 loop coin_gold coin_gold_side
```

Then add **Physics > CircleCollider2D**, set its **Radius** to `0.3`, and turn **Trigger** on. A trigger is a collider that nothing bumps into. Things pass straight through it, and the engine tells its script that they did. Without that switch the coin would be a small wall in the air.

The script is short. Create `Coin` and add it to the actor:

=== "C#"

    ```csharp title="Coin.cs"
    using Mikoto;

    public sealed class Coin : Behaviour
    {
        public int Value = 1;

        private void OnTriggerEnter(Collider other)
        {
            if (other.Actor.GetComponent<Player>() is null)
            {
                return;
            }

            var game = GameInstance.GetSubsystem<PlatformerGame>();
            game?.AddCoins(Value);
            game?.PlaySound("sfx_coin");
            Actor.SetActive(false);
        }
    }
    ```

=== "Lua"

    ```lua title="Coin.lua"
    local Coin = {
        Properties = {
            Value = { Type = "Int", Default = 1 },
        },
    }

    function Coin:OnTriggerEnter( other )
        if not other.Actor:GetBehaviour( "Player" ) then
            return
        end

        local game = Game.InstanceActor:GetBehaviour( "PlatformerGame" )
        game:AddCoins( self.Value )
        game:PlaySound( "sfx_coin" )
        self.Actor:SetActive( false )
    end

    return Coin
    ```

=== "C++"

    ```cpp title="Coin.hh"
    #ifndef COIN_HH
    #define COIN_HH

    #include <MikotoScript.hh>

    MKT_CLASS()
    class Coin final : public mikoto::script::Behaviour {
        MKT_GENERATED_BODY()

    public:
        auto OnTriggerEnter( const mikoto::script::Collider &other ) -> void override;

        MKT_PROPERTY()
        int Value{ 1 };
    };

    #endif// COIN_HH
    ```

    ```cpp title="Coin.cpp"
    #include "Coin.hh"

    #include "PlatformerGame.hh"
    #include "Player.hh"

    using namespace mikoto::script;

    auto Coin::OnTriggerEnter( const Collider &other ) -> void {
        if ( !GetBehaviour<Player>( other.GetActor() ) ) {
            return;
        }

        if ( auto *game{ GetSubsystem<PlatformerGame>() } ) {
            game->AddCoins( Value );
            game->PlaySound( "sfx_coin" );
        }

        GetActor().SetActive( false );
    }
    ```

`OnTriggerEnter` is called by the engine when something enters the trigger, and `other` is the collider that came in. A slime could walk into a coin too, so the script first checks that the visitor really has the `Player` script on it. After that it adds to the count, plays a sound and switches its own actor off, which makes the coin disappear. **Value** is a field, so a gem worth five coins would be the same script with another picture and another number.

![The Coin actor with its sprite, its circle collider set to Trigger, and its script](../images/your-first-2d-game/17-coin.png)

One coin is not much of a reward, so make some more. Select the coin, press ++ctrl+d++ to duplicate it, and change the position of the copy. Do this until you have a coin at each of these places, or put them wherever you like.

| Where | Translation of each coin |
|---|---|
| On the first platform | `9.5, 5.6` and `10.5, 5.6` and `11.5, 5.6` |
| Over the first gap | `19.5, 4.6` |
| On the second platform | `32.5, 5.6` and `33.5, 5.6` |
| On the high platform | `40.5, 6.6` and `41.5, 6.6` |

It is better to finish the first coin completely before you copy it, because each copy is on its own afterwards, and a change to one does not reach the others. If you would like your Hierarchy tidy, create an empty actor called `Coins` at `0, 0, 0` and drag all the coins onto it.

## Add spikes

Spikes work like coins, only that touching them hurts. Create an empty actor called `Spikes` at `24.5, 2.5, 0` and add a **Sprite renderer** with the tiles sheet, the frame `spikes`, **Pixels per unit** `64` and **Sorting order** `3`. Add a **BoxCollider2D** with **Size** `0.8, 0.45` and **Offset** `0, -0.2`, and turn **Trigger** on. The box is much lower than the tile, because the drawing only fills the bottom half of it, and hitting the empty air above the spikes would be unfair.

=== "C#"

    ```csharp title="Spikes.cs"
    using Mikoto;

    public sealed class Spikes : Behaviour
    {
        private void OnTriggerEnter(Collider other) => other.Actor.GetComponent<Player>()?.Hurt();
    }
    ```

=== "Lua"

    ```lua title="Spikes.lua"
    local Spikes = {}

    function Spikes:OnTriggerEnter( other )
        local player = other.Actor:GetBehaviour( "Player" )

        if player then
            player:Hurt()
        end
    end

    return Spikes
    ```

=== "C++"

    ```cpp title="Spikes.hh"
    #ifndef SPIKES_HH
    #define SPIKES_HH

    #include <MikotoScript.hh>

    MKT_CLASS()
    class Spikes final : public mikoto::script::Behaviour {
        MKT_GENERATED_BODY()

    public:
        auto OnTriggerEnter( const mikoto::script::Collider &other ) -> void override;
    };

    #endif// SPIKES_HH
    ```

    ```cpp title="Spikes.cpp"
    #include "Spikes.hh"

    #include "Player.hh"

    using namespace mikoto::script;

    auto Spikes::OnTriggerEnter( const Collider &other ) -> void {
        if ( auto *player{ GetBehaviour<Player>( other.GetActor() ) } ) {
            player->Hurt();
        }
    }
    ```

All it does is find the `Player` script on whatever came in and call `Hurt`. The player decides what being hurt means. Add the script to the actor, then duplicate the spikes and move the copy to `51.5, 2.5, 0`.

![The Spikes actor with its low box collider visible in the scene view](../images/your-first-2d-game/18-spikes.png)

## Add an enemy

The slime walks back and forth on its piece of ground. Running into it costs a life, and landing on top of it flattens it. Create an empty actor called `Slime` at `34, 2.05, 0`. Its **Sprite renderer** uses the sheet `spritesheet-enemies-default.xml` with the frame `slime_normal_walk_a`, **Pixels per unit** `64`, **Pivot** `0.5, 0` and **Sorting order** `8`. Set **Default animation** to `move`, and add this line:

```text title="Animations"
move 6 loop slime_normal_walk_a slime_normal_walk_b
```

It needs a body like the player's, so add a **Rigid body** with **Body Type** set to **Dynamic**, **Friction** `0` and **Freeze rotation** on. Then add a **BoxCollider2D** with **Size** `0.8, 0.55` and **Offset** `0, 0.28`. This time leave **Trigger** off, because the slime has to stand on the ground, and the player has to be able to land on it.

=== "C#"

    ```csharp title="Slime.cs"
    using Mikoto;

    [RequireComponent(typeof(Rigidbody))]
    public sealed class Slime : Behaviour
    {
        public float Speed = 1.5f;

        private Rigidbody _body = null!;
        private SpriteRenderer _sprite = null!;
        private float _direction = -1.0f;
        private bool _flat;

        private void Start()
        {
            _body = GetComponent<Rigidbody>()!;
            _sprite = GetComponent<SpriteRenderer>()!;
        }

        private void Update()
        {
            if (_flat)
            {
                return;
            }

            // Turn around at a wall, or where the ground ends.
            Vector3 middle = Transform.Position + new Vector3(0.0f, 0.3f, 0.0f);
            Vector3 ahead = middle + new Vector3(_direction * 0.5f, 0.0f, 0.0f);
            bool wall = Physics.RaycastStatic(middle, new Vector3(_direction, 0.0f, 0.0f), out _, 0.5f);
            bool ground = Physics.RaycastStatic(ahead, Vector3.Down, out _, 1.0f);

            if (wall || !ground)
            {
                _direction = -_direction;
            }

            Vector3 velocity = _body.Velocity;
            velocity.X = _direction * Speed;
            _body.Velocity = velocity;

            // Kenney's slime faces left in the sheet.
            _sprite.FlipX = _direction > 0.0f;
        }

        private void OnCollisionEnter(Collision collision)
        {
            var player = collision.Actor?.GetComponent<Player>();

            if (player is null || _flat)
            {
                return;
            }

            // The player's position is its feet: high up means it landed on top.
            if (player.Transform.Position.Y > Transform.Position.Y + 0.25f)
            {
                player.Bounce();
                Squash();
            }
            else
            {
                player.Hurt();
            }
        }

        private void Squash()
        {
            _flat = true;
            _sprite.Stop();
            _sprite.Frame = "slime_normal_flat";
            _body.Velocity = Vector3.Zero;
            _body.IsKinematic = true;
            GameInstance.GetSubsystem<PlatformerGame>()?.PlaySound("sfx_bump");
            Actor.Destroy(Actor, 0.5f);
        }
    }
    ```

=== "Lua"

    ```lua title="Slime.lua"
    local Slime = {
        RequireComponent = { "Rigidbody" },
        Properties = {
            Speed = { Default = 1.5 },
        },
    }

    function Slime:Start()
        self.body = self.Actor:GetComponent( "Rigidbody" )
        self.sprite = self.Actor:GetComponent( "SpriteRenderer" )
        self.direction = -1
        self.flat = false
    end

    function Slime:Update()
        if self.flat then
            return
        end

        -- Turn around at a wall, or where the ground ends.
        local middle = self.Transform.Position + Vector3( 0, 0.3, 0 )
        local ahead = middle + Vector3( self.direction * 0.5, 0, 0 )
        local wall = Physics.RaycastStatic( middle, Vector3( self.direction, 0, 0 ), 0.5 )
        local ground = Physics.RaycastStatic( ahead, Vector3.Down, 1 )

        if wall or not ground then
            self.direction = -self.direction
        end

        self.body.Velocity = Vector3( self.direction * self.Speed, self.body.Velocity.Y, 0 )

        -- Kenney's slime faces left in the sheet.
        self.sprite.FlipX = self.direction > 0
    end

    function Slime:OnCollisionEnter( collision )
        local player = collision.Actor and collision.Actor:GetBehaviour( "Player" )

        if not player or self.flat then
            return
        end

        -- The player's position is its feet: high up means it landed on top.
        if player.Transform.Position.Y > self.Transform.Position.Y + 0.25 then
            player:Bounce()
            self:Squash()
        else
            player:Hurt()
        end
    end

    function Slime:Squash()
        self.flat = true
        self.sprite:Stop()
        self.sprite.Frame = "slime_normal_flat"
        self.body.Velocity = Vector3.Zero
        self.body.IsKinematic = true
        Game.InstanceActor:GetBehaviour( "PlatformerGame" ):PlaySound( "sfx_bump" )
        Actor.Destroy( self.Actor, 0.5 )
    end

    return Slime
    ```

=== "C++"

    ```cpp title="Slime.hh"
    #ifndef SLIME_HH
    #define SLIME_HH

    #include <optional>

    #include <MikotoScript.hh>

    MKT_CLASS( RequireComponent = ( "Rigidbody" ) )
    class Slime final : public mikoto::script::Behaviour {
        MKT_GENERATED_BODY()

    public:
        auto Start() -> void override;
        auto Update() -> void override;
        auto OnCollisionEnter( const mikoto::script::Collision &collision ) -> void override;

        MKT_PROPERTY()
        float Speed{ 1.5f };

    private:
        auto Squash() -> void;

        std::optional<mikoto::script::Rigidbody> mBody{};
        std::optional<mikoto::script::SpriteRenderer> mSprite{};
        float mDirection{ -1.0f };
        bool mFlat{};
    };

    #endif// SLIME_HH
    ```

    ```cpp title="Slime.cpp"
    #include "Slime.hh"

    #include "PlatformerGame.hh"
    #include "Player.hh"

    using namespace mikoto::script;

    static constexpr Vector3 kStraightDown{ 0.0f, -1.0f, 0.0f };

    auto Slime::Start() -> void {
        mBody = GetActor().GetComponent<Rigidbody>();
        mSprite = GetActor().GetComponent<SpriteRenderer>();
    }

    auto Slime::Update() -> void {
        if ( mFlat || !mBody || !mSprite ) {
            return;
        }

        // Turn around at a wall, or where the ground ends.
        const auto middle{ GetTransform().GetPosition() + Vector3{ 0.0f, 0.3f, 0.0f } };
        const auto ahead{ middle + Vector3{ mDirection * 0.5f, 0.0f, 0.0f } };
        RaycastHit hit{};
        const bool wall{ Physics::RaycastStatic( middle, Vector3{ mDirection, 0.0f, 0.0f }, hit, 0.5f ) };
        const bool ground{ Physics::RaycastStatic( ahead, kStraightDown, hit, 1.0f ) };

        if ( wall || !ground ) {
            mDirection = -mDirection;
        }

        auto velocity{ mBody->GetVelocity() };
        velocity.mX = mDirection * Speed;
        mBody->SetVelocity( velocity );

        // Kenney's slime faces left in the sheet.
        mSprite->SetFlipX( mDirection > 0.0f );
    }

    auto Slime::OnCollisionEnter( const Collision &collision ) -> void {
        auto *player{ GetBehaviour<Player>( Actor{ collision.mActor } ) };

        if ( !player || mFlat ) {
            return;
        }

        // The player's position is its feet: high up means it landed on top.
        if ( player->GetTransform().GetPosition().mY > GetTransform().GetPosition().mY + 0.25f ) {
            player->Bounce();
            Squash();
        }
        else {
            player->Hurt();
        }
    }

    auto Slime::Squash() -> void {
        mFlat = true;
        mSprite->Stop();
        mSprite->SetFrame( "slime_normal_flat" );
        mBody->SetVelocity( Vector3{} );
        mBody->SetIsKinematic( true );

        if ( auto *game{ GetSubsystem<PlatformerGame>() } ) {
            game->PlaySound( "sfx_bump" );
        }

        const auto self{ GetActor() };
        Actor::Destroy( &self, 0.5f );
    }
    ```

The slime decides where to go with the same kind of ray the player uses. One ray looks forward for a wall, and another looks down at the spot just ahead. If there is a wall in the way, or no ground to step on, it turns around. This means you can put a slime on any piece of ground, of any length, and it will stay there without being told where the edges are.

`OnCollisionEnter` is the partner of `OnTriggerEnter` for solid shapes. When the player and the slime touch, the script compares their heights. Both have their position at their feet, so if the player's feet are clearly higher than the slime's, the player must have come from above. In that case the player bounces and the slime is flattened: its animation stops, the flat picture is shown, and half a second later the actor is removed from the scene. In every other case the player is hurt.

Add the script, then duplicate the slime and move the copy to `46, 2.05, 0`. Press **Play** and try to land on one.

![The Slime actor with its rigid body, box collider and script](../images/your-first-2d-game/19-slime.png)

## Add the flag

The level ends at a flag. Create an empty actor called `Flag` at `55.5, 2, 0` and add a **Sprite renderer** with the tiles sheet, the frame `flag_green_a`, **Pixels per unit** `64`, **Pivot** `0.5, 0` and **Sorting order** `4`. Set **Default animation** to `wave`, with this line:

```text title="Animations"
wave 3 loop flag_green_a flag_green_b
```

Add a **BoxCollider2D** with **Size** `0.8, 1` and **Offset** `0, 0.5`, turn **Trigger** on, and add this script:

=== "C#"

    ```csharp title="Goal.cs"
    using Mikoto;

    public sealed class Goal : Behaviour
    {
        private void OnTriggerEnter(Collider other)
        {
            if (other.Actor.GetComponent<Player>() is null)
            {
                return;
            }

            var game = GameInstance.GetSubsystem<PlatformerGame>();
            game?.FinishLevel();
            game?.PlaySound("sfx_magic");
        }
    }
    ```

=== "Lua"

    ```lua title="Goal.lua"
    local Goal = {}

    function Goal:OnTriggerEnter( other )
        if not other.Actor:GetBehaviour( "Player" ) then
            return
        end

        local game = Game.InstanceActor:GetBehaviour( "PlatformerGame" )
        game:FinishLevel()
        game:PlaySound( "sfx_magic" )
    end

    return Goal
    ```

=== "C++"

    ```cpp title="Goal.hh"
    #ifndef GOAL_HH
    #define GOAL_HH

    #include <MikotoScript.hh>

    MKT_CLASS()
    class Goal final : public mikoto::script::Behaviour {
        MKT_GENERATED_BODY()

    public:
        auto OnTriggerEnter( const mikoto::script::Collider &other ) -> void override;
    };

    #endif// GOAL_HH
    ```

    ```cpp title="Goal.cpp"
    #include "Goal.hh"

    #include "PlatformerGame.hh"
    #include "Player.hh"

    using namespace mikoto::script;

    auto Goal::OnTriggerEnter( const Collider &other ) -> void {
        if ( !GetBehaviour<Player>( other.GetActor() ) ) {
            return;
        }

        if ( auto *game{ GetSubsystem<PlatformerGame>() } ) {
            game->FinishLevel();
            game->PlaySound( "sfx_magic" );
        }
    }
    ```

Notice that the flag does not open a window or load the next level. It only reports that the level is finished. The part of the game that shows things on the screen will see that and react, and you will write it in a moment. Keeping the two apart means the flag stays this simple even if you later want a score count or a short celebration first.

![The Flag actor beside the exit sign](../images/your-first-2d-game/20-flag.png)

## Add the sounds

Your scripts have been asking for sounds all along, and nobody has answered. Right-click the Hierarchy and choose **Audio > Audio source**, and rename the new actor to `Sounds`, with a capital S, since the script looks for exactly that name. You do not have to choose a clip, because the script does so each time. In the component, make sure **3D headphone spatialization** is off, so that every sound is equally loud wherever the actor is. Then select the `Camera` actor and add **Audio > Audio listener** to it, which is the ear of the game.

Press **Play**, and jumping, coins, spikes and slimes should all make a sound. There is only one source, so a new sound cuts off the one before it. In a game this size that is hardly noticeable. When it starts to bother you, make a second source for the sounds that should never be cut off.

![The Sounds actor with its audio source](../images/your-first-2d-game/21-sounds.png)

## Show the score, and pause the game

What the player reads on the screen goes on a **canvas**. Right-click the Hierarchy, choose **Canvas**, and rename the actor to `Screen`. In the Inspector, check that **Screen overlay** is on, which keeps the canvas fixed to the screen while the camera moves, and that **Reference resolution** is `1920, 1080`. You always lay things out as if the screen had that size, and the engine scales the result to the real window.

The parts of a canvas are called *widgets*. They are not actors, so you will not find them in the Hierarchy. They have a list of their own in the canvas component. Press **Add widget** and choose **Text** to make the first one, then select it in the list to see its properties. The **Name** at the top is important, because it is how the script finds the widget. **Position** is measured from the top left corner of the screen, or of the parent when a widget has one, and Y goes *down* here, unlike in the scene.

You need six widgets. The first two are always visible and show the coins and the lives. The third is a panel in the middle of the screen, and the last three sit on that panel. To put a widget on the panel, select the panel in the list and use **Add child** in place of **Add widget**.

| Name | Type | Parent | Position | Size | Font size | Text |
|---|---|---|---|---|---|---|
| `Coins` | Text | none | `40, 30` | `400, 60` | 40 | Coins: 0 |
| `Lives` | Text | none | `40, 90` | `400, 60` | 40 | Lives: 3 |
| `Panel` | Panel | none | `660, 300` | `600, 420` | | |
| `Title` | Text | `Panel` | `40, 40` | `520, 80` | 56 | Paused |
| `Main button` | Button | `Panel` | `100, 160` | `400, 80` | 32 | Resume |
| `Menu button` | Button | `Panel` | `100, 270` | `400, 80` | 32 | Main menu |

White text on white clouds is hard to read, so give `Coins` and `Lives` an **Outline width** of about `3`. Pick a dark **Color** for the panel, and lower its alpha a little if you want the level to show through. The names have to be spelled exactly as in the table, including the space in `Main button`.

![The Screen canvas with its widget list, and the panel visible over the level](../images/your-first-2d-game/22-canvas.png)

One panel is enough for three different screens, because the script changes its text. Create a script called `LevelScreen`:

=== "C#"

    ```csharp title="LevelScreen.cs"
    using Mikoto;

    [RequireComponent(typeof(Canvas))]
    public sealed class LevelScreen : Behaviour
    {
        private enum State
        {
            Playing,
            Paused,
            Finished,
            GameOver,
        }

        [Tooltip("The scene after this one; empty for the last level.")]
        public string NextLevel = "";

        public string MenuScene = "Assets/Scenes/Main Menu.mktscn";

        private Canvas _canvas = null!;
        private State _state;

        private void Start()
        {
            _canvas = GetComponent<Canvas>()!;
            Resume();
        }

        private void Update()
        {
            // Read every frame, so an old Escape is never left waiting.
            bool cancelled = _canvas.WasCancelled();
            var game = GameInstance.GetSubsystem<PlatformerGame>();

            if (game is null || SceneManager.IsLoading)
            {
                return;
            }

            _canvas.SetText("Coins", $"Coins: {game.Coins}");
            _canvas.SetText("Lives", $"Lives: {game.Lives}");

            if (_state == State.Playing)
            {
                if (game.Lives == 0)
                {
                    Open(State.GameOver, "Game over", "Try again");
                }
                else if (game.LevelFinished)
                {
                    Open(State.Finished, "Level complete", NextLevel.Length > 0 ? "Next level" : "Play again");
                }
                else if (Input.GetActionDown("Pause"))
                {
                    Open(State.Paused, "Paused", "Resume");
                }

                return;
            }

            if (_canvas.WasClicked("Menu button"))
            {
                SceneManager.LoadScene(MenuScene, 0.4f);
            }
            else if (_canvas.WasClicked("Main button") || (cancelled && _state == State.Paused))
            {
                PressMainButton(game);
            }
        }

        private void PressMainButton(PlatformerGame game)
        {
            if (_state == State.Paused)
            {
                Resume();
            }
            else if (_state == State.Finished && NextLevel.Length > 0)
            {
                game.LoadLevel(NextLevel);
            }
            else
            {
                game.RetryLevel();
            }
        }

        private void Open(State state, string title, string button)
        {
            _state = state;
            Time.TimeScale = 0.0f;
            _canvas.SetText("Title", title);
            _canvas.SetText("Main button", button);
            _canvas.SetVisible("Panel", true);
            _canvas.Focus("Main button");
        }

        private void Resume()
        {
            _state = State.Playing;
            Time.TimeScale = 1.0f;
            _canvas.SetVisible("Panel", false);
        }
    }
    ```

=== "Lua"

    ```lua title="LevelScreen.lua"
    local LevelScreen = {
        RequireComponent = { "Canvas" },
        Properties = {
            NextLevel = { Default = "", Tooltip = "The scene after this one; empty for the last level.", Order = 1 },
            MenuScene = { Default = "Assets/Scenes/Main Menu.mktscn", Order = 2 },
        },
    }

    function LevelScreen:Start()
        self.game = Game.InstanceActor:GetBehaviour( "PlatformerGame" )
        self.canvas = self.Actor:GetComponent( "Canvas" )
        self:Resume()
    end

    function LevelScreen:Update()
        -- Read every frame, so an old Escape is never left waiting.
        local cancelled = self.canvas:WasCancelled()

        if SceneManager.IsLoading then
            return
        end

        self.canvas:SetText( "Coins", "Coins: " .. self.game.Coins )
        self.canvas:SetText( "Lives", "Lives: " .. self.game.Lives )

        if self.state == "Playing" then
            if self.game.Lives == 0 then
                self:Open( "GameOver", "Game over", "Try again" )
            elseif self.game.LevelFinished then
                self:Open( "Finished", "Level complete", if self.NextLevel ~= "" then "Next level" else "Play again" )
            elseif Input.GetActionDown( "Pause" ) then
                self:Open( "Paused", "Paused", "Resume" )
            end

            return
        end

        if self.canvas:WasClicked( "Menu button" ) then
            SceneManager.LoadScene( self.MenuScene, 0.4 )
        elseif self.canvas:WasClicked( "Main button" ) or ( cancelled and self.state == "Paused" ) then
            self:PressMainButton()
        end
    end

    function LevelScreen:PressMainButton()
        if self.state == "Paused" then
            self:Resume()
        elseif self.state == "Finished" and self.NextLevel ~= "" then
            self.game:LoadLevel( self.NextLevel )
        else
            self.game:RetryLevel()
        end
    end

    function LevelScreen:Open( state, title, button )
        self.state = state
        Time.TimeScale = 0
        self.canvas:SetText( "Title", title )
        self.canvas:SetText( "Main button", button )
        self.canvas:SetVisible( "Panel", true )
        self.canvas:Focus( "Main button" )
    end

    function LevelScreen:Resume()
        self.state = "Playing"
        Time.TimeScale = 1
        self.canvas:SetVisible( "Panel", false )
    end

    return LevelScreen
    ```

=== "C++"

    ```cpp title="LevelScreen.hh"
    #ifndef LEVELSCREEN_HH
    #define LEVELSCREEN_HH

    #include <optional>
    #include <string>

    #include <MikotoScript.hh>

    class PlatformerGame;

    MKT_CLASS( RequireComponent = ( "Canvas" ) )
    class LevelScreen final : public mikoto::script::Behaviour {
        MKT_GENERATED_BODY()

    public:
        auto Start() -> void override;
        auto Update() -> void override;

        MKT_PROPERTY( Tooltip = "The scene after this one; empty for the last level." )
        std::string NextLevel{};

        MKT_PROPERTY()
        std::string MenuScene{ "Assets/Scenes/Main Menu.mktscn" };

    private:
        enum class State {
            ePlaying,
            ePaused,
            eFinished,
            eGameOver,
        };

        auto PressMainButton( PlatformerGame &game ) -> void;
        auto Open( State state, const std::string &title, const std::string &button ) -> void;
        auto Resume() -> void;

        std::optional<mikoto::script::Canvas> mCanvas{};
        State mState{ State::ePlaying };
    };

    #endif// LEVELSCREEN_HH
    ```

    ```cpp title="LevelScreen.cpp"
    #include "LevelScreen.hh"

    #include "PlatformerGame.hh"

    using namespace mikoto::script;

    auto LevelScreen::Start() -> void {
        mCanvas = GetActor().GetComponent<Canvas>();
        Resume();
    }

    auto LevelScreen::Update() -> void {
        // Read every frame, so an old Escape is never left waiting.
        const bool cancelled{ mCanvas->WasCancelled() };
        auto *game{ GetSubsystem<PlatformerGame>() };

        if ( !game || SceneManager::GetIsLoading() ) {
            return;
        }

        mCanvas->SetText( "Coins", "Coins: " + std::to_string( game->GetCoins() ) );
        mCanvas->SetText( "Lives", "Lives: " + std::to_string( game->GetLives() ) );

        if ( mState == State::ePlaying ) {
            if ( game->GetLives() == 0 ) {
                Open( State::eGameOver, "Game over", "Try again" );
            }
            else if ( game->IsLevelFinished() ) {
                Open( State::eFinished, "Level complete", NextLevel.empty() ? "Play again" : "Next level" );
            }
            else if ( Input::GetActionDown( "Pause" ) ) {
                Open( State::ePaused, "Paused", "Resume" );
            }

            return;
        }

        if ( mCanvas->WasClicked( "Menu button" ) ) {
            SceneManager::LoadScene( MenuScene, 0.4f );
        }
        else if ( mCanvas->WasClicked( "Main button" ) || ( cancelled && mState == State::ePaused ) ) {
            PressMainButton( *game );
        }
    }

    auto LevelScreen::PressMainButton( PlatformerGame &game ) -> void {
        if ( mState == State::ePaused ) {
            Resume();
        }
        else if ( mState == State::eFinished && !NextLevel.empty() ) {
            game.LoadLevel( NextLevel );
        }
        else {
            game.RetryLevel();
        }
    }

    auto LevelScreen::Open( State state, const std::string &title, const std::string &button ) -> void {
        mState = state;
        Time::SetTimeScale( 0.0f );
        mCanvas->SetText( "Title", title );
        mCanvas->SetText( "Main button", button );
        mCanvas->SetVisible( "Panel", true );
        mCanvas->Focus( "Main button" );
    }

    auto LevelScreen::Resume() -> void {
        mState = State::ePlaying;
        Time::SetTimeScale( 1.0f );
        mCanvas->SetVisible( "Panel", false );
    }
    ```

At any moment the level is either being played or it is showing the panel for one of three reasons, and the script keeps track of which. While the level is being played, it looks at the `PlatformerGame` script each frame. When no lives are left it opens the panel as a game over screen, when the flag was reached it opens it as a level complete screen, and when you press ++esc++ or the Start button on a gamepad it opens it as a pause menu. `WasClicked` tells you once for every press of a button, whether it came from the mouse, the keyboard or a gamepad. `Focus` marks the button that ++enter++ will press, so the menus work without a mouse.

The game is stopped by setting `Time.TimeScale` to zero. That stops the clock that the physics, the animations and the slimes run on, but `Update` is still called, which is how the menu can go on listening for clicks. It is also why the `Player` script begins by checking for a time scale of zero.

Add the script to the `Screen` actor and leave **Next Level** empty for now. Press **Play**, collect some coins, press ++esc++, lose all your lives on the spikes, and reach the flag. The **Main menu** button will report an error, because there is no main menu yet. When all the rest works, you have a complete level.

![The pause menu open while the game is running](../images/your-first-2d-game/23-pause-menu.png)

## Make a second level

Everything the second level needs is already in the first one, so start from a copy. Save the scene, choose **File > Save Scene As...**, and save it as `Level 2.mktscn` in the same folder. The editor is now working on the new file, and the first level stays as it was.

Select `Ground` and replace the text in **Rows**. The legend stays the same. This level has wider gaps, and in the long one you have to cross on two cloud platforms:

```text title="Rows"
                                                            
                                                            
                                                            
                               <=>                          
                                                            
           <=>            <=>                               
                                                            
    s  b             g              g        C        g   x 
LGGGGGGGGR     LGGGGGGR            LGGGGGGGGGGR    LGGGGGGGR
WDDDDDDDDE     WDDDDDDE            WDDDDDDDDDDE    WDDDDDDDE
```

![A drawing of the finished second level, with X positions along the bottom](../images/your-first-2d-game/layout-level-2.png)

Now move the actors to fit. The player starts in the same place. If there is one coin too many, delete it.

| Actor | Translation |
|---|---|
| Coins | `12.5, 5.6` and `19.5, 2.7` and `27.5, 5.6` and `32.5, 7.6` and `40.5, 2.7` and `41.5, 2.7` and `48.5, 4.6` |
| Spikes | `38.5, 2.5` and `53.5, 2.5` |
| Slimes | `19, 2.05` and `43, 2.05` |
| Flag | `56.5, 2` |

To make this level harder than the first, raise the **Speed** of the slimes to `2.5`. Save the scene. Then connect the two: open `Level 1.mktscn` again with **File > Open Scene**, select `Screen`, and set **Next Level** to `Assets/Scenes/Level 2.mktscn`. Save, press **Play**, and finish the first level. The button on the panel should now read *Next level* and take you to the second one, with your coins still counted. In the second level, leave **Next Level** empty, and it knows that it is the last.

![The second level in the scene view](../images/your-first-2d-game/24-level-2.png)

## Make the main menu

The main menu is a scene too, and it can also start as a copy. Open `Level 1`, choose **File > Save Scene As...** and save it as `Main Menu.mktscn`. Delete the player, the coins, the spikes, the slimes and the flag, and keep `Background`, `Ground`, `Camera`, `Sounds` and `Screen`. The first screen of your game now has the level as its backdrop. On the `Camera`, remove the `FollowCamera` script by right-clicking its header in the Inspector and choosing **Remove behaviour**, since there is nothing left to follow.

Select `Screen` and remove the `LevelScreen` script in the same way. Then remove its widgets with **Remove widget and children**, and add three new ones:

| Name | Type | Position | Size | Font size | Text |
|---|---|---|---|---|---|
| `Game title` | Text | `160, 200` | `1600, 140` | 110 | My Platformer |
| `Play button` | Button | `160, 420` | `480, 90` | 36 | Play |
| `Quit button` | Button | `160, 540` | `480, 90` | 36 | Quit |

Give the title an outline as well. The script behind it is the shortest of all the screens. Create `MainMenu` and add it to `Screen`:

=== "C#"

    ```csharp title="MainMenu.cs"
    using Mikoto;

    [RequireComponent(typeof(Canvas))]
    public sealed class MainMenu : Behaviour
    {
        public string FirstLevel = "Assets/Scenes/Level 1.mktscn";

        private Canvas _canvas = null!;

        private void Start()
        {
            _canvas = GetComponent<Canvas>()!;
            _canvas.Focus("Play button");
            Time.TimeScale = 1.0f;
        }

        private void Update()
        {
            if (_canvas.WasClicked("Play button") && !SceneManager.IsLoading)
            {
                var game = GameInstance.GetSubsystem<PlatformerGame>();
                game?.PlaySound("sfx_select");
                game?.NewGame(FirstLevel);
            }

            if (_canvas.WasClicked("Quit button"))
            {
                Application.Quit();
            }
        }
    }
    ```

=== "Lua"

    ```lua title="MainMenu.lua"
    local MainMenu = {
        RequireComponent = { "Canvas" },
        Properties = {
            FirstLevel = { Default = "Assets/Scenes/Level 1.mktscn" },
        },
    }

    function MainMenu:Start()
        self.canvas = self.Actor:GetComponent( "Canvas" )
        self.canvas:Focus( "Play button" )
        Time.TimeScale = 1
    end

    function MainMenu:Update()
        if self.canvas:WasClicked( "Play button" ) and not SceneManager.IsLoading then
            local game = Game.InstanceActor:GetBehaviour( "PlatformerGame" )
            game:PlaySound( "sfx_select" )
            game:NewGame( self.FirstLevel )
        end

        if self.canvas:WasClicked( "Quit button" ) then
            Application.Quit()
        end
    end

    return MainMenu
    ```

=== "C++"

    ```cpp title="MainMenu.hh"
    #ifndef MAINMENU_HH
    #define MAINMENU_HH

    #include <optional>
    #include <string>

    #include <MikotoScript.hh>

    MKT_CLASS( RequireComponent = ( "Canvas" ) )
    class MainMenu final : public mikoto::script::Behaviour {
        MKT_GENERATED_BODY()

    public:
        auto Start() -> void override;
        auto Update() -> void override;

        MKT_PROPERTY()
        std::string FirstLevel{ "Assets/Scenes/Level 1.mktscn" };

    private:
        std::optional<mikoto::script::Canvas> mCanvas{};
    };

    #endif// MAINMENU_HH
    ```

    ```cpp title="MainMenu.cpp"
    #include "MainMenu.hh"

    #include "PlatformerGame.hh"

    using namespace mikoto::script;

    auto MainMenu::Start() -> void {
        mCanvas = GetActor().GetComponent<Canvas>();
        mCanvas->Focus( "Play button" );
        Time::SetTimeScale( 1.0f );
    }

    auto MainMenu::Update() -> void {
        if ( mCanvas->WasClicked( "Play button" ) && !SceneManager::GetIsLoading() ) {
            if ( auto *game{ GetSubsystem<PlatformerGame>() } ) {
                game->PlaySound( "sfx_select" );
                game->NewGame( FirstLevel );
            }
        }

        if ( mCanvas->WasClicked( "Quit button" ) ) {
            Application::Quit();
        }
    }
    ```

`NewGame` sets the coins and lives back to the start before it loads the first level, so a second game does not continue with the coins of the one before. **Quit** closes the finished game. While you are testing in the editor it only writes a line to the Console, so do not be surprised that nothing happens.

Save the scene and press **Play**. You can now go through the whole game: from the menu into the first level, on to the second, and back to the menu.

![The main menu running, with the Play button focused](../images/your-first-2d-game/25-main-menu.png)

## Give the game to someone

To play without the editor you use the **player**, a separate program called `MikotoRuntime` that is built together with the engine. It starts with the scene that belongs to the project, and that is the one you saved last. So open `Main Menu.mktscn`, save it once more with ++ctrl+s++, and then choose **File > Save Project**. If the wrong scene comes up when the game starts, this is the reason.

The menu entry for packaging in the editor is not finished yet, so this is done from a terminal. Open PowerShell in the folder that contains `MikotoRuntime.exe` and run this with your own paths. The second path is a folder that must not exist yet, outside your project:

```powershell
.\MikotoRuntime.exe --project C:\Projects\MyPlatformer\MyPlatformer.mktproj --package C:\Projects\MyPlatformerGame
```

The new folder holds the player, the engine files it needs, and your project in a folder called `Game`. If your scripts are in **Lua**, it is ready.

If they are in **C#** or **C++**, there is one more step, because the packaged folder contains the source of your scripts but not the built version. Your project keeps the built version in a folder called `.cache`, and packaging leaves that folder out. For C#, copy the folder `.cache\Scripts\CSharp` from your project to the same place inside the package's `Game` folder. For C++, copy the file `.cache\Scripts\Native\MikotoScripts.mktnative` in the same way. A game with C# scripts also needs the .NET 10 runtime on the computer it is played on.

=== "C#"

    ```powershell
    $from = "C:\Projects\MyPlatformer\.cache\Scripts"
    $to = "C:\Projects\MyPlatformerGame\Game\.cache\Scripts"
    New-Item -ItemType Directory -Force $to
    Copy-Item -Recurse "$from\CSharp" $to
    ```

=== "Lua"

    ```powershell
    # Nothing to copy.
    ```

=== "C++"

    ```powershell
    $from = "C:\Projects\MyPlatformer\.cache\Scripts\Native"
    $to = "C:\Projects\MyPlatformerGame\Game\.cache\Scripts\Native"
    New-Item -ItemType Directory -Force $to
    Copy-Item "$from\MikotoScripts.mktnative" $to
    ```

Start `MikotoRuntime.exe` in the new folder to play. To share the game, zip the whole folder and send it. Try it on another computer first if you can, since that is where a forgotten file shows up.

![The finished game running in its own window](../images/your-first-2d-game/26-packaged-game.png)

## When something does not work

If a sprite or a tile map stays invisible, the **Source** is the first thing to check. It has to be the `.xml` file, and you have to press ++enter++ after pasting the path. The Inspector says *The sheet or image cannot be read* when it does not find the file. If the source is right, look for a misspelled picture name in the legend or the animations, and compare the **Sorting order** with that of the background.

If the player falls through the ground, either `Ground` has no **TilemapCollider2D**, or the scene is still a 3D one, in which case the 2D colliders do nothing. Open **Physics > Simulation Settings** and check that **Dimension** says **2D**. If the player stands but does not react to the keyboard, click inside the view after pressing Play, because the game only hears the keys while its view has the focus.

If the game runs but the coins are not counted and nothing hurts, a script is probably missing from an actor, or the scripts are in different languages and cannot find each other. For everything else, open **Window > Panels** and find the **Console**. Errors in scripts are written there with the file and the line, and the first one is usually the one that matters.

You can also compare your project with a finished one. The editor comes with a demo called **Kenney_Platformer_2D**, built from the same pack, which you can open from **File > Default Projects**. It is written in C# and goes further than this tutorial, with gems, snails, a level select and a settings screen.

## Where to go from here

The best next step is to change this game until it is yours. Give the gem pictures in the tiles sheet to a coin with a **Value** of 5. The enemies sheet has a snail that only needs another picture, another animation line and a slower speed, and to use it you would turn the name of the flat picture in the `Slime` script into a field, as **Speed** already is. The characters sheet holds the same alien in other colours. Then write a third level by hand, starting from nothing but the rows, and put its path into **Next Level** of the second one.
