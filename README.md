-- DK | HUB - SCRIPT ANTERIOR
-- PC + MOBILE

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local player = Players.LocalPlayer

local ICONS = "rbxassetid://3926305904"

------------------------------------------------
-- GUI
------------------------------------------------
local gui = Instance.new("ScreenGui")
gui.Name = "DK_HUB"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

------------------------------------------------
-- DRAG FUNCTION (PC + MOBILE)
------------------------------------------------
local function dragify(handle, target)
	local dragging = false
	local dragStart, startPos

	handle.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragStart = input.Position
			startPos = target.Position

			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
				end
			end)
		end
	end)

	UIS.InputChanged:Connect(function(input)
		if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
		or input.UserInputType == Enum.UserInputType.Touch) then
			local delta = input.Position - dragStart
			target.Position = UDim2.new(
				startPos.X.Scale,
				startPos.X.Offset + delta.X,
				startPos.Y.Scale,
				startPos.Y.Offset + delta.Y
			)
		end
	end)
end

------------------------------------------------
-- MAIN FRAME
------------------------------------------------
local main = Instance.new("Frame")
main.Size = UDim2.new(0, 460, 0, 280)
main.Position = UDim2.new(0.5, -230, 0.5, -140)
main.BackgroundColor3 = Color3.fromRGB(24,24,24)
main.BorderSizePixel = 0
main.Active = true
main.Parent = gui
Instance.new("UICorner", main).CornerRadius = UDim.new(0,16)

------------------------------------------------
-- TOP BAR
------------------------------------------------
local top = Instance.new("Frame")
top.Size = UDim2.new(1, 0, 0, 46)
top.BackgroundColor3 = Color3.fromRGB(30,30,30)
top.BorderSizePixel = 0
top.Parent = main
Instance.new("UICorner", top).CornerRadius = UDim.new(0,16)

dragify(top, main)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -60, 1, 0)
title.Position = UDim2.new(0, 14, 0, 0)
title.BackgroundTransparency = 1
title.Text = "DK | HUB"
title.Font = Enum.Font.GothamBold
title.TextSize = 16
title.TextColor3 = Color3.fromRGB(255,255,255)
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = top

local minimize = Instance.new("TextButton")
minimize.Size = UDim2.new(0, 46, 1, 0)
minimize.Position = UDim2.new(1, -46, 0, 0)
minimize.BackgroundTransparency = 1
minimize.Text = "—"
minimize.Font = Enum.Font.GothamBold
minimize.TextSize = 22
minimize.TextColor3 = Color3.fromRGB(255,255,255)
minimize.Parent = top

------------------------------------------------
-- SIDEBAR
------------------------------------------------
local sidebar = Instance.new("Frame")
sidebar.Size = UDim2.new(0, 56, 1, -46)
sidebar.Position = UDim2.new(0, 0, 0, 46)
sidebar.BackgroundColor3 = Color3.fromRGB(18,18,18)
sidebar.BorderSizePixel = 0
sidebar.Parent = main
Instance.new("UICorner", sidebar).CornerRadius = UDim.new(0,16)

------------------------------------------------
-- CONTENT
------------------------------------------------
local content = Instance.new("Frame")
content.Size = UDim2.new(1, -56, 1, -46)
content.Position = UDim2.new(0, 56, 0, 46)
content.BackgroundTransparency = 1
content.Parent = main

local homePage = Instance.new("Frame")
homePage.Size = UDim2.new(1,0,1,0)
homePage.BackgroundTransparency = 1
homePage.Parent = content

local settingsPage = Instance.new("Frame")
settingsPage.Size = UDim2.new(1,0,1,0)
settingsPage.BackgroundTransparency = 1
settingsPage.Visible = false
settingsPage.Parent = content

------------------------------------------------
-- HOME BUTTON
------------------------------------------------
local homeBtn = Instance.new("ImageButton")
homeBtn.Size = UDim2.new(1,0,0,56)
homeBtn.BackgroundTransparency = 1
homeBtn.Parent = sidebar

local homeIcon = Instance.new("ImageLabel")
homeIcon.Size = UDim2.new(0,26,0,26)
homeIcon.Position = UDim2.new(0.5,-13,0.5,-13)
homeIcon.BackgroundTransparency = 1
homeIcon.Image = ICONS
homeIcon.ImageRectOffset = Vector2.new(964,204)
homeIcon.ImageRectSize = Vector2.new(36,36)
homeIcon.Parent = homeBtn

------------------------------------------------
-- SETTINGS BUTTON (ÍCONE ANTERIOR)
------------------------------------------------
local setBtn = Instance.new("ImageButton")
setBtn.Size = UDim2.new(1,0,0,56)
setBtn.Position = UDim2.new(0,0,0,56)
setBtn.BackgroundTransparency = 1
setBtn.Parent = sidebar

local gearIcon = Instance.new("ImageLabel")
gearIcon.Size = UDim2.new(0,26,0,26)
gearIcon.Position = UDim2.new(0.5,-13,0.5,-13)
gearIcon.BackgroundTransparency = 1
gearIcon.Image = ICONS
gearIcon.ImageRectOffset = Vector2.new(324,364)
gearIcon.ImageRectSize = Vector2.new(36,36)
gearIcon.Parent = setBtn

------------------------------------------------
-- SETTINGS: COMPACT MODE
------------------------------------------------
local compact = false

local compactBtn = Instance.new("TextButton")
compactBtn.Size = UDim2.new(0,180,0,40)
compactBtn.Position = UDim2.new(0,20,0,20)
compactBtn.Text = "Modo Compacto"
compactBtn.Font = Enum.Font.GothamBold
compactBtn.TextSize = 14
compactBtn.TextColor3 = Color3.fromRGB(255,255,255)
compactBtn.BackgroundColor3 = Color3.fromRGB(40,40,40)
compactBtn.BorderSizePixel = 0
compactBtn.Parent = settingsPage
Instance.new("UICorner", compactBtn).CornerRadius = UDim.new(0,12)

compactBtn.MouseButton1Click:Connect(function()
	compact = not compact
	if compact then
		main.Size = UDim2.new(0,380,0,230)
	else
		main.Size = UDim2.new(0,460,0,280)
	end
end)

------------------------------------------------
-- TAB LOGIC
------------------------------------------------
homeBtn.MouseButton1Click:Connect(function()
	homePage.Visible = true
	settingsPage.Visible = false
end)

setBtn.MouseButton1Click:Connect(function()
	homePage.Visible = false
	settingsPage.Visible = true
end)

------------------------------------------------
-- DK MINIMIZED
------------------------------------------------
local mini = Instance.new("TextButton")
mini.Size = UDim2.new(0,46,0,46)
mini.Position = UDim2.new(0.5,-23,0.8,0)
mini.BackgroundColor3 = Color3.fromRGB(32,32,32)
mini.Text = "DK"
mini.Font = Enum.Font.GothamBold
mini.TextSize = 16
mini.TextColor3 = Color3.fromRGB(255,255,255)
mini.BorderSizePixel = 0
mini.Visible = false
mini.Active = true
mini.Parent = gui
Instance.new("UICorner", mini).CornerRadius = UDim.new(0,14)

dragify(mini, mini)

------------------------------------------------
-- MINIMIZE LOGIC
------------------------------------------------
minimize.MouseButton1Click:Connect(function()
	main.Visible = false
	mini.Visible = true
end)

mini.MouseButton1Click:Connect(function()
	main.Visible = true
	mini.Visible = false
end)

------------------------------------------------
-- FORCE ROUND ALL BORDERS (VERSÃO ANTERIOR)
------------------------------------------------
local function roundAll(frame, radius)
	for _,v in pairs(frame:GetDescendants()) do
		if v:IsA("Frame") or v:IsA("TextButton") or v:IsA("ImageButton") then
			if not v:FindFirstChild("UICorner") then
				Instance.new("UICorner", v).CornerRadius = UDim.new(0, radius)
			end
		end
	end
end

roundAll(main, 16)
roundAll(mini, 14)
