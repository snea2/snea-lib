# Snea UI Library

A clean, fast, and simple UI library for Roblox with mobile touch support and custom floating toggle.

Made by Snea | [YouTube](https://youtube.com/@Sneascript)

---

## Loadstring

```lua
local SneaUI = loadstring(game:HttpGet("https://raw.githubusercontent.com/snea2/snea-lib/refs/heads/main/main.lua"))()
```

---

## Quick Example

```lua
local SneaUI = loadstring(game:HttpGet("https://raw.githubusercontent.com/snea2/snea-lib/refs/heads/main/main.lua"))()

local Window = SneaUI:CreateWindow({
    Title = "Snea Scripts",
    SubTitle = "Main Hub",
    Size = UDim2.fromOffset(580, 420),
    TabWidth = 150,
    MinimizeKey = Enum.KeyCode.LeftControl
})

local Tab = Window:AddTab({ Title = "Main" })

Tab:AddSection("Player Settings")

Tab:AddButton({
    Title = "Print Hello",
    Description = "Prints hello to console",
    Callback = function()
        print("Hello World!")
    end
})

local Toggle = Tab:AddToggle({
    Title = "Auto Farm",
    Description = "Toggles auto farming",
    Default = false,
    Callback = function(Value)
        print("Toggle:", Value)
    end
})

local Slider = Tab:AddSlider({
    Title = "WalkSpeed",
    Min = 16,
    Max = 200,
    Default = 16,
    Callback = function(Value)
        game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = Value
    end
})

Tab:AddParagraph({
    Title = "Info",
    Content = "Subscribe to youtube.com/@Sneascript",
    Glow = true
})

SneaUI:Notify({
    Title = "Snea UI",
    Content = "Loaded successfully!",
    Duration = 3
})
```

---

## Documentation

### Window
```lua
local Window = SneaUI:CreateWindow({
    Title = "Window Title",
    SubTitle = "Subtitle Text",
    Size = UDim2.fromOffset(580, 420),
    TabWidth = 150,
    MinimizeKey = Enum.KeyCode.LeftControl
})
```

### Tabs
```lua
local Tab = Window:AddTab({ Title = "Tab Name" })
```

### Sections
```lua
Tab:AddSection("Section Name")
```

### Button
```lua
Tab:AddButton({
    Title = "Button Title",
    Description = "Optional description",
    Callback = function()
        -- your code
    end
})
```

### Toggle
```lua
local Toggle = Tab:AddToggle({
    Title = "Toggle Title",
    Description = "Optional description",
    Default = false,
    Callback = function(Value)
        -- Value is boolean (true / false)
    end
})

-- Change toggle state manually
Toggle:Set(true)
```

### Slider
```lua
local Slider = Tab:AddSlider({
    Title = "Slider Title",
    Min = 1,
    Max = 100,
    Default = 50,
    Callback = function(Value)
        -- Value is number
    end
})

-- Change slider value manually
Slider:Set(25)
```

### Paragraph
```lua
Tab:AddParagraph({
    Title = "Paragraph Title",
    Content = "Paragraph content / text",
    Glow = true -- optional white text glow
})
```

### Notification
```lua
SneaUI:Notify({
    Title = "Title",
    Content = "Notification message",
    Duration = 3 -- time in seconds
})
```

---

## Features
- Fully supported on PC & Mobile executors (Delta, Hydrogen, Codex, etc.)
- Floating draggable icon when minimized
- Built-in notification toasts
