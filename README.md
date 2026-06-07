local redzlib = loadstring(game:HttpGet("https://raw.githubusercontent.com/minhdepzai-v/LibraryRobloc/refs/heads/main/RedzLibrary.lua"))()

local Window = redzlib:MakeWindow({
  Title = "Cherry Hub",
  SubTitle = "v3.7 - Fling Fix",
  SaveFolder = "CherryMM2"
})

Window:AddMinimizeButton({
    Button = { Image = "rbxassetid://78702423919944", BackgroundTransparency = 0 },
    Corner = { CornerRadius = UDim.new(35, 1) },
})

local lp = game.Players.LocalPlayer
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")

-- CONFIGURACOES GLOBAIS
local ESP_ENABLED           = false
local ESP_ASSASSINO_ENABLED = false
local HITBOX_ENABLED        = false
local KILLAURA_ENABLED      = false
local COIN_ENABLED          = false
local SILENT_AIM_ENABLED    = false
local AIMBOT_ENABLED        = false
local AUTO_GRAB_ENABLED     = false
local FARM_SPEED            = 60
local HITBOX_SIZE           = 10
local KILLAURA_RADIUS       = 10

local selectedPlayer    = nil
local devSelectedPlayer = nil
local viewEnabled       = false
local flingTargetLoop   = false
local playerEspEnabled  = false

-- =============================================
-- AUXILIARES
-- =============================================
local function getMurder()
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= lp and p.Character then
            if p.Character:FindFirstChild("Knife") or p.Backpack:FindFirstChild("Knife") then
                return p
            end
        end
    end
    return nil
end

local function getXerife()
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= lp and p.Character then
            local g = p.Character:FindFirstChild("Gun")      or p.Backpack:FindFirstChild("Gun")
                   or p.Character:FindFirstChild("Revolver") or p.Backpack:FindFirstChild("Revolver")
            if g then return p end
        end
    end
    return nil
end

local function getPlayerNames()
    local n = {}
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= lp then table.insert(n, p.Name) end
    end
    return n
end

-- =============================================
-- ESP
-- =============================================
local function removeESP(p)
    if not p or not p.Character then return end
    if p.Character:FindFirstChild("CherryHighlight") then p.Character.CherryHighlight:Destroy() end
    if p.Character:FindFirstChild("CherryESPBill")   then p.Character.CherryESPBill:Destroy()   end
end

local function removeAllESP()
    for _, p in pairs(Players:GetPlayers()) do removeESP(p) end
end

local function applyESP(p, color, label)
    if not p or not p.Character then return end
    local hrp  = p.Character:FindFirstChild("HumanoidRootPart")
    local head = p.Character:FindFirstChild("Head")
    if not hrp or not head then return end

    local hl = p.Character:FindFirstChild("CherryHighlight")
    if hl then
        hl.FillColor = color
    else
        hl = Instance.new("Highlight")
        hl.Name                = "CherryHighlight"
        hl.FillColor           = color
        hl.OutlineColor        = Color3.new(1,1,1)
        hl.FillTransparency    = 0.3
        hl.OutlineTransparency = 0
        hl.DepthMode           = Enum.HighlightDepthMode.AlwaysOnTop
        hl.Parent              = p.Character
    end

    local myHRP = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
    local dist  = myHRP and math.floor((myHRP.Position - hrp.Position).Magnitude) or 0

    local bill = p.Character:FindFirstChild("CherryESPBill")
    if not bill then
        bill              = Instance.new("BillboardGui")
        bill.Name         = "CherryESPBill"
        bill.Adornee      = head
        bill.AlwaysOnTop  = true
        bill.Size         = UDim2.new(0, 140, 0, 55)
        bill.StudsOffset  = Vector3.new(0, 2.8, 0)
        bill.ResetOnSpawn = false
        bill.Parent       = p.Character

        local frame = Instance.new("Frame")
        frame.BackgroundTransparency = 1
        frame.Size   = UDim2.new(1,0,1,0)
        frame.Parent = bill

        local nl = Instance.new("TextLabel")
        nl.Name = "NameLabel"; nl.BackgroundTransparency = 1
        nl.Size = UDim2.new(1,0,0.5,0); nl.Position = UDim2.new(0,0,0,0)
        nl.Font = Enum.Font.GothamBold; nl.TextSize = 14
        nl.TextStrokeTransparency = 0; nl.TextStrokeColor3 = Color3.new(0,0,0)
        nl.TextColor3 = color; nl.Text = p.Name; nl.Parent = frame

        local il = Instance.new("TextLabel")
        il.Name = "InfoLabel"; il.BackgroundTransparency = 1
        il.Size = UDim2.new(1,0,0.5,0); il.Position = UDim2.new(0,0,0.5,0)
        il.Font = Enum.Font.Gotham; il.TextSize = 12
        il.TextStrokeTransparency = 0; il.TextStrokeColor3 = Color3.new(0,0,0)
        il.TextColor3 = Color3.new(1,1,1)
        il.Text = label .. " | " .. dist .. "m"; il.Parent = frame
    else
        local frame = bill:FindFirstChildOfClass("Frame")
        if frame then
            local il = frame:FindFirstChild("InfoLabel")
            local nl = frame:FindFirstChild("NameLabel")
            if il then il.Text       = label .. " | " .. dist .. "m" end
            if nl then nl.TextColor3 = color end
        end
    end
end

local function getPlayerRole(p)
    if not p or not p.Character then return "inocente" end
    local hasKnife = p.Character:FindFirstChild("Knife")    or p.Backpack:FindFirstChild("Knife")
    local hasGun   = p.Character:FindFirstChild("Gun")      or p.Backpack:FindFirstChild("Gun")
                  or p.Character:FindFirstChild("Revolver") or p.Backpack:FindFirstChild("Revolver")
    local roleTag  = p.Character:FindFirstChild("RoleTag")  or p:FindFirstChild("RoleTag")
    if roleTag and roleTag:IsA("StringValue") then
        local r = roleTag.Value:lower()
        if r:find("murder") or r:find("killer") then return "murder" end
        if r:find("sheriff") or r:find("xerife") then return "xerife" end
    end
    if hasKnife then return "murder" end
    if hasGun   then return "xerife" end
    return "inocente"
end

task.spawn(function()
    while task.wait(0.25) do
        for _, p in pairs(Players:GetPlayers()) do
            if p == lp or not p.Character then continue end
            local role = getPlayerRole(p)
            if ESP_ENABLED then
                if role == "murder" then
                    applyESP(p, Color3.fromRGB(255,50,50), "Assassino")
                elseif role == "xerife" then
                    applyESP(p, Color3.fromRGB(50,150,255), "Xerife")
                else
                    removeESP(p)
                end
            elseif ESP_ASSASSINO_ENABLED then
                if role == "xerife" then
                    applyESP(p, Color3.fromRGB(50,150,255), "Xerife")
                elseif role == "inocente" then
                    applyESP(p, Color3.fromRGB(180,180,180), "Inocente")
                else
                    removeESP(p)
                end
            elseif playerEspEnabled and p == selectedPlayer then
                applyESP(p, Color3.fromRGB(255,255,0), "Alvo")
            else
                removeESP(p)
            end
        end
    end
end)

-- =============================================
-- FLING NORMAL CORRIGIDO
-- Tracking mais agressivo: teleporta diretamente
-- em cima do alvo sem predicao excessiva,
-- aplica velocidade instantanea para fling rapido
-- =============================================
local function executeFling(targetPlayer)
    if not targetPlayer then return end
    local myChar = lp.Character
    local myHRP  = myChar and myChar:FindFirstChild("HumanoidRootPart")
    if not myHRP then return end
    local tHRP = targetPlayer.Character and targetPlayer.Character:FindFirstChild("HumanoidRootPart")
    if not tHRP then return end

    local savedPos = myHRP.CFrame

    -- Desativa fisica temporariamente para teleporte instantaneo
    local hum = myChar:FindFirstChildOfClass("Humanoid")
    if hum then hum.PlatformStand = true end

    local bv = Instance.new("BodyVelocity")
    bv.MaxForce = Vector3.new(1,1,1) * math.huge
    bv.Velocity = Vector3.new(0,0,0)
    bv.Parent   = myHRP

    local bav = Instance.new("BodyAngularVelocity")
    bav.MaxTorque       = Vector3.new(1,1,1) * math.huge
    bav.AngularVelocity = Vector3.new(9e8,9e8,9e8)
    bav.Parent          = myHRP

    local angle     = 0
    local startTime = tick()
    local hit       = false

    repeat
        tHRP = targetPlayer.Character and targetPlayer.Character:FindFirstChild("HumanoidRootPart")
        if not tHRP then break end

        angle = angle + 180

        -- Teleporta direto em cima do alvo (sem predicao excessiva)
        -- Usa posicao exata + pequeno offset de colisao
        myHRP.CFrame = CFrame.new(tHRP.Position + Vector3.new(0, 0.5, 0))
                     * CFrame.Angles(math.rad(angle), math.rad(angle), math.rad(angle * 0.5))

        -- Velocidade brutal e imediata em todas as direcoes
        local vx = math.random(0,1) == 0 and 9e8 or -9e8
        local vz = math.random(0,1) == 0 and 9e8 or -9e8
        bv.Velocity                       = Vector3.new(vx, 9e8, vz)
        myHRP.AssemblyLinearVelocity      = Vector3.new(9e8, 9e8, 9e8)
        myHRP.AssemblyAngularVelocity     = Vector3.new(9e8, 9e8, 9e8)

        -- Aplica velocidade tambem no alvo diretamente (fling instantaneo)
        if not hit then
            tHRP.AssemblyLinearVelocity  = Vector3.new(vx, 9e8, vz)
            tHRP.AssemblyAngularVelocity = Vector3.new(9e8, 9e8, 9e8)
            hit = true
        end

        task.wait()
    until (tHRP and tHRP.Velocity.Magnitude > 500)
        or tick() > startTime + 1.5
        or not targetPlayer.Parent

    bv:Destroy()
    bav:Destroy()
    if hum then hum.PlatformStand = false end

    for i = 1, 8 do
        myHRP.CFrame                  = savedPos
        myHRP.AssemblyLinearVelocity  = Vector3.new(0,0,0)
        myHRP.AssemblyAngularVelocity = Vector3.new(0,0,0)
        task.wait()
    end
end

-- =============================================
-- GHOST FLING MELHORADO
-- Desync mais agressivo + forca maior
-- =============================================
local function executeGhostFling(targetPlayer)
    if not targetPlayer then return end
    local myChar = lp.Character
    local myHRP  = myChar and myChar:FindFirstChild("HumanoidRootPart")
    if not myHRP then return end
    local tHRP = targetPlayer.Character and targetPlayer.Character:FindFirstChild("HumanoidRootPart")
    if not tHRP then return end

    local savedCFrame = myHRP.CFrame
    local hum = myChar:FindFirstChildOfClass("Humanoid")
    if hum then hum.PlatformStand = true end

    -- Ghost anchor: faz o server achar que estamos parados
    local ghostPart = Instance.new("Part")
    ghostPart.Anchored     = true
    ghostPart.CanCollide   = false
    ghostPart.Size         = Vector3.new(2,2,2)
    ghostPart.CFrame       = savedCFrame
    ghostPart.Transparency = 1
    ghostPart.Name         = "GhostAnchor"
    ghostPart.Parent       = workspace

    -- Ancora o HRP no ghost (desync)
    local weld = Instance.new("WeldConstraint")
    weld.Part0  = ghostPart
    weld.Part1  = myHRP
    weld.Parent = ghostPart

    task.wait(0.08)

    -- Remove weld e começa o fling enquanto server ve posicao antiga
    weld:Destroy()

    local bv = Instance.new("BodyVelocity")
    bv.MaxForce = Vector3.new(1,1,1) * math.huge
    bv.Velocity = Vector3.new(0,0,0)
    bv.Parent   = myHRP

    local bav = Instance.new("BodyAngularVelocity")
    bav.MaxTorque       = Vector3.new(1,1,1) * math.huge
    bav.AngularVelocity = Vector3.new(9e9,9e9,9e9)
    bav.Parent          = myHRP

    local angle     = 0
    local startTime = tick()
    local hit       = false

    repeat
        tHRP = targetPlayer.Character and targetPlayer.Character:FindFirstChild("HumanoidRootPart")
        if not tHRP then break end
        angle = angle + 200

        myHRP.CFrame = CFrame.new(tHRP.Position + Vector3.new(0,0.5,0))
                     * CFrame.Angles(math.rad(angle), math.rad(angle), math.rad(angle))

        local vx = math.random(0,1) == 0 and 9e9 or -9e9
        local vz = math.random(0,1) == 0 and 9e9 or -9e9
        bv.Velocity                   = Vector3.new(vx, 9e9, vz)
        myHRP.AssemblyLinearVelocity  = Vector3.new(9e9,9e9,9e9)
        myHRP.AssemblyAngularVelocity = Vector3.new(9e9,9e9,9e9)

        if not hit then
            tHRP.AssemblyLinearVelocity  = Vector3.new(vx, 9e9, vz)
            tHRP.AssemblyAngularVelocity = Vector3.new(9e9,9e9,9e9)
            hit = true
        end

        task.wait()
    until (tHRP and tHRP.Velocity.Magnitude > 1000)
        or tick() > startTime + 2.5
        or not targetPlayer.Parent

    ghostPart:Destroy()
    bv:Destroy()
    bav:Destroy()
    if hum then hum.PlatformStand = false end

    for i = 1, 10 do
        myHRP.CFrame                  = savedCFrame
        myHRP.AssemblyLinearVelocity  = Vector3.new(0,0,0)
        myHRP.AssemblyAngularVelocity = Vector3.new(0,0,0)
        task.wait()
    end
end

-- =============================================
-- ORBIT FLING CORRIGIDO
-- Agora aplica velocidade no ALVO apos orbitar
-- causando fling real ao inves de so rodar
-- =============================================
local orbitActive = false
local function executeOrbitFling(targetPlayer)
    if not targetPlayer then return end
    local myChar = lp.Character
    local myHRP  = myChar and myChar:FindFirstChild("HumanoidRootPart")
    if not myHRP then return end
    local tHRP = targetPlayer.Character and targetPlayer.Character:FindFirstChild("HumanoidRootPart")
    if not tHRP then return end

    local savedPos = myHRP.CFrame
    orbitActive    = true

    local hum = myChar:FindFirstChildOfClass("Humanoid")
    if hum then hum.PlatformStand = true end

    local bv = Instance.new("BodyVelocity")
    bv.MaxForce = Vector3.new(1,1,1) * math.huge
    bv.Velocity = Vector3.new(0,0,0)
    bv.Parent   = myHRP

    local bav = Instance.new("BodyAngularVelocity")
    bav.MaxTorque       = Vector3.new(1,1,1) * math.huge
    bav.AngularVelocity = Vector3.new(9e8,9e8,9e8)
    bav.Parent          = myHRP

    local angle     = 0
    local radius    = 2.5
    local startTime = tick()
    local orbits    = 0  -- conta voltas completas

    repeat
        tHRP = targetPlayer.Character and targetPlayer.Character:FindFirstChild("HumanoidRootPart")
        if not tHRP then break end

        angle  = angle + 30
        orbits = orbits + 1

        local orbitX = math.cos(math.rad(angle)) * radius
        local orbitZ = math.sin(math.rad(angle)) * radius

        -- Teleporta em orbita ao redor do alvo
        myHRP.CFrame = CFrame.new(tHRP.Position + Vector3.new(orbitX, 0.5, orbitZ))

        -- Velocidade apontando PARA o alvo (colisao intencional)
        local dir = (tHRP.Position - myHRP.Position)
        if dir.Magnitude > 0 then
            dir = dir.Unit
        end
        bv.Velocity                   = dir * 9e9
        myHRP.AssemblyLinearVelocity  = dir * 9e9
        myHRP.AssemblyAngularVelocity = Vector3.new(9e8,9e8,9e8)

        -- Apos 2 voltas (24 steps), aplica fling real no alvo
        if orbits >= 24 then
            tHRP.AssemblyLinearVelocity  = Vector3.new(
                math.random(0,1) == 0 and 9e8 or -9e8,
                9e8,
                math.random(0,1) == 0 and 9e8 or -9e8
            )
            tHRP.AssemblyAngularVelocity = Vector3.new(9e8,9e8,9e8)
            break
        end

        task.wait()
    until tick() > startTime + 3
        or not orbitActive
        or not targetPlayer.Parent

    orbitActive = false
    bv:Destroy()
    bav:Destroy()
    if hum then hum.PlatformStand = false end

    for i = 1, 8 do
        myHRP.CFrame                  = savedPos
        myHRP.AssemblyLinearVelocity  = Vector3.new(0,0,0)
        myHRP.AssemblyAngularVelocity = Vector3.new(0,0,0)
        task.wait()
    end
end

-- =============================================
-- AUTO GRAB GUN
-- =============================================
local autoGrabConn = nil
local function startAutoGrab()
    if autoGrabConn then autoGrabConn:Disconnect() end
    autoGrabConn = RunService.Heartbeat:Connect(function()
        if not AUTO_GRAB_ENABLED then return end
        local myChar = lp.Character
        local myHRP  = myChar and myChar:FindFirstChild("HumanoidRootPart")
        if not myHRP then return end
        if myChar:FindFirstChild("Gun") or myChar:FindFirstChild("Revolver")
        or lp.Backpack:FindFirstChild("Gun") or lp.Backpack:FindFirstChild("Revolver") then return end
        for _, obj in pairs(workspace:GetDescendants()) do
            if obj:IsA("Tool") and (obj.Name:lower():find("gun") or obj.Name:lower():find("revolver")) then
                if obj.Parent == workspace then
                    myHRP.CFrame = obj:GetPivot()
                    task.wait(0.2)
                    break
                end
            end
        end
    end)
end

-- =============================================
-- ROUBAR ARMA
-- =============================================
local function roubarArma()
    local xerife = getXerife()
    if not xerife then return end
    executeFling(xerife)
    task.wait(1)
    local myHRP = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
    if not myHRP then return end
    for _, obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("Tool") and (obj.Name == "Gun" or obj.Name == "Revolver") then
            if obj.Parent == workspace then
                myHRP.CFrame = obj:GetPivot()
                task.wait(0.3)
                break
            end
        end
    end
end

-- =============================================
-- COIN FARM
-- =============================================
local coinCollected = {}
local isTweening    = false

local function findCoins()
    local c     = {}
    local names = {"MainCoin","CoinVisual","Coin","Coin_Server"}
    for _, o in ipairs(workspace:GetDescendants()) do
        if o:IsA("BasePart") and table.find(names, o.Name) then
            if o.Parent and not coinCollected[o:GetDebugId()] then table.insert(c,o) end
        end
    end
    return c
end

local function safeTeleport(target)
    local hrp = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
    if not hrp or not target.Parent then return end
    isTweening = true
    local dist = (hrp.Position - target.Position).Magnitude
    local tw   = TweenService:Create(hrp, TweenInfo.new(dist/FARM_SPEED, Enum.EasingStyle.Linear), {
        CFrame = CFrame.new(target.Position + Vector3.new(0,1,0))
    })
    tw:Play()
    tw.Completed:Connect(function()
        coinCollected[target:GetDebugId()] = true
        isTweening = false
    end)
    repeat task.wait() until not isTweening
end

local function startCoinFarm()
    coinCollected = {}
    task.spawn(function()
        while COIN_ENABLED do
            if not isTweening and lp.Character and lp.Character:FindFirstChild("HumanoidRootPart") then
                local coins = findCoins()
                if #coins > 0 then
                    table.sort(coins, function(a,b)
                        return (lp.Character.HumanoidRootPart.Position - a.Position).Magnitude
                             < (lp.Character.HumanoidRootPart.Position - b.Position).Magnitude
                    end)
                    safeTeleport(coins[1])
                end
            end
            task.wait(0.1)
        end
    end)
end


-- =============================================
-- HITBOX
-- =============================================
local function applyHitbox()
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= lp and p.Character then
            local r = p.Character:FindFirstChild("HumanoidRootPart")
            if r then
                r.Size         = Vector3.new(HITBOX_SIZE,HITBOX_SIZE,HITBOX_SIZE)
                r.Transparency = 0.7
                r.CanCollide   = false
            end
        end
    end
end

local hitboxConn = nil
local function startHitbox()
    if hitboxConn then hitboxConn:Disconnect() end
    hitboxConn = RunService.Heartbeat:Connect(function()
        if HITBOX_ENABLED then applyHitbox() end
    end)
end

local function stopHitbox()
    HITBOX_ENABLED = false
    if hitboxConn then hitboxConn:Disconnect() hitboxConn = nil end
    for _, p in pairs(Players:GetPlayers()) do
        if p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
            p.Character.HumanoidRootPart.Size        = Vector3.new(2,2,1)
            p.Character.HumanoidRootPart.Transparency = 0
        end
    end
end

-- =============================================
-- KILL AURA
-- =============================================
local killAuraConn = nil
local function startKillAura()
    if killAuraConn then killAuraConn:Disconnect() end
    killAuraConn = RunService.Heartbeat:Connect(function()
        if not KILLAURA_ENABLED then return end
        local c   = lp.Character
        local hrp = c and c:FindFirstChild("HumanoidRootPart")
        if not hrp then return end
        local k = c:FindFirstChild("Knife") or lp.Backpack:FindFirstChild("Knife")
        if not k then return end
        if k.Parent == lp.Backpack then c.Humanoid:EquipTool(k) end
        local h = k:FindFirstChild("Handle")
        if not h then return end
        local cl, cd = nil, KILLAURA_RADIUS
        for _, p in pairs(Players:GetPlayers()) do
            if p ~= lp and p.Character and p.Character.Humanoid.Health > 0 then
                local d = (hrp.Position - p.Character.HumanoidRootPart.Position).Magnitude
                if d < cd then cd = d; cl = p end
            end
        end
        if cl then h.CFrame = cl.Character.HumanoidRootPart.CFrame end
    end)
end

-- =============================================
-- XERIFE: SILENT AIM + AIMBOT + AUTO SHOOT
-- Silent Aim: so atira quando Murder esta visivel
-- Auto Shoot: teleporta o tiro pro Murder (sem mover o player)
-- =============================================
local silentAimConn  = nil
local lastSilentShot = 0
local function startSilentAim()
    if silentAimConn then silentAimConn:Disconnect() end
    silentAimConn = RunService.RenderStepped:Connect(function()
        if not SILENT_AIM_ENABLED then return end
        local murder = getMurder()
        if not murder or not murder.Character then return end
        local head = murder.Character:FindFirstChild("Head")
        if not head then return end
        local cam = workspace.CurrentCamera
        local _, onScreen = cam:WorldToScreenPoint(head.Position)
        if not onScreen then return end

        -- Redireciona camera para o Murder
        cam.CFrame = CFrame.new(cam.CFrame.Position, head.Position)

        -- Auto disparo com cooldown de 0.5s para nao spam
        if tick() - lastSilentShot < 0.5 then return end
        lastSilentShot = tick()

        local myChar = lp.Character
        if not myChar then return end
        local gun = myChar:FindFirstChild("Gun")      or lp.Backpack:FindFirstChild("Gun")
                 or myChar:FindFirstChild("Revolver") or lp.Backpack:FindFirstChild("Revolver")
        if not gun then return end
        if gun.Parent == lp.Backpack then myChar.Humanoid:EquipTool(gun) end
        local handle = gun:FindFirstChild("Handle")
        -- Move apenas o handle (projetil) para o Murder, NAO move o player
        if handle then
            handle.CFrame = head.CFrame
        end
    end)
end

local aimbotConn = nil
local function startAimbot()
    if aimbotConn then aimbotConn:Disconnect() end
    aimbotConn = RunService.RenderStepped:Connect(function()
        if not AIMBOT_ENABLED then return end
        local murder = getMurder()
        if not murder or not murder.Character then return end
        local head = murder.Character:FindFirstChild("Head")
        if not head then return end
        local cam = workspace.CurrentCamera
        local screenPos, onScreen = cam:WorldToScreenPoint(head.Position)
        if onScreen then
            mousemoverel(
                screenPos.X - (cam.ViewportSize.X / 2),
                screenPos.Y - (cam.ViewportSize.Y / 2)
            )
        end
    end)
end

-- Auto Shoot: move apenas o Handle do tiro para o Murder
-- O PLAYER NAO SE MOVE, apenas o projetil
local function autoShootMurder()
    local murder = getMurder()
    if not murder or not murder.Character then return end
    local myChar = lp.Character
    if not myChar then return end
    local gun = myChar:FindFirstChild("Gun")      or lp.Backpack:FindFirstChild("Gun")
             or myChar:FindFirstChild("Revolver") or lp.Backpack:FindFirstChild("Revolver")
    if not gun then return end
    if gun.Parent == lp.Backpack then
        myChar.Humanoid:EquipTool(gun)
        task.wait(0.15)
    end
    local handle     = gun:FindFirstChild("Handle")
    local murderHead = murder.Character:FindFirstChild("Head")
    local murderHRP  = murder.Character:FindFirstChild("HumanoidRootPart")
    -- Move SOMENTE o handle para o Murder (nao toca no HRP do player local)
    if handle and murderHRP then
        handle.CFrame = murderHRP.CFrame
        task.wait(0.05)
        if murderHead then handle.CFrame = murderHead.CFrame end
    end
end

-- =============================================
-- CAMERA / VIEW
-- =============================================
RunService.RenderStepped:Connect(function()
    if viewEnabled and selectedPlayer and selectedPlayer.Character
    and selectedPlayer.Character:FindFirstChild("Humanoid") then
        workspace.CurrentCamera.CameraSubject = selectedPlayer.Character.Humanoid
    else
        if lp.Character and lp.Character:FindFirstChild("Humanoid") then
            workspace.CurrentCamera.CameraSubject = lp.Character.Humanoid
        end
    end
    if playerEspEnabled and selectedPlayer then
        applyESP(selectedPlayer, Color3.fromRGB(255,255,0), "Alvo")
    end
end)

-- =============================================
-- DROPDOWNS: ATUALIZACAO CENTRALIZADA
-- =============================================
local dropdownRefs = {}
local function refreshAllDropdowns()
    local names = getPlayerNames()
    for _, ref in pairs(dropdownRefs) do
        pcall(function() ref:SetOptions(names) end)
    end
end

Players.PlayerAdded:Connect(function()    task.wait(0.5) refreshAllDropdowns() end)
Players.PlayerRemoving:Connect(function() task.wait(0.3) refreshAllDropdowns() end)

-- =============================================
-- UI TABS
-- =============================================
local T1 = Window:MakeTab({"Home", ""})
local T2 = Window:MakeTab({"Inocente", ""})
local T3 = Window:MakeTab({"Assassino", ""})
local T4 = Window:MakeTab({"Xerife", ""})
local T5 = Window:MakeTab({"Troll", ""})
local T6 = Window:MakeTab({"Misc", ""})

T1:AddParagraph({"Cherry Hub v3.7", "Fling Fix: Tracking, Orbit, Silent Aim e AutoShoot corrigidos."})

-- ABA INOCENTE
T2:AddSection({"Combate"})
T2:AddToggle({Name="ESP (Murder e Xerife)", Default=false, Callback=function(v)
    ESP_ENABLED = v
    if not v then removeAllESP() end
end})
T2:AddButton({"Roubar Arma do Xerife", function() roubarArma() end})
T2:AddButton({"Fling Murder", function()
    local t = getMurder()
    if t then task.spawn(function() executeFling(t) end) end
end})

T2:AddSection({"Auto Grab"})
T2:AddToggle({Name="Auto Grab Gun", Default=false, Callback=function(v)
    AUTO_GRAB_ENABLED = v
    if v then startAutoGrab()
    else if autoGrabConn then autoGrabConn:Disconnect() autoGrabConn = nil end end
end})
T2:AddParagraph({"Info Auto Grab", "Pega armas que caem no chao automaticamente."})

T2:AddSection({"Farm de Moedas"})
T2:AddToggle({Name="Ativar Auto Farm", Default=false, Callback=function(v)
    COIN_ENABLED = v; if v then startCoinFarm() end
end})
T2:AddSlider({Name="Velocidade do Farm", Min=10, Max=200, Default=60, Callback=function(v) FARM_SPEED=v end})
T2:AddParagraph({"Aviso de Seguranca", "Velocidade alta pode causar kick do servidor."})

-- ABA ASSASSINO
T3:AddSection({"ESP Assassino"})
T3:AddToggle({Name="ESP (Inocentes e Xerife)", Default=false, Callback=function(v)
    ESP_ASSASSINO_ENABLED = v
    if not v then removeAllESP() end
end})

T3:AddSection({"Hitbox"})
T3:AddSlider({Name="Tamanho da Hitbox", Min=1, Max=50, Default=10, Callback=function(v) HITBOX_SIZE=v end})
T3:AddToggle({Name="Ativar Hitbox", Default=false, Callback=function(v)
    HITBOX_ENABLED = v
    if v then startHitbox() else stopHitbox() end
end})

T3:AddSection({"Kill Aura"})
T3:AddSlider({Name="Raio da Aura", Min=1, Max=60, Default=10, Callback=function(v) KILLAURA_RADIUS=v end})
T3:AddToggle({Name="Ativar Kill Aura", Default=false, Callback=function(v)
    KILLAURA_ENABLED = v
    if v then startKillAura() end
end})

-- ABA XERIFE
T4:AddSection({"Mira"})
T4:AddToggle({Name="Silent Aim (Auto atira quando visivel)", Default=false, Callback=function(v)
    SILENT_AIM_ENABLED = v
    if v then startSilentAim()
    else if silentAimConn then silentAimConn:Disconnect() silentAimConn = nil end end
end})
T4:AddToggle({Name="Aimbot Murder", Default=false, Callback=function(v)
    AIMBOT_ENABLED = v
    if v then startAimbot()
    else if aimbotConn then aimbotConn:Disconnect() aimbotConn = nil end end
end})

T4:AddSection({"Acoes"})
T4:AddButton({"Auto Atirar no Murder", function() autoShootMurder() end})
T4:AddParagraph({"Info", "Auto Atirar: move o projetil ate o Murder, voce nao se move. Silent Aim: atira sozinho quando Murder aparece na tela."})

-- ABA TROLL
T5:AddSection({"Selecionar Alvo"})
local pDropdown = T5:AddDropdown({
    Name = "Escolher Player", Options = getPlayerNames(), Default = "",
    Callback = function(v) selectedPlayer = Players:FindFirstChild(v) end
})
table.insert(dropdownRefs, pDropdown)

T5:AddSection({"Acoes no Alvo"})
T5:AddToggle({Name="Fling Alvo Infinito", Default=false, Callback=function(v)
    flingTargetLoop = v
    task.spawn(function()
        while flingTargetLoop do
            if selectedPlayer then executeFling(selectedPlayer) end
            task.wait(0.3)
        end
    end)
end})
T5:AddToggle({Name="ESP Alvo", Default=false, Callback=function(v)
    playerEspEnabled = v
    if not v and selectedPlayer then removeESP(selectedPlayer) end
end})
T5:AddToggle({Name="View Alvo", Default=false, Callback=function(v) viewEnabled = v end})

T5:AddSection({"Caos Total"})
T5:AddButton({"Fling All Players", function()
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= lp and p.Character then
            task.spawn(function() executeFling(p) end)
            task.wait(0.1)
        end
    end
end})
T5:AddButton({"GhostFling Murder", function()
    local m = getMurder()
    if m then task.spawn(function() executeGhostFling(m) end) end
end})
T5:AddButton({"GhostFling Xerife", function()
    local x = getXerife()
    if x then task.spawn(function() executeGhostFling(x) end) end
end})
T5:AddButton({"Orbit Fling Murder", function()
    local m = getMurder()
    if m then task.spawn(function() executeOrbitFling(m) end) end
end})
T5:AddButton({"Orbit Fling Xerife", function()
    local x = getXerife()
    if x then task.spawn(function() executeOrbitFling(x) end) end
end})
T5:AddButton({"Orbit Fling ALL", function()
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= lp and p.Character then
            task.spawn(function() executeOrbitFling(p) end)
            task.wait(0.1)
        end
    end
end})

-- FUNCOES EM DESENVOLVIMENTO
T5:AddSection({"Funcoes em Desenvolvimento"})
local devDropdown = T5:AddDropdown({
    Name = "Escolher Alvo (Dev)", Options = getPlayerNames(), Default = "",
    Callback = function(v) devSelectedPlayer = Players:FindFirstChild(v) end
})
table.insert(dropdownRefs, devDropdown)

T5:AddButton({"Fling-InstantKill Alvo", function()
    if devSelectedPlayer then task.spawn(function() executeFling(devSelectedPlayer) end) end
end})
T5:AddButton({"GhostFling Alvo", function()
    if devSelectedPlayer then task.spawn(function() executeGhostFling(devSelectedPlayer) end) end
end})
T5:AddButton({"Orbit Fling Alvo", function()
    if devSelectedPlayer then task.spawn(function() executeOrbitFling(devSelectedPlayer) end) end
end})
T5:AddToggle({Name="View ESP Alvo (Dev)", Default=false, Callback=function(v)
    playerEspEnabled = v; viewEnabled = v
    if not v and devSelectedPlayer then removeESP(devSelectedPlayer) end
end})
T5:AddParagraph({"Aviso Dev", "Funcoes em teste. Podem nao funcionar em todas as situacoes."})

-- ABA MISC
T6:AddSection({"Movimentacao"})
T6:AddSlider({Name="Velocidade", Min=16, Max=150, Default=16, Callback=function(v)
    if lp.Character then lp.Character.Humanoid.WalkSpeed = v end
end})
T6:AddSlider({Name="Pulo", Min=50, Max=300, Default=50, Callback=function(v)
    if lp.Character then lp.Character.Humanoid.JumpPower = v end
end})

Window:SelectTab(T1)
