# Animation

## Animator

The `Animator` plays the animations of a character. There are two ways to use it. With an animation graph, made in the editor, the graph decides which clip plays and a script only tells it what is going on, for example how fast the character walks. Without a graph, or when you want to step in, a script plays clips by their names. On top of either, the animator can bend arms, legs and the head towards places in the world.

### SetFloat, SetInteger, SetBool and GetFloat

These give a value to a parameter of the graph. The first parameter is its name, and a name that the graph does not have is an error. `SetFloat` can take a third parameter, a number of seconds over which the value follows instead of jumping, which keeps a character from snapping between walking and running. It only gets there when you call it in every frame. `GetFloat` reads what a parameter is now, and gives 1 or 0 for a truth value.

=== "C#"

    ```csharp
    void SetFloat(string name, float value, float damping = 0)
    void SetInteger(string name, int value)
    void SetBool(string name, bool value)
    float GetFloat(string name)
    ```

    ```csharp
    // Fields: Anim is an Animator, Body is a CharacterController.
    private void Update()
    {
        var forward = Input.GetAxis("Vertical");
        Anim.SetFloat("Speed", forward * 5, 0.15f);
        Anim.SetBool("Grounded", Body.IsGrounded);
        Anim.SetInteger("Weapon", 2);

        if (Anim.GetFloat("Speed") > 4)
        {
            Debug.Log("Running.");
        }
    }
    ```

=== "Lua"

    ```lua
    Animator:SetFloat( name: string, value: number, damping: number? )
    Animator:SetInteger( name: string, value: number )
    Animator:SetBool( name: string, value: boolean )
    Animator:GetFloat( name: string ) -> number
    ```

    ```lua
    -- Fields: Anim is an Animator, Body is a CharacterController.
    function Player:Update()
        local forward = Input.GetAxis( "Vertical" )
        self.Anim:SetFloat( "Speed", forward * 5, 0.15 )
        self.Anim:SetBool( "Grounded", self.Body.IsGrounded )
        self.Anim:SetInteger( "Weapon", 2 )

        if self.Anim:GetFloat( "Speed" ) > 4 then
            Debug.Log( "Running." )
        end
    end
    ```

=== "C++"

    ```cpp
    auto SetFloat( std::string_view name, float value, float damping = 0.0f ) -> void;
    auto SetInteger( std::string_view name, std::int32_t value ) -> void;
    auto SetBool( std::string_view name, bool value ) -> void;
    auto GetFloat( std::string_view name ) -> float;
    ```

    ```cpp
    // Fields: Anim is an Animator, Body is a CharacterController.
    auto Player::Update() -> void {
        const auto forward{ Input::GetAxis( "Vertical" ) };
        Anim->SetFloat( "Speed", forward * 5.0f, 0.15f );
        Anim->SetBool( "Grounded", Body->GetIsGrounded() );
        Anim->SetInteger( "Weapon", 2 );

        if ( Anim->GetFloat( "Speed" ) > 4.0f ) {
            Debug::Log( "Running." );
        }
    }
    ```

### SetTrigger and ResetTrigger

A trigger is a parameter for something that happens once, such as a jump. `SetTrigger` fires it, and the transition of the graph that waits for it uses it up. If no transition does so within half a second, the trigger is forgotten, so a key pressed at the wrong moment does not come back much later. `ResetTrigger` takes it back earlier.

=== "C#"

    ```csharp
    void SetTrigger(string name)
    void ResetTrigger(string name)
    ```

    ```csharp
    // Fields: Anim is an Animator.
    if (Input.GetActionDown("Jump"))
    {
        Anim.SetTrigger("Jump");
    }

    if (Input.GetActionDown("Block"))
    {
        Anim.ResetTrigger("Attack");
    }
    ```

=== "Lua"

    ```lua
    Animator:SetTrigger( name: string )
    Animator:ResetTrigger( name: string )
    ```

    ```lua
    -- Fields: Anim is an Animator.
    if Input.GetActionDown( "Jump" ) then
        self.Anim:SetTrigger( "Jump" )
    end

    if Input.GetActionDown( "Block" ) then
        self.Anim:ResetTrigger( "Attack" )
    end
    ```

=== "C++"

    ```cpp
    auto SetTrigger( std::string_view name ) -> void;
    auto ResetTrigger( std::string_view name ) -> void;
    ```

    ```cpp
    // Fields: Anim is an Animator.
    if ( Input::GetActionDown( "Jump" ) ) {
        Anim->SetTrigger( "Jump" );
    }

    if ( Input::GetActionDown( "Block" ) ) {
        Anim->ResetTrigger( "Attack" );
    }
    ```

### CurrentState and StateTime

`CurrentState` is the name of the state that the first state machine of the graph is in or on its way to, and an empty text when there is none. `StateTime` is how often that state has played through since it began, so 0.5 is the middle of the first time and 1.5 the middle of the second.

=== "C#"

    ```csharp
    string CurrentState { get; }
    float StateTime { get; }
    ```

    ```csharp
    // Fields: Anim is an Animator, Blade is an Actor.
    // The sword cuts only in the middle of the swing.
    var swinging = Anim.CurrentState == "Attack" && Anim.StateTime > 0.3f && Anim.StateTime < 0.6f;
    Blade.SetActive(swinging);
    ```

=== "Lua"

    ```lua
    Animator.CurrentState: string  -- read-only
    Animator.StateTime: number  -- read-only
    ```

    ```lua
    -- Fields: Anim is an Animator, Blade is an Actor.
    -- The sword cuts only in the middle of the swing.
    local swinging = self.Anim.CurrentState == "Attack" and self.Anim.StateTime > 0.3 and self.Anim.StateTime < 0.6
    self.Blade:SetActive( swinging )
    ```

=== "C++"

    ```cpp
    auto GetCurrentState() -> std::string;
    auto GetStateTime() -> float;
    ```

    ```cpp
    // Fields: Anim is an Animator, Blade is an Actor.
    // The sword cuts only in the middle of the swing.
    const auto swinging{ Anim->GetCurrentState() == "Attack" && Anim->GetStateTime() > 0.3f && Anim->GetStateTime() < 0.6f };
    Blade->SetActive( swinging );
    ```

### PlayOnce, CrossFade and PlayGraph

`PlayOnce` plays a clip a single time over what the graph does and then goes back to it, which suits a wave of the hand or a hit. `CrossFade` changes over to a clip and stays there, in place of the graph if there is one, and `PlayGraph` hands control back to the graph. Each takes the number of seconds for the change, a fifth of a second if you do not say. The first two are false when the character has no clip with that name, and `PlayGraph` is false when there is no graph.

=== "C#"

    ```csharp
    bool PlayOnce(string clip, float seconds = 0.2f)
    bool CrossFade(string clip, float seconds = 0.2f)
    bool PlayGraph(float seconds = 0.2f)
    ```

    ```csharp
    // Fields: Anim is an Animator.
    if (Input.GetKeyDown(Key.H))
    {
        Anim.PlayOnce("Wave");
    }

    if (Input.GetKeyDown(Key.C) && !Anim.CrossFade("Dance", 0.4f))
    {
        Debug.LogWarning("There is no clip called Dance.");
    }

    if (Input.GetKeyUp(Key.C))
    {
        Anim.PlayGraph(0.4f);
    }
    ```

=== "Lua"

    ```lua
    Animator:PlayOnce( clip: string, seconds: number? ) -> boolean
    Animator:CrossFade( clip: string, seconds: number? ) -> boolean
    Animator:PlayGraph( seconds: number? ) -> boolean
    ```

    ```lua
    -- Fields: Anim is an Animator.
    if Input.GetKeyDown( Key.H ) then
        self.Anim:PlayOnce( "Wave" )
    end

    if Input.GetKeyDown( Key.C ) and not self.Anim:CrossFade( "Dance", 0.4 ) then
        Debug.LogWarning( "There is no clip called Dance." )
    end

    if Input.GetKeyUp( Key.C ) then
        self.Anim:PlayGraph( 0.4 )
    end
    ```

=== "C++"

    ```cpp
    auto PlayOnce( std::string_view clip, float seconds = 0.2f ) -> bool;
    auto CrossFade( std::string_view clip, float seconds = 0.2f ) -> bool;
    auto PlayGraph( float seconds = 0.2f ) -> bool;
    ```

    ```cpp
    // Fields: Anim is an Animator.
    if ( Input::GetKeyDown( Key::eH ) ) {
        Anim->PlayOnce( "Wave" );
    }

    if ( Input::GetKeyDown( Key::eC ) && !Anim->CrossFade( "Dance", 0.4f ) ) {
        Debug::LogWarning( "There is no clip called Dance." );
    }

    if ( Input::GetKeyUp( Key::eC ) ) {
        Anim->PlayGraph( 0.4f );
    }
    ```

### RootMotion

Some clips move the character themselves, step by step as the animator drew it. With `RootMotion` on, such a clip moves the actor, or its character controller when it has one. With it off, the character plays the clip on the spot and your script does the moving.

=== "C#"

    ```csharp
    bool RootMotion { get; set; }
    ```

    ```csharp
    // Fields: Anim is an Animator.
    // The climb was animated with its movement, walking was not.
    Anim.RootMotion = Anim.CurrentState == "Climb";
    ```

=== "Lua"

    ```lua
    Animator.RootMotion: boolean
    ```

    ```lua
    -- Fields: Anim is an Animator.
    -- The climb was animated with its movement, walking was not.
    self.Anim.RootMotion = self.Anim.CurrentState == "Climb"
    ```

=== "C++"

    ```cpp
    auto GetRootMotion() -> bool;
    auto SetRootMotion( bool value ) -> void;
    ```

    ```cpp
    // Fields: Anim is an Animator.
    // The climb was animated with its movement, walking was not.
    Anim->SetRootMotion( Anim->GetCurrentState() == "Climb" );
    ```

### GetCurve and EventValue

A clip can carry curves, which are numbers that change along its timeline, for example how firmly the left foot stands on the ground. `GetCurve` is the value of one now, blended when several clips play, and zero when none of them has it. `EventValue` is the number that came with an event, and is meant to be read inside [OnAnimationEvent](scripts.md#onanimationevent).

=== "C#"

    ```csharp
    float GetCurve(string name)
    float EventValue { get; }
    ```

    ```csharp
    // Fields: Anim is an Animator, Trail is a ParticleSystem.
    private void Update()
    {
        Trail.SetFloat("Amount", Anim.GetCurve("SwordTrail"));
    }

    private void OnAnimationEvent(string name)
    {
        if (name == "Hit")
        {
            CameraShake.Play(Anim.EventValue);
        }
    }
    ```

=== "Lua"

    ```lua
    Animator:GetCurve( name: string ) -> number
    Animator.EventValue: number  -- read-only
    ```

    ```lua
    -- Fields: Anim is an Animator, Trail is a ParticleSystem.
    function Sword:Update()
        self.Trail:SetFloat( "Amount", self.Anim:GetCurve( "SwordTrail" ) )
    end

    function Sword:OnAnimationEvent( name )
        if name == "Hit" then
            CameraShake.Play( self.Anim.EventValue )
        end
    end
    ```

=== "C++"

    ```cpp
    auto GetCurve( std::string_view name ) -> float;
    auto GetEventValue() -> float;
    ```

    ```cpp
    // Fields: Anim is an Animator, Trail is a ParticleSystem.
    auto Sword::Update() -> void {
        Trail->SetFloat( "Amount", Anim->GetCurve( "SwordTrail" ) );
    }

    auto Sword::OnAnimationEvent( std::string_view name ) -> void {
        if ( name == "Hit" ) {
            CameraShake::Play( Anim->GetEventValue() );
        }
    }
    ```

### LookAt

An actor that the character looks at with its head and a little of its chest, on top of whatever it is doing. Set it to nothing and it looks where the animation looks.

=== "C#"

    ```csharp
    Actor? LookAt { get; set; }
    ```

    ```csharp
    // Fields: Anim is an Animator, Player is an Actor.
    if (Vector3.Distance(Transform.Position, Player.Transform.Position) < 4)
    {
        Anim.LookAt = Player;
    }
    else
    {
        Anim.LookAt = null;
    }
    ```

=== "Lua"

    ```lua
    Animator.LookAt: Actor?
    ```

    ```lua
    -- Fields: Anim is an Animator, Player is an Actor.
    if Vector3.Distance( self.Transform.Position, self.Player.Transform.Position ) < 4 then
        self.Anim.LookAt = self.Player
    else
        self.Anim.LookAt = nil
    end
    ```

=== "C++"

    ```cpp
    auto GetLookAt() -> std::optional<Actor>;
    auto SetLookAt( const Actor *value ) -> void;
    ```

    ```cpp
    // Fields: Anim is an Animator, Player is an Actor.
    if ( Distance( GetTransform().GetPosition(), Player->GetTransform()->GetPosition() ) < 4.0f ) {
        Anim->SetLookAt( &*Player );
    }
    else {
        Anim->SetLookAt( nullptr );
    }
    ```

### SetIKTarget, SetIKPosition and ClearIK

The rig of a character has goals, such as `LeftHand` or `RightFoot`, and these functions put one of them where you want it, with the arm or the leg following. `SetIKTarget` keeps it on an actor while both of them move, for a hand on a door handle or on a steering wheel. `SetIKPosition` keeps it at a place in the world until you give it another. The last parameter of both is a weight from 0 to 1 that says how much it counts against the animation. `ClearIK` lets go, and so does a target of nothing. A goal that the rig does not have is an error.

=== "C#"

    ```csharp
    void SetIKTarget(string goal, Actor? target, float weight = 1)
    void SetIKPosition(string goal, Vector3 position, float weight = 1)
    void ClearIK(string goal)
    ```

    ```csharp
    // Fields: Anim is an Animator, Handle is an Actor.
    private void Start()
    {
        Anim.SetIKTarget("RightHand", Handle);
    }

    private void Update()
    {
        if (Physics.RaycastStatic(Transform.Position + Vector3.Up, Vector3.Down, out var hit, 2))
        {
            Anim.SetIKPosition("LeftFoot", hit.Point, 0.8f);
        }
        else
        {
            Anim.ClearIK("LeftFoot");
        }
    }
    ```

=== "Lua"

    ```lua
    Animator:SetIKTarget( goal: string, target: Actor?, weight: number? )
    Animator:SetIKPosition( goal: string, position: Vector3, weight: number? )
    Animator:ClearIK( goal: string )
    ```

    ```lua
    -- Fields: Anim is an Animator, Handle is an Actor.
    function Driver:Start()
        self.Anim:SetIKTarget( "RightHand", self.Handle )
    end

    function Driver:Update()
        local found, hit = Physics.RaycastStatic( self.Transform.Position + Vector3.Up, Vector3.Down, 2 )
        if found then
            self.Anim:SetIKPosition( "LeftFoot", hit.Point, 0.8 )
        else
            self.Anim:ClearIK( "LeftFoot" )
        end
    end
    ```

=== "C++"

    ```cpp
    auto SetIKTarget( std::string_view goal, const Actor *target, float weight = 1.0f ) -> void;
    auto SetIKPosition( std::string_view goal, const Vector3 &position, float weight = 1.0f ) -> void;
    auto ClearIK( std::string_view goal ) -> void;
    ```

    ```cpp
    // Fields: Anim is an Animator, Handle is an Actor.
    auto Driver::Start() -> void {
        Anim->SetIKTarget( "RightHand", &*Handle );
    }

    auto Driver::Update() -> void {
        RaycastHit hit{};
        if ( Physics::RaycastStatic( GetTransform().GetPosition() + kUp, Vector3{ 0.0f, -1.0f, 0.0f }, hit, 2.0f ) ) {
            Anim->SetIKPosition( "LeftFoot", hit.mPoint, 0.8f );
        }
        else {
            Anim->ClearIK( "LeftFoot" );
        }
    }
    ```

### FindJoint and GetJointPosition

`FindJoint` gives the number of the joint with a name, or -1 when there is none, and `GetJointPosition` where that joint is in the world in this frame, as the animation has it before any goals are applied. The last parameter is the number of the skeleton. A model nearly always has one, number zero, and you can leave the parameter out. Look up the number once and keep it.

=== "C#"

    ```csharp
    int FindJoint(string name, uint rig = 0)
    Vector3 GetJointPosition(int joint, uint rig = 0)
    ```

    ```csharp
    // Fields: Anim is an Animator, Spark is a Transform.
    var hand = Anim.FindJoint("mixamorig:RightHand");

    if (hand >= 0)
    {
        Spark.Position = Anim.GetJointPosition(hand);
    }
    ```

=== "Lua"

    ```lua
    Animator:FindJoint( name: string, rig: number? ) -> number
    Animator:GetJointPosition( joint: number, rig: number? ) -> Vector3
    ```

    ```lua
    -- Fields: Anim is an Animator, Spark is a Transform.
    local hand = self.Anim:FindJoint( "mixamorig:RightHand" )

    if hand >= 0 then
        self.Spark.Position = self.Anim:GetJointPosition( hand )
    end
    ```

=== "C++"

    ```cpp
    auto FindJoint( std::string_view name, std::uint32_t rig = 0 ) -> std::int32_t;
    auto GetJointPosition( std::int32_t joint, std::uint32_t rig = 0 ) -> Vector3;
    ```

    ```cpp
    // Fields: Anim is an Animator, Spark is a Transform.
    const auto hand{ Anim->FindJoint( "mixamorig:RightHand" ) };

    if ( hand >= 0 ) {
        Spark->SetPosition( Anim->GetJointPosition( hand ) );
    }
    ```

### SetTwoBoneIK

This is the tool for a skeleton that has no rig with goals. It bends a chain of three joints, such as shoulder, elbow and hand, so that the last one reaches a place. The first parameter is a slot from 0 to 31, and each chain that you control at the same time needs one of its own. Then come the numbers of the three joints, the place to reach, and the pole, which is a place in the world that the middle joint points towards, so that you decide whether the elbow goes down or to the side. The weight is how much it counts, and zero switches the slot off. The axis after it is the hinge of the middle joint in its own space. Leave it out, and it is found from how the animation bends the joint.

=== "C#"

    ```csharp
    void SetTwoBoneIK(int slot, int start, int middle, int end, Vector3 target, Vector3 pole, float weight = 1, Vector3 middleAxis = new Vector3(0, 0, 0), uint rig = 0)
    ```

    ```csharp
    // Fields: Anim is an Animator, Cup is an Actor.
    var shoulder = Anim.FindJoint("RightArm");
    var elbow = Anim.FindJoint("RightForeArm");
    var hand = Anim.FindJoint("RightHand");

    var below = Transform.Position + Transform.Right;
    Anim.SetTwoBoneIK(0, shoulder, elbow, hand, Cup.Transform.Position, below, 1);
    ```

=== "Lua"

    ```lua
    Animator:SetTwoBoneIK( slot: number, start: number, middle: number, end: number, target: Vector3, pole: Vector3, weight: number?, middleAxis: Vector3?, rig: number? )
    ```

    ```lua
    -- Fields: Anim is an Animator, Cup is an Actor.
    local shoulder = self.Anim:FindJoint( "RightArm" )
    local elbow = self.Anim:FindJoint( "RightForeArm" )
    local hand = self.Anim:FindJoint( "RightHand" )

    local below = self.Transform.Position + self.Transform.Right
    self.Anim:SetTwoBoneIK( 0, shoulder, elbow, hand, self.Cup.Transform.Position, below, 1 )
    ```

=== "C++"

    ```cpp
    auto SetTwoBoneIK( std::int32_t slot, std::int32_t start, std::int32_t middle, std::int32_t end, const Vector3 &target, const Vector3 &pole, float weight = 1.0f, const Vector3 &middleAxis = Vector3{ 0.0f, 0.0f, 0.0f }, std::uint32_t rig = 0 ) -> void;
    ```

    ```cpp
    // Fields: Anim is an Animator, Cup is an Actor.
    const auto shoulder{ Anim->FindJoint( "RightArm" ) };
    const auto elbow{ Anim->FindJoint( "RightForeArm" ) };
    const auto hand{ Anim->FindJoint( "RightHand" ) };

    const auto below{ GetTransform().GetPosition() + GetTransform().GetRight() };
    Anim->SetTwoBoneIK( 0, shoulder, elbow, hand, Cup->GetTransform()->GetPosition(), below, 1.0f );
    ```

### SetAimIK

Turns a single joint so that it points at a place, for a turret on a skeleton or the barrel of a gun. After the slot, which is counted separately from the chains above and also goes from 0 to 31, comes the number of the joint, the place to point at, and the pole, which its upper side turns towards. Then come two directions in the space of the joint itself: the one that should point at the target, and the one that is its upper side. The weight works as above.

=== "C#"

    ```csharp
    void SetAimIK(int slot, int joint, Vector3 target, Vector3 pole, Vector3 forward, Vector3 up, float weight = 1, uint rig = 0)
    ```

    ```csharp
    // Fields: Anim is an Animator, Target is an Actor.
    var neck = Anim.FindJoint("Neck");
    var above = Transform.Position + Vector3.Up * 10;
    Anim.SetAimIK(0, neck, Target.Transform.Position, above, Vector3.Forward, Vector3.Up, 0.7f);
    ```

=== "Lua"

    ```lua
    Animator:SetAimIK( slot: number, joint: number, target: Vector3, pole: Vector3, forward: Vector3, up: Vector3, weight: number?, rig: number? )
    ```

    ```lua
    -- Fields: Anim is an Animator, Target is an Actor.
    local neck = self.Anim:FindJoint( "Neck" )
    local above = self.Transform.Position + Vector3.Up * 10
    self.Anim:SetAimIK( 0, neck, self.Target.Transform.Position, above, Vector3.Forward, Vector3.Up, 0.7 )
    ```

=== "C++"

    ```cpp
    auto SetAimIK( std::int32_t slot, std::int32_t joint, const Vector3 &target, const Vector3 &pole, const Vector3 &forward, const Vector3 &up, float weight = 1.0f, std::uint32_t rig = 0 ) -> void;
    ```

    ```cpp
    // Fields: Anim is an Animator, Target is an Actor.
    const auto neck{ Anim->FindJoint( "Neck" ) };
    const auto above{ GetTransform().GetPosition() + kUp * 10.0f };
    Anim->SetAimIK( 0, neck, Target->GetTransform()->GetPosition(), above, kForward, kUp, 0.7f );
    ```

## Ragdoll

With a ragdoll, the physics engine takes over the body of a character, so that it can stagger from a blow, fall down some stairs, and get up again. It uses the rig of the actor's `Animator`.

### Mode and Strength

`Mode` is who moves the character, with the values of [RagdollMode](enumerations.md#ragdollmode). `Animated` is the animation alone. `Powered` is the physics, which tries to follow the animation, so a blow shows but the character keeps going. `Limp` lets it fall. `Strength` is how closely a powered body follows the animation, from 0 to 1.

=== "C#"

    ```csharp
    RagdollMode Mode { get; set; }
    float Strength { get; set; }
    ```

    ```csharp
    // Fields: Doll is a Ragdoll, Health is a number.
    if (Health <= 0)
    {
        Doll.Mode = RagdollMode.Limp;
    }
    else
    {
        // The weaker, the more it sways.
        Doll.Mode = RagdollMode.Powered;
        Doll.Strength = Health / 100;
    }
    ```

=== "Lua"

    ```lua
    Ragdoll.Mode: RagdollMode
    Ragdoll.Strength: number
    ```

    ```lua
    -- Fields: Doll is a Ragdoll, Health is a number.
    if self.Health <= 0 then
        self.Doll.Mode = RagdollMode.Limp
    else
        -- The weaker, the more it sways.
        self.Doll.Mode = RagdollMode.Powered
        self.Doll.Strength = self.Health / 100
    end
    ```

=== "C++"

    ```cpp
    auto GetMode() -> RagdollMode;
    auto SetMode( RagdollMode value ) -> void;
    auto GetStrength() -> float;
    auto SetStrength( float value ) -> void;
    ```

    ```cpp
    // Fields: Doll is a Ragdoll, Health is a number.
    if ( Health <= 0.0f ) {
        Doll->SetMode( RagdollMode::eLimp );
    }
    else {
        // The weaker, the more it sways.
        Doll->SetMode( RagdollMode::ePowered );
        Doll->SetStrength( Health / 100.0f );
    }
    ```

### SetPartStrength and AddImpulse

`SetPartStrength` weakens one part of the body, such as `UpperBody` or `LeftArm`, which are the names of the masks of the rig. An empty name means the whole body. The third parameter is how many seconds it takes to come back to full strength, and with zero it stays weak. `AddImpulse` pushes the part that is nearest to a place, in newton seconds, while the ragdoll is powered or limp. The two together are how a character reacts to being hit.

=== "C#"

    ```csharp
    void SetPartStrength(string part, float strength, float recover = 0)
    void AddImpulse(Vector3 point, Vector3 impulse)
    ```

    ```csharp
    // Fields: Doll is a Ragdoll.
    private void OnCollisionEnter(Collision collision)
    {
        Doll.Mode = RagdollMode.Powered;
        Doll.SetPartStrength("UpperBody", 0.2f, 0.8f);
        Doll.AddImpulse(collision.Point, collision.RelativeVelocity * 3);
    }
    ```

=== "Lua"

    ```lua
    Ragdoll:SetPartStrength( part: string, strength: number, recover: number? )
    Ragdoll:AddImpulse( point: Vector3, impulse: Vector3 )
    ```

    ```lua
    -- Fields: Doll is a Ragdoll.
    function Target:OnCollisionEnter( collision )
        self.Doll.Mode = RagdollMode.Powered
        self.Doll:SetPartStrength( "UpperBody", 0.2, 0.8 )
        self.Doll:AddImpulse( collision.Point, collision.RelativeVelocity * 3 )
    end
    ```

=== "C++"

    ```cpp
    auto SetPartStrength( std::string_view part, float strength, float recover = 0.0f ) -> void;
    auto AddImpulse( const Vector3 &point, const Vector3 &impulse ) -> void;
    ```

    ```cpp
    // Fields: Doll is a Ragdoll.
    auto Target::OnCollisionEnter( const Collision &collision ) -> void {
        Doll->SetMode( RagdollMode::ePowered );
        Doll->SetPartStrength( "UpperBody", 0.2f, 0.8f );
        Doll->AddImpulse( collision.mPoint, collision.mRelativeVelocity * 3.0f );
    }
    ```

### IsResting, IsFaceDown and GetUp

`IsResting` is true when the body is limp and has stopped moving. `IsFaceDown` is whether it lies on its front. `GetUp` brings the character back to the animation from where it lies, within the given number of seconds, and moves the actor to that place. Of the clips for getting up that the component lists, it plays the one that begins most like the body lies.

=== "C#"

    ```csharp
    bool IsResting { get; }
    bool IsFaceDown { get; }
    void GetUp(float seconds = 0.4f)
    ```

    ```csharp
    // Fields: Doll is a Ragdoll.
    if (Doll.IsResting)
    {
        Debug.Log(Doll.IsFaceDown ? "On the belly." : "On the back.");
        Doll.GetUp(0.5f);
    }
    ```

=== "Lua"

    ```lua
    Ragdoll.IsResting: boolean  -- read-only
    Ragdoll.IsFaceDown: boolean  -- read-only
    Ragdoll:GetUp( seconds: number? )
    ```

    ```lua
    -- Fields: Doll is a Ragdoll.
    if self.Doll.IsResting then
        Debug.Log( if self.Doll.IsFaceDown then "On the belly." else "On the back." )
        self.Doll:GetUp( 0.5 )
    end
    ```

=== "C++"

    ```cpp
    auto GetIsResting() -> bool;
    auto GetIsFaceDown() -> bool;
    auto GetUp( float seconds = 0.4f ) -> void;
    ```

    ```cpp
    // Fields: Doll is a Ragdoll.
    if ( Doll->GetIsResting() ) {
        Debug::Log( Doll->GetIsFaceDown() ? "On the belly." : "On the back." );
        Doll->GetUp( 0.5f );
    }
    ```
