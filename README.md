-- AUTO MENU ALL-IN-ONE
-- Cole APENAS este script em ServerScriptService

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

-- RemoteEvent
local event = ReplicatedStorage:FindFirstChild("AutoMenuEvent")
if not event then
	event = Instance.new("RemoteEvent")
	event.Name = "AutoMenuEvent"
	event.Parent = ReplicatedStorage
end

-- ======================
-- SERVER LOGIC
-- ======================

local state = {}

local function getNearestMob(player)
	local char = player.Character
	if not char then return end

	local root = char:FindFirstChild("HumanoidRootPart")
	if not root then return end

	local closest, dist = nil, math.huge
	for _, mob in ipairs(workspace.Mobs:GetChildren()) do
		if mob:FindFirstChild("Humanoid") and mob.Humanoid.Health > 0 then
			local mroot = mob:FindFirstChild("HumanoidRootPart")
			if mroot then
				local d = (root.Position - mroot.Position).Magnitude
				if d < dist then
					dist = d
					closest = mob
				end
			end
		end
	end
	return closest
end

event.OnServerEvent:Connect(function(player, newState)
	state[player] = newState
end)

RunService.Heartbeat:Connect(function()
	for player, s in pairs(state) do
		local char = player.Character
		if not char then continue end

		local root = char:FindFirstChild("HumanoidRootPart")
		if not root then continue end

		local mob = getNearestMob(player)
		if not mob then continue end

		local hum = mob:FindFirstChild("Humanoid")
		local mroot = mob:FindFirstChild("HumanoidRootPart")
		if not hum or not mroot then continue end

		if s.AutoPlay then
			root.CFrame = mroot.CFrame * CFrame.new(0, 0, -3)
			hum:TakeDamage(20)
		end

		if s.AutoFarm then
			hum:TakeDamage(35)
		end

		if s.AutoKill then
			hum.Health = 0
		end
	end
end)

Players.PlayerRemoving:Connect(function(p)
	state[p] = nil
end)

-- ======================
-- CLIENT MENU (AUTO INJECT)
-- ======================

local function injectMenu(player)
	local gui = Instance.new("ScreenGui")
	gui.Name = "AutoMenu"
	gui.ResetOnSpawn = false
	gui.Parent = player:WaitForChild("PlayerGui")

	local localScript = Instance.new("LocalScript")
	localScript.Parent = gui

	localScript.Source = [[
		local RS = game:GetService("ReplicatedStorage")
		local event = RS:WaitForChild("AutoMenuEvent")

		local state = {
			AutoPlay = false,
			AutoFarm = false,
			AutoKill = false
		}

		local frame = Instance.new("Frame", script.Parent)
		frame.Size = UDim2.new(0, 260, 0, 220)
		frame.Position = UDim2.new(0, 20, 0.5, -110)
		frame.BackgroundColor3 = Color3.fromRGB(25,25,25)
		frame.BorderSizePixel = 0

		local title = Instance.new("TextLabel", frame)
		title.Size = UDim2.new(1,0,0,40)
		title.Text = "AUTO MENU"
		title.TextColor3 = Color3.new(1,1,1)
		title.BackgroundTransparency = 1
		title.Font = Enum.Font.SourceSansBold
		title.TextSize = 20

		local function button(text, y, key)
			local b = Instance.new("TextButton", frame)
			b.Size = UDim2.new(1,-20,0,40)
			b.Position = UDim2.new(0,10,0,y)
			b.BackgroundColor3 = Color3.fromRGB(45,45,45)
			b.TextColor3 = Color3.new(1,1,1)
			b.Text = text .. " [OFF]"
			b.Font = Enum.Font.SourceSans
			b.TextSize = 16

			b.MouseButton1Click:Connect(function()
				state[key] = not state[key]
				b.Text = text .. (state[key] and " [ON]" or " [OFF]")
				event:FireServer(state)
			end)
		end

		button("Auto Play", 50, "AutoPlay")
		button("Auto Farm", 100, "AutoFarm")
		button("Auto Kill", 150, "AutoKill")
	]]
end

Players.PlayerAdded:Connect(injectMenu)
for _, p in ipairs(Players:GetPlayers()) do
	injectMenu(p)
end
