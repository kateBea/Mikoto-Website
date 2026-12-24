# Your first 3D game

In this tutorial you will make a small 3D platform game from an empty project. A little astronaut runs and jumps over floating islands, collects coins, rides on moving platforms, keeps away from spikes and saws, lands on enemies to flatten them, and finishes a level by reaching a flag. The camera follows from behind and can be turned with the mouse. There are three lives, a pause menu, a game over screen, a main menu, a second level and sounds, and at the end a folder you can give to someone else to play.

You do not need to have used Mikoto before, and you do not need to have read [Your first 2D game](your-first-2d-game.md). If you have, a few parts will look familiar, because the score, the menus and the packaging work the same in both, and that is worth seeing: what you learn for one kind of game mostly carries over to the other. Each script is given in full and explained. The page is long, so treat it as an afternoon's work. You can play from the moment the player and the camera are in, which is roughly halfway, and every part after that adds one thing you can try straight away.

![The finished game running: the player on an island, some coins, an enemy, and the coin and life counters](../images/your-first-3d-game/01-finished-game.png)

Every script is shown in C#, Lua and C++. The three languages use the same engine functions, so choose the one you like and stay with it for the whole tutorial. **Do not mix them in this project**, because the scripts here call each other, and a script can only call another one written in the same language. If you have no preference, Lua needs nothing installed and reloads as soon as you save. C# needs the [.NET 10 SDK](https://dotnet.microsoft.com/download), and C++ needs CMake and a C++ compiler, which you already have if you built the engine yourself.

## Get the models and the sounds

The models come from the **Platformer Kit** by [Kenney](https://kenney.nl), who makes game assets and gives them away. Open the [Platformer Kit page](https://kenney.nl/assets/platformer-kit), press **Download**, and unzip the file somewhere you can find it. The kit is released under [Creative Commons CC0](https://creativecommons.org/publicdomain/zero/1.0/), which means you can use it in any project, including one you sell, without asking and without giving credit. A mention in your credits is still a kind thing to do.

![The Platformer Kit page on kenney.nl with the Download button](../images/your-first-3d-game/02-kenney-download.png)

Inside the unzipped folder, open `Models`. The same models are there in three formats, and you will use the folder called `GLB format`. A `.glb` file holds a model together with its materials and animations, and Mikoto reads it directly. In that folder there is also a small folder called `Textures` with one picture, `colormap.png`. All the models take their colours from it, and they look for it in exactly that place, so **always keep `Textures` beside the models**. If a model ever shows up without its colours, this is almost always the reason. The file `Overview.html` in the kit shows a picture of every model with its name, which is handy when you start building levels of your own.

The kit has no sounds, so take those from another of Kenney's packs, the [New Platformer Pack](https://kenney.nl/assets/new-platformer-pack), which is also CC0. Its sounds are `.ogg` files, and Mikoto plays `.wav`, `.mp3` and `.flac`, so they have to be converted. If you have the Mikoto source, this is already done: the folder `Mikoto-Editor/Resources/Demos/Kenney_Platformer_3D/Assets/Audio` holds the same sounds as `.wav` files, and you can copy them from there. Otherwise open each file in a sound editor such as [Audacity](https://www.audacityteam.org) and export it as WAV. If you have [FFmpeg](https://ffmpeg.org), you can convert the whole folder at once by opening PowerShell in the pack's `Sounds` folder and running this:

```powershell
Get-ChildItem *.ogg | ForEach-Object { ffmpeg -i $_.FullName "$($_.BaseName).wav" }
```

Keep the names as they are. The game uses `sfx_jump`, `sfx_coin`, `sfx_hurt`, `sfx_bump`, `sfx_magic` and `sfx_select`, and you can leave the others out.

## Create the project

Start the editor and choose **File > New Project**. Give the project a name, for example `MyIslands`, and pick the folder it should be created in. Under **Starting template**, choose **Sunlit cube**, which gives you a sun, a sky and a camera and very little else. Under **Asset options**, leave **Compress starter scene** off, so that your scene files end in `.mktscn` and match the names in this tutorial. Then press **Create project**.

![The New Project window with the Sunlit cube template chosen](../images/your-first-3d-game/03-new-project.png)

The editor opens the new project with a cube on a grey floor. Take a moment to find four panels, because you will move between them all the time. The **Hierarchy** lists everything in the scene. Each thing in it is called an *actor*. The **Inspector** shows the actor you have selected, and it is where you give an actor its abilities, which are called *components*: a model, a shape to collide with, a script. The **Explorer** shows the files of your project. The large view in the middle is the scene itself, and it is also where the game runs when you press **Play**. If one of these panels is missing, you can open it from **Window > Panels**.

![The editor after creating the project, with the Hierarchy, the scene view, the Inspector and the Explorer visible](../images/your-first-3d-game/04-editor-overview.png)

Now bring in the files. In the Explorer, press **Browse** to open the current folder in Windows, and go to your project's `Assets` folder. Create a folder called `Kenney` in it and copy the whole `GLB format` folder into that, with its `Textures` folder inside. Then create a folder called `Audio` in `Assets` and copy the `.wav` files into it. Back in the editor, press **Refresh** in the Explorer. You should now have `Assets/Kenney/GLB format` with the models, and `Assets/Audio` with the sounds. The name of the `Audio` folder matters, because the scripts later look for the sounds there.

![The Explorer showing the models in Assets/Kenney/GLB format](../images/your-first-3d-game/05-explorer-assets.png)

In the Hierarchy, select `Ground` and `Cube` and press ++delete++. Keep the other three. `Sun` is the light that casts the shadows, `Sky light - atmosphere IBL` is the softer light that comes from the whole sky and keeps the shadows from being black, and `Main camera` is what the player will see through.

Save now, before going further. Choose **File > Save Scene As...**, go to your project's `Assets/Scenes` folder, and call the scene `Level 1.mktscn`. From here on ++ctrl+s++ saves it.

## Build the first island

Before placing anything, it helps to know how the space is laid out. X goes to the right, Y goes up, and Z comes towards you, so a level that leads away from the starting point runs towards *negative* Z. One unit is one metre. Kenney's large block is two metres wide, two metres long and one metre high, which makes positions easy to work out: blocks sit side by side when they are two metres apart, and their grass is at the height of the block plus one.

A level could be made of single blocks, each with a collider of its own, but that is a lot of clicking, and the player can catch on the seams between them. It is easier to make one island out of six blocks, give the island as a whole one simple collider, and then copy it. Right-click an empty part of the Hierarchy, choose **Create empty**, press ++f2++ and rename the new actor to `Island`. Check in the Inspector that its **Translation** is `0, 0, 0`.

Open `Assets/Kenney/GLB format` in the Explorer and drag `block-grass-large.glb` into the scene view. The block appears in the scene and in the Hierarchy. Set its **Translation** to `-1, 0, -2`, and then drag it in the Hierarchy onto `Island`, so that it becomes a *child* of it. A child belongs to its parent: when the parent moves, the child moves along, and the child's position is counted from the parent and no longer from the middle of the world.

Now press ++ctrl+d++ to duplicate the block, and give the copy the next position. Do this until there are six blocks, at X of `-1` and `1`, and for each of those at Z of `-2`, `0` and `2`, always with Y at `0`. Make sure all six are children of `Island`. You now have a piece of land that is four metres wide and six metres long.

![The island made of six blocks, with the blocks as children of Island in the Hierarchy](../images/your-first-3d-game/06-island.png)

At this point the island is only something to look at, and the player would fall through it. Select `Island`, the parent, press **Add component** in the Inspector, and choose **Physics > Box collider**. The search box at the top of that menu is a quick way to find any component by typing a part of its name. Set **Half Extents** to `2, 0.5, 3` and **Offset** to `0, 0.5, 0`. The half extents are measured from the middle of the box to its sides, so this box is four metres wide, one high and six long, exactly like the blocks. The offset lifts it by half a metre, because the bottom of the blocks, and not their middle, is at the island's position. The Inspector says that this is a static collider with no rigid body. That is right, since the ground never moves. To see the shape, turn on **Physics > Show Physics Debug** and **Collider Wireframes** in the menu bar.

![The Island actor with its box collider, and the outline of the collider around the blocks](../images/your-first-3d-game/07-island-collider.png)

With the island finished, the rest of the ground is quick. Select `Island` and press ++ctrl+d++, which copies the parent with everything in it. Make three copies and place the four islands like this:

| Island | Translation |
|---|---|
| First | `0, 0, 0` |
| Second | `0, 0, -8` |
| Third | `0, 0, -21` |
| Fourth | `0, 0.75, -29` |

Between the first and the second there is a gap of two metres, which is an easy jump. Between the second and the third there are seven, which is too far, and later a moving platform will go there. The last island is a little higher than the others.

This is the layout you are building, seen from the side, with everything you will add in the next parts already in place. The numbers along the bottom are Z positions.

![A drawing of the finished first level from the side, with Z positions along the bottom](../images/your-first-3d-game/layout-level-1.png)

And this is the same level from above the start, the way it opens up in front of the player:

![A drawing of the finished first level, seen from behind the start](../images/your-first-3d-game/layout-overview.png)

You can already add some decoration. Drag in `tree.glb` and `flowers.glb` and put a few of each on the islands. The grass of the first three islands is at Y = 1 and that of the last one at `1.75`. A tree without a collider can be walked through, which is fine for things that stand at the edge.

## Write the script that keeps the score

The next thing is a script that belongs to no actor at all. Coins and lives have to be remembered while the player moves from one level to the next, but loading a scene throws the old scene away, along with every actor and script in it. Mikoto has a kind of script for this, called a **game instance subsystem**. The engine creates one of each when you press Play, keeps it until you stop, and does not touch it when scenes change. You do not add it to an actor and there is no setting to switch on. It is enough that the script exists.

To create a script, press **Add** in the Explorer, open **Script**, and choose your language: **Native (C++)**, **C# script** or **Lua script**. Call this one `PlatformerGame`. The editor puts it in the right folder by itself, which is `Assets/Scripts/CSharp`, `Assets/Scripts/Lua` or `Assets/Scripts/Cpp`. The name of the file must be the same as the name of the class inside it. For C++ you get two files, a header ending in `.hh` and a source file ending in `.cpp`. Open the script from the Explorer, delete what the template put there, and replace it with this:

![The Explorer's Add menu open at Script, showing the three languages](../images/your-first-3d-game/08-create-script.png)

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

The player is made of two actors, one inside the other. The outer one is what the game moves around and tests for collisions, and the inner one is the model you see. Keeping them apart is a habit worth having. The model can be exchanged, scaled or hidden without disturbing how the character moves, and in a moment the script will use exactly that to make the player blink.

Create an empty actor, name it `Player`, and set its **Translation** to `0, 1.05, 1.5` and its **Rotation** to `0, 180, 0`. The grass is at Y = 1, so this puts the player just above it. The half turn makes it look down the level, because Kenney's characters face towards positive Z when they are not turned.

Drag `character-oobi.glb` from the Explorer into the scene view. Rename the new actor to `Visual`, with exactly that spelling, because the script looks for it, and drag it onto `Player` in the Hierarchy. Then set its **Translation** to `0, 0, 0`, its **Rotation** to `0, 0, 0` and its **Scale** to `1.5, 1.5, 1.5`, which makes the astronaut a bit under a metre and a half tall. In its Inspector you will find an Animator. The editor added it, because the model has a skeleton, and under **Clip** you can look through the animations that came with it: `idle`, `walk`, `sprint`, `jump`, `fall` and many more.

![The Player with the Visual inside it, and the Animator with its list of clips](../images/your-first-3d-game/09-player-visual.png)

Select `Player`, the outer actor, and add **Physics > CharacterController**. This is a body made for characters. An ordinary rigid body would roll, slide and be knocked over, and you would spend your time fighting against that. A character controller goes where you tell it to, stops at walls, walks up small steps, stays on the ground when it goes downhill, and is carried along when it stands on something that moves. Set **Radius** to `0.3` and **Half Height** to `0.375`. Together they describe an upright capsule, and its height is twice the sum of the two, so 1.35 metres, the size of the astronaut. Its bottom is at the actor's position, which means the player's position is where its feet are. Set **Max Step Height** to `0.3`, and **Gravity Factor** to `1.6`. With real gravity a jump feels slow and floaty in a game like this, so most platform games make their characters fall faster than they should.

![The CharacterController component on the Player, with its capsule visible around the astronaut](../images/your-first-3d-game/10-character-controller.png)

Now give it a script. Create one called `Player`:

=== "C#"

    ```csharp title="Player.cs"
    using Mikoto;

    [RequireComponent(typeof(CharacterController))]
    public sealed class Player : Behaviour
    {
        [Tooltip("The camera. Forward means away from it.")]
        public Actor? View;

        [Tooltip("Metres per second.")]
        public float WalkSpeed = 4.0f;
        public float SprintSpeed = 6.5f;

        [Tooltip("Upward speed at the start of a jump.")]
        public float JumpSpeed = 6.0f;

        [Tooltip("Falling below this height costs a life.")]
        public float FallLimit = -8.0f;

        private const float SpeedResponse = 12.0f;
        private const float TurnResponse = 14.0f;
        private const float JumpMemory = 0.12f;
        private const float SafeSeconds = 1.5f;

        private CharacterController _body = null!;
        private Transform _visual = null!;
        private Animator _animator = null!;
        private Vector3 _visualScale;
        private Vector3 _spawn;
        private Vector3 _velocity;
        private float _jumpWanted;
        private float _bounce;
        private float _safeTime;
        private float _lastHeight;
        private float _angle;
        private string _clip = "";

        private static PlatformerGame? Game => GameInstance.GetSubsystem<PlatformerGame>();

        private void Start()
        {
            _body = GetComponent<CharacterController>()!;
            _visual = Transform.Find("Visual")!;
            _animator = _visual.GetComponent<Animator>()!;
            _visualScale = _visual.LocalScale;
            _spawn = Transform.Position;
            _angle = FindAngle(Transform.Forward);
        }

        private void Update()
        {
            // A menu stops the clock; the player waits with it.
            if (Time.TimeScale == 0.0f || View?.Transform is not Transform view)
            {
                return;
            }

            // The keys, turned so that up on the keyboard is away from the camera.
            Vector3 right = view.Right;
            Vector3 forward = new(right.Z, 0.0f, -right.X);
            Vector3 direction = right * Input.GetAxis("Horizontal") + forward * Input.GetAxis("Vertical");

            // Two keys at once must not be faster than one.
            if (direction.Magnitude > 1.0f)
            {
                direction = direction.Normalized;
            }

            bool moving = direction.Magnitude > 0.1f;
            bool sprinting = Input.GetKey(Key.LeftShift) || Input.GetGamepadButton(GamepadButton.West);
            Vector3 goal = direction * (sprinting ? SprintSpeed : WalkSpeed);
            _velocity += (goal - _velocity) * (1.0f - MathF.Exp(-SpeedResponse * Time.DeltaTime));

            if (moving)
            {
                Turn(direction);
            }

            _body.Move(_velocity, TakeJump());
            Animate(moving, sprinting);
            Blink();

            if (Transform.Position.Y < FallLimit)
            {
                Die();
            }
        }

        /// <summary>Called by enemies and hazards.</summary>
        public void Hurt()
        {
            if (_safeTime <= 0.0f)
            {
                Die();
            }
        }

        /// <summary>Called by an enemy the player landed on.</summary>
        public void Bounce(float speed) => _bounce = speed;

        // The upward speed to leave the ground with this frame, or zero.
        private float TakeJump()
        {
            _jumpWanted = Input.GetActionDown("Jump") ? JumpMemory : _jumpWanted - Time.DeltaTime;
            float speed = 0.0f;

            if (_bounce > 0.0f)
            {
                speed = _bounce;
            }
            else if (_jumpWanted > 0.0f && _body.IsGrounded)
            {
                speed = JumpSpeed;
                Game?.PlaySound("sfx_jump");
            }

            if (speed > 0.0f)
            {
                _bounce = 0.0f;
                _jumpWanted = 0.0f;
            }

            return speed;
        }

        private void Turn(Vector3 direction)
        {
            _angle += Mathf.DeltaAngle(_angle, FindAngle(direction)) * (1.0f - MathF.Exp(-TurnResponse * Time.DeltaTime));
            Transform.EulerAngles = new Vector3(0.0f, _angle, 0.0f);
        }

        // The turn, in degrees, that faces a direction on the ground.
        private static float FindAngle(Vector3 direction) => MathF.Atan2(direction.X, direction.Z) * Mathf.Rad2Deg;

        private void Animate(bool moving, bool sprinting)
        {
            float height = Transform.Position.Y;
            bool rising = height > _lastHeight;
            _lastHeight = height;

            string clip = !_body.IsGrounded ? (rising ? "jump" : "fall")
                : !moving ? "idle"
                : sprinting ? "sprint" : "walk";

            if (clip != _clip)
            {
                _animator.CrossFade(clip, 0.15f);
                _clip = clip;
            }
        }

        private void Blink()
        {
            _safeTime = MathF.Max(0.0f, _safeTime - Time.DeltaTime);
            bool hidden = _safeTime > 0.0f && (int)(_safeTime * 10.0f) % 2 == 0;
            _visual.LocalScale = hidden ? Vector3.Zero : _visualScale;
        }

        private void Die()
        {
            Game?.LoseLife();
            Game?.PlaySound("sfx_hurt");
            _safeTime = SafeSeconds;
            _velocity = Vector3.Zero;
            Transform.Position = _spawn;
        }
    }
    ```

=== "Lua"

    ```lua title="Player.lua"
    local SPEED_RESPONSE = 12
    local TURN_RESPONSE = 14
    local JUMP_MEMORY = 0.12
    local SAFE_SECONDS = 1.5

    -- The turn, in degrees, that faces a direction on the ground.
    local function findAngle( direction: Vector3 ): number
        return math.deg( math.atan2( direction.X, direction.Z ) )
    end

    local Player = {
        RequireComponent = { "CharacterController" },
        Properties = {
            View = { Type = "Actor", Tooltip = "The camera. Forward means away from it.", Order = 1 },
            WalkSpeed = { Default = 4, Tooltip = "Metres per second.", Order = 2 },
            SprintSpeed = { Default = 6.5, Order = 3 },
            JumpSpeed = { Default = 6, Tooltip = "Upward speed at the start of a jump.", Order = 4 },
            FallLimit = { Default = -8, Tooltip = "Falling below this height costs a life.", Order = 5 },
        },
    }

    function Player:Start()
        self.game = Game.InstanceActor:GetBehaviour( "PlatformerGame" )
        self.body = self.Actor:GetComponent( "CharacterController" )
        self.visual = self.Transform:Find( "Visual" )
        self.animator = self.visual.Actor:GetComponent( "Animator" )
        self.visualScale = self.visual.LocalScale
        self.spawn = self.Transform.Position
        self.angle = findAngle( self.Transform.Forward )
        self.velocity = Vector3.Zero
        self.jumpWanted = 0
        self.bounce = 0
        self.safeTime = 0
        self.lastHeight = self.spawn.Y
        self.clip = ""
    end

    function Player:Update()
        -- A menu stops the clock; the player waits with it.
        if Time.TimeScale == 0 or not self.View then
            return
        end

        -- The keys, turned so that up on the keyboard is away from the camera.
        local right = self.View.Transform.Right
        local forward = Vector3( right.Z, 0, -right.X )
        local direction = right * Input.GetAxis( "Horizontal" ) + forward * Input.GetAxis( "Vertical" )

        -- Two keys at once must not be faster than one.
        if direction.Magnitude > 1 then
            direction = direction.Normalized
        end

        local moving = direction.Magnitude > 0.1
        local sprinting = Input.GetKey( Key.LeftShift ) or Input.GetGamepadButton( GamepadButton.West )
        local goal = direction * ( if sprinting then self.SprintSpeed else self.WalkSpeed )
        self.velocity += ( goal - self.velocity ) * ( 1 - math.exp( -SPEED_RESPONSE * Time.DeltaTime ) )

        if moving then
            self:Turn( direction )
        end

        self.body:Move( self.velocity, self:TakeJump() )
        self:Animate( moving, sprinting )
        self:Blink()

        if self.Transform.Position.Y < self.FallLimit then
            self:Die()
        end
    end

    -- Called by enemies and hazards.
    function Player:Hurt()
        if self.safeTime <= 0 then
            self:Die()
        end
    end

    -- Called by an enemy the player landed on.
    function Player:Bounce( speed )
        self.bounce = speed
    end

    -- The upward speed to leave the ground with this frame, or zero.
    function Player:TakeJump()
        self.jumpWanted = if Input.GetActionDown( "Jump" ) then JUMP_MEMORY else self.jumpWanted - Time.DeltaTime
        local speed = 0

        if self.bounce > 0 then
            speed = self.bounce
        elseif self.jumpWanted > 0 and self.body.IsGrounded then
            speed = self.JumpSpeed
            self.game:PlaySound( "sfx_jump" )
        end

        if speed > 0 then
            self.bounce = 0
            self.jumpWanted = 0
        end

        return speed
    end

    function Player:Turn( direction )
        local turn = Mathf.DeltaAngle( self.angle, findAngle( direction ) )
        self.angle += turn * ( 1 - math.exp( -TURN_RESPONSE * Time.DeltaTime ) )
        self.Transform.EulerAngles = Vector3( 0, self.angle, 0 )
    end

    function Player:Animate( moving, sprinting )
        local height = self.Transform.Position.Y
        local rising = height > self.lastHeight
        self.lastHeight = height

        local clip = "idle"

        if not self.body.IsGrounded then
            clip = if rising then "jump" else "fall"
        elseif moving then
            clip = if sprinting then "sprint" else "walk"
        end

        if clip ~= self.clip then
            self.animator:CrossFade( clip, 0.15 )
            self.clip = clip
        end
    end

    function Player:Blink()
        self.safeTime = math.max( 0, self.safeTime - Time.DeltaTime )
        local hidden = self.safeTime > 0 and math.floor( self.safeTime * 10 ) % 2 == 0
        self.visual.LocalScale = if hidden then Vector3.Zero else self.visualScale
    end

    function Player:Die()
        self.game:LoseLife()
        self.game:PlaySound( "sfx_hurt" )
        self.safeTime = SAFE_SECONDS
        self.velocity = Vector3.Zero
        self.Transform.Position = self.spawn
    end

    return Player
    ```

=== "C++"

    ```cpp title="Player.hh"
    #ifndef PLAYER_HH
    #define PLAYER_HH

    #include <optional>
    #include <string>

    #include <MikotoScript.hh>

    MKT_CLASS( RequireComponent = ( "CharacterController" ) )
    class Player final : public mikoto::script::Behaviour {
        MKT_GENERATED_BODY()

    public:
        auto Start() -> void override;
        auto Update() -> void override;

        // Called by enemies and hazards.
        auto Hurt() -> void;

        // Called by an enemy the player landed on.
        auto Bounce( float speed ) -> void;

        MKT_PROPERTY( Tooltip = "The camera. Forward means away from it." )
        std::optional<mikoto::script::Actor> View{};

        MKT_PROPERTY( Tooltip = "Metres per second." )
        float WalkSpeed{ 4.0f };

        MKT_PROPERTY()
        float SprintSpeed{ 6.5f };

        MKT_PROPERTY( Tooltip = "Upward speed at the start of a jump." )
        float JumpSpeed{ 6.0f };

        MKT_PROPERTY( Tooltip = "Falling below this height costs a life." )
        float FallLimit{ -8.0f };

    private:
        // The upward speed to leave the ground with this frame, or zero.
        auto TakeJump() -> float;

        auto Turn( const mikoto::script::Vector3 &direction ) -> void;
        auto Animate( bool moving, bool sprinting ) -> void;
        auto Blink() -> void;
        auto Die() -> void;

        std::optional<mikoto::script::CharacterController> mBody{};
        std::optional<mikoto::script::Transform> mVisual{};
        std::optional<mikoto::script::Animator> mAnimator{};
        mikoto::script::Vector3 mVisualScale{};
        mikoto::script::Vector3 mSpawn{};
        mikoto::script::Vector3 mVelocity{};
        float mJumpWanted{};
        float mBounce{};
        float mSafeTime{};
        float mLastHeight{};
        float mAngle{};
        std::string mClip{};
    };

    #endif// PLAYER_HH
    ```

    ```cpp title="Player.cpp"
    #include "Player.hh"

    #include <algorithm>
    #include <cmath>

    #include "PlatformerGame.hh"

    using namespace mikoto::script;

    static constexpr float kSpeedResponse{ 12.0f };
    static constexpr float kTurnResponse{ 14.0f };
    static constexpr float kJumpMemory{ 0.12f };
    static constexpr float kSafeSeconds{ 1.5f };

    // The turn, in degrees, that faces a direction on the ground.
    static auto FindAngle( const Vector3 &direction ) -> float {
        return std::atan2( direction.mX, direction.mZ ) * Mathf::Rad2Deg;
    }

    auto Player::Start() -> void {
        mBody = GetActor().GetComponent<CharacterController>();
        mVisual = GetTransform().Find( "Visual" );
        mSpawn = GetTransform().GetPosition();
        mAngle = FindAngle( GetTransform().GetForward() );

        if ( mVisual ) {
            mVisualScale = mVisual->GetLocalScale();
            mAnimator = mVisual->GetActor().GetComponent<Animator>();
        }
    }

    auto Player::Update() -> void {
        const auto view{ View ? View->GetTransform() : std::nullopt };

        // A menu stops the clock; the player waits with it.
        if ( Time::GetTimeScale() == 0.0f || !view || !mBody ) {
            return;
        }

        // The keys, turned so that up on the keyboard is away from the camera.
        const auto right{ view->GetRight() };
        const Vector3 forward{ right.mZ, 0.0f, -right.mX };
        auto direction{ right * Input::GetAxis( "Horizontal" ) + forward * Input::GetAxis( "Vertical" ) };

        // Two keys at once must not be faster than one.
        if ( Magnitude( direction ) > 1.0f ) {
            direction = Normalize( direction );
        }

        const bool moving{ Magnitude( direction ) > 0.1f };
        const bool sprinting{ Input::GetKey( Key::eLeftShift ) || Input::GetGamepadButton( GamepadButton::eWest ) };
        const auto goal{ direction * ( sprinting ? SprintSpeed : WalkSpeed ) };
        mVelocity += ( goal - mVelocity ) * ( 1.0f - std::exp( -kSpeedResponse * Time::GetDeltaTime() ) );

        if ( moving ) {
            Turn( direction );
        }

        mBody->Move( mVelocity, TakeJump() );
        Animate( moving, sprinting );
        Blink();

        if ( GetTransform().GetPosition().mY < FallLimit ) {
            Die();
        }
    }

    auto Player::Hurt() -> void {
        if ( mSafeTime <= 0.0f ) {
            Die();
        }
    }

    auto Player::Bounce( float speed ) -> void {
        mBounce = speed;
    }

    auto Player::TakeJump() -> float {
        mJumpWanted = Input::GetActionDown( "Jump" ) ? kJumpMemory : mJumpWanted - Time::GetDeltaTime();
        float speed{};

        if ( mBounce > 0.0f ) {
            speed = mBounce;
        }
        else if ( mJumpWanted > 0.0f && mBody->GetIsGrounded() ) {
            speed = JumpSpeed;

            if ( auto *game{ GetSubsystem<PlatformerGame>() } ) {
                game->PlaySound( "sfx_jump" );
            }
        }

        if ( speed > 0.0f ) {
            mBounce = 0.0f;
            mJumpWanted = 0.0f;
        }

        return speed;
    }

    auto Player::Turn( const Vector3 &direction ) -> void {
        mAngle += Mathf::DeltaAngle( mAngle, FindAngle( direction ) ) * ( 1.0f - std::exp( -kTurnResponse * Time::GetDeltaTime() ) );
        GetTransform().SetEulerAngles( Vector3{ 0.0f, mAngle, 0.0f } );
    }

    auto Player::Animate( bool moving, bool sprinting ) -> void {
        const auto height{ GetTransform().GetPosition().mY };
        const bool rising{ height > mLastHeight };
        mLastHeight = height;

        std::string clip{ "idle" };

        if ( !mBody->GetIsGrounded() ) {
            clip = rising ? "jump" : "fall";
        }
        else if ( moving ) {
            clip = sprinting ? "sprint" : "walk";
        }

        if ( clip != mClip && mAnimator ) {
            mAnimator->CrossFade( clip, 0.15f );
            mClip = clip;
        }
    }

    auto Player::Blink() -> void {
        mSafeTime = std::max( 0.0f, mSafeTime - Time::GetDeltaTime() );
        const bool hidden{ mSafeTime > 0.0f && static_cast<int>( mSafeTime * 10.0f ) % 2 == 0 };

        if ( mVisual ) {
            mVisual->SetLocalScale( hidden ? Vector3{} : mVisualScale );
        }
    }

    auto Player::Die() -> void {
        if ( auto *game{ GetSubsystem<PlatformerGame>() } ) {
            game->LoseLife();
            game->PlaySound( "sfx_hurt" );
        }

        mSafeTime = kSafeSeconds;
        mVelocity = Vector3{};
        GetTransform().SetPosition( mSpawn );
    }
    ```

The longest of the scripts is also the one with the most to learn from, so let us go through it. `Input.GetAxis` gives a number from -1 to 1, and **Horizontal** and **Vertical** already understand ++w++ ++a++ ++s++ ++d++, the arrow keys and a gamepad stick. They are *input actions* that every new project has, and you can see and change them in **Edit > Preferences...**, on the **Assets** page under **Input actions**.

In a 2D game, right is always right. In 3D it depends on where the camera is, and players expect the up key to mean *away from me*, whatever direction that is in the world. So the script asks the camera which way its right side points. The forward direction on the ground is a quarter turn from that, and swapping the two numbers with one minus sign is all it takes to get it. The two keys are then added together, and if both are pressed the result is brought back to a length of one, because otherwise running diagonally would be faster than running straight.

The speed does not change at once. Each frame it covers a part of the way to the speed you asked for, which takes about a tenth of a second and is enough to make the astronaut feel as if it had some weight. `Turn` does the same for the direction it faces. This way of moving a value a little closer each frame is used three times in this game, and you will find it everywhere in games once you know it.

`_body.Move` passes the speed to the character controller, along with the upward speed for a jump or zero for none. You have to call it every frame. Gravity, walls and steps are the controller's business, so the script never has to think about them. The controller only jumps when it stands on something. If you press the button a moment before landing, which people do all the time, the press would be lost, and the game would feel as if it did not listen. `TakeJump` therefore remembers the press for a little over a tenth of a second and jumps as soon as the feet touch the ground.

`Animate` picks the clip that fits what the character is doing, and `CrossFade` blends from the old one to the new one over 0.15 seconds, so that the legs do not snap from one pose to the next. `Hurt` and `Bounce` are not used by the player itself. The hazards and enemies will call them later. When the player is hurt, it loses a life and goes back to where it started, and for a second and a half it blinks and cannot be hurt again. The blinking is done by shrinking the inner actor to nothing and back, which leaves the outer actor and its body alone.

To put the script on the player, select `Player`, press **Add component**, open **Scripting**, and choose your `Player` script. C# and C++ scripts only show up in this menu once they have been built without errors, so if yours is not there, look at the Compiler Status window first. The script's public fields appear in the Inspector. The first one, **View**, is empty and needs to know the camera: drag `Main camera` from the Hierarchy onto it. The others are numbers you can change without touching the code, even while the game is running. Changes you make while it runs are forgotten when you stop, so write down the ones you like.

![The Player script in the Inspector, with Main camera set as its View](../images/your-first-3d-game/11-player-script.png)

If you press **Play** now, the player already runs and jumps, but it leaves the picture at once, because the camera stays where it is. That comes next.

## Make the camera follow

The camera floats on an invisible string behind the player. The string has a length, and two angles say in which direction it points. Turning the camera means changing the angles, and everything else follows from them. Create a script called `FollowCamera`:

=== "C#"

    ```csharp title="FollowCamera.cs"
    using Mikoto;

    public sealed class FollowCamera : Behaviour
    {
        public Actor? Target;

        public float Distance = 7.0f;

        [Tooltip("Where the camera is around the player, in degrees.")]
        public float Yaw = 0.0f;

        [Tooltip("How far above the player it is, in degrees.")]
        public float Pitch = 25.0f;

        private const float DegreesPerPixel = 0.15f;
        private const float DegreesPerSecond = 140.0f;
        private const float FollowResponse = 10.0f;
        private const float WallMargin = 0.2f;

        private Vector3 _focus;

        private void Start() => _focus = FindFocus();

        private void LateUpdate()
        {
            if (Time.TimeScale == 0.0f)
            {
                return;
            }

            if (Input.GetMouseButton(MouseButton.Right))
            {
                Yaw -= Input.MouseDelta.X * DegreesPerPixel;
                Pitch += Input.MouseDelta.Y * DegreesPerPixel;
            }

            Yaw -= Input.GetAxis("LookX") * DegreesPerSecond * Time.DeltaTime;
            Pitch -= Input.GetAxis("LookY") * DegreesPerSecond * Time.DeltaTime;
            Pitch = Math.Clamp(Pitch, -5.0f, 70.0f);

            _focus += (FindFocus() - _focus) * (1.0f - MathF.Exp(-FollowResponse * Time.DeltaTime));

            // From the player to the camera, one metre long.
            float yaw = Yaw * Mathf.Deg2Rad;
            float pitch = Pitch * Mathf.Deg2Rad;
            Vector3 back = new(MathF.Sin(yaw) * MathF.Cos(pitch), MathF.Sin(pitch), MathF.Cos(yaw) * MathF.Cos(pitch));
            float distance = Distance;

            // Come closer when a part of the level is in the way.
            if (Physics.RaycastStatic(_focus, back, out RaycastHit hit, Distance))
            {
                distance = MathF.Max(0.5f, hit.Distance - WallMargin);
            }

            Transform.Position = _focus + back * distance;
            Transform.EulerAngles = new Vector3(-Pitch, Yaw, 0.0f);
        }

        // A point at the height of the player's head.
        private Vector3 FindFocus() => (Target?.Transform?.Position ?? Vector3.Zero) + Vector3.Up * 1.2f;
    }
    ```

=== "Lua"

    ```lua title="FollowCamera.lua"
    local DEGREES_PER_PIXEL = 0.15
    local DEGREES_PER_SECOND = 140
    local FOLLOW_RESPONSE = 10
    local WALL_MARGIN = 0.2

    local FollowCamera = {
        Properties = {
            Target = { Type = "Actor", Order = 1 },
            Distance = { Default = 7, Order = 2 },
            Yaw = { Default = 0, Tooltip = "Where the camera is around the player, in degrees.", Order = 3 },
            Pitch = { Default = 25, Tooltip = "How far above the player it is, in degrees.", Order = 4 },
        },
    }

    function FollowCamera:Start()
        self.focus = self:FindFocus()
    end

    function FollowCamera:LateUpdate()
        if Time.TimeScale == 0 then
            return
        end

        if Input.GetMouseButton( MouseButton.Right ) then
            self.Yaw -= Input.MouseDelta.X * DEGREES_PER_PIXEL
            self.Pitch += Input.MouseDelta.Y * DEGREES_PER_PIXEL
        end

        self.Yaw -= Input.GetAxis( "LookX" ) * DEGREES_PER_SECOND * Time.DeltaTime
        self.Pitch -= Input.GetAxis( "LookY" ) * DEGREES_PER_SECOND * Time.DeltaTime
        self.Pitch = math.clamp( self.Pitch, -5, 70 )

        self.focus += ( self:FindFocus() - self.focus ) * ( 1 - math.exp( -FOLLOW_RESPONSE * Time.DeltaTime ) )

        -- From the player to the camera, one metre long.
        local yaw = math.rad( self.Yaw )
        local pitch = math.rad( self.Pitch )
        local back = Vector3( math.sin( yaw ) * math.cos( pitch ), math.sin( pitch ), math.cos( yaw ) * math.cos( pitch ) )
        local distance = self.Distance

        -- Come closer when a part of the level is in the way.
        local found, hit = Physics.RaycastStatic( self.focus, back, self.Distance )

        if found then
            distance = math.max( 0.5, hit.Distance - WALL_MARGIN )
        end

        self.Transform.Position = self.focus + back * distance
        self.Transform.EulerAngles = Vector3( -self.Pitch, self.Yaw, 0 )
    end

    -- A point at the height of the player's head.
    function FollowCamera:FindFocus()
        local feet = if self.Target then self.Target.Transform.Position else Vector3.Zero
        return feet + Vector3.Up * 1.2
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
        auto Start() -> void override;
        auto LateUpdate() -> void override;

        MKT_PROPERTY()
        std::optional<mikoto::script::Actor> Target{};

        MKT_PROPERTY()
        float Distance{ 7.0f };

        MKT_PROPERTY( Tooltip = "Where the camera is around the player, in degrees." )
        float Yaw{};

        MKT_PROPERTY( Tooltip = "How far above the player it is, in degrees." )
        float Pitch{ 25.0f };

    private:
        // A point at the height of the player's head.
        auto FindFocus() const -> mikoto::script::Vector3;

        mikoto::script::Vector3 mFocus{};
    };

    #endif// FOLLOWCAMERA_HH
    ```

    ```cpp title="FollowCamera.cpp"
    #include "FollowCamera.hh"

    #include <algorithm>
    #include <cmath>

    using namespace mikoto::script;

    static constexpr float kDegreesPerPixel{ 0.15f };
    static constexpr float kDegreesPerSecond{ 140.0f };
    static constexpr float kFollowResponse{ 10.0f };
    static constexpr float kWallMargin{ 0.2f };

    auto FollowCamera::Start() -> void {
        mFocus = FindFocus();
    }

    auto FollowCamera::LateUpdate() -> void {
        if ( Time::GetTimeScale() == 0.0f ) {
            return;
        }

        if ( Input::GetMouseButton( MouseButton::eRight ) ) {
            Yaw -= Input::GetMouseDelta().mX * kDegreesPerPixel;
            Pitch += Input::GetMouseDelta().mY * kDegreesPerPixel;
        }

        Yaw -= Input::GetAxis( "LookX" ) * kDegreesPerSecond * Time::GetDeltaTime();
        Pitch -= Input::GetAxis( "LookY" ) * kDegreesPerSecond * Time::GetDeltaTime();
        Pitch = std::clamp( Pitch, -5.0f, 70.0f );

        mFocus += ( FindFocus() - mFocus ) * ( 1.0f - std::exp( -kFollowResponse * Time::GetDeltaTime() ) );

        // From the player to the camera, one metre long.
        const auto yaw{ Yaw * Mathf::Deg2Rad };
        const auto pitch{ Pitch * Mathf::Deg2Rad };
        const Vector3 back{ std::sin( yaw ) * std::cos( pitch ), std::sin( pitch ), std::cos( yaw ) * std::cos( pitch ) };
        auto distance{ Distance };

        // Come closer when a part of the level is in the way.
        if ( RaycastHit hit{}; Physics::RaycastStatic( mFocus, back, hit, Distance ) ) {
            distance = std::max( 0.5f, hit.mDistance - kWallMargin );
        }

        GetTransform().SetPosition( mFocus + back * distance );
        GetTransform().SetEulerAngles( Vector3{ -Pitch, Yaw, 0.0f } );
    }

    auto FollowCamera::FindFocus() const -> Vector3 {
        const auto target{ Target ? Target->GetTransform() : std::nullopt };
        return ( target ? target->GetPosition() : Vector3{} ) + Vector3{ 0.0f, 1.2f, 0.0f };
    }
    ```

**Yaw** is the angle around the player and **Pitch** is how far the camera is above it. Holding the right mouse button and moving the mouse changes both, and so does the right stick of a gamepad, through the input actions **LookX** and **LookY**. The pitch is kept between -5 and 70 degrees, so that the camera never goes over the player's head and turns everything upside down.

The script works out a direction from the two angles with a little trigonometry, one metre long and pointing from the player to the camera. Before it places the camera at the end of the string, it sends an invisible ray along it to see whether part of the level is in the way. If there is, the camera moves closer, to just in front of what was hit. Without this, an island behind the player could cover the whole screen.

It uses `LateUpdate` in place of `Update`. The engine runs every script's `Update` first and every `LateUpdate` after that, so by the time the camera looks for the player, the player has finished with this frame. The camera follows a point at the height of the head and not the feet, and it trails that point a little, which gives it a soft start and a soft stop.

Add the script to `Main camera`, and drag `Player` from the Hierarchy onto its **Target** field. The place where the camera stands in the editor does not matter any more, because the script moves it as soon as the game begins.

![The Follow Camera script on Main camera, with the Player set as its Target](../images/your-first-3d-game/12-follow-camera.png)

Save the scene and press **Play**, the green triangle above the scene view. Click once inside the view so that the keyboard goes to the game, and try it: ++w++ ++a++ ++s++ ++d++ or the arrow keys to walk, ++shift++ to sprint, ++space++ to jump, and the right mouse button to look around. Jump to the second island, and fall off once on purpose to see that you come back. Press the red square to stop.

![The game running with the player in the middle of a jump between two islands](../images/your-first-3d-game/13-first-play.png)

## Add a moving platform

Seven metres of nothing lie between the second and the third island. Drag `platform.glb` into the scene view, rename it to `Platform`, and set its **Translation** to `0, 0.8, -12.5` and its **Scale** to `2, 1, 2`. Its top is now level with the grass.

Add **Physics > Box collider** with **Half Extents** `0.5, 0.1, 0.5` and **Offset** `0, 0.1, 0`. The numbers look too small for a platform of two metres, but a collider is scaled together with its actor. Then add **Physics > Rigid body** and set its **Body Type** to **Kinematic**. There are three kinds of body. A static one never moves, a dynamic one is moved by the physics engine and can be pushed around, and a kinematic one is moved by you. It goes exactly where a script puts it, nothing can push it away, and the things that stand on it are carried along, which is just what a platform should do.

=== "C#"

    ```csharp title="Mover.cs"
    using Mikoto;

    public sealed class Mover : Behaviour
    {
        [Tooltip("How far it goes from where it starts, in metres.")]
        public Vector3 Offset = new(0.0f, 0.0f, -4.0f);

        [Tooltip("The time for a trip there and back.")]
        public float Seconds = 6.0f;

        private Vector3 _start;
        private float _time;

        private void Start() => _start = Transform.Position;

        private void Update()
        {
            _time += Time.DeltaTime;

            // From 0 to 1 and back, slowing down at both ends.
            float part = 0.5f - 0.5f * MathF.Cos(2.0f * MathF.PI * _time / Seconds);
            Transform.Position = _start + Offset * part;
        }
    }
    ```

=== "Lua"

    ```lua title="Mover.lua"
    local Mover = {
        Properties = {
            Offset = { Default = Vector3( 0, 0, -4 ), Tooltip = "How far it goes from where it starts, in metres.", Order = 1 },
            Seconds = { Default = 6, Tooltip = "The time for a trip there and back.", Order = 2 },
        },
    }

    function Mover:Start()
        self.start = self.Transform.Position
        self.time = 0
    end

    function Mover:Update()
        self.time += Time.DeltaTime

        -- From 0 to 1 and back, slowing down at both ends.
        local part = 0.5 - 0.5 * math.cos( 2 * math.pi * self.time / self.Seconds )
        self.Transform.Position = self.start + self.Offset * part
    end

    return Mover
    ```

=== "C++"

    ```cpp title="Mover.hh"
    #ifndef MOVER_HH
    #define MOVER_HH

    #include <MikotoScript.hh>

    MKT_CLASS()
    class Mover final : public mikoto::script::Behaviour {
        MKT_GENERATED_BODY()

    public:
        auto Start() -> void override;
        auto Update() -> void override;

        MKT_PROPERTY( Tooltip = "How far it goes from where it starts, in metres." )
        mikoto::script::Vector3 Offset{ 0.0f, 0.0f, -4.0f };

        MKT_PROPERTY( Tooltip = "The time for a trip there and back." )
        float Seconds{ 6.0f };

    private:
        mikoto::script::Vector3 mStart{};
        float mTime{};
    };

    #endif// MOVER_HH
    ```

    ```cpp title="Mover.cpp"
    #include "Mover.hh"

    #include <cmath>
    #include <numbers>

    using namespace mikoto::script;

    auto Mover::Start() -> void {
        mStart = GetTransform().GetPosition();
    }

    auto Mover::Update() -> void {
        mTime += Time::GetDeltaTime();

        // From 0 to 1 and back, slowing down at both ends.
        const auto part{ 0.5f - 0.5f * std::cos( 2.0f * std::numbers::pi_v<float> * mTime / Seconds ) };
        GetTransform().SetPosition( mStart + Offset * part );
    }
    ```

The script remembers where the actor started and moves it from there to **Offset** and back. The cosine gives a number that glides from 0 to 1 and back again, slowing down at both ends, so the platform does not turn round with a jerk, and the player has a moment of calm in which to step on and off. Add it to `Platform` and leave the values as they are: four metres towards negative Z, and six seconds for the whole trip. Press **Play** and ride it across.

![The Platform with its kinematic rigid body, box collider and Mover script](../images/your-first-3d-game/14-platform.png)

You have now written a script that knows nothing about platforms. It moves whatever it is put on. In a moment it will move a saw, and in the second level a lift.

## Add coins

Drag `coin-gold.glb` into the scene view, rename it to `Coin`, and set its **Translation** to `-1.2, 1.3, -1`. Add **Physics > Sphere collider** with **Radius** `0.4` and **Offset** `0, 0.2, 0`, and turn **Trigger** on. A trigger is a collider that nothing bumps into. Things pass straight through it, and the engine tells its script that they did. Without that switch the coin would be a small invisible ball in the way. The sphere is twice as big as the coin, because in 3D it is hard to judge exactly where a thing is, and players are thankful when a near miss still counts. Since the coin is going to turn, add a **Rigid body** with **Body Type** set to **Kinematic** as well.

=== "C#"

    ```csharp title="Coin.cs"
    using Mikoto;

    public sealed class Coin : Behaviour
    {
        public int Value = 1;

        public float DegreesPerSecond = 120.0f;

        private void Update() => Transform.Rotate(new Vector3(0.0f, DegreesPerSecond * Time.DeltaTime, 0.0f));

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
            Value = { Type = "Int", Default = 1, Order = 1 },
            DegreesPerSecond = { Default = 120, Order = 2 },
        },
    }

    function Coin:Update()
        self.Transform:Rotate( Vector3( 0, self.DegreesPerSecond * Time.DeltaTime, 0 ) )
    end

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
        auto Update() -> void override;
        auto OnTriggerEnter( const mikoto::script::Collider &other ) -> void override;

        MKT_PROPERTY()
        int Value{ 1 };

        MKT_PROPERTY()
        float DegreesPerSecond{ 120.0f };
    };

    #endif// COIN_HH
    ```

    ```cpp title="Coin.cpp"
    #include "Coin.hh"

    #include "PlatformerGame.hh"
    #include "Player.hh"

    using namespace mikoto::script;

    auto Coin::Update() -> void {
        GetTransform().Rotate( Vector3{ 0.0f, DegreesPerSecond * Time::GetDeltaTime(), 0.0f } );
    }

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

`Update` turns the coin a little each frame, which makes it easier to notice. `OnTriggerEnter` is called by the engine when something enters the trigger, and `other` is the collider that came in. The script checks that the visitor really has the `Player` script on it, adds to the count, plays a sound and switches its own actor off, which makes the coin disappear. **Value** is a field, so a jewel worth five coins would be the same script on another model with another number.

![The Coin with its sphere collider set to Trigger, its kinematic body and its script](../images/your-first-3d-game/15-coin.png)

When the first coin is complete, select it and press ++ctrl+d++ to duplicate it, and move the copy. Finish the first one before you copy it, because each copy is on its own afterwards, and a change to one does not reach the others. These places lead the player through the level, but you can put them wherever you like:

| Where | Translation of each coin |
|---|---|
| On the first island | `-1.2, 1.3, -1` and `1.2, 1.3, -1` |
| On the second island | `-1.2, 1.3, -8` and `1.2, 1.3, -8` |
| Above the moving platform | `0, 1.7, -14.5` |
| On the third island | `0, 1.3, -19` and `0, 1.3, -23.5` |
| On the last island | `0, 2.05, -26.8` |

If you would like your Hierarchy tidy, create an empty actor called `Coins` at `0, 0, 0` and drag all the coins onto it.

## Add spikes and a saw

Two things on these islands hurt, and both use the same script. Drag in `spike-block.glb`, rename it to `Spikes`, and place it at `0, 1, -8`, in the middle of the second island between its two coins. Add a **Box collider** with **Half Extents** `0.45, 0.45, 0.45` and **Offset** `0, 0.5, 0`, and turn **Trigger** on.

=== "C#"

    ```csharp title="Hazard.cs"
    using Mikoto;

    public sealed class Hazard : Behaviour
    {
        private void OnTriggerEnter(Collider other) => other.Actor.GetComponent<Player>()?.Hurt();
    }
    ```

=== "Lua"

    ```lua title="Hazard.lua"
    local Hazard = {}

    function Hazard:OnTriggerEnter( other )
        local player = other.Actor:GetBehaviour( "Player" )

        if player then
            player:Hurt()
        end
    end

    return Hazard
    ```

=== "C++"

    ```cpp title="Hazard.hh"
    #ifndef HAZARD_HH
    #define HAZARD_HH

    #include <MikotoScript.hh>

    MKT_CLASS()
    class Hazard final : public mikoto::script::Behaviour {
        MKT_GENERATED_BODY()

    public:
        auto OnTriggerEnter( const mikoto::script::Collider &other ) -> void override;
    };

    #endif// HAZARD_HH
    ```

    ```cpp title="Hazard.cpp"
    #include "Hazard.hh"

    #include "Player.hh"

    using namespace mikoto::script;

    auto Hazard::OnTriggerEnter( const Collider &other ) -> void {
        if ( auto *player{ GetBehaviour<Player>( other.GetActor() ) } ) {
            player->Hurt();
        }
    }
    ```

All it does is find the `Player` script on whatever came in and call `Hurt`. The player decides what being hurt means. Keep it that way when you add more dangers later, and there will still be only one place that knows about lives and blinking.

For the saw, drag in `saw.glb`, rename it to `Saw`, and place it at `-1.4, 2.2, -28`, on the last island. Add a **Sphere collider** with **Radius** `0.4` and **Trigger** on, and a **Rigid body** with **Body Type** set to **Kinematic**, since this one moves. Then add two scripts to it: `Hazard`, and the `Mover` you wrote for the platform. Set the mover's **Offset** to `2.8, 0, 0` and its **Seconds** to `3`, and the saw sweeps from one side of the island to the other. You got a new enemy without writing a line, only by putting two small scripts on the same actor. That is the main reason to write scripts that do one thing each.

![The Saw with its two scripts, Hazard and Mover](../images/your-first-3d-game/16-saw.png)

## Add an enemy

The third island is guarded by another astronaut, who walks from one edge to the other. Running into it costs a life, and landing on top of it flattens it. It is built like the player, with an outer actor for the game and an inner one for the model. Create an empty actor called `Enemy` at `0, 1, -21.5` and set its **Rotation** to `0, 90, 0`, so that it walks across the island and not along it. Drag in `character-oozi.glb`, rename it to `Visual`, drag it onto `Enemy`, and set its **Translation** and **Rotation** to `0, 0, 0` and its **Scale** to `1.5, 1.5, 1.5`.

Select `Enemy` and add a **Rigid body** with **Body Type** set to **Kinematic**, and a **Box collider** with **Half Extents** `0.35, 0.6, 0.35` and **Offset** `0, 0.6, 0`. This time leave **Trigger** off, because the player has to be able to land on it.

=== "C#"

    ```csharp title="Enemy.cs"
    using Mikoto;

    [RequireComponent(typeof(Rigidbody))]
    public sealed class Enemy : Behaviour
    {
        public float Speed = 1.5f;

        private Transform _visual = null!;
        private bool _flat;

        private void Start()
        {
            _visual = Transform.Find("Visual")!;
            _visual.GetComponent<Animator>()?.CrossFade("walk", 0.0f);
        }

        private void Update()
        {
            if (_flat)
            {
                return;
            }

            // Turn around at a wall, or where the ground ends.
            Vector3 middle = Transform.Position + new Vector3(0.0f, 0.5f, 0.0f);
            bool wall = Physics.RaycastStatic(middle, Transform.Forward, out _, 0.7f);
            bool ground = Physics.RaycastStatic(middle + Transform.Forward * 0.7f, Vector3.Down, out _, 1.0f);

            if (wall || !ground)
            {
                Transform.Rotate(new Vector3(0.0f, 180.0f, 0.0f));
            }

            Transform.Position += Transform.Forward * (Speed * Time.DeltaTime);
        }

        private void OnCollisionEnter(Collision collision)
        {
            var player = collision.Actor?.GetComponent<Player>();

            if (player is null || _flat)
            {
                return;
            }

            // The player's position is its feet: high up means it landed on top.
            if (player.Transform.Position.Y > Transform.Position.Y + 0.9f)
            {
                player.Bounce(7.0f);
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
            Vector3 scale = _visual.LocalScale;
            _visual.LocalScale = new Vector3(scale.X, scale.Y * 0.2f, scale.Z);
            GameInstance.GetSubsystem<PlatformerGame>()?.PlaySound("sfx_bump");
            Actor.Destroy(Actor, 0.5f);
        }
    }
    ```

=== "Lua"

    ```lua title="Enemy.lua"
    local Enemy = {
        RequireComponent = { "Rigidbody" },
        Properties = {
            Speed = { Default = 1.5 },
        },
    }

    function Enemy:Start()
        self.visual = self.Transform:Find( "Visual" )
        self.visual.Actor:GetComponent( "Animator" ):CrossFade( "walk", 0 )
        self.flat = false
    end

    function Enemy:Update()
        if self.flat then
            return
        end

        -- Turn around at a wall, or where the ground ends.
        local middle = self.Transform.Position + Vector3( 0, 0.5, 0 )
        local ahead = middle + self.Transform.Forward * 0.7
        local wall = Physics.RaycastStatic( middle, self.Transform.Forward, 0.7 )
        local ground = Physics.RaycastStatic( ahead, Vector3.Down, 1 )

        if wall or not ground then
            self.Transform:Rotate( Vector3( 0, 180, 0 ) )
        end

        self.Transform.Position += self.Transform.Forward * ( self.Speed * Time.DeltaTime )
    end

    function Enemy:OnCollisionEnter( collision )
        local player = collision.Actor and collision.Actor:GetBehaviour( "Player" )

        if not player or self.flat then
            return
        end

        -- The player's position is its feet: high up means it landed on top.
        if player.Transform.Position.Y > self.Transform.Position.Y + 0.9 then
            player:Bounce( 7 )
            self:Squash()
        else
            player:Hurt()
        end
    end

    function Enemy:Squash()
        self.flat = true
        local scale = self.visual.LocalScale
        self.visual.LocalScale = Vector3( scale.X, scale.Y * 0.2, scale.Z )
        Game.InstanceActor:GetBehaviour( "PlatformerGame" ):PlaySound( "sfx_bump" )
        Actor.Destroy( self.Actor, 0.5 )
    end

    return Enemy
    ```

=== "C++"

    ```cpp title="Enemy.hh"
    #ifndef ENEMY_HH
    #define ENEMY_HH

    #include <optional>

    #include <MikotoScript.hh>

    MKT_CLASS( RequireComponent = ( "Rigidbody" ) )
    class Enemy final : public mikoto::script::Behaviour {
        MKT_GENERATED_BODY()

    public:
        auto Start() -> void override;
        auto Update() -> void override;
        auto OnCollisionEnter( const mikoto::script::Collision &collision ) -> void override;

        MKT_PROPERTY()
        float Speed{ 1.5f };

    private:
        auto Squash() -> void;

        std::optional<mikoto::script::Transform> mVisual{};
        bool mFlat{};
    };

    #endif// ENEMY_HH
    ```

    ```cpp title="Enemy.cpp"
    #include "Enemy.hh"

    #include "PlatformerGame.hh"
    #include "Player.hh"

    using namespace mikoto::script;

    static constexpr Vector3 kStraightDown{ 0.0f, -1.0f, 0.0f };

    auto Enemy::Start() -> void {
        mVisual = GetTransform().Find( "Visual" );

        if ( auto animator{ mVisual ? mVisual->GetActor().GetComponent<Animator>() : std::nullopt } ) {
            animator->CrossFade( "walk", 0.0f );
        }
    }

    auto Enemy::Update() -> void {
        if ( mFlat ) {
            return;
        }

        // Turn around at a wall, or where the ground ends.
        const auto middle{ GetTransform().GetPosition() + Vector3{ 0.0f, 0.5f, 0.0f } };
        const auto ahead{ middle + GetTransform().GetForward() * 0.7f };
        RaycastHit hit{};
        const bool wall{ Physics::RaycastStatic( middle, GetTransform().GetForward(), hit, 0.7f ) };
        const bool ground{ Physics::RaycastStatic( ahead, kStraightDown, hit, 1.0f ) };

        if ( wall || !ground ) {
            GetTransform().Rotate( Vector3{ 0.0f, 180.0f, 0.0f } );
        }

        GetTransform().SetPosition( GetTransform().GetPosition() + GetTransform().GetForward() * ( Speed * Time::GetDeltaTime() ) );
    }

    auto Enemy::OnCollisionEnter( const Collision &collision ) -> void {
        auto *player{ GetBehaviour<Player>( Actor{ collision.mActor } ) };

        if ( !player || mFlat ) {
            return;
        }

        // The player's position is its feet: high up means it landed on top.
        if ( player->GetTransform().GetPosition().mY > GetTransform().GetPosition().mY + 0.9f ) {
            player->Bounce( 7.0f );
            Squash();
        }
        else {
            player->Hurt();
        }
    }

    auto Enemy::Squash() -> void {
        mFlat = true;

        if ( mVisual ) {
            auto scale{ mVisual->GetLocalScale() };
            scale.mY *= 0.2f;
            mVisual->SetLocalScale( scale );
        }

        if ( auto *game{ GetSubsystem<PlatformerGame>() } ) {
            game->PlaySound( "sfx_bump" );
        }

        const auto self{ GetActor() };
        Actor::Destroy( &self, 0.5f );
    }
    ```

The enemy decides where to go with two rays that only see things that never move. One looks forward for a wall, and the other looks down at the spot just ahead. If there is a wall in the way, or no ground to step on, it turns round. This means you can put an enemy on any island of any size, and it will stay there without being told where the edges are. `Transform.Forward` is the direction the actor faces, so after a half turn the same line of code takes it back the other way.

`OnCollisionEnter` is the partner of `OnTriggerEnter` for solid shapes. When the player and the enemy touch, the script compares their heights. Both have their position at their feet, so if the player's feet are almost as high as the enemy's head, the player must have come from above. In that case the player bounces off, the model is pressed flat, and half a second later the actor is removed from the scene. In every other case the player is hurt.

Add the script, press **Play**, ride over to the third island, and try to land on it.

![The Enemy with its rigid body, box collider and script, standing on the third island](../images/your-first-3d-game/17-enemy.png)

## Add the flag

The level ends at a flag. Drag in `flag.glb`, rename it to `Flag`, and set its **Translation** to `0, 1.75, -31` and its **Scale** to `1.5, 1.5, 1.5`, so that it can be seen from far away. Add a **Box collider** with **Half Extents** `0.5, 0.6, 0.5` and **Offset** `0, 0.5, 0`, turn **Trigger** on, and add this script:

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

![The Flag on the last island](../images/your-first-3d-game/18-flag.png)

## Add the sounds

Your scripts have been asking for sounds all along, and nobody has answered. Right-click the Hierarchy and choose **Audio > Audio source**, and rename the new actor to `Sounds`, with a capital S, since the script looks for exactly that name. You do not have to choose a clip, because the script does so each time. In the component, make sure **3D headphone spatialization** is off, so that every sound is equally loud wherever the actor is. Then select the `Main camera` actor and add **Audio > Audio listener** to it, which is the ear of the game.

Press **Play**, and jumping, coins, spikes and enemies should all make a sound. There is only one source, so a new sound cuts off the one before it. In a game this size that is hardly noticeable. When it starts to bother you, make a second source for the sounds that should never be cut off.

![The Sounds actor with its audio source](../images/your-first-3d-game/19-sounds.png)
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

White text on a bright sky is hard to read, so give `Coins` and `Lives` an **Outline width** of about `3`. Pick a dark **Color** for the panel, and lower its alpha a little if you want the level to show through. The names have to be spelled exactly as in the table, including the space in `Main button`.

![The Screen canvas with its widget list, and the panel visible over the level](../images/your-first-3d-game/20-canvas.png)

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

The game is stopped by setting `Time.TimeScale` to zero. That stops the clock that the physics, the animations, the platforms and the enemies run on, but `Update` is still called, which is how the menu can go on listening for clicks. It is also why the `Player` and `FollowCamera` scripts begin by checking for a time scale of zero.

Add the script to the `Screen` actor and leave **Next Level** empty for now. Press **Play**, collect some coins, press ++esc++, lose all your lives on the spikes, and reach the flag. The **Main menu** button will report an error, because there is no main menu yet. When all the rest works, you have a complete level.

![The pause menu open while the game is running](../images/your-first-3d-game/21-pause-menu.png)
## Make a second level

Everything the second level needs is already in the first one, so start from a copy. Save the scene, choose **File > Save Scene As...**, and save it as `Level 2.mktscn` in the same folder. The editor is now working on the new file, and the first level stays as it was.

This level climbs. It turns to the side for one island, goes up with a lift, and ends with a gap that can only be crossed by sprinting. It has five islands, so duplicate one of them, and then move everything to its new place. Delete coins you have too many of, and duplicate whatever is missing.

![A drawing of the finished second level from the side, with Z positions along the bottom](../images/your-first-3d-game/layout-level-2.png)

| Actor | Translation |
|---|---|
| Islands | `0, 0, 0` and `4, 0.5, -8` and `0, 1, -16` and `0, 3.5, -26` and `0, 3.5, -35.5` |
| Platform | `0, 1.8, -21` |
| Coins | `0, 1.3, -1.5` and `3, 1.8, -6.5` and `5, 1.8, -6.5` and `0, 2.3, -14` and `0, 2.3, -18` and `0, 5, -21` and `-1.2, 4.8, -25` and `1.2, 4.8, -25` and `0, 5.4, -30.8` and `0, 4.8, -33.3` |
| Spikes | `0, 2, -16` |
| Saw | `-1.4, 4.95, -27.5` |
| Enemies | `4, 1.5, -9` and `0, 4.5, -35` |
| Flag | `0, 4.5, -37.5` |

To turn the platform into a lift, select it and set the **Offset** of its `Mover` to `0, 2.5, 0`. It now goes from the height of the third island to that of the fourth. The trees and flowers from the first level will hang in the air in places, so move those too, or delete them.

Save the scene, then connect the two levels: open `Level 1.mktscn` again with **File > Open Scene**, select `Screen`, and set **Next Level** to `Assets/Scenes/Level 2.mktscn`. Save, press **Play**, and finish the first level. The button on the panel should now read *Next level* and take you to the second one, with your coins still counted. In the second level, leave **Next Level** empty, and it knows that it is the last.

![The second level in the scene view](../images/your-first-3d-game/22-level-2.png)

## Make the main menu

The main menu is a scene too, and it can also start as a copy. Open `Level 1`, choose **File > Save Scene As...** and save it as `Main Menu.mktscn`. Delete the player, the coins, the spikes, the saw and the flag. Keep the islands and the decoration, and also the platform and the enemy, because they go on moving by themselves and bring the picture behind the menu to life.

There is no player to follow any more, so remove the `FollowCamera` script from `Main camera` by right-clicking its header in the Inspector and choosing **Remove behaviour**. The camera now stays where you put it. A good place is a **Translation** of `6.5, 7.5, 8.5` with a **Rotation** of `-20, 20, 0`, which looks along the islands from above the start.

Select `Screen` and remove the `LevelScreen` script in the same way. Then remove its widgets with **Remove widget and children**, and add three new ones:

| Name | Type | Position | Size | Font size | Text |
|---|---|---|---|---|---|
| `Game title` | Text | `160, 200` | `1600, 140` | 110 | My Islands |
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

![The main menu running, with the islands behind it](../images/your-first-3d-game/23-main-menu.png)

## Give the game to someone

To play without the editor you use the **player**, a separate program called `MikotoRuntime` that is built together with the engine. It starts with the scene that belongs to the project, and that is the one you saved last. So open `Main Menu.mktscn`, save it once more with ++ctrl+s++, and then choose **File > Save Project**. If the wrong scene comes up when the game starts, this is the reason.

The menu entry for packaging in the editor is not finished yet, so this is done from a terminal. Open PowerShell in the folder that contains `MikotoRuntime.exe` and run this with your own paths. The second path is a folder that must not exist yet, outside your project:

```powershell
.\MikotoRuntime.exe --project C:\Projects\MyIslands\MyIslands.mktproj --package C:\Projects\MyIslandsGame
```

The new folder holds the player, the engine files it needs, and your project in a folder called `Game`. If your scripts are in **Lua**, it is ready.

If they are in **C#** or **C++**, there is one more step, because the packaged folder contains the source of your scripts but not the built version. Your project keeps the built version in a folder called `.cache`, and packaging leaves that folder out. For C#, copy the folder `.cache\Scripts\CSharp` from your project to the same place inside the package's `Game` folder. For C++, copy the file `.cache\Scripts\Native\MikotoScripts.mktnative` in the same way. A game with C# scripts also needs the .NET 10 runtime on the computer it is played on.

=== "C#"

    ```powershell
    $from = "C:\Projects\MyIslands\.cache\Scripts"
    $to = "C:\Projects\MyIslandsGame\Game\.cache\Scripts"
    New-Item -ItemType Directory -Force $to
    Copy-Item -Recurse "$from\CSharp" $to
    ```

=== "Lua"

    ```powershell
    # Nothing to copy.
    ```

=== "C++"

    ```powershell
    $from = "C:\Projects\MyIslands\.cache\Scripts\Native"
    $to = "C:\Projects\MyIslandsGame\Game\.cache\Scripts\Native"
    New-Item -ItemType Directory -Force $to
    Copy-Item "$from\MikotoScripts.mktnative" $to
    ```

Start `MikotoRuntime.exe` in the new folder to play. To share the game, zip the whole folder and send it. Try it on another computer first if you can, since that is where a forgotten file shows up.

![The finished game running in its own window](../images/your-first-3d-game/24-packaged-game.png)
## When something does not work

If a model has no colours, the `Textures` folder is not where the model looks for it. It has to be inside `GLB format`, beside the models, as it is in Kenney's kit.

If the player falls through an island, look for the box collider. It belongs on `Island`, the parent, and its **Trigger** must be off. If the player floats above the grass or sinks into it, compare the **Half Extents** and the **Offset** with the numbers above, and turn on **Physics > Collider Wireframes** to see where the shape really is.

If the player does not move at all, there are two usual reasons. Either the **View** field of its script is empty, and without a camera it does not know which way is forward, or the game does not hear the keyboard. Click inside the view after pressing Play, because the game only gets the keys while its view has the focus. If the player moves but the script reports an error when the game starts, check that the model inside it is called `Visual`.

If the platform moves but leaves the player behind, its **Body Type** is not set to **Kinematic**. If the coins are not counted and nothing hurts, a script is probably missing from an actor, **Trigger** is off, or the scripts are in different languages and cannot find each other. For everything else, open **Window > Panels** and find the **Console**. Errors in scripts are written there with the file and the line, and the first one is usually the one that matters.

You can also compare your project with a finished one. The editor comes with a demo called **Kenney_Platformer_3D**, built from the same kit, which you can open from **File > Default Projects**. It is written in C# and goes further than this tutorial, with springs, jewels, a level select and a settings screen.

## Where to go from here

The best next step is to change this game until it is yours. The kit has a `jewel.glb` that makes a good coin with a **Value** of 5, and a `heart.glb` that could give a life back, for which you would write a `GainLife` function next to `LoseLife` and a short script much like `Coin`. There are the same blocks in snow for a winter level, slopes, a conveyor belt, a chest and a key. There are also three more astronauts, and since the player's model is only the inner actor, you can exchange it without touching anything else.

Then build a third level by hand, starting with nothing but the island, and put its path into **Next Level** of the second one. You have everything you need for it now.
