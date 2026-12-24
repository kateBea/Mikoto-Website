# Scripts and messages

A script is a class that sits on an actor. Mikoto calls it a behaviour, and an actor can have as many of them as you like, written in any mix of the three languages. This page covers what is around the code you write: the messages the engine sends to a behaviour, the fields the Inspector shows, coroutines, data assets and the classes that hold the rules of a game.

## Behaviour

The smallest useful behaviour is a class with one message in it. In C# it derives from `Behaviour`, in Lua it is a table that the file returns, and in C++ it derives from `mikoto::script::Behaviour` and carries the two markers `MKT_CLASS` and `MKT_GENERATED_BODY`, which is how the engine learns about it. A C# class can live in a file of any name, a Lua behaviour is called what its file is called, and a C++ class has to be declared in a header.

=== "C#"

    ```csharp
    using Mikoto;

    public sealed class Spinner : Behaviour
    {
        public float Speed = 90.0f;

        private void Update()
        {
            Transform.Rotate(new Vector3(0, Speed * Time.DeltaTime, 0));
        }
    }
    ```

=== "Lua"

    ```lua
    local Spinner = {
        Properties = {
            Speed = { Default = 90 },
        },
    }

    function Spinner:Update()
        self.Transform:Rotate( Vector3( 0, self.Speed * Time.DeltaTime, 0 ) )
    end

    return Spinner
    ```

=== "C++"

    ```cpp
    #include <MikotoScript.hh>

    MKT_CLASS()
    class Spinner final : public mikoto::script::Behaviour {
        MKT_GENERATED_BODY()

    public:
        auto Update() -> void override {
            using namespace mikoto::script;
            GetTransform().Rotate( Vector3{ 0.0f, Speed * Time::GetDeltaTime(), 0.0f } );
        }

        MKT_PROPERTY()
        float Speed{ 90.0f };
    };
    ```

### Actor and Transform

Inside a behaviour you often need the actor it sits on, and even more often the place of that actor. `Actor` is the actor itself and `Transform` is its position, rotation and scale. Both are always there, so you never have to check them. In C# you write the names alone, in Lua they are fields of `self`, and in C++ they are the functions `GetActor` and `GetTransform`. The same two exist on every component, so from a rigidbody or a collider you get to its actor in one step. What you can do with them is on the [Actors and transforms](actors-and-transforms.md) page.

=== "C#"

    ```csharp
    Actor Actor { get; }
    Transform Transform { get; }
    ```

    ```csharp
    Debug.Log($"{Actor.Name} starts at {Transform.Position}");
    ```

=== "Lua"

    ```lua
    self.Actor: Actor
    self.Transform: Transform
    ```

    ```lua
    Debug.Log( `{self.Actor.Name} starts at {self.Transform.Position}` )
    ```

=== "C++"

    ```cpp
    auto GetActor() -> Actor;
    auto GetTransform() -> Transform;
    ```

    ```cpp
    const auto position{ GetTransform().GetPosition() };
    Debug::Log( GetActor().GetName() + " starts at " + std::to_string( position.mX ) );
    ```

### Enabled and IsActiveAndEnabled

`Enabled` is the check box next to the behaviour's name in the Inspector. Setting it to false stops the behaviour: it is sent `OnDisable`, and its `Update` and the other messages of every frame no longer arrive. Setting it to true sends `OnEnable` and lets it run again. This is the simplest way to switch something off for a while without losing its state. `IsActiveAndEnabled` can only be read, and is true when the behaviour is enabled and its actor is active too, which is what you want to know when you ask whether a behaviour is really running.

=== "C#"

    ```csharp
    bool Enabled { get; set; }
    bool IsActiveAndEnabled { get; }
    ```

    ```csharp
    private void OnTriggerEnter(Collider other)
    {
        if (IsActiveAndEnabled && other.Actor.CompareTag("Finish"))
        {
            // The level is over. Stop listening to the keyboard.
            Enabled = false;
        }
    }
    ```

=== "Lua"

    ```lua
    Behaviour.Enabled: boolean
    Behaviour.IsActiveAndEnabled: boolean  -- read-only
    ```

    ```lua
    function Player:OnTriggerEnter( other )
        if self.IsActiveAndEnabled and other.Actor:CompareTag( "Finish" ) then
            -- The level is over. Stop listening to the keyboard.
            self.Enabled = false
        end
    end
    ```

=== "C++"

    ```cpp
    auto GetEnabled() -> bool;
    auto SetEnabled( bool value ) -> void;
    auto GetIsActiveAndEnabled() -> bool;
    ```

    ```cpp
    auto Player::OnTriggerEnter( const Collider &other ) -> void {
        if ( GetIsActiveAndEnabled() && other.GetActor().CompareTag( "Finish" ) ) {
            // The level is over. Stop listening to the keyboard.
            SetEnabled( false );
        }
    }
    ```

## Messages

The engine talks to a behaviour by calling functions with fixed names. You write the ones you need and leave out the rest, and a message nobody has written costs nothing. In C# they are methods of any visibility, and `private` is the usual choice. In Lua they are functions of the class table with a colon. In C++ they are virtual functions, so you declare them in the header with `override`. The rest of this part goes through all of them.

### Awake, OnEnable and Start

These three run once each when a behaviour comes to life, in this order. `Awake` runs as soon as the behaviour has been created on an active actor, even when the behaviour itself is disabled. Other behaviours may not have had theirs yet, so use it for what concerns this behaviour alone, such as looking up its own components. `OnEnable` follows right after, and runs again every time the behaviour is switched back on. `Start` runs once, just before the first `Update`, when every behaviour that was created together with this one has had its `Awake`. That makes it the right place to look for other actors and to read what other behaviours have set up.

=== "C#"

    ```csharp
    private void Awake()
    {
        _body = GetComponent<Rigidbody>();
    }

    private void OnEnable()
    {
        Debug.Log("The enemy is awake.");
    }

    private void Start()
    {
        _player = Actor.FindWithTag("Player");
    }
    ```

=== "Lua"

    ```lua
    function Enemy:Awake()
        self.body = self.Actor:GetComponent( "Rigidbody" )
    end

    function Enemy:OnEnable()
        Debug.Log( "The enemy is awake." )
    end

    function Enemy:Start()
        self.player = Actor.FindWithTag( "Player" )
    end
    ```

=== "C++"

    ```cpp
    auto Enemy::Awake() -> void {
        mBody = GetActor().GetComponent<Rigidbody>();
    }

    auto Enemy::OnEnable() -> void {
        Debug::Log( "The enemy is awake." );
    }

    auto Enemy::Start() -> void {
        mPlayer = Actor::FindWithTag( "Player" );
    }
    ```

### Update, LateUpdate and FixedUpdate

`Update` runs once for every frame that is drawn, and most of a game lives in it. Frames do not all take the same time, so multiply anything that happens over time by `Time.DeltaTime`. `LateUpdate` also runs once a frame, but after every `Update`, after the animation and after the physics, so it is where a camera should follow something: whatever it follows has finished moving by then. `FixedUpdate` runs before every step of the physics engine. Those steps are always the same length, so in one frame there can be several of them or none at all. Steady forces belong here, and `Time.DeltaTime` is the length of the step while you are inside it. Do not read key presses in it, because a press lasts one frame and that frame may have no step.

=== "C#"

    ```csharp
    // Fields: Body is a Rigidbody, Target is an Actor, Steer is a number.
    private void Update()
    {
        Steer = Input.GetAxis("Horizontal");
    }

    private void FixedUpdate()
    {
        Body.AddForce(Transform.Forward * 12);
        Body.AddTorque(Vector3.Up * Steer * 4);
    }

    private void LateUpdate()
    {
        Target.Transform.Position = Transform.Position + new Vector3(0, 3, 0);
    }
    ```

=== "Lua"

    ```lua
    -- Fields: Body is a Rigidbody, Target is an Actor, Steer is a number.
    function Boat:Update()
        self.Steer = Input.GetAxis( "Horizontal" )
    end

    function Boat:FixedUpdate()
        self.Body:AddForce( self.Transform.Forward * 12 )
        self.Body:AddTorque( Vector3.Up * self.Steer * 4 )
    end

    function Boat:LateUpdate()
        self.Target.Transform.Position = self.Transform.Position + Vector3( 0, 3, 0 )
    end
    ```

=== "C++"

    ```cpp
    // Fields: Body is a Rigidbody, Target is an Actor, Steer is a number.
    auto Boat::Update() -> void {
        Steer = Input::GetAxis( "Horizontal" );
    }

    auto Boat::FixedUpdate() -> void {
        Body->AddForce( GetTransform().GetForward() * 12.0f );
        Body->AddTorque( kUp * Steer * 4.0f );
    }

    auto Boat::LateUpdate() -> void {
        Target->GetTransform()->SetPosition( GetTransform().GetPosition() + Vector3{ 0.0f, 3.0f, 0.0f } );
    }
    ```

### OnDisable and OnDestroy

`OnDisable` runs every time the behaviour stops: because it was disabled, because its actor was deactivated, or because it is about to be destroyed. It is the counterpart of `OnEnable`, so undo there what you did in `OnEnable`. `OnDestroy` runs once at the very end, when the behaviour or its actor is destroyed or when Play stops, and only if `Awake` has run. Other actors may already be gone by then, so check what you use.

=== "C#"

    ```csharp
    private void OnEnable()
    {
        Time.TimeScale = 0.5f;
    }

    private void OnDisable()
    {
        Time.TimeScale = 1;
    }

    private void OnDestroy()
    {
        Debug.Log("The zone is gone.");
    }
    ```

=== "Lua"

    ```lua
    function SlowMotionZone:OnEnable()
        Time.TimeScale = 0.5
    end

    function SlowMotionZone:OnDisable()
        Time.TimeScale = 1
    end

    function SlowMotionZone:OnDestroy()
        Debug.Log( "The zone is gone." )
    end
    ```

=== "C++"

    ```cpp
    auto SlowMotionZone::OnEnable() -> void {
        Time::SetTimeScale( 0.5f );
    }

    auto SlowMotionZone::OnDisable() -> void {
        Time::SetTimeScale( 1.0f );
    }

    auto SlowMotionZone::OnDestroy() -> void {
        Debug::Log( "The zone is gone." );
    }
    ```

### OnCollisionEnter, OnCollisionStay and OnCollisionExit

When a solid body of this actor touches another solid body, the engine sends `OnCollisionEnter` once, then `OnCollisionStay` in every frame while they stay in contact, and `OnCollisionExit` once when they part. Each one gets a [Collision](physics.md#collision), which says what was touched, where, from which side and how fast the two were moving against each other. At least one of the two actors needs a rigidbody that can move, and both need a collider that is not a trigger.

=== "C#"

    ```csharp
    // Fields: Contacts is a whole number.
    private void OnCollisionEnter(Collision collision)
    {
        Contacts += 1;

        if (collision.RelativeVelocity.Magnitude > 6)
        {
            Actor.Destroy(collision.Actor);
        }
    }

    private void OnCollisionStay(Collision collision)
    {
        Debug.DrawRay(collision.Point, collision.Normal, Color.Green);
    }

    private void OnCollisionExit(Collision collision)
    {
        Contacts -= 1;
        Debug.Log($"No longer touching {collision.Actor.Name}");
    }
    ```

=== "Lua"

    ```lua
    -- Fields: Contacts is a whole number.
    function Crate:OnCollisionEnter( collision )
        self.Contacts += 1

        if collision.RelativeVelocity.Magnitude > 6 then
            Actor.Destroy( collision.Actor )
        end
    end

    function Crate:OnCollisionStay( collision )
        Debug.DrawRay( collision.Point, collision.Normal, Color.Green )
    end

    function Crate:OnCollisionExit( collision )
        self.Contacts -= 1
        Debug.Log( `No longer touching {collision.Actor.Name}` )
    end
    ```

=== "C++"

    ```cpp
    // Fields: Contacts is a whole number.
    auto Crate::OnCollisionEnter( const Collision &collision ) -> void {
        Contacts += 1;

        if ( Magnitude( collision.mRelativeVelocity ) > 6.0f ) {
            const auto actor{ Actor{ collision.mActor } };
            Actor::Destroy( &actor );
        }
    }

    auto Crate::OnCollisionStay( const Collision &collision ) -> void {
        Debug::DrawRay( collision.mPoint, collision.mNormal, Color{ 0.0f, 1.0f, 0.0f, 1.0f } );
    }

    auto Crate::OnCollisionExit( const Collision &collision ) -> void {
        Contacts -= 1;
        Debug::Log( "No longer touching " + Actor{ collision.mActor }.GetName() );
    }
    ```

### OnTriggerEnter, OnTriggerStay and OnTriggerExit

A collider marked as a trigger does not stop anything. It only reports what goes through it, which makes it the tool for coins, doors, checkpoints and danger zones. `OnTriggerEnter` arrives once when something comes in, `OnTriggerStay` in every frame while it is inside, and `OnTriggerExit` once when it leaves. The parameter is the other [Collider](physics.md#collider), and its `Actor` tells you who it was. Both sides get the message, so either the trigger or the thing that entered it can hold the script.

=== "C#"

    ```csharp
    // Fields: Lamp is a Light, Health is a number.
    private void OnTriggerEnter(Collider other)
    {
        if (other.Actor.CompareTag("Player"))
        {
            Lamp.Color = Color.Green;
        }
    }

    private void OnTriggerStay(Collider other)
    {
        if (other.Actor.CompareTag("Player"))
        {
            Health = Mathf.Clamp(Health + 10 * Time.DeltaTime, 0, 100);
        }
    }

    private void OnTriggerExit(Collider other)
    {
        if (other.Actor.CompareTag("Player"))
        {
            Lamp.Color = Color.White;
        }
    }
    ```

=== "Lua"

    ```lua
    -- Fields: Lamp is a Light, Health is a number.
    function HealingZone:OnTriggerEnter( other )
        if other.Actor:CompareTag( "Player" ) then
            self.Lamp.Color = Color.Green
        end
    end

    function HealingZone:OnTriggerStay( other )
        if other.Actor:CompareTag( "Player" ) then
            self.Health = Mathf.Clamp( self.Health + 10 * Time.DeltaTime, 0, 100 )
        end
    end

    function HealingZone:OnTriggerExit( other )
        if other.Actor:CompareTag( "Player" ) then
            self.Lamp.Color = Color.White
        end
    end
    ```

=== "C++"

    ```cpp
    // Fields: Lamp is a Light, Health is a number.
    auto HealingZone::OnTriggerEnter( const Collider &other ) -> void {
        if ( other.GetActor().CompareTag( "Player" ) ) {
            Lamp->SetColor( Color{ 0.0f, 1.0f, 0.0f, 1.0f } );
        }
    }

    auto HealingZone::OnTriggerStay( const Collider &other ) -> void {
        if ( other.GetActor().CompareTag( "Player" ) ) {
            Health = Mathf::Clamp( Health + 10.0f * Time::GetDeltaTime(), 0.0f, 100.0f );
        }
    }

    auto HealingZone::OnTriggerExit( const Collider &other ) -> void {
        if ( other.GetActor().CompareTag( "Player" ) ) {
            Lamp->SetColor( kWhite );
        }
    }
    ```

### OnControllerColliderHit

An actor that moves with a [CharacterController](physics.md#charactercontroller) gets this message in every frame, once for each thing it is touching, and that includes the ground under it. The [ControllerHit](physics.md#controllerhit) says what it touches and which way the surface faces. A normal that points mostly up is the floor, and one that lies flat is a wall. The usual use is to push loose things out of the way, because a character does not do that by itself.

=== "C#"

    ```csharp
    private void OnControllerColliderHit(ControllerHit hit)
    {
        var body = hit.Actor.GetComponent<Rigidbody>();

        if (body is not null && hit.Normal.Y < 0.5f)
        {
            body.AddForce(hit.MoveDirection * 5, ForceMode.Force);
        }
    }
    ```

=== "Lua"

    ```lua
    function Player:OnControllerColliderHit( hit )
        local body = hit.Actor:GetComponent( "Rigidbody" )

        if body ~= nil and hit.Normal.Y < 0.5 then
            body:AddForce( hit.MoveDirection * 5, ForceMode.Force )
        end
    end
    ```

=== "C++"

    ```cpp
    auto Player::OnControllerColliderHit( const ControllerHit &hit ) -> void {
        auto body{ Actor{ hit.mActor }.GetComponent<Rigidbody>() };

        if ( body && hit.mNormal.mY < 0.5f ) {
            body->AddForce( hit.mMoveDirection * 5.0f, ForceMode::eForce );
        }
    }
    ```

### OnJointBreak

A joint with a `BreakForce` gives way when it has to hold more than that, and the actor that carries the joint is told with this message. The parameter is the force, in newtons, that broke it. The joint is already disabled at that point, and you can enable it again later to repair it. See [Joints](joints.md).

=== "C#"

    ```csharp
    private void OnJointBreak(float breakForce)
    {
        Debug.Log($"The rope broke at {breakForce} newtons.");
        CameraShake.Play(0.5f);
    }
    ```

=== "Lua"

    ```lua
    function RopeBridge:OnJointBreak( breakForce )
        Debug.Log( `The rope broke at {breakForce} newtons.` )
        CameraShake.Play( 0.5 )
    end
    ```

=== "C++"

    ```cpp
    auto RopeBridge::OnJointBreak( float breakForce ) -> void {
        Debug::Log( "The rope broke at " + std::to_string( breakForce ) + " newtons." );
        CameraShake::Play( 0.5f );
    }
    ```

### OnMouseEnter, OnMouseOver and OnMouseExit

These three tell an actor with a collider that the pointer is on it. `OnMouseEnter` comes once when the pointer moves onto the collider, `OnMouseOver` in every frame while it stays there, and `OnMouseExit` once when it leaves. Only the first collider under the pointer counts, triggers are ignored, and nothing is sent while the pointer is over the game's interface. Layers that raycasts ignore are ignored here too.

=== "C#"

    ```csharp
    // Fields: Edge is an Outline.
    private void OnMouseEnter()
    {
        Edge.Enabled = true;
    }

    private void OnMouseOver()
    {
        Transform.Rotate(new Vector3(0, 30 * Time.DeltaTime, 0));
    }

    private void OnMouseExit()
    {
        Edge.Enabled = false;
    }
    ```

=== "Lua"

    ```lua
    -- Fields: Edge is an Outline.
    function Chest:OnMouseEnter()
        self.Edge.Enabled = true
    end

    function Chest:OnMouseOver()
        self.Transform:Rotate( Vector3( 0, 30 * Time.DeltaTime, 0 ) )
    end

    function Chest:OnMouseExit()
        self.Edge.Enabled = false
    end
    ```

=== "C++"

    ```cpp
    // Fields: Edge is an Outline.
    auto Chest::OnMouseEnter() -> void {
        Edge->SetEnabled( true );
    }

    auto Chest::OnMouseOver() -> void {
        GetTransform().Rotate( Vector3{ 0.0f, 30.0f * Time::GetDeltaTime(), 0.0f } );
    }

    auto Chest::OnMouseExit() -> void {
        Edge->SetEnabled( false );
    }
    ```

### OnMouseDown, OnMouseDrag and OnMouseUp

`OnMouseDown` is sent when the left button goes down on a collider of the actor. From then on the actor owns the drag: `OnMouseDrag` comes in every frame until the button is released and `OnMouseUp` comes at the end, wherever the pointer has gone in the meantime. For the other buttons, use [Input](input.md).

=== "C#"

    ```csharp
    private void OnMouseDown()
    {
        _held = 0;
    }

    private void OnMouseDrag()
    {
        _held += Input.MouseDelta.Y;
    }

    private void OnMouseUp()
    {
        Debug.Log($"Pulled by {_held} pixels.");
    }
    ```

=== "Lua"

    ```lua
    function Lever:OnMouseDown()
        self.held = 0
    end

    function Lever:OnMouseDrag()
        self.held += Input.MouseDelta.Y
    end

    function Lever:OnMouseUp()
        Debug.Log( `Pulled by {self.held} pixels.` )
    end
    ```

=== "C++"

    ```cpp
    auto Lever::OnMouseDown() -> void {
        mHeld = 0.0f;
    }

    auto Lever::OnMouseDrag() -> void {
        mHeld += Input::GetMouseDelta().mY;
    }

    auto Lever::OnMouseUp() -> void {
        Debug::Log( "Pulled by " + std::to_string( mHeld ) + " pixels." );
    }
    ```

### OnBecameVisible and OnBecameInvisible

These are sent when the meshes of the actor or of its children come into the view of the main camera and when all of them have left it. Being hidden behind a wall does not count as leaving. They are handy for switching off work that nobody can see.

=== "C#"

    ```csharp
    // Fields: Drops is a ParticleSystem.
    private void OnBecameVisible()
    {
        Drops.Play();
    }

    private void OnBecameInvisible()
    {
        Drops.Pause();
    }
    ```

=== "Lua"

    ```lua
    -- Fields: Drops is a ParticleSystem.
    function Fountain:OnBecameVisible()
        self.Drops:Play()
    end

    function Fountain:OnBecameInvisible()
        self.Drops:Pause()
    end
    ```

=== "C++"

    ```cpp
    // Fields: Drops is a ParticleSystem.
    auto Fountain::OnBecameVisible() -> void {
        Drops->Play();
    }

    auto Fountain::OnBecameInvisible() -> void {
        Drops->Pause();
    }
    ```

### OnTransformParentChanged and OnTransformChildrenChanged

The first is sent to an actor that has been attached to another parent or taken off it, and the second to an actor that has gained or lost children. Both arrive at the start of the next frame, not in the middle of the call that made the change.

=== "C#"

    ```csharp
    private void OnTransformParentChanged()
    {
        Debug.Log("Someone picked up or dropped the backpack.");
    }

    private void OnTransformChildrenChanged()
    {
        Debug.Log($"The backpack holds {Transform.ChildCount} things.");
    }
    ```

=== "Lua"

    ```lua
    function Backpack:OnTransformParentChanged()
        Debug.Log( "Someone picked up or dropped the backpack." )
    end

    function Backpack:OnTransformChildrenChanged()
        Debug.Log( `The backpack holds {self.Transform.ChildCount} things.` )
    end
    ```

=== "C++"

    ```cpp
    auto Backpack::OnTransformParentChanged() -> void {
        Debug::Log( "Someone picked up or dropped the backpack." );
    }

    auto Backpack::OnTransformChildrenChanged() -> void {
        Debug::Log( "The backpack holds " + std::to_string( GetTransform().GetChildCount() ) + " things." );
    }
    ```

### OnAudioFinished, OnVideoFinished and OnParticleSystemStopped

These tell you that something on the actor has come to its end. `OnAudioFinished` means the sound of its [AudioSource](audio-and-video.md#audiosource) has played through, and it is not sent when you stop the sound yourself or when it loops. `OnVideoFinished` is the same for a [VideoPlayer](audio-and-video.md#videoplayer). `OnParticleSystemStopped` comes when the last particle of the actor's effect is gone, or when the effect was stopped and cleared, and is the moment to remove an actor that existed only for that effect.

=== "C#"

    ```csharp
    private void OnAudioFinished()
    {
        Debug.Log("The bang is over.");
    }

    private void OnVideoFinished()
    {
        SceneManager.LoadScene("Assets/Scenes/Menu.mktscn", 0.5f);
    }

    private void OnParticleSystemStopped()
    {
        var me = Actor;
        Actor.Destroy(me);
    }
    ```

=== "Lua"

    ```lua
    function Explosion:OnAudioFinished()
        Debug.Log( "The bang is over." )
    end

    function Explosion:OnVideoFinished()
        SceneManager.LoadScene( "Assets/Scenes/Menu.mktscn", 0.5 )
    end

    function Explosion:OnParticleSystemStopped()
        local me = self.Actor
        Actor.Destroy( me )
    end
    ```

=== "C++"

    ```cpp
    auto Explosion::OnAudioFinished() -> void {
        Debug::Log( "The bang is over." );
    }

    auto Explosion::OnVideoFinished() -> void {
        SceneManager::LoadScene( "Assets/Scenes/Menu.mktscn", 0.5f );
    }

    auto Explosion::OnParticleSystemStopped() -> void {
        const auto me{ GetActor() };
        Actor::Destroy( &me );
    }
    ```

### OnAnimationEvent

You can place events on the timeline of an animation clip, for example where a foot touches the ground. When playback passes one, the actor with the [Animator](animation.md#animator) gets this message with the event's name. If that actor has no behaviour that listens, the nearest actor above it that has one gets it instead. An event can also carry a number, and `Animator.EventValue` is that number while the message runs.

=== "C#"

    ```csharp
    // Fields: Body is an Animator, Sound is an AudioSource.
    private void OnAnimationEvent(string name)
    {
        if (name == "Footstep")
        {
            Sound.Volume = Body.EventValue;
            Sound.PlayClip("Assets/Audio/Step.wav");
        }
    }
    ```

=== "Lua"

    ```lua
    -- Fields: Body is an Animator, Sound is an AudioSource.
    function Footsteps:OnAnimationEvent( name )
        if name == "Footstep" then
            self.Sound.Volume = self.Body.EventValue
            self.Sound:PlayClip( "Assets/Audio/Step.wav" )
        end
    end
    ```

=== "C++"

    ```cpp
    // Fields: Body is an Animator, Sound is an AudioSource.
    auto Footsteps::OnAnimationEvent( std::string_view name ) -> void {
        if ( name == "Footstep" ) {
            Sound->SetVolume( Body->GetEventValue() );
            Sound->PlayClip( "Assets/Audio/Step.wav" );
        }
    }
    ```

### OnSceneLoaded

Every behaviour gets this message when a scene has finished loading, whether it replaced the level or was added to it. The parameter is the path of the scene. Behaviours of the new scene get it right after their `Start`. The scene that Play begins with does not send it, so do not rely on it to set up the first level. See [Scenes and settings](scenes-and-settings.md).

=== "C#"

    ```csharp
    // Fields: Music is an AudioSource.
    private void OnSceneLoaded(string path)
    {
        if (path == "Assets/Scenes/Boss.mktscn")
        {
            Music.PlayClip("Assets/Audio/Boss.wav");
        }
    }
    ```

=== "Lua"

    ```lua
    -- Fields: Music is an AudioSource.
    function MusicDirector:OnSceneLoaded( path )
        if path == "Assets/Scenes/Boss.mktscn" then
            self.Music:PlayClip( "Assets/Audio/Boss.wav" )
        end
    end
    ```

=== "C++"

    ```cpp
    // Fields: Music is an AudioSource.
    auto MusicDirector::OnSceneLoaded( std::string_view path ) -> void {
        if ( path == "Assets/Scenes/Boss.mktscn" ) {
            Music->PlayClip( "Assets/Audio/Boss.wav" );
        }
    }
    ```

### OnApplicationFocus, OnApplicationPause and OnApplicationQuit

`OnApplicationFocus` tells you that the game's window has gained or lost the input focus, and in the editor it is the Game view that counts. `OnApplicationPause` is sent with true when the window is minimised and the game stops running, and with false when it comes back. `OnApplicationQuit` is sent once when the game or Play ends, before anything is disabled or destroyed, so the whole scene is still there and it is a good place to save.

=== "C#"

    ```csharp
    private void OnApplicationFocus(bool hasFocus)
    {
        Time.TimeScale = hasFocus ? 1 : 0;
    }

    private void OnApplicationPause(bool paused)
    {
        if (paused)
        {
            GameSettings.Save();
        }
    }

    private void OnApplicationQuit()
    {
        GameSettings.Save();
    }
    ```

=== "Lua"

    ```lua
    function PauseWatcher:OnApplicationFocus( hasFocus )
        Time.TimeScale = if hasFocus then 1 else 0
    end

    function PauseWatcher:OnApplicationPause( paused )
        if paused then
            GameSettings.Save()
        end
    end

    function PauseWatcher:OnApplicationQuit()
        GameSettings.Save()
    end
    ```

=== "C++"

    ```cpp
    auto PauseWatcher::OnApplicationFocus( bool hasFocus ) -> void {
        Time::SetTimeScale( hasFocus ? 1.0f : 0.0f );
    }

    auto PauseWatcher::OnApplicationPause( bool paused ) -> void {
        if ( paused ) {
            GameSettings::Save();
        }
    }

    auto PauseWatcher::OnApplicationQuit() -> void {
        GameSettings::Save();
    }
    ```

## Fields

A field that is saved with the scene appears in the Inspector, where you give it a value for each actor. In C# that is every public field, and a private one that carries `[SerializeField]`. In Lua it is every entry of the `Properties` table. In C++ it is every member marked with `MKT_PROPERTY`. During Play you can change a value in the Inspector and the running script sees it at once.

A field can be a truth value, a whole or a decimal number, a text, a vector, a quaternion, a colour, an enumeration of your own, an actor, a component of an actor, one of your behaviours, a file of the project, a data asset, or a list of any of these. Lua needs a hint for some of them: `Type = "Int"` for a whole number, because every number in Lua is a decimal one, and `Type = "Actor"`, `Type = "Component", Of = "Light"` or `Type = "Asset", Of = "Texture"` for a reference that starts empty.

=== "C#"

    ```csharp
    using Mikoto;

    public enum DoorKind
    {
        Sliding,
        Turning,
    }

    public sealed class Door : Behaviour
    {
        public bool Locked = true;
        public int KeysNeeded = 1;
        public float OpenSeconds = 0.8f;
        public string Label = "Cellar";
        public Vector3 Offset = new(0, 2.5f, 0);
        public Color Tint = new(1, 0.8f, 0.4f);
        public DoorKind Kind = DoorKind.Sliding;

        public Actor? Handle;
        public Light? Lamp;
        public AudioClip? Creak;
        public float[] Steps = [0.5f, 1.0f];
    }
    ```

=== "Lua"

    ```lua
    local Door = {
        Properties = {
            Locked = { Default = true, Order = 1 },
            KeysNeeded = { Type = "Int", Default = 1, Order = 2 },
            OpenSeconds = { Default = 0.8, Order = 3 },
            Label = { Default = "Cellar", Order = 4 },
            Offset = { Default = Vector3( 0, 2.5, 0 ), Order = 5 },
            Tint = { Default = Color( 1, 0.8, 0.4, 1 ), Order = 6 },
            Kind = { Type = "Enum", Values = { "Sliding", "Turning" }, Default = "Sliding", Order = 7 },

            Handle = { Type = "Actor", Order = 8 },
            Lamp = { Type = "Component", Of = "Light", Order = 9 },
            Creak = { Type = "Asset", Of = "AudioClip", Order = 10 },
            Steps = { Type = "Float", List = true, Default = { 0.5, 1 }, Order = 11 },
        },
    }

    return Door
    ```

=== "C++"

    ```cpp
    #include <optional>
    #include <string>
    #include <vector>

    #include <MikotoScript.hh>

    MKT_ENUM()
    enum class DoorKind { Sliding, Turning };

    MKT_CLASS()
    class Door final : public mikoto::script::Behaviour {
        MKT_GENERATED_BODY()

    public:
        MKT_PROPERTY()
        bool Locked{ true };

        MKT_PROPERTY()
        int KeysNeeded{ 1 };

        MKT_PROPERTY()
        float OpenSeconds{ 0.8f };

        MKT_PROPERTY()
        std::string Label{ "Cellar" };

        MKT_PROPERTY()
        mikoto::script::Vector3 Offset{ 0.0f, 2.5f, 0.0f };

        MKT_PROPERTY()
        mikoto::script::Color Tint{ 1.0f, 0.8f, 0.4f, 1.0f };

        MKT_PROPERTY()
        DoorKind Kind{ DoorKind::Sliding };

        MKT_PROPERTY()
        std::optional<mikoto::script::Actor> Handle{};

        MKT_PROPERTY()
        std::optional<mikoto::script::Light> Lamp{};

        MKT_PROPERTY()
        mikoto::script::AudioClip Creak{};

        MKT_PROPERTY()
        std::vector<float> Steps{ 0.5f, 1.0f };
    };
    ```

### How a field looks

You can say how the Inspector shows a field. A header puts a title above it, a tooltip is the text that appears when the pointer rests on it, a range turns a number into a slider between two values, a lower limit keeps a number from going below a value, a line count turns a text into a box of that many lines, and hiding a field keeps it saved without showing it. The three languages have the same options under slightly different names: `[Min(0)]` in C# is `Min = 0` in Lua and `ClampMin = 0` in C++, `[Multiline(3)]` is `Lines = 3` and `Multiline = 3`, and `[HideInInspector]` is `Hidden = true` and `HideInInspector`. Lua has one more, `Order`, because a Lua table does not remember in which order you wrote its entries. `[SerializeField]` exists only in C#, where it saves and shows a field that other classes cannot touch.

=== "C#"

    ```csharp
    using Mikoto;

    public sealed class Turret : Behaviour
    {
        [Header("Aiming")]
        [Tooltip("Metres. It ignores what is farther away.")]
        [Range(1, 50)]
        public float Reach = 12.0f;

        [Min(0)]
        public float Damage = 5.0f;

        [Multiline(3)]
        public string Note = "";

        [HideInInspector]
        public int Kills;

        [SerializeField]
        private float _turnSpeed = 90.0f;

        private void Update()
        {
            Transform.Rotate(new Vector3(0, _turnSpeed * Time.DeltaTime, 0));
        }
    }
    ```

=== "Lua"

    ```lua
    local Turret = {
        Properties = {
            Reach = { Default = 12, Header = "Aiming", Tooltip = "Metres. It ignores what is farther away.", Range = { 1, 50 }, Order = 1 },
            Damage = { Default = 5, Min = 0, Order = 2 },
            Note = { Default = "", Lines = 3, Order = 3 },
            Kills = { Type = "Int", Default = 0, Hidden = true, Order = 4 },
            TurnSpeed = { Default = 90, Order = 5 },
        },
    }

    function Turret:Update()
        self.Transform:Rotate( Vector3( 0, self.TurnSpeed * Time.DeltaTime, 0 ) )
    end

    return Turret
    ```

=== "C++"

    ```cpp
    #include <string>

    #include <MikotoScript.hh>

    MKT_CLASS()
    class Turret final : public mikoto::script::Behaviour {
        MKT_GENERATED_BODY()

    public:
        auto Update() -> void override {
            using namespace mikoto::script;
            GetTransform().Rotate( Vector3{ 0.0f, TurnSpeed * Time::GetDeltaTime(), 0.0f } );
        }

        MKT_PROPERTY( Header = "Aiming", Tooltip = "Metres. It ignores what is farther away.", Range = ( 1, 50 ) )
        float Reach{ 12.0f };

        MKT_PROPERTY( ClampMin = 0 )
        float Damage{ 5.0f };

        MKT_PROPERTY( Multiline = 3 )
        std::string Note{};

        MKT_PROPERTY( HideInInspector )
        int Kills{};

        MKT_PROPERTY()
        float TurnSpeed{ 90.0f };
    };
    ```

### Options of a class

A few options belong to the class and not to one field. Requiring a component means that adding this behaviour to an actor also adds that component when it is missing. Disallowing multiples keeps an actor from having two of the same behaviour. The execution order decides who goes first when several behaviours get the same message: a lower number runs earlier, and the default is 0. The menu is the path under which the behaviour appears in Add Component. Running in edit mode sends the messages in the editor too, without pressing Play, which is useful for something that should preview itself.

=== "C#"

    ```csharp
    using Mikoto;

    [RequireComponent(typeof(Rigidbody))]
    [DisallowMultipleComponent]
    [ExecutionOrder(-10)]
    [AddComponentMenu("Vehicles/Engine")]
    [ExecuteInEditMode]
    public sealed class Engine : Behaviour
    {
    }
    ```

=== "Lua"

    ```lua
    local Engine = {
        RequireComponent = { "Rigidbody" },
        DisallowMultiple = true,
        ExecutionOrder = -10,
        Menu = "Vehicles/Engine",
        ExecuteInEditMode = true,
    }

    return Engine
    ```

=== "C++"

    ```cpp
    #include <MikotoScript.hh>

    MKT_CLASS( RequireComponent = ( "Rigidbody" ), DisallowMultiple, ExecutionOrder = -10, Menu = "Vehicles/Engine", ExecuteInEditMode )
    class Engine final : public mikoto::script::Behaviour {
        MKT_GENERATED_BODY()
    };
    ```

### Sharing between Lua scripts

Every Lua script has its own global variables, so a global that you set in one file does not exist in another. What all of them should see goes into the table `Shared`, which every Lua script of the running game has in common. C# and C++ do not need it, because a static member or a [game class](#game-classes) does the same.

=== "C#"

    ```csharp
    // C# and C++ have no Shared table. A static field is seen by every script.
    public static int Score;

    private void OnTriggerEnter(Collider other)
    {
        Score += 1;
    }
    ```

=== "Lua"

    ```lua
    function Coin:OnTriggerEnter( other )
        Shared.Score = ( Shared.Score or 0 ) + 1
    end
    ```

=== "C++"

    ```cpp
    // C# and C++ have no Shared table. A static member is seen by every script.
    int gScore{};

    auto Coin::OnTriggerEnter( const Collider & ) -> void {
        ++gScore;
    }
    ```

## Coroutines

A coroutine is a function that can stop in the middle, wait, and go on later, while the rest of the game keeps running. It is the comfortable way to write something that takes time and has steps: blink three times, then open the door, then play a sound. A coroutine belongs to the behaviour that started it and ends when that behaviour is destroyed or its actor is deactivated. Disabling only the behaviour does not stop it.

### StartCoroutine, StopCoroutine and StopAllCoroutines

`StartCoroutine` runs the function until its first wait and then returns a handle, while the function goes on by itself in the frames that follow. Give that handle to `StopCoroutine` to end this one early, or call `StopAllCoroutines` to end all that this behaviour has started. In C# the function returns `IEnumerator` and waits with `yield return`. In Lua it is any function, waits with `coroutine.yield`, and gets the values you pass after it to `StartCoroutine`. In C++ it returns `Coroutine` and waits with `co_await`, and these three functions stand alone, so the first parameter is the behaviour. The handle also tells you whether the coroutine has ended, with `IsDone`, except in Lua, where you wait for the handle instead.

=== "C#"

    ```csharp
    Coroutine StartCoroutine(IEnumerator routine)
    void StopCoroutine(Coroutine routine)
    void StopAllCoroutines()
    bool Coroutine.IsDone { get; }
    ```

    ```csharp
    // Fields: Lamp is a Light.
    private void Start()
    {
        _blinking = StartCoroutine(Blink(20));
    }

    private IEnumerator Blink(int times)
    {
        for (int i = 0; i < times; i++)
        {
            Lamp.Intensity = i % 2 == 0 ? 800 : 0;
            yield return new WaitForSeconds(0.5f);
        }
    }

    private void OnMouseDown()
    {
        if (!_blinking.IsDone)
        {
            StopCoroutine(_blinking);
        }
    }

    private void OnApplicationQuit()
    {
        StopAllCoroutines();
    }
    ```

=== "Lua"

    ```lua
    self:StartCoroutine( routine: function, ... ) -> Wait
    self:StopCoroutine( routine: Wait )
    self:StopAllCoroutines()
    ```

    ```lua
    -- Fields: Lamp is a Light.
    function Alarm:Start()
        self.blinking = self:StartCoroutine( self.Blink, self, 20 )
    end

    function Alarm:Blink( times )
        for i = 1, times do
            self.Lamp.Intensity = if i % 2 == 1 then 800 else 0
            coroutine.yield( WaitForSeconds( 0.5 ) )
        end
    end

    function Alarm:OnMouseDown()
        self:StopCoroutine( self.blinking )
    end

    function Alarm:OnApplicationQuit()
        self:StopAllCoroutines()
    end
    ```

=== "C++"

    ```cpp
    auto StartCoroutine( const Behaviour &owner, Coroutine routine ) -> CoroutineHandle;
    auto StopCoroutine( const CoroutineHandle &handle ) -> void;
    auto StopAllCoroutines( const Behaviour &owner ) -> void;
    auto CoroutineHandle::IsDone() const -> bool;
    ```

    ```cpp
    // Fields: Lamp is a Light.
    auto Alarm::Start() -> void {
        mBlinking = StartCoroutine( *this, Blink( 20 ) );
    }

    auto Alarm::Blink( int times ) -> Coroutine {
        for ( int i{ 0 }; i < times; ++i ) {
            Lamp->SetIntensity( i % 2 == 0 ? 800.0f : 0.0f );
            co_await WaitForSeconds{ 0.5f };
        }
    }

    auto Alarm::OnMouseDown() -> void {
        if ( !mBlinking.IsDone() ) {
            StopCoroutine( mBlinking );
        }
    }

    auto Alarm::OnApplicationQuit() -> void {
        StopAllCoroutines( *this );
    }
    ```

### WaitForSeconds and WaitForSecondsRealtime

`WaitForSeconds` waits for a number of seconds of game time, so it takes twice as long when `Time.TimeScale` is one half and never ends while the game is paused at zero. `WaitForSecondsRealtime` ignores the time scale and is what a pause menu needs. To wait for just one frame, C# uses `yield return null`, Lua uses `coroutine.yield()`, and C++ uses `co_await NextFrame{}`.

=== "C#"

    ```csharp
    new WaitForSeconds(float seconds)
    new WaitForSecondsRealtime(float seconds)
    ```

    ```csharp
    private IEnumerator HitStop()
    {
        Time.TimeScale = 0;
        yield return new WaitForSecondsRealtime(0.08f);
        Time.TimeScale = 1;

        yield return null;
        CameraShake.Play();

        yield return new WaitForSeconds(2);
        Debug.Log("Two seconds of game time later.");
    }
    ```

=== "Lua"

    ```lua
    WaitForSeconds( seconds: number ) -> Wait
    WaitForSecondsRealtime( seconds: number ) -> Wait
    ```

    ```lua
    function Example:HitStop()
        Time.TimeScale = 0
        coroutine.yield( WaitForSecondsRealtime( 0.08 ) )
        Time.TimeScale = 1

        coroutine.yield()
        CameraShake.Play()

        coroutine.yield( WaitForSeconds( 2 ) )
        Debug.Log( "Two seconds of game time later." )
    end
    ```

=== "C++"

    ```cpp
    WaitForSeconds{ float seconds }
    WaitForSecondsRealtime{ float seconds }
    NextFrame{}
    ```

    ```cpp
    auto Example::HitStop() -> Coroutine {
        Time::SetTimeScale( 0.0f );
        co_await WaitForSecondsRealtime{ 0.08f };
        Time::SetTimeScale( 1.0f );

        co_await NextFrame{};
        CameraShake::Play();

        co_await WaitForSeconds{ 2.0f };
        Debug::Log( "Two seconds of game time later." );
    }
    ```

### WaitForFixedUpdate and WaitForEndOfFrame

`WaitForFixedUpdate` continues at the next step of the physics engine, so what follows it runs at the moment `FixedUpdate` would. `WaitForEndOfFrame` continues at the end of the current frame, when every script and the physics have finished with it.

=== "C#"

    ```csharp
    new WaitForFixedUpdate()
    new WaitForEndOfFrame()
    ```

    ```csharp
    // Fields: Body is a Rigidbody.
    private IEnumerator Launch()
    {
        for (int step = 0; step < 30; step++)
        {
            Body.AddForce(Vector3.Up * 40);
            yield return new WaitForFixedUpdate();
        }

        yield return new WaitForEndOfFrame();
        Debug.Log($"Height after the push: {Transform.Position.Y}");
    }
    ```

=== "Lua"

    ```lua
    WaitForFixedUpdate() -> Wait
    WaitForEndOfFrame() -> Wait
    ```

    ```lua
    -- Fields: Body is a Rigidbody.
    function Example:Launch()
        for step = 1, 30 do
            self.Body:AddForce( Vector3.Up * 40 )
            coroutine.yield( WaitForFixedUpdate() )
        end

        coroutine.yield( WaitForEndOfFrame() )
        Debug.Log( `Height after the push: {self.Transform.Position.Y}` )
    end
    ```

=== "C++"

    ```cpp
    WaitForFixedUpdate{}
    WaitForEndOfFrame{}
    ```

    ```cpp
    // Fields: Body is a Rigidbody.
    auto Example::Launch() -> Coroutine {
        for ( int step{ 0 }; step < 30; ++step ) {
            Body->AddForce( kUp * 40.0f );
            co_await WaitForFixedUpdate{};
        }

        co_await WaitForEndOfFrame{};
        Debug::Log( "Height after the push: " + std::to_string( GetTransform().GetPosition().mY ) );
    }
    ```

### WaitUntil and WaitWhile

Both take a function that answers yes or no, and ask it again in every frame. `WaitUntil` goes on as soon as the answer is yes, and `WaitWhile` goes on as soon as it is no. In C# you can also make a wait of your own by deriving from `CustomYieldInstruction` and returning from `KeepWaiting` whether it should go on waiting.

=== "C#"

    ```csharp
    new WaitUntil(Func<bool> condition)
    new WaitWhile(Func<bool> condition)
    ```

    ```csharp
    // Fields: Voice is an AudioSource.
    private IEnumerator Talk()
    {
        yield return new WaitUntil(() => Input.GetKeyDown(Key.E));
        Voice.Play();
        yield return new WaitWhile(() => Voice.IsPlaying);
        Debug.Log("The conversation is over.");
    }
    ```

=== "Lua"

    ```lua
    WaitUntil( condition: () -> boolean ) -> Wait
    WaitWhile( condition: () -> boolean ) -> Wait
    ```

    ```lua
    -- Fields: Voice is an AudioSource.
    function Example:Talk()
        coroutine.yield( WaitUntil( function() return Input.GetKeyDown( Key.E ) end ) )
        self.Voice:Play()
        coroutine.yield( WaitWhile( function() return self.Voice.IsPlaying end ) )
        Debug.Log( "The conversation is over." )
    end
    ```

=== "C++"

    ```cpp
    WaitUntil{ std::function<bool()> condition }
    WaitWhile{ std::function<bool()> condition }
    ```

    ```cpp
    // Fields: Voice is an AudioSource.
    auto Example::Talk() -> Coroutine {
        co_await WaitUntil{ [] { return Input::GetKeyDown( Key::eE ); } };
        Voice->Play();
        co_await WaitWhile{ [this] { return Voice->GetIsPlaying(); } };
        Debug::Log( "The conversation is over." );
    }
    ```

### Waiting for another coroutine

A coroutine can start another one and wait until that one has ended, which is how you build a long sequence out of small parts. In C# and Lua you wait for what `StartCoroutine` returns. In C++ you wait for the call itself.

=== "C#"

    ```csharp
    private IEnumerator Intro()
    {
        yield return StartCoroutine(Wait("Ready", 1));
        yield return StartCoroutine(Wait("Go", 0.5f));
    }

    private IEnumerator Wait(string text, float seconds)
    {
        Debug.Log(text);
        yield return new WaitForSeconds(seconds);
    }
    ```

=== "Lua"

    ```lua
    function Example:Intro()
        coroutine.yield( self:StartCoroutine( self.Wait, self, "Ready", 1 ) )
        coroutine.yield( self:StartCoroutine( self.Wait, self, "Go", 0.5 ) )
    end

    function Example:Wait( text, seconds )
        Debug.Log( text )
        coroutine.yield( WaitForSeconds( seconds ) )
    end
    ```

=== "C++"

    ```cpp
    auto Example::Intro() -> Coroutine {
        co_await Wait( "Ready", 1.0f );
        co_await Wait( "Go", 0.5f );
    }

    auto Example::Wait( std::string text, float seconds ) -> Coroutine {
        Debug::Log( text );
        co_await WaitForSeconds{ seconds };
    }
    ```

### Awaitable

C# has a second way to wait. A method marked `async` can await the four functions of `Awaitable`, and can use the result of other asynchronous calls between them. `NextFrameAsync` waits for the next frame, `WaitForSecondsAsync` for a number of seconds of game time, `FixedUpdateAsync` for the next physics step and `EndOfFrameAsync` for the end of the frame. Lua and C++ do not have it, and a coroutine does the same there.

```csharp
static Awaitable NextFrameAsync()
static Awaitable WaitForSecondsAsync(float seconds)
static Awaitable FixedUpdateAsync()
static Awaitable EndOfFrameAsync()
```

```csharp
private async void Start()
{
    await Awaitable.WaitForSecondsAsync(3);
    Debug.Log("Three seconds have passed.");

    await Awaitable.NextFrameAsync();
    await Awaitable.FixedUpdateAsync();
    await Awaitable.EndOfFrameAsync();
    Debug.Log("A little later.");
}
```

## ScriptableAsset

Some data belongs to no actor: the values of a weapon, the colours of a theme, the settings of a difficulty. A scriptable asset keeps such data in a file of its own with the extension `.mktasset`. You declare what is in it once, create as many files as you like in the Content Browser under Create, Scriptable asset, and edit them by double-clicking. Every field that names the same file gets the same object, so a value you change in it at runtime is seen by all of them until Play ends.

=== "C#"

    ```csharp
    using Mikoto;

    [CreateAssetMenu(MenuName = "Weapon", FileName = "New weapon")]
    public sealed class Weapon : ScriptableAsset
    {
        public string Title = "Sword";
        public float Damage = 10.0f;
        public Prefab? Model;
    }

    public sealed class Fighter : Behaviour
    {
        public Weapon? Equipped;

        private void Start()
        {
            if (Equipped is not null)
            {
                Debug.Log($"{Equipped.Title} does {Equipped.Damage} damage.");
            }
        }
    }
    ```

=== "Lua"

    ```lua
    -- Weapon.lua
    local Weapon = {
        Kind = "ScriptableAsset",
        Menu = "Weapon",
        FileName = "New weapon",
        Properties = {
            Title = { Default = "Sword", Order = 1 },
            Damage = { Default = 10, Order = 2 },
            Model = { Type = "Asset", Of = "Prefab", Order = 3 },
        },
    }

    return Weapon

    -- In Fighter.lua, a file of its own:
    --
    -- local Fighter = {
    --     Properties = {
    --         Equipped = { Type = "ScriptableAsset", Of = "Weapon" },
    --     },
    -- }
    --
    -- function Fighter:Start()
    --     if self.Equipped then
    --         Debug.Log( `{self.Equipped.Title} does {self.Equipped.Damage} damage.` )
    --     end
    -- end
    --
    -- return Fighter
    ```

=== "C++"

    ```cpp
    #include <string>

    #include <MikotoScript.hh>

    MKT_CLASS( Menu = "Weapon", FileName = "New weapon" )
    class Weapon final : public mikoto::script::ScriptableAsset {
        MKT_GENERATED_BODY()

    public:
        MKT_PROPERTY()
        std::string Title{ "Sword" };

        MKT_PROPERTY()
        float Damage{ 10.0f };

        MKT_PROPERTY()
        mikoto::script::Prefab Model{};
    };

    MKT_CLASS()
    class Fighter final : public mikoto::script::Behaviour {
        MKT_GENERATED_BODY()

    public:
        auto Start() -> void override {
            if ( Equipped ) {
                mikoto::script::Debug::Log( Equipped->Title + " does " + std::to_string( Equipped->Damage ) + " damage." );
            }
        }

        MKT_PROPERTY()
        const Weapon *Equipped{};
    };
    ```

### Load, Path, Name and OnEnable

A field in the Inspector is the usual way to get at an asset, but you can also load one by its path. `Load` takes the path relative to the project and returns the asset, or nothing when the file is missing or holds data of another class. In C# an asset knows its `Path` and its `Name`, which is the file name without the extension, and its class can have an `OnEnable` that runs once when it has been loaded. In C++ the function is called `LoadScriptableAsset` and the path is `GetAssetPath`, and there is no name and no `OnEnable`. In Lua you only have `Load` and the fields themselves.

=== "C#"

    ```csharp
    static T? ScriptableAsset.Load<T>(string path)
    string Path { get; }
    string Name { get; }
    protected virtual void OnEnable()
    ```

    ```csharp
    private void Start()
    {
        var axe = ScriptableAsset.Load<Weapon>("Assets/Data/Axe.mktasset");

        if (axe is not null)
        {
            Debug.Log($"{axe.Name} from {axe.Path} does {axe.Damage} damage.");
        }
    }
    ```

=== "Lua"

    ```lua
    ScriptableAsset.Load( path: string ) -> any
    ```

    ```lua
    function Armory:Start()
        local axe = ScriptableAsset.Load( "Assets/Data/Axe.mktasset" )

        if axe then
            Debug.Log( `The axe does {axe.Damage} damage.` )
        end
    end
    ```

=== "C++"

    ```cpp
    auto LoadScriptableAsset( const std::string &path ) -> const ScriptableAsset *;
    auto ScriptableAsset::GetAssetPath() const -> const std::string &;
    ```

    ```cpp
    auto Armory::Start() -> void {
        const auto *axe{ dynamic_cast<const Weapon *>( LoadScriptableAsset( "Assets/Data/Axe.mktasset" ) ) };

        if ( axe ) {
            Debug::Log( axe->GetAssetPath() + " does " + std::to_string( axe->Damage ) + " damage." );
        }
    }
    ```

## Game classes

Loading a level removes every actor of the level before it, so whatever has to survive, such as the score or the inventory, needs another home. That home is a set of behaviours that the engine creates by itself, which never appear in a scene. A `GameInstance` exists once from the start of the game to its end, and Project Settings, Game classes names which class it is. A `GameInstanceSubsystem` lives just as long, but you can have any number of them and you do not have to register them anywhere: declare the class and it exists. A `GameMode` and a `GameState` are made anew with every level, and are meant for its rules and for its running state. A `WorldSubsystem` is also made anew with every level, and again you can have any number.

They are ordinary behaviours, so they get `Awake`, `Update` and the rest. In C# and C++ you derive from the class of that name. In Lua you set `Kind`.

=== "C#"

    ```csharp
    using Mikoto;

    public sealed class Score : GameInstanceSubsystem
    {
        public int Points { get; private set; }

        public void Add(int points)
        {
            Points += points;
        }
    }
    ```

=== "Lua"

    ```lua
    local Score = {
        Kind = "GameInstanceSubsystem",
    }

    function Score:Awake()
        self.Points = 0
    end

    function Score:Add( points )
        self.Points += points
    end

    return Score
    ```

=== "C++"

    ```cpp
    #include <MikotoScript.hh>

    MKT_CLASS()
    class Score final : public mikoto::script::GameInstanceSubsystem {
        MKT_GENERATED_BODY()

    public:
        auto Add( int points ) -> void { mPoints += points; }
        auto GetPoints() const -> int { return mPoints; }

    private:
        int mPoints{};
    };
    ```

### Finding a game class

C# finds them by type. Every kind has a static `Get`, so `GameMode.Get<Rules>()` returns the game mode of the level when it is a `Rules`, and `GameInstance.GetSubsystem<Score>()` returns a subsystem of the game. C++ has `GetGameInstance`, `GetSubsystem` for the subsystems of the game, and `GetLevelObject` for a game mode, a game state or a world subsystem. Lua goes through the two actors that hold them, `Game.InstanceActor` and `Game.LevelActor`, which are described under [Game](scenes-and-settings.md#game). Each of these returns nothing when there is no such object.

=== "C#"

    ```csharp
    static T? GameInstance.Get<T>()
    static T? GameInstance.GetSubsystem<T>()
    static T? GameInstanceSubsystem.Get<T>()
    static T? GameMode.Get<T>()
    static T? GameState.Get<T>()
    static T? WorldSubsystem.Get<T>()
    ```

    ```csharp
    private void OnTriggerEnter(Collider other)
    {
        var score = GameInstance.GetSubsystem<Score>();
        var rules = GameMode.Get<Rules>();

        if (score is not null && rules is not null)
        {
            score.Add(rules.CoinValue);
        }
    }
    ```

=== "Lua"

    ```lua
    Game.InstanceActor:GetBehaviour( name: string ) -> any
    Game.LevelActor:GetBehaviour( name: string ) -> any
    ```

    ```lua
    function Coin:OnTriggerEnter( other )
        local score = Game.InstanceActor:GetBehaviour( "Score" )
        local rules = Game.LevelActor:GetBehaviour( "Rules" )

        if score and rules then
            score:Add( rules.CoinValue )
        end
    end
    ```

=== "C++"

    ```cpp
    template<typename T> auto GetGameInstance() -> T *;
    template<typename T> auto GetSubsystem() -> T *;
    template<typename T> auto GetLevelObject() -> T *;
    ```

    ```cpp
    auto Coin::OnTriggerEnter( const Collider & ) -> void {
        auto *score{ GetSubsystem<Score>() };
        const auto *rules{ GetLevelObject<Rules>() };

        if ( score && rules ) {
            score->Add( rules->CoinValue );
        }
    }
    ```
