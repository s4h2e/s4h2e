-- Blade Ball Multi-Target Auto Clicker
-- Версия 2.0 - Улучшенный интерфейс с кружками-целями

local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")

local player = Players.LocalPlayer
local mouse = player:GetMouse()

-- Основные переменные
local autoClickEnabled = false
local clickSpeed = 0.2
local targets = {}
local nextTargetId = 1

-- Главный интерфейс
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "MultiAutoClickerGUI"
screenGui.Parent = CoreGui
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

-- Основное окно
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Parent = screenGui
mainFrame.Size = UDim2.new(0, 350, 0, 250)
mainFrame.Position = UDim2.new(0.5, -175, 0.1, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Draggable = true

-- Заголовок
local titleLabel = Instance.new("TextLabel")
titleLabel.Name = "TitleLabel"
titleLabel.Parent = mainFrame
titleLabel.Size = UDim2.new(1, 0, 0, 35)
titleLabel.Position = UDim2.new(0, 0, 0, 0)
titleLabel.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
titleLabel.TextColor3 = Color3.fromRGB(0, 200, 255)
titleLabel.Text = "MULTI-TARGET AUTO CLICKER"
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextSize = 16

-- Кнопка управления
local toggleButton = Instance.new("TextButton")
toggleButton.Name = "ToggleButton"
toggleButton.Parent = mainFrame
toggleButton.Size = UDim2.new(0, 140, 0, 45)
toggleButton.Position = UDim2.new(0.5, -70, 0.2, 0)
toggleButton.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
toggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
toggleButton.Text = "АКТИВИРОВАТЬ"
toggleButton.Font = Enum.Font.GothamBold
toggleButton.TextSize = 14

-- Настройка скорости
local speedLabel = Instance.new("TextLabel")
speedLabel.Name = "SpeedLabel"
speedLabel.Parent = mainFrame
speedLabel.Size = UDim2.new(0, 120, 0, 25)
speedLabel.Position = UDim2.new(0.05, 0, 0.45, 0)
speedLabel.BackgroundTransparency = 1
speedLabel.TextColor3 = Color3.fromRGB(200, 200, 255)
speedLabel.Text = "Скорость кликов:"
speedLabel.Font = Enum.Font.Gotham
speedLabel.TextSize = 12
speedLabel.TextXAlignment = Enum.TextXAlignment.Left

local speedBox = Instance.new("TextBox")
speedBox.Name = "SpeedBox"
speedBox.Parent = mainFrame
speedBox.Size = UDim2.new(0, 60, 0, 25)
speedBox.Position = UDim2.new(0.5, -30, 0.45, 0)
speedBox.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
speedBox.TextColor3 = Color3.fromRGB(255, 255, 255)
speedBox.Text = "0.2"
speedBox.Font = Enum.Font.Gotham
speedBox.TextSize = 12
speedBox.PlaceholderText = "0.1-2.0"

-- Кнопка добавления цели
local addTargetButton = Instance.new("TextButton")
addTargetButton.Name = "AddTargetButton"
addTargetButton.Parent = mainFrame
addTargetButton.Size = UDim2.new(0, 120, 0, 30)
addTargetButton.Position = UDim2.new(0.15, 0, 0.65, 0)
addTargetButton.BackgroundColor3 = Color3.fromRGB(0, 150, 100)
addTargetButton.TextColor3 = Color3.fromRGB(255, 255, 255)
addTargetButton.Text = "ДОБАВИТЬ ЦЕЛЬ"
addTargetButton.Font = Enum.Font.Gotham
addTargetButton.TextSize = 12

-- Кнопка очистки
local clearTargetsButton = Instance.new("TextButton")
clearTargetsButton.Name = "ClearTargetsButton"
clearTargetsButton.Parent = mainFrame
clearTargetsButton.Size = UDim2.new(0, 120, 0, 30)
clearTargetsButton.Position = UDim2.new(0.65, -120, 0.65, 0)
clearTargetsButton.BackgroundColor3 = Color3.fromRGB(150, 50, 50)
clearTargetsButton.TextColor3 = Color3.fromRGB(255, 255, 255)
clearTargetsButton.Text = "ОЧИСТИТЬ ВСЕ"
clearTargetsButton.Font = Enum.Font.Gotham
clearTargetsButton.TextSize = 12

-- Статус
local statusLabel = Instance.new("TextLabel")
statusLabel.Name = "StatusLabel"
statusLabel.Parent = mainFrame
statusLabel.Size = UDim2.new(1, -20, 0, 20)
statusLabel.Position = UDim2.new(0, 10, 0.85, 0)
statusLabel.BackgroundTransparency = 1
statusLabel.TextColor3 = Color3.fromRGB(255, 100, 100)
statusLabel.Text = "Статус: ВЫКЛ | Целей: 0"
statusLabel.Font = Enum.Font.Gotham
statusLabel.TextSize = 12
statusLabel.TextXAlignment = Enum.TextXAlignment.Left

-- Кнопка закрытия
local closeButton = Instance.new("TextButton")
closeButton.Name = "CloseButton"
closeButton.Parent = mainFrame
closeButton.Size = UDim2.new(0, 25, 0, 25)
closeButton.Position = UDim2.new(1, -30, 0, 5)
closeButton.BackgroundColor3 = Color3.fromRGB(255, 60, 60)
closeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
closeButton.Text = "X"
closeButton.Font = Enum.Font.GothamBold
closeButton.TextSize = 14

-- Функция создания кружка-цели
local function createTargetCircle(position)
    local targetId = nextTargetId
    nextTargetId += 1
    
    local circle = Instance.new("Frame")
    circle.Name = "TargetCircle_" .. targetId
    circle.Parent = screenGui
    circle.Size = UDim2.new(0, 35, 0, 35)
    circle.Position = UDim2.new(0, position.X - 17, 0, position.Y - 17)
    circle.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
    circle.BorderSizePixel = 0
    circle.Active = true
    circle.Draggable = true
    circle.ZIndex = 10
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(1, 0)
    corner.Parent = circle
    
    local outline = Instance.new("UIStroke")
    outline.Color = Color3.fromRGB(255, 255, 255)
    outline.Thickness = 2
    outline.Parent = circle
    
    local deleteButton = Instance.new("TextButton")
    deleteButton.Name = "DeleteButton"
    deleteButton.Parent = circle
    deleteButton.Size = UDim2.new(0, 15, 0, 15)
    deleteButton.Position = UDim2.new(1, -12, 0, -5)
    deleteButton.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    deleteButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    deleteButton.Text = "X"
    deleteButton.Font = Enum.Font.GothamBold
    deleteButton.TextSize = 10
    deleteButton.ZIndex = 11
    
    targets[targetId] = {
        circle = circle,
        position = position
    }
    
    -- Обработчик удаления цели
    deleteButton.MouseButton1Click:Connect(function()
        circle:Destroy()
        targets[targetId] = nil
        updateStatus()
    end)
    
    updateStatus()
    return targetId
end

-- Функция эмуляции клика мыши
local function simulateMouseClick(x, y)
    local virtualInput = game:GetService("VirtualInputManager")
    
    -- Движение мыши к цели
    virtualInput:SendMouseMoveEvent(x, y, game)
    
    -- Нажатие левой кнопки мыши
    virtualInput:SendMouseButtonEvent(x, y, 0, true, game, 1)
    task.wait(0.05)
    virtualInput:SendMouseButtonEvent(x, y, 0, false, game, 1)
end

-- Обновление статуса
local function updateStatus()
    local targetCount = 0
    for _ in pairs(targets) do
        targetCount += 1
    end
    
    statusLabel.Text = string.format("Статус: %s | Целей: %d", 
        autoClickEnabled and "ВКЛ" or "ВЫКЛ", targetCount)
    statusLabel.TextColor3 = autoClickEnabled and Color3.fromRGB(50, 255, 50) or Color3.fromRGB(255, 100, 100)
end

-- Обработчики событий
toggleButton.MouseButton1Click:Connect(function()
    autoClickEnabled = not autoClickEnabled
    
    if autoClickEnabled then
        toggleButton.Text = "ДЕАКТИВИРОВАТЬ"
        toggleButton.BackgroundColor3 = Color3.fromRGB(150, 30, 30)
    else
        toggleButton.Text = "АКТИВИРОВАТЬ"
        toggleButton.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
    end
    
    updateStatus()
end)

addTargetButton.MouseButton1Click:Connect(function()
    createTargetCircle(Vector2.new(mouse.X, mouse.Y))
end)

clearTargetsButton.MouseButton1Click:Connect(function()
    for targetId, targetData in pairs(targets) do
        targetData.circle:Destroy()
    end
    targets = {}
    updateStatus()
end)

speedBox.FocusLost:Connect(function()
    local newSpeed = tonumber(speedBox.Text)
    if newSpeed and newSpeed >= 0.05 and newSpeed <= 2.0 then
        clickSpeed = newSpeed
        speedBox.Text = string.format("%.2f", clickSpeed)
    else
        speedBox.Text = string.format("%.2f", clickSpeed)
    end
end)

closeButton.MouseButton1Click:Connect(function()
    screenGui:Destroy()
    autoClickEnabled = false
end)

-- Основной цикл автокликера
task.spawn(function()
    while task.wait(clickSpeed) do
        if autoClickEnabled then
            for targetId, targetData in pairs(targets) do
                if targetData.circle and targetData.circle.Parent then
                    local circlePos = targetData.circle.AbsolutePosition
                    local circleSize = targetData.circle.AbsoluteSize
                    local centerX = circlePos.X + circleSize.X / 2
                    local centerY = circlePos.Y + circleSize.Y / 2
                    
                    pcall(function()
                        simulateMouseClick(centerX, centerY)
                    end)
                end
            end
        end
    end
end)

-- Создание скругленных углов
local function createCorner(parent, radius)
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, radius or 6)
    corner.Parent = parent
    return corner
end

createCorner(mainFrame, 8)
createCorner(toggleButton, 8)
createCorner(speedBox, 6)
createCorner(addTargetButton, 6)
createCorner(clearTargetsButton, 6)
createCorner(closeButton, 12)

-- Инструкция для пользователя
warn("🎯 Multi-Target Auto Clicker активирован!")
warn("📌 Нажмите 'ДОБАВИТЬ ЦЕЛЬ' чтобы создать кружок-цель")
warn("🎮 Наведите курсор на кнопку F и нажмите 'ДОБАВИТЬ ЦЕЛЬ'")
warn("⚡ Настройте скорость кликов (0.05 - 2.0 секунды)")
warn("🔴 Кружки можно перемещать перетаскиванием")
warn("❌ Нажмите X на кружке чтобы удалить его")
