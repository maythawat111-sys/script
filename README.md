



-- [[ Z-HUB V15 | ELITE EDITION ]] --
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- [ Configuration ] --
getgenv()._G = {
    Aimbot = false,
    Wallshot = false,
    ESP = false,
    FOV = 150,
    MenuKey = Enum.KeyCode.RightControl
}

-- [ UI Construction ] --
local ScreenGui = Instance.new("ScreenGui", LocalPlayer:WaitForChild("PlayerGui"))
ScreenGui.Name = "ZHUB_V15_ELITE"
ScreenGui.ResetOnSpawn = false

local Main = Instance.new("Frame", ScreenGui)
Main.Size = UDim2.new(0, 450, 0, 300)
Main.Position = UDim2.new(0.5, -225, 0.5, -150)
Main.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
Main.BorderSizePixel = 0
Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 10)

-- Header
local Header = Instance.new("Frame", Main)
Header.Size = UDim2.new(1, 0, 0, 40)
Header.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
Instance.new("UICorner", Header).CornerRadius = UDim.new(0, 10)

local Title = Instance.new("TextLabel", Header)
Title.Text = "Z-HUB V15 | ELITE"
Title.Size = UDim2.new(1, -20, 1, 0)
Title.Position = UDim2.new(0, 15, 0, 0)
Title.TextColor3 = Color3.fromRGB(255, 50, 50)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 18
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.BackgroundTransparency = 1

-- Container
local Container = Instance.new("ScrollingFrame", Main)
Container.Size = UDim2.new(1, -20, 1, -60)
Container.Position = UDim2.new(0, 10, 0, 50)
Container.BackgroundTransparency = 1
Container.BorderSizePixel = 0
Container.ScrollBarThickness = 2
local Layout = Instance.new("UIListLayout", Container)
Layout.Padding = UDim.new(0, 8)

-- [ Component Builders ] --
local function CreateToggle(name, callback)
    local TFrame = Instance.new("Frame", Container)
    TFrame.Size = UDim2.new(1, 0, 0, 45)
    TFrame.BackgroundColor3 = Color3.fromRGB(22, 22, 22)
    Instance.new("UICorner", TFrame).CornerRadius = UDim.new(0, 6)

    local TText = Instance.new("TextLabel", TFrame)
    TText.Text = "  " .. name
    TText.Size = UDim2.new(1, 0, 1, 0)
    TText.TextColor3 = Color3.fromRGB(200, 200, 200)
    TText.Font = Enum.Font.GothamSemibold
    TText.TextSize = 14
    TText.TextXAlignment = Enum.TextXAlignment.Left
    TText.BackgroundTransparency = 1

    local Btn = Instance.new("TextButton", TFrame)
    Btn.Size = UDim2.new(0, 45, 0, 22)
    Btn.Position = UDim2.new(1, -55, 0.5, -11)
    Btn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    Btn.Text = ""
    Instance.new("UICorner", Btn).CornerRadius = UDim.new(1, 0)

    local Circle = Instance.new("Frame", Btn)
    Circle.Size = UDim2.new(0, 18, 0, 18)
    Circle.Position = UDim2.new(0, 2, 0.5, -9)
    Circle.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    Instance.new("UICorner", Circle).CornerRadius = UDim.new(1, 0)

    local active = false
    Btn.MouseButton1Click:Connect(function()
        active = not active
        Btn.BackgroundColor3 = active and Color3.fromRGB(255, 50, 50) or Color3.fromRGB(40, 40, 40)
        Circle:TweenPosition(active and UDim2.new(1, -20, 0.5, -9) or UDim2.new(0, 2, 0.5, -9), "Out", "Quad", 0.2)
        callback(active)
    end)
end

local function CreateSlider(name, min, max, default, callback)
    local SFrame = Instance.new("Frame", Container)
    SFrame.Size = UDim2.new(1, 0, 0, 60)
    SFrame.BackgroundColor3 = Color3.fromRGB(22, 22, 22)
    Instance.new("UICorner", SFrame)

    local SText = Instance.new("TextLabel", SFrame)
    SText.Text = "  " .. name
    SText.Size = UDim2.new(1, 0, 0, 30)
    SText.TextColor3 = Color3.fromRGB(200, 200, 200)
    SText.Font = Enum.Font.GothamSemibold
    SText.TextXAlignment = Enum.TextXAlignment.Left
    SText.BackgroundTransparency = 1

    local SValue = Instance.new("TextLabel", SFrame)
    SValue.Size = UDim2.new(0, 50, 0, 30)
    SValue.Position = UDim2.new(1, -60, 0, 0)
    SValue.Text = tostring(default)
    SValue.TextColor3 = Color3.fromRGB(255, 50, 50)
    SValue.Font = Enum.Font.GothamBold
    SValue.BackgroundTransparency = 1

    local Bar = Instance.new("Frame", SFrame)
    Bar.Size = UDim2.new(0.9, 0, 0, 4)
    Bar.Position = UDim2.new(0.05, 0, 0.7, 0)
    Bar.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
    
    local Fill = Instance.new("Frame", Bar)
    Fill.Size = UDim2.new((default - min) / (max - min), 0, 1, 0)
    Fill.BackgroundColor3 = Color3.fromRGB(255, 50, 50)

    local dragging = false
    local function Update()
        local pos = math.clamp((UserInputService:GetMouseLocation().X - Bar.AbsolutePosition.X) / Bar.AbsoluteSize.X, 0, 1)
        Fill.Size = UDim2.new(pos, 0, 1, 0)
        local val = math.floor(min + (max - min) * pos)
        SValue.Text = tostring(val)
        callback(val)
    end

    Bar.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = true Update() end
    end)
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then Update() end
    end)
end

-- [ FOV Circle ] --
local FOVCircle = Drawing.new("Circle")
FOVCircle.Thickness = 1.5
FOVCircle.Color = Color3.fromRGB(255, 50, 50)
FOVCircle.Transparency = 0.8
FOVCircle.Filled = false
FOVCircle.Visible = false

-- [ ESP Logic ] --
local function CreateESP(p)
    local BGui = Instance.new("BillboardGui", ScreenGui)
    BGui.Size = UDim2.new(0, 200, 0, 50)
    BGui.AlwaysOnTop = true
    BGui.ExtentsOffset = Vector3.new(0, 3, 0)
    BGui.Enabled = false

    local NameTag = Instance.new("TextLabel", BGui)
    NameTag.Size = UDim2.new(1, 0, 0, 20)
    NameTag.TextColor3 = Color3.new(1, 1, 1)
    NameTag.Font = Enum.Font.GothamBold
    NameTag.TextSize = 14
    NameTag.TextStrokeTransparency = 0
    NameTag.BackgroundTransparency = 1
    NameTag.Text = p.Name

    local HealthTag = Instance.new("TextLabel", BGui)
    HealthTag.Size = UDim2.new(1, 0, 0, 20)
    HealthTag.Position = UDim2.new(0, 0, 0, 18)
    HealthTag.Font = Enum.Font.GothamSemibold
    HealthTag.TextSize = 12
    HealthTag.TextStrokeTransparency = 0
    HealthTag.BackgroundTransparency = 1

    RunService.Heartbeat:Connect(function()
        if _G.ESP and p.Character and p.Character:FindFirstChild("Humanoid") and p.Character:FindFirstChild("Head") then
            local hum = p.Character.Humanoid
            if hum.Health > 0 then
                BGui.Adornee = p.Character.Head
                BGui.Enabled = true
                HealthTag.Text = math.floor(hum.Health) .. " HP"
                HealthTag.TextColor3 = Color3.fromHSV(math.clamp(hum.Health / hum.MaxHealth, 0, 1) * 0.35, 1, 1)
                return
            end
        end
        BGui.Enabled = false
    end)
end

-- Initialize Features
for _, p in pairs(Players:GetPlayers()) do if p ~= LocalPlayer then CreateESP(p) end end
Players.PlayerAdded:Connect(function(p) if p ~= LocalPlayer then CreateESP(p) end end)

CreateToggle("Enable Aimbot", function(v) _G.Aimbot = v end)
CreateToggle("Enable Wallshot", function(v) _G.Wallshot = v end)
CreateToggle("Enable Name/Health ESP", function(v) _G.ESP = v end)
CreateSlider("Aimbot Range (FOV)", 50, 800, 150, function(v) _G.FOV = v end)

-- [ Core Loop ] --
RunService.RenderStepped:Connect(function()
    FOVCircle.Visible = _G.Aimbot
    if _G.Aimbot then
        FOVCircle.Position = UserInputService:GetMouseLocation()
        FOVCircle.Radius = _G.FOV

        local target = nil
        local maxDist = _G.FOV
        for _, p in pairs(Players:GetPlayers()) do
            if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("Head") and p.Character.Humanoid.Health > 0 then
                local screenPos, visible = Camera:WorldToViewportPoint(p.Character.Head.Position)
                if _G.Wallshot or visible then
                    local mouseDist = (Vector2.new(screenPos.X, screenPos.Y) - UserInputService:GetMouseLocation()).Magnitude
                    if mouseDist < maxDist then
                        maxDist = mouseDist
                        target = p.Character.Head
                    end
                end
            end
        end
        if target then
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, target.Position)
        end
    end
end)

-- Draggable UI
local dragging, dragInput, dragStart, startPos
Main.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = true dragStart = input.Position startPos = Main.Position end
end)
Main.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement then dragInput = input end
end)
UserInputService.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - dragStart
        Main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end
end)

-- Toggle Menu
UserInputService.InputBegan:Connect(function(input)
    if input.KeyCode == _G.MenuKey then Main.Visible = not Main.Visible end
end)
