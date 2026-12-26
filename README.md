-- LocalScript z.B. in StarterPlayerScripts oder StarterGui
local Players = game:GetService("Players")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local gui = Instance.new("ScreenGui")
gui.Name = "DaddyQuiz"
gui.ResetOnSpawn = false
gui.Parent = playerGui

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 380, 0, 200)
frame.Position = UDim2.new(0.5, -190, 0.5, -100)
frame.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
frame.BorderSizePixel = 0
frame.Parent = gui

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 60)
title.Position = UDim2.new(0, 0, 0, 10)
title.BackgroundTransparency = 1
title.Text = "Wer ist der Daddy von Ismet?"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.TextScaled = true
title.Font = Enum.Font.GothamBold
title.Parent = frame

local justinBtn = Instance.new("TextButton")
justinBtn.Size = UDim2.new(0.4, 0, 0, 50)
justinBtn.Position = UDim2.new(0.05, 0, 0.55, 0)
justinBtn.Text = "Justin"
justinBtn.TextScaled = true
justinBtn.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
justinBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
justinBtn.Parent = frame

local niemandBtn = Instance.new("TextButton")
niemandBtn.Size = UDim2.new(0.4, 0, 0, 50)
niemandBtn.Position = UDim2.new(0.55, 0, 0.55, 0)
niemandBtn.Text = "Niemand"
niemandBtn.TextScaled = true
niemandBtn.BackgroundColor3 = Color3.fromRGB(170, 0, 0)
niemandBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
niemandBtn.Parent = frame

local function onCorrect()
    -- Hier kommt deine legitime Aktion rein.
    -- KEIN loadstring/HttpGet/Exploit.
    print("Richtig! Justin ist die richtige Antwort.")
end

justinBtn.MouseButton1Click:Connect(function()
    gui:Destroy()
    onCorrect()
end)

niemandBtn.MouseButton1Click:Connect(function()
    niemandBtn.Text = "Falsch!"
    task.wait(1)
    niemandBtn.Text = "Niemand"
end)
