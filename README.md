-- FPS, Ping & Console Display LocalScript
-- Place in StarterPlayerScripts or StarterGui

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local StarterGui = game:GetService("StarterGui")
local LocalPlayer = Players.LocalPlayer

-- ============================================
-- CREATE SCREEN GUI
-- ============================================
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "FPSPingGui"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.DisplayOrder = 999
screenGui.IgnoreGuiInset = true
screenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

-- ============================================
-- SETTINGS
-- ============================================
local CIRCLE_SIZE = 32
local CIRCLE_SPACING = 6
local TOP_PADDING = 4

-- !! ADJUST THIS NUMBER to move buttons left/right !!
-- Roblox topbar buttons end around 140px on most screens
-- 220 gives a clear visible gap after them
local LEFT_START = 220

-- ============================================
-- UTILITY: Create Stat Circle (FPS / Ping)
-- ============================================
local function createCircle(name, index, topLine, bottomLine, iconColor)
    local xPos = LEFT_START + (index * (CIRCLE_SIZE + CIRCLE_SPACING))

    local circle = Instance.new("Frame")
    circle.Name = name
    circle.Size = UDim2.new(0, CIRCLE_SIZE, 0, CIRCLE_SIZE)
    circle.Position = UDim2.new(0, xPos, 0, TOP_PADDING)
    circle.BackgroundColor3 = Color3.fromRGB(28, 28, 28)
    circle.BackgroundTransparency = 0.1
    circle.BorderSizePixel = 0
    circle.Parent = screenGui

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(1, 0)
    corner.Parent = circle

    local stroke = Instance.new("UIStroke")
    stroke.Color = iconColor
    stroke.Thickness = 1.5
    stroke.Transparency = 0.5
    stroke.Parent = circle

    -- Top label (FPS / PNG)
    local topLabel = Instance.new("TextLabel")
    topLabel.Name = "TopLabel"
    topLabel.Size = UDim2.new(1, 0, 0.48, 0)
    topLabel.Position = UDim2.new(0, 0, 0.02, 0)
    topLabel.BackgroundTransparency = 1
    topLabel.Text = topLine
    topLabel.TextColor3 = iconColor
    topLabel.TextSize = 8
    topLabel.Font = Enum.Font.GothamBold
    topLabel.TextXAlignment = Enum.TextXAlignment.Center
    topLabel.TextYAlignment = Enum.TextYAlignment.Bottom
    topLabel.Parent = circle

    -- Divider
    local divider = Instance.new("Frame")
    divider.Name = "Divider"
    divider.Size = UDim2.new(0.55, 0, 0, 1)
    divider.Position = UDim2.new(0.225, 0, 0.5, 0)
    divider.BackgroundColor3 = iconColor
    divider.BackgroundTransparency = 0.6
    divider.BorderSizePixel = 0
    divider.Parent = circle

    -- Bottom label (value)
    local bottomLabel = Instance.new("TextLabel")
    bottomLabel.Name = "BottomLabel"
    bottomLabel.Size = UDim2.new(1, 0, 0.48, 0)
    bottomLabel.Position = UDim2.new(0, 0, 0.52, 0)
    bottomLabel.BackgroundTransparency = 1
    bottomLabel.Text = bottomLine
    bottomLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    bottomLabel.TextSize = 9
    bottomLabel.Font = Enum.Font.GothamBold
    bottomLabel.TextXAlignment = Enum.TextXAlignment.Center
    bottomLabel.TextYAlignment = Enum.TextYAlignment.Top
    bottomLabel.Parent = circle

    return circle, topLabel, bottomLabel, stroke, divider
end

-- ============================================
-- UTILITY: Create Clickable Circle (Console)
-- ============================================
local function createClickableCircle(name, index, iconText, iconColor)
    local xPos = LEFT_START + (index * (CIRCLE_SIZE + CIRCLE_SPACING))

    local button = Instance.new("TextButton")
    button.Name = name
    button.Size = UDim2.new(0, CIRCLE_SIZE, 0, CIRCLE_SIZE)
    button.Position = UDim2.new(0, xPos, 0, TOP_PADDING)
    button.BackgroundColor3 = Color3.fromRGB(28, 28, 28)
    button.BackgroundTransparency = 0.1
    button.BorderSizePixel = 0
    button.Text = ""
    button.AutoButtonColor = false
    button.Parent = screenGui

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(1, 0)
    corner.Parent = button

    local stroke = Instance.new("UIStroke")
    stroke.Color = iconColor
    stroke.Thickness = 1.5
    stroke.Transparency = 0.5
    stroke.Parent = button

    local icon = Instance.new("TextLabel")
    icon.Name = "Icon"
    icon.Size = UDim2.new(1, 0, 1, 0)
    icon.Position = UDim2.new(0, 0, 0, 0)
    icon.BackgroundTransparency = 1
    icon.Text = iconText
    icon.TextColor3 = iconColor
    icon.TextSize = 13
    icon.Font = Enum.Font.GothamBold
    icon.TextXAlignment = Enum.TextXAlignment.Center
    icon.TextYAlignment = Enum.TextYAlignment.Center
    icon.Parent = button

    return button, icon, stroke
end

-- ============================================
-- CREATE CIRCLES
-- ============================================
local fpsPill, fpsTopLabel, fpsBottomLabel, fpsStroke, fpsDivider = createCircle(
    "FPSCircle", 0, "FPS", "---", Color3.fromRGB(0, 255, 127)
)

local pingPill, pingTopLabel, pingBottomLabel, pingStroke, pingDivider = createCircle(
    "PingCircle", 1, "PNG", "---", Color3.fromRGB(255, 170, 0)
)

local consoleButton, consoleIcon, consoleStroke = createClickableCircle(
    "ConsoleCircle", 2, ">_", Color3.fromRGB(170, 130, 255)
)

-- ============================================
-- CONSOLE STATE
-- ============================================
local consoleOpen = false

-- ============================================
-- COLOR CODING
-- ============================================
local function getFPSColor(fps)
    if fps >= 55 then
        return Color3.fromRGB(0, 255, 127)
    elseif fps >= 30 then
        return Color3.fromRGB(255, 255, 0)
    elseif fps >= 20 then
        return Color3.fromRGB(255, 170, 0)
    else
        return Color3.fromRGB(255, 50, 50)
    end
end

local function getPingColor(ping)
    if ping <= 80 then
        return Color3.fromRGB(0, 255, 127)
    elseif ping <= 150 then
        return Color3.fromRGB(255, 255, 0)
    elseif ping <= 250 then
        return Color3.fromRGB(255, 170, 0)
    else
        return Color3.fromRGB(255, 50, 50)
    end
end

-- ============================================
-- TWEEN HELPER
-- ============================================
local tweenInfo = TweenInfo.new(0.35, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)

local function smoothColor(obj, prop, color)
    TweenService:Create(obj, tweenInfo, {[prop] = color}):Play()
end

-- ============================================
-- FPS TRACKING
-- ============================================
local frameCount = 0
local timeElapsed = 0

RunService.RenderStepped:Connect(function(deltaTime)
    frameCount += 1
    timeElapsed += deltaTime

    if timeElapsed >= 0.5 then
        local fps = math.floor(frameCount / timeElapsed + 0.5)
        frameCount = 0
        timeElapsed = 0

        local color = getFPSColor(fps)
        fpsBottomLabel.Text = tostring(fps)
        smoothColor(fpsTopLabel, "TextColor3", color)
        smoothColor(fpsBottomLabel, "TextColor3", color)
        smoothColor(fpsStroke, "Color", color)
        smoothColor(fpsDivider, "BackgroundColor3", color)
    end
end)

-- ============================================
-- PING TRACKING
-- ============================================
task.spawn(function()
    while true do
        local ping = 0
        pcall(function()
            ping = math.floor(LocalPlayer:GetNetworkPing() * 1000 + 0.5)
        end)

        local color = getPingColor(ping)
        local text = ping < 1000 and (ping .. "ms") or "999+"

        pingBottomLabel.Text = text
        smoothColor(pingTopLabel, "TextColor3", color)
        smoothColor(pingBottomLabel, "TextColor3", color)
        smoothColor(pingStroke, "Color", color)
        smoothColor(pingDivider, "BackgroundColor3", color)

        task.wait(1)
    end
end)

-- ============================================
-- CONSOLE TOGGLE
-- ============================================
local CONSOLE_COLOR_OFF = Color3.fromRGB(170, 130, 255)

local function applyConsoleState(open)
    local t = TweenInfo.new(0.25, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
    if open then
        TweenService:Create(consoleButton, t, {
            BackgroundColor3 = Color3.fromRGB(80, 40, 150),
            BackgroundTransparency = 0
        }):Play()
        TweenService:Create(consoleStroke, t, {
            Color = Color3.fromRGB(200, 160, 255),
            Transparency = 0
        }):Play()
        smoothColor(consoleIcon, "TextColor3", Color3.fromRGB(255, 255, 255))
    else
        TweenService:Create(consoleButton, t, {
            BackgroundColor3 = Color3.fromRGB(28, 28, 28),
            BackgroundTransparency = 0.1
        }):Play()
        TweenService:Create(consoleStroke, t, {
            Color = CONSOLE_COLOR_OFF,
            Transparency = 0.5
        }):Play()
        smoothColor(consoleIcon, "TextColor3", CONSOLE_COLOR_OFF)
    end
end

consoleButton.MouseButton1Click:Connect(function()
    consoleOpen = not consoleOpen
    pcall(function()
        StarterGui:SetCore("DevConsoleVisible", consoleOpen)
    end)
    applyConsoleState(consoleOpen)
end)

-- ============================================
-- SYNC IF USER CLOSES CONSOLE WITH F9
-- ============================================
task.spawn(function()
    while true do
        task.wait(0.6)
        local ok, visible = pcall(function()
            return StarterGui:GetCore("DevConsoleVisible")
        end)
        if ok and type(visible) == "boolean" and visible ~= consoleOpen then
            consoleOpen = visible
            applyConsoleState(consoleOpen)
        end
    end
end)

-- ============================================
-- HOVER EFFECTS
-- ============================================
local function hoverCircle(frame, isButton)
    local hInfo = TweenInfo.new(0.18, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)

    local function onEnter()
        if isButton and consoleOpen then return end
        TweenService:Create(frame, hInfo, {BackgroundTransparency = 0}):Play()
    end

    local function onLeave()
        if isButton and consoleOpen then return end
        TweenService:Create(frame, hInfo, {BackgroundTransparency = 0.1}):Play()
    end

    if isButton then
        frame.MouseEnter:Connect(onEnter)
        frame.MouseLeave:Connect(onLeave)
    else
        frame.InputBegan:Connect(function(i)
            if i.UserInputType == Enum.UserInputType.MouseMovement then
                onEnter()
            end
        end)
        frame.InputEnded:Connect(function(i)
            if i.UserInputType == Enum.UserInputType.MouseMovement then
                onLeave()
            end
        end)
    end
end

hoverCircle(fpsPill, false)
hoverCircle(pingPill, false)
hoverCircle(consoleButton, true)

print("[FPS/Ping/Console] Loaded!")
