--[[
    MM2 STYLE - PAINEL DE CONTROLE
    LocalScript
    Coloque em:
    StarterPlayer > StarterPlayerScripts

    Compatível com PC e celular.

    IMPORTANTE:
    - Sheriff/Murderer somente são exibidos se o servidor replicar essa informação.
    - A proteção de teste depende do servidor.
    - Não utiliza exploit, executor ou API externa.
]]

----------------------------------------------------
-- CONFIGURAÇÕES
----------------------------------------------------

local CONFIG = {
    -- Frequência padrão das atualizações.
    UpdateInterval = 0.25,

    -- Distância máxima para o ESP.
    ESPMaxDistance = 300,

    -- Mostrar distância no ESP.
    ShowDistance = true,

    -- Mostrar nomes.
    ShowNames = true,

    -- Nome do RemoteFunction que o servidor deverá criar.
    ProtectionRemoteName = "RequestTestProtection",

    -- Caminho esperado:
    -- ReplicatedStorage
    --   Remotes
    --      RequestTestProtection

    PanelSize = UDim2.fromOffset(390, 500),
}

----------------------------------------------------
-- SERVIÇOS
----------------------------------------------------

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer

----------------------------------------------------
-- VARIÁVEIS
----------------------------------------------------

local Features = {
    ESP = false,
    TestProtection = false,
}

local ESPObjects = {}
local Connections = {}

local CurrentProtectionState = false

----------------------------------------------------
-- FUNÇÕES AUXILIARES
----------------------------------------------------

local function disconnectConnection(connection)
    if connection then
        pcall(function()
            connection:Disconnect()
        end)
    end
end

local function getCharacter(player)
    if not player then
        return nil
    end

    local character = player.Character

    if character and character.Parent then
        return character
    end

    return nil
end

local function getRoot(character)
    if not character then
        return nil
    end

    return character:FindFirstChild("HumanoidRootPart")
end

local function getHumanoid(character)
    if not character then
        return nil
    end

    return character:FindFirstChildOfClass("Humanoid")
end

local function getDistance(player)
    local myCharacter = getCharacter(LocalPlayer)
    local targetCharacter = getCharacter(player)

    local myRoot = getRoot(myCharacter)
    local targetRoot = getRoot(targetCharacter)

    if not myRoot or not targetRoot then
        return nil
    end

    return (myRoot.Position - targetRoot.Position).Magnitude
end

----------------------------------------------------
-- GUI
----------------------------------------------------

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "MM2ControlPanel"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

----------------------------------------------------
-- PAINEL PRINCIPAL
----------------------------------------------------

local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = CONFIG.PanelSize
MainFrame.Position = UDim2.fromScale(0.5, 0.5)
MainFrame.AnchorPoint = Vector2.new(0.5, 0.5)
MainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
MainFrame.BorderSizePixel = 0
MainFrame.Parent = ScreenGui

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 12)
MainCorner.Parent = MainFrame

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -55, 0, 45)
Title.Position = UDim2.fromOffset(15, 0)
Title.BackgroundTransparency = 1
Title.Text = "MM2 • CONTROL PANEL"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.TextSize = 19
Title.Font = Enum.Font.GothamBold
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = MainFrame

----------------------------------------------------
-- BOTÃO FECHAR
----------------------------------------------------

local CloseButton = Instance.new("TextButton")
CloseButton.Size = UDim2.fromOffset(38, 32)
CloseButton.Position = UDim2.new(1, -45, 0, 7)
CloseButton.BackgroundColor3 = Color3.fromRGB(170, 50, 50)
CloseButton.Text = "X"
CloseButton.TextColor3 = Color3.new(1, 1, 1)
CloseButton.TextSize = 16
CloseButton.Font = Enum.Font.GothamBold
CloseButton.Parent = MainFrame

local CloseCorner = Instance.new("UICorner")
CloseCorner.CornerRadius = UDim.new(0, 8)
CloseCorner.Parent = CloseButton

----------------------------------------------------
-- BOTÃO FLUTUANTE
----------------------------------------------------

local ReopenButton = Instance.new("TextButton")
ReopenButton.Name = "ReopenButton"
ReopenButton.Size = UDim2.fromOffset(65, 65)
ReopenButton.Position = UDim2.new(1, -80, 1, -100)
ReopenButton.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
ReopenButton.Text = "MENU"
ReopenButton.TextColor3 = Color3.new(1, 1, 1)
ReopenButton.TextSize = 14
ReopenButton.Font = Enum.Font.GothamBold
ReopenButton.Visible = false
ReopenButton.Parent = ScreenGui

local ReopenCorner = Instance.new("UICorner")
ReopenCorner.CornerRadius = UDim.new(1, 0)
ReopenCorner.Parent = ReopenButton

----------------------------------------------------
-- ÁREA DE SCROLL
----------------------------------------------------

local Scroll = Instance.new("ScrollingFrame")
Scroll.Name = "Content"
Scroll.Size = UDim2.new(1, -20, 1, -60)
Scroll.Position = UDim2.fromOffset(10, 52)
Scroll.BackgroundTransparency = 1
Scroll.BorderSizePixel = 0
Scroll.ScrollBarThickness = 5
Scroll.CanvasSize = UDim2.new(0, 0, 0, 0)
Scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
Scroll.Parent = MainFrame

local Layout = Instance.new("UIListLayout")
Layout.Padding = UDim.new(0, 7)
Layout.SortOrder = Enum.SortOrder.LayoutOrder
Layout.Parent = Scroll

----------------------------------------------------
-- FUNÇÃO PARA CRIAR SEÇÕES
----------------------------------------------------

local function createSection(text)
    local label = Instance.new("TextLabel")

    label.Size = UDim2.new(1, -5, 0, 30)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextColor3 = Color3.fromRGB(190, 190, 200)
    label.TextSize = 14
    label.Font = Enum.Font.GothamBold
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = Scroll

    return label
end

----------------------------------------------------
-- FUNÇÃO PARA CRIAR BOTÕES ON/OFF
----------------------------------------------------

local function createToggle(name, callback)
    local button = Instance.new("TextButton")

    button.Size = UDim2.new(1, -5, 0, 42)
    button.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
    button.Text = name .. "  [OFF]"
    button.TextColor3 = Color3.fromRGB(235, 235, 235)
    button.TextSize = 14
    button.Font = Enum.Font.GothamMedium
    button.Parent = Scroll

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = button

    local state = false

    local function update()
        if state then
            button.Text = name .. "  [ON]"
            button.BackgroundColor3 = Color3.fromRGB(50, 120, 75)
        else
            button.Text = name .. "  [OFF]"
            button.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
        end
    end

    button.Activated:Connect(function()
        state = not state
        update()

        if callback then
            callback(state)
        end
    end)

    return button, function()
        return state
    end
end

----------------------------------------------------
-- INFORMAÇÕES DA PARTIDA
----------------------------------------------------

createSection("INFORMAÇÕES DA PARTIDA")

local InfoLabel = Instance.new("TextLabel")
InfoLabel.Size = UDim2.new(1, -5, 0, 145)
InfoLabel.BackgroundColor3 = Color3.fromRGB(35, 35, 43)
InfoLabel.TextColor3 = Color3.fromRGB(230, 230, 235)
InfoLabel.TextSize = 13
InfoLabel.Font = Enum.Font.Gotham
InfoLabel.TextXAlignment = Enum.TextXAlignment.Left
InfoLabel.TextYAlignment = Enum.TextYAlignment.Top
InfoLabel.TextWrapped = true
InfoLabel.Text = "Carregando informações..."
InfoLabel.Parent = Scroll

local InfoCorner = Instance.new("UICorner")
InfoCorner.CornerRadius = UDim.new(0, 8)
InfoCorner.Parent = InfoLabel

----------------------------------------------------
-- OBTÉM INFORMAÇÕES REPLICADAS PELO JOGO
----------------------------------------------------

local function getRoundStatus()
    -- O jogo próprio pode colocar os dados abaixo
    -- como Attributes em ReplicatedStorage.

    local status = ReplicatedStorage:GetAttribute("RoundStatus")

    if status == nil then
        status = "Aguardando..."
    end

    return tostring(status)
end

local function getRoundTime()
    local time = ReplicatedStorage:GetAttribute("RoundTime")

    if typeof(time) == "number" then
        return math.max(0, math.floor(time))
    end

    return 0
end

local function getRole(player)
    if not player then
        return nil
    end

    -- Só usa informação que o próprio jogo tenha
    -- replicado para o cliente.

    local role = player:GetAttribute("Role")

    if role == "Sheriff" or role == "Murderer" then
        return role
    end

    return nil
end

----------------------------------------------------
-- ATUALIZA INFORMAÇÕES
----------------------------------------------------

local function updateRoundInfo()
    local status = getRoundStatus()
    local timeLeft = getRoundTime()

    local alive = 0
    local eliminated = 0

    local sheriffName = "Desconhecido"
    local murdererName = "Desconhecido"

    for _, player in ipairs(Players:GetPlayers()) do
        local character = getCharacter(player)
        local humanoid = getHumanoid(character)

        if humanoid and humanoid.Health > 0 then
            alive += 1
        else
            eliminated += 1
        end

        local role = getRole(player)

        if role == "Sheriff" then
            sheriffName = player.Name
        elseif role == "Murderer" then
            murdererName = player.Name
        end
    end

    InfoLabel.Text =
        "Jogador: " .. LocalPlayer.Name ..
        "\n\nStatus: " .. status ..
        "\nJogadores vivos: " .. alive ..
        "\nJogadores eliminados: " .. eliminated ..
        "\nTempo restante: " .. timeLeft .. "s" ..
        "\n\nSheriff: " .. sheriffName ..
        "\nMurderer: " .. murdererName
end

----------------------------------------------------
-- ESP
----------------------------------------------------

local function removeESP(player)
    local data = ESPObjects[player]

    if data then
        if data.Highlight then
            data.Highlight:Destroy()
        end

        if data.Billboard then
            data.Billboard:Destroy()
        end

        ESPObjects[player] = nil
    end
end

local function getRoleText(player)
    local role = getRole(player)

    if role == "Sheriff" then
        return "SHERIFF"
    elseif role == "Murderer" then
        return "MURDERER"
    end

    return "PLAYER"
end

local function createESP(player)
    if player == LocalPlayer then
        return
    end

    local character = getCharacter(player)

    if not character then
        return
    end

    removeESP(player)

    local highlight = Instance.new("Highlight")
    highlight.Name = "MM2_ESP"
    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    highlight.FillTransparency = 0.75
    highlight.OutlineTransparency = 0.1
    highlight.Parent = character

    local billboard = Instance.new("BillboardGui")
    billboard.Name = "MM2_Name"
    billboard.Size = UDim2.fromOffset(220, 55)
    billboard.StudsOffset = Vector3.new(0, 3.2, 0)
    billboard.AlwaysOnTop = true
    billboard.Parent = character

    local text = Instance.new("TextLabel")
    text.Size = UDim2.fromScale(1, 1)
    text.BackgroundTransparency = 1
    text.TextColor3 = Color3.new(1, 1, 1)
    text.TextStrokeTransparency = 0.2
    text.TextSize = 13
    text.Font = Enum.Font.GothamBold
    text.Parent = billboard

    ESPObjects[player] = {
        Highlight = highlight,
        Billboard = billboard,
        Text = text,
    }
end

local function updateESPPlayer(player)
    if not Features.ESP then
        return
    end

    local character = getCharacter(player)

    if not character then
        removeESP(player)
        return
    end

    local data = ESPObjects[player]

    if not data then
        createESP(player)
        data = ESPObjects[player]
    end

    if not data then
        return
    end

    local distance = getDistance(player)

    if distance and distance > CONFIG.ESPMaxDistance then
        data.Highlight.Enabled = false
        data.Billboard.Enabled = false
        return
    end

    data.Highlight.Enabled = true
    data.Billboard.Enabled = true

    local role = getRole(player)

    -- A cor só muda se o jogo próprio tiver
    -- disponibilizado o papel.

    if role == "Sheriff" then
        data.Highlight.FillColor = Color3.fromRGB(60, 130, 255)
        data.Highlight.OutlineColor = Color3.fromRGB(100, 170, 255)
    elseif role == "Murderer" then
        data.Highlight.FillColor = Color3.fromRGB(220, 50, 50)
        data.Highlight.OutlineColor = Color3.fromRGB(255, 90, 90)
    else
        data.Highlight.FillColor = Color3.fromRGB(230, 230, 230)
        data.Highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
    end

    local text = player.Name

    if CONFIG.ShowNames then
        local roleText = getRoleText(player)

        text = player.Name .. " [" .. roleText .. "]"
    end

    if CONFIG.ShowDistance and distance then
        text = text .. "\n" .. math.floor(distance) .. " studs"
    end

    data.Text.Text = text
end

local function clearAllESP()
    for player in pairs(ESPObjects) do
        removeESP(player)
    end
end

local function updateAllESP()
    if not Features.ESP then
        clearAllESP()
        return
    end

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            updateESPPlayer(player)
        end
    end
end

----------------------------------------------------
-- TOGGLE ESP
----------------------------------------------------

local ESPButton = createToggle("PLAYER ESP", function(enabled)
    Features.ESP = enabled

    if not enabled then
        clearAllESP()
    else
        updateAllESP()
    end
end)

----------------------------------------------------
-- INTENSIDADE
----------------------------------------------------

createSection("INTENSIDADE")

local IntensityLabel = Instance.new("TextLabel")
IntensityLabel.Size = UDim2.new(1, -5, 0, 30)
IntensityLabel.BackgroundTransparency = 1
IntensityLabel.Text = "Intensidade: 0.25s"
IntensityLabel.TextColor3 = Color3.fromRGB(230, 230, 235)
IntensityLabel.TextSize = 13
IntensityLabel.Font = Enum.Font.GothamMedium
IntensityLabel.Parent = Scroll

local IntensitySlider = Instance.new("TextButton")
IntensitySlider.Size = UDim2.new(1, -5, 0, 38)
IntensitySlider.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
IntensitySlider.Text = "TOCAR PARA ALTERAR"
IntensitySlider.TextColor3 = Color3.new(1, 1, 1)
IntensitySlider.TextSize = 12
IntensitySlider.Font = Enum.Font.GothamMedium
IntensitySlider.Parent = Scroll

local SliderCorner = Instance.new("UICorner")
SliderCorner.CornerRadius = UDim.new(0, 8)
SliderCorner.Parent = IntensitySlider

local IntensityValues = {
    0.10,
    0.25,
    0.50,
    0.75,
    1.00
}

local IntensityIndex = 2

IntensitySlider.Activated:Connect(function()
    IntensityIndex += 1

    if IntensityIndex > #IntensityValues then
        IntensityIndex = 1
    end

    CONFIG.UpdateInterval = IntensityValues[IntensityIndex]

    IntensityLabel.Text =
        "Intensidade: " ..
        string.format("%.2f", CONFIG.UpdateInterval) ..
        "s"
end)

----------------------------------------------------
-- IMORTALIDADE DE TESTE
----------------------------------------------------

createSection("TESTES DO JOGO")

local ProtectionStatus = Instance.new("TextLabel")
ProtectionStatus.Size = UDim2.new(1, -5, 0, 35)
ProtectionStatus.BackgroundColor3 = Color3.fromRGB(35, 35, 43)
ProtectionStatus.Text = "Proteção: DESATIVADA"
ProtectionStatus.TextColor3 = Color3.fromRGB(255, 180, 180)
ProtectionStatus.TextSize = 13
ProtectionStatus.Font = Enum.Font.GothamBold
ProtectionStatus.Parent = Scroll

local ProtectionCorner = Instance.new("UICorner")
ProtectionCorner.CornerRadius = UDim.new(0, 8)
ProtectionCorner.Parent = ProtectionStatus

local ProtectionButton = createToggle(
    "IMORTALIDADE — TESTE",
    function(enabled)

        Features.TestProtection = enabled

        local remotes = ReplicatedStorage:FindFirstChild("Remotes")

        if not remotes then
            Features.TestProtection = false

            ProtectionStatus.Text =
                "Proteção: SERVIDOR NÃO CONFIGURADO"

            ProtectionStatus.TextColor3 =
                Color3.fromRGB(255, 170, 170)

            return
        end

        local remote =
            remotes:FindFirstChild(CONFIG.ProtectionRemoteName)

        if not remote or not remote:IsA("RemoteFunction") then
            Features.TestProtection = false

            ProtectionStatus.Text =
                "Proteção: REMOTE NÃO ENCONTRADO"

            ProtectionStatus.TextColor3 =
                Color3.fromRGB(255, 170, 170)

            return
        end

        local success, result = pcall(function()
            return remote:InvokeServer(enabled)
        end)

        if not success then
            CurrentProtectionState = false

            ProtectionStatus.Text =
                "Proteção: ERRO NA SOLICITAÇÃO"

            ProtectionStatus.TextColor3 =
                Color3.fromRGB(255, 170, 170)

            return
        end

        -- O cliente somente considera a proteção ativa
        -- quando o servidor confirma.

        if result == true then
            CurrentProtectionState = enabled

            if enabled then
                ProtectionStatus.Text =
                    "Proteção: ATIVA PELO SERVIDOR"

                ProtectionStatus.TextColor3 =
                    Color3.fromRGB(120, 255, 150)
            else
                ProtectionStatus.Text =
                    "Proteção: DESATIVADA"

                ProtectionStatus.TextColor3 =
                    Color3.fromRGB(255, 180, 180)
            end
        else
            CurrentProtectionState = false
            Features.TestProtection = false

            ProtectionStatus.Text =
                "Proteção: NEGADA PELO SERVIDOR"

            ProtectionStatus.TextColor3 =
                Color3.fromRGB(255, 170, 170)
        end
    end
)

----------------------------------------------------
-- STOP ALL
----------------------------------------------------

local StopAllButton = Instance.new("TextButton")
StopAllButton.Size = UDim2.new(1, -5, 0, 48)
StopAllButton.BackgroundColor3 = Color3.fromRGB(160, 45, 45)
StopAllButton.Text = "STOP ALL"
StopAllButton.TextColor3 = Color3.new(1, 1, 1)
StopAllButton.TextSize = 15
StopAllButton.Font = Enum.Font.GothamBold
StopAllButton.LayoutOrder = 999
StopAllButton.Parent = Scroll

local StopCorner = Instance.new("UICorner")
StopCorner.CornerRadius = UDim.new(0, 8)
StopCorner.Parent = StopAllButton

StopAllButton.Activated:Connect(function()

    Features.ESP = false

    clearAllESP()

    -- Desliga proteção através do servidor.
    if CurrentProtectionState then

        local remotes = ReplicatedStorage:FindFirstChild("Remotes")

        if remotes then
            local remote =
                remotes:FindFirstChild(CONFIG.ProtectionRemoteName)

            if remote and remote:IsA("RemoteFunction") then
                pcall(function()
                    remote:InvokeServer(false)
                end)
            end
        end
    end

    CurrentProtectionState = f
