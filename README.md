local redzlib = loadstring(game:HttpGet("https://raw.githubusercontent.com/minhdepzai-v/LibraryRobloc/refs/heads/main/RedzLibrary.lua"))()

local Window = redzlib:MakeWindow({
  Title = "Cherry Hub",
  SubTitle = "v3.8 - Max Power",
  SaveFolder = "CherryMM2"
})

Window:AddMinimizeButton({
    Button = { Image = "rbxassetid://78702423919944", BackgroundTransparency = 0 },
    Corner = { CornerRadius = UDim.new(35, 1) },
})

local lp        = game.Players.LocalPlayer
local Players   = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")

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

local function getHRP(player)
    return player and player.Character and player.Character:FindFirstChild("HumanoidRootPart")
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
        hl.Name = "CherryHighlight"
        hl.FillColor = color
        hl.OutlineColor = Color3.new(1,1,1)
        hl.FillTransparency = 0.3
        hl.OutlineTransparency = 0
        hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        hl.Parent = p.Character
    end

    local myHRP = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
    local dist  = myHRP and math.floor((myHRP.Position - hrp.Position).Magnitude) or 0

    local bill = p.Character:FindFirstChild("CherryESPBill")
    if not bill then
        bill = Instance.new("BillboardGui")
        bill.Name = "CherryESPBill"
        bill.Adornee = head
        bill.AlwaysOnTop = true
        bill.Size = UDim2.new(0,140,0,55)
        bill.StudsOffset = Vector3.new(0,3,0)
        bill.ResetOnSpawn = false
        bill.Parent = p.Character

        local frame = Instance.new("Frame")
        frame.BackgroundTransparency = 1
        frame.Size = UDim2.new(1,0,1,0)
        frame.Parent = bill

        local nl = Instance.new("TextLabel")
        nl.Name = "NameLabel"
        nl.BackgroundTransparency = 1
        nl.Size = UDim2.new(1,0,0.5,0)
        nl.Font = Enum.Font.GothamBold
        nl.TextSize = 14
        nl.TextStrokeTransparency = 0
        nl.TextStrokeColor3 = Color3.new(0,0,0)
        nl.TextColor3 = color
        nl.Text = p.Name
        nl.Parent = frame

        local il = Instance.new("TextLabel")
        il.Name = "InfoLabel"
        il.BackgroundTransparency = 1
        il.Size = UDim2.new(1,0,0.5,0)
        il.Position = UDim2.new(0,0,0.5,0)
        il.Font = Enum.Font.Gotham
        il.TextSize = 12
        il.TextStrokeTransparency = 0
        il.TextStrokeColor3 = Color3.new(0,0,0)
        il.TextColor3 = Color3.new(1,1,1)
        il.Text = label.." | "..dist.."m"
        il.Parent = frame
    else
        local f = bill:FindFirstChildOfClass("Frame")
        if f then
            local il = f:FindFirstChild("InfoLabel")
            local nl = f:FindFirstChild("NameLabel")
            if il then il.Text = label.." | "..dist.."m" end
            if nl then nl.TextColor3 = color end
        end
    end
end

local function getRole(p)
    if not p or not p.Character then return "inocente" end
    local hasKnife = p.Character:FindFirstChild("Knife")    or p.Backpack:FindFirstChild("Knife")
    local hasGun   = p.Character:FindFirstChild("Gun")      or p.Backpack:FindFirstChild("Gun")
                  or p.Character:FindFirstChild("Revolver") or p.Backpack:FindFirstChild("Revolver")
    local tag = p.Character:FindFirstChild("RoleTag") or p:FindFirstChild("RoleTag")
    if tag and tag:IsA("StringValue") then
        local r = tag.Value:lower()
        if r:find("murder") or r:find("killer") then return "murder" end
        if r:find("sheriff") or r:find("xerife")  then return "xerife"  end
    end
    -- Tenta ler pelo team/leaderstats
    local ls = p:FindFirstChild("leaderstats")
    if ls then
        local role = ls:FindFirstChild("Role") or ls:FindFirstChild("role")
        if role then
            local r = tostring(role.Value):lower()
            if r:find("murder") or r:find("killer") then return "murder" end
            if r:find("sheriff") or r:find("xerife")  then return "xerife"  end
        end
    end
    if hasKnife then return "murder" end
    if hasGun   then return "xerife" end
    return "inocente"
end

-- ESP loop
task.spawn(function()
    while task.wait(0.2) do
        for _, p in pairs(Players:GetPlayers()) do
            if p == lp or not p.Character then continue end
            local role = getRole(p)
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
            elseif playerEspEnabled and (p == selectedPlayer or p == devSelectedPlayer) then
                applyESP(p, Color3.fromRGB(255,255,0), "Alvo")
            else
                removeESP(p)
            end
        end
    end
end)

-- =============================================
-- CORE FLING: metodo spin + colisao
-- O metodo mais eficaz no Roblox FE:
-- Gira o proprio HRP em velocidade extrema
-- e teleporta em cima do alvo para colisao
-- =============================================
local function spinFling(targetPlayer)
    if not targetPlayer then return end
    local myChar = lp.Character
    local myHRP  = myChar and myChar:FindFirstChild("HumanoidRootPart")
    local tHRP   = getHRP(targetPlayer)
    if not myHRP or not tHRP then return end

    local savedCF = myHRP.CFrame
    local hum     = myChar:FindFirstChildOfClass("Humanoid")
    if hum then hum.PlatformStand = true end

    -- Spin extremo no proprio HRP
    myHRP.AssemblyAngularVelocity = Vector3.new(9e8, 9e8, 9e8)

    -- Teleporta em cima do alvo
    myHRP.CFrame = CFrame.new(tHRP.Position)

    -- Aplica velocidade brutal nos dois
    local function blast()
        local vx = math.random(0,1)==0 and 9e8 or -9e8
        local vz = math.random(0,1)==0 and 9e8 or -9e8
        myHRP.AssemblyLinearVelocity  = Vector3.new(vx, 9e8, vz)
        myHRP.AssemblyAngularVelocity = Vector3.new(9e8, 9e8, 9e8)
        local t2 = getHRP(targetPlayer)
        if t2 then
            t2.AssemblyLinearVelocity  = Vector3.new(vx, 9e8, vz)
            t2.AssemblyAngularVelocity = Vector3.new(9e8, 9e8, 9e8)
        end
    end

    for i = 1, 5 do
        blast()
        task.wait()
    end

    if hum then hum.PlatformStand = false end
    task.wait(0.1)
    for i = 1, 5 do
        myHRP.CFrame                  = savedCF
        myHRP.AssemblyLinearVelocity  = Vector3.new(0,0,0)
        myHRP.AssemblyAngularVelocity = Vector3.new(0,0,0)
        task.wait()
    end
end

-- =============================================
-- FLING NORMAL (tracking agressivo)
-- Teleporta multiplas vezes em cima do alvo
-- com spin para garantir colisao
-- =============================================
local function executeFling(targetPlayer)
    if not targetPlayer then return end
    local myChar = lp.Character
    local myHRP  = myChar and myChar:FindFirstChild("HumanoidRootPart")
    local tHRP   = getHRP(targetPlayer)
    if not myHRP or not tHRP then return end

    local savedCF = myHRP.CFrame
    local hum     = myChar:FindFirstChildOfClass("Humanoid")
    if hum then hum.PlatformStand = true end

    local startTime = tick()
    local hit       = false

    repeat
        tHRP = getHRP(targetPlayer)
        if not tHRP then break end

        -- Teleporta DIRETO em cima (sem predicao, direto no alvo)
        myHRP.CFrame = CFrame.new(tHRP.Position + Vector3.new(0,0.2,0))

        -- Spin + velocidade maxima
        myHRP.AssemblyAngularVelocity = Vector3.new(9e8,9e8,9e8)

        local vx = math.random(0,1)==0 and 9e8 or -9e8
        local vz = math.random(0,1)==0 and 9e8 or -9e8
        myHRP.AssemblyLinearVelocity = Vector3.new(vx, 9e8, vz)

        -- Aplica no alvo tambem
        tHRP.AssemblyLinearVelocity  = Vector3.new(vx, 9e8, vz)
        tHRP.AssemblyAngularVelocity = Vector3.new(9e8,9e8,9e8)
        hit = true

        task.wait()
    until hit
        or tick() > startTime + 2
        or not targetPlayer.Parent

    if hum then hum.PlatformStand = false end
    task.wait(0.1)
    for i = 1, 6 do
        myHRP.CFrame                  = savedCF
        myHRP.AssemblyLinearVelocity  = Vector3.new(0,0,0)
        myHRP.AssemblyAngularVelocity = Vector3.new(0,0,0)
        task.wait()
    end
end

-- =============================================
-- GHOST FLING MAX (desync + spin brutal)
-- Ancora posicao no server via WeldConstraint
-- enquanto executa fling em outro lugar
-- =============================================
local function executeGhostFling(targetPlayer)
    if not targetPlayer then return end
    local myChar = lp.Character
    local myHRP  = myChar and myChar:FindFirstChild("HumanoidRootPart")
    local tHRP   = getHRP(targetPlayer)
    if not myHRP or not tHRP then return end

    local savedCF = myHRP.CFrame
    local hum     = myChar:FindFirstChildOfClass("Humanoid")
    if hum then hum.PlatformStand = true end

    -- Cria ancora invisivel no lugar atual
    local anchor = Instance.new("Part")
    anchor.Anchored     = true
    anchor.CanCollide   = false
    anchor.Transparency = 1
    anchor.Size         = Vector3.new(1,1,1)
    anchor.CFrame       = savedCF
    anchor.Parent       = workspace

    -- Weld para dessinc com o server
    local weld    = Instance.new("WeldConstraint")
    weld.Part0    = anchor
    weld.Part1    = myHRP
    weld.Parent   = anchor

    task.wait(0.1) -- deixa o server registrar a posicao "parada"

    -- Remove weld e aplica o fling enquanto server ve posicao antiga
    weld:Destroy()

    local startTime = tick()
    local passes    = 0

    repeat
        tHRP = getHRP(targetPlayer)
        if not tHRP then break end
        passes = passes + 1

        -- Teleporta em cima do alvo
        myHRP.CFrame = CFrame.new(tHRP.Position + Vector3.new(0,0.2,0))

        -- Spin e velocidade extrema (maior que fling normal)
        myHRP.AssemblyAngularVelocity = Vector3.new(9e9,9e9,9e9)

        local vx = math.random(0,1)==0 and 9e9 or -9e9
        local vz = math.random(0,1)==0 and 9e9 or -9e9
        myHRP.AssemblyLinearVelocity = Vector3.new(vx, 9e9, vz)

        tHRP.AssemblyLinearVelocity  = Vector3.new(vx, 9e9, vz)
        tHRP.AssemblyAngularVelocity = Vector3.new(9e9,9e9,9e9)

        task.wait()
    until passes >= 8
        or tick() > startTime + 2.5
        or not targetPlayer.Parent

    anchor:Destroy()
    if hum then hum.PlatformStand = false end
    task.wait(0.1)
    for i = 1, 8 do
        myHRP.CFrame                  = savedCF
        myHRP.AssemblyLinearVelocity  = Vector3.new(0,0,0)
        myHRP.AssemblyAngularVelocity = Vector3.new(0,0,0)
        task.wait()
    end
end

-- =============================================
-- ORBIT FLING MAX
-- Orbita em velocidade extrema criando
-- campo de forca ao redor do alvo,
-- cada colisao aplica velocidade brutal
-- =============================================
local function executeOrbitFling(targetPlayer)
    if not targetPlayer then return end
    local myChar = lp.Character
    local myHRP  = myChar and myChar:FindFirstChild("HumanoidRootPart")
    local tHRP   = getHRP(targetPlayer)
    if not myHRP or not tHRP then return end

    local savedCF   = myHRP.CFrame
    local hum       = myChar:FindFirstChildOfClass("Humanoid")
    if hum then hum.PlatformStand = true end

    local angle     = 0
    local radius    = 2
    local startTime = tick()
    local passes    = 0

    repeat
        tHRP = getHRP(targetPlayer)
        if not tHRP then break end

        passes = passes + 1
        angle  = angle + 45 -- orbita rapida

        local ox = math.cos(math.rad(angle)) * radius
        local oz = math.sin(math.rad(angle)) * radius

        -- Teleporta na orbita
        myHRP.CFrame = CFrame.new(tHRP.Position + Vector3.new(ox, 0.2, oz))

        -- Spin extremo
        myHRP.AssemblyAngularVelocity = Vector3.new(9e8,9e8,9e8)

        -- Velocidade apontando PARA o alvo (colisao intencional)
        local dir = (tHRP.Position - myHRP.Position)
        if dir.Magnitude > 0 then dir = dir.Unit end
        myHRP.AssemblyLinearVelocity = dir * 9e8

        -- A cada 4 passes aplica velocidade brutal no alvo
        if passes % 4 == 0 then
            local vx = math.random(0,1)==0 and 9e8 or -9e8
            local vz = math.random(0,1)==0 and 9e8 or -9e8
            tHRP.AssemblyLinearVelocity  = Vector3.new(vx, 9e8, vz)
            tHRP.AssemblyAngularVelocity = Vector3.new(9e8,9e8,9e8)
        end

        task.wait()
    until passes >= 32 -- 32 passes = ~8 voltas completas
        or tick() > startTime + 3
        or not targetPlayer.Parent

    -- Blast final
    tHRP = getHRP(targetPlayer)
    if tHRP then
        tHRP.AssemblyLinearVelocity  = Vector3.new(9e8,9e8,9e8)
        tHRP.AssemblyAngularVelocity = Vector3.new(9e8,9e8,9e8)
    end

    if hum then hum.PlatformStand = false end
    task.wait(0.1)
    for i = 1, 8 do
        myHRP.CFrame                  = savedCF
        myHRP.AssemblyLinearVelocity  = Vector3.new(0,0,0)
        myHRP.AssemblyAngularVelocity = Vector3.new(0,0,0)
        task.wait()
    end
end

-- =============================================
-- VOID FLING
-- Calcula direcao oposta ao centro do mapa
-- e aplica velocidade nessa direcao para
-- mandar o alvo para o void
-- =============================================
local function executeVoidFling(targetPlayer)
    if not targetPlayer then return end
    local myChar = lp.Character
    local myHRP  = myChar and myChar:FindFirstChild("HumanoidRootPart")
    local tHRP   = getHRP(targetPlayer)
    if not myHRP or not tHRP then return end

    local savedCF = myHRP.CFrame
    local hum     = myChar:FindFirstChildOfClass("Humanoid")
    if hum then hum.PlatformStand = true end

    -- Calcula direcao do alvo para longe do centro (0,0,0)
    local targetPos = tHRP.Position
    local voidDir   = Vector3.new(targetPos.X, -1, targetPos.Z) -- horizontal + para baixo
    if voidDir.Magnitude > 0 then voidDir = voidDir.Unit end

    -- Teleporta em cima do alvo
    myHRP.CFrame = CFrame.new(tHRP.Position + Vector3.new(0,0.2,0))
    myHRP.AssemblyAngularVelocity = Vector3.new(9e8,9e8,9e8)

    -- Aplica velocidade na direcao do void (para baixo e para fora)
    local voidVelocity = voidDir * 9e8
    myHRP.AssemblyLinearVelocity = voidVelocity

    -- Aplica no alvo diretamente
    for i = 1, 5 do
        tHRP = getHRP(targetPlayer)
        if not tHRP then break end
        tHRP.AssemblyLinearVelocity  = voidVelocity + Vector3.new(0,-9e8,0)
        tHRP.AssemblyAngularVelocity = Vector3.new(9e8,9e8,9e8)
        task.wait()
    end

    if hum then hum.PlatformStand = false end
    task.wait(0.1)
    for i = 1, 6 do
        myHRP.CFrame                  = savedCF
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
                r.Size = Vector3.new(HITBOX_SIZE,HITBOX_SIZE,HITBOX_SIZE)
                r.Transparency = 0.7
                r.CanCollide = false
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
            p.Character.HumanoidRootPart.Size = Vector3.new(2,2,1)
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
-- XERIFE
-- =============================================
local silentAimConn  = nil
local lastShot       = 0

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
        cam.CFrame = CFrame.new(cam.CFrame.Position, head.Position)
        if tick() - lastShot < 0.5 then return end
        lastShot = tick()
        local myChar = lp.Character
        if not myChar then return end
        local gun = myChar:FindFirstChild("Gun")      or lp.Backpack:FindFirstChild("Gun")
                 or myChar:FindFirstChild("Revolver") or lp.Backpack:FindFirstChild("Revolver")
        if not gun then return end
        if gun.Parent == lp.Backpack then myChar.Humanoid:EquipTool(gun) end
        local handle = gun:FindFirstChild("Handle")
        if handle then handle.CFrame = head.CFrame end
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
        local sp, onScreen = cam:WorldToScreenPoint(head.Position)
        if onScreen then
            mousemoverel(sp.X-(cam.ViewportSize.X/2), sp.Y-(cam.ViewportSize.Y/2))
        end
    end)
end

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
    local handle = gun:FindFirstChild("Handle")
    local mHead  = murder.Character:FindFirstChild("Head")
    local mHRP   = getHRP(murder)
    if handle and mHRP then
        handle.CFrame = mHRP.CFrame
        task.wait(0.05)
        if mHead then handle.CFrame = mHead.CFrame end
    end
end

-- =============================================
-- CAMERA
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
end)

-- =============================================
-- DROPDOWNS CENTRALIZADOS
-- =============================================
local dropdownRefs = {}
local function refreshDropdowns()
    local names = getPlayerNames()
    for _, ref in pairs(dropdownRefs) do
        pcall(function() ref:SetOptions(names) end)
    end
end

Players.PlayerAdded:Connect(function()
    task.wait(0.5)
    refreshDropdowns()
end)
Players.PlayerRemoving:Connect(function()
    task.wait(0.3)
    refreshDropdowns()
end)

-- =============================================
-- UI
-- =============================================
local T1 = Window:MakeTab({"Home",      ""})
local T2 = Window:MakeTab({"Inocente",  ""})
local T3 = Window:MakeTab({"Assassino", ""})
local T4 = Window:MakeTab({"Xerife",    ""})
local T5 = Window:MakeTab({"Troll",     ""})
local T6 = Window:MakeTab({"Misc",      ""})

T1:AddParagraph({"Cherry Hub v3.8", "Max Power: Flings reescritos, VoidFling, ESP corrigido."})

-- ABA INOCENTE
T2:AddSection({"Combate"})
T2:AddToggle({Name="ESP (Murder e Xerife)", Default=false, Callback=function(v)
    ESP_ENABLED = v; if not v then removeAllESP() end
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
T2:AddParagraph({"Info", "Pega armas que caem no chao automaticamente."})

T2:AddSection({"Farm de Moedas"})
T2:AddToggle({Name="Ativar Auto Farm", Default=false, Callback=function(v)
    COIN_ENABLED = v; if v then startCoinFarm() end
end})
T2:AddSlider({Name="Velocidade do Farm", Min=10, Max=200, Default=60, Callback=function(v) FARM_SPEED=v end})
T2:AddParagraph({"Aviso", "Velocidade alta pode causar kick."})

-- ABA ASSASSINO
T3:AddSection({"ESP Assassino"})
T3:AddToggle({Name="ESP (Inocentes e Xerife)", Default=false, Callback=function(v)
    ESP_ASSASSINO_ENABLED = v; if not v then removeAllESP() end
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
    KILLAURA_ENABLED = v; if v then startKillAura() end
end})

-- ABA XERIFE
T4:AddSection({"Mira"})
T4:AddToggle({Name="Silent Aim", Default=false, Callback=function(v)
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
T4:AddParagraph({"Info", "Silent Aim atira sozinho quando Murder aparece na tela. Auto Atirar funciona em qualquer distancia."})

-- ABA TROLL
T5:AddSection({"Selecionar Alvo"})
local pd = T5:AddDropdown({
    Name="Escolher Player", Options=getPlayerNames(), Default="",
    Callback=function(v) selectedPlayer = Players:FindFirstChild(v) end
})
table.insert(dropdownRefs, pd)

T5:AddSection({"Acoes no Alvo"})
T5:AddToggle({Name="Fling Alvo Infinito", Default=false, Callback=function(v)
    flingTargetLoop = v
    task.spawn(function()
        while flingTargetLoop do
            if selectedPlayer then executeFling(selectedPlayer) end
            task.wait(0.2)
        end
    end)
end})
T5:AddToggle({Name="ESP Alvo", Default=false, Callback=function(v)
    playerEspEnabled = v
    if not v and selectedPlayer then removeESP(selectedPlayer) end
end})
T5:AddToggle({Name="View Alvo", Default=false, Callback=function(v) viewEnabled = v end})

T5:AddSection({"Caos Total"})
T5:AddButton({"Fling All", function()
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= lp and p.Character then
            task.spawn(function() executeFling(p) end)
            task.wait(0.05)
        end
    end
end})
T5:AddButton({"GhostFling Murder", function()
    local m = getMurder(); if m then task.spawn(function() executeGhostFling(m) end) end
end})
T5:AddButton({"GhostFling Xerife", function()
    local x = getXerife(); if x then task.spawn(function() executeGhostFling(x) end) end
end})
T5:AddButton({"Orbit Fling Murder", function()
    local m = getMurder(); if m then task.spawn(function() executeOrbitFling(m) end) end
end})
T5:AddButton({"Orbit Fling Xerife", function()
    local x = getXerife(); if x then task.spawn(function() executeOrbitFling(x) end) end
end})
T5:AddButton({"Orbit Fling ALL", function()
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= lp and p.Character then
            task.spawn(function() executeOrbitFling(p) end)
            task.wait(0.05)
        end
    end
end})
T5:AddButton({"Void Fling Murder", function()
    local m = getMurder(); if m then task.spawn(function() executeVoidFling(m) end) end
end})
T5:AddButton({"Void Fling Xerife", function()
    local x = getXerife(); if x then task.spawn(function() executeVoidFling(x) end) end
end})
T5:AddButton({"Void Fling ALL", function()
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= lp and p.Character then
            task.spawn(function() executeVoidFling(p) end)
            task.wait(0.05)
        end
    end
end})

-- FUNCOES EM DESENVOLVIMENTO
T5:AddSection({"Funcoes em Desenvolvimento"})
local dd = T5:AddDropdown({
    Name="Escolher Alvo (Dev)", Options=getPlayerNames(), Default="",
    Callback=function(v) devSelectedPlayer = Players:FindFirstChild(v) end
})
table.insert(dropdownRefs, dd)

T5:AddButton({"Fling Alvo", function()
    if devSelectedPlayer then task.spawn(function() executeFling(devSelectedPlayer) end) end
end})
T5:AddButton({"GhostFling Alvo", function()
    if devSelectedPlayer then task.spawn(function() executeGhostFling(devSelectedPlayer) end) end
end})
T5:AddButton({"Orbit Fling Alvo", function()
    if devSelectedPlayer then task.spawn(function() executeOrbitFling(devSelectedPlayer) end) end
end})
T5:AddButton({"Void Fling Alvo", function()
    if devSelectedPlayer then task.spawn(function() executeVoidFling(devSelectedPlayer) end) end
end})
T5:AddToggle({Name="View ESP Alvo (Dev)", Default=false, Callback=function(v)
    playerEspEnabled = v; viewEnabled = v
    if not v and devSelectedPlayer then removeESP(devSelectedPlayer) end
end})
T5:AddParagraph({"Aviso Dev", "Funcoes em teste."})

-- ABA MISC
T6:AddSection({"Movimentacao"})
T6:AddSlider({Name="Velocidade", Min=16, Max=150, Default=16, Callback=function(v)
    if lp.Character then lp.Character.Humanoid.WalkSpeed = v end
end})
T6:AddSlider({Name="Pulo", Min=50, Max=300, Default=50, Callback=function(v)
    if lp.Character then lp.Character.Humanoid.JumpPower = v end
end})

Window:SelectTab(T1)
