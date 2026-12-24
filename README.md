local function updateTag(p)
	local char = p.Character
	local head = char and char:WaitForChild("Head", 5)
	if not head then return end

	local old = head:FindFirstChild("FlyTag")
	if old then old:Destroy() end
	if not p:GetAttribute("Fly") then return end

	local tag = Instance.new("BillboardGui")
	tag.Name = "FlyTag"
	tag.Size = UDim2.fromOffset(120, 30)
	tag.StudsOffset = Vector3.new(0, 2.5, 0)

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

  task.spawn(updateTag, p)
