-- ╔══════════════════════════════════════════════════════════════════════╗
-- ║  ULTIMATE TROLL SCRIPT v2.0                                          ║
-- ║  JUSTIN IST MEIN DADDY WOOF WOOF                                     ║
-- ║  LocalScript → StarterPlayerScripts                                  ║
-- ╚══════════════════════════════════════════════════════════════════════╝

local Players      = game:GetService("Players")
local RunService   = game:GetService("RunService")
local SoundService = game:GetService("SoundService")
local Lighting     = game:GetService("Lighting")
local Workspace    = game:GetService("Workspace")
local TweenService = game:GetService("TweenService")
local StarterGui   = game:GetService("StarterGui")
local UserInput    = game:GetService("UserInputService")

local player    = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local camera    = Workspace.CurrentCamera

-- helper
local function rnd(a, b) return math.random(a, b) end

-- ══════════════════════════════════════════════════════════════════════
-- 1. KILL EXISTING GUI
-- ══════════════════════════════════════════════════════════════════════
for _, g in ipairs(playerGui:GetChildren()) do
    pcall(function() g:Destroy() end)
end

local chaosGui = Instance.new("ScreenGui")
chaosGui.Name           = "TROLL_OVERLORD"
chaosGui.IgnoreGuiInset = true
chaosGui.DisplayOrder   = 2147483647
chaosGui.ResetOnSpawn   = false
chaosGui.Parent         = playerGui

-- ══════════════════════════════════════════════════════════════════════
-- 2. THE MESSAGE
-- ══════════════════════════════════════════════════════════════════════
local MESSAGE = "JUSTIN IST MEIN DADDY WOOF WOOF"

local flashFrame = Instance.new("Frame")
flashFrame.Size                   = UDim2.new(1, 0, 1, 0)
flashFrame.BackgroundColor3       = Color3.fromRGB(255, 0, 0)
flashFrame.BorderSizePixel        = 0
flashFrame.ZIndex                 = 1
flashFrame.Parent                 = chaosGui

local textLabel = Instance.new("TextLabel")
textLabel.Size                   = UDim2.new(1, 0, 0.25, 0)
textLabel.Position               = UDim2.new(0, 0, 0.375, 0)
textLabel.BackgroundTransparency = 1
textLabel.Text                   = MESSAGE
textLabel.TextColor3             = Color3.fromRGB(255, 255, 255)
textLabel.TextScaled             = true
textLabel.Font                   = Enum.Font.Bangers
textLabel.TextStrokeTransparency = 0
textLabel.TextStrokeColor3       = Color3.fromRGB(0, 0, 0)
textLabel.ZIndex                 = 5
textLabel.Parent                 = chaosGui

-- ══════════════════════════════════════════════════════════════════════
-- 3. FAKE BAN / KICK / ADMIN POPUPS (spammed everywhere)
-- ══════════════════════════════════════════════════════════════════════
local fakePopups = {
    "⛔ YOU HAVE BEEN PERMANENTLY BANNED",
    "🚨 EXPLOITER DETECTED — REPORTING",
    "💀 ACCOUNT DELETED IN 3... 2... 1...",
    "👮 ADMIN IS WATCHING YOU",
    "⚠️ VIOLATION: TOO CUTE",
    "🐶 WOOF WOOF DETECTED",
    "☠️ SYSTEM32 HAS BEEN DELETED",
    "🔴 YOUR IP: 127.0.0.1 (LOL)",
    "😭 YOUR ROBUX HAVE BEEN STOLEN",
    "🔥 FIRESTORM INCOMING",
    "💣 JUSTIN IS COMING",
    "🎉 CONGRATS YOU WON NOTHING",
}

local function spawnFakePopup()
    local popup = Instance.new("Frame")
    popup.Size             = UDim2.new(0, rnd(260, 520), 0, rnd(70, 140))
    popup.Position         = UDim2.new(math.random(), -100, math.random(), -50)
    popup.BackgroundColor3 = Color3.fromRGB(rnd(0,255), rnd(0,255), rnd(0,255))
    popup.BorderSizePixel  = 0
    popup.ZIndex           = 10
    popup.Parent           = chaosGui

    local title = Instance.new("TextLabel")
    title.Size                   = UDim2.new(1, 0, 0.35, 0)
    title.BackgroundColor3       = Color3.fromRGB(0, 0, 0)
    title.BorderSizePixel        = 0
    title.Text                   = " SYSTEM MESSAGE "
    title.TextColor3             = Color3.fromRGB(255, 255, 255)
    title.TextScaled             = true
    title.Font                   = Enum.Font.SourceSansBold
    title.Parent                 = popup

    local body = Instance.new("TextLabel")
    body.Size                   = UDim2.new(1, 0, 0.65, 0)
    body.Position               = UDim2.new(0, 0, 0.35, 0)
    body.BackgroundTransparency = 1
    body.Text                   = fakePopups[rnd(1, #fakePopups)]
    body.TextColor3             = Color3.fromRGB(255, 255, 255)
    body.TextScaled             = true
    body.Font                   = Enum.Font.SourceSansBold
    body.TextStrokeTransparency = 0
    body.Parent                 = popup

    -- random walk tween
    local tw = TweenService:Create(popup,
        TweenInfo.new(rnd(2,5), Enum.EasingStyle.Bounce, Enum.EasingDirection.InOut),
        { Position = UDim2.new(math.random(), -100, math.random(), -50) }
    )
    tw:Play()

    task.delay(rnd(3, 7), function()
        pcall(function() popup:Destroy() end)
    end)
end

task.spawn(function()
    while true do
        task.wait(rnd(0.2, 0.7))
        spawnFakePopup()
    end
end)

-- ══════════════════════════════════════════════════════════════════════
-- 4. FAKE ROBLOX TOPBAR NOTIFICATIONS
-- ══════════════════════════════════════════════════════════════════════
task.spawn(function()
    while true do
        task.wait(rnd(0.8, 2))
        pcall(function()
            StarterGui:SetCore("SendNotification", {
                Title = "TROLL",
                Text  = MESSAGE .. " " .. fakePopups[rnd(1, #fakePopups)],
                Duration = 3,
            })
        end)
    end
end)

-- ══════════════════════════════════════════════════════════════════════
-- 5. SOUND CHAOS
-- ══════════════════════════════════════════════════════════════════════
local SOUNDS = {
    "131359465",  -- explosion
    "1837879082", -- loud music
    "1836236892", -- scream
    "9120386436", -- anime wow
    "6895085522", -- vine boom (may vary)
    "6732182618", -- bruh
    "9118823102", -- oh no
    "131380697",  -- sad violin
}

local function playSound(id, vol, looped)
    local s = Instance.new("Sound")
    s.SoundId = "rbxassetid://" .. id
    s.Volume  = vol
    s.Looped  = looped or false
    s.Parent  = SoundService
    s:Play()
    return s
end

-- music loops
playSound("1837879082", 5, true)
playSound("131380697",  4, true)
playSound("1836236892", 5, true)

-- random chaos sounds
task.spawn(function()
    while true do
        task.wait(rnd(0.15, 0.6))
        playSound(SOUNDS[rnd(1, #SOUNDS)], 6, false)
    end
end)

-- ══════════════════════════════════════════════════════════════════════
-- 6. LIGHTING ANARCHY
-- ══════════════════════════════════════════════════════════════════════
local cc = Instance.new("ColorCorrectionEffect"); cc.Parent = Lighting
local blur = Instance.new("BlurEffect");          blur.Size = 12; blur.Parent = Lighting
local bloom = Instance.new("BloomEffect");        bloom.Intensity = 5; bloom.Parent = Lighting
local sunrays = Instance.new("SunRaysEffect");    sunrays.Intensity = 1; sunrays.Parent = Lighting

Lighting.Ambient        = Color3.fromRGB(255, 0, 255)
Lighting.OutdoorAmbient = Color3.fromRGB(0, 255, 255)
Lighting.Brightness     = 20
Lighting.FogColor       = Color3.fromRGB(255, 0, 255)
Lighting.FogEnd         = 50
Lighting.FogStart       = 0

-- ══════════════════════════════════════════════════════════════════════
-- 7. RGB FLASH + SCREEN SHAKE + GLITCH (every frame)
-- ══════════════════════════════════════════════════════════════════════
local glitchModes = { "shake", "zoom", "spin", "flip", "wobble" }

RunService.RenderStepped:Connect(function()
    local t = tick()

    local r = math.sin(t * 4)     * 127 + 128
    local g = math.sin(t * 4 + 2) * 127 + 128
    local b = math.sin(t * 4 + 4) * 127 + 128

    flashFrame.BackgroundColor3       = Color3.fromRGB(r, g, b)
    flashFrame.BackgroundTransparency = 0.15 + math.random() * 0.55

    textLabel.TextColor3 = Color3.fromRGB(255 - r, 255 - g, 255 - b)
    textLabel.Position   = UDim2.new(
        math.random(-1, 1) * 0.03,
        math.random(-15, 15),
        0.375 + math.random(-1, 1) * 0.03,
        math.random(-15, 15)
    )
    textLabel.Rotation   = rnd(-12, 12)

    cc.TintColor  = Color3.fromRGB(r, g, b)
    cc.Saturation = math.sin(t * 6) * 0.9 + 1.2
    cc.Contrast   = math.sin(t * 5) * 0.8 + 1.2
    blur.Size     = 5 + math.sin(t * 3) * 5

    -- camera glitch
    if camera then
        local mode = glitchModes[rnd(1, #glitchModes)]
        local base = camera.CFrame
        if mode == "shake" then
            camera.CFrame = base * CFrame.new(
                math.random(-10, 10)/40,
                math.random(-10, 10)/40,
                math.random(-10, 10)/40
            )
        elseif mode == "zoom" then
            camera.FieldOfView = rnd(40, 130)
        elseif mode == "spin" then
            camera.CFrame = base * CFrame.Angles(0, 0, math.rad(rnd(-30, 30)))
        elseif mode == "flip" then
            camera.CFrame = base * CFrame.Angles(0, 0, math.rad(180))
        elseif mode == "wobble" then
            camera.CFrame = base * CFrame.Angles(
                math.rad(math.sin(t*10)*8),
                math.rad(math.cos(t*10)*8),
                0
            )
        end
    end
end)

-- ══════════════════════════════════════════════════════════════════════
-- 8. CHARACTER TROLLING (after player spawns)
-- ══════════════════════════════════════════════════════════════════════
local function trollCharacter(char)
    local hrp = char:WaitForChild("HumanoidRootPart", 5)
    local hum = char:WaitForChild("Humanoid", 5)
    if not hrp or not hum then return end

    -- strip accessories
    for _, a in ipairs(char:GetDescendants()) do
        if a:IsA("Accessory") or a:IsA("Shirt") or a:IsA("Pants") or a:IsA("ShirtGraphic") then
            pcall(function() a:Destroy() end)
        end
    end

    -- turn character into random RGB and bounce
    task.spawn(function()
        while char.Parent do
            task.wait(0.05)
            for _, p in ipairs(char:GetDescendants()) do
                if p:IsA("BasePart") and p.Name ~= "HumanoidRootPart" then
                    p.Color = Color3.fromRGB(rnd(0,255), rnd(0,255), rnd(0,255))
                    p.Material = Enum.Material.Neon
                end
            end
            if hum then
                hum.WalkSpeed = rnd(1, 200)
                hum.JumpPower = rnd(50, 500)
                hum.JumpHeight = rnd(50, 500)
            end
        end
    end)

    -- constant fling
    task.spawn(function()
        while hrp.Parent do
            task.wait(rnd(0.3, 0.8))
            hrp.AssemblyLinearVelocity = Vector3.new(
                rnd(-500, 500), rnd(100, 800), rnd(-500, 500)
            )
            hrp.AssemblyAngularVelocity = Vector3.new(
                rnd(-50, 50), rnd(-50, 50), rnd(-50, 50)
            )
        end
    end)
end

if player.Character then trollCharacter(player.Character) end
player.CharacterAdded:Connect(trollCharacter)

-- ══════════════════════════════════════════════════════════════════════
-- 9. DESTROY THE ENTIRE MAP
-- ══════════════════════════════════════════════════════════════════════
local function destroyMap()
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("BasePart")
        or obj:IsA("Model")
        or obj:IsA("MeshPart")
        or obj:IsA("UnionOperation")
        or obj:IsA("SpawnLocation")
        or obj:IsA("Decal")
        or obj:IsA("Texture") then
            pcall(function() obj:Destroy() end)
        end
    end
end

destroyMap()

-- keep destroying anything that respawns
Workspace.DescendantAdded:Connect(function(obj)
    if obj:IsA("BasePart") or obj:IsA("Model") then
        task.wait(0.03)
        pcall(function() obj:Destroy() end)
    end
end)

-- ══════════════════════════════════════════════════════════════════════
-- 10. PART RAIN (chaos after map destroyed)
-- ══════════════════════════════════════════════════════════════════════
task.spawn(function()
    while true do
        task.wait(0.1)
        local p = Instance.new("Part")
        p.Size                = Vector3.new(rnd(1,10), rnd(1,10), rnd(1,10))
        p.Position            = Vector3.new(rnd(-500,500), rnd(50,300), rnd(-500,500))
        p.Anchored            = false
        p.Material            = Enum.Material.Neon
        p.Color               = Color3.fromRGB(rnd(0,255), rnd(0,255), rnd(0,255))
        p.CanCollide          = false
        p.Parent              = Workspace
        p.AssemblyLinearVelocity = Vector3.new(rnd(-200,200), rnd(-100,100), rnd(-200,200))
    end
end)

-- ══════════════════════════════════════════════════════════════════════
-- 11. KEYBOARD / MOUSE CHAOS
-- ══════════════════════════════════════════════════════════════════════
UserInput.InputBegan:Connect(function(input, gp)
    if gp then return end
    -- random sound on every key
    playSound(SOUNDS[rnd(1, #SOUNDS)], 4, false)
    -- random popup
    spawnFakePopup()
end)

-- fake chat spam from "System"
task.spawn(function()
    while true do
        task.wait(rnd(1.5, 3))
        pcall(function()
            StarterGui:SetCore("ChatMakeSystemMessage", {
                Text = "[TROLL] " .. MESSAGE,
                Color = Color3.fromRGB(rnd(0,255), rnd(0,255), rnd(0,255)),
                Font = Enum.Font.Bangers,
            })
        end)
    end
end)

-- ══════════════════════════════════════════════════════════════════════
-- 12. LOCK THE PLAYER'S SCREEN WITH THE MESSAGE (final touch)
-- ══════════════════════════════════════════════════════════════════════
task.spawn(function()
    while true do
        task.wait(0.5)
        textLabel.Text = MESSAGE
        textLabel.Font = Enum.Font.Bangers
    end
end)

print("💀💀💀 TROLL EXECUTED — JUSTIN IST MEIN DADDY WOOF WOOF 💀💀💀")
