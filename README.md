-- // Serviços
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- // Variáveis
local isWalking = false
local walkSpeed = 20 -- Velocidade padrão
local noclipActive = false

-- // Função para garantir personagem pronto
local function getCharacter()
	local char = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
	while not char:FindFirstChild("HumanoidRootPart") do task.wait() end
	return char
end

-- // GUI Principal
local ScreenGui = Instance.new("ScreenGui", LocalPlayer:WaitForChild("PlayerGui"))
ScreenGui.Name = "HubCatGUI"
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.ResetOnSpawn = false

-- // Tela de Senha
local PasswordFrame = Instance.new("Frame", ScreenGui)
PasswordFrame.Size = UDim2.new(0, 250, 0, 120)
PasswordFrame.Position = UDim2.new(0.5, -125, 0.5, -60)
PasswordFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
PasswordFrame.Active = true
PasswordFrame.Draggable = true
Instance.new("UICorner", PasswordFrame).CornerRadius = UDim.new(0, 8)

local PasswordLabel = Instance.new("TextLabel", PasswordFrame)
PasswordLabel.Size = UDim2.new(1, 0, 0, 30)
PasswordLabel.Text = "Digite a senha para abrir o HubCat"
PasswordLabel.Font = Enum.Font.GothamBold
PasswordLabel.TextSize = 14
PasswordLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
PasswordLabel.BackgroundTransparency = 1

local PasswordBox = Instance.new("TextBox", PasswordFrame)
PasswordBox.Size = UDim2.new(0.9, 0, 0, 30)
PasswordBox.Position = UDim2.new(0.05, 0, 0.45, 0)
PasswordBox.PlaceholderText = "Senha"
PasswordBox.Text = ""
PasswordBox.Font = Enum.Font.Gotham
PasswordBox.TextSize = 16
PasswordBox.TextColor3 = Color3.fromRGB(0, 0, 0)
PasswordBox.BackgroundColor3 = Color3.fromRGB(240, 240, 240)
Instance.new("UICorner", PasswordBox).CornerRadius = UDim.new(0, 6)

local SubmitButton = Instance.new("TextButton", PasswordFrame)
SubmitButton.Size = UDim2.new(0.6, 0, 0, 30)
SubmitButton.Position = UDim2.new(0.2, 0, 0.75, 0)
SubmitButton.Text = "Entrar"
SubmitButton.Font = Enum.Font.GothamBold
SubmitButton.TextSize = 16
SubmitButton.TextColor3 = Color3.fromRGB(255, 255, 255)
SubmitButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
Instance.new("UICorner", SubmitButton).CornerRadius = UDim.new(0, 6)

-- // Menu Principal (oculto até senha correta)
local MainFrame = Instance.new("Frame", ScreenGui)
MainFrame.Size = UDim2.new(0, 180, 0, 220)
MainFrame.Position = UDim2.new(0.4, 0, 0.4, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Visible = false
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 8)

local Title = Instance.new("TextLabel", MainFrame)
Title.Size = UDim2.new(1, 0, 0, 30)
Title.BackgroundTransparency = 1
Title.Text = "HubCat"
Title.Font = Enum.Font.GothamBold
Title.TextSize = 22
Title.TextColor3 = Color3.fromRGB(255, 255, 255)

local SpeedBox = Instance.new("TextBox", MainFrame)
SpeedBox.Size = UDim2.new(0.8, 0, 0, 30)
SpeedBox.Position = UDim2.new(0.1, 0, 0.25, 0)
SpeedBox.PlaceholderText = "Velocidade (padrão: 20)"
SpeedBox.Text = ""
SpeedBox.Font = Enum.Font.Gotham
SpeedBox.TextSize = 16
SpeedBox.TextColor3 = Color3.fromRGB(0, 0, 0)
SpeedBox.BackgroundColor3 = Color3.fromRGB(240, 240, 240)
Instance.new("UICorner", SpeedBox).CornerRadius = UDim.new(0, 6)

local TeleButton = Instance.new("TextButton", MainFrame)
TeleButton.Size = UDim2.new(0.8, 0, 0, 30)
TeleButton.Position = UDim2.new(0.1, 0, 0.45, 0)
TeleButton.Text = "Ativar Teleguiado"
TeleButton.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
TeleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
TeleButton.Font = Enum.Font.Gotham
TeleButton.TextSize = 16
Instance.new("UICorner", TeleButton).CornerRadius = UDim.new(0, 6)

local NoclipButton = Instance.new("TextButton", MainFrame)
NoclipButton.Size = UDim2.new(0.8, 0, 0, 30)
NoclipButton.Position = UDim2.new(0.1, 0, 0.625, 0)
NoclipButton.Text = "Ativar Noclip"
NoclipButton.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
NoclipButton.TextColor3 = Color3.fromRGB(255, 255, 255)
NoclipButton.Font = Enum.Font.Gotham
NoclipButton.TextSize = 16
Instance.new("UICorner", NoclipButton).CornerRadius = UDim.new(0, 6)

local CloseButton = Instance.new("TextButton", MainFrame)
CloseButton.Size = UDim2.new(0.8, 0, 0, 30)
CloseButton.Position = UDim2.new(0.1, 0, 0.80, 0)
CloseButton.Text = "Fechar Menu"
CloseButton.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
CloseButton.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseButton.Font = Enum.Font.Gotham
CloseButton.TextSize = 16
Instance.new("UICorner", CloseButton).CornerRadius = UDim.new(0, 6)

local ReopenButton = Instance.new("ImageButton", ScreenGui)
ReopenButton.Size = UDim2.new(0, 40, 0, 40)
ReopenButton.Position = UDim2.new(0, 20, 1, -60)
ReopenButton.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
ReopenButton.Image = "rbxassetid://11917032976"
ReopenButton.Visible = false
Instance.new("UICorner", ReopenButton).CornerRadius = UDim.new(1, 0)

-- // Título Rainbow
task.spawn(function()
	while true do
		for h = 0, 1, 0.01 do
			Title.TextColor3 = Color3.fromHSV(h, 1, 1)
			task.wait(0.03)
		end
	end
end)

-- // Verificação de senha
local senhaCorreta = "CAT"
SubmitButton.MouseButton1Click:Connect(function()
	if PasswordBox.Text == senhaCorreta then
		PasswordFrame:Destroy()
		MainFrame.Visible = true
	else
		PasswordBox.Text = ""
		PasswordBox.PlaceholderText = "Senha incorreta"
	end
end)

-- // Ativar/desativar Teleguiado com leitura da velocidade, animações e transparência
TeleButton.MouseButton1Click:Connect(function()
	isWalking = not isWalking
	TeleButton.Text = isWalking and "Desativar Teleguiado" or "Ativar Teleguiado"

	local char = getCharacter()
	local animateScript = char:FindFirstChild("Animate")

	if isWalking then
		local inputSpeed = tonumber(SpeedBox.Text)
		if inputSpeed and inputSpeed > 0 then
			walkSpeed = inputSpeed
		else
			walkSpeed = 20
			SpeedBox.Text = ""
			SpeedBox.PlaceholderText = "Inválido! Usando 20"
		end

		-- Desativa animações
		if animateScript then
			animateScript.Disabled = true
		end

		-- Transparência leve nos modelos
		for _, part in pairs(char:GetDescendants()) do
			if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
				part.Transparency = 0.4
			end
		end
	else
		-- Reativa animações
		if animateScript then
			animateScript.Disabled = false
		end

		-- Restaura transparência
		for _, part in pairs(char:GetDescendants()) do
			if part:IsA("BasePart") then
				part.Transparency = 0
			end
		end
	end
end)

-- // Ativar/desativar Noclip
NoclipButton.MouseButton1Click:Connect(function()
	noclipActive = not noclipActive
	NoclipButton.Text = noclipActive and "Desativar Noclip" or "Ativar Noclip"
end)

-- // Movimento Teleguiado + Noclip
RunService.Stepped:Connect(function()
	if noclipActive then
		local char = LocalPlayer.Character
		if char then
			for _, part in ipairs(char:GetDescendants()) do
				if part:IsA("BasePart") then
					part.CanCollide = false
				end
			end
		end
	end
end)

RunService.RenderStepped:Connect(function()
	if isWalking then
		local char = getCharacter()
		local hrp = char:FindFirstChild("HumanoidRootPart")
		if hrp then
			hrp.Velocity = Camera.CFrame.LookVector * walkSpeed
		end
	end
end)

-- // Fechar o menu principal
CloseButton.MouseButton1Click:Connect(function()
	MainFrame.Visible = false
	ReopenButton.Visible = true
end)

-- // Reabrir menu
ReopenButton.MouseButton1Click:Connect(function()
	MainFrame.Visible = true
	ReopenButton.Visible = false
end)
