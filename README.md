

local TweenService = game:GetService("TweenService")
local Players = game:GetService("Players")
local HttpService = game:GetService("HttpService")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Script Links (Add your scripts here)
local scripts = {
    {Text = "Script 1", ScriptLink = "https://pastebin.com/raw/example1"},
    {Text = "Script 2", ScriptLink = "https://pastebin.com/raw/example2"},
    {Text = "Script 3", ScriptLink = "https://pastebin.com/raw/example3"},
    {Text = "Script 4", ScriptLink = "https://pastebin.com/raw/example4"},
    {Text = "Script 5", ScriptLink = "https://pastebin.com/raw/example5"},
    {Text = "Script 6", ScriptLink = "https://pastebin.com/raw/example6"},
    {Text = "Script 7", ScriptLink = "https://pastebin.com/raw/example7"},
    {Text = "Script 8", ScriptLink = "https://pastebin.com/raw/example8"},
    {Text = "Script 9", ScriptLink = "https://pastebin.com/raw/example9"},
    {Text = "Script 10", ScriptLink = "https://pastebin.com/raw/example10"},
    {Text = "Script 11", ScriptLink = "https://pastebin.com/raw/example11"},
    {Text = "Script 12", ScriptLink = "https://pastebin.com/raw/example12"},
    {Text = "Script 13", ScriptLink = "https://pastebin.com/raw/example13"},
    {Text = "Script 14", ScriptLink = "https://pastebin.com/raw/example14"},
    {Text = "Script 15", ScriptLink = "https://pastebin.com/raw/example15"},
    {Text = "Script 16", ScriptLink = "https://pastebin.com/raw/example16"},
    {Text = "Script 17", ScriptLink = "https://pastebin.com/raw/example17"},
    {Text = "Script 18", ScriptLink = "https://pastebin.com/raw/example18"},
    {Text = "Script 19", ScriptLink = "https://pastebin.com/raw/example19"},
    {Text = "Script 20", ScriptLink = "https://pastebin.com/raw/example20"},
    {Text = "Script 21", ScriptLink = "https://pastebin.com/raw/example21"},
    {Text = "Script 22", ScriptLink = "https://pastebin.com/raw/example22"},
    {Text = "Script 23", ScriptLink = "https://pastebin.com/raw/example23"},
    {Text = "Script 24", ScriptLink = "https://pastebin.com/raw/example24"},
    {Text = "Script 25", ScriptLink = "https://pastebin.com/raw/example25"},
    {Text = "Script 26", ScriptLink = "https://pastebin.com/raw/example26"},
    {Text = "Script 27", ScriptLink = "https://pastebin.com/raw/example27"},
    {Text = "Script 28", ScriptLink = "https://pastebin.com/raw/example28"},
    {Text = "Script 29", ScriptLink = "https://pastebin.com/raw/example29"},
    {Text = "Script 30", ScriptLink = "https://pastebin.com/raw/example30"}
}

-- Create ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "MessiHub"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.Parent = playerGui

-- Toggle Button (Lightning Bolt) - Top Right Corner
local toggleBtn = Instance.new("TextButton")
toggleBtn.Name = "ToggleButton"
toggleBtn.Size = UDim2.new(0, 60, 0, 60)
toggleBtn.Position = UDim2.new(1, -65, 0, -10)
toggleBtn.BackgroundColor3 = Color3.fromRGB(40, 50, 70)
toggleBtn.BorderSizePixel = 0
toggleBtn.Text = "⚡"
toggleBtn.Font = Enum.Font.GothamBold
toggleBtn.TextSize = 35
toggleBtn.TextColor3 = Color3.fromRGB(230, 230, 240)
toggleBtn.ZIndex = 10
toggleBtn.Parent = screenGui

local toggleCorner = Instance.new("UICorner")
toggleCorner.CornerRadius = UDim.new(0, 15)
toggleCorner.Parent = toggleBtn

local toggleStroke = Instance.new("UIStroke")
toggleStroke.Color = Color3.fromRGB(192, 192, 192)
toggleStroke.Thickness = 4
toggleStroke.Transparency = 0.3
toggleStroke.Parent = toggleBtn

-- Background Text (MESSI watermark)
local bgText = Instance.new("TextLabel")
bgText.Name = "BackgroundText"
bgText.Size = UDim2.new(1, 0, 1, 0)
bgText.Position = UDim2.new(0, 0, 0, 0)
bgText.BackgroundTransparency = 1
bgText.Text = "MESSI"
bgText.Font = Enum.Font.GothamBold
bgText.TextSize = 200
bgText.TextColor3 = Color3.fromRGB(255, 255, 255)
bgText.TextTransparency = 0.97
bgText.TextStrokeTransparency = 0.95
bgText.ZIndex = 1
bgText.Parent = screenGui

-- Main Hub Container (Trapezoid shape - narrower at bottom)
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 600, 0, 400)
mainFrame.Position = UDim2.new(0.5, -300, 0.5, -200)
mainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
mainFrame.BorderSizePixel = 0
mainFrame.ZIndex = 2
mainFrame.Visible = true
mainFrame.ClipsDescendants = true
mainFrame.Parent = screenGui

-- Shape overlay to make it narrower at bottom
local shapeOverlay = Instance.new("Frame")
shapeOverlay.Name = "ShapeOverlay"
shapeOverlay.Size = UDim2.new(1, 0, 1, 0)
shapeOverlay.Position = UDim2.new(0, 0, 0, 0)
shapeOverlay.BackgroundTransparency = 1
shapeOverlay.ZIndex = 1
shapeOverlay.Parent = mainFrame

-- Left bottom triangle
local leftTriangle = Instance.new("Frame")
leftTriangle.Size = UDim2.new(0, 50, 0, 50)
leftTriangle.Position = UDim2.new(0, -25, 1, -50)
leftTriangle.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
leftTriangle.BorderSizePixel = 0
leftTriangle.Rotation = 45
leftTriangle.ZIndex = 10
leftTriangle.Parent = shapeOverlay

-- Right bottom triangle
local rightTriangle = Instance.new("Frame")
rightTriangle.Size = UDim2.new(0, 50, 0, 50)
rightTriangle.Position = UDim2.new(1, -25, 1, -50)
rightTriangle.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
rightTriangle.BorderSizePixel = 0
rightTriangle.Rotation = 45
rightTriangle.ZIndex = 10
rightTriangle.Parent = shapeOverlay

-- Add UICorner to main frame
local mainCorner = Instance.new("UICorner")
mainCorner.CornerRadius = UDim.new(0, 20)
mainCorner.Parent = mainFrame

-- Glowing Border Effect
local glowBorder = Instance.new("UIStroke")
glowBorder.Color = Color3.fromRGB(255, 255, 255)
glowBorder.Thickness = 4
glowBorder.Transparency = 0.6
glowBorder.Parent = mainFrame

-- Header Frame
local header = Instance.new("Frame")
header.Name = "Header"
header.Size = UDim2.new(1, -40, 0, 70)
header.Position = UDim2.new(0, 20, 0, 10)
header.BackgroundTransparency = 1
header.ZIndex = 3
header.Parent = mainFrame

-- Left Sword
local leftSword = Instance.new("TextLabel")
leftSword.Size = UDim2.new(0, 45, 0, 45)
leftSword.Position = UDim2.new(0, 5, 0.5, -22)
leftSword.BackgroundTransparency = 1
leftSword.Text = "🗡️"
leftSword.Font = Enum.Font.GothamBold
leftSword.TextSize = 35
leftSword.ZIndex = 4
leftSword.Parent = header

-- Title
local title = Instance.new("TextLabel")
title.Size = UDim2.new(0, 350, 0, 60)
title.Position = UDim2.new(0.5, -175, 0.5, -30)
title.BackgroundTransparency = 1
title.Text = "MESSI"
title.Font = Enum.Font.GothamBold
title.TextSize = 48
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.TextStrokeTransparency = 0.3
title.TextStrokeColor3 = Color3.fromRGB(255, 255, 255)
title.ZIndex = 4
title.Parent = header

-- Right Sword
local rightSword = Instance.new("TextLabel")
rightSword.Size = UDim2.new(0, 45, 0, 45)
rightSword.Position = UDim2.new(1, -50, 0.5, -22)
rightSword.BackgroundTransparency = 1
rightSword.Text = "🗡️"
rightSword.Font = Enum.Font.GothamBold
rightSword.TextSize = 35
rightSword.ZIndex = 4
rightSword.Parent = header

-- Header Divider
local divider = Instance.new("Frame")
divider.Size = UDim2.new(1, -40, 0, 3)
divider.Position = UDim2.new(0, 20, 0, 85)
divider.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
divider.BackgroundTransparency = 0.8
divider.BorderSizePixel = 0
divider.ZIndex = 3
divider.Parent = mainFrame

-- Scrolling Frame for Slots
local scrollFrame = Instance.new("ScrollingFrame")
scrollFrame.Name = "ScrollFrame"
scrollFrame.Size = UDim2.new(1, -40, 1, -140)
scrollFrame.Position = UDim2.new(0, 20, 0, 100)
scrollFrame.BackgroundTransparency = 1
scrollFrame.BorderSizePixel = 0
scrollFrame.ScrollBarThickness = 8
scrollFrame.ScrollBarImageColor3 = Color3.fromRGB(255, 255, 255)
scrollFrame.ScrollBarImageTransparency = 0.5
scrollFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
scrollFrame.ZIndex = 3
scrollFrame.Parent = mainFrame

-- Grid Layout for Slots
local gridLayout = Instance.new("UIGridLayout")
gridLayout.CellSize = UDim2.new(0, 175, 0, 40)
gridLayout.CellPadding = UDim2.new(0, 8, 0, 8)
gridLayout.SortOrder = Enum.SortOrder.LayoutOrder
gridLayout.Parent = scrollFrame

-- Function to execute script from URL
local function executeScript(scriptLink)
    local success, result = pcall(function()
        local scriptCode = game:HttpGet(scriptLink)
        loadstring(scriptCode)()
    end)
    
    if success then
        print("Script executed successfully!")
    else
        warn("Failed to execute script: " .. tostring(result))
    end
end

-- Create 30 Slots with Script Links
for i = 1, 30 do
    local scriptData = scripts[i]
    
    local slotFrame = Instance.new("Frame")
    slotFrame.Name = "Slot" .. i
    slotFrame.BackgroundColor3 = Color3.fromRGB(45, 45, 65)
    slotFrame.BorderSizePixel = 0
    slotFrame.ZIndex = 4
    slotFrame.LayoutOrder = i
    slotFrame.Parent = scrollFrame
    
    local slotCorner = Instance.new("UICorner")
    slotCorner.CornerRadius = UDim.new(0, 10)
    slotCorner.Parent = slotFrame
    
    local slotStroke = Instance.new("UIStroke")
    slotStroke.Color = Color3.fromRGB(255, 255, 255)
    slotStroke.Thickness = 2
    slotStroke.Transparency = 0.7
    slotStroke.Parent = slotFrame
    
    -- Slot Number Label
    local slotNumber = Instance.new("TextLabel")
    slotNumber.Size = UDim2.new(0, 50, 1, 0)
    slotNumber.Position = UDim2.new(0, 0, 0, 0)
    slotNumber.BackgroundTransparency = 1
    slotNumber.Text = "#" .. i
    slotNumber.Font = Enum.Font.GothamBold
    slotNumber.TextSize = 16
    slotNumber.TextColor3 = Color3.fromRGB(135, 206, 250)
    slotNumber.TextXAlignment = Enum.TextXAlignment.Center
    slotNumber.ZIndex = 5
    slotNumber.Parent = slotFrame
    
    -- Slot Text Label (Script Name)
    local slotText = Instance.new("TextLabel")
    slotText.Name = "SlotText"
    slotText.Size = UDim2.new(1, -55, 1, 0)
    slotText.Position = UDim2.new(0, 50, 0, 0)
    slotText.BackgroundTransparency = 1
    slotText.Text = scriptData.Text
    slotText.Font = Enum.Font.Gotham
    slotText.TextSize = 14
    slotText.TextColor3 = Color3.fromRGB(200, 200, 200)
    slotText.TextXAlignment = Enum.TextXAlignment.Left
    slotText.ZIndex = 5
    slotText.Parent = slotFrame
    
    -- Slot Button (Clickable)
    local slotBtn = Instance.new("TextButton")
    slotBtn.Size = UDim2.new(1, 0, 1, 0)
    slotBtn.Position = UDim2.new(0, 0, 0, 0)
    slotBtn.BackgroundTransparency = 1
    slotBtn.Text = ""
    slotBtn.ZIndex = 6
    slotBtn.Parent = slotFrame
    
    -- Slot Click Effect - Execute Script
    slotBtn.MouseButton1Click:Connect(function()
        print("Executing: " .. scriptData.Text)
        local slotTextLabel = slotFrame:FindFirstChild("SlotText")
        slotFrame.BackgroundColor3 = Color3.fromRGB(50, 200, 50)
        if slotTextLabel then
            slotTextLabel.Text = "Loading..."
        end
        
        executeScript(scriptData.ScriptLink)
        
        wait(0.5)
        if slotTextLabel then
            slotTextLabel.Text = scriptData.Text
        end
        slotFrame.BackgroundColor3 = Color3.fromRGB(45, 45, 65)
    end)
    
    -- Hover Effect
    slotBtn.MouseEnter:Connect(function()
        TweenService:Create(slotFrame, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(65, 65, 95)}):Play()
        TweenService:Create(slotStroke, TweenInfo.new(0.2), {Transparency = 0.4}):Play()
    end)
    
    slotBtn.MouseLeave:Connect(function()
        TweenService:Create(slotFrame, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(45, 45, 65)}):Play()
        TweenService:Create(slotStroke, TweenInfo.new(0.2), {Transparency = 0.7}):Play()
    end)
end

-- Update Canvas Size
local contentSize = gridLayout.AbsoluteContentSize
scrollFrame.CanvasSize = UDim2.new(0, 0, 0, contentSize.Y + 20)

gridLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    scrollFrame.CanvasSize = UDim2.new(0, 0, 0, gridLayout.AbsoluteContentSize.Y + 20)
end)

-- Version Label
local version = Instance.new("TextLabel")
version.Size = UDim2.new(1, 0, 0, 25)
version.Position = UDim2.new(0, 0, 1, -30)
version.BackgroundTransparency = 1
version.Text = "VERSION 1.0 | PREMIUM | 30 SCRIPTS"
version.Font = Enum.Font.Gotham
version.TextSize = 11
version.TextColor3 = Color3.fromRGB(255, 255, 255)
version.TextTransparency = 0.5
version.ZIndex = 4
version.Parent = mainFrame

-- Close Button
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 30, 0, 30)
closeBtn.Position = UDim2.new(1, -40, 0, 8)
closeBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
closeBtn.Text = "X"
closeBtn.Font = Enum.Font.GothamBold
closeBtn.TextSize = 16
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
closeBtn.ZIndex = 5
closeBtn.Parent = mainFrame

local closeBtnCorner = Instance.new("UICorner")
closeBtnCorner.CornerRadius = UDim.new(0, 8)
closeBtnCorner.Parent = closeBtn

closeBtn.MouseButton1Click:Connect(function()
    mainFrame.Visible = false
    bgText.Visible = false
end)

-- Toggle Button Functionality
local isOpen = true

toggleBtn.MouseButton1Click:Connect(function()
    isOpen = not isOpen
    
    if isOpen then
        mainFrame.Visible = true
        bgText.Visible = true
        mainFrame.Size = UDim2.new(0, 0, 0, 0)
        TweenService:Create(mainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
            Size = UDim2.new(0, 600, 0, 400)
        }):Play()
    else
        TweenService:Create(mainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.In), {
            Size = UDim2.new(0, 0, 0, 0)
        }):Play()
        
        wait(0.3)
        mainFrame.Visible = false
        bgText.Visible = false
    end
    
    toggleBtn.Size = UDim2.new(0, 55, 0, 55)
    wait(0.1)
    toggleBtn.Size = UDim2.new(0, 60, 0, 60)
end)

-- Toggle button hover effect
toggleBtn.MouseEnter:Connect(function()
    TweenService:Create(toggleStroke, TweenInfo.new(0.2), {Transparency = 0.1}):Play()
    TweenService:Create(toggleBtn, TweenInfo.new(0.2), {Size = UDim2.new(0, 65, 0, 65)}):Play()
end)

toggleBtn.MouseLeave:Connect(function()
    TweenService:Create(toggleStroke, TweenInfo.new(0.2), {Transparency = 0.3}):Play()
    TweenService:Create(toggleBtn, TweenInfo.new(0.2), {Size = UDim2.new(0, 60, 0, 60)}):Play()
end)

-- Draggable Main Frame
local dragging = false
local dragInput, mousePos, framePos

mainFrame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        mousePos = input.Position
        framePos = mainFrame.Position
        
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

mainFrame.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)

game:GetService("UserInputService").InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - mousePos
        mainFrame.Position = UDim2.new(
            framePos.X.Scale,
            framePos.X.Offset + delta.X,
            framePos.Y.Scale,
            framePos.Y.Offset + delta.Y
        )
    end
end)

-- Draggable Toggle Button - REMOVED (Now stays in corner)

-- Animations
spawn(function()
    while wait() do
        TweenService:Create(glowBorder, TweenInfo.new(2, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Transparency = 0.3}):Play()
        wait(2)
        TweenService:Create(glowBorder, TweenInfo.new(2, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Transparency = 0.6}):Play()
        wait(2)
    end
end)

-- Toggle Glow Animation
spawn(function()
    while wait() do
        TweenService:Create(toggleStroke, TweenInfo.new(2, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Transparency = 0.1}):Play()
        wait(2)
        TweenService:Create(toggleStroke, TweenInfo.new(2, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Transparency = 0.3}):Play()
        wait(2)
    end
end)

spawn(function()
    while wait() do
        TweenService:Create(bgText, TweenInfo.new(3, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Position = UDim2.new(0, 0, 0, -30)}):Play()
        wait(3)
        TweenService:Create(bgText, TweenInfo.new(3, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {Position = UDim2.new(0, 0, 0, 0)}):Play()
        wait(3)
    end
end)

spawn(function()
    while wait() do
        TweenService:Create(title, TweenInfo.new(2, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {TextStrokeTransparency = 0}):Play()
        wait(2)
        TweenService:Create(title, TweenInfo.new(2, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {TextStrokeTransparency = 0.3}):Play()
        wait(2)
    end
end)
