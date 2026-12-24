# Audio and video

## AudioSource

A source of sound on an actor. The clip, whether it loops, and how it fades with the distance are set in the Inspector. The engine plays WAV, MP3 and FLAC files.

### Play, Stop and IsPlaying

`Play` starts the clip of the source, from where it was if it had been interrupted, or from the beginning. `Stop` ends it. `IsPlaying` is whether it can be heard at the moment. When a clip plays to its end, the actor gets the message [OnAudioFinished](scripts.md#onaudiofinished-onvideofinished-and-onparticlesystemstopped).

=== "C#"

    ```csharp
    void Play()
    void Stop()
    bool IsPlaying { get; }
    ```

    ```csharp
    // Fields: Radio is an AudioSource.
    private void OnMouseDown()
    {
        if (Radio.IsPlaying)
        {
            Radio.Stop();
        }
        else
        {
            Radio.Play();
        }
    }
    ```

=== "Lua"

    ```lua
    AudioSource:Play()
    AudioSource:Stop()
    AudioSource.IsPlaying: boolean  -- read-only
    ```

    ```lua
    -- Fields: Radio is an AudioSource.
    function RadioSwitch:OnMouseDown()
        if self.Radio.IsPlaying then
            self.Radio:Stop()
        else
            self.Radio:Play()
        end
    end
    ```

=== "C++"

    ```cpp
    auto Play() -> void;
    auto Stop() -> void;
    auto GetIsPlaying() -> bool;
    ```

    ```cpp
    // Fields: Radio is an AudioSource.
    auto RadioSwitch::OnMouseDown() -> void {
        if ( Radio->GetIsPlaying() ) {
            Radio->Stop();
        }
        else {
            Radio->Play();
        }
    }
    ```

### PlayClip

Loads the sound file at a path, relative to the project, makes it the clip of the source and plays it. One source plays one sound at a time, so the new one replaces the old. For sounds that overlap, use more than one source. In C# you can also pass an `AudioClip` field.

=== "C#"

    ```csharp
    void PlayClip(string path)
    ```

    ```csharp
    // Fields: Voice is an AudioSource.
    private void OnTriggerEnter(Collider other)
    {
        if (other.Actor.CompareTag("Coin"))
        {
            Voice.PlayClip("Assets/Audio/Coin.wav");
        }
    }
    ```

=== "Lua"

    ```lua
    AudioSource:PlayClip( path: string )
    ```

    ```lua
    -- Fields: Voice is an AudioSource.
    function Player:OnTriggerEnter( other )
        if other.Actor:CompareTag( "Coin" ) then
            self.Voice:PlayClip( "Assets/Audio/Coin.wav" )
        end
    end
    ```

=== "C++"

    ```cpp
    auto PlayClip( std::string_view path ) -> void;
    ```

    ```cpp
    // Fields: Voice is an AudioSource.
    auto Player::OnTriggerEnter( const Collider &other ) -> void {
        if ( other.GetActor().CompareTag( "Coin" ) ) {
            Voice->PlayClip( "Assets/Audio/Coin.wav" );
        }
    }
    ```

### Volume and Pitch

`Volume` is how loud the source is, where one is the clip as it was recorded and zero is silent. `Pitch` is how fast it plays, which also changes how high it sounds: two is twice as fast and an octave higher. A small random pitch keeps footsteps from sounding like a machine, and one that follows the speed makes an engine.

=== "C#"

    ```csharp
    float Volume { get; set; }
    float Pitch { get; set; }
    ```

    ```csharp
    // Fields: Motor is an AudioSource, Car is a Vehicle.
    Motor.Volume = GameSettings.GetVolume("Effects");
    Motor.Pitch = 0.6f + Car.Velocity.Magnitude / 30;
    ```

=== "Lua"

    ```lua
    AudioSource.Volume: number
    AudioSource.Pitch: number
    ```

    ```lua
    -- Fields: Motor is an AudioSource, Car is a Vehicle.
    self.Motor.Volume = GameSettings.GetVolume( "Effects" )
    self.Motor.Pitch = 0.6 + self.Car.Velocity.Magnitude / 30
    ```

=== "C++"

    ```cpp
    auto GetVolume() -> float;
    auto SetVolume( float value ) -> void;
    auto GetPitch() -> float;
    auto SetPitch( float value ) -> void;
    ```

    ```cpp
    // Fields: Motor is an AudioSource, Car is a Vehicle.
    Motor->SetVolume( GameSettings::GetVolume( "Effects" ) );
    Motor->SetPitch( 0.6f + Magnitude( Car->GetVelocity() ) / 30.0f );
    ```

## VideoPlayer

Plays a video on the mesh of the actor, such as a television. The files are `.mp4` with H.264 pictures and AAC sound. How the screen looks is described by a video material, and what you change here applies to this screen only and is not saved.

### Play, Pause, Stop, IsPlaying and Clip

`Clip` is the path of the video. `Play` starts it or goes on, `Pause` holds the current picture, and `Stop` goes back to the beginning and leaves the screen switched off. `IsPlaying` is true only while the picture really moves, so not while it is paused, stopped or still loading. At the end the actor gets [OnVideoFinished](scripts.md#onaudiofinished-onvideofinished-and-onparticlesystemstopped), unless the video loops.

=== "C#"

    ```csharp
    string Clip { get; set; }
    void Play()
    void Pause()
    void Stop()
    bool IsPlaying { get; }
    ```

    ```csharp
    // Fields: Tv is a VideoPlayer.
    private void Start()
    {
        Tv.Clip = "Assets/Videos/News.mp4";
    }

    private void Update()
    {
        if (Input.GetKeyDown(Key.Space))
        {
            if (Tv.IsPlaying)
            {
                Tv.Pause();
            }
            else
            {
                Tv.Play();
            }
        }

        if (Input.GetKeyDown(Key.Backspace))
        {
            Tv.Stop();
        }
    }
    ```

=== "Lua"

    ```lua
    VideoPlayer.Clip: string
    VideoPlayer:Play()
    VideoPlayer:Pause()
    VideoPlayer:Stop()
    VideoPlayer.IsPlaying: boolean  -- read-only
    ```

    ```lua
    -- Fields: Tv is a VideoPlayer.
    function RemoteControl:Start()
        self.Tv.Clip = "Assets/Videos/News.mp4"
    end

    function RemoteControl:Update()
        if Input.GetKeyDown( Key.Space ) then
            if self.Tv.IsPlaying then
                self.Tv:Pause()
            else
                self.Tv:Play()
            end
        end

        if Input.GetKeyDown( Key.Backspace ) then
            self.Tv:Stop()
        end
    end
    ```

=== "C++"

    ```cpp
    auto GetClip() -> std::string;
    auto SetClip( std::string_view value ) -> void;
    auto Play() -> void;
    auto Pause() -> void;
    auto Stop() -> void;
    auto GetIsPlaying() -> bool;
    ```

    ```cpp
    // Fields: Tv is a VideoPlayer.
    auto RemoteControl::Start() -> void {
        Tv->SetClip( "Assets/Videos/News.mp4" );
    }

    auto RemoteControl::Update() -> void {
        if ( Input::GetKeyDown( Key::eSpace ) ) {
            if ( Tv->GetIsPlaying() ) {
                Tv->Pause();
            }
            else {
                Tv->Play();
            }
        }

        if ( Input::GetKeyDown( Key::eBackspace ) ) {
            Tv->Stop();
        }
    }
    ```

### IsPrepared, Time and Length

A video has to load before anything is known about it, and `IsPrepared` tells you when that is done. `Time` is where the playback is, in seconds, and setting it jumps there. `Length` is how long the video is, and is zero until it has loaded.

=== "C#"

    ```csharp
    bool IsPrepared { get; }
    double Time { get; set; }
    double Length { get; }
    ```

    ```csharp
    // Fields: Tv is a VideoPlayer.
    if (Tv.IsPrepared && Input.GetKeyDown(Key.RightArrow))
    {
        Tv.Time = Tv.Time + 10;
        Debug.Log($"{Tv.Time} of {Tv.Length} seconds");
    }
    ```

=== "Lua"

    ```lua
    VideoPlayer.IsPrepared: boolean  -- read-only
    VideoPlayer.Time: number
    VideoPlayer.Length: number  -- read-only
    ```

    ```lua
    -- Fields: Tv is a VideoPlayer.
    if self.Tv.IsPrepared and Input.GetKeyDown( Key.RightArrow ) then
        self.Tv.Time = self.Tv.Time + 10
        Debug.Log( `{self.Tv.Time} of {self.Tv.Length} seconds` )
    end
    ```

=== "C++"

    ```cpp
    auto GetIsPrepared() -> bool;
    auto GetTime() -> double;
    auto SetTime( double value ) -> void;
    auto GetLength() -> double;
    ```

    ```cpp
    // Fields: Tv is a VideoPlayer.
    if ( Tv->GetIsPrepared() && Input::GetKeyDown( Key::eRightArrow ) ) {
        Tv->SetTime( Tv->GetTime() + 10.0 );
        Debug::Log( std::to_string( Tv->GetTime() ) + " of " + std::to_string( Tv->GetLength() ) + " seconds" );
    }
    ```

### IsLooping, PlayOnAwake and PlaybackSpeed

`IsLooping` is whether the video starts again at its end, and `PlayOnAwake` whether it begins by itself with Play. `PlaybackSpeed` is how fast it runs, from a quarter to four times, and the pitch of the sound follows.

=== "C#"

    ```csharp
    bool IsLooping { get; set; }
    bool PlayOnAwake { get; set; }
    float PlaybackSpeed { get; set; }
    ```

    ```csharp
    // Fields: Tv is a VideoPlayer.
    Tv.IsLooping = true;
    Tv.PlayOnAwake = false;
    Tv.PlaybackSpeed = 0.5f;
    ```

=== "Lua"

    ```lua
    VideoPlayer.IsLooping: boolean
    VideoPlayer.PlayOnAwake: boolean
    VideoPlayer.PlaybackSpeed: number
    ```

    ```lua
    -- Fields: Tv is a VideoPlayer.
    self.Tv.IsLooping = true
    self.Tv.PlayOnAwake = false
    self.Tv.PlaybackSpeed = 0.5
    ```

=== "C++"

    ```cpp
    auto GetIsLooping() -> bool;
    auto SetIsLooping( bool value ) -> void;
    auto GetPlayOnAwake() -> bool;
    auto SetPlayOnAwake( bool value ) -> void;
    auto GetPlaybackSpeed() -> float;
    auto SetPlaybackSpeed( float value ) -> void;
    ```

    ```cpp
    // Fields: Tv is a VideoPlayer.
    Tv->SetIsLooping( true );
    Tv->SetPlayOnAwake( false );
    Tv->SetPlaybackSpeed( 0.5f );
    ```

### Volume, Mute and AudioTrack

`Volume` is how loud the sound is, where one is as it was made. `Mute` silences it without stopping the picture. `AudioTrack` chooses between several sound tracks in the file, such as languages, counted from zero. A number past the last one gives the first.

=== "C#"

    ```csharp
    float Volume { get; set; }
    bool Mute { get; set; }
    int AudioTrack { get; set; }
    ```

    ```csharp
    // Fields: Tv is a VideoPlayer.
    Tv.Volume = 0.7f;
    Tv.Mute = Input.GetKey(Key.M);
    Tv.AudioTrack = 1;
    ```

=== "Lua"

    ```lua
    VideoPlayer.Volume: number
    VideoPlayer.Mute: boolean
    VideoPlayer.AudioTrack: number
    ```

    ```lua
    -- Fields: Tv is a VideoPlayer.
    self.Tv.Volume = 0.7
    self.Tv.Mute = Input.GetKey( Key.M )
    self.Tv.AudioTrack = 1
    ```

=== "C++"

    ```cpp
    auto GetVolume() -> float;
    auto SetVolume( float value ) -> void;
    auto GetMute() -> bool;
    auto SetMute( bool value ) -> void;
    auto GetAudioTrack() -> std::int32_t;
    auto SetAudioTrack( std::int32_t value ) -> void;
    ```

    ```cpp
    // Fields: Tv is a VideoPlayer.
    Tv->SetVolume( 0.7f );
    Tv->SetMute( Input::GetKey( Key::eM ) );
    Tv->SetAudioTrack( 1 );
    ```

### Brightness, Tint, Exposure, Contrast and Saturation

These change the picture. `Brightness` is how bright white is on the screen, in nits, with about 250 for a monitor and 5000 for a billboard in the sun. `Tint` multiplies the colours. `Exposure` makes the picture brighter or darker in stops, so one more is twice as bright. `Contrast` spreads the light and the dark apart above one and brings them together below. `Saturation` goes from grey at zero to the colours as they are at one.

=== "C#"

    ```csharp
    float Brightness { get; set; }
    Color Tint { get; set; }
    float Exposure { get; set; }
    float Contrast { get; set; }
    float Saturation { get; set; }
    ```

    ```csharp
    // Fields: Tv is a VideoPlayer.
    // An old black and white film.
    Tv.Brightness = 300;
    Tv.Tint = new Color(1, 0.95f, 0.85f, 1);
    Tv.Exposure = 0.5f;
    Tv.Contrast = 1.3f;
    Tv.Saturation = 0;
    ```

=== "Lua"

    ```lua
    VideoPlayer.Brightness: number
    VideoPlayer.Tint: Color
    VideoPlayer.Exposure: number
    VideoPlayer.Contrast: number
    VideoPlayer.Saturation: number
    ```

    ```lua
    -- Fields: Tv is a VideoPlayer.
    -- An old black and white film.
    self.Tv.Brightness = 300
    self.Tv.Tint = Color( 1, 0.95, 0.85, 1 )
    self.Tv.Exposure = 0.5
    self.Tv.Contrast = 1.3
    self.Tv.Saturation = 0
    ```

=== "C++"

    ```cpp
    auto GetBrightness() -> float;
    auto SetBrightness( float value ) -> void;
    auto GetTint() -> Color;
    auto SetTint( const Color &value ) -> void;
    auto GetExposure() -> float;
    auto SetExposure( float value ) -> void;
    auto GetContrast() -> float;
    auto SetContrast( float value ) -> void;
    auto GetSaturation() -> float;
    auto SetSaturation( float value ) -> void;
    ```

    ```cpp
    // Fields: Tv is a VideoPlayer.
    // An old black and white film.
    Tv->SetBrightness( 300.0f );
    Tv->SetTint( Color{ 1.0f, 0.95f, 0.85f, 1.0f } );
    Tv->SetExposure( 0.5f );
    Tv->SetContrast( 1.3f );
    Tv->SetSaturation( 0.0f );
    ```

### Look and LookStrength

`Look` is the kind of screen that shows when the camera comes close, such as the dots of a wall of lamps or the lines of an old tube, with the values of [VideoDisplayLook](enumerations.md#videodisplaylook). `LookStrength` is how much of it you see, from 0 to 1.

=== "C#"

    ```csharp
    VideoDisplayLook Look { get; set; }
    float LookStrength { get; set; }
    ```

    ```csharp
    // Fields: Tv is a VideoPlayer.
    Tv.Look = VideoDisplayLook.LedWall;
    Tv.LookStrength = 0.8f;
    ```

=== "Lua"

    ```lua
    VideoPlayer.Look: VideoDisplayLook
    VideoPlayer.LookStrength: number
    ```

    ```lua
    -- Fields: Tv is a VideoPlayer.
    self.Tv.Look = VideoDisplayLook.LedWall
    self.Tv.LookStrength = 0.8
    ```

=== "C++"

    ```cpp
    auto GetLook() -> VideoDisplayLook;
    auto SetLook( VideoDisplayLook value ) -> void;
    auto GetLookStrength() -> float;
    auto SetLookStrength( float value ) -> void;
    ```

    ```cpp
    // Fields: Tv is a VideoPlayer.
    Tv->SetLook( VideoDisplayLook::eLedWall );
    Tv->SetLookStrength( 0.8f );
    ```

### Material and ResetMaterial

`Material` is the path of the video material, and an empty text is the built-in screen. Setting it drops the changes above. `ResetMaterial` drops them too and goes back to the material as it was made.

=== "C#"

    ```csharp
    string Material { get; set; }
    void ResetMaterial()
    ```

    ```csharp
    // Fields: Tv is a VideoPlayer.
    if (Input.GetKeyDown(Key.L))
    {
        Tv.Material = "Assets/Materials/Billboard.mktmtl";
    }

    if (Input.GetKeyDown(Key.R))
    {
        Tv.ResetMaterial();
    }
    ```

=== "Lua"

    ```lua
    VideoPlayer.Material: string
    VideoPlayer:ResetMaterial()
    ```

    ```lua
    -- Fields: Tv is a VideoPlayer.
    if Input.GetKeyDown( Key.L ) then
        self.Tv.Material = "Assets/Materials/Billboard.mktmtl"
    end

    if Input.GetKeyDown( Key.R ) then
        self.Tv:ResetMaterial()
    end
    ```

=== "C++"

    ```cpp
    auto GetMaterial() -> std::string;
    auto SetMaterial( std::string_view value ) -> void;
    auto ResetMaterial() -> void;
    ```

    ```cpp
    // Fields: Tv is a VideoPlayer.
    if ( Input::GetKeyDown( Key::eL ) ) {
        Tv->SetMaterial( "Assets/Materials/Billboard.mktmtl" );
    }

    if ( Input::GetKeyDown( Key::eR ) ) {
        Tv->ResetMaterial();
    }
    ```

## Recorder

Records what the player sees and hears to an MP4 file while the game runs. In the editor it records the Game view. It uses the video encoder of the graphics card, so not every computer can do it.

### Start, Stop, IsRecording, IsSupported and Time

`Start` takes the file to write, relative to the project, the number of pictures a second, and the [quality](enumerations.md#recordquality). A recording that is already running is finished first. `Stop` completes the file, and only then can it be played. `IsRecording` is whether a recording runs, and `Time` how many seconds of it there are so far. `IsSupported` is whether this computer can record at all. If it cannot, `Start` only writes a message to the Console.

=== "C#"

    ```csharp
    static void Start(string file, int frameRate, RecordQuality quality)
    static void Stop()
    static bool IsRecording { get; }
    static bool IsSupported { get; }
    static double Time { get; }
    ```

    ```csharp
    private void Update()
    {
        if (Input.GetKeyDown(Key.F9) && Recorder.IsSupported)
        {
            if (Recorder.IsRecording)
            {
                Debug.Log($"Recorded {Recorder.Time} seconds.");
                Recorder.Stop();
            }
            else
            {
                Recorder.Start("Clips/Highlight.mp4", 60, RecordQuality.High);
            }
        }
    }
    ```

=== "Lua"

    ```lua
    Recorder.Start( file: string, frameRate: number, quality: RecordQuality )
    Recorder.Stop()
    Recorder.IsRecording: boolean  -- read-only
    Recorder.IsSupported: boolean  -- read-only
    Recorder.Time: number  -- read-only
    ```

    ```lua
    function Highlight:Update()
        if Input.GetKeyDown( Key.F9 ) and Recorder.IsSupported then
            if Recorder.IsRecording then
                Debug.Log( `Recorded {Recorder.Time} seconds.` )
                Recorder.Stop()
            else
                Recorder.Start( "Clips/Highlight.mp4", 60, RecordQuality.High )
            end
        end
    end
    ```

=== "C++"

    ```cpp
    static auto Start( std::string_view file, std::int32_t frameRate, RecordQuality quality ) -> void;
    static auto Stop() -> void;
    static auto GetIsRecording() -> bool;
    static auto GetIsSupported() -> bool;
    static auto GetTime() -> double;
    ```

    ```cpp
    auto Highlight::Update() -> void {
        if ( Input::GetKeyDown( Key::eF9 ) && Recorder::GetIsSupported() ) {
            if ( Recorder::GetIsRecording() ) {
                Debug::Log( "Recorded " + std::to_string( Recorder::GetTime() ) + " seconds." );
                Recorder::Stop();
            }
            else {
                Recorder::Start( "Clips/Highlight.mp4", 60, RecordQuality::eHigh );
            }
        }
    }
    ```
