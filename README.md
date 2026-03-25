local Players = game:GetService("Players")
local LP = Players.LocalPlayer
local VirtualUser = game:GetService("VirtualUser")

-- Configurações
local DistanciaAtaque = 10 -- Quão perto você fica do inimigo
local VelocidadeTween = 100 -- Velocidade do movimento

-- Função para clicar (Simula o clique do mouse)
local function Atacar()
    VirtualUser:CaptureController()
    VirtualUser:ClickButton1(Vector2.new(851, 158), game.Workspace.CurrentCamera.CFrame)
end

-- Função para verificar se o alvo é válido
local function AlvoValido(Player)
    if Player ~= LP and Player.Character and Player.Character:FindFirstChild("Humanoid") then
        local Hum = Player.Character.Humanoid
        -- Verifica se está vivo e se o PvP está ativo (geralmente checando a flag de SafeZone)
        if Hum.Health > 0 and not Player.Character:FindFirstChild("ForceField") then
            -- Verifica se o jogador não está na Safe Zone (exemplo simplificado)
            if Player.Character.HumanoidRootPart.Position.Y < 2000 then -- Ajuste conforme o mapa
                return true
            end
        end
    end
    return false
end

-- Função principal de caça
local function Hunt()
    while task.wait(0.1) do
        local AlvoMaisProximo = nil
        local MenorDistancia = math.huge

        -- Busca o alvo
        for _, p in pairs(Players:GetPlayers()) do
            if AlvoValido(p) then
                local Dist = (p.Character.HumanoidRootPart.Position - LP.Character.HumanoidRootPart.Position).Magnitude
                if Dist < MenorDistancia then
                    MenorDistancia = Dist
                    AlvoMaisProximo = p
                end
            end
        end

        -- Se achou alguém, vai atrás
        if AlvoMaisProximo then
            local AlvoHRP = AlvoMaisProximo.Character.HumanoidRootPart
            
            -- Equipa a Kitsune (ou o que estiver na mão)
            local Fruta = LP.Backpack:FindFirstChild("Kitsune-Kitsune") or LP.Character:FindFirstChild("Kitsune-Kitsune")
            if Fruta then
                LP.Character.Humanoid:EquipTool(Fruta)
            end

            -- Move para as costas do inimigo
            LP.Character.HumanoidRootPart.CFrame = AlvoHRP.CFrame * CFrame.new(0, 0, DistanciaAtaque)
            
            -- Ataca
            Atacar()
        end
    end
end

-- Inicia a caçada
-- task.spawn(Hunt)
