-- ============================================================
-- LUAX SEMI STEAL HUB
-- ============================================================

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local ProximityPromptService = game:GetService("ProximityPromptService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- CONFIG
local CONFIG = {
    ENABLED = false,
    SAVED_POSITION = nil,
    GUI_COLLAPSED = false
}

-- Hardcoded target positions
local targetPositions = {
    Vector3.new(-481.88, -3.79, 138.02),
    Vector3.new(-481.75, -3.79, 89.18),
    Vector3.new(-481.82, -3.79, 30.95),
    Vector3.new(-481.75, -3.79, -17.79)
    -- add more if needed
}

-- COLORS
local COLORS = {
    Accent = Color3.fromRGB(255,0,0),
    Background = Color3.fromRGB(20,20,20),
    Text = Color3.fromRGB(255,255,255),
    Success = Color3.fromRGB(0,255,0)
}

-- ============================================================
-- GUI
-- ============================================================

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "LUAXSemiStealGUI"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 250, 0, 180)
frame.Position = UDim2.new(0.5,-125,0.5,-90)
frame.BackgroundColor3 = COLORS.Background
frame.BorderSizePixel = 0
frame.Parent = screenGui

local frameCorner = Instance.new("UICorner")
frameCorner.CornerRadius = UDim.new(0, 15)
frameCorner.Parent = frame

-- Title Bar
local titleBar = Instance.new("Frame")
titleBar.Size = UDim2.new(1,0,0,45)
titleBar.BackgroundColor3 = COLORS.Accent
titleBar.BorderSizePixel = 0
titleBar.Parent = frame

local titleCorner = Instance.new("UICorner")
titleCorner.CornerRadius = UDim.new(0,18)
titleCorner.Parent = titleBar

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1,-45,1,0)
titleLabel.Position = UDim2.new(0,10,0,0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "LUAX SEMI STEAL"
titleLabel.TextColor3 = COLORS.Text
titleLabel.TextScaled = true
titleLabel.Font = Enum.Font.GothamBold
titleLabel.Parent = titleBar

local toggleButton = Instance.new("TextButton")
toggleButton.Size = UDim2.new(0,35,0,35)
toggleButton.Position = UDim2.new(1,-40,0,5)
toggleButton.BackgroundColor3 = Color3.fromRGB(200,0,0)
toggleButton.Text = "-"
toggleButton.TextColor3 = Color3.fromRGB(255,255,255)
toggleButton.TextScaled = true
toggleButton.Font = Enum.Font.GothamBold
toggleButton.Parent = titleBar

local toggleCorner = Instance.new("UICorner")
toggleCorner.CornerRadius = UDim.new(0,10)
toggleCorner.Parent = toggleButton

-- Content Frame
local content = Instance.new("Frame")
content.Size = UDim2.new(1,-20,1,-55)
content.Position = UDim2.new(0,10,0,45)
content.BackgroundColor3 = COLORS.Background
content.BorderSizePixel = 0
content.Parent = frame

local contentCorner = Instance.new("UICorner")
contentCorner.CornerRadius = UDim.new(0,15)
contentCorner.Parent = content

-- SEMI STEAL Toggle
local semiToggle = Instance.new("TextButton")
semiToggle.Size = UDim2.new(1,0,0,40)
semiToggle.Position = UDim2.new(0,0,0,10)
semiToggle.BackgroundColor3 = CONFIG.ENABLED and COLORS.Success or COLORS.Accent
semiToggle.Text = CONFIG.ENABLED and "SEMI STEAL: ON" or "SEMI STEAL: OFF"
semiToggle.TextColor3 = CONFIG.ENABLED and Color3.fromRGB(0,100,0) or COLORS.Text
semiToggle.TextScaled = true
semiToggle.Font = Enum.Font.GothamBold
semiToggle.Parent = content

local semiCorner = Instance.new("UICorner")
semiCorner.CornerRadius = UDim.new(0,12)
semiCorner.Parent = semiToggle

semiToggle.MouseButton1Click:Connect(function()
    CONFIG.ENABLED = not CONFIG.ENABLED
    semiToggle.BackgroundColor3 = CONFIG.ENABLED and COLORS.Success or COLORS.Accent
    semiToggle.Text = CONFIG.ENABLED and "SEMI STEAL: ON" or "SEMI STEAL: OFF"
    semiToggle.TextColor3 = CONFIG.ENABLED and Color3.fromRGB(0,100,0) or COLORS.Text
end)

-- Save Position Button
local saveBtn = Instance.new("TextButton")
saveBtn.Size = UDim2.new(1,0,0,40)
saveBtn.Position = UDim2.new(0,0,0,60)
saveBtn.BackgroundColor3 = COLORS.Accent
saveBtn.Text = "SAVE POSITION"
saveBtn.TextColor3 = COLORS.Text
saveBtn.TextScaled = true
saveBtn.Font = Enum.Font.GothamBold
saveBtn.Parent = content

local saveCorner = Instance.new("UICorner")
saveCorner.CornerRadius = UDim.new(0,12)
saveCorner.Parent = saveBtn

saveBtn.MouseButton1Click:Connect(function()
    local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
    if hrp then CONFIG.SAVED_POSITION = hrp.CFrame end
end)

-- Collapse toggle
local menuOpen = true
toggleButton.MouseButton1Click:Connect(function()
    menuOpen = not menuOpen
    content.Visible = menuOpen
    toggleButton.Text = menuOpen and "-" or "+"
end)

-- Draggable Title Bar
local dragging, dragInput, dragStart, startPos = false,nil,nil,nil

titleBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = frame.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

titleBar.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - dragStart
        frame.Position = UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset + delta.X,
            startPos.Y.Scale,
            startPos.Y.Offset + delta.Y
        )
    end
end)

-- ============================================================
-- TELEPORT LOGIC (FULL Kawatan Hub style)
-- ============================================================
local function findClosestPosition()
    local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
    if not hrp then return nil end
    local closestDist, closestPos = math.huge, nil
    for _, v in ipairs(targetPositions) do
        local dist = (hrp.Position - v).Magnitude
        if dist < closestDist then
            closestDist = dist
            closestPos = v
        end
    end
    return closestPos and CFrame.new(closestPos) or nil
end

local function performTeleport(pos1)
    local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    local pos2 = findClosestPosition()
    if pos1 then hrp.CFrame = pos1 end
    if pos2 then task.wait(0.05); hrp.CFrame = pos2 end
end

-- Proximity Prompt detection
local promptConnection
local function enablePromptDetection()
    if promptConnection then return end
    promptConnection = ProximityPromptService.PromptButtonHoldEnded:Connect(function(prompt, who)
        if who ~= player then return end
        if prompt.ActionText ~= "Steal" then return end
        if CONFIG.ENABLED and CONFIG.SAVED_POSITION then
            performTeleport(CONFIG.SAVED_POSITION)
        end
    end)
end

local function disablePromptDetection()
    if promptConnection then promptConnection:Disconnect() promptConnection=nil end
end

-- Run heartbeat to re-enable prompt detection
RunService.Heartbeat:Connect(function()
    if CONFIG.ENABLED then enablePromptDetection() end
end)

player.CharacterAdded:Connect(function()
    task.wait(0.5)
    if CONFIG.ENABLED then enablePromptDetection() end
end)
