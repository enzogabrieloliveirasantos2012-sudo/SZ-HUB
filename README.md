-- Script: SZ🚀

local Players = game:GetService("Players")
local player = Players.LocalPlayer

local coordenadasSalvas = nil

-- Função 1: Salvar Coordenadas
function salvarCoordenadas()
    local character = player.Character or player.CharacterAdded:Wait()
    local humanoidRootPart = character:WaitForChild("HumanoidRootPart")

    coordenadasSalvas = humanoidRootPart.CFrame
end

-- Função 2: Teleportar para as Coordenadas Salvas
function teleportar()
    if coordenadasSalvas then
        local character = player.Character or player.CharacterAdded:Wait()
        local humanoidRootPart = character:WaitForChild("HumanoidRootPart")

        humanoidRootPart.CFrame = coordenadasSalvas
    end
end
