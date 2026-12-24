# Actors and transforms

An actor is anything in a scene: a player, a lamp, a wall, or an empty point that only marks a place. By itself it is a name and a position, and everything else about it comes from the components and the behaviours that sit on it. This page is about finding actors, making and removing them, reaching what is on them, and moving them.

## Actor

### Name, Tag and CompareTag

`Name` is the name the Hierarchy shows. It does not have to be unique. `Tag` is a label that says what kind of thing the actor is, and it is either `Untagged` or one of the tags listed in Project Settings, Tags and layers. Setting a tag that the project does not have is an error. To test for a tag, use `CompareTag`, which takes the tag to compare with and answers true or false.

=== "C#"

    ```csharp
    string Name { get; set; }
    string Tag { get; set; }
    bool CompareTag(string tag)
    ```

    ```csharp
    private void OnTriggerEnter(Collider other)
    {
        var visitor = other.Actor;

        if (visitor.CompareTag("Player"))
        {
            Debug.Log($"{visitor.Name} with the tag {visitor.Tag} went through.");
            visitor.Name = "Traveller";
            visitor.Tag = "Untagged";
        }
    }
    ```

=== "Lua"

    ```lua
    Actor.Name: string
    Actor.Tag: string
    Actor:CompareTag( tag: string ) -> boolean
    ```

    ```lua
    function Portal:OnTriggerEnter( other )
        local visitor = other.Actor

        if visitor:CompareTag( "Player" ) then
            Debug.Log( `{visitor.Name} with the tag {visitor.Tag} went through.` )
            visitor.Name = "Traveller"
            visitor.Tag = "Untagged"
        end
    end
    ```

=== "C++"

    ```cpp
    auto GetName() -> std::string;
    auto SetName( std::string_view value ) -> void;
    auto GetTag() -> std::string;
    auto SetTag( std::string_view value ) -> void;
    auto CompareTag( std::string_view tag ) -> bool;
    ```

    ```cpp
    auto Portal::OnTriggerEnter( const Collider &other ) -> void {
        const auto visitor{ other.GetActor() };

        if ( visitor.CompareTag( "Player" ) ) {
            Debug::Log( visitor.GetName() + " with the tag " + visitor.GetTag() + " went through." );
            visitor.SetName( "Traveller" );
            visitor.SetTag( "Untagged" );
        }
    }
    ```

### Layer

The layer is a number from 0 to 31 that physics uses to decide what touches what, and that a raycast can use to look only for certain things. Layers have names in Project Settings, Tags and layers, and [LayerMask](physics.md#layermask) turns a name into its number. A number outside that range is an error.

=== "C#"

    ```csharp
    int Layer { get; set; }
    ```

    ```csharp
    // Let raycasts pass through this actor from now on.
    Actor.Layer = LayerMask.NameToLayer("Ignore Raycast");
    ```

=== "Lua"

    ```lua
    Actor.Layer: number
    ```

    ```lua
    -- Let raycasts pass through this actor from now on.
    self.Actor.Layer = LayerMask.NameToLayer( "Ignore Raycast" )
    ```

=== "C++"

    ```cpp
    auto GetLayer() -> std::int32_t;
    auto SetLayer( std::int32_t value ) -> void;
    ```

    ```cpp
    // Let raycasts pass through this actor from now on.
    GetActor().SetLayer( LayerMask::NameToLayer( "Ignore Raycast" ) );
    ```

### SetActive, ActiveSelf and ActiveInHierarchy

`SetActive` switches an actor on or off together with everything below it. An inactive actor is not drawn, does not collide and its behaviours do not run, but it keeps its state and can be switched on again. `ActiveSelf` is what was set on this actor alone. `ActiveInHierarchy` is whether it is really active, which also needs every parent above it to be. Since a behaviour on an inactive actor gets no messages, an actor cannot switch itself on again. Keep the script that does that somewhere else.

=== "C#"

    ```csharp
    void SetActive(bool value)
    bool ActiveSelf { get; }
    bool ActiveInHierarchy { get; }
    ```

    ```csharp
    // Fields: Menu is an Actor.
    private void Update()
    {
        if (Input.GetKeyDown(Key.Escape))
        {
            Menu.SetActive(!Menu.ActiveSelf);
        }

        if (Menu.ActiveInHierarchy)
        {
            Time.TimeScale = 0;
        }
    }
    ```

=== "Lua"

    ```lua
    Actor:SetActive( value: boolean )
    Actor.ActiveSelf: boolean  -- read-only
    Actor.ActiveInHierarchy: boolean  -- read-only
    ```

    ```lua
    -- Fields: Menu is an Actor.
    function PauseMenu:Update()
        if Input.GetKeyDown( Key.Escape ) then
            self.Menu:SetActive( not self.Menu.ActiveSelf )
        end

        if self.Menu.ActiveInHierarchy then
            Time.TimeScale = 0
        end
    end
    ```

=== "C++"

    ```cpp
    auto SetActive( bool value ) -> void;
    auto GetActiveSelf() -> bool;
    auto GetActiveInHierarchy() -> bool;
    ```

    ```cpp
    // Fields: Menu is an Actor.
    auto PauseMenu::Update() -> void {
        if ( Input::GetKeyDown( Key::eEscape ) ) {
            Menu->SetActive( !Menu->GetActiveSelf() );
        }

        if ( Menu->GetActiveInHierarchy() ) {
            Time::SetTimeScale( 0.0f );
        }
    }
    ```

### Transform

The transform of the actor, which holds its position, rotation, scale and parent. Every actor has one. Its members are described [below](#transform_1).

=== "C#"

    ```csharp
    Transform? Transform { get; }
    ```

    ```csharp
    // Fields: Target is an Actor.
    Target.Transform.Position = new Vector3(0, 1, 0);
    ```

=== "Lua"

    ```lua
    Actor.Transform: Transform?  -- read-only
    ```

    ```lua
    -- Fields: Target is an Actor.
    self.Target.Transform.Position = Vector3( 0, 1, 0 )
    ```

=== "C++"

    ```cpp
    auto GetTransform() -> std::optional<Transform>;
    ```

    ```cpp
    // Fields: Target is an Actor.
    Target->GetTransform()->SetPosition( Vector3{ 0.0f, 1.0f, 0.0f } );
    ```

### Find, FindWithTag and FindActorsWithTag

`Find` returns the first actor in the scene with the given name, `FindWithTag` the first one with the given tag, and `FindActorsWithTag` all of them, in the order they were created. The first two return nothing when there is no such actor, and the last one returns an empty list. They look through the whole scene, so call them once in `Start` and keep the result instead of calling them in every frame.

=== "C#"

    ```csharp
    static Actor? Find(string name)
    static Actor? FindWithTag(string tag)
    static Actor[] FindActorsWithTag(string tag)
    ```

    ```csharp
    private void Start()
    {
        _player = Actor.FindWithTag("Player");

        var exit = Actor.Find("Exit");
        exit.SetActive(false);

        var coins = Actor.FindActorsWithTag("Coin");
        Debug.Log($"{coins.Length} coins to collect.");

        foreach (var coin in coins)
        {
            coin.Transform.Rotate(new Vector3(0, 45, 0));
        }
    }
    ```

=== "Lua"

    ```lua
    Actor.Find( name: string ) -> Actor?
    Actor.FindWithTag( tag: string ) -> Actor?
    Actor.FindActorsWithTag( tag: string ) -> { Actor }
    ```

    ```lua
    function Level:Start()
        self.player = Actor.FindWithTag( "Player" )

        local exit = Actor.Find( "Exit" )
        exit:SetActive( false )

        local coins = Actor.FindActorsWithTag( "Coin" )
        Debug.Log( `{#coins} coins to collect.` )

        for _, coin in coins do
            coin.Transform:Rotate( Vector3( 0, 45, 0 ) )
        end
    end
    ```

=== "C++"

    ```cpp
    static auto Find( std::string_view name ) -> std::optional<Actor>;
    static auto FindWithTag( std::string_view tag ) -> std::optional<Actor>;
    static auto FindActorsWithTag( std::string_view tag ) -> std::vector<Actor>;
    ```

    ```cpp
    auto Level::Start() -> void {
        mPlayer = Actor::FindWithTag( "Player" );

        auto exit{ Actor::Find( "Exit" ) };
        exit->SetActive( false );

        const auto coins{ Actor::FindActorsWithTag( "Coin" ) };
        Debug::Log( std::to_string( coins.size() ) + " coins to collect." );

        for ( const auto &coin: coins ) {
            coin.GetTransform()->Rotate( Vector3{ 0.0f, 45.0f, 0.0f } );
        }
    }
    ```

### Instantiate

Makes a copy of an actor that is already in the scene, with its children, its components and its behaviours, and returns the copy. The position and the rotation are in the world. The last parameter is the transform to attach it to, and without it the copy stands on its own. The behaviours of the copy wake up at the next frame, so do not expect their `Awake` to have run when the call returns.

=== "C#"

    ```csharp
    static Actor? Instantiate(Actor? original, Vector3 position, Quaternion rotation, Transform? parent = null)
    ```

    ```csharp
    // Fields: Barrel is an Actor.
    var copy = Actor.Instantiate(Barrel, new Vector3(4, 0, 0), Quaternion.Identity);
    copy.Name = "Second barrel";
    ```

=== "Lua"

    ```lua
    Actor.Instantiate( original: Actor?, position: Vector3, rotation: Quaternion, parent: Transform? ) -> Actor?
    ```

    ```lua
    -- Fields: Barrel is an Actor.
    local copy = Actor.Instantiate( self.Barrel, Vector3( 4, 0, 0 ), Quaternion.Identity )
    copy.Name = "Second barrel"
    ```

=== "C++"

    ```cpp
    static auto Instantiate( const Actor *original, const Vector3 &position, const Quaternion &rotation, const Transform *parent = nullptr ) -> std::optional<Actor>;
    ```

    ```cpp
    // Fields: Barrel is an Actor.
    auto copy{ Actor::Instantiate( &*Barrel, Vector3{ 4.0f, 0.0f, 0.0f }, kIdentity ) };
    copy->SetName( "Second barrel" );
    ```

### InstantiatePrefab

Makes a new actor from a prefab file and returns it. The path is relative to the project, and the other parameters are those of `Instantiate`. The file is read the first time and kept, so making many copies of the same prefab is cheap. This is how you spawn bullets, enemies and effects. In C# there is also an `Instantiate` that takes a `Prefab` field in place of the path, and in C++ the path of such a field is its `mPath`.

=== "C#"

    ```csharp
    static Actor? InstantiatePrefab(string path, Vector3 position, Quaternion rotation, Transform? parent = null)
    ```

    ```csharp
    // Fields: Seconds and Left are numbers.
    private void Update()
    {
        Left -= Time.DeltaTime;

        if (Left <= 0)
        {
            Left = Seconds;
            Actor.InstantiatePrefab("Assets/Prefabs/Enemy.mktprefab", Transform.Position, Transform.Rotation);
        }
    }
    ```

=== "Lua"

    ```lua
    Actor.InstantiatePrefab( path: string, position: Vector3, rotation: Quaternion, parent: Transform? ) -> Actor?
    ```

    ```lua
    -- Fields: Seconds and Left are numbers.
    function Spawner:Update()
        self.Left -= Time.DeltaTime

        if self.Left <= 0 then
            self.Left = self.Seconds
            Actor.InstantiatePrefab( "Assets/Prefabs/Enemy.mktprefab", self.Transform.Position, self.Transform.Rotation )
        end
    end
    ```

=== "C++"

    ```cpp
    static auto InstantiatePrefab( std::string_view path, const Vector3 &position, const Quaternion &rotation, const Transform *parent = nullptr ) -> std::optional<Actor>;
    ```

    ```cpp
    // Fields: Seconds and Left are numbers.
    auto Spawner::Update() -> void {
        Left -= Time::GetDeltaTime();

        if ( Left <= 0.0f ) {
            Left = Seconds;
            Actor::InstantiatePrefab( "Assets/Prefabs/Enemy.mktprefab", GetTransform().GetPosition(), GetTransform().GetRotation() );
        }
    }
    ```

### Destroy

Removes an actor and everything below it. It goes away at the end of the frame and not in the middle of your code, so the lines after the call can still use it. The second parameter is a number of seconds to wait first, which is an easy way to give something a limited life. To remove the actor the script is on, pass its own `Actor`. In C++ the function takes a pointer.

=== "C#"

    ```csharp
    static void Destroy(Actor? actor, float delay = 0)
    ```

    ```csharp
    private void Start()
    {
        // Gone after five seconds, whatever happens.
        Actor.Destroy(Actor, 5);
    }

    private void OnCollisionEnter(Collision collision)
    {
        Actor.Destroy(Actor);
    }
    ```

=== "Lua"

    ```lua
    Actor.Destroy( actor: Actor?, delay: number? )
    ```

    ```lua
    function Bullet:Start()
        -- Gone after five seconds, whatever happens.
        Actor.Destroy( self.Actor, 5 )
    end

    function Bullet:OnCollisionEnter( collision )
        Actor.Destroy( self.Actor )
    end
    ```

=== "C++"

    ```cpp
    static auto Destroy( const Actor *actor, float delay = 0.0f ) -> void;
    ```

    ```cpp
    auto Bullet::Start() -> void {
        // Gone after five seconds, whatever happens.
        const auto self{ GetActor() };
        Actor::Destroy( &self, 5.0f );
    }

    auto Bullet::OnCollisionEnter( const Collision & ) -> void {
        const auto self{ GetActor() };
        Actor::Destroy( &self );
    }
    ```

## Components of an actor

### GetComponent

Returns the component of the type you name, or nothing when the actor has none of that type. In C# and C++ the type goes between angle brackets, and in Lua its name is a text. C# lets you leave out the actor when you mean your own, and there the same function also finds your behaviours. In Lua your behaviours are found with `GetBehaviour`, and in C++ with the function `GetBehaviour` that stands alone and returns a pointer. A lookup only finds behaviours written in the same language as the script that asks. To reach one written in another, see [Behaviours by name](#hasbehaviour-addbehaviour-and-removebehaviour).

=== "C#"

    ```csharp
    T? GetComponent<T>()
    ```

    ```csharp
    // Fields: Health is a Health.
    private void OnTriggerEnter(Collider other)
    {
        // Health is a behaviour of this project.
        var health = other.Actor.GetComponent<Health>();
        var body = other.Actor.GetComponent<Rigidbody>();

        if (health is not null && body is not null)
        {
            health.Hurt(body.Mass);
        }
    }
    ```

=== "Lua"

    ```lua
    Actor:GetComponent( name: string ) -> any
    Actor:GetBehaviour( name: string ) -> any
    ```

    ```lua
    -- Fields: Health is a Health.
    function Player:OnTriggerEnter( other )
        -- Health is a behaviour of this project.
        local health = other.Actor:GetBehaviour( "Health" )
        local body = other.Actor:GetComponent( "Rigidbody" )

        if health and body then
            health:Hurt( body.Mass )
        end
    end
    ```

=== "C++"

    ```cpp
    template<typename T> auto GetComponent() const -> std::optional<T>;
    template<typename T> auto GetBehaviour( const Object &object ) -> T *;
    ```

    ```cpp
    // Fields: Health is a Health.
    auto Player::OnTriggerEnter( const Collider &other ) -> void {
        // Health is a behaviour of this project.
        auto *health{ GetBehaviour<Health>( other.GetActor() ) };
        const auto body{ other.GetActor().GetComponent<Rigidbody>() };

        if ( health && body ) {
            health->Hurt( body->GetMass() );
        }
    }
    ```

### TryGetComponent, GetComponents, GetComponentInChildren and GetComponentInParent

C# has four more ways to look. `TryGetComponent` answers whether the component is there and hands it over in the same step. `GetComponents` returns all of a type, which is useful when an actor has several of the same behaviour. `GetComponentInChildren` looks on the actor and then on everything below it, and `GetComponentInParent` on the actor and then on everything above it. Lua and C++ do not have these, and you walk through the hierarchy yourself there with `Parent` and `GetChild`, as the example does.

=== "C#"

    ```csharp
    bool TryGetComponent<T>(out T component)
    T[] GetComponents<T>()
    T? GetComponentInChildren<T>()
    T? GetComponentInParent<T>()
    ```

    ```csharp
    private void Start()
    {
        if (Actor.TryGetComponent<AudioSource>(out var sound))
        {
            sound.Volume = 0.5f;
        }

        var owner = GetComponentInParent<CharacterController>();
        var muzzle = GetComponentInChildren<Light>();
        var scripts = Actor.GetComponents<Behaviour>();
        Debug.Log($"{scripts.Length} scripts, owner: {owner?.Actor.Name}, light: {muzzle?.Actor.Name}");
    }
    ```

=== "Lua"

    ```lua
    function Weapon:Start()
        -- The first actor above this one that has a CharacterController.
        local place = self.Transform.Parent

        while place and not place.Actor:GetComponent( "CharacterController" ) do
            place = place.Parent
        end

        if place then
            Debug.Log( `The owner is {place.Actor.Name}` )
        end
    end
    ```

=== "C++"

    ```cpp
    auto Weapon::Start() -> void {
        // The first actor above this one that has a CharacterController.
        auto place{ GetTransform().GetParent() };

        while ( place && !place->GetActor().GetComponent<CharacterController>() ) {
            place = place->GetParent();
        }

        if ( place ) {
            Debug::Log( "The owner is " + place->GetActor().GetName() );
        }
    }
    ```

### AddComponent and RemoveComponent

`AddComponent` gives the actor a component with the same starting values that the Add Component menu uses, and returns it. When the actor already has one, it returns that. It returns nothing for a transform, which every actor has, for `Collider` and `Renderer`, which each stand for several kinds of component, and for a physics component that the scene's physics engine cannot simulate. `RemoveComponent` takes a component away and answers whether there was one. In C#, `AddComponent` also adds a behaviour and returns it with its `Awake` and `OnEnable` already run. In C++ the function `AddBehaviour` does that.

=== "C#"

    ```csharp
    T? AddComponent<T>()
    bool RemoveComponent<T>()
    ```

    ```csharp
    private void OnMouseDown()
    {
        if (!Actor.RemoveComponent<Light>())
        {
            // There was none, so light the torch.
            var flame = Actor.AddComponent<Light>();
            flame.Color = new Color(1, 0.6f, 0.2f);
            flame.Intensity = 900;
        }
    }
    ```

=== "Lua"

    ```lua
    Actor:AddComponent( name: string ) -> any
    Actor:RemoveComponent( name: string ) -> boolean
    ```

    ```lua
    function Torch:OnMouseDown()
        if not self.Actor:RemoveComponent( "Light" ) then
            -- There was none, so light the torch.
            local flame = self.Actor:AddComponent( "Light" )
            flame.Color = Color( 1, 0.6, 0.2, 1 )
            flame.Intensity = 900
        end
    end
    ```

=== "C++"

    ```cpp
    template<typename T> auto AddComponent() const -> std::optional<T>;
    template<typename T> auto RemoveComponent() const -> bool;
    template<typename T> auto AddBehaviour( const Actor &actor ) -> T *;
    ```

    ```cpp
    auto Torch::OnMouseDown() -> void {
        if ( !GetActor().RemoveComponent<Light>() ) {
            // There was none, so light the torch.
            const auto flame{ GetActor().AddComponent<Light>() };
            flame->SetColor( Color{ 1.0f, 0.6f, 0.2f, 1.0f } );
            flame->SetIntensity( 900.0f );
        }
    }
    ```

### HasComponent, AddEngineComponent and RemoveEngineComponent

These do the same as the functions above, but take the type as a value of [ComponentType](enumerations.md#componenttype) and answer only true or false. You need them when the type is not known while you write the script, for instance because it comes from a field or a table. `AddEngineComponent` is true when the actor has the component afterwards, so also when it had it before. `RemoveEngineComponent` is true when there was one to remove.

=== "C#"

    ```csharp
    bool HasComponent(ComponentType type)
    bool AddEngineComponent(ComponentType type)
    bool RemoveEngineComponent(ComponentType type)
    ```

    ```csharp
    var me = Actor;

    if (!me.HasComponent(ComponentType.AudioSource))
    {
        me.AddEngineComponent(ComponentType.AudioSource);
    }

    if (me.RemoveEngineComponent(ComponentType.Light))
    {
        Debug.Log("The light is gone.");
    }
    ```

=== "Lua"

    ```lua
    Actor:HasComponent( type: ComponentType ) -> boolean
    Actor:AddEngineComponent( type: ComponentType ) -> boolean
    Actor:RemoveEngineComponent( type: ComponentType ) -> boolean
    ```

    ```lua
    local me = self.Actor

    if not me:HasComponent( ComponentType.AudioSource ) then
        me:AddEngineComponent( ComponentType.AudioSource )
    end

    if me:RemoveEngineComponent( ComponentType.Light ) then
        Debug.Log( "The light is gone." )
    end
    ```

=== "C++"

    ```cpp
    auto HasComponent( ComponentType type ) -> bool;
    auto AddEngineComponent( ComponentType type ) -> bool;
    auto RemoveEngineComponent( ComponentType type ) -> bool;
    ```

    ```cpp
    const auto me{ GetActor() };

    if ( !me.HasComponent( ComponentType::eAudioSource ) ) {
        me.AddEngineComponent( ComponentType::eAudioSource );
    }

    if ( me.RemoveEngineComponent( ComponentType::eLight ) ) {
        Debug::Log( "The light is gone." );
    }
    ```

### HasBehaviour, AddBehaviour and RemoveBehaviour

These handle behaviours by the name of their class, whatever language they are written in. For a Lua behaviour the name is that of its file without the extension. The second parameter restricts the search to one language, and without it all three are searched. `HasBehaviour` answers whether the actor has one. `AddBehaviour` adds a new one, whose `Awake` and `OnEnable` have run when the call returns and whose `Start` runs before the next `Update`, and it is false when no such class exists. `RemoveBehaviour` removes the first one of that class at the next frame and is true when there was one.

=== "C#"

    ```csharp
    bool HasBehaviour(string className, BehaviourLanguage language = BehaviourLanguage.Any)
    bool AddBehaviour(string className, BehaviourLanguage language = BehaviourLanguage.Any)
    bool RemoveBehaviour(string className, BehaviourLanguage language = BehaviourLanguage.Any)
    ```

    ```csharp
    // Fields: Target is an Actor.
    if (Target.HasBehaviour("Frozen"))
    {
        Target.RemoveBehaviour("Frozen");
    }
    else
    {
        Target.AddBehaviour("Frozen", BehaviourLanguage.Lua);
    }
    ```

=== "Lua"

    ```lua
    Actor:HasBehaviour( className: string, language: BehaviourLanguage? ) -> boolean
    Actor:AddBehaviour( className: string, language: BehaviourLanguage? ) -> boolean
    Actor:RemoveBehaviour( className: string, language: BehaviourLanguage? ) -> boolean
    ```

    ```lua
    -- Fields: Target is an Actor.
    if self.Target:HasBehaviour( "Frozen" ) then
        self.Target:RemoveBehaviour( "Frozen" )
    else
        self.Target:AddBehaviour( "Frozen", BehaviourLanguage.Lua )
    end
    ```

=== "C++"

    ```cpp
    auto HasBehaviour( std::string_view className, BehaviourLanguage language = BehaviourLanguage::eAny ) -> bool;
    auto AddBehaviour( std::string_view className, BehaviourLanguage language = BehaviourLanguage::eAny ) -> bool;
    auto RemoveBehaviour( std::string_view className, BehaviourLanguage language = BehaviourLanguage::eAny ) -> bool;
    ```

    ```cpp
    // Fields: Target is an Actor.
    if ( Target->HasBehaviour( "Frozen" ) ) {
        Target->RemoveBehaviour( "Frozen" );
    }
    else {
        Target->AddBehaviour( "Frozen", BehaviourLanguage::eLua );
    }
    ```

### GetBehaviourEnabled and SetBehaviourEnabled

They read and change the check box of a behaviour that you address by the name of its class. When the actor has several of that class, the first one is meant. Without one, reading gives false.

=== "C#"

    ```csharp
    bool GetBehaviourEnabled(string className)
    void SetBehaviourEnabled(string className, bool value)
    ```

    ```csharp
    // Fields: Enemy is an Actor.
    if (Enemy.GetBehaviourEnabled("Patrol"))
    {
        Enemy.SetBehaviourEnabled("Patrol", false);
        Enemy.SetBehaviourEnabled("Chase", true);
    }
    ```

=== "Lua"

    ```lua
    Actor:GetBehaviourEnabled( className: string ) -> boolean
    Actor:SetBehaviourEnabled( className: string, value: boolean )
    ```

    ```lua
    -- Fields: Enemy is an Actor.
    if self.Enemy:GetBehaviourEnabled( "Patrol" ) then
        self.Enemy:SetBehaviourEnabled( "Patrol", false )
        self.Enemy:SetBehaviourEnabled( "Chase", true )
    end
    ```

=== "C++"

    ```cpp
    auto GetBehaviourEnabled( std::string_view className ) -> bool;
    auto SetBehaviourEnabled( std::string_view className, bool value ) -> void;
    ```

    ```cpp
    // Fields: Enemy is an Actor.
    if ( Enemy->GetBehaviourEnabled( "Patrol" ) ) {
        Enemy->SetBehaviourEnabled( "Patrol", false );
        Enemy->SetBehaviourEnabled( "Chase", true );
    }
    ```

### GetBehaviourFloat, GetBehaviourBool, GetBehaviourString and their setters

A script in one language cannot hold an object of another, but it can read and write the saved fields of a behaviour by name. The first parameter is the class, the second the field, and a setter takes the new value as the third. There is one pair for numbers, one for truth values and one for texts. Reading goes through all the fields of the behaviour each time, so keep a value you need often instead of asking for it many times in a frame. Within one language, use the behaviour itself, which is both faster and easier to read.

=== "C#"

    ```csharp
    float GetBehaviourFloat(string className, string field)
    void SetBehaviourFloat(string className, string field, float value)
    bool GetBehaviourBool(string className, string field)
    void SetBehaviourBool(string className, string field, bool value)
    string GetBehaviourString(string className, string field)
    void SetBehaviourString(string className, string field, string value)
    ```

    ```csharp
    // Fields: Player is an Actor.
    var health = Player.GetBehaviourFloat("Health", "Current");
    Player.SetBehaviourFloat("Health", "Current", health - 10);

    if (!Player.GetBehaviourBool("Inventory", "HasKey"))
    {
        Player.SetBehaviourBool("Inventory", "HasKey", true);
        Player.SetBehaviourString("Inventory", "KeyName", "Rusty key");
    }

    Debug.Log(Player.GetBehaviourString("Inventory", "KeyName"));
    ```

=== "Lua"

    ```lua
    Actor:GetBehaviourFloat( className: string, field: string ) -> number
    Actor:SetBehaviourFloat( className: string, field: string, value: number )
    Actor:GetBehaviourBool( className: string, field: string ) -> boolean
    Actor:SetBehaviourBool( className: string, field: string, value: boolean )
    Actor:GetBehaviourString( className: string, field: string ) -> string
    Actor:SetBehaviourString( className: string, field: string, value: string )
    ```

    ```lua
    -- Fields: Player is an Actor.
    local health = self.Player:GetBehaviourFloat( "Health", "Current" )
    self.Player:SetBehaviourFloat( "Health", "Current", health - 10 )

    if not self.Player:GetBehaviourBool( "Inventory", "HasKey" ) then
        self.Player:SetBehaviourBool( "Inventory", "HasKey", true )
        self.Player:SetBehaviourString( "Inventory", "KeyName", "Rusty key" )
    end

    Debug.Log( self.Player:GetBehaviourString( "Inventory", "KeyName" ) )
    ```

=== "C++"

    ```cpp
    auto GetBehaviourFloat( std::string_view className, std::string_view field ) -> float;
    auto SetBehaviourFloat( std::string_view className, std::string_view field, float value ) -> void;
    auto GetBehaviourBool( std::string_view className, std::string_view field ) -> bool;
    auto SetBehaviourBool( std::string_view className, std::string_view field, bool value ) -> void;
    auto GetBehaviourString( std::string_view className, std::string_view field ) -> std::string;
    auto SetBehaviourString( std::string_view className, std::string_view field, std::string_view value ) -> void;
    ```

    ```cpp
    // Fields: Player is an Actor.
    const auto health{ Player->GetBehaviourFloat( "Health", "Current" ) };
    Player->SetBehaviourFloat( "Health", "Current", health - 10.0f );

    if ( !Player->GetBehaviourBool( "Inventory", "HasKey" ) ) {
        Player->SetBehaviourBool( "Inventory", "HasKey", true );
        Player->SetBehaviourString( "Inventory", "KeyName", "Rusty key" );
    }

    Debug::Log( Player->GetBehaviourString( "Inventory", "KeyName" ) );
    ```

## Transform

A transform says where an actor is, how it is turned and how large it is. Actors can hang below other actors, and then there are two ways to look at a position: in the world, or relative to the parent. The names that start with `Local` are relative to the parent, and the others are in the world. For an actor without a parent, both are the same.

### Position and LocalPosition

The place of the actor in metres. Reading gives a copy, so to change one part you read the vector, change it and write it back. Setting the position moves the actor there at once, through anything in between. For something with a rigidbody or a character controller, use the functions of the [physics](physics.md) instead, or the physics engine and your script will pull it in two directions.

=== "C#"

    ```csharp
    Vector3 Position { get; set; }
    Vector3 LocalPosition { get; set; }
    ```

    ```csharp
    // Fields: Speed is a number.
    Transform.Position += Transform.Forward * Speed * Time.DeltaTime;

    // Half a metre above the parent, wherever that is.
    Transform.LocalPosition = new Vector3(0, 0.5f, 0);
    ```

=== "Lua"

    ```lua
    Transform.Position: Vector3
    Transform.LocalPosition: Vector3
    ```

    ```lua
    -- Fields: Speed is a number.
    self.Transform.Position += self.Transform.Forward * self.Speed * Time.DeltaTime

    -- Half a metre above the parent, wherever that is.
    self.Transform.LocalPosition = Vector3( 0, 0.5, 0 )
    ```

=== "C++"

    ```cpp
    auto GetPosition() -> Vector3;
    auto SetPosition( const Vector3 &value ) -> void;
    auto GetLocalPosition() -> Vector3;
    auto SetLocalPosition( const Vector3 &value ) -> void;
    ```

    ```cpp
    // Fields: Speed is a number.
    GetTransform().SetPosition( GetTransform().GetPosition() + ( GetTransform().GetForward() * Speed * Time::GetDeltaTime() ) );

    // Half a metre above the parent, wherever that is.
    GetTransform().SetLocalPosition( Vector3{ 0.0f, 0.5f, 0.0f } );
    ```

### Rotation and LocalRotation

The orientation as a quaternion, which is a way to store a rotation that can be combined and blended without trouble. You rarely write its four numbers yourself. Make one with the functions of [Quaternion](math.md#quaternion), such as `Euler` or `LookRotation`.

=== "C#"

    ```csharp
    Quaternion Rotation { get; set; }
    Quaternion LocalRotation { get; set; }
    ```

    ```csharp
    // Fields: Target is an Actor.
    var toTarget = Target.Transform.Position - Transform.Position;
    var wanted = Quaternion.LookRotation(toTarget);
    Transform.Rotation = Quaternion.Slerp(Transform.Rotation, wanted, 5 * Time.DeltaTime);

    // Straight again, as seen from the parent.
    Target.Transform.LocalRotation = Quaternion.Identity;
    ```

=== "Lua"

    ```lua
    Transform.Rotation: Quaternion
    Transform.LocalRotation: Quaternion
    ```

    ```lua
    -- Fields: Target is an Actor.
    local toTarget = self.Target.Transform.Position - self.Transform.Position
    local wanted = Quaternion.LookRotation( toTarget )
    self.Transform.Rotation = Quaternion.Slerp( self.Transform.Rotation, wanted, 5 * Time.DeltaTime )

    -- Straight again, as seen from the parent.
    self.Target.Transform.LocalRotation = Quaternion.Identity
    ```

=== "C++"

    ```cpp
    auto GetRotation() -> Quaternion;
    auto SetRotation( const Quaternion &value ) -> void;
    auto GetLocalRotation() -> Quaternion;
    auto SetLocalRotation( const Quaternion &value ) -> void;
    ```

    ```cpp
    // Fields: Target is an Actor.
    const auto toTarget{ Target->GetTransform()->GetPosition() - GetTransform().GetPosition() };
    const auto wanted{ LookRotation( toTarget ) };
    GetTransform().SetRotation( Slerp( GetTransform().GetRotation(), wanted, 5.0f * Time::GetDeltaTime() ) );

    // Straight again, as seen from the parent.
    Target->GetTransform()->SetLocalRotation( kIdentity );
    ```

### EulerAngles and LocalEulerAngles

The same orientation as three angles in degrees, about the X, the Y and the Z axis, which are the numbers the Inspector shows. They are easy to read and good for setting a rotation. Do not add to them frame after frame, because the same orientation can be written with different angles and the numbers may jump. Use `Rotate` for that, or keep the angle in a field of your own.

=== "C#"

    ```csharp
    Vector3 EulerAngles { get; set; }
    Vector3 LocalEulerAngles { get; set; }
    ```

    ```csharp
    // Fields: Yaw is a number.
    Yaw += Input.MouseDelta.X * 0.2f;
    Transform.EulerAngles = new Vector3(0, Yaw, 0);

    Debug.Log($"Turned by {Transform.LocalEulerAngles.Y} degrees.");
    ```

=== "Lua"

    ```lua
    Transform.EulerAngles: Vector3
    Transform.LocalEulerAngles: Vector3
    ```

    ```lua
    -- Fields: Yaw is a number.
    self.Yaw += Input.MouseDelta.X * 0.2
    self.Transform.EulerAngles = Vector3( 0, self.Yaw, 0 )

    Debug.Log( `Turned by {self.Transform.LocalEulerAngles.Y} degrees.` )
    ```

=== "C++"

    ```cpp
    auto GetEulerAngles() -> Vector3;
    auto SetEulerAngles( const Vector3 &value ) -> void;
    auto GetLocalEulerAngles() -> Vector3;
    auto SetLocalEulerAngles( const Vector3 &value ) -> void;
    ```

    ```cpp
    // Fields: Yaw is a number.
    Yaw += Input::GetMouseDelta().mX * 0.2f;
    GetTransform().SetEulerAngles( Vector3{ 0.0f, Yaw, 0.0f } );

    Debug::Log( "Turned by " + std::to_string( GetTransform().GetLocalEulerAngles().mY ) + " degrees." );
    ```

### LocalScale

The size relative to the parent, one factor for each axis. One is the original size and two is twice as large. There is no scale in the world, because a turned child of an unevenly scaled parent has none that could be written as three numbers.

=== "C#"

    ```csharp
    Vector3 LocalScale { get; set; }
    ```

    ```csharp
    if (Input.GetKeyDown(Key.G))
    {
        Transform.LocalScale = Transform.LocalScale * 1.5f;
    }
    ```

=== "Lua"

    ```lua
    Transform.LocalScale: Vector3
    ```

    ```lua
    if Input.GetKeyDown( Key.G ) then
        self.Transform.LocalScale = self.Transform.LocalScale * 1.5
    end
    ```

=== "C++"

    ```cpp
    auto GetLocalScale() -> Vector3;
    auto SetLocalScale( const Vector3 &value ) -> void;
    ```

    ```cpp
    if ( Input::GetKeyDown( Key::eG ) ) {
        GetTransform().SetLocalScale( GetTransform().GetLocalScale() * 1.5f );
    }
    ```

### Forward, Right and Up

The directions in which the actor's own axes point in the world, each one metre long. `Forward` is where it looks, and with these three you can say one metre to my left or two metres above my head whichever way the actor is turned. They can only be read. To turn the actor, set its rotation.

=== "C#"

    ```csharp
    Vector3 Forward { get; }
    Vector3 Right { get; }
    Vector3 Up { get; }
    ```

    ```csharp
    // Fields: Lamp is an Actor.
    Debug.DrawRay(Transform.Position, Transform.Forward * 2, Color.Blue);

    // Beside and above the actor.
    Lamp.Transform.Position = Transform.Position + Transform.Right * 0.5f + Transform.Up * 1.8f;
    ```

=== "Lua"

    ```lua
    Transform.Forward: Vector3  -- read-only
    Transform.Right: Vector3  -- read-only
    Transform.Up: Vector3  -- read-only
    ```

    ```lua
    -- Fields: Lamp is an Actor.
    Debug.DrawRay( self.Transform.Position, self.Transform.Forward * 2, Color.Blue )

    -- Beside and above the actor.
    self.Lamp.Transform.Position = self.Transform.Position + self.Transform.Right * 0.5 + self.Transform.Up * 1.8
    ```

=== "C++"

    ```cpp
    auto GetForward() -> Vector3;
    auto GetRight() -> Vector3;
    auto GetUp() -> Vector3;
    ```

    ```cpp
    // Fields: Lamp is an Actor.
    Debug::DrawRay( GetTransform().GetPosition(), GetTransform().GetForward() * 2.0f, Color{ 0.0f, 0.0f, 1.0f, 1.0f } );

    // Beside and above the actor.
    Lamp->GetTransform()->SetPosition( GetTransform().GetPosition() + GetTransform().GetRight() * 0.5f + GetTransform().GetUp() * 1.8f );
    ```

### Parent and SetParent

`Parent` is the transform this one hangs below, or nothing when it is at the top. To change it, call `SetParent` with the new parent, or with nothing to detach it. The second parameter decides what happens to the place of the actor. True, the usual choice, keeps it where it is in the world, and false keeps its local position, so that it jumps to the same place relative to the new parent. In C++ the parent is passed as a pointer.

=== "C#"

    ```csharp
    Transform? Parent { get; }
    void SetParent(Transform? parent, bool worldPositionStays = true)
    ```

    ```csharp
    // Fields: Hand is a Transform.
    private void Update()
    {
        if (Input.GetKeyDown(Key.E) && Transform.Parent is null)
        {
            // Jump into the hand.
            Transform.SetParent(Hand, false);
        }
        else if (Input.GetKeyDown(Key.Q))
        {
            // Stay where it was let go.
            Transform.SetParent(null);
        }
    }
    ```

=== "Lua"

    ```lua
    Transform.Parent: Transform?  -- read-only
    Transform:SetParent( parent: Transform?, worldPositionStays: boolean? )
    ```

    ```lua
    -- Fields: Hand is a Transform.
    function Sword:Update()
        if Input.GetKeyDown( Key.E ) and self.Transform.Parent == nil then
            -- Jump into the hand.
            self.Transform:SetParent( self.Hand, false )
        elseif Input.GetKeyDown( Key.Q ) then
            -- Stay where it was let go.
            self.Transform:SetParent( nil )
        end
    end
    ```

=== "C++"

    ```cpp
    auto GetParent() -> std::optional<Transform>;
    auto SetParent( const Transform *parent, bool worldPositionStays = true ) -> void;
    auto SetParent( const Transform *parent, bool worldPositionStays = true ) -> void;
    ```

    ```cpp
    // Fields: Hand is a Transform.
    auto Sword::Update() -> void {
        if ( Input::GetKeyDown( Key::eE ) && !GetTransform().GetParent() ) {
            // Jump into the hand.
            GetTransform().SetParent( &*Hand, false );
        }
        else if ( Input::GetKeyDown( Key::eQ ) ) {
            // Stay where it was let go.
            GetTransform().SetParent( nullptr );
        }
    }
    ```

### ChildCount and GetChild

`ChildCount` is the number of transforms directly below this one, and `GetChild` returns one of them by its number, starting at zero, also in Lua. A number that is too high gives nothing. The order is the same every time the game runs, but it does not have to be the order you see in the Hierarchy, so do not build on it.

=== "C#"

    ```csharp
    int ChildCount { get; }
    Transform? GetChild(int index)
    ```

    ```csharp
    for (int i = 0; i < Transform.ChildCount; i++)
    {
        var child = Transform.GetChild(i);
        child.LocalPosition = new Vector3(i * 1.5f, 0, 0);
    }
    ```

=== "Lua"

    ```lua
    Transform.ChildCount: number  -- read-only
    Transform:GetChild( index: number ) -> Transform?
    ```

    ```lua
    for i = 0, self.Transform.ChildCount - 1 do
        local child = self.Transform:GetChild( i )
        child.LocalPosition = Vector3( i * 1.5, 0, 0 )
    end
    ```

=== "C++"

    ```cpp
    auto GetChildCount() -> std::int32_t;
    auto GetChild( std::int32_t index ) -> std::optional<Transform>;
    ```

    ```cpp
    for ( int i{ 0 }; i < GetTransform().GetChildCount(); ++i ) {
        auto child{ GetTransform().GetChild( i ) };
        child->SetLocalPosition( Vector3{ i * 1.5f, 0.0f, 0.0f } );
    }
    ```

### Find

Looks for a child by its name and returns its transform, or nothing when there is none. Only the direct children are searched. To go deeper, write the way down with slashes, as in `Arm/Hand`. Do not confuse it with `Actor.Find`, which searches the whole scene.

=== "C#"

    ```csharp
    Transform? Find(string name)
    ```

    ```csharp
    var muzzle = Transform.Find("Turret/Barrel/Muzzle");

    if (muzzle is not null)
    {
        Debug.DrawRay(muzzle.Position, muzzle.Forward * 50, Color.Red);
    }
    ```

=== "Lua"

    ```lua
    Transform:Find( name: string ) -> Transform?
    ```

    ```lua
    local muzzle = self.Transform:Find( "Turret/Barrel/Muzzle" )

    if muzzle ~= nil then
        Debug.DrawRay( muzzle.Position, muzzle.Forward * 50, Color.Red )
    end
    ```

=== "C++"

    ```cpp
    auto Find( std::string_view name ) -> std::optional<Transform>;
    ```

    ```cpp
    auto muzzle{ GetTransform().Find( "Turret/Barrel/Muzzle" ) };

    if ( muzzle ) {
        Debug::DrawRay( muzzle->GetPosition(), muzzle->GetForward() * 50.0f, Color{ 1.0f, 0.0f, 0.0f, 1.0f } );
    }
    ```

### Translate and Rotate

`Translate` moves the actor by a vector and `Rotate` turns it by three angles in degrees. Both take a second parameter that says whose axes are meant. `Space.Self`, which is what you get without it, uses the actor's own axes, so moving along Z means moving to where it looks. `Space.World` uses the axes of the world.

=== "C#"

    ```csharp
    void Translate(Vector3 translation, Space relativeTo = Space.Self)
    void Rotate(Vector3 eulerAngles, Space relativeTo = Space.Self)
    ```

    ```csharp
    // Fields: Speed is a number.
    Transform.Translate(new Vector3(0, 0, Speed * Time.DeltaTime));

    // Turn about the vertical of the world, even when the actor is tilted.
    Transform.Rotate(new Vector3(0, 90 * Time.DeltaTime, 0), Space.World);
    ```

=== "Lua"

    ```lua
    Transform:Translate( translation: Vector3, relativeTo: Space? )
    Transform:Rotate( eulerAngles: Vector3, relativeTo: Space? )
    ```

    ```lua
    -- Fields: Speed is a number.
    self.Transform:Translate( Vector3( 0, 0, self.Speed * Time.DeltaTime ) )

    -- Turn about the vertical of the world, even when the actor is tilted.
    self.Transform:Rotate( Vector3( 0, 90 * Time.DeltaTime, 0 ), Space.World )
    ```

=== "C++"

    ```cpp
    auto Translate( const Vector3 &translation, Space relativeTo = Space::eSelf ) -> void;
    auto Rotate( const Vector3 &eulerAngles, Space relativeTo = Space::eSelf ) -> void;
    ```

    ```cpp
    // Fields: Speed is a number.
    GetTransform().Translate( Vector3{ 0.0f, 0.0f, Speed * Time::GetDeltaTime() } );

    // Turn about the vertical of the world, even when the actor is tilted.
    GetTransform().Rotate( Vector3{ 0.0f, 90.0f * Time::GetDeltaTime(), 0.0f }, Space::eWorld );
    ```

### LookAt

Turns the actor so that its forward axis points at a place in the world. The second parameter says which way is up while it does so, and you can leave it out for anything that stands on the ground.

=== "C#"

    ```csharp
    void LookAt(Vector3 target, Vector3 worldUp = new Vector3(0, 1, 0))
    ```

    ```csharp
    // Fields: Target is an Actor.
    Transform.LookAt(Target.Transform.Position);

    // Lie on the side while looking.
    Transform.LookAt(Target.Transform.Position, Vector3.Right);
    ```

=== "Lua"

    ```lua
    Transform:LookAt( target: Vector3, worldUp: Vector3? )
    ```

    ```lua
    -- Fields: Target is an Actor.
    self.Transform:LookAt( self.Target.Transform.Position )

    -- Lie on the side while looking.
    self.Transform:LookAt( self.Target.Transform.Position, Vector3.Right )
    ```

=== "C++"

    ```cpp
    auto LookAt( const Vector3 &target, const Vector3 &worldUp = Vector3{ 0.0f, 1.0f, 0.0f } ) -> void;
    ```

    ```cpp
    // Fields: Target is an Actor.
    GetTransform().LookAt( Target->GetTransform()->GetPosition() );

    // Lie on the side while looking.
    GetTransform().LookAt( Target->GetTransform()->GetPosition(), kRight );
    ```

### TransformPoint and InverseTransformPoint

These change between the space of the actor and the world. `TransformPoint` takes a point as the actor sees it, such as two metres in front of me, and returns where that is in the world. `InverseTransformPoint` goes the other way and tells you where a point of the world is from the actor's point of view, which answers questions like whether something is in front of it or behind it. The scale of the actor counts in both.

=== "C#"

    ```csharp
    Vector3 TransformPoint(Vector3 position)
    Vector3 InverseTransformPoint(Vector3 position)
    ```

    ```csharp
    // Fields: Target is an Actor.
    var ahead = Transform.TransformPoint(new Vector3(0, 0, 2));
    Debug.DrawSphere(ahead, 0.2f);

    var seen = Transform.InverseTransformPoint(Target.Transform.Position);

    if (seen.Z < 0)
    {
        Debug.Log("It is behind me.");
    }
    ```

=== "Lua"

    ```lua
    Transform:TransformPoint( position: Vector3 ) -> Vector3
    Transform:InverseTransformPoint( position: Vector3 ) -> Vector3
    ```

    ```lua
    -- Fields: Target is an Actor.
    local ahead = self.Transform:TransformPoint( Vector3( 0, 0, 2 ) )
    Debug.DrawSphere( ahead, 0.2 )

    local seen = self.Transform:InverseTransformPoint( self.Target.Transform.Position )

    if seen.Z < 0 then
        Debug.Log( "It is behind me." )
    end
    ```

=== "C++"

    ```cpp
    auto TransformPoint( const Vector3 &position ) -> Vector3;
    auto InverseTransformPoint( const Vector3 &position ) -> Vector3;
    ```

    ```cpp
    // Fields: Target is an Actor.
    const auto ahead{ GetTransform().TransformPoint( Vector3{ 0.0f, 0.0f, 2.0f } ) };
    Debug::DrawSphere( ahead, 0.2f );

    const auto seen{ GetTransform().InverseTransformPoint( Target->GetTransform()->GetPosition() ) };

    if ( seen.mZ < 0.0f ) {
        Debug::Log( "It is behind me." );
    }
    ```

### TransformDirection and InverseTransformDirection

The same for directions. A direction has no place, so only the rotation of the actor matters, and its length does not change. Use it to turn the movement of a stick into a direction of the world, or a velocity in the world into forwards and sideways.

=== "C#"

    ```csharp
    Vector3 TransformDirection(Vector3 direction)
    Vector3 InverseTransformDirection(Vector3 direction)
    ```

    ```csharp
    // Fields: Body is a Rigidbody.
    var wish = new Vector3(Input.GetAxis("Horizontal"), 0, Input.GetAxis("Vertical"));
    Body.AddForce(Transform.TransformDirection(wish) * 10);

    var slide = Transform.InverseTransformDirection(Body.Velocity);
    Debug.Log($"Sliding sideways at {slide.X} metres per second.");
    ```

=== "Lua"

    ```lua
    Transform:TransformDirection( direction: Vector3 ) -> Vector3
    Transform:InverseTransformDirection( direction: Vector3 ) -> Vector3
    ```

    ```lua
    -- Fields: Body is a Rigidbody.
    local wish = Vector3( Input.GetAxis( "Horizontal" ), 0, Input.GetAxis( "Vertical" ) )
    self.Body:AddForce( self.Transform:TransformDirection( wish ) * 10 )

    local slide = self.Transform:InverseTransformDirection( self.Body.Velocity )
    Debug.Log( `Sliding sideways at {slide.X} metres per second.` )
    ```

=== "C++"

    ```cpp
    auto TransformDirection( const Vector3 &direction ) -> Vector3;
    auto InverseTransformDirection( const Vector3 &direction ) -> Vector3;
    ```

    ```cpp
    // Fields: Body is a Rigidbody.
    const auto wish{ Vector3{ Input::GetAxis( "Horizontal" ), 0.0f, Input::GetAxis( "Vertical" ) } };
    Body->AddForce( GetTransform().TransformDirection( wish ) * 10.0f );

    const auto slide{ GetTransform().InverseTransformDirection( Body->GetVelocity() ) };
    Debug::Log( "Sliding sideways at " + std::to_string( slide.mX ) + " metres per second." );
    ```

## Asset fields

When a script needs a file of the project, give it a field of the matching type and drop the file on it in the Inspector, instead of writing the path into the code. The types are `Texture`, `Material`, `Model`, `Prefab`, `SceneAsset`, `AudioClip` and `VideoClip`. What the field holds is a reference to the file: in C# it has a `Path`, relative to the project, and a `Name`, which is the file name without its extension. In C++ it has the path as `mPath` and `IsEmpty`, which is true when nothing was dropped on it. In Lua the field simply is the path, and an empty text when there is none. Wherever a function takes a path you can pass it, and in C# two functions take the reference itself: `Actor.Instantiate` with a prefab and `AudioSource.PlayClip` with a clip.

=== "C#"

    ```csharp
    static Actor? Actor.Instantiate(Prefab prefab, Vector3 position, Quaternion rotation, Transform? parent = null)
    void AudioSource.PlayClip(AudioClip clip)
    string Path { get; }
    string Name { get; }
    ```

    ```csharp
    // Fields: Sound is an AudioSource, Ball is a Prefab, Bang is an AudioClip.
    private void OnMouseDown()
    {
        if (Ball is not null && Bang is not null)
        {
            Actor.Instantiate(Ball, Transform.Position, Transform.Rotation);
            Sound.PlayClip(Bang);
            Debug.Log($"Fired {Ball.Name} from {Ball.Path}");
        }
    }
    ```

=== "Lua"

    ```lua
    self.Field: string
    ```

    ```lua
    -- Fields: Sound is an AudioSource, Ball is a Prefab, Bang is an AudioClip.
    function Cannon:OnMouseDown()
        if self.Ball ~= "" and self.Bang ~= "" then
            Actor.InstantiatePrefab( self.Ball, self.Transform.Position, self.Transform.Rotation )
            self.Sound:PlayClip( self.Bang )
            Debug.Log( `Fired {self.Ball}` )
        end
    end
    ```

=== "C++"

    ```cpp
    std::string mPath;
    auto IsEmpty() const -> bool;
    ```

    ```cpp
    // Fields: Sound is an AudioSource, Ball is a Prefab, Bang is an AudioClip.
    auto Cannon::OnMouseDown() -> void {
        if ( !Ball.IsEmpty() && !Bang.IsEmpty() ) {
            Actor::InstantiatePrefab( Ball.mPath, GetTransform().GetPosition(), GetTransform().GetRotation() );
            Sound->PlayClip( Bang.mPath );
            Debug::Log( "Fired " + Ball.mPath );
        }
    }
    ```
