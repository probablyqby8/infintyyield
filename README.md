-- ╔══════════════════════════════════════════════════════════════════════╗
-- ║  DADDY GATE — Infinite Yield Auth                                    ║
-- ║  Executor script (requires loadstring + HttpGet)                     ║
-- ║  Correct answer: JUSTIN                                              ║
-- ╚══════════════════════════════════════════════════════════════════════╝

local Players      = game:GetService("Players")
local SoundService = game:GetService("SoundService")
local RunService   = game:GetService("RunService")
local Debris       = game:GetService("Debris")

local player    = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- ─────────────────────────────────────────────────────────
-- CONFIG
-- ─────────────────────────────────────────────────────────
local QUESTION      = "Wer ist der daddy von ismet?"
local CORRECT_LABEL = "Justin"
local WRONG_LABEL   = "Niemand"
local IY_URL        = "https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source"

-- wipe any old gate
local old = playerGui:FindFirstChild("DaddyGate")
if old then old:Destroy() end

-- ─────────────────────────────────────────────────────────
-- GUI
-- ─────────────────────────────────────────────────────────
local gui = Instance.new("ScreenGui")
gui.Name           = "DaddyGate"
gui.IgnoreGuiInset = true
gui.DisplayOrder   = 2147483647
gui.ResetOnSpawn   = false
gui.Parent         = playerGui

local dim = Instance.new("Frame")
dim.Size                   = UDim2.new(1, 0, 1, 0)
dim.BackgroundColor3       = Color3.fromRGB(0, 0, 0)
dim.BackgroundTransparency = 0.45
dim.BorderSizePixel        = 0
dim.Parent                 = gui

local panel = Instance.new("Frame")
panel.AnchorPoint      = Vector2.new(0.5, 0.5)
panel.Position         = UDim2.new(0.5, 0, 0.5, 0)
panel.Size             = UDim2.new(0, 560, 0, 380)
panel.BackgroundColor3 = Color3.fromRGB(22, 22, 32)
panel.BorderSizePixel  = 0
panel.Parent           = gui

local pc = Instance.new("UICorner"); pc.CornerRadius = UDim.new(0, 16); pc.Parent = panel
local ps = Instance.new("UIStroke"); ps.Thickness = 2; ps.Color = Color3.fromRGB(120, 170, 255); ps.Parent = panel

local title = Instance.new("TextLabel")
title.Size                   = UDim2.new(1, -30, 0, 40)
title.Position               = UDim2.new(0, 15, 0, 15)
title.BackgroundTransparency = 1
title.Text                   = "🔐 DADDY VERIFICATION"
title.TextColor3             = Color3.fromRGB(120, 170, 255)
title.TextScaled             = true
title.Font                   = Enum.Font.SourceSansBold
title.Parent                 = panel

local q = Instance.new("TextLabel")
q.Size                   = UDim2.new(1, -30, 0, 140)
q.Position               = UDim2.new(0, 15, 0, 60)
q.BackgroundTransparency = 1
q.Text                   = QUESTION
q.TextColor3             = Color3.fromRGB(255, 255, 255)
q.TextScaled             = true
q.TextWrapped            = true
q.Font                   = Enum.Font.SourceSansBold
q.Parent                 = panel

local answers = Instance.new("Frame")
answers.Size                   = UDim2.new(1, -30, 0, 110)
answers.Position               = UDim2.new(0, 15, 1, -125)
answers.BackgroundTransparency = 1
answers.Parent                 = panel

local layout = Instance.new("UIListLayout")
layout.FillDirection       = Enum.FillDirection.Horizontal
layout.Padding             = UDim.new(0, 12)
layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
layout.VerticalAlignment   = Enum.VerticalAlignment.Center
layout.Parent              = answers

local function makeButton(text, color)
    local b = Instance.new("TextButton")
    b.Size             = UDim2.new(0.45, 0, 0, 90)
    b.BackgroundColor3 = color
    b.BorderSizePixel  = 0
    b.Text             = text
    b.TextColor3       = Color3.fromRGB(255, 255, 255)
    b.TextScaled       = true
    b.Font             = Enum.Font.SourceSansBold
    b.AutoButtonColor  = true
    b.Parent           = answers
    local c = Instance.new("UICorner"); c.CornerRadius = UDim.new(0, 12); c.Parent = b
    return b
end

local justinBtn  = makeButton(CORRECT_LABEL, Color3.fromRGB(60, 160, 90))
local niemandBtn = makeButton(WRONG_LABEL,   Color3.fromRGB(180, 60, 60))

-- ─────────────────────────────────────────────────────────
-- helpers
-- ─────────────────────────────────────────────────────────
local function shakePanel(duration)
    local orig  = panel.Position
    local start = tick()
    local conn
    conn = RunService.RenderStepped:Connect(function()
        if tick() - start > duration then
            panel.Position = orig
            conn:Disconnect()
            return
        end
        panel.Position = orig + UDim2.new(0, math.random(-18, 18), 0, math.random(-18, 18))
    end)
end

local function playSound(id)
    pcall(function()
        local s = Instance.new("Sound")
        s.SoundId = "rbxassetid://" .. id
        s.Volume  = 4
        s.Parent  = SoundService
        s:Play()
        Debris:AddItem(s, 3)
    end)
end

local function lockButtons()
    justinBtn.Active  = false
    niemandBtn.Active = false
end

local function unlockButtons()
    justinBtn.Active  = true
    niemandBtn.Active = true
end

-- ─────────────────────────────────────────────────────────
-- WRONG ANSWER → troll + retry
-- ─────────────────────────────────────────────────────────
local function wrongAnswer()
    lockButtons()

    q.Text       = "❌ FALSCH! Versuch es nochmal!"
    q.TextColor3 = Color3.fromRGB(255, 90, 90)

    shakePanel(0.5)
    playSound("131380697") -- sad violin

    task.wait(1.6)

    q.Text       = QUESTION
    q.TextColor3 = Color3.fromRGB(255, 255, 255)
    unlockButtons()
end

-- ─────────────────────────────────────────────────────────
-- CORRECT ANSWER → load Infinite Yield
-- ─────────────────────────────────────────────────────────
local function loadIY()
    lockButtons()

    q.Text       = "✅ RICHTIG! Loading Infinite Yield..."
    q.TextColor3 = Color3.fromRGB(90, 255, 130)
    task.wait(0.8)

    gui:Destroy()

    local fetchOk, source = pcall(function()
        return game:HttpGet(IY_URL)
    end)
    if not fetchOk then
        warn("[DaddyGate] HttpGet failed: " .. tostring(source))
        return
    end

    local fn, loadErr = loadstring(source)
    if not fn then
        warn("[DaddyGate] loadstring failed: " .. tostring(loadErr))
        return
    end

    local ok, err = pcall(fn)
    if not ok then
        warn("[DaddyGate] Infinite Yield error: " .. tostring(err))
    end
end

-- ─────────────────────────────────────────────────────────
-- wire buttons
-- ─────────────────────────────────────────────────────────
justinBtn.MouseButton1Click:Connect(loadIY)
niemandBtn.MouseButton1Click:Connect(wrongAnswer)

print("[DaddyGate] Question shown.")
