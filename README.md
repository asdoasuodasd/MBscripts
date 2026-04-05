local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

-- [[ MB HUB DATABASE ]] --
local Settings = {
    Aimbot = { Enabled = false, Smooth = 0.1, Fov = 150, Part = "Head" },
    ESP = { Enabled = false, Highlight = false, Names = false, Color = Color3.fromRGB(0, 255, 255) },
    Movement = { Fly = false, Speed = 50 },
    Hitbox = { Enabled = false, Size = 15 }
}

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- FOV CIRCLE (Visual do Aimbot)
local FOVCircle = Drawing.new("Circle")
FOVCircle.Thickness = 2
FOVCircle.NumSides = 64
FOVCircle.Transparency = 1
FOVCircle.Visible = false

local Window = Rayfield:CreateWindow({
   Name = "MB HUB | XENO EDITION",
   LoadingTitle = "Injetando MB HUB System...",
   ConfigurationSaving = { Enabled = false }
})

local TabAim = Window:CreateTab("Combate")
local TabVis = Window:CreateTab("Visual/ESP")
local TabMisc = Window:CreateTab("Miscelânea")

-- [[ ABA COMBATE ]] --
TabAim:CreateToggle({Name = "Ativar Aimbot", CurrentValue = false, Callback = function(v) Settings.Aimbot.Enabled = v end})
TabAim:CreateDropdown({Name = "Alvo da Mira", Options = {"Head", "HumanoidRootPart"}, CurrentOption = "Head", Callback = function(v) Settings.Aimbot.Part = v end})
TabAim:CreateSlider({Name = "Suavidade (Smooth)", Range = {0.05, 1}, Increment = 0.05, CurrentValue = 0.1, Callback = function(v) Settings.Aimbot.Smooth = v end})
TabAim:CreateSlider({Name = "Raio do FOV", Range = {50, 800}, Increment = 10, CurrentValue = 150, Callback = function(v) Settings.Aimbot.Fov = v end})

-- [[ ABA VISUAL ]] --
TabVis:CreateToggle({Name = "Ativar ESP Master", CurrentValue = false, Callback = function(v) Settings.ESP.Enabled = v end})
TabVis:CreateToggle({Name = "Brilho (Highlight)", CurrentValue = false, Callback = function(v) Settings.ESP.Highlight = v end})
TabVis:CreateToggle({Name = "Nomes e Vida", CurrentValue = false, Callback = function(v) Settings.ESP.Names = v end})
TabVis:CreateColorPicker({Name = "Cor do ESP", Color = Settings.ESP.Color, Callback = function(v) Settings.ESP.Color = v end})

-- [[ ABA MISC ]] --
TabMisc:CreateToggle({Name = "Fly (Voo)", CurrentValue = false, Callback = function(v) Settings.Movement.Fly = v end})
TabMisc:CreateSlider({Name = "Velocidade do Fly", Range = {20, 300}, Increment = 10, CurrentValue = 50, Callback = function(v) Settings.Movement.Speed = v end})
TabMisc:CreateToggle({Name = "Expandir Hitbox", CurrentValue = false, Callback = function(v) Settings.Hitbox.Enabled = v end})
TabMisc:CreateSlider({Name = "Tamanho da Hitbox", Range = {2, 100}, Increment = 2, CurrentValue = 15, Callback = function(v) Settings.Hitbox.Size = v end})

-- FUNÇÃO DE ALVO PROXIMO
local function GetClosest()
    local target = nil
    local maxDist = Settings.Aimbot.Fov
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild(Settings.Aimbot.Part) then
            local hum = p.Character:FindFirstChildOfClass("Humanoid")
            if hum and hum.Health > 0 then
                local pos, onScreen = Camera:WorldToViewportPoint(p.Character[Settings.Aimbot.Part].Position)
                if onScreen then
                    local dist = (Vector2.new(pos.X, pos.Y) - UserInputService:GetMouseLocation()).Magnitude
                    if dist < maxDist then target = p.Character[Settings.Aimbot.Part]; maxDist = dist end
                end
            end
        end
    end
    return target
end

-- LOOP PRINCIPAL (60 FPS)
RunService.RenderStepped:Connect(function()
    local target = GetClosest()
    local isAiming = UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)

    -- Atualiza Círculo FOV
    FOVCircle.Visible = Settings.Aimbot.Enabled
    FOVCircle.Radius = Settings.Aimbot.Fov
    FOVCircle.Position = UserInputService:GetMouseLocation()

    if target then
        if isAiming then
            FOVCircle.Color = Color3.fromRGB(255, 0, 0) -- Vermelho ao segurar
            if Settings.Aimbot.Enabled then
                Camera.CFrame = Camera.CFrame:Lerp(CFrame.new(Camera.CFrame.Position, target.Position), Settings.Aimbot.Smooth)
            end
        else
            FOVCircle.Color = Color3.fromRGB(255, 255, 0) -- Amarelo ao detectar
        end
    else
        FOVCircle.Color = Color3.fromRGB(0, 255, 0) -- Verde procurando
    end

    -- Processamento de Jogadores
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character then
            local hrp = p.Character:FindFirstChild("HumanoidRootPart")
            local hum = p.Character:FindFirstChildOfClass("Humanoid")
            
            if hrp and hum then
                -- HITBOX
                if Settings.Hitbox.Enabled then
                    hrp.Size = Vector3.new(Settings.Hitbox.Size, Settings.Hitbox.Size, Settings.Hitbox.Size)
                    hrp.Transparency = 0.7; hrp.CanCollide = false
                else
                    hrp.Size = Vector3.new(2, 2, 1); hrp.Transparency = 1
                end

                -- ESP (HIGHLIGHT + BILLBOARD)
                local highlight = p.Character:FindFirstChild("MB_High")
                local billboard = p.Character:FindFirstChild("MB_Tag")
                
                if Settings.ESP.Enabled and hum.Health > 0 then
                    -- Brilho
                    if not highlight then
                        highlight = Instance.new("Highlight", p.Character)
                        highlight.Name = "MB_High"
                    end
                    highlight.Enabled = Settings.ESP.Highlight
                    highlight.FillColor = Settings.ESP.Color
                    
                    -- Texto
                    if not billboard then
                        billboard = Instance.new("BillboardGui", p.Character)
                        billboard.Name = "MB_Tag"; billboard.AlwaysOnTop = true; billboard.Size = UDim2.new(4,0,1,0); billboard.Adornee = hrp
                        local txt = Instance.new("TextLabel", billboard)
                        txt.Size = UDim2.new(1,0,1,0); txt.BackgroundTransparency = 1; txt.TextColor3 = Color3.new(1,1,1); txt.Font = "GothamBold"; txt.TextSize = 12; txt.TextStrokeTransparency = 0
                    end
                    billboard.Enabled = Settings.ESP.Names
                    billboard.TextLabel.Text = string.format("%s | %d HP", p.Name, math.floor(hum.Health))
                    billboard.TextLabel.TextColor3 = Settings.ESP.Color
                else
                    if highlight then highlight.Enabled = false end
                    if billboard then billboard.Enabled = false end
                end
            end
        end
    end

    -- SISTEMA DE VOO (FLY)
    if Settings.Movement.Fly and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
        local hrp = LocalPlayer.Character.HumanoidRootPart
        LocalPlayer.Character.Humanoid.PlatformStand = true
        
        local move = Vector3.new(0,0,0)
        if UserInputService:IsKeyDown(Enum.KeyCode.W) then move = move + Camera.CFrame.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then move = move - Camera.CFrame.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then move = move - Camera.CFrame.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then move = move + Camera.CFrame.RightVector end
        
        hrp.Velocity = move * Settings.Movement.Speed
        if move.Magnitude == 0 then hrp.Velocity = Vector3.new(0, 0.1, 0) end
    elseif LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        LocalPlayer.Character.Humanoid.PlatformStand = false
    end
end)

Rayfield:Notify({Title = "MB HUB V10", Content = "Sistema MB carregado com sucesso!", Duration = 5})
