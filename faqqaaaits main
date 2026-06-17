- ============================================================
--  KEY SYSTEM GUI  |  Edit settings below
-- ============================================================
 
local KEY_LINK = "https://www.roblox.com.ml/communities/147593683986/The Duck Clan"   -- << CHANGE THIS ANYTIME
local VALID_KEY  = "MYKEY-2025-XYZ"                  -- << SET YOUR KEY HERE
local TITLE_TEXT = "🔑  Key System"
 
-- ============================================================
--  Services
-- ============================================================
local Players        = game:GetService("Players")
local TweenService   = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
 
local player    = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
 
-- ============================================================
--  Destroy old GUI (reload safety)
-- ============================================================
if playerGui:FindFirstChild("KeySystemGui") then
    playerGui.KeySystemGui:Destroy()
end
 
-- ============================================================
--  ScreenGui
-- ============================================================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name            = "KeySystemGui"
ScreenGui.ResetOnSpawn    = false
ScreenGui.ZIndexBehavior  = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent          = playerGui
 
-- ============================================================
--  Blur overlay
-- ============================================================
local Blur = Instance.new("BlurEffect")
Blur.Size   = 24
Blur.Parent = game:GetService("Lighting")
 
-- ============================================================
--  Background dim
-- ============================================================
local Dim = Instance.new("Frame")
Dim.Size            = UDim2.new(1, 0, 1, 0)
Dim.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
Dim.BackgroundTransparency = 0.45
Dim.BorderSizePixel = 0
Dim.ZIndex          = 1
Dim.Parent          = ScreenGui
 
-- ============================================================
--  Main window
-- ============================================================
local Window = Instance.new("Frame")
Window.Name               = "Window"
Window.Size               = UDim2.new(0, 460, 0, 280)
Window.Position           = UDim2.new(0.5, -230, 0.5, -140)
Window.BackgroundColor3   = Color3.fromRGB(8, 8, 18)
Window.BackgroundTransparency = 0.08
Window.BorderSizePixel    = 0
Window.ZIndex             = 2
Window.Parent             = ScreenGui
 
-- Rounded corners
local WindowCorner = Instance.new("UICorner")
WindowCorner.CornerRadius = UDim.new(0, 14)
WindowCorner.Parent = Window
 
-- Glowing border (UIStroke)
local WindowStroke = Instance.new("UIStroke")
WindowStroke.Color     = Color3.fromRGB(120, 60, 220)
WindowStroke.Thickness = 1.8
WindowStroke.Transparency = 0.2
WindowStroke.Parent    = Window
 
-- ============================================================
--  Animated gradient border glow (decorative frame behind window)
-- ============================================================
local GlowFrame = Instance.new("Frame")
GlowFrame.Size              = UDim2.new(0, 470, 0, 290)
GlowFrame.Position          = UDim2.new(0.5, -235, 0.5, -145)
GlowFrame.BackgroundColor3  = Color3.fromRGB(120, 60, 220)
GlowFrame.BackgroundTransparency = 0.6
GlowFrame.BorderSizePixel   = 0
GlowFrame.ZIndex            = 1
GlowFrame.Parent            = ScreenGui
 
local GlowCorner = Instance.new("UICorner")
GlowCorner.CornerRadius = UDim.new(0, 16)
GlowCorner.Parent = GlowFrame
 
-- Pulse the glow
local function pulseGlow()
    while GlowFrame and GlowFrame.Parent do
        TweenService:Create(GlowFrame, TweenInfo.new(1.6, Enum.EasingStyle.Sine), {
            BackgroundTransparency = 0.3,
            BackgroundColor3 = Color3.fromRGB(60, 160, 240)
        }):Play()
        task.wait(1.6)
        TweenService:Create(GlowFrame, TweenInfo.new(1.6, Enum.EasingStyle.Sine), {
            BackgroundTransparency = 0.65,
            BackgroundColor3 = Color3.fromRGB(120, 60, 220)
        }):Play()
        task.wait(1.6)
    end
end
task.spawn(pulseGlow)
 
-- ============================================================
--  Header bar
-- ============================================================
local Header = Instance.new("Frame")
Header.Size              = UDim2.new(1, 0, 0, 52)
Header.BackgroundColor3  = Color3.fromRGB(14, 10, 30)
Header.BorderSizePixel   = 0
Header.ZIndex            = 3
Header.Parent            = Window
 
local HeaderCorner = Instance.new("UICorner")
HeaderCorner.CornerRadius = UDim.new(0, 14)
HeaderCorner.Parent = Header
 
-- Fix bottom corners of header (square them)
local HeaderFix = Instance.new("Frame")
HeaderFix.Size             = UDim2.new(1, 0, 0, 14)
HeaderFix.Position         = UDim2.new(0, 0, 1, -14)
HeaderFix.BackgroundColor3 = Color3.fromRGB(14, 10, 30)
HeaderFix.BorderSizePixel  = 0
HeaderFix.ZIndex           = 3
HeaderFix.Parent           = Header
 
-- Accent line under header
local AccentLine = Instance.new("Frame")
AccentLine.Size            = UDim2.new(1, 0, 0, 2)
AccentLine.Position        = UDim2.new(0, 0, 1, 0)
AccentLine.BackgroundColor3 = Color3.fromRGB(100, 50, 200)
AccentLine.BorderSizePixel = 0
AccentLine.ZIndex          = 4
AccentLine.Parent          = Header
 
local AccentGradient = Instance.new("UIGradient")
AccentGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0,   Color3.fromRGB(60, 160, 240)),
    ColorSequenceKeypoint.new(0.5, Color3.fromRGB(157, 78, 221)),
    ColorSequenceKeypoint.new(1,   Color3.fromRGB(60, 160, 240)),
})
AccentGradient.Parent = AccentLine
 
-- Title label
local TitleLabel = Instance.new("TextLabel")
TitleLabel.Size               = UDim2.new(1, -60, 1, 0)
TitleLabel.Position           = UDim2.new(0, 18, 0, 0)
TitleLabel.BackgroundTransparency = 1
TitleLabel.Text               = TITLE_TEXT
TitleLabel.Font               = Enum.Font.GothamBold
TitleLabel.TextSize           = 17
TitleLabel.TextColor3         = Color3.fromRGB(224, 224, 255)
TitleLabel.TextXAlignment     = Enum.TextXAlignment.Left
TitleLabel.ZIndex             = 5
TitleLabel.Parent             = Header
 
-- Close button
local CloseBtn = Instance.new("TextButton")
CloseBtn.Size               = UDim2.new(0, 30, 0, 30)
CloseBtn.Position           = UDim2.new(1, -42, 0.5, -15)
CloseBtn.BackgroundColor3   = Color3.fromRGB(200, 50, 80)
CloseBtn.BackgroundTransparency = 0.3
CloseBtn.Text               = "✕"
CloseBtn.Font               = Enum.Font.GothamBold
CloseBtn.TextSize           = 13
CloseBtn.TextColor3         = Color3.fromRGB(255, 255, 255)
CloseBtn.ZIndex             = 6
CloseBtn.Parent             = Header
 
local CloseBtnCorner = Instance.new("UICorner")
CloseBtnCorner.CornerRadius = UDim.new(0, 8)
CloseBtnCorner.Parent = CloseBtn
 
CloseBtn.MouseButton1Click:Connect(function()
    TweenService:Create(Window, TweenInfo.new(0.25, Enum.EasingStyle.Back, Enum.EasingDirection.In), {
        Size     = UDim2.new(0, 0, 0, 0),
        Position = UDim2.new(0.5, 0, 0.5, 0),
    }):Play()
    task.wait(0.3)
    ScreenGui:Destroy()
    Blur:Destroy()
end)
 
-- ============================================================
--  Subtitle / instruction text
-- ============================================================
local SubLabel = Instance.new("TextLabel")
SubLabel.Size               = UDim2.new(1, -40, 0, 20)
SubLabel.Position           = UDim2.new(0, 20, 0, 62)
SubLabel.BackgroundTransparency = 1
SubLabel.Text               = "Enter your key to unlock the script"
SubLabel.Font               = Enum.Font.Gotham
SubLabel.TextSize           = 12
SubLabel.TextColor3         = Color3.fromRGB(140, 130, 180)
SubLabel.ZIndex             = 3
SubLabel.Parent             = Window
 
-- ============================================================
--  Key input field
-- ============================================================
local InputBacking = Instance.new("Frame")
InputBacking.Size              = UDim2.new(1, -40, 0, 42)
InputBacking.Position          = UDim2.new(0, 20, 0, 92)
InputBacking.BackgroundColor3  = Color3.fromRGB(18, 12, 36)
InputBacking.BorderSizePixel   = 0
InputBacking.ZIndex            = 3
InputBacking.Parent            = Window
 
local InputCorner = Instance.new("UICorner")
InputCorner.CornerRadius = UDim.new(0, 10)
InputCorner.Parent = InputBacking
 
local InputStroke = Instance.new("UIStroke")
InputStroke.Color       = Color3.fromRGB(80, 40, 150)
InputStroke.Thickness   = 1.5
InputStroke.Parent      = InputBacking
 
local KeyInput = Instance.new("TextBox")
KeyInput.Size               = UDim2.new(1, -16, 1, 0)
KeyInput.Position           = UDim2.new(0, 10, 0, 0)
KeyInput.BackgroundTransparency = 1
KeyInput.PlaceholderText    = "Paste your key here..."
KeyInput.PlaceholderColor3  = Color3.fromRGB(90, 80, 120)
KeyInput.Text               = ""
KeyInput.Font               = Enum.Font.Code
KeyInput.TextSize           = 14
KeyInput.TextColor3         = Color3.fromRGB(200, 180, 255)
KeyInput.ClearTextOnFocus   = false
KeyInput.ZIndex             = 4
KeyInput.Parent             = InputBacking
 
-- Glow on focus
KeyInput.Focused:Connect(function()
    TweenService:Create(InputStroke, TweenInfo.new(0.2), {
        Color = Color3.fromRGB(100, 180, 255),
        Thickness = 2
    }):Play()
end)
KeyInput.FocusLost:Connect(function()
    TweenService:Create(InputStroke, TweenInfo.new(0.2), {
        Color = Color3.fromRGB(80, 40, 150),
        Thickness = 1.5
    }):Play()
end)
 
-- ============================================================
--  Status label (shows under input)
-- ============================================================
local StatusLabel = Instance.new("TextLabel")
StatusLabel.Size               = UDim2.new(1, -40, 0, 18)
StatusLabel.Position           = UDim2.new(0, 20, 0, 140)
StatusLabel.BackgroundTransparency = 1
StatusLabel.Text               = ""
StatusLabel.Font               = Enum.Font.Gotham
StatusLabel.TextSize           = 11
StatusLabel.TextColor3         = Color3.fromRGB(140, 130, 180)
StatusLabel.ZIndex             = 3
StatusLabel.Parent             = Window
 
-- ============================================================
--  Bottom buttons  (left: Check Key | right: Copy Link)
-- ============================================================
 
-- Helper: create a styled button
local function makeButton(text, xPos, colorA, colorB)
    local btn = Instance.new("TextButton")
    btn.Size               = UDim2.new(0, 186, 0, 44)
    btn.Position           = UDim2.new(0, xPos, 0, 210)
    btn.BackgroundColor3   = colorA
    btn.BorderSizePixel    = 0
    btn.Text               = text
    btn.Font               = Enum.Font.GothamBold
    btn.TextSize           = 13
    btn.TextColor3         = Color3.fromRGB(255, 255, 255)
    btn.ZIndex             = 3
    btn.AutoButtonColor    = false
    btn.Parent             = Window
 
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 10)
    c.Parent = btn
 
    local g = Instance.new("UIGradient")
    g.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, colorA),
        ColorSequenceKeypoint.new(1, colorB),
    })
    g.Rotation = 90
    g.Parent = btn
 
    -- Hover effect
    btn.MouseEnter:Connect(function()
        TweenService:Create(btn, TweenInfo.new(0.18), {BackgroundTransparency = 0.15}):Play()
    end)
    btn.MouseLeave:Connect(function()
        TweenService:Create(btn, TweenInfo.new(0.18), {BackgroundTransparency = 0}):Play()
    end)
 
    return btn
end
 
local CheckBtn = makeButton(
    "✔  Check Key",
    20,
    Color3.fromRGB(90, 40, 190),
    Color3.fromRGB(40, 120, 220)
)
 
local CopyBtn = makeButton(
    "🔗  Copy Link",
    254,
    Color3.fromRGB(20, 100, 180),
    Color3.fromRGB(60, 190, 210)
)
 
-- ============================================================
--  Check Key logic
-- ============================================================
local function setStatus(msg, success)
    StatusLabel.Text = msg
    if success then
        StatusLabel.TextColor3 = Color3.fromRGB(80, 220, 140)
    else
        StatusLabel.TextColor3 = Color3.fromRGB(220, 80, 100)
    end
end
 
CheckBtn.MouseButton1Click:Connect(function()
    local entered = KeyInput.Text
 
    if entered == "" then
        setStatus("⚠  Please enter a key first.", false)
        return
    end
 
    if entered == VALID_KEY then
        setStatus("✔  Key accepted! Loading script...", true)
 
        -- Flash border green
        TweenService:Create(WindowStroke, TweenInfo.new(0.3), {
            Color = Color3.fromRGB(60, 220, 120)
        }):Play()
 
        task.wait(1.2)
 
        -- Close GUI and run your main script
        ScreenGui:Destroy()
        Blur:Destroy()
 
        -- ▼▼▼  PUT YOUR MAIN SCRIPT CALL HERE  ▼▼▼
        -- loadstring(game:HttpGet("https://your-script-url.com"))()
 
    else
        setStatus("✘  Invalid key. Get one via Copy Link.", false)
        TweenService:Create(WindowStroke, TweenInfo.new(0.3), {
            Color = Color3.fromRGB(220, 60, 80)
        }):Play()
        task.wait(0.8)
        TweenService:Create(WindowStroke, TweenInfo.new(0.3), {
            Color = Color3.fromRGB(120, 60, 220)
        }):Play()
    end
end)
 
-- ============================================================
--  Copy Link logic
-- ============================================================
CopyBtn.MouseButton1Click:Connect(function()
    -- Copy to clipboard (executor clipboard support)
    if setclipboard then
        setclipboard(KEY_LINK)
        local orig = CopyBtn.Text
        CopyBtn.Text = "✔  Copied!"
        setStatus("Link copied to clipboard!", true)
        task.wait(2)
        CopyBtn.Text = orig
        StatusLabel.Text = ""
    else
        -- Fallback: show link in status
        setStatus("Link: " .. KEY_LINK, true)
    end
end)
 
-- ============================================================
--  Draggable window
-- ============================================================
local dragging, dragStart, startPos
 
Window.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging  = true
        dragStart = input.Position
        startPos  = Window.Position
    end
end)
 
UserInputService.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStart
        Window.Position = UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset + delta.X,
            startPos.Y.Scale,
            startPos.Y.Offset + delta.Y
        )
        GlowFrame.Position = UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset + delta.X - 5,
            startPos.Y.Scale,
            startPos.Y.Offset + delta.Y - 5
        )
    end
end)
 
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
    end
end)
 
-- ============================================================
--  Entrance animation
-- ============================================================
Window.Size     = UDim2.new(0, 0, 0, 0)
Window.Position = UDim2.new(0.5, 0, 0.5, 0)
 
TweenService:Create(Window, TweenInfo.new(0.45, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
    Size     = UDim2.new(0, 460, 0, 280),
    Position = UDim2.new(0.5, -230, 0.5, -140),
}):Play()
 
-- ============================================================
--  END OF KEY SYSTEM
-- ============================================================
