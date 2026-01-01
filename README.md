--// Painel Hub Roblox
local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local player = Players.LocalPlayer

--// ScreenGui
local gui = Instance.new("ScreenGui")
gui.Name = "HubPanel"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

--// Função de arrastar
local function makeDraggable(frame)
	local dragging, dragInput, startPos, startFramePos

	frame.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			dragging = true
			startPos = input.Position
			startFramePos = frame.Position

			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
				end
			end)
		end
	end)

	frame.InputChanged:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseMovement then
			dragInput = input
		end
	end)

	UIS.InputChanged:Connect(function(input)
		if input == dragInput and dragging then
			local delta = input.Position - startPos
			frame.Position = UDim2.new(
				startFramePos.X.Scale,
				startFramePos.X.Offset + delta.X,
				startFramePos.Y.Scale,
				startFramePos.Y.Offset + delta.Y
			)
		end
	end)
end

--// Painel principal
local main = Instance.new("Frame")
main.Size = UDim2.new(0, 300, 0, 320)
main.Position = UDim2.new(0.5, -150, 0.5, -160)
main.BackgroundColor3 = Color3.fromRGB(25,25,25)
main.BorderSizePixel = 0
main.Parent = gui
makeDraggable(main)

--// Título
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -40, 0, 40)
title.Position = UDim2.new(0, 10, 0, 0)
title.Text = "Hub Panel"
title.TextColor3 = Color3.new(1,1,1)
title.BackgroundTransparency = 1
title.Font = Enum.Font.GothamBold
title.TextSize = 18
title.Parent = main

--// Botão fechar (X)
local close = Instance.new("TextButton")
close.Size = UDim2.new(0, 40, 0, 40)
close.Position = UDim2.new(1, -40, 0, 0)
close.Text = "X"
close.TextColor3 = Color3.new(1,1,1)
close.BackgroundColor3 = Color3.fromRGB(170, 0, 0)
close.Font = Enum.Font.GothamBold
close.TextSize = 18
close.Parent = main

--// Container dos botões
local list = Instance.new("UIListLayout")
list.Padding = UDim.new(0, 8)

local holder = Instance.new("Frame")
holder.Size = UDim2.new(1, -20, 1, -50)
holder.Position = UDim2.new(0, 10, 0, 45)
holder.BackgroundTransparency = 1
holder.Parent = main
list.Parent = holder

--// Função criar botão
local function createButton(text, callback)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(1, 0, 0, 40)
	btn.Text = text
	btn.BackgroundColor3 = Color3.fromRGB(40,40,40)
	btn.TextColor3 = Color3.new(1,1,1)
	btn.Font = Enum.Font.Gotham
	btn.TextSize = 14
	btn.Parent = holder

	btn.MouseButton1Click:Connect(callback)
end

--// Botões dos hubs
createButton("Gravity Hub", function()
	loadstring(game:HttpGet("https://raw.githubusercontent.com/Dev-GravityHub/BloxFruit/refs/heads/main/Main.lua"))()
end)

createButton("Quantum Hub", function()
	loadstring(game:HttpGet("https://raw.githubusercontent.com/flazhy/QuantumOnyx/refs/heads/main/QuantumOnyx.lua"))()
end)

createButton("Xeter Hub", function()
	loadstring(game:HttpGet("https://raw.githubusercontent.com/TlDinhKhoi/Xeter/refs/heads/main/Main.lua"))()
end)

createButton("Tsuo Hub", function()
	loadstring(game:HttpGet("https://raw.githubusercontent.com/Tsuo7/TsuoHub/main/Tsuoscripts"))()
end)

createButton("DatThg", function()
	loadstring(game:HttpGet("https://raw.githubusercontent.com/LuaCrack/DatThg/refs/heads/main/DatThgV2"))()
end)

createButton("Blue Hub", function()
	loadstring(game:HttpGet("https://raw.githubusercontent.com/Dev-BlueX/BlueX-Hub/refs/heads/main/Main.lua"))()
end)

--// Quadrado "Nou"
local nou = Instance.new("TextButton")
nou.Size = UDim2.new(0, 70, 0, 70)
nou.Position = UDim2.new(0, 20, 0.5, -35)
nou.Text = "Nou"
nou.Visible = false
nou.BackgroundColor3 = Color3.fromRGB(30,30,30)
nou.TextColor3 = Color3.new(1,1,1)
nou.Font = Enum.Font.GothamBold
nou.TextSize = 16
nou.Parent = gui
makeDraggable(nou)

--// Fechar painel
close.MouseButton1Click:Connect(function()
	main.Visible = false
	nou.Visible = true
end)

--// Reabrir painel
nou.MouseButton1Click:Connect(function()
	main.Visible = true
	nou.Visible = false
end)
