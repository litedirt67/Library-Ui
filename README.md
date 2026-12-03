============================================================
LITEDIRT GLASS UI LIBRARY - PANDUAN & KOMPONEN LENGKAP
============================================================

[1] LOAD LIBRARY & BUAT TAB
------------------------------------------------------------
local Lib = loadstring(game:HttpGet("https://raw.githubusercontent.com/litedirt67/Library-Ui/refs/heads/main/Litedirt.lib"))()

local win = Lib.new({
    Title = "LITEDIRT",
    DefaultTab = "Main",
    Width = 490,
    Height = 290
})

-- Ambil tab bawaan atau buat tab baru
local mainTab = win.Pages["Main"] or win:AddTab("Main")
local farmTab = win:AddTab("AutoFarm")

Catatan: Gunakan ZIndex >= 30 pada elemen di dalam tab agar teks dan kontrol berada di atas lapisan kaca/shimmer.


[2] HELPER KOMPONEN (SECTION, BUTTON, TOGGLE, INPUT)
------------------------------------------------------------
local TweenService = game:GetService("TweenService")

local function addSection(parent, order, text)
    local l = Instance.new("TextLabel")
    l.LayoutOrder = order
    l.Size = UDim2.new(1, 0, 0, 24)
    l.BackgroundTransparency = 1
    l.Text = text
    l.TextColor3 = Color3.fromRGB(255, 255, 255)
    l.Font = Enum.Font.GothamBold
    l.TextSize = 13
    l.TextXAlignment = Enum.TextXAlignment.Left
    l.ZIndex = 31
    l.Parent = parent
end

local function addBtn(parent, order, text, cb)
    local b = Instance.new("TextButton")
    b.LayoutOrder = order
    b.Size = UDim2.new(1, 0, 0, 34)
    b.BackgroundColor3 = Color3.fromRGB(25, 30, 40)
    b.BackgroundTransparency = 0.2
    b.Text = text
    b.TextColor3 = Color3.fromRGB(255, 255, 255)
    b.Font = Enum.Font.GothamBold
    b.TextSize = 12
    b.ZIndex = 31
    b.Parent = parent
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 8)

    local s = Instance.new("UIStroke", b)
    s.Color = Color3.fromRGB(255, 255, 255)
    s.Transparency = 0.75

    b.MouseButton1Click:Connect(function()
        if cb then cb(b) end
    end)
    return b
end

local function addToggle(parent, order, text, cb)
    local f = Instance.new("Frame")
    f.LayoutOrder = order
    f.Size = UDim2.new(1, 0, 0, 36)
    f.BackgroundColor3 = Color3.fromRGB(25, 30, 40)
    f.BackgroundTransparency = 0.2
    f.ZIndex = 30
    f.Parent = parent
    Instance.new("UICorner", f).CornerRadius = UDim.new(0, 10)

    local s = Instance.new("UIStroke", f)
    s.Color = Color3.fromRGB(255, 255, 255)
    s.Transparency = 0.75

    local l = Instance.new("TextLabel")
    l.Size = UDim2.new(1, -60, 1, 0)
    l.Position = UDim2.new(0, 12, 0, 0)
    l.BackgroundTransparency = 1
    l.Text = text
    l.TextColor3 = Color3.fromRGB(255, 255, 255)
    l.TextSize = 13
    l.Font = Enum.Font.GothamBold
    l.TextXAlignment = Enum.TextXAlignment.Left
    l.ZIndex = 31
    l.Parent = f

    local track = Instance.new("TextButton")
    track.AnchorPoint = Vector2.new(1, 0.5)
    track.Position = UDim2.new(1, -8, 0.5, 0)
    track.Size = UDim2.fromOffset(42, 22)
    track.BackgroundColor3 = Color3.fromRGB(60, 60, 75)
    track.Text = ""
    track.AutoButtonColor = false
    track.ZIndex = 31
    track.Parent = f
    Instance.new("UICorner", track).CornerRadius = UDim.new(1, 0)

    local knob = Instance.new("Frame")
    knob.AnchorPoint = Vector2.new(0, 0.5)
    knob.Position = UDim2.new(0, 2, 0.5, 0)
    knob.Size = UDim2.fromOffset(18, 18)
    knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    knob.ZIndex = 32
    knob.Parent = track
    Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)

    local state = false
    local function setState(v)
        state = v
        TweenService:Create(track, TweenInfo.new(0.2), {
            BackgroundColor3 = state and Color3.fromRGB(100, 180, 255) or Color3.fromRGB(60, 60, 75)
        }):Play()
        TweenService:Create(knob, TweenInfo.new(0.2), {
            Position = state and UDim2.new(1, -20, 0.5, 0) or UDim2.new(0, 2, 0.5, 0)
        }):Play()
        if cb then cb(state) end
    end

    track.MouseButton1Click:Connect(function()
        setState(not state)
    end)

    return {
        Frame = f,
        SetState = setState,
        GetState = function() return state end
    }
end

local function addInput(parent, order, text, def, cb)
    local f = Instance.new("Frame")
    f.LayoutOrder = order
    f.Size = UDim2.new(1, 0, 0, 32)
    f.BackgroundTransparency = 1
    f.ZIndex = 30
    f.Parent = parent

    local l = Instance.new("TextLabel")
    l.Size = UDim2.new(0.6, 0, 1, 0)
    l.BackgroundTransparency = 1
    l.Text = text
    l.TextColor3 = Color3.fromRGB(255, 255, 255)
    l.TextSize = 12
    l.Font = Enum.Font.GothamBold
    l.TextXAlignment = Enum.TextXAlignment.Left
    l.ZIndex = 31
    l.Parent = f

    local box = Instance.new("TextBox")
    box.AnchorPoint = Vector2.new(1, 0.5)
    box.Position = UDim2.new(1, 0, 0.5, 0)
    box.Size = UDim2.fromOffset(80, 26)
    box.BackgroundColor3 = Color3.fromRGB(25, 30, 40)
    box.BackgroundTransparency = 0.2
    box.Text = tostring(def)
    box.TextColor3 = Color3.fromRGB(255, 255, 255)
    box.Font = Enum.Font.GothamBold
    box.TextSize = 12
    box.ClearTextOnFocus = false
    box.ZIndex = 31
    box.Parent = f
    Instance.new("UICorner", box).CornerRadius = UDim.new(0, 6)

    local s = Instance.new("UIStroke", box)
    s.Color = Color3.fromRGB(255, 255, 255)
    s.Transparency = 0.7

    box.FocusLost:Connect(function()
        local n = tonumber(box.Text)
        if n and cb then cb(n) end
    end)
    return box
end


[3] CONTOH PEMAKAIAN LENGKAP
------------------------------------------------------------
local delayVal = 0.2
local running = false
local gen = 0

addSection(mainTab, 1, "--- MAIN ---")

addToggle(mainTab, 2, "Auto Feature", function(on)
    running = on
    gen += 1
    local current = gen
    if on then
        task.spawn(function()
            while running and gen == current do
                -- Masukkan logika/remote fitur kamu di sini
                task.wait(delayVal)
            end
        end)
    end
end)

addInput(mainTab, 3, "Delay (detik)", delayVal, function(v)
    delayVal = math.max(0.05, v)
end)

addBtn(mainTab, 4, "Run Once", function(btn)
    print("Clicked:", btn.Text)
end)


[4] INFORMASI SINGKAT
------------------------------------------------------------
- Library  : LITEDIRT Glass UI Library
- Repo URL : https://raw.githubusercontent.com/litedirt67/Library-Ui/refs/heads/main/Litedirt.lib
- Platform : Mobile / Android (Delta Executor)
- Author   : @litedirt67 / LITEDIRT
