--[[
                                              
 /$$                                              
| $$                                              Dumper v1
| $$       /$$   /$$ /$$$$$$$   /$$$$$$   /$$$$$$ 
| $$      | $$  | $$| $$__  $$ |____  $$ /$$__  $$
| $$      | $$  | $$| $$  \ $$  /$$$$$$$| $$  \__/ 
| $$      | $$  | $$| $$  | $$ /$$__  $$| $$      
| $$$$$$$$|  $$$$$$/| $$  | $$|  $$$$$$$| $$      
|________/ \______/ |__/  |__/ \_______/|__/      
                                                  

     Discord: https://discord.com/invite/j368aNjEvx 
]]--

-- Services
local Players = game:GetService("Players")
local Lighting = game:GetService("Lighting")
local CoreGui = game:GetService("CoreGui")

-- Variables
local v1 = Players.LocalPlayer
local v2 = v1:WaitForChild("Backpack")
task.wait(1)

-- Remove UI anterior se existir
local v4 = CoreGui:FindFirstChild("CLTUI")
if v4 then
    v4:Destroy()
end

-- Configurações de Lighting para FPS
Lighting.GlobalShadows = false
Lighting.EnvironmentDiffuseScale = 0
Lighting.EnvironmentSpecularScale = 0

-- Desabilitar efeitos de pós-processamento
local v6 = Lighting:GetChildren()
for _, Lighting_child1 in ipairs(v6) do
    if Lighting_child1:IsA("PostEffect") then
        Lighting_child1.Enabled = false
    end
end

-- Desabilitar ParticleEmitters
local v10 = workspace:GetDescendants()
for _, workspace_desc1 in ipairs(v10) do
    if workspace_desc1:IsA("ParticleEmitter") or workspace_desc1:IsA("Trail") or workspace_desc1:IsA("Beam") then
        workspace_desc1.Enabled = false
    end
end

-- Remover acessórios do personagem
local function RemoveAccessories(character)
    if not character then return end
    local accessories = character:GetChildren()
    for _, item in ipairs(accessories) do
        if item:IsA("Accessory") then
            item:Destroy()
        end
    end
end

-- Remover acessórios iniciais
if v1.Character then
    RemoveAccessories(v1.Character)
end

-- Prevenir novos acessórios
local v25 = v1.Character.ChildAdded:Connect(function(child)
    if child:IsA("Accessory") then
        child:Destroy()
    end
end)

-- Remover acessórios quando personagem respawnar
v1.CharacterAdded:Connect(function(character)
    RemoveAccessories(character)
    character.ChildAdded:Connect(function(child)
        if child:IsA("Accessory") then
            child:Destroy()
        end
    end)
end)

-- Otimizar Humanoids
local v62 = workspace.DescendantAdded:Connect(function(descendant)
    if descendant:IsA("Humanoid") then
        descendant.DisplayDistanceType = Enum.HumanoidDisplayDistanceType.None
    end
end)

-- Criar GUI
local v63 = Instance.new("ScreenGui")
v63.Name = "CLTUI"
v63.Parent = CoreGui
v63.ResetOnSpawn = false
v63.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

local v64 = Instance.new("Frame")
v64.Parent = v63
v64.Size = UDim2.new(0, 240, 0, 120)
v64.Position = UDim2.new(0.5, -120, 0.5, -60)
v64.BackgroundColor3 = Color3.fromRGB(75, 0, 130)
v64.BorderSizePixel = 0
v64.Active = true
v64.Draggable = true

local v65 = Instance.new("UICorner", v64)
v65.CornerRadius = UDim.new(0, 15)

-- Gradiente roxo
local gradient = Instance.new("UIGradient", v64)
gradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(138, 43, 226)),
    ColorSequenceKeypoint.new(0.5, Color3.fromRGB(75, 0, 130)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(123, 31, 162))
})
gradient.Rotation = 45

-- Título
local v66 = Instance.new("TextLabel")
v66.Parent = v64
v66.Size = UDim2.new(1, -40, 0, 30)
v66.Position = UDim2.new(0, 10, 0, 8)
v66.BackgroundTransparency = 1
v66.Text = "CLT 👑"
v66.Font = Enum.Font.GothamBlack
v66.TextSize = 18
v66.TextColor3 = Color3.new(1, 1, 1)
v66.TextXAlignment = Enum.TextXAlignment.Left

-- Botão FPS Devour
local v67 = Instance.new("TextButton")
v67.Parent = v64
v67.Size = UDim2.new(1, -30, 0, 45)
v67.Position = UDim2.new(0, 15, 0, 55)
v67.BackgroundColor3 = Color3.fromRGB(148, 0, 211)
v67.Text = "FPS Devour"
v67.Font = Enum.Font.GothamBold
v67.TextSize = 14
v67.TextColor3 = Color3.new(1, 1, 1)
v67.AutoButtonColor = true

local v68 = Instance.new("UICorner", v67)
v68.CornerRadius = UDim.new(0, 12)

-- Brilho no botão
local btnStroke = Instance.new("UIStroke", v67)
btnStroke.Color = Color3.fromRGB(255, 255, 255)
btnStroke.Thickness = 1
btnStroke.Transparency = 0.7

-- Funcionalidade do botão
local v69 = v67.MouseButton1Click:Connect(function()
    v67.Text = "WORKING..."
    v67.AutoButtonColor = false
    
    pcall(function()
        local character = v1.Character
        if not character then
            v67.Text = "ERROR"
            task.wait(2)
            v67.Text = "FPS Devour"
            v67.AutoButtonColor = true
            return
        end
        
        local v90 = character:FindFirstChildOfClass("Humanoid")
        if not v90 then
            v67.Text = "ERROR"
            task.wait(2)
            v67.Text = "FPS Devour"
            v67.AutoButtonColor = true
            return
        end
        
        -- Procurar Quantum Cloner
        local v92 = v2:FindFirstChild("Quantum Cloner")
        if not v92 then
            v67.Text = "NO TOOL"
            task.wait(2)
            v67.Text = "FPS Devour"
            v67.AutoButtonColor = true
            return
        end
        
        -- Equipar ferramenta
        v90:EquipTool(v92)
        task.wait(0.1)
        
        -- Mover todas as ferramentas para o personagem
        local v94 = v2:GetChildren()
        for _, v1_child1 in ipairs(v94) do
            if v1_child1:IsA("Tool") then
                v1_child1.Parent = character
            end
        end
        
        task.wait(0.1)
        
        -- Ativar ferramenta
        if v92 and v92:IsA("Tool") then
            v92:Activate()
        end
        
        task.delay(0.5, function()
            v67.Text = "✓ DONE!"
            task.wait(2)
            v67.Text = "FPS Devour"
            v67.AutoButtonColor = true
        end)
    end)
end)

-- Botão de minimizar/maximizar (traço)
local minimized = false
local closeBtn = Instance.new("TextButton")
closeBtn.Parent = v64
closeBtn.Size = UDim2.new(0, 25, 0, 25)
closeBtn.Position = UDim2.new(1, -30, 0, 5)
closeBtn.BackgroundColor3 = Color3.fromRGB(148, 0, 211)
closeBtn.Text = "—"
closeBtn.Font = Enum.Font.GothamBold
closeBtn.TextSize = 16
closeBtn.TextColor3 = Color3.new(1, 1, 1)

local closeBtnCorner = Instance.new("UICorner", closeBtn)
closeBtnCorner.CornerRadius = UDim.new(0, 8)

local closeBtnStroke = Instance.new("UIStroke", closeBtn)
closeBtnStroke.Color = Color3.fromRGB(255, 255, 255)
closeBtnStroke.Thickness = 1
closeBtnStroke.Transparency = 0.7

closeBtn.MouseButton1Click:Connect(function()
    minimized = not minimized
    
    if minimized then
        -- Minimizar
        v64:TweenSize(UDim2.new(0, 240, 0, 40), Enum.EasingDirection.Out, Enum.EasingStyle.Quad, 0.3, true)
        v67.Visible = false
    else
        -- Maximizar
        v64:TweenSize(UDim2.new(0, 240, 0, 120), Enum.EasingDirection.Out, Enum.EasingStyle.Quad, 0.3, true)
        v67.Visible = true
    end
end)

print("CLT 👑 Loaded!")
