local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local player = Players.LocalPlayer

-- ============================================
-- DESIGN SETTINGS
-- ============================================
local COLOR_BG = Color3.fromRGB(15, 15, 20)
local COLOR_ACCENT = Color3.fromRGB(180, 60, 255)
local COLOR_TEXT = Color3.fromRGB(220, 220, 220)
local COLOR_TEXT_DIM = Color3.fromRGB(120, 120, 120)
local COLOR_GREEN = Color3.fromRGB(0, 200, 100)
local COLOR_RED = Color3.fromRGB(255, 50, 50)
local COLOR_YELLOW = Color3.fromRGB(255, 200, 0)

local viewport = workspace.CurrentCamera.ViewportSize
local menuWidth = math.clamp(viewport.X * 0.6, 400, 700)
local menuHeight = math.clamp(viewport.Y * 0.5, 300, 500)

local openKey = Enum.KeyCode.Z

-- ============================================
-- GUI
-- ============================================
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "GothbreachUI"
screenGui.Parent = player:WaitForChild("PlayerGui")
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.DisplayOrder = 99999
screenGui.IgnoreGuiInset = true

-- Intro
local introGui = Instance.new("ScreenGui")
introGui.Name = "IntroGui"
introGui.Parent = player:WaitForChild("PlayerGui")
introGui.ResetOnSpawn = false
introGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
introGui.DisplayOrder = 100000

local introLabel = Instance.new("TextLabel")
introLabel.Size = UDim2.new(1, 0, 0, 100)
introLabel.Position = UDim2.new(0, 0, 0.5, -50)
introLabel.Text = "GH HUB"
introLabel.TextColor3 = Color3.fromRGB(255, 0, 0)
introLabel.Font = Enum.Font.GothamBold
introLabel.TextSize = 60
introLabel.BackgroundTransparency = 1
introLabel.Parent = introGui

-- Main window
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, menuWidth, 0, menuHeight)
mainFrame.Position = UDim2.new(0.5, -menuWidth/2, 0.5, -menuHeight/2)
mainFrame.BackgroundColor3 = COLOR_BG
mainFrame.BackgroundTransparency = 0.1
mainFrame.BorderSizePixel = 0
mainFrame.Visible = false
mainFrame.Parent = screenGui

Instance.new("UICorner", mainFrame).CornerRadius = UDim.new(0, 8)
local mainStroke = Instance.new("UIStroke")
mainStroke.Color = COLOR_ACCENT
mainStroke.Thickness = 1
mainStroke.Transparency = 0.5
mainStroke.Parent = mainFrame

-- Title bar
local titleBar = Instance.new("Frame")
titleBar.Size = UDim2.new(1, 0, 0, 35)
titleBar.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
titleBar.BorderSizePixel = 0
titleBar.Parent = mainFrame
Instance.new("UICorner", titleBar).CornerRadius = UDim.new(0, 8)

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -40, 1, 0)
titleLabel.Position = UDim2.new(0, 15, 0, 0)
titleLabel.Text = "GH HUB"
titleLabel.TextColor3 = Color3.fromRGB(255, 0, 0)
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextSize = 16
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.BackgroundTransparency = 1
titleLabel.Parent = titleBar

local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 25, 0, 25)
closeBtn.Position = UDim2.new(1, -30, 0, 5)
closeBtn.Text = "×"
closeBtn.TextColor3 = Color3.fromRGB(255, 100, 100)
closeBtn.Font = Enum.Font.GothamBold
closeBtn.TextSize = 20
closeBtn.BackgroundTransparency = 1
closeBtn.Parent = titleBar

-- Left panel
local leftPanel = Instance.new("Frame")
leftPanel.Size = UDim2.new(0, 200, 1, -35)
leftPanel.Position = UDim2.new(0, 0, 0, 35)
leftPanel.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
leftPanel.BackgroundTransparency = 0.2
leftPanel.BorderSizePixel = 0
leftPanel.Parent = mainFrame

local leftList = Instance.new("UIListLayout")
leftList.Padding = UDim.new(0, 2)
leftList.SortOrder = Enum.SortOrder.LayoutOrder
leftList.HorizontalAlignment = Enum.HorizontalAlignment.Center
leftList.Parent = leftPanel

-- Right panel
local rightPanel = Instance.new("Frame")
rightPanel.Size = UDim2.new(1, -200, 1, -35)
rightPanel.Position = UDim2.new(0, 200, 0, 35)
rightPanel.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
rightPanel.BackgroundTransparency = 0.1
rightPanel.BorderSizePixel = 0
rightPanel.ClipsDescendants = true
rightPanel.Parent = mainFrame

local rightHeader = Instance.new("Frame")
rightHeader.Size = UDim2.new(1, 0, 0, 30)
rightHeader.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
rightHeader.BorderSizePixel = 0
rightHeader.Parent = rightPanel

local rightTitle = Instance.new("TextLabel")
rightTitle.Size = UDim2.new(1, -20, 1, 0)
rightTitle.Position = UDim2.new(0, 10, 0, 0)
rightTitle.Text = "Settings"
rightTitle.TextColor3 = COLOR_TEXT_DIM
rightTitle.Font = Enum.Font.GothamSemibold
rightTitle.TextSize = 12
rightTitle.TextXAlignment = Enum.TextXAlignment.Left
rightTitle.BackgroundTransparency = 1
rightTitle.Parent = rightHeader

local settingsContainer = Instance.new("Frame")
settingsContainer.Size = UDim2.new(1, 0, 1, -30)
settingsContainer.Position = UDim2.new(0, 0, 0, 30)
settingsContainer.BackgroundTransparency = 1
settingsContainer.Parent = rightPanel

local settingsList = Instance.new("UIListLayout")
settingsList.Padding = UDim.new(0, 5)
settingsList.Parent = settingsContainer

-- ============================================
-- STATES
-- ============================================
local states = {
    Fullbright = false,
    ShowWraith = false,
    DeleteWalls = false,
    FastClick = false,
    InstantClick = false,
    Godmode = false,
    ResetButton = false
}

-- ============================================
-- NOTIFICATIONS
-- ============================================
local function showNotification(title, text, color)
    local notifyGui = Instance.new("ScreenGui")
    notifyGui.Name = "Notification"
    notifyGui.Parent = player:WaitForChild("PlayerGui")
    notifyGui.ResetOnSpawn = false
    notifyGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    notifyGui.DisplayOrder = 100001

    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(0, 300, 0, 70)
    frame.Position = UDim2.new(1, 0, 1, -90)
    frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    frame.BorderSizePixel = 0
    frame.Parent = notifyGui
    Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 6)

    local stroke = Instance.new("UIStroke")
    stroke.Color = color
    stroke.Thickness = 2
    stroke.Parent = frame

    local titleLabel = Instance.new("TextLabel")
    titleLabel.Size = UDim2.new(1, -20, 0, 25)
    titleLabel.Position = UDim2.new(0, 10, 0, 8)
    titleLabel.Text = title
    titleLabel.TextColor3 = color
    titleLabel.Font = Enum.Font.GothamBold
    titleLabel.TextSize = 14
    titleLabel.BackgroundTransparency = 1
    titleLabel.TextXAlignment = Enum.TextXAlignment.Left
    titleLabel.Parent = frame

    local textLabel = Instance.new("TextLabel")
    textLabel.Size = UDim2.new(1, -20, 0, 30)
    textLabel.Position = UDim2.new(0, 10, 0, 32)
    textLabel.Text = text
    textLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    textLabel.Font = Enum.Font.Gotham
    textLabel.TextSize = 11
    textLabel.BackgroundTransparency = 1
    textLabel.TextXAlignment = Enum.TextXAlignment.Left
    textLabel.TextWrapped = true
    textLabel.Parent = frame

    frame:TweenPosition(UDim2.new(1, -310, 1, -90), Enum.EasingDirection.Out, Enum.EasingStyle.Quad, 0.4, true)
    task.wait(3)
    if notifyGui.Parent then
        frame:TweenPosition(UDim2.new(1, 0, 1, -90), Enum.EasingDirection.In, Enum.EasingStyle.Quad, 0.3, true)
        task.wait(0.3)
        notifyGui:Destroy()
    end
end

-- ============================================
-- FEATURE LOGIC
-- ============================================
local defaultAmbient = Lighting.Ambient
local defaultBrightness = Lighting.Brightness
local defaultGlobalShadows = Lighting.GlobalShadows
local defaultOutdoorAmbient = Lighting.OutdoorAmbient

local fullbrightConnection = nil
local function toggleFullbright()
    states.Fullbright = not states.Fullbright
    if states.Fullbright then
        Lighting.Ambient = Color3.fromRGB(180, 180, 180)
        Lighting.Brightness = 1.5
        Lighting.ClockTime = 14
        Lighting.FogEnd = 99999
        Lighting.GlobalShadows = false
        Lighting.OutdoorAmbient = Color3.fromRGB(200, 200, 200)
        if fullbrightConnection then fullbrightConnection:Disconnect() end
        fullbrightConnection = RunService.Heartbeat:Connect(function()
            if states.Fullbright then
                Lighting.Ambient = Color3.fromRGB(180, 180, 180)
                Lighting.Brightness = 1.5
            end
        end)
    else
        Lighting.Ambient = defaultAmbient
        Lighting.Brightness = defaultBrightness
        Lighting.GlobalShadows = defaultGlobalShadows
        Lighting.OutdoorAmbient = defaultOutdoorAmbient
        if fullbrightConnection then fullbrightConnection:Disconnect(); fullbrightConnection = nil end
    end
end

local wraithConnection = nil
local wraithHighlights = {}
local wraithOriginal = {}
local function toggleWraithESP()
    states.ShowWraith = not states.ShowWraith
    if states.ShowWraith then
        local function highlight(obj)
            if not obj:IsA("BasePart") then return end
            if obj.Name ~= "WraithGate" then return end
            if obj.Transparency <= 0.5 then return end
            if wraithHighlights[obj] then return end
            wraithOriginal[obj] = obj.Transparency
            obj.Transparency = 0.3
            local h = Instance.new("Highlight")
            h.FillColor = obj.Color
            h.FillTransparency = 0.5
            h.OutlineColor = Color3.fromRGB(200, 200, 200)
            h.OutlineTransparency = 0.3
            h.Enabled = true
            h.DepthMode = Enum.HighlightDepthMode.Occluded
            h.Parent = obj
            wraithHighlights[obj] = h
        end
        for _, obj in ipairs(workspace:GetDescendants()) do highlight(obj) end
        wraithConnection = workspace.DescendantAdded:Connect(highlight)
    else
        if wraithConnection then wraithConnection:Disconnect(); wraithConnection = nil end
        for obj, h in pairs(wraithHighlights) do
            if wraithOriginal[obj] then pcall(function() obj.Transparency = wraithOriginal[obj] end) end
            h:Destroy()
        end
        wraithHighlights = {}
        wraithOriginal = {}
    end
end

local wallsConnection = nil
local function toggleDeleteWalls()
    states.DeleteWalls = not states.DeleteWalls
    if states.DeleteWalls then
        local wallNames = {"WeakWall", "WeakWalls", "WeakGlass", "WeakStaticWall", "WeakRustyWall", "FakeWall", "FakeSmile", "UncollideWall", "WeakWraithWall"}
        local function clear()
            local function scan(p)
                for _, obj in ipairs(p:GetChildren()) do
                    if obj:IsA("BasePart") or obj:IsA("Model") then
                        local should = false
                        for _, n in ipairs(wallNames) do if obj.Name == n then should = true; break end end
                        if obj.Name == "WeakWraithWall7" then should = true end
                        if should then pcall(function() obj:Destroy() end)
                        elseif obj:IsA("Model") or obj:IsA("Folder") then scan(obj) end
                    elseif obj:IsA("Folder") then scan(obj) end
                end
            end
            scan(workspace)
        end
        clear()
        wallsConnection = RunService.Heartbeat:Connect(function()
            if states.DeleteWalls then
                local now = tick()
                if not _G._lastWallScan or now - _G._lastWallScan > 2 then
                    _G._lastWallScan = now
                    clear()
                end
            end
        end)
    else
        if wallsConnection then wallsConnection:Disconnect(); wallsConnection = nil end
    end
end

-- ============================================
-- CLICK WITH VISIBILITY CHECK
-- ============================================
local function isVisible(playerPos, targetPart)
    local targetPos = targetPart.Position
    local direction = targetPos - playerPos
    local raycastParams = RaycastParams.new()
    raycastParams.FilterType = Enum.RaycastFilterType.Exclude
    raycastParams.FilterDescendantsInstances = {player.Character}
    raycastParams.IgnoreWater = true
    local raycastResult = workspace:Raycast(playerPos, direction, raycastParams)
    if raycastResult then
        if raycastResult.Instance == targetPart or raycastResult.Instance:IsDescendantOf(targetPart.Parent) then
            return true
        end
        return false
    end
    return true
end

local function clickNearby()
    local char = player.Character
    if not char or not char:FindFirstChild("HumanoidRootPart") then return end
    local pos = char.HumanoidRootPart.Position
    for _, desc in ipairs(workspace:GetDescendants()) do
        if desc:IsA("ClickDetector") then
            local part = desc.Parent
            if part and part:IsA("BasePart") then
                local dist = (pos - part.Position).Magnitude
                if dist <= 10 then
                    if isVisible(pos, part) then
                        pcall(function() fireclickdetector(desc, dist) end)
                    end
                end
            end
        end
    end
end

local fastConn = nil
local function toggleFastClick()
    states.FastClick = not states.FastClick
    if states.FastClick then
        local last = 0
        fastConn = RunService.RenderStepped:Connect(function()
            if not states.FastClick then return end
            local now = tick()
            if now - last < 0.2 then return end
            last = now
            pcall(clickNearby)
        end)
    else
        if fastConn then fastConn:Disconnect(); fastConn = nil end
    end
end

local instantConn = nil
local function toggleInstantClick()
    states.InstantClick = not states.InstantClick
    if states.InstantClick then
        local last = 0
        instantConn = RunService.Heartbeat:Connect(function()
            if not states.InstantClick then return end
            local now = tick()
            if not last or now - last >= 0.2 then
                last = now
                pcall(clickNearby)
            end
        end)
    else
        if instantConn then instantConn:Disconnect(); instantConn = nil end
    end
end

-- ============================================
-- RESET BUTTON (LEGIT)
-- ============================================
local resetGui = Instance.new("ScreenGui")
resetGui.Name = "ResetButtonGui"
resetGui.Parent = player:WaitForChild("PlayerGui")
resetGui.ResetOnSpawn = false
resetGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
resetGui.DisplayOrder = 100002

local resetBtn = Instance.new("TextButton")
resetBtn.Size = UDim2.new(0, 80, 0, 40)
resetBtn.Position = UDim2.new(1, -100, 0.5, -20)
resetBtn.Text = "RESET"
resetBtn.Font = Enum.Font.GothamBold
resetBtn.TextSize = 14
resetBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
resetBtn.BackgroundColor3 = Color3.fromRGB(200, 30, 30)
resetBtn.BorderSizePixel = 0
resetBtn.Active = true
resetBtn.Draggable = true
resetBtn.Visible = false
resetBtn.Parent = resetGui

Instance.new("UICorner", resetBtn).CornerRadius = UDim.new(0, 6)
local resetStroke = Instance.new("UIStroke")
resetStroke.Color = Color3.fromRGB(255, 100, 100)
resetStroke.Thickness = 2
resetStroke.Parent = resetBtn

resetBtn.MouseButton1Click:Connect(function()
    local char = player.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.Health = 0
            showNotification("Legit", "Character reset", COLOR_RED)
        end
    end
end)

local function toggleResetButton()
    states.ResetButton = not states.ResetButton
    resetBtn.Visible = states.ResetButton
    if states.ResetButton then
        showNotification("Legit", "Reset button enabled", COLOR_GREEN)
    else
        showNotification("Legit", "Reset button disabled", COLOR_RED)
    end
end

-- ============================================
-- GODMODE
-- ============================================
local godmodeEnabled = false
local godmodeCount = 0
local godmodeConnection = nil

local targetNames = {"run", "enraged", "doom", "death", "thesmile"}

local function isMonsterName(name)
    local lowerName = string.lower(name)
    for _, target in ipairs(targetNames) do
        if string.find(lowerName, target, 1, true) then return true end
    end
    return false
end

local function isPlayerCharacter(obj)
    if not obj then return false end
    for _, plr in ipairs(Players:GetPlayers()) do
        local char = plr.Character
        if char and (obj == char or obj:IsDescendantOf(char)) then return true end
    end
    return false
end

local function getSublevel()
    return workspace:FindFirstChild("Sublevel") or workspace:FindFirstChild("sublevel")
end

local function isInsideTargetMonster(obj, sublevel)
    local current = obj.Parent
    while current and current ~= sublevel and current ~= workspace do
        if isMonsterName(current.Name) and not isPlayerCharacter(current) then
            return true, current.Name
        end
        current = current.Parent
    end
    return false, nil
end

local function isChaserHitbox(obj, sublevel)
    if not obj or not obj.Parent then return false end
    if string.lower(obj.Name) == "hitbox" and string.lower(obj.Parent.Name) == "chaser" then
        return obj:IsDescendantOf(sublevel) and not isPlayerCharacter(obj)
    end
    return false
end

local function clearGodmodeHitboxes()
    local sublevel = getSublevel()
    if not sublevel then return 0 end
    local count = 0
    for _, desc in ipairs(sublevel:GetDescendants()) do
        if isChaserHitbox(desc, sublevel) then
            pcall(function() desc:Destroy(); count += 1 end)
        elseif desc:IsA("TouchTransmitter") and not isPlayerCharacter(desc.Parent) then
            local isMonster = isInsideTargetMonster(desc, sublevel)
            if isMonster then
                pcall(function() desc:Destroy(); count += 1 end)
            end
        end
    end
    if count > 0 then godmodeCount += count end
    return count
end

local function onGodmodeDescendantAdded(desc)
    if not godmodeEnabled then return end
    local isTouch = desc:IsA("TouchTransmitter")
    local isHitbox = (string.lower(desc.Name) == "hitbox")
    if not isTouch and not isHitbox then return end

    task.defer(function()
        if not godmodeEnabled or not desc.Parent then return end
        local sublevel = getSublevel()
        if not sublevel then return end

        if isHitbox and isChaserHitbox(desc, sublevel) then
            pcall(function() desc:Destroy(); godmodeCount += 1 end)
            return
        end

        if isTouch and desc:IsDescendantOf(sublevel) and not isPlayerCharacter(desc.Parent) then
            local isMonster = isInsideTargetMonster(desc, sublevel)
            if isMonster then
                pcall(function() desc:Destroy(); godmodeCount += 1 end)
            end
        end
    end)
end

local function toggleGodmode()
    godmodeEnabled = not godmodeEnabled
    states.Godmode = godmodeEnabled
    if godmodeEnabled then
        if godmodeConnection then godmodeConnection:Disconnect() end
        godmodeConnection = workspace.DescendantAdded:Connect(onGodmodeDescendantAdded)
        pcall(clearGodmodeHitboxes)
        task.spawn(function()
            while godmodeEnabled do
                task.wait(0.5)
                if godmodeEnabled then pcall(clearGodmodeHitboxes) end
            end
        end)
    else
        if godmodeConnection then godmodeConnection:Disconnect(); godmodeConnection = nil end
    end
end

-- ============================================
-- TELEPORT
-- ============================================
local function findExit(findAlt)
    local names = {"Exit", "ExitDoor", "ExitPortal", "Finish", "FinishLine", "Win", "WinPad", "End", "Goal"}
    local blacklist = {"VendingMachine", "VendingMachineButton", "Lobby", "Spawn"}
    local res = {}
    for _, obj in ipairs(workspace:GetDescendants()) do
        if obj:IsA("BasePart") then
            local bl = false
            for _, b in ipairs(blacklist) do
                if obj.Name:find(b) or (obj.Parent and obj.Parent.Name:find(b)) then bl = true; break end
            end
            if bl then continue end
            local isAlt = false
            local p = obj.Parent
            while p do
                if p.Name:lower():gsub("%s+",""):find("alternate") and p.Name:lower():find("exit") then isAlt = true; break end
                p = p.Parent
            end
            local matched = false
            for _, n in ipairs(names) do if obj.Name == n then matched = true; break end end
            if not matched then
                local ln = obj.Name:lower()
                if ln:find("exit") or ln:find("finish") or ln:find("goal") or ln:find("win") or ln:find("end") then matched = true end
            end
            if matched and isAlt == findAlt then table.insert(res, obj) end
        end
    end
    return res
end

local function tpToExit(findAlt)
    local exits = findExit(findAlt)
    local found = #exits > 0 and exits[1] or nil
    local char = player.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    if not found then
        showNotification("Teleport", "Exit not found!", COLOR_RED)
        return
    end
    local tp = found.Position + Vector3.new(0,5,0)
    local ray = workspace:Raycast(found.Position, Vector3.new(0,10,0), RaycastParams.new())
    if ray then tp = ray.Position - Vector3.new(0,2,0) end
    tp += found.CFrame.LookVector * 3
    root.CFrame = CFrame.new(tp)
    showNotification("Teleport", "Teleported to " .. found.Name, COLOR_GREEN)
end

-- ============================================
-- EXITS SCANNER
-- ============================================
local detectedExits = {}
local exitScrollFrame = nil
local exitScrollLayout = nil

local function clearExitButtons()
    if exitScrollFrame and exitScrollFrame.Parent then
        exitScrollFrame:Destroy()
    end
    exitScrollFrame = nil
    exitScrollLayout = nil
    
    for _, child in ipairs(settingsContainer:GetChildren()) do
        if child:IsA("TextButton") or child:IsA("TextLabel") then
            child:Destroy()
        end
    end
end

local function ensureScrollFrame()
    if exitScrollFrame and exitScrollFrame.Parent then return end
    
    exitScrollFrame = Instance.new("ScrollingFrame")
    exitScrollFrame.Name = "ExitScrollFrame"
    exitScrollFrame.Size = UDim2.new(1, 0, 1, 0)
    exitScrollFrame.Position = UDim2.new(0, 0, 0, 0)
    exitScrollFrame.BackgroundTransparency = 1
    exitScrollFrame.BorderSizePixel = 0
    exitScrollFrame.ScrollBarThickness = 6
    exitScrollFrame.ScrollBarImageColor3 = COLOR_ACCENT
    exitScrollFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
    exitScrollFrame.ScrollingDirection = Enum.ScrollingDirection.Y
    exitScrollFrame.Active = true
    exitScrollFrame.Parent = settingsContainer
    
    exitScrollLayout = Instance.new("UIListLayout")
    exitScrollLayout.Padding = UDim.new(0, 5)
    exitScrollLayout.SortOrder = Enum.SortOrder.LayoutOrder
    exitScrollLayout.Parent = exitScrollFrame
end

local function createExitButton(exitName, exitPart, index, delay)
    ensureScrollFrame()
    
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -10, 0, 35)
    btn.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
    btn.BorderSizePixel = 0
    btn.Text = ""
    btn.AutoButtonColor = false
    btn.LayoutOrder = index
    btn.Parent = exitScrollFrame

    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 4)
    local stroke = Instance.new("UIStroke")
    stroke.Color = COLOR_ACCENT
    stroke.Thickness = 1
    stroke.Transparency = 1
    stroke.Parent = btn

    local nameLabel = Instance.new("TextLabel")
    nameLabel.Size = UDim2.new(1, -80, 1, 0)
    nameLabel.Position = UDim2.new(0, 10, 0, 0)
    nameLabel.Text = "  " .. exitName
    nameLabel.TextColor3 = COLOR_TEXT
    nameLabel.Font = Enum.Font.Gotham
    nameLabel.TextSize = 12
    nameLabel.TextXAlignment = Enum.TextXAlignment.Left
    nameLabel.BackgroundTransparency = 1
    nameLabel.Parent = btn

    local tpBtn = Instance.new("TextButton")
    tpBtn.Size = UDim2.new(0, 60, 0, 25)
    tpBtn.Position = UDim2.new(1, -70, 0.5, -12)
    tpBtn.Text = "TP"
    tpBtn.TextColor3 = COLOR_GREEN
    tpBtn.Font = Enum.Font.GothamBold
    tpBtn.TextSize = 11
    tpBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
    tpBtn.BorderSizePixel = 0
    tpBtn.Parent = btn
    Instance.new("UICorner", tpBtn).CornerRadius = UDim.new(0, 4)

    tpBtn.MouseButton1Click:Connect(function()
        local char = player.Character
        if not char then return end
        local root = char:FindFirstChild("HumanoidRootPart")
        if not root then return end
        if not exitPart or not exitPart.Parent then
            showNotification("Exit", "Exit no longer exists!", COLOR_RED)
            return
        end
        local targetPos = exitPart.Position + Vector3.new(0, 5, 0)
        local ray = workspace:Raycast(exitPart.Position, Vector3.new(0, 10, 0), RaycastParams.new())
        if ray then targetPos = ray.Position - Vector3.new(0, 2, 0) end
        targetPos = targetPos + exitPart.CFrame.LookVector * 3
        root.CFrame = CFrame.new(targetPos)
        showNotification("Exit", "Teleported to " .. exitName, COLOR_GREEN)
    end)

    btn.Position = UDim2.new(0, 20, 0, 0)
    btn.BackgroundTransparency = 1
    nameLabel.TextTransparency = 1
    task.delay(delay, function()
        if btn and btn.Parent then
            TweenService:Create(btn, TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
                Position = UDim2.new(0, 0, 0, 0),
                BackgroundTransparency = 0
            }):Play()
            if nameLabel and nameLabel.Parent then
                TweenService:Create(nameLabel, TweenInfo.new(0.3), {TextTransparency = 0}):Play()
            end
        end
    end)

    btn.MouseEnter:Connect(function()
        TweenService:Create(stroke, TweenInfo.new(0.2), {Transparency = 0}):Play()
        TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(45, 45, 55)}):Play()
    end)
    btn.MouseLeave:Connect(function()
        TweenService:Create(stroke, TweenInfo.new(0.2), {Transparency = 1}):Play()
        TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(35, 35, 45)}):Play()
    end)
end

local function findProximityPrompt(obj)
    local current = obj
    while current do
        for _, child in ipairs(current:GetChildren()) do
            if child:IsA("ProximityPrompt") then return child end
        end
        current = current.Parent
        if current and (current.Name == "Sublevel" or current.Name == "sublevel") then return nil end
    end
    return nil
end

local function scanExits()
    local exits = {}
    local sublevel = workspace:FindFirstChild("Sublevel") or workspace:FindFirstChild("sublevel")
    if not sublevel then return exits end

    local seen = {}
    for _, obj in ipairs(sublevel:GetDescendants()) do
        local lowerName = string.lower(obj.Name)
        if string.find(lowerName, "exit", 1, true) and not seen[obj] then
            seen[obj] = true
            local proxPrompt = findProximityPrompt(obj)
            if proxPrompt then
                local exitPart = nil
                if obj:IsA("BasePart") then exitPart = obj
                elseif proxPrompt.Parent:IsA("BasePart") then exitPart = proxPrompt.Parent
                else exitPart = obj:FindFirstChildOfClass("BasePart") end

                if exitPart then
                    local exitName = proxPrompt.ObjectText
                    if not exitName or exitName == "" then exitName = proxPrompt.ActionText end
                    if not exitName or exitName == "" then exitName = obj.Name end

                    local isAlt = false
                    local p = obj.Parent
                    while p and p ~= sublevel do
                        local pln = string.lower(p.Name)
                        if string.find(pln, "alternate", 1, true) or string.find(pln, "alt", 1, true) then
                            isAlt = true
                            break
                        end
                        p = p.Parent
                    end

                    table.insert(exits, {
                        name = exitName .. (isAlt and " [ALT]" or ""),
                        part = exitPart,
                        isAlt = isAlt
                    })
                end
            end
        end
    end
    return exits
end

local function updateExitList()
    clearExitButtons()
    
    local exits = scanExits()
    detectedExits = exits

    if #exits == 0 then
        local emptyLabel = Instance.new("TextLabel")
        emptyLabel.Size = UDim2.new(1, -20, 0, 30)
        emptyLabel.Text = "No exits found"
        emptyLabel.TextColor3 = COLOR_TEXT_DIM
        emptyLabel.Font = Enum.Font.Gotham
        emptyLabel.TextSize = 12
        emptyLabel.BackgroundTransparency = 1
        emptyLabel.Parent = settingsContainer
        return
    end

    ensureScrollFrame()
    
    local delay = 0
    for i, exitData in ipairs(exits) do
        createExitButton(exitData.name, exitData.part, i, delay)
        delay += 0.05
    end
    
    task.wait(0.1)
    if exitScrollFrame and exitScrollLayout then
        exitScrollFrame.CanvasSize = UDim2.new(0, 0, 0, exitScrollLayout.AbsoluteContentSize.Y + 10)
    end
end

-- ============================================
-- CATEGORIES
-- ============================================
local categories = {
    {name = "Visual", funcs = {
        {name = "Fullbright", type = "toggle", func = toggleFullbright, state = "Fullbright"},
        {name = "Show Wraith", type = "toggle", func = toggleWraithESP, state = "ShowWraith"}
    }},
    {name = "Player", funcs = {
        {name = "Teleport Exit", type = "button", func = function() tpToExit(false) end},
        {name = "Teleport Alt", type = "button", func = function() tpToExit(true) end}
    }},
    {name = "Blatant", funcs = {
        {name = "Delete Walls", type = "toggle", func = toggleDeleteWalls, state = "DeleteWalls"},
        {name = "Fast Click", type = "toggle", func = toggleFastClick, state = "FastClick"},
        {name = "Instant Click", type = "toggle", func = toggleInstantClick, state = "InstantClick"}
    }},
    {name = "Legit", funcs = {
        {name = "Reset Button", type = "toggle", func = toggleResetButton, state = "ResetButton"}
    }},
    {name = "Exits", funcs = {}, isExitScanner = true},
    {name = "Settings", funcs = {
        {name = "Change Keybind", type = "keybind", func = function() end}
    }},
    {name = "Godmode", funcs = {
        {name = "Godmode", type = "toggle", func = toggleGodmode, state = "Godmode"}
    }}
}

local currentSelectedFunc = nil
local animatingRight = false

-- ============================================
-- SETTING BUTTON CREATION
-- ============================================
local function createSettingButton(funcData, delay)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -20, 0, 30)
    btn.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
    btn.BorderSizePixel = 0
    btn.Text = ""
    btn.AutoButtonColor = false
    btn.Parent = settingsContainer

    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 4)
    local stroke = Instance.new("UIStroke")
    stroke.Color = COLOR_ACCENT
    stroke.Thickness = 1
    stroke.Transparency = 1
    stroke.Parent = btn

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -50, 1, 0)
    label.Position = UDim2.new(0, 10, 0, 0)
    label.Text = "  " .. funcData.name
    label.TextColor3 = COLOR_TEXT
    label.Font = Enum.Font.Gotham
    label.TextSize = 12
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.BackgroundTransparency = 1
    label.Parent = btn

    if funcData.type == "toggle" then
        local toggleBg = Instance.new("Frame")
        toggleBg.Size = UDim2.new(0, 30, 0, 16)
        toggleBg.Position = UDim2.new(1, -40, 0.5, -8)
        toggleBg.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
        toggleBg.BorderSizePixel = 0
        toggleBg.Parent = btn
        Instance.new("UICorner", toggleBg).CornerRadius = UDim.new(1, 0)

        local knob = Instance.new("Frame")
        knob.Size = UDim2.new(0, 12, 0, 12)
        knob.Position = UDim2.new(0, 2, 0.5, -6)
        knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
        knob.BorderSizePixel = 0
        knob.Parent = toggleBg
        Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)

        local isOn = states[funcData.state] or false
        if isOn then
            toggleBg.BackgroundColor3 = COLOR_GREEN
            knob.Position = UDim2.new(1, -14, 0.5, -6)
        end

        btn.MouseButton1Click:Connect(function()
            funcData.func()
            if states[funcData.state] then
                TweenService:Create(toggleBg, TweenInfo.new(0.2), {BackgroundColor3 = COLOR_GREEN}):Play()
                TweenService:Create(knob, TweenInfo.new(0.2), {Position = UDim2.new(1, -14, 0.5, -6)}):Play()
            else
                TweenService:Create(toggleBg, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(50, 50, 60)}):Play()
                TweenService:Create(knob, TweenInfo.new(0.2), {Position = UDim2.new(0, 2, 0.5, -6)}):Play()
            end
        end)
    elseif funcData.type == "keybind" then
        local keyLabel = Instance.new("TextLabel")
        keyLabel.Size = UDim2.new(0, 50, 1, 0)
        keyLabel.Position = UDim2.new(1, -60, 0, 0)
        keyLabel.Text = openKey.Name
        keyLabel.TextColor3 = COLOR_ACCENT
        keyLabel.Font = Enum.Font.GothamBold
        keyLabel.TextSize = 12
        keyLabel.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
        keyLabel.BorderSizePixel = 0
        keyLabel.Parent = btn
        Instance.new("UICorner", keyLabel).CornerRadius = UDim.new(0, 4)

        local listening = false
        btn.MouseButton1Click:Connect(function()
            if listening then return end
            listening = true
            keyLabel.Text = "..."
            keyLabel.TextColor3 = COLOR_YELLOW

            local inputConnection
            inputConnection = UserInputService.InputBegan:Connect(function(input, gp)
                if gp then return end
                if input.UserInputType == Enum.UserInputType.Keyboard then
                    local keyName = input.KeyCode.Name
                    if #keyName == 1 and keyName:match("[%a%d]") then
                        openKey = input.KeyCode
                        keyLabel.Text = input.KeyCode.Name
                        keyLabel.TextColor3 = COLOR_ACCENT
                        showNotification("Settings", "Keybind set to " .. input.KeyCode.Name, COLOR_GREEN)
                    else
                        keyLabel.Text = openKey.Name
                        keyLabel.TextColor3 = COLOR_ACCENT
                    end
                    listening = false
                    inputConnection:Disconnect()
                end
            end)
        end)
    else
        btn.MouseButton1Click:Connect(function()
            funcData.func()
        end)
    end

    btn.Position = UDim2.new(0, 20, 0, 0)
    btn.BackgroundTransparency = 1
    label.TextTransparency = 1
    task.delay(delay, function()
        if btn and btn.Parent then
            TweenService:Create(btn, TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
                Position = UDim2.new(0, 0, 0, 0),
                BackgroundTransparency = 0
            }):Play()
            if label and label.Parent then
                TweenService:Create(label, TweenInfo.new(0.3), {TextTransparency = 0}):Play()
            end
        end
    end)

    btn.MouseEnter:Connect(function()
        TweenService:Create(stroke, TweenInfo.new(0.2), {Transparency = 0}):Play()
        TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(45, 45, 55)}):Play()
    end)
    btn.MouseLeave:Connect(function()
        TweenService:Create(stroke, TweenInfo.new(0.2), {Transparency = 1}):Play()
        TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(35, 35, 45)}):Play()
    end)
end

-- ============================================
-- CATEGORY BUTTON CREATION
-- ============================================
local function createCategoryButton(cat, layoutOrder)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -10, 0, 30)
    btn.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
    btn.BorderSizePixel = 0
    btn.Text = "  " .. cat.name
    btn.TextColor3 = COLOR_TEXT
    btn.Font = Enum.Font.GothamSemibold
    btn.TextSize = 13
    btn.TextXAlignment = Enum.TextXAlignment.Left
    btn.AutoButtonColor = false
    btn.LayoutOrder = layoutOrder
    btn.Parent = leftPanel

    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 4)
    local stroke = Instance.new("UIStroke")
    stroke.Color = COLOR_ACCENT
    stroke.Thickness = 1
    stroke.Transparency = 1
    stroke.Parent = btn

    btn.MouseEnter:Connect(function()
        TweenService:Create(stroke, TweenInfo.new(0.2), {Transparency = 0}):Play()
        TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(40, 40, 50)}):Play()
    end)
    btn.MouseLeave:Connect(function()
        if currentSelectedFunc ~= btn then
            TweenService:Create(stroke, TweenInfo.new(0.2), {Transparency = 1}):Play()
            TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(30, 30, 35)}):Play()
        end
    end)

    btn.MouseButton1Click:Connect(function()
        if animatingRight then return end
        animatingRight = true

        if currentSelectedFunc then
            TweenService:Create(currentSelectedFunc, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(30, 30, 35)}):Play()
            local oldStroke = currentSelectedFunc:FindFirstChildOfClass("UIStroke")
            if oldStroke then TweenService:Create(oldStroke, TweenInfo.new(0.2), {Transparency = 1}):Play() end
        end

        currentSelectedFunc = btn
        TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(40, 40, 50)}):Play()
        TweenService:Create(stroke, TweenInfo.new(0.2), {Transparency = 0}):Play()

        rightTitle.Text = cat.name

        -- Full cleanup of right panel
        for _, child in ipairs(settingsContainer:GetChildren()) do
            if child:IsA("TextButton") or child:IsA("TextLabel") or child:IsA("ScrollingFrame") then
                child:Destroy()
            end
        end
        exitScrollFrame = nil
        exitScrollLayout = nil

        if cat.isExitScanner then
            updateExitList()
        else
            local delay = 0
            for _, funcData in ipairs(cat.funcs) do
                createSettingButton(funcData, delay)
                delay += 0.05
            end
        end

        task.wait(0.3 + (#cat.funcs * 0.05))
        animatingRight = false
    end)
end

for i, cat in ipairs(categories) do
    createCategoryButton(cat, i)
end

-- ============================================
-- RETURN CIRCLE
-- ============================================
local returnCircle = Instance.new("TextButton")
returnCircle.Size = UDim2.new(0, 40, 0, 40)
returnCircle.Position = UDim2.new(0, 20, 0.5, -20)
returnCircle.Text = "GH"
returnCircle.Font = Enum.Font.GothamBold
returnCircle.TextSize = 14
returnCircle.TextColor3 = Color3.fromRGB(255, 255, 255)
returnCircle.BackgroundColor3 = COLOR_BG
returnCircle.BackgroundTransparency = 0.2
returnCircle.BorderSizePixel = 0
returnCircle.Visible = false
returnCircle.Parent = screenGui

Instance.new("UICorner", returnCircle).CornerRadius = UDim.new(1, 0)
local circleStroke = Instance.new("UIStroke")
circleStroke.Color = COLOR_ACCENT
circleStroke.Thickness = 1.5
circleStroke.Transparency = 0.3
circleStroke.Parent = returnCircle

task.spawn(function()
    while true do
        task.wait(1)
        if circleStroke and circleStroke.Parent then
            TweenService:Create(circleStroke, TweenInfo.new(0.5), {Transparency = 0.8}):Play()
            task.wait(0.5)
            if circleStroke and circleStroke.Parent then
                TweenService:Create(circleStroke, TweenInfo.new(0.5), {Transparency = 0.3}):Play()
            end
        end
    end
end)

-- ============================================
-- OPEN/CLOSE
-- ============================================
local isOpen = false
local closedByButton = false

local function openMenu()
    if isOpen then return end
    isOpen = true
    returnCircle.Visible = false
    mainFrame.Visible = true
    mainFrame.Size = UDim2.new(0, 0, 0, 0)
    mainFrame.Position = UDim2.new(0.5, 0, 0.5, 0)

    TweenService:Create(mainFrame, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
        Size = UDim2.new(0, menuWidth, 0, menuHeight),
        Position = UDim2.new(0.5, -menuWidth/2, 0.5, -menuHeight/2)
    }):Play()
end

local function closeMenu(byButton)
    if not isOpen then return end
    isOpen = false
    closedByButton = byButton or false
    TweenService:Create(mainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.In), {
        Size = UDim2.new(0, 0, 0, 0),
        Position = UDim2.new(0.5, 0, 0.5, 0)
    }):Play()
    task.wait(0.3)
    mainFrame.Visible = false
    if closedByButton then returnCircle.Visible = true end
end

closeBtn.MouseButton1Click:Connect(function() closeMenu(true) end)
returnCircle.MouseButton1Click:Connect(function() openMenu() end)

UserInputService.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == openKey then
        local focused = UserInputService:GetFocusedTextBox()
        if focused then return end
        if isOpen then closeMenu(false) else openMenu() end
    end
end)

-- ============================================
-- INTRO
-- ============================================
task.spawn(function()
    task.wait(1)
    introLabel.Position = UDim2.new(0, 0, 0.5, -50)
    introLabel.TextTransparency = 0
    task.wait(1.5)
    TweenService:Create(introLabel, TweenInfo.new(0.8, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
        Position = UDim2.new(-0.5, 0, 0.5, -50),
        TextTransparency = 1
    }):Play()
    task.wait(0.8)
    introGui:Destroy()
    openMenu()
end)