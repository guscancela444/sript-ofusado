-- ===== SERVICES =====
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

-- ===== VARIÁVEIS =====
getgenv().aimbotEnabled = false
local aiming = false
local FOV = 120

local espEnabled = true
local ESP = {}
local espConnection

-- ===== AIMBOT INPUT =====
UserInputService.InputBegan:Connect(function(input, gp)
	if gp then return end
	if input.UserInputType == Enum.UserInputType.MouseButton2 then
		aiming = true
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton2 then
		aiming = false
	end
end)

-- ===== AIMBOT =====
local function getClosestHead()
	local closest, shortest = nil, math.huge
	local center = Camera.ViewportSize / 2

	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer and plr.Character and plr.Character:FindFirstChild("Head") then
			local head = plr.Character.Head
			local pos, visible = Camera:WorldToViewportPoint(head.Position)
			if visible then
				local dist = (Vector2.new(pos.X, pos.Y) - center).Magnitude
				if dist < shortest and dist < FOV then
					shortest = dist
					closest = head
				end
			end
		end
	end
	return closest
end

local aimbotConn = RunService.RenderStepped:Connect(function()
	if getgenv().aimbotEnabled and aiming then
		local head = getClosestHead()
		if head then
			Camera.CFrame = CFrame.new(Camera.CFrame.Position, head.Position)
		end
	end
end)

-- ===== ESP =====
local function clearESP()
	for _, esp in pairs(ESP) do
		esp.Box:Remove()
		esp.Name:Remove()
	end
	ESP = {}
end

local function createESP(player)
	if player == LocalPlayer then return end

	local box = Drawing.new("Square")
	box.Color = Color3.fromRGB(170, 0, 255)
	box.Thickness = 1
	box.Filled = false
	box.Visible = false

	local name = Drawing.new("Text")
	name.Color = Color3.new(1,1,1)
	name.Size = 13
	name.Center = true
	name.Outline = true
	name.Visible = false

	ESP[player] = {Box = box, Name = name}
end

local function enableESP()
	clearESP()

	for _, p in ipairs(Players:GetPlayers()) do
		createESP(p)
	end

	espConnection = RunService.RenderStepped:Connect(function()
		for player, esp in pairs(ESP) do
			local char = player.Character
			local hrp = char and char:FindFirstChild("HumanoidRootPart")
			local head = char and char:FindFirstChild("Head")
			local hum = char and char:FindFirstChild("Humanoid")

			if hrp and head and hum and hum.Health > 0 then
				local hrpPos, onScreen = Camera:WorldToViewportPoint(hrp.Position)
				local headPos = Camera:WorldToViewportPoint(head.Position)

				if onScreen then
					local height = math.abs(headPos.Y - hrpPos.Y) * 2
					local width = height / 2

					esp.Box.Size = Vector2.new(width, height)
					esp.Box.Position = Vector2.new(hrpPos.X - width/2, hrpPos.Y - height/2)
					esp.Box.Visible = true

					esp.Name.Text = player.Name
					esp.Name.Position = Vector2.new(headPos.X, headPos.Y - 15)
					esp.Name.Visible = true
				else
					esp.Box.Visible = false
					esp.Name.Visible = false
				end
			else
				esp.Box.Visible = false
				esp.Name.Visible = false
			end
		end
	end)
end

local function disableESP()
	if espConnection then
		espConnection:Disconnect()
		espConnection = nil
	end
	clearESP()
end

-- ESP começa ligado
enableESP()

-- ===== GUI =====
local gui = Instance.new("ScreenGui", LocalPlayer.PlayerGui)
gui.ResetOnSpawn = false
gui.Enabled = true

local frame = Instance.new("Frame", gui)
frame.Size = UDim2.new(0, 200, 0, 165)
frame.Position = UDim2.new(0.5, -100, 0.5, -80)
frame.Active = true
frame.Draggable = true
frame.BackgroundColor3 = Color3.fromRGB(25,25,25)
frame.BorderSizePixel = 0
Instance.new("UICorner", frame)

-- TÍTULO
local title = Instance.new("TextLabel", frame)
title.Size = UDim2.new(1, -60, 0, 30)
title.Position = UDim2.new(0, 10, 0, 0)
title.BackgroundTransparency = 1
title.Text = "Gustavo Pirocudo"
title.TextXAlignment = Enum.TextXAlignment.Left
title.TextColor3 = Color3.fromRGB(170,0,255)
title.Font = Enum.Font.GothamBold
title.TextSize = 14

local creator = Instance.new("TextLabel", frame)
creator.Size = UDim2.new(1, -60, 0, 18)
creator.Position = UDim2.new(0, 10, 0, 24)
creator.BackgroundTransparency = 1
creator.Text = "The Creator"
creator.TextXAlignment = Enum.TextXAlignment.Left
creator.TextColor3 = Color3.fromRGB(200,200,200)
creator.Font = Enum.Font.Gotham
creator.TextSize = 11

-- BOTÃO X (APAGA SCRIPT)
local close = Instance.new("TextButton", frame)
close.Size = UDim2.new(0, 24, 0, 24)
close.Position = UDim2.new(1, -28, 0, 4)
close.Text = "X"
close.BackgroundColor3 = Color3.fromRGB(170,70,70)
close.TextColor3 = Color3.new(1,1,1)
close.Font = Enum.Font.GothamBold
close.TextSize = 14
Instance.new("UICorner", close)

-- BOTÃO - (MINIMIZAR)
local minimize = Instance.new("TextButton", frame)
minimize.Size = UDim2.new(0, 24, 0, 24)
minimize.Position = UDim2.new(1, -56, 0, 4)
minimize.Text = "-"
minimize.BackgroundColor3 = Color3.fromRGB(90,90,90)
minimize.TextColor3 = Color3.new(1,1,1)
minimize.Font = Enum.Font.GothamBold
minimize.TextSize = 18
Instance.new("UICorner", minimize)

-- FUNÇÕES DOS BOTÕES SUPERIORES
close.MouseButton1Click:Connect(function()
	getgenv().aimbotEnabled = false
	aiming = false
	disableESP()
	aimbotConn:Disconnect()
	gui:Destroy()
end)

minimize.MouseButton1Click:Connect(function()
	gui.Enabled = false
end)

-- BOTÕES
local on = Instance.new("TextButton", frame)
on.Size = UDim2.new(0.9,0,0,30)
on.Position = UDim2.new(0.05,0,0,55)
on.Text = "Ativar Aimbot"
on.BackgroundColor3 = Color3.fromRGB(70,170,70)
on.TextColor3 = Color3.new(1,1,1)
on.Font = Enum.Font.GothamBold
on.TextSize = 13
Instance.new("UICorner", on)

local off = Instance.new("TextButton", frame)
off.Size = UDim2.new(0.9,0,0,30)
off.Position = UDim2.new(0.05,0,0,90)
off.Text = "Desativar Aimbot"
off.BackgroundColor3 = Color3.fromRGB(170,70,70)
off.TextColor3 = Color3.new(1,1,1)
off.Font = Enum.Font.GothamBold
off.TextSize = 13
Instance.new("UICorner", off)

local espBtn = Instance.new("TextButton", frame)
espBtn.Size = UDim2.new(0.9,0,0,30)
espBtn.Position = UDim2.new(0.05,0,0,125)
espBtn.Text = "Desligar ESP"
espBtn.BackgroundColor3 = Color3.fromRGB(120,120,200)
espBtn.TextColor3 = Color3.new(1,1,1)
espBtn.Font = Enum.Font.GothamBold
espBtn.TextSize = 13
Instance.new("UICorner", espBtn)

on.MouseButton1Click:Connect(function()
	getgenv().aimbotEnabled = true
end)

off.MouseButton1Click:Connect(function()
	getgenv().aimbotEnabled = false
end)

espBtn.MouseButton1Click:Connect(function()
	espEnabled = not espEnabled
	if espEnabled then
		enableESP()
		espBtn.Text = "Desligar ESP"
	else
		disableESP()
		espBtn.Text = "Ligar ESP"
	end
end)

-- ===== TECLA B (MOSTRAR / ESCONDER GUI) =====
UserInputService.InputBegan:Connect(function(input, gp)
	if gp then return end
	if input.KeyCode == Enum.KeyCode.B then
		gui.Enabled = not gui.Enabled
	end
end)
