# User interface

There are two ways to make an interface. A `Canvas` is put together in the editor from texts, bars, buttons and the like, and is the quick way to a score, a health bar or a simple menu. A `UiDocument` is a page written like a web page, in a file with markup and another with styles, and is the better choice for large menus and lists.

Both are asked instead of telling you. There is no function of yours that a button calls. You ask in `Update` whether it was clicked.

## Canvas

The elements of a canvas have names, which you give them in the editor, and every function here takes such a name first. A name that does not exist is an error. Positions and sizes are in reference pixels: the canvas behaves as if the screen were 1920 by 1080, unless you set it up differently, and is scaled to the real one.

### SetText and GetText

`SetText` changes what a text says, and `GetText` reads it. For a dropdown or a list, the text is its options, one per line.

=== "C#"

    ```csharp
    void SetText(string element, string text)
    string GetText(string element)
    ```

    ```csharp
    // Fields: Hud is a Canvas, Coins is a whole number.
    Hud.SetText("Coins", $"{Coins}");

    if (Hud.GetText("Hint") == "")
    {
        Hud.SetText("Hint", "Press E to open");
    }
    ```

=== "Lua"

    ```lua
    Canvas:SetText( element: string, text: string )
    Canvas:GetText( element: string ) -> string
    ```

    ```lua
    -- Fields: Hud is a Canvas, Coins is a whole number.
    self.Hud:SetText( "Coins", `{self.Coins}` )

    if self.Hud:GetText( "Hint" ) == "" then
        self.Hud:SetText( "Hint", "Press E to open" )
    end
    ```

=== "C++"

    ```cpp
    auto SetText( std::string_view element, std::string_view text ) -> void;
    auto GetText( std::string_view element ) -> std::string;
    ```

    ```cpp
    // Fields: Hud is a Canvas, Coins is a whole number.
    Hud->SetText( "Coins", std::to_string( Coins ) );

    if ( Hud->GetText( "Hint" ) == "" ) {
        Hud->SetText( "Hint", "Press E to open" );
    }
    ```

### SetValue and GetValue

The value of a bar or a slider. A script sets it for a health bar, and reads it for a slider that the player moves.

=== "C#"

    ```csharp
    void SetValue(string element, float value)
    float GetValue(string element)
    ```

    ```csharp
    // Fields: Hud is a Canvas, Health is a number.
    Hud.SetValue("HealthBar", Health / 100);
    GameSettings.MasterVolume = Hud.GetValue("VolumeSlider");
    ```

=== "Lua"

    ```lua
    Canvas:SetValue( element: string, value: number )
    Canvas:GetValue( element: string ) -> number
    ```

    ```lua
    -- Fields: Hud is a Canvas, Health is a number.
    self.Hud:SetValue( "HealthBar", self.Health / 100 )
    GameSettings.MasterVolume = self.Hud:GetValue( "VolumeSlider" )
    ```

=== "C++"

    ```cpp
    auto SetValue( std::string_view element, float value ) -> void;
    auto GetValue( std::string_view element ) -> float;
    ```

    ```cpp
    // Fields: Hud is a Canvas, Health is a number.
    Hud->SetValue( "HealthBar", Health / 100.0f );
    GameSettings::SetMasterVolume( Hud->GetValue( "VolumeSlider" ) );
    ```

### WasClicked and WasValueChanged

`WasClicked` is whether a button or another element was pressed, with the mouse, the keyboard or a gamepad, since you asked the last time. `WasValueChanged` is the same for a new value of a toggle, a slider, a dropdown or a list. Each press and each change is reported once, so ask in one place only and keep the answer if you need it twice.

=== "C#"

    ```csharp
    bool WasClicked(string element)
    bool WasValueChanged(string element)
    ```

    ```csharp
    // Fields: Menu is a Canvas.
    private void Update()
    {
        if (Menu.WasClicked("Play"))
        {
            SceneManager.LoadScene("Assets/Scenes/Level1.mktscn", 0.5f);
        }

        if (Menu.WasValueChanged("Volume"))
        {
            GameSettings.MasterVolume = Menu.GetValue("Volume");
        }
    }
    ```

=== "Lua"

    ```lua
    Canvas:WasClicked( element: string ) -> boolean
    Canvas:WasValueChanged( element: string ) -> boolean
    ```

    ```lua
    -- Fields: Menu is a Canvas.
    function MainMenu:Update()
        if self.Menu:WasClicked( "Play" ) then
            SceneManager.LoadScene( "Assets/Scenes/Level1.mktscn", 0.5 )
        end

        if self.Menu:WasValueChanged( "Volume" ) then
            GameSettings.MasterVolume = self.Menu:GetValue( "Volume" )
        end
    end
    ```

=== "C++"

    ```cpp
    auto WasClicked( std::string_view element ) -> bool;
    auto WasValueChanged( std::string_view element ) -> bool;
    ```

    ```cpp
    // Fields: Menu is a Canvas.
    auto MainMenu::Update() -> void {
        if ( Menu->WasClicked( "Play" ) ) {
            SceneManager::LoadScene( "Assets/Scenes/Level1.mktscn", 0.5f );
        }

        if ( Menu->WasValueChanged( "Volume" ) ) {
            GameSettings::SetMasterVolume( Menu->GetValue( "Volume" ) );
        }
    }
    ```

### SetVisible, IsVisible and SetInteractable

`SetVisible` shows or hides an element with everything inside it, and `IsVisible` reads that. What is hidden cannot be clicked. `SetInteractable` leaves an element where it is but stops it from being clicked or chosen, for a button that has no use yet.

=== "C#"

    ```csharp
    void SetVisible(string element, bool visible)
    bool IsVisible(string element)
    void SetInteractable(string element, bool interactable)
    ```

    ```csharp
    // Fields: Menu is a Canvas, HasSave is a yes or no.
    Menu.SetInteractable("Continue", HasSave);

    if (Input.GetKeyDown(Key.Tab))
    {
        Menu.SetVisible("Inventory", !Menu.IsVisible("Inventory"));
    }
    ```

=== "Lua"

    ```lua
    Canvas:SetVisible( element: string, visible: boolean )
    Canvas:IsVisible( element: string ) -> boolean
    Canvas:SetInteractable( element: string, interactable: boolean )
    ```

    ```lua
    -- Fields: Menu is a Canvas, HasSave is a yes or no.
    self.Menu:SetInteractable( "Continue", self.HasSave )

    if Input.GetKeyDown( Key.Tab ) then
        self.Menu:SetVisible( "Inventory", not self.Menu:IsVisible( "Inventory" ) )
    end
    ```

=== "C++"

    ```cpp
    auto SetVisible( std::string_view element, bool visible ) -> void;
    auto IsVisible( std::string_view element ) -> bool;
    auto SetInteractable( std::string_view element, bool interactable ) -> void;
    ```

    ```cpp
    // Fields: Menu is a Canvas, HasSave is a yes or no.
    Menu->SetInteractable( "Continue", HasSave );

    if ( Input::GetKeyDown( Key::eTab ) ) {
        Menu->SetVisible( "Inventory", !Menu->IsVisible( "Inventory" ) );
    }
    ```

### SetOptions, GetOptionCount, GetOption, SetSelected and GetSelected

These are for dropdowns and lists. `SetOptions` replaces the options, given as one text with an option on each line. `GetOptionCount` is how many there are, and `GetOption` the text of one by its number, starting at zero and empty past the end. `GetSelected` is the number of the chosen one, and `SetSelected` chooses one, which `WasValueChanged` then reports like a choice of the player.

=== "C#"

    ```csharp
    void SetOptions(string element, string options)
    int GetOptionCount(string element)
    string GetOption(string element, int index)
    void SetSelected(string element, int index)
    int GetSelected(string element)
    ```

    ```csharp
    // Fields: Menu is a Canvas.
    private void Start()
    {
        Menu.SetOptions("Quality", "Low\nMedium\nHigh");
        Menu.SetSelected("Quality", Menu.GetOptionCount("Quality") - 1);
    }

    private void Update()
    {
        if (Menu.WasValueChanged("Quality"))
        {
            var choice = Menu.GetSelected("Quality");
            Debug.Log(Menu.GetOption("Quality", choice));
        }
    }
    ```

=== "Lua"

    ```lua
    Canvas:SetOptions( element: string, options: string )
    Canvas:GetOptionCount( element: string ) -> number
    Canvas:GetOption( element: string, index: number ) -> string
    Canvas:SetSelected( element: string, index: number )
    Canvas:GetSelected( element: string ) -> number
    ```

    ```lua
    -- Fields: Menu is a Canvas.
    function Options:Start()
        self.Menu:SetOptions( "Quality", "Low\nMedium\nHigh" )
        self.Menu:SetSelected( "Quality", self.Menu:GetOptionCount( "Quality" ) - 1 )
    end

    function Options:Update()
        if self.Menu:WasValueChanged( "Quality" ) then
            local choice = self.Menu:GetSelected( "Quality" )
            Debug.Log( self.Menu:GetOption( "Quality", choice ) )
        end
    end
    ```

=== "C++"

    ```cpp
    auto SetOptions( std::string_view element, std::string_view options ) -> void;
    auto GetOptionCount( std::string_view element ) -> std::int32_t;
    auto GetOption( std::string_view element, std::int32_t index ) -> std::string;
    auto SetSelected( std::string_view element, std::int32_t index ) -> void;
    auto GetSelected( std::string_view element ) -> std::int32_t;
    ```

    ```cpp
    // Fields: Menu is a Canvas.
    auto Options::Start() -> void {
        Menu->SetOptions( "Quality", "Low\nMedium\nHigh" );
        Menu->SetSelected( "Quality", Menu->GetOptionCount( "Quality" ) - 1 );
    }

    auto Options::Update() -> void {
        if ( Menu->WasValueChanged( "Quality" ) ) {
            const auto choice{ Menu->GetSelected( "Quality" ) };
            Debug::Log( Menu->GetOption( "Quality", choice ) );
        }
    }
    ```

### Focus, GetFocused and WasCancelled

With a keyboard or a gamepad the player moves from control to control, and one of them has the focus. `Focus` gives it to a control, and a menu should do that when it opens, or a gamepad has nowhere to start. `GetFocused` is the name of the one that has it, or an empty text. `WasCancelled` is whether Escape or the back button of the gamepad was pressed since you asked the last time.

=== "C#"

    ```csharp
    void Focus(string element)
    string GetFocused()
    bool WasCancelled()
    ```

    ```csharp
    // Fields: Menu is a Canvas.
    if (Menu.GetFocused() == "")
    {
        Menu.Focus("Play");
    }

    if (Menu.WasCancelled())
    {
        Menu.SetVisible("Options", false);
        Menu.Focus("Play");
    }
    ```

=== "Lua"

    ```lua
    Canvas:Focus( element: string )
    Canvas:GetFocused() -> string
    Canvas:WasCancelled() -> boolean
    ```

    ```lua
    -- Fields: Menu is a Canvas.
    if self.Menu:GetFocused() == "" then
        self.Menu:Focus( "Play" )
    end

    if self.Menu:WasCancelled() then
        self.Menu:SetVisible( "Options", false )
        self.Menu:Focus( "Play" )
    end
    ```

=== "C++"

    ```cpp
    auto Focus( std::string_view element ) -> void;
    auto GetFocused() -> std::string;
    auto WasCancelled() -> bool;
    ```

    ```cpp
    // Fields: Menu is a Canvas.
    if ( Menu->GetFocused() == "" ) {
        Menu->Focus( "Play" );
    }

    if ( Menu->WasCancelled() ) {
        Menu->SetVisible( "Options", false );
        Menu->Focus( "Play" );
    }
    ```

### SetPosition, SetSize and SetRotation

`SetPosition` moves an element, counted from its anchor, and `SetSize` changes its width and height, both in reference pixels. `SetRotation` turns it about its middle, in degrees, for the needle of a compass.

=== "C#"

    ```csharp
    void SetPosition(string element, Vector2 position)
    void SetSize(string element, Vector2 size)
    void SetRotation(string element, float degrees)
    ```

    ```csharp
    // Fields: Hud is a Canvas.
    Hud.SetPosition("Marker", new Vector2(200, 80));
    Hud.SetSize("Marker", new Vector2(32, 32));
    Hud.SetRotation("Needle", Transform.EulerAngles.Y);
    ```

=== "Lua"

    ```lua
    Canvas:SetPosition( element: string, position: Vector2 )
    Canvas:SetSize( element: string, size: Vector2 )
    Canvas:SetRotation( element: string, degrees: number )
    ```

    ```lua
    -- Fields: Hud is a Canvas.
    self.Hud:SetPosition( "Marker", Vector2( 200, 80 ) )
    self.Hud:SetSize( "Marker", Vector2( 32, 32 ) )
    self.Hud:SetRotation( "Needle", self.Transform.EulerAngles.Y )
    ```

=== "C++"

    ```cpp
    auto SetPosition( std::string_view element, const Vector2 &position ) -> void;
    auto SetSize( std::string_view element, const Vector2 &size ) -> void;
    auto SetRotation( std::string_view element, float degrees ) -> void;
    ```

    ```cpp
    // Fields: Hud is a Canvas.
    Hud->SetPosition( "Marker", Vector2{ 200.0f, 80.0f } );
    Hud->SetSize( "Marker", Vector2{ 32.0f, 32.0f } );
    Hud->SetRotation( "Needle", GetTransform().GetEulerAngles().mY );
    ```

### SetColor and SetFontSize

`SetColor` is the colour of the letters for a text and of the filling for everything else. `SetFontSize` is the size of the letters in reference pixels, and for dropdowns and lists also the height of a row.

=== "C#"

    ```csharp
    void SetColor(string element, Color color)
    void SetFontSize(string element, float size)
    ```

    ```csharp
    // Fields: Hud is a Canvas, Health is a number.
    Hud.SetColor("HealthBar", Color.Lerp(Color.Red, Color.Green, Health / 100));
    Hud.SetFontSize("Warning", Health < 20 ? 48 : 32);
    ```

=== "Lua"

    ```lua
    Canvas:SetColor( element: string, color: Color )
    Canvas:SetFontSize( element: string, size: number )
    ```

    ```lua
    -- Fields: Hud is a Canvas, Health is a number.
    self.Hud:SetColor( "HealthBar", Color.Lerp( Color.Red, Color.Green, self.Health / 100 ) )
    self.Hud:SetFontSize( "Warning", if self.Health < 20 then 48 else 32 )
    ```

=== "C++"

    ```cpp
    auto SetColor( std::string_view element, const Color &color ) -> void;
    auto SetFontSize( std::string_view element, float size ) -> void;
    ```

    ```cpp
    // Fields: Hud is a Canvas, Health is a number.
    Hud->SetColor( "HealthBar", Lerp( Color{ 1.0f, 0.0f, 0.0f, 1.0f }, Color{ 0.0f, 1.0f, 0.0f, 1.0f }, Health / 100.0f ) );
    Hud->SetFontSize( "Warning", Health < 20.0f ? 48.0f : 32.0f );
    ```

### AddElement, SetParent, RemoveElement and HasElement

A script can also build the canvas. `AddElement` takes a name, which must be new, the [kind of element](enumerations.md#canvaselementtype), its position from the top left, its size and its text. `SetParent` puts an element inside another, where its position then counts from, and an empty parent takes it out again. `RemoveElement` takes an element and everything in it away, and `HasElement` is whether there is one with a name.

=== "C#"

    ```csharp
    void AddElement(string name, CanvasElementType type, Vector2 position, Vector2 size, string text)
    void SetParent(string element, string parent)
    void RemoveElement(string element)
    bool HasElement(string element)
    ```

    ```csharp
    // Fields: Hud is a Canvas.
    private void Start()
    {
        if (!Hud.HasElement("QuestText"))
        {
            Hud.AddElement("QuestText", CanvasElementType.Text, new Vector2(20, 20), new Vector2(400, 40), "Find the key");
            Hud.SetParent("QuestText", "QuestPanel");
        }
    }

    private void OnTriggerEnter(Collider other)
    {
        Hud.RemoveElement("QuestText");
    }
    ```

=== "Lua"

    ```lua
    Canvas:AddElement( name: string, type: CanvasElementType, position: Vector2, size: Vector2, text: string )
    Canvas:SetParent( element: string, parent: string )
    Canvas:RemoveElement( element: string )
    Canvas:HasElement( element: string ) -> boolean
    ```

    ```lua
    -- Fields: Hud is a Canvas.
    function Quest:Start()
        if not self.Hud:HasElement( "QuestText" ) then
            self.Hud:AddElement( "QuestText", CanvasElementType.Text, Vector2( 20, 20 ), Vector2( 400, 40 ), "Find the key" )
            self.Hud:SetParent( "QuestText", "QuestPanel" )
        end
    end

    function Quest:OnTriggerEnter( other )
        self.Hud:RemoveElement( "QuestText" )
    end
    ```

=== "C++"

    ```cpp
    auto AddElement( std::string_view name, CanvasElementType type, const Vector2 &position, const Vector2 &size, std::string_view text ) -> void;
    auto SetParent( std::string_view element, std::string_view parent ) -> void;
    auto RemoveElement( std::string_view element ) -> void;
    auto HasElement( std::string_view element ) -> bool;
    ```

    ```cpp
    // Fields: Hud is a Canvas.
    auto Quest::Start() -> void {
        if ( !Hud->HasElement( "QuestText" ) ) {
            Hud->AddElement( "QuestText", CanvasElementType::eText, Vector2{ 20.0f, 20.0f }, Vector2{ 400.0f, 40.0f }, "Find the key" );
            Hud->SetParent( "QuestText", "QuestPanel" );
        }
    }

    auto Quest::OnTriggerEnter( const Collider & ) -> void {
        Hud->RemoveElement( "QuestText" );
    }
    ```

## UiDocument

A document is a file ending in `.rml`, which is written nearly as HTML, together with style sheets ending in `.rcss`, which are nearly CSS. It is drawn by [RmlUi](https://mikke89.github.io/RmlUiDoc/), whose manual lists all the tags and properties. The component shows a document over the screen or on a surface in the world.

A script finds an element by its `id`. A click or a change is reported during the frame in which it happens, so ask in `Update`.

### Path, IsLoaded and Reload

`Path` is the file that is shown, and setting it opens another one. `IsLoaded` is whether that worked. When it did not, the Console says what is wrong with the file. `Reload` opens the file again together with its styles and keeps the data, which is useful while you are working on it.

=== "C#"

    ```csharp
    string Path { get; set; }
    bool IsLoaded { get; }
    void Reload()
    ```

    ```csharp
    // Fields: Page is an UiDocument.
    if (Input.GetKeyDown(Key.F5))
    {
        Page.Reload();
    }

    if (Input.GetKeyDown(Key.I))
    {
        Page.Path = "Assets/UI/Inventory.rml";
        Debug.Log(Page.IsLoaded ? "The inventory is open." : "See the Console.");
    }
    ```

=== "Lua"

    ```lua
    UiDocument.Path: string
    UiDocument.IsLoaded: boolean  -- read-only
    UiDocument:Reload()
    ```

    ```lua
    -- Fields: Page is an UiDocument.
    if Input.GetKeyDown( Key.F5 ) then
        self.Page:Reload()
    end

    if Input.GetKeyDown( Key.I ) then
        self.Page.Path = "Assets/UI/Inventory.rml"
        Debug.Log( if self.Page.IsLoaded then "The inventory is open." else "See the Console." )
    end
    ```

=== "C++"

    ```cpp
    auto GetPath() -> std::string;
    auto SetPath( std::string_view value ) -> void;
    auto GetIsLoaded() -> bool;
    auto Reload() -> void;
    ```

    ```cpp
    // Fields: Page is an UiDocument.
    if ( Input::GetKeyDown( Key::eF5 ) ) {
        Page->Reload();
    }

    if ( Input::GetKeyDown( Key::eI ) ) {
        Page->SetPath( "Assets/UI/Inventory.rml" );
        Debug::Log( Page->GetIsLoaded() ? "The inventory is open." : "See the Console." );
    }
    ```

### Visible and Order

`Visible` shows or hides the document. `Order` decides which one is on top when several are shown, and the higher number wins.

=== "C#"

    ```csharp
    bool Visible { get; set; }
    int Order { get; set; }
    ```

    ```csharp
    // Fields: Pause is an UiDocument.
    Pause.Order = 10;

    if (Input.GetKeyDown(Key.Escape))
    {
        Pause.Visible = !Pause.Visible;
    }
    ```

=== "Lua"

    ```lua
    UiDocument.Visible: boolean
    UiDocument.Order: number
    ```

    ```lua
    -- Fields: Pause is an UiDocument.
    self.Pause.Order = 10

    if Input.GetKeyDown( Key.Escape ) then
        self.Pause.Visible = not self.Pause.Visible
    end
    ```

=== "C++"

    ```cpp
    auto GetVisible() -> bool;
    auto SetVisible( bool value ) -> void;
    auto GetOrder() -> std::int32_t;
    auto SetOrder( std::int32_t value ) -> void;
    ```

    ```cpp
    // Fields: Pause is an UiDocument.
    Pause->SetOrder( 10 );

    if ( Input::GetKeyDown( Key::eEscape ) ) {
        Pause->SetVisible( !Pause->GetVisible() );
    }
    ```

### WasClicked, WasChanged and WasSubmitted

`WasClicked` is whether an element or something inside it was clicked in this frame, also with the Enter key or the gamepad. `WasChanged` is whether a control inside it got a new value, and `WasSubmitted` whether the form with that id was sent.

=== "C#"

    ```csharp
    bool WasClicked(string id)
    bool WasChanged(string id)
    bool WasSubmitted(string id)
    ```

    ```csharp
    // Fields: Page is an UiDocument.
    private void Update()
    {
        if (Page.WasClicked("back"))
        {
            Page.Visible = false;
        }

        if (Page.WasChanged("volume"))
        {
            Debug.Log("The slider was moved.");
        }

        if (Page.WasSubmitted("name-form"))
        {
            Debug.Log("The player has chosen a name.");
        }
    }
    ```

=== "Lua"

    ```lua
    UiDocument:WasClicked( id: string ) -> boolean
    UiDocument:WasChanged( id: string ) -> boolean
    UiDocument:WasSubmitted( id: string ) -> boolean
    ```

    ```lua
    -- Fields: Page is an UiDocument.
    function Login:Update()
        if self.Page:WasClicked( "back" ) then
            self.Page.Visible = false
        end

        if self.Page:WasChanged( "volume" ) then
            Debug.Log( "The slider was moved." )
        end

        if self.Page:WasSubmitted( "name-form" ) then
            Debug.Log( "The player has chosen a name." )
        end
    end
    ```

=== "C++"

    ```cpp
    auto WasClicked( std::string_view id ) -> bool;
    auto WasChanged( std::string_view id ) -> bool;
    auto WasSubmitted( std::string_view id ) -> bool;
    ```

    ```cpp
    // Fields: Page is an UiDocument.
    auto Login::Update() -> void {
        if ( Page->WasClicked( "back" ) ) {
            Page->SetVisible( false );
        }

        if ( Page->WasChanged( "volume" ) ) {
            Debug::Log( "The slider was moved." );
        }

        if ( Page->WasSubmitted( "name-form" ) ) {
            Debug::Log( "The player has chosen a name." );
        }
    }
    ```

### SetText, SetRml, AppendRml, GetRml, HasElement and Remove

These change what is inside an element. `SetText` puts plain text into it, in which signs such as `<` are shown as they are, so use it for everything that a player has typed. `SetRml` puts markup into it, and `AppendRml` adds markup after what is there. `GetRml` reads the content as markup. Adding rebuilds the element, so a text field in it loses what was typed. `HasElement` is whether there is an element with an id, and `Remove` takes one away.

=== "C#"

    ```csharp
    void SetText(string id, string text)
    void SetRml(string id, string rml)
    void AppendRml(string id, string rml)
    string GetRml(string id)
    bool HasElement(string id)
    void Remove(string id)
    ```

    ```csharp
    // Fields: Page is an UiDocument.
    Page.SetText("title", "Chapter 2");
    Page.SetRml("log", "<p>The door opens.</p>");
    Page.AppendRml("log", "<p class='danger'>Something growls.</p>");
    Debug.Log(Page.GetRml("log"));

    if (Page.HasElement("tutorial"))
    {
        Page.Remove("tutorial");
    }
    ```

=== "Lua"

    ```lua
    UiDocument:SetText( id: string, text: string )
    UiDocument:SetRml( id: string, rml: string )
    UiDocument:AppendRml( id: string, rml: string )
    UiDocument:GetRml( id: string ) -> string
    UiDocument:HasElement( id: string ) -> boolean
    UiDocument:Remove( id: string )
    ```

    ```lua
    -- Fields: Page is an UiDocument.
    self.Page:SetText( "title", "Chapter 2" )
    self.Page:SetRml( "log", "<p>The door opens.</p>" )
    self.Page:AppendRml( "log", "<p class='danger'>Something growls.</p>" )
    Debug.Log( self.Page:GetRml( "log" ) )

    if self.Page:HasElement( "tutorial" ) then
        self.Page:Remove( "tutorial" )
    end
    ```

=== "C++"

    ```cpp
    auto SetText( std::string_view id, std::string_view text ) -> void;
    auto SetRml( std::string_view id, std::string_view rml ) -> void;
    auto AppendRml( std::string_view id, std::string_view rml ) -> void;
    auto GetRml( std::string_view id ) -> std::string;
    auto HasElement( std::string_view id ) -> bool;
    auto Remove( std::string_view id ) -> void;
    ```

    ```cpp
    // Fields: Page is an UiDocument.
    Page->SetText( "title", "Chapter 2" );
    Page->SetRml( "log", "<p>The door opens.</p>" );
    Page->AppendRml( "log", "<p class='danger'>Something growls.</p>" );
    Debug::Log( Page->GetRml( "log" ) );

    if ( Page->HasElement( "tutorial" ) ) {
        Page->Remove( "tutorial" );
    }
    ```

### SetClass, HasClass, SetStyle and ClearStyle

The look belongs in the style sheet, and a script only says what state something is in. `SetClass` puts a class on an element, or takes it off when the third parameter is false, and the style sheet decides what that looks like. `HasClass` reads it. For a value that changes all the time, such as a width, `SetStyle` sets a single property over what the style sheet says, and `ClearStyle` takes that back.

=== "C#"

    ```csharp
    void SetClass(string id, string name, bool enabled = true)
    bool HasClass(string id, string name)
    void SetStyle(string id, string property, string value)
    void ClearStyle(string id, string property)
    ```

    ```csharp
    // Fields: Page is an UiDocument, Health is a whole number.
    Page.SetClass("health", "low", Health < 30);
    Page.SetStyle("health-fill", "width", $"{Health}%");

    if (!Page.HasClass("health", "low"))
    {
        Page.ClearStyle("health-fill", "background-color");
    }
    ```

=== "Lua"

    ```lua
    UiDocument:SetClass( id: string, name: string, enabled: boolean? )
    UiDocument:HasClass( id: string, name: string ) -> boolean
    UiDocument:SetStyle( id: string, property: string, value: string )
    UiDocument:ClearStyle( id: string, property: string )
    ```

    ```lua
    -- Fields: Page is an UiDocument, Health is a whole number.
    self.Page:SetClass( "health", "low", self.Health < 30 )
    self.Page:SetStyle( "health-fill", "width", `{self.Health}%` )

    if not self.Page:HasClass( "health", "low" ) then
        self.Page:ClearStyle( "health-fill", "background-color" )
    end
    ```

=== "C++"

    ```cpp
    auto SetClass( std::string_view id, std::string_view name, bool enabled = true ) -> void;
    auto HasClass( std::string_view id, std::string_view name ) -> bool;
    auto SetStyle( std::string_view id, std::string_view property, std::string_view value ) -> void;
    auto ClearStyle( std::string_view id, std::string_view property ) -> void;
    ```

    ```cpp
    // Fields: Page is an UiDocument, Health is a whole number.
    Page->SetClass( "health", "low", Health < 30 );
    Page->SetStyle( "health-fill", "width", std::to_string( Health ) + "%" );

    if ( !Page->HasClass( "health", "low" ) ) {
        Page->ClearStyle( "health-fill", "background-color" );
    }
    ```

### GetValue, SetValue, SetAttribute, GetAttribute and Focus

`GetValue` and `SetValue` read and change a control of a form, always as a text. A check box gives its value while it is checked and an empty text otherwise. `SetAttribute` and `GetAttribute` do the same for the attributes of any element, such as the picture of an image or the grey text in an empty field. An attribute that is not set reads as an empty text. `Focus` gives an element the keyboard and the gamepad.

=== "C#"

    ```csharp
    string GetValue(string id)
    void SetValue(string id, string value)
    void SetAttribute(string id, string name, string value)
    string GetAttribute(string id, string name)
    void Focus(string id)
    ```

    ```csharp
    // Fields: Page is an UiDocument.
    private void Start()
    {
        Page.SetValue("name", "Player 1");
        Page.SetAttribute("name", "placeholder", "Your name");
        Page.SetAttribute("portrait", "src", "Portraits/Fox.png");
        Page.Focus("name");
    }

    private void Update()
    {
        if (Page.WasSubmitted("name-form"))
        {
            var name = Page.GetValue("name");
            var portrait = Page.GetAttribute("portrait", "src");
            Debug.Log($"{name} with {portrait}");
        }
    }
    ```

=== "Lua"

    ```lua
    UiDocument:GetValue( id: string ) -> string
    UiDocument:SetValue( id: string, value: string )
    UiDocument:SetAttribute( id: string, name: string, value: string )
    UiDocument:GetAttribute( id: string, name: string ) -> string
    UiDocument:Focus( id: string )
    ```

    ```lua
    -- Fields: Page is an UiDocument.
    function NameForm:Start()
        self.Page:SetValue( "name", "Player 1" )
        self.Page:SetAttribute( "name", "placeholder", "Your name" )
        self.Page:SetAttribute( "portrait", "src", "Portraits/Fox.png" )
        self.Page:Focus( "name" )
    end

    function NameForm:Update()
        if self.Page:WasSubmitted( "name-form" ) then
            local name = self.Page:GetValue( "name" )
            local portrait = self.Page:GetAttribute( "portrait", "src" )
            Debug.Log( `{name} with {portrait}` )
        end
    end
    ```

=== "C++"

    ```cpp
    auto GetValue( std::string_view id ) -> std::string;
    auto SetValue( std::string_view id, std::string_view value ) -> void;
    auto SetAttribute( std::string_view id, std::string_view name, std::string_view value ) -> void;
    auto GetAttribute( std::string_view id, std::string_view name ) -> std::string;
    auto Focus( std::string_view id ) -> void;
    ```

    ```cpp
    // Fields: Page is an UiDocument.
    auto NameForm::Start() -> void {
        Page->SetValue( "name", "Player 1" );
        Page->SetAttribute( "name", "placeholder", "Your name" );
        Page->SetAttribute( "portrait", "src", "Portraits/Fox.png" );
        Page->Focus( "name" );
    }

    auto NameForm::Update() -> void {
        if ( Page->WasSubmitted( "name-form" ) ) {
            const auto name{ Page->GetValue( "name" ) };
            const auto portrait{ Page->GetAttribute( "portrait", "src" ) };
            Debug::Log( name + " with " + portrait );
        }
    }
    ```

### SetNumber, SetString, SetBool and their getters

A document can have a data model: named values that the page uses wherever it likes. You declare it in the head of the file and bind it to the body, and then `{{coins}}` in a text shows the value of `coins`, and an attribute such as `data-if` shows an element only while something is true. The script then only sets the values, and does not have to know where they appear.

```html
<head>
    <data-model name="hud">
        <var name="coins" value="0"/>
        <var name="hint" value=""/>
        <var name="paused" value="false"/>
    </data-model>
</head>
<body data-model="hud">
    <p>{{coins}} coins</p>
    <p data-if="paused">Paused</p>
</body>
```

There is a pair of functions for numbers, for texts and for truth values. The getters are for values that the page itself changes, for example through a text field that is bound to one.

=== "C#"

    ```csharp
    void SetNumber(string name, double value)
    double GetNumber(string name)
    void SetString(string name, string value)
    string GetString(string name)
    void SetBool(string name, bool value)
    bool GetBool(string name)
    ```

    ```csharp
    // Fields: Hud is an UiDocument.
    private void OnTriggerEnter(Collider other)
    {
        Hud.SetNumber("coins", Hud.GetNumber("coins") + 1);
    }

    private void Update()
    {
        if (Input.GetKeyDown(Key.P))
        {
            Hud.SetBool("paused", !Hud.GetBool("paused"));
        }

        if (Hud.GetString("hint") == "")
        {
            Hud.SetString("hint", "Collect all the coins");
        }
    }
    ```

=== "Lua"

    ```lua
    UiDocument:SetNumber( name: string, value: number )
    UiDocument:GetNumber( name: string ) -> number
    UiDocument:SetString( name: string, value: string )
    UiDocument:GetString( name: string ) -> string
    UiDocument:SetBool( name: string, value: boolean )
    UiDocument:GetBool( name: string ) -> boolean
    ```

    ```lua
    -- Fields: Hud is an UiDocument.
    function Coins:OnTriggerEnter( other )
        self.Hud:SetNumber( "coins", self.Hud:GetNumber( "coins" ) + 1 )
    end

    function Coins:Update()
        if Input.GetKeyDown( Key.P ) then
            self.Hud:SetBool( "paused", not self.Hud:GetBool( "paused" ) )
        end

        if self.Hud:GetString( "hint" ) == "" then
            self.Hud:SetString( "hint", "Collect all the coins" )
        end
    end
    ```

=== "C++"

    ```cpp
    auto SetNumber( std::string_view name, double value ) -> void;
    auto GetNumber( std::string_view name ) -> double;
    auto SetString( std::string_view name, std::string_view value ) -> void;
    auto GetString( std::string_view name ) -> std::string;
    auto SetBool( std::string_view name, bool value ) -> void;
    auto GetBool( std::string_view name ) -> bool;
    ```

    ```cpp
    // Fields: Hud is an UiDocument.
    auto Coins::OnTriggerEnter( const Collider & ) -> void {
        Hud->SetNumber( "coins", Hud->GetNumber( "coins" ) + 1.0 );
    }

    auto Coins::Update() -> void {
        if ( Input::GetKeyDown( Key::eP ) ) {
            Hud->SetBool( "paused", !Hud->GetBool( "paused" ) );
        }

        if ( Hud->GetString( "hint" ) == "" ) {
            Hud->SetString( "hint", "Collect all the coins" );
        }
    }
    ```

### SetListCount, GetListCount, SetListString, SetListNumber and SetListBool

A data model can also hold lists, declared with `<list name="items"/>`. In the page, an element with `data-for="item : items"` is repeated once for every record, and `{{item.name}}` shows a part of it. Written as `data-for="item, i : items"`, it also has the number of the record in `i`. `SetListCount` says how many records there are, and new ones start empty. The other three fill a part of a record: the list, the number of the record starting at zero, the name of the part and its value.

=== "C#"

    ```csharp
    void SetListCount(string list, uint count)
    uint GetListCount(string list)
    void SetListString(string list, uint index, string field, string value)
    void SetListNumber(string list, uint index, string field, double value)
    void SetListBool(string list, uint index, string field, bool value)
    ```

    ```csharp
    // Fields: Shop is an UiDocument.
    Shop.SetListCount("items", 2);

    Shop.SetListString("items", 0, "name", "Rope");
    Shop.SetListNumber("items", 0, "price", 12);
    Shop.SetListBool("items", 0, "sold", false);

    Shop.SetListString("items", 1, "name", "Lantern");
    Shop.SetListNumber("items", 1, "price", 30);
    Shop.SetListBool("items", 1, "sold", true);

    var count = Shop.GetListCount("items");
    Debug.Log($"{count} things for sale");
    ```

=== "Lua"

    ```lua
    UiDocument:SetListCount( list: string, count: number )
    UiDocument:GetListCount( list: string ) -> number
    UiDocument:SetListString( list: string, index: number, field: string, value: string )
    UiDocument:SetListNumber( list: string, index: number, field: string, value: number )
    UiDocument:SetListBool( list: string, index: number, field: string, value: boolean )
    ```

    ```lua
    -- Fields: Shop is an UiDocument.
    self.Shop:SetListCount( "items", 2 )

    self.Shop:SetListString( "items", 0, "name", "Rope" )
    self.Shop:SetListNumber( "items", 0, "price", 12 )
    self.Shop:SetListBool( "items", 0, "sold", false )

    self.Shop:SetListString( "items", 1, "name", "Lantern" )
    self.Shop:SetListNumber( "items", 1, "price", 30 )
    self.Shop:SetListBool( "items", 1, "sold", true )

    local count = self.Shop:GetListCount( "items" )
    Debug.Log( `{count} things for sale` )
    ```

=== "C++"

    ```cpp
    auto SetListCount( std::string_view list, std::uint32_t count ) -> void;
    auto GetListCount( std::string_view list ) -> std::uint32_t;
    auto SetListString( std::string_view list, std::uint32_t index, std::string_view field, std::string_view value ) -> void;
    auto SetListNumber( std::string_view list, std::uint32_t index, std::string_view field, double value ) -> void;
    auto SetListBool( std::string_view list, std::uint32_t index, std::string_view field, bool value ) -> void;
    ```

    ```cpp
    // Fields: Shop is an UiDocument.
    Shop->SetListCount( "items", 2 );

    Shop->SetListString( "items", 0, "name", "Rope" );
    Shop->SetListNumber( "items", 0, "price", 12.0 );
    Shop->SetListBool( "items", 0, "sold", false );

    Shop->SetListString( "items", 1, "name", "Lantern" );
    Shop->SetListNumber( "items", 1, "price", 30.0 );
    Shop->SetListBool( "items", 1, "sold", true );

    const auto count{ Shop->GetListCount( "items" ) };
    Debug::Log( std::to_string( count ) + " things for sale" );
    ```

### TakeEvent and EventArgument

An element can call an event by name when it is clicked, for example `data-event-click="buy(i)"`, and this is how you know which row of a list it was. The calls wait in a queue. `TakeEvent` takes the oldest one of a name out of it and is true when there was one, and `EventArgument` is then what stood between the brackets, as a text.

=== "C#"

    ```csharp
    bool TakeEvent(string name)
    string EventArgument { get; }
    ```

    ```csharp
    // Fields: Shop is an UiDocument.
    if (Shop.TakeEvent("buy"))
    {
        Debug.Log($"Sold item {Shop.EventArgument}");
    }
    ```

=== "Lua"

    ```lua
    UiDocument:TakeEvent( name: string ) -> boolean
    UiDocument.EventArgument: string  -- read-only
    ```

    ```lua
    -- Fields: Shop is an UiDocument.
    if self.Shop:TakeEvent( "buy" ) then
        Debug.Log( `Sold item {self.Shop.EventArgument}` )
    end
    ```

=== "C++"

    ```cpp
    auto TakeEvent( std::string_view name ) -> bool;
    auto GetEventArgument() -> std::string;
    ```

    ```cpp
    // Fields: Shop is an UiDocument.
    if ( Shop->TakeEvent( "buy" ) ) {
        Debug::Log( "Sold item " + Shop->GetEventArgument() );
    }
    ```

### LoadRml and SaveRml

`LoadRml` shows a document from a text that the script has put together, instead of a file. `SaveRml` writes the document that is shown to a file, so that something you began in code can be finished by hand. Changes that you made to single elements afterwards are not in it. Pictures and style sheets of a document without a file are looked for in `Assets/UI`.

=== "C#"

    ```csharp
    void LoadRml(string rml)
    bool SaveRml(string path)
    ```

    ```csharp
    // Fields: Page is an UiDocument.
    Page.LoadRml("<rml><head><title>Note</title></head><body><p id='text'>Hello</p></body></rml>");
    Page.SetText("text", "Hello again");

    if (!Page.SaveRml("Assets/UI/Note.rml"))
    {
        Debug.LogWarning("The file could not be written.");
    }
    ```

=== "Lua"

    ```lua
    UiDocument:LoadRml( rml: string )
    UiDocument:SaveRml( path: string ) -> boolean
    ```

    ```lua
    -- Fields: Page is an UiDocument.
    self.Page:LoadRml( "<rml><head><title>Note</title></head><body><p id='text'>Hello</p></body></rml>" )
    self.Page:SetText( "text", "Hello again" )

    if not self.Page:SaveRml( "Assets/UI/Note.rml" ) then
        Debug.LogWarning( "The file could not be written." )
    end
    ```

=== "C++"

    ```cpp
    auto LoadRml( std::string_view rml ) -> void;
    auto SaveRml( std::string_view path ) -> bool;
    ```

    ```cpp
    // Fields: Page is an UiDocument.
    Page->LoadRml( "<rml><head><title>Note</title></head><body><p id='text'>Hello</p></body></rml>" );
    Page->SetText( "text", "Hello again" );

    if ( !Page->SaveRml( "Assets/UI/Note.rml" ) ) {
        Debug::LogWarning( "The file could not be written." );
    }
    ```

## UiBuilder

C# has a helper that writes the markup for `LoadRml`, so that you do not have to put it together from texts and get the brackets wrong. Lua and C++ do not have it, and pass the markup itself.

`UiBuilder` is the document. `Title`, `StyleSheet` and `Style` fill its head, where the second takes a style sheet, relative to `Assets/UI`, and the third takes rules as text. `Model` declares a data model, and in it `Var` adds a value with what it starts as, and `List` adds a list. `Body` is the content, and `Build` returns the finished markup.

=== "C#"

    ```csharp
    UiBuilder Title(string title)
    UiBuilder StyleSheet(string path)
    UiBuilder Style(string rules)
    UiBuilder Model(string name, Action<UiModelBuilder> declare)
    UiBuilder Body(Action<UiElement> build)
    string Build()
    UiModelBuilder Var(string name, string value = "")
    UiModelBuilder Var(string name, double value)
    UiModelBuilder Var(string name, bool value)
    UiModelBuilder List(string name)
    ```

    ```csharp
    // Fields: Page is an UiDocument.
    private void Start()
    {
        var page = new UiBuilder()
            .Title("Shop")
            .StyleSheet("Common.rcss")
            .Style("body { color: #ffffff; }")
            .Model("shop", model => model.Var("coins", 50).Var("greeting", "Welcome").List("items"))
            .Body(body => body
                .Heading("{{greeting}}")
                .Paragraph("You have {{coins}} coins.")
                .Button("leave", "Leave"));

        Page.LoadRml(page.Build());
    }
    ```

=== "Lua"

    ```lua
    -- Fields: Page is an UiDocument.
    function Shop:Start()
        self.Page:LoadRml( [[
    <rml>
    <head>
        <title>Shop</title>
        <link type="text/rcss" href="Common.rcss"/>
        <style>body { color: #ffffff; }</style>
        <data-model name="shop">
            <var name="coins" value="50"/>
            <var name="greeting" value="Welcome"/>
            <list name="items"/>
        </data-model>
    </head>
    <body data-model="shop">
        <h1>{{greeting}}</h1>
        <p>You have {{coins}} coins.</p>
        <button id="leave">Leave</button>
    </body>
    </rml>
    ]] )
    end
    ```

=== "C++"

    ```cpp
    // Fields: Page is an UiDocument.
    auto Shop::Start() -> void {
        Page->LoadRml( R"rml(
    <rml>
    <head>
        <title>Shop</title>
        <link type="text/rcss" href="Common.rcss"/>
        <style>body { color: #ffffff; }</style>
        <data-model name="shop">
            <var name="coins" value="50"/>
            <var name="greeting" value="Welcome"/>
            <list name="items"/>
        </data-model>
    </head>
    <body data-model="shop">
        <h1>{{greeting}}</h1>
        <p>You have {{coins}} coins.</p>
        <button id="leave">Leave</button>
    </body>
    </rml>
    )rml" );
    }
    ```

### Adding elements

`UiElement` is an element that is being built. Every function that adds something returns the element it was called on, so the calls form a chain. `Heading`, `Paragraph`, `Button` and `Image` add what their names say, and `Div` adds a container whose content you build in the function you pass. `TextField`, `Slider`, `Checkbox` and `Select` add controls for a form, and `Progress` a bar that is filled from 0 to 1. `Add` adds an element with any tag, `Text` plain text, and `Rml` markup as it is. Where there is an `id`, it is the name by which the functions of `UiDocument` find the element later.

=== "C#"

    ```csharp
    UiElement Heading(string text, int level = 1, string id = "")
    UiElement Paragraph(string text, string id = "", string classes = "")
    UiElement Button(string id, string label, string classes = "")
    UiElement Image(string source, string id = "", string classes = "")
    UiElement Div(Action<UiElement> build)
    UiElement Div(string id, string classes, Action<UiElement> build)
    UiElement TextField(string id, string value = "", string placeholder = "")
    UiElement Slider(string id, double min, double max, double value, double step = 0.01)
    UiElement Checkbox(string id, bool isChecked = false)
    UiElement Select(string id, IEnumerable<(string Value, string Label)> options, string selected = "")
    UiElement Progress(string id, double value, string classes = "")
    UiElement Add(string tag, Action<UiElement>? build = null)
    UiElement Text(string text)
    UiElement Rml(string markup)
    static string Escape(string text)
    ```

    ```csharp
    // Fields: Page is an UiDocument.
    private void Start()
    {
        Page.LoadRml(new UiBuilder().Body(body => body
            .Heading("Options", 2)
            .Div("sound", "row", row => row
                .Text("Volume")
                .Slider("volume", 0, 1, 0.8)
                .Checkbox("mute"))
            .Div(row => row
                .TextField("name", "", "Your name")
                .Select("language", [("en", "English"), ("ja", "Japanese")], "en"))
            .Progress("loading", 0.4)
            .Image("Logo.png")
            .Add("hr")
            .Paragraph("Changes are saved when you leave.")
            .Rml("<p>Press <span class='key'>Esc</span> to go back.</p>")
            .Button("back", "Back")).Build());
    }
    ```

=== "Lua"

    ```lua
    -- Fields: Page is an UiDocument.
    function Options:Start()
        self.Page:LoadRml( [[
    <rml>
    <body>
        <h2>Options</h2>
        <div id="sound" class="row">
            Volume
            <input id="volume" type="range" min="0" max="1" step="0.01" value="0.8"/>
            <input id="mute" type="checkbox" value="on"/>
        </div>
        <div>
            <input id="name" type="text" placeholder="Your name"/>
            <select id="language">
                <option value="en" selected="">English</option>
                <option value="ja">Japanese</option>
            </select>
        </div>
        <progress id="loading" value="0.4"/>
        <img src="Logo.png"/>
        <button id="back">Back</button>
    </body>
    </rml>
    ]] )
    end
    ```

=== "C++"

    ```cpp
    // Fields: Page is an UiDocument.
    auto Options::Start() -> void {
        Page->LoadRml( R"rml(
    <rml>
    <body>
        <h2>Options</h2>
        <div id="sound" class="row">
            Volume
            <input id="volume" type="range" min="0" max="1" step="0.01" value="0.8"/>
            <input id="mute" type="checkbox" value="on"/>
        </div>
        <div>
            <input id="name" type="text" placeholder="Your name"/>
            <select id="language">
                <option value="en" selected="">English</option>
                <option value="ja">Japanese</option>
            </select>
        </div>
        <progress id="loading" value="0.4"/>
        <img src="Logo.png"/>
        <button id="back">Back</button>
    </body>
    </rml>
    )rml" );
    }
    ```

### Attributes and bindings

These set something on the element itself. `Id` is the name that scripts find it by, `Class` its classes with spaces between them, `Style` a few style properties, and `Attribute` any attribute at all. The others connect it to the data model: `Model` binds the element to a model, which the body already is, `For` repeats it for every record of a list, `If` shows it only while an expression is true, `ClassIf` gives it a class while an expression is true, and `OnClick` calls an event that you take with `TakeEvent`.

=== "C#"

    ```csharp
    UiElement Id(string id)
    UiElement Class(string classes)
    UiElement Style(string declarations)
    UiElement Attribute(string name, string value)
    UiElement Model(string name)
    UiElement For(string list, string item = "item")
    UiElement If(string expression)
    UiElement ClassIf(string name, string expression)
    UiElement OnClick(string call)
    ```

    ```csharp
    // Fields: Page is an UiDocument.
    private void Start()
    {
        Page.LoadRml(new UiBuilder()
            .Model("shop", model => model.Var("open", true).List("items"))
            .Body(body => body
                .Div(list => list
                    .Id("list").Class("panel wide").Style("padding: 8px;").If("open")
                    .Div(row => row
                        .For("items", "item, i").ClassIf("sold", "item.sold").OnClick("buy(i)")
                        .Attribute("title", "Click to buy")
                        .Text("{{item.name}}")))).Build());
    }
    ```

=== "Lua"

    ```lua
    -- Fields: Page is an UiDocument.
    function Shop:Start()
        self.Page:LoadRml( [[
    <rml>
    <head>
        <data-model name="shop">
            <var name="open" value="true"/>
            <list name="items"/>
        </data-model>
    </head>
    <body data-model="shop">
        <div id="list" class="panel wide" style="padding: 8px;" data-if="open">
            <div data-for="item, i : items" data-class-sold="item.sold" data-event-click="buy(i)">{{item.name}}</div>
        </div>
    </body>
    </rml>
    ]] )
    end
    ```

=== "C++"

    ```cpp
    // Fields: Page is an UiDocument.
    auto Shop::Start() -> void {
        Page->LoadRml( R"rml(
    <rml>
    <head>
        <data-model name="shop">
            <var name="open" value="true"/>
            <list name="items"/>
        </data-model>
    </head>
    <body data-model="shop">
        <div id="list" class="panel wide" style="padding: 8px;" data-if="open">
            <div data-for="item, i : items" data-class-sold="item.sold" data-event-click="buy(i)">{{item.name}}</div>
        </div>
    </body>
    </rml>
    )rml" );
    }
    ```
