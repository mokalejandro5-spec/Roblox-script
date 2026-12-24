-- Script en ServerScriptService (solo para tu propio juego)
local Players = game:GetService("Players")
local RS = game:GetService("ReplicatedStorage")
local StarterPlayer = game:GetService("StarterPlayer")

local TODOS = true -- false = solo ADMINS y el dueño del juego
local ADMINS = { [123456789] = true } -- tu UserId
local SPEED, JUMP = 60, 120
local ACCIONES = { Speed = true, Jump = true, Fly = true }

local remote = Instance.new("RemoteEvent")
remote.Name = "AdminPanel"
remote.Parent = RS

local ultimoUso = {}

local function permitido(p)
	return TODOS or ADMINS[p.UserId] == true
		or (game.CreatorType == Enum.CreatorType.User and p.UserId == game.CreatorId)
end

local function actualizarEtiqueta(p, char)
	local head = char:WaitForChild("Head", 5)
	if not head then return end
	local anterior = head:FindFirstChild("FlyTag")
	if anterior then anterior:Destroy() end
	if not p:GetAttribute("Fly") then return end

	local tag = Instance.new("BillboardGui")
	tag.Name = "FlyTag"
	tag.Size = UDim2.fromOffset(120, 30)
	tag.StudsOffset = Vector3.new(0, 2.5, 0)
	tag.MaxDistance = 150

	local label = Instance.new("TextLabel")
	label.Size = UDim2.fromScale(1, 1)
	label.BackgroundTransparency = 1
	label.TextColor3 = Color3.fromRGB(255, 40, 60)
	label.TextStrokeTransparency = 0
	label.Font = Enum.Font.GothamBold
	label.TextSize = 16
	label.Text = "VOLANDO"
	label.Parent = tag

	tag.Parent = head
end

local function aplicar(p)
	local char = p.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if not hum then return end
	hum.UseJumpPower = true
	hum.WalkSpeed = p:GetAttribute("Speed") and SPEED or StarterPlayer.CharacterWalkSpeed
	hum.JumpPower = p:GetAttribute("Jump") and JUMP or StarterPlayer.CharacterJumpPower
	task.spawn(actualizarEtiqueta, p, char)
end

local function preparar(p)
	p:SetAttribute("IsAdmin", permitido(p))
	p.CharacterAdded:Connect(function(char)
		char:WaitForChild("Humanoid")
		task.defer(aplicar, p)
	end)
	if p.Character then task.defer(aplicar, p) end
end

Players.PlayerAdded:Connect(preparar)
for _, p in Players:GetPlayers() do task.spawn(preparar, p) end
Players.PlayerRemoving:Connect(function(p) ultimoUso[p] = nil end)

remote.OnServerEvent:Connect(function(p, accion)
	if not permitido(p) or type(accion) ~= "string" or not ACCIONES[accion] then return end
	if os.clock() - (ultimoUso[p] or 0) < 0.25 then return end
	ultimoUso[p] = os.clock()
	p:SetAttribute(accion, not p:GetAttribute(accion))
	aplicar(p)
end)
