loadstring(game:HttpGet("local ScreenGui = Instance.new("ScreenGui")
local OpenButton = Instance.new("TextButton")
local MainFrame = Instance.new("Frame")
local CloseButton = Instance.new("TextButton")
local SpeedBox = Instance.new("TextBox")
local ApplyButton = Instance.new("TextButton")
local TitleLabel = Instance.new("TextLabel")
local SpeedLabel = Instance.new("TextLabel")


ScreenGui.Parent = game.CoreGui
ScreenGui.Name = "KyielAutoclick"


OpenButton.Parent = ScreenGui
OpenButton.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
OpenButton.Position = UDim2.new(0, 10, 0.45, 0)
OpenButton.Size = UDim2.new(0, 140, 0, 45)
OpenButton.Font = Enum.Font.FredokaOne
OpenButton.Text = "Autoclick"
OpenButton.TextColor3 = Color3.fromRGB(255, 255, 255)
OpenButton.TextScaled = true
OpenButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = true
end)


MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
MainFrame.Position = UDim2.new(0.35, 0, 0.3, 0)
MainFrame.Size = UDim2.new(0, 300, 0, 200)
MainFrame.Visible = false
MainFrame.Active = true
MainFrame.Draggable = true


CloseButton.Parent = MainFrame
CloseButton.BackgroundColor3 = Color3.fromRGB(200, 40, 40)
CloseButton.Position = UDim2.new(0.91, 0, 0.03, 0)
CloseButton.Size = UDim2.new(0, 25, 0, 25)
CloseButton.Font = Enum.Font.FredokaOne
CloseButton.Text = "X"
CloseButton.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseButton.TextScaled = true
CloseButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = false
end)

TitleLabel.Parent = MainFrame
TitleLabel.BackgroundTransparency = 1
TitleLabel.Position = UDim2.new(0.03, 0, 0.02, 0)
TitleLabel.Size = UDim2.new(0, 200, 0, 25)
TitleLabel.Font = Enum.Font.FredokaOne
TitleLabel.Text = "Autoclick Configuration"
TitleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
TitleLabel.TextScaled = true


SpeedBox.Parent = MainFrame
SpeedBox.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
SpeedBox.Position = UDim2.new(0.1, 0, 0.3, 0)
SpeedBox.Size = UDim2.new(0, 240, 0, 35)
SpeedBox.Font = Enum.Font.FredokaOne
SpeedBox.PlaceholderText = "Speed (for example 50)"
SpeedBox.Text = "50"
SpeedBox.TextColor3 = Color3.fromRGB(255, 255, 255)
SpeedBox.TextScaled = true


ApplyButton.Parent = MainFrame
ApplyButton.BackgroundColor3 = Color3.fromRGB(40, 160, 80)
ApplyButton.Position = UDim2.new(0.1, 0, 0.55, 0)
ApplyButton.Size = UDim2.new(0, 240, 0, 35)
ApplyButton.Font = Enum.Font.FredokaOne
ApplyButton.Text = "Select speed"
ApplyButton.TextColor3 = Color3.fromRGB(255, 255, 255)
ApplyButton.TextScaled = true


SpeedLabel.Parent = MainFrame
SpeedLabel.BackgroundTransparency = 1
SpeedLabel.Position = UDim2.new(0.1, 0, 0.82, 0)
SpeedLabel.Size = UDim2.new(0, 240, 0, 25)
SpeedLabel.Font = Enum.Font.FredokaOne
SpeedLabel.Text = "Click speed: 50"
SpeedLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
SpeedLabel.TextScaled = true

local player = game:GetService("Players").LocalPlayer
local autoClickSpeed = 1 / 50
local autoClickEnabled = true

local function autoClickLoop()
    while true do
        if autoClickEnabled then
            local character = player.Character
            if character then
                local tool = character:FindFirstChildOfClass("Tool")
                if tool and tool:FindFirstChild("Handle") then
                    tool:Activate()
                end
            end
        end
        task.wait(autoClickSpeed)
    end
end

task.spawn(autoClickLoop)

ApplyButton.MouseButton1Click:Connect(function()
    local newSpeed = tonumber(SpeedBox.Text)
    if newSpeed and newSpeed > 0 then
        autoClickSpeed = 1 / newSpeed
        SpeedLabel.Text = "Actual Speed: " .. newSpeed
    else
        SpeedLabel.Text = "Invalid speed"
    end
end)

player.CharacterAdded:Connect(function()
    autoClickEnabled = true
end)

pcall(function()
    game:GetService("StarterGui"):SetCore("SendNotification", {local ScreenGui = Instance.new("ScreenGui")
local OpenButton = Instance.new("TextButton")
local MainFrame = Instance.new("Frame")
local CloseButton = Instance.new("TextButton")
local SpeedBox = Instance.new("TextBox")
local ApplyButton = Instance.new("TextButton")
local TitleLabel = Instance.new("TextLabel")
local SpeedLabel = Instance.new("TextLabel")


ScreenGui.Parent = game.CoreGui
ScreenGui.Name = "KyielAutoclick"


OpenButton.Parent = ScreenGui
OpenButton.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
OpenButton.Position = UDim2.new(0, 10, 0.45, 0)
OpenButton.Size = UDim2.new(0, 140, 0, 45)
OpenButton.Font = Enum.Font.FredokaOne
OpenButton.Text = "Autoclick"
OpenButton.TextColor3 = Color3.fromRGB(255, 255, 255)
OpenButton.TextScaled = true
OpenButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = true
end)


MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
MainFrame.Position = UDim2.new(0.35, 0, 0.3, 0)
MainFrame.Size = UDim2.new(0, 300, 0, 200)
MainFrame.
        Title = "Autoclick Loaded",
        Text = "Made by Kyiel",
        Duration = 7
    })
end)
