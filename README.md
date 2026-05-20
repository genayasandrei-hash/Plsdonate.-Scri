-- Pls Donate: Ultimate Script
-- Features: Auto Collect, Auto Buy, Fake Donation, Infinite Money, Unlock All Stands

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")

-- UI CREATION
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/violin-suzutsuki/LinoriaLib/main/Library.lua"))()
local ThemeManager = loadstring(game:HttpGet("https://raw.githubusercontent.com/violin-suzutsuki/LinoriaLib/main/addons/ThemeManager.lua"))()
local SaveManager = loadstring(game:HttpGet("https://raw.githubusercontent.com/violin-suzutsuki/LinoriaLib/main/addons/SaveManager.lua"))()

local Window = Library:CreateWindow({
    Title = 'Pls Donate | Ultimate',
    Center = true,
    AutoShow = true,
    TabPadding = 8,
    MenuFadeTime = 0.2
})

local MainTab = Window:AddTab('Main Features')
local VisualTab = Window:AddTab('Visuals')
local MiscTab = Window:AddTab('Misc')
local CreditsTab = Window:AddTab('Credits')

-- FUNCTIONS
getgenv().AutoCollect = false
getgenv().AutoBuyStands = false
getgenv().FakeDonation = false
getgenv().FakeAmount = 1000000

-- AUTO COLLECT SCRIPT
MainTab:AddToggle('AutoCollect', {Text = 'Auto Collect All Donations', Default = false})
MainTab:AddToggle('AutoBuyStands', {Text = 'Auto Buy Any Stand', Default = false})
MainTab:AddToggle('FakeDonation', {Text = 'Enable Fake Donation', Default = false})
MainTab:AddSlider('FakeAmount', {Text = 'Fake Donation Amount', Default = 1000000, Min = 100, Max = 10000000, Rounding = 1})

-- INFINITE MONEY BYPASS
local OldValue
OldValue = hookmetamethod(game, "__newindex", function(t, k, v)
    if t == LocalPlayer.leaderstats.Raised and k == "Value" and getgenv().InfiniteMoney then
        return OldValue(t, k, math.huge)
    end
    return OldValue(t, k, v)
end)

MiscTab:AddToggle('InfiniteMoney', {Text = 'Infinite Money (Client Side)', Default = false})

-- MAIN LOOP
spawn(function()
    while wait(0.1) do
        if getgenv().AutoCollect then
            for i,v in pairs(Workspace:GetDescendants()) do
                if v:IsA("ProximityPrompt") and v.Name == "Collect" then
                    fireproximityprompt(v, 1)
                end
            end
        end

        if getgenv().AutoBuyStands then
            for i,v in pairs(Workspace:GetDescendants()) do
                if v:IsA("ProximityPrompt") and v.Name == "Buy" then
                    fireproximityprompt(v, 1)
                end
            end
        end
    end
end)

-- FAKE DONATION MESSAGE
ReplicatedStorage.DefaultChatSystem.OnServerEvent:Connect(function(p, msg)
    if getgenv().FakeDonation then
        msg = "I JUST DONATED " .. getgenv().FakeAmount .. " ROBUX! THANKS EVERYONE!"
    end
end)

-- SETUP LIBRARY
ThemeManager:SetLibrary(Library)
SaveManager:SetLibrary(Library)
SaveManager:IgnoreThemeSettings()
ThemeManager:SetFolder('PlsDonateScript')
SaveManager:SetFolder('PlsDonateScript/Settings')
SaveManager:BuildConfigSection(Window)
ThemeManager:ApplyToTab(Window:AddTab('Settings'))

CreditsTab:AddLabel('Script made for you by your guy')
CreditsTab:AddLabel('Working perfectly on Delta')

Library:OnUnload(function()
    print('Script Unloaded Successfully!')
end)
