-- External script for Solara's Blox Fruits PvP cheat
local player = game.Players.LocalPlayer
local mouse = player:GetMouse()
local character = player.Character or player.CharacterAdded:Wait()

-- Aimbot function
function aimbot()
    local enemies = workspace:FindFirstChild("Enemies")
    if not enemies then return end
    
    for _, enemy in pairs(enemies:GetChildren()) do
        if enemy:IsDescendantOf(player) then continue end
        if not enemy:FindFirstChild("HumanoidRootPart") then continue end
        
        local pos = enemy:FindFirstChild("HumanoidRootPart").Position
        local distance = (pos - character.PrimaryPart.Position).magnitude
        
        if distance < 50 then -- Adjust range as needed
            mouse.Target = pos
            break
        end
    end
end

-- Anti-stun function
function anti_stun()
    for _, part in pairs(character:GetChildren()) do
        if part:IsA("Part") and part.Name == "HumanoidRootPart" then
            part.Anchored = true
        end
    end
end

-- No-cooldown function
function no_cooldown()
    for _, tool in pairs(character:GetChildren()) do
        if tool:IsA("Tool") then
            tool.Handle.Cooldown.Value = 0
        end
    end
end

-- Main loop
while wait() do
    aimbot()
    anti_stun()
    no_cooldown()
end
