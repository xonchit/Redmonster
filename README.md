-- Script educacional para Auto Farm em Blox Fruits

local Players = game:GetService("Players")
local player = Players.LocalPlayer
local RunService = game:GetService("RunService")

-- Nome do inimigo que será farmado
local enemyName = "Bandit"

-- Função para encontrar inimigos próximos
function findNearestEnemy()
    local nearest, shortestDistance = nil, math.huge

    for _, enemy in pairs(workspace.Enemies:GetChildren()) do
        if enemy:FindFirstChild("Humanoid") and enemy.Name == enemyName and enemy.Humanoid.Health > 0 then
            local distance = (enemy.HumanoidRootPart.Position - player.Character.HumanoidRootPart.Position).magnitude
            if distance < shortestDistance then
                nearest = enemy
                shortestDistance = distance
            end
        end
    end

    return nearest
end

-- Auto Farm Loop
RunService.RenderStepped:Connect(function()
    local target = findNearestEnemy()
    if target then
        -- Move até o inimigo
        player.Character.HumanoidRootPart.CFrame = target.HumanoidRootPart.CFrame * CFrame.new(0, 0, 3)

        -- Simula ataque
        local tool = player.Character:FindFirstChildOfClass("Tool")
        if tool then
            tool:Activate()
        end
    end
end)
