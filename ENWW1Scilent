--// gamesense.lua
--// author: @focat
--// focat69/gamesense

--// Services
local s_players      = game:GetService("Players")
local s_tweenservice = game:GetService("TweenService")
local s_runservice   = game:GetService("RunService")
local s_coregui      = game:GetService("CoreGui")
local s_uis          = game:GetService("UserInputService")

--// Constants
LOCALPLAYER = s_players.LocalPlayer
MOUSE       = LOCALPLAYER:GetMouse()
VIEWPORT    = workspace.CurrentCamera.ViewportSize
TWEENINFO   = TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.InOut)

--// Internal
function _internal_gettime()
	local time = os.date("%H:%M:%S", os.time())
	return time
end
function _internal_randomstr(len)
	if not len then len = 50 end
	local sets = { { 97, 122 }, { 65, 90 }, { 48, 57 } }
	local str = ""
	for i = 1, len do
		math.randomseed(os.clock() ^ 5)
		local charset = sets[math.random(1, #sets)]
		str = str .. string.char(math.random(charset[1], charset[2]))
	end
	return str
end

local Converted = {
	["_gamesense.lua"] = Instance.new("ScreenGui"),
	["_watermark"]     = Instance.new("TextLabel"),
	["_notifs"]        = Instance.new("Frame"),
	["_Template"]      = Instance.new("Frame"),
	["_game"]          = Instance.new("TextLabel"),
	["_Description"]   = Instance.new("TextLabel"),
	["_UIStroke"]      = Instance.new("UIStroke"),
	["_timestamp"]     = Instance.new("TextLabel"),
	["_UIListLayout"]  = Instance.new("UIListLayout"),
	["_assets"]        = Instance.new("Folder"),
	["_notif"]         = Instance.new("Sound"),
}

Converted["_gamesense.lua"].IgnoreGuiInset    = true
Converted["_gamesense.lua"].ScreenInsets      = Enum.ScreenInsets.DeviceSafeInsets
Converted["_gamesense.lua"].ZIndexBehavior    = Enum.ZIndexBehavior.Sibling
Converted["_gamesense.lua"].Name              = "gamesense_".._internal_randomstr(32)
Converted["_gamesense.lua"].Parent            = s_runservice:IsStudio() and s_players.LocalPlayer:WaitForChild("PlayerGui") or gethui() or s_coregui

Converted["_watermark"].Font               = Enum.Font.RobotoMono
Converted["_watermark"].RichText           = true
Converted["_watermark"].Text              = "<font color=\"#31ff42\">gamesense</font> | loading... | 00:00:00"
Converted["_watermark"].TextColor3        = Color3.fromRGB(255,255,255)
Converted["_watermark"].TextSize          = 12
Converted["_watermark"].AutomaticSize     = Enum.AutomaticSize.XY
Converted["_watermark"].BackgroundColor3  = Color3.fromRGB(26,26,26)
Converted["_watermark"].BorderColor3      = Color3.fromRGB(99,99,99)
Converted["_watermark"].Position          = UDim2.new(0.973097622,-204,0.0188679248,0)
Converted["_watermark"].Size              = UDim2.new(0,221,0,29)
Converted["_watermark"].Name             = "watermark"
Converted["_watermark"].Parent           = Converted["_gamesense.lua"]

Converted["_notifs"].AnchorPoint         = Vector2.new(1,1)
Converted["_notifs"].BackgroundColor3    = Color3.fromRGB(255,255,255)
Converted["_notifs"].BackgroundTransparency = 1
Converted["_notifs"].BorderSizePixel     = 0
Converted["_notifs"].ClipsDescendants    = true
Converted["_notifs"].Position            = UDim2.new(1,-25,1,-25)
Converted["_notifs"].Size                = UDim2.new(0,296,0,578)
Converted["_notifs"].ZIndex              = 5
Converted["_notifs"].Name               = "notifs"
Converted["_notifs"].Parent             = Converted["_gamesense.lua"]

Converted["_Template"].AnchorPoint      = Vector2.new(0.5,0.5)
Converted["_Template"].BackgroundColor3 = Color3.fromRGB(21,21,20)
Converted["_Template"].BorderSizePixel  = 0
Converted["_Template"].Position         = UDim2.new(0.5,0,0.9,0)
Converted["_Template"].Size             = UDim2.new(0,295,0,91)
Converted["_Template"].Visible          = false
Converted["_Template"].ZIndex           = 100
Converted["_Template"].Name            = "Template"
Converted["_Template"].Parent          = Converted["_notifs"]

Converted["_game"].Font               = Enum.Font.RobotoMono
Converted["_game"].Text               = "game<font color=\"#31ff42\">sense</font>"
Converted["_game"].TextColor3         = Color3.fromRGB(255,255,255)
Converted["_game"].TextSize           = 18
Converted["_game"].TextXAlignment     = Enum.TextXAlignment.Left
Converted["_game"].BackgroundTransparency = 1
Converted["_game"].BorderSizePixel    = 0
Converted["_game"].Position           = UDim2.new(0.04,-4,0.1,0)
Converted["_game"].Size               = UDim2.new(0,200,0,26)
Converted["_game"].Name              = "game"
Converted["_game"].RichText          = true
Converted["_game"].Parent            = Converted["_Template"]

Converted["_Description"].Font               = Enum.Font.RobotoMono
Converted["_Description"].Text               = ""
Converted["_Description"].TextColor3         = Color3.fromRGB(168,168,168)
Converted["_Description"].TextSize           = 14
Converted["_Description"].TextWrapped        = true
Converted["_Description"].TextXAlignment     = Enum.TextXAlignment.Left
Converted["_Description"].TextYAlignment     = Enum.TextYAlignment.Top
Converted["_Description"].BackgroundTransparency = 1
Converted["_Description"].BorderSizePixel    = 0
Converted["_Description"].Position           = UDim2.new(0.04,-4,0.38,0)
Converted["_Description"].Size               = UDim2.new(0,262,0,44)
Converted["_Description"].Name              = "Description"
Converted["_Description"].Parent            = Converted["_Template"]

Converted["_UIStroke"].ApplyStrokeMode = Enum.ApplyStrokeMode.Border
Converted["_UIStroke"].Color           = Color3.fromRGB(99,99,99)
Converted["_UIStroke"].LineJoinMode    = Enum.LineJoinMode.Bevel
Converted["_UIStroke"].Parent          = Converted["_Template"]

Converted["_timestamp"].Font               = Enum.Font.RobotoMono
Converted["_timestamp"].Text               = "00:00:00"
Converted["_timestamp"].TextColor3         = Color3.fromRGB(168,168,168)
Converted["_timestamp"].TextSize           = 12
Converted["_timestamp"].TextXAlignment     = Enum.TextXAlignment.Right
Converted["_timestamp"].BackgroundTransparency = 1
Converted["_timestamp"].BorderSizePixel    = 0
Converted["_timestamp"].Position           = UDim2.new(1,-220,1,-16)
Converted["_timestamp"].Size               = UDim2.new(0,215,0,13)
Converted["_timestamp"].Name              = "timestamp"
Converted["_timestamp"].Parent            = Converted["_Template"]

Converted["_UIListLayout"].Padding             = UDim.new(0,6)
Converted["_UIListLayout"].HorizontalAlignment = Enum.HorizontalAlignment.Right
Converted["_UIListLayout"].SortOrder          = Enum.SortOrder.LayoutOrder
Converted["_UIListLayout"].VerticalAlignment  = Enum.VerticalAlignment.Bottom
Converted["_UIListLayout"].Parent             = Converted["_notifs"]

Converted["_assets"].Name   = "assets"
Converted["_assets"].Parent = Converted["_notifs"]

Converted["_notif"].RollOffMode = Enum.RollOffMode.InverseTapered
Converted["_notif"].SoundId     = "rbxassetid://131303727931519"
Converted["_notif"].Name        = "notif"
Converted["_notif"].Parent      = Converted["_assets"]

-- ============================================================
-- NOTIF LIB
-- ============================================================
local notif_lib = {}
local baseNotif  = Converted["_Template"]
local notifSound = Converted["_notif"]

local function tweenNotif(go, t, dir)
	dir = dir or "in"
	local startT = (dir == "in") and 1 or 0
	local endT   = (dir == "in") and 0 or 1
	go.BackgroundTransparency = startT
	local ti = TweenInfo.new(t, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
	game:GetService("TweenService"):Create(go, ti, {BackgroundTransparency = endT}):Play()
	if dir == "out" then
		for _, e in pairs(go:GetDescendants()) do
			if e:IsA("TextLabel") then
				game:GetService("TweenService"):Create(e, ti, {TextTransparency = endT}):Play()
			elseif e:IsA("ImageLabel") or e:IsA("ImageButton") then
				game:GetService("TweenService"):Create(e, ti, {ImageTransparency = endT}):Play()
			elseif e:IsA("UIStroke") then
				game:GetService("TweenService"):Create(e, ti, {Transparency = endT}):Play()
			end
		end
	end
end

function notif_lib:MakeNotification(notif_table)
	local text = notif_table.Description or "Notification"
	local dur  = notif_table.Duration    or 5
	local newNotif = baseNotif:Clone()
	newNotif.Parent          = Converted["_notifs"]
	newNotif.Description.Text = text
	newNotif.timestamp.Text  = _internal_gettime()
	newNotif.Visible         = true
	newNotif.Name            = "gs_notif_".._internal_randomstr(8)
	local holder = Converted["_notifs"]
	local layout = holder.UIListLayout
	local lo     = layout.Padding.Offset
	for _, n in ipairs(holder:GetChildren()) do
		if n ~= baseNotif and n ~= newNotif and n ~= layout and n:IsA("Frame") then
			lo = n.LayoutOrder + 1
			tweenNotif(n, 0.25)
		end
	end
	newNotif.LayoutOrder = lo
	notifSound:Play()
	tweenNotif(newNotif, 0.5, "in")
	spawn(function()
		wait(dur)
		tweenNotif(newNotif, 0.5, "out")
		wait(0.5)
		newNotif:Destroy()
	end)
end

-- watermark tick
local function _watermark_tick()
	local wt = Converted["_watermark"]
	local dn = s_players.LocalPlayer.DisplayName
	s_runservice.Heartbeat:Connect(function()
		wt.Text = string.format(
			"<font color=\"#31ff42\">gamesense</font> | %s | %s",
			dn, os.date("%H:%M:%S", os.time())
		)
	end)
end
coroutine.wrap(_watermark_tick)()

-- ============================================================
-- LIBRARY
-- ============================================================
local Library = {}

function Library:_validate(defaults, options)
	for k, v in pairs(defaults) do
		if options[k] == nil then options[k] = v end
	end
	return options
end

function Library:_tween(obj, goal, cb)
	local tw = s_tweenservice:Create(obj, TWEENINFO, goal)
	tw.Completed:Connect(cb or function() end)
	tw:Play()
end

function Library:Notify(options)
	local o = Library:_validate({Description="Notification.", Duration=5}, options or {})
	notif_lib:MakeNotification(o)
end

function Library:New(options)
	local GUI_OPTIONS = Library:_validate({Name="gamesense.lua", Padding=6}, options or {})
	local GUI = {CurrentTab=nil}

	-- Main ScreenGui
	GUI["1"] = Instance.new("ScreenGui",
		s_runservice:IsStudio() and s_players.LocalPlayer:WaitForChild("PlayerGui") or gethui() or s_coregui)
	GUI["1"].IgnoreGuiInset = true
	GUI["1"].ScreenInsets   = Enum.ScreenInsets.DeviceSafeInsets
	GUI["1"].Name           = "gamesense.lua"
	GUI["1"].ZIndexBehavior = Enum.ZIndexBehavior.Sibling

	-- Window  800 x 500
	GUI["2"] = Instance.new("Frame", GUI["1"])
	GUI["2"].BorderSizePixel  = 2
	GUI["2"].BackgroundColor3 = Color3.fromRGB(22,22,21)
	GUI["2"].Size             = UDim2.new(0,800,0,500)
	GUI["2"].Position         = UDim2.fromOffset(
		(VIEWPORT.X/2) - 400,
		(VIEWPORT.Y/2) - 250
	)
	GUI["2"].BorderColor3 = Color3.fromRGB(100,100,100)
	GUI["2"].Name         = "gamesense window"

	-- Separator
	GUI["3"] = Instance.new("Frame", GUI["2"])
	GUI["3"].BorderSizePixel  = 0
	GUI["3"].BackgroundColor3 = Color3.fromRGB(54,54,54)
	GUI["3"].Size             = UDim2.new(1,0,0,1)
	GUI["3"].Position         = UDim2.new(0,0,0,44)
	GUI["3"].Name             = "sep"

	-- Titlebar
	GUI["3a"] = Instance.new("Frame", GUI["2"])
	GUI["3a"].BorderSizePixel      = 0
	GUI["3a"].BackgroundColor3     = Color3.fromRGB(94,94,94)
	GUI["3a"].BackgroundTransparency = 0.9
	GUI["3a"].Size                 = UDim2.new(1,0,0,44)
	GUI["3a"].Position             = UDim2.new(0,0,0,0)
	GUI["3a"].Name                 = "titlebar"

	-- Title label
	local titleName = GUI_OPTIONS["Name"]
	if string.sub(titleName,1,9) == "gamesense" then
		titleName = string.gsub(titleName,"gamesense","game<font color=\"#31ff42\">sense</font>")
	end
	GUI["3c"] = Instance.new("TextLabel", GUI["3a"])
	GUI["3c"].BorderSizePixel      = 0
	GUI["3c"].TextXAlignment       = Enum.TextXAlignment.Left
	GUI["3c"].BackgroundTransparency = 1
	GUI["3c"].TextSize             = 18
	GUI["3c"].FontFace             = Font.new([[rbxasset://fonts/families/RobotoMono.json]])
	GUI["3c"].TextColor3           = Color3.fromRGB(255,255,255)
	GUI["3c"].Size                 = UDim2.new(0,300,0,26)
	GUI["3c"].Position             = UDim2.new(0,12,0.5,-13)
	GUI["3c"].Text                 = titleName
	GUI["3c"].RichText             = true
	GUI["3c"].Name                 = "title"

	-- Close button
	GUI["3d"] = Instance.new("ImageButton", GUI["3a"])
	GUI["3d"].Image                = "rbxassetid://11293981586"
	GUI["3d"].Size                 = UDim2.new(0,18,0,18)
	GUI["3d"].BackgroundTransparency = 1
	GUI["3d"].Position             = UDim2.new(1,-28,0.5,-9)

	GUI["3d"].MouseButton1Click:Connect(function()
		GUI["2"].Visible = false
	end)

	s_uis.InputBegan:Connect(function(input, gpe)
		if gpe then return end
		if input.KeyCode == Enum.KeyCode.K then
			GUI["2"].Visible = not GUI["2"].Visible
		end
	end)

	-- Drag
	do
		local dragging, dragStart, startPos = false, nil, nil
		local hovering = false
		GUI["3a"].MouseEnter:Connect(function() hovering = true end)
		GUI["3a"].MouseLeave:Connect(function() hovering = false end)
		s_uis.InputBegan:Connect(function(input, gpe)
			if gpe then return end
			if input.UserInputType == Enum.UserInputType.MouseButton1 and hovering then
				dragging  = true
				dragStart = input.Position
				startPos  = GUI["2"].Position
			end
		end)
		s_uis.InputChanged:Connect(function(input)
			if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
				local d = input.Position - dragStart
				GUI["2"].Position = UDim2.new(
					startPos.X.Scale, startPos.X.Offset + d.X,
					startPos.Y.Scale, startPos.Y.Offset + d.Y
				)
			end
		end)
		s_uis.InputEnded:Connect(function(input)
			if input.UserInputType == Enum.UserInputType.MouseButton1 then
				dragging = false
			end
		end)
	end

	function GUI:Destroy() GUI["2"]:Destroy() end

	-- Tab selector bar  (wider window = more room)
	GUI["29"] = Instance.new("Frame", GUI["2"])
	GUI["29"].BorderSizePixel      = 0
	GUI["29"].BackgroundTransparency = 1
	GUI["29"].Size                 = UDim2.new(1,-20,0,26)
	GUI["29"].Position             = UDim2.new(0,10,0,52)
	GUI["29"].Name                 = "tab selector"

	GUI["2d"] = Instance.new("UIListLayout", GUI["29"])
	GUI["2d"].Padding           = UDim.new(0,6)
	GUI["2d"].SortOrder         = Enum.SortOrder.LayoutOrder
	GUI["2d"].FillDirection     = Enum.FillDirection.Horizontal

	-- ----------------------------------------------------------------
	function GUI:CreateTab(options)
		options = Library:_validate({Name="Tab"}, options or {})
		local Tab = {Hover=false, Active=false}

		-- Tab button  — auto-width so all tabs fit
		Tab["2a"] = Instance.new("TextButton", GUI["29"])
		Tab["2a"].TextTruncate       = Enum.TextTruncate.AtEnd
		Tab["2a"].BorderSizePixel    = 0
		Tab["2a"].TextSize           = 12
		Tab["2a"].TextColor3         = Color3.fromRGB(228,228,228)
		Tab["2a"].BackgroundColor3   = Color3.fromRGB(26,26,26)
		Tab["2a"].FontFace           = Font.new([[rbxasset://fonts/families/RobotoMono.json]])
		Tab["2a"].Size               = UDim2.new(0,90,0,26)
		Tab["2a"].Name               = "tab button"
		Tab["2a"].Text               = options["Name"]
		Tab["2a"].AutomaticSize      = Enum.AutomaticSize.X

		Instance.new("UICorner", Tab["2a"]).CornerRadius = UDim.new(0,2)
		local ts = Instance.new("UIStroke", Tab["2a"])
		ts.Transparency = 0.8; ts.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
		ts.LineJoinMode = Enum.LineJoinMode.Bevel; ts.Thickness = 0.6
		ts.Color = Color3.fromRGB(100,100,100)

		local tp = Instance.new("UIPadding", Tab["2a"])
		tp.PaddingLeft  = UDim.new(0,8)
		tp.PaddingRight = UDim.new(0,8)

		-- Scroll content area  (starts below tab selector row)
		Tab["4"] = Instance.new("ScrollingFrame", GUI["2"])
		Tab["4"].Active              = true
		Tab["4"].BorderSizePixel     = 0
		Tab["4"].CanvasSize          = UDim2.new(0,0,1,0)
		Tab["4"].AutomaticCanvasSize = Enum.AutomaticSize.Y
		Tab["4"].BackgroundTransparency = 1
		Tab["4"].Name                = "tab_"..options["Name"]
		Tab["4"].Size                = UDim2.new(1,0,1,-90)
		Tab["4"].Position            = UDim2.new(0,0,0,90)
		Tab["4"].ScrollBarImageColor3 = Color3.fromRGB(50,255,67)
		Tab["4"].ScrollBarThickness  = 5
		Tab["4"].Visible             = false

		Tab["5"] = Instance.new("Frame", Tab["4"])
		Tab["5"].BorderSizePixel     = 0
		Tab["5"].BackgroundTransparency = 1
		Tab["5"].Size                = UDim2.new(1,0,0,10)
		Tab["5"].AutomaticSize       = Enum.AutomaticSize.Y
		Tab["5"].Name                = "content"

		Tab["6"] = Instance.new("UIListLayout", Tab["5"])
		Tab["6"].Padding    = UDim.new(0, GUI_OPTIONS["Padding"])
		Tab["6"].SortOrder  = Enum.SortOrder.LayoutOrder

		local pad = Instance.new("UIPadding", Tab["5"])
		pad.PaddingLeft   = UDim.new(0,15)
		pad.PaddingRight  = UDim.new(0,15)
		pad.PaddingTop    = UDim.new(0,8)
		pad.PaddingBottom = UDim.new(0,8)

		-- Activate / Deactivate
		function Tab:Activate()
			if Tab.Active then return end
			if GUI.CurrentTab then GUI.CurrentTab:Deactivate() end
			Tab.Active      = true
			GUI.CurrentTab  = Tab
			Tab["4"].Visible = true
			Library:_tween(Tab["2a"], {TextColor3 = Color3.fromRGB(50,255,67)})
		end
		function Tab:Deactivate()
			if not Tab.Active then return end
			Tab.Active       = false
			Tab["4"].Visible = false
			Library:_tween(Tab["2a"], {TextColor3 = Color3.fromRGB(228,228,228)})
		end

		Tab["2a"].MouseEnter:Connect(function()
			if not Tab.Active then Library:_tween(Tab["2a"], {TextColor3=Color3.fromRGB(50,255,67)}) end
		end)
		Tab["2a"].MouseLeave:Connect(function()
			if not Tab.Active then Library:_tween(Tab["2a"], {TextColor3=Color3.fromRGB(228,228,228)}) end
		end)
		Tab["2a"].MouseButton1Down:Connect(function() Tab:Activate() end)

		if GUI.CurrentTab == nil then Tab:Activate() end

		-- --------------------------------------------------------
		-- COMPONENTS
		-- --------------------------------------------------------

		function Tab:Label(options)
			options = Library:_validate({Message="Label."}, options or {})
			local Label = {}
			Label["7"] = Instance.new("TextLabel", Tab["5"])
			Label["7"].BorderSizePixel     = 0
			Label["7"].TextXAlignment      = Enum.TextXAlignment.Left
			Label["7"].BackgroundTransparency = 1
			Label["7"].TextSize            = 13
			Label["7"].FontFace            = Font.new([[rbxasset://fonts/families/RobotoMono.json]])
			Label["7"].TextColor3          = Color3.fromRGB(136,136,136)
			Label["7"].Size                = UDim2.new(1,0,0,22)
			Label["7"].Text                = options["Message"]
			Label["7"].RichText            = true
			Label["7"].TextWrapped         = true
			Label["7"].AutomaticSize       = Enum.AutomaticSize.Y
			Label["7"].Name                = "label"
			function Label:SetText(t) Label["7"].Text = t end
			return Label
		end

		-- --------------------------------------------------------
		function Tab:Toggle(options)
			options = Library:_validate({
				Name="Toggle", State=false, Callback=function() end
			}, options or {})
			local Toggle = {State=options["State"]}

			Toggle["18"] = Instance.new("Frame", Tab["5"])
			Toggle["18"].BorderSizePixel  = 0
			Toggle["18"].BackgroundColor3 = Color3.fromRGB(26,26,26)
			Toggle["18"].Size             = UDim2.new(1,0,0,32)
			Toggle["18"].Name             = "toggle"
			Instance.new("UICorner", Toggle["18"]).CornerRadius = UDim.new(0,2)
			local ts2 = Instance.new("UIStroke", Toggle["18"])
			ts2.Transparency=0.8; ts2.ApplyStrokeMode=Enum.ApplyStrokeMode.Border
			ts2.LineJoinMode=Enum.LineJoinMode.Bevel; ts2.Thickness=0.6
			ts2.Color=Color3.fromRGB(100,100,100)

			Toggle["19"] = Instance.new("TextButton", Toggle["18"])
			Toggle["19"].BorderSizePixel     = 0
			Toggle["19"].TextXAlignment      = Enum.TextXAlignment.Left
			Toggle["19"].TextSize            = 13
			Toggle["19"].TextColor3          = Color3.fromRGB(228,228,228)
			Toggle["19"].BackgroundTransparency = 1
			Toggle["19"].FontFace            = Font.new([[rbxasset://fonts/families/RobotoMono.json]])
			Toggle["19"].Size                = UDim2.new(1,-40,1,0)
			Toggle["19"].Position            = UDim2.new(0,10,0,0)
			Toggle["19"].Text                = options["Name"]

			Toggle["1a"] = Instance.new("Frame", Toggle["18"])
			Toggle["1a"].BorderSizePixel  = 0
			Toggle["1a"].BackgroundColor3 = options["State"] and Color3.fromRGB(28,173,26) or Color3.fromRGB(174,23,25)
			Toggle["1a"].Size             = UDim2.new(0,18,0,18)
			Toggle["1a"].Position         = UDim2.new(1,-26,0.5,-9)
			Instance.new("UICorner", Toggle["1a"]).CornerRadius = UDim.new(0,2)

			function Toggle:_update()
				Library:_tween(Toggle["1a"], {
					BackgroundColor3 = Toggle["State"] and Color3.fromRGB(28,173,26) or Color3.fromRGB(174,23,25)
				})
			end
			function Toggle:SetValue(b) Toggle["State"]=b; Toggle:_update() end
			function Toggle:GetValue() return Toggle["State"] end

			Toggle["19"].MouseButton1Down:Connect(function()
				Toggle["State"] = not Toggle["State"]
				Toggle:_update()
				options["Callback"](Toggle:GetValue())
			end)
			return Toggle
		end

		-- --------------------------------------------------------
		-- SLIDER  — fixed: only drags while mouse button held
		-- --------------------------------------------------------
		function Tab:Slider(options)
			options = Library:_validate({
				Name="Slider", Min=0, Max=100, Default=50, Step=1,
				Callback=function() end
			}, options or {})
			local Slider = {Dragging=false, Connection=nil}

			Slider["25"] = Instance.new("Frame", Tab["5"])
			Slider["25"].BorderSizePixel  = 0
			Slider["25"].BackgroundColor3 = Color3.fromRGB(26,26,26)
			Slider["25"].Size             = UDim2.new(1,0,0,46)
			Slider["25"].Name             = "slider"
			Instance.new("UICorner", Slider["25"]).CornerRadius = UDim.new(0,2)
			local ss = Instance.new("UIStroke", Slider["25"])
			ss.Transparency=0.8; ss.ApplyStrokeMode=Enum.ApplyStrokeMode.Border
			ss.LineJoinMode=Enum.LineJoinMode.Bevel; ss.Thickness=0.6
			ss.Color=Color3.fromRGB(100,100,100)

			-- Name label
			Slider["26"] = Instance.new("TextLabel", Slider["25"])
			Slider["26"].BorderSizePixel     = 0
			Slider["26"].TextXAlignment      = Enum.TextXAlignment.Left
			Slider["26"].TextSize            = 13
			Slider["26"].TextColor3          = Color3.fromRGB(228,228,228)
			Slider["26"].BackgroundTransparency = 1
			Slider["26"].FontFace            = Font.new([[rbxasset://fonts/families/RobotoMono.json]])
			Slider["26"].Size                = UDim2.new(1,-80,0,22)
			Slider["26"].Position            = UDim2.new(0,10,0,4)
			Slider["26"].Text                = options.Name

			-- Value label
			Slider["27"] = Instance.new("TextLabel", Slider["25"])
			Slider["27"].BorderSizePixel     = 0
			Slider["27"].TextXAlignment      = Enum.TextXAlignment.Right
			Slider["27"].BackgroundTransparency = 1
			Slider["27"].TextSize            = 13
			Slider["27"].FontFace            = Font.new([[rbxasset://fonts/families/RobotoMono.json]])
			Slider["27"].TextColor3          = Color3.fromRGB(50,255,67)
			Slider["27"].Size                = UDim2.new(0,70,0,22)
			Slider["27"].Position            = UDim2.new(1,-78,0,4)
			Slider["27"].Text                = tostring(options.Default)

			-- Track BG
			Slider["2a"] = Instance.new("Frame", Slider["25"])
			Slider["2a"].BorderSizePixel  = 0
			Slider["2a"].BackgroundColor3 = Color3.fromRGB(41,41,41)
			Slider["2a"].Size             = UDim2.new(1,-20,0,6)
			Slider["2a"].Position         = UDim2.new(0,10,1,-14)
			Slider["2a"].Name             = "SliderBG"
			Instance.new("UICorner", Slider["2a"]).CornerRadius = UDim.new(1,0)

			-- Fill
			Slider["2c"] = Instance.new("Frame", Slider["2a"])
			Slider["2c"].BorderSizePixel  = 0
			Slider["2c"].BackgroundColor3 = Color3.fromRGB(50,255,67)
			Slider["2c"].Size             = UDim2.new(0,0,1,0)
			Slider["2c"].Name             = "fill"
			Instance.new("UICorner", Slider["2c"]).CornerRadius = UDim.new(1,0)

			-- Invisible hit area over the track
			local hitArea = Instance.new("TextButton", Slider["2a"])
			hitArea.Size                 = UDim2.new(1,0,0,20)
			hitArea.Position             = UDim2.new(0,0,0.5,-10)
			hitArea.BackgroundTransparency = 1
			hitArea.Text                 = ""
			hitArea.ZIndex               = 5

			local function applyValue(rawX)
				local pct = math.clamp(
					(rawX - Slider["2a"].AbsolutePosition.X) / Slider["2a"].AbsoluteSize.X,
					0, 1
				)
				local raw     = options.Min + (options.Max - options.Min) * pct
				local stepped = math.floor((raw / options.Step) + 0.5) * options.Step
				local val     = math.clamp(stepped, options.Min, options.Max)

				local dec = tostring(options.Step):match("%.(%d+)$")
				local fmt = "%." .. (dec and #dec or 0) .. "f"
				Slider["27"].Text = string.format(fmt, val)
				Slider["2c"].Size = UDim2.fromScale(pct, 1)
				options.Callback(val)
			end

			local function initVal(v)
				local pct = math.clamp((v - options.Min)/(options.Max - options.Min), 0, 1)
				local dec = tostring(options.Step):match("%.(%d+)$")
				local fmt = "%." .. (dec and #dec or 0) .. "f"
				Slider["27"].Text = string.format(fmt, v)
				Slider["2c"].Size = UDim2.fromScale(pct, 1)
			end

			-- Press starts drag
			hitArea.MouseButton1Down:Connect(function()
				Slider.Dragging = true
				applyValue(s_uis:GetMouseLocation().X)
			end)

			-- Move only while dragging
			s_uis.InputChanged:Connect(function(input)
				if Slider.Dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
					applyValue(input.Position.X)
				end
			end)

			-- Release ends drag (global so releasing outside still stops it)
			s_uis.InputEnded:Connect(function(input)
				if input.UserInputType == Enum.UserInputType.MouseButton1 then
					Slider.Dragging = false
				end
			end)

			function Slider:SetValue(v) initVal(v); options.Callback(v) end
			function Slider:GetValue() return tonumber(Slider["27"].Text) end

			initVal(options.Default)
			return Slider
		end

		-- --------------------------------------------------------
		-- BUTTON
		-- --------------------------------------------------------
		function Tab:Button(options)
			options = Library:_validate({Name="Button", Callback=function() end}, options or {})
			local Button = {Hover=false, MouseDown=false}

			Button["8"] = Instance.new("Frame", Tab["5"])
			Button["8"].BorderSizePixel  = 0
			Button["8"].BackgroundColor3 = Color3.fromRGB(26,26,26)
			Button["8"].Size             = UDim2.new(1,0,0,32)
			Button["8"].Name             = "button"
			Instance.new("UICorner", Button["8"]).CornerRadius = UDim.new(0,2)
			local bs = Instance.new("UIStroke", Button["8"])
			bs.Transparency=0.8; bs.ApplyStrokeMode=Enum.ApplyStrokeMode.Border
			bs.LineJoinMode=Enum.LineJoinMode.Bevel; bs.Thickness=0.6
			bs.Color=Color3.fromRGB(100,100,100)

			Button["9"] = Instance.new("TextButton", Button["8"])
			Button["9"].BorderSizePixel     = 0
			Button["9"].TextXAlignment      = Enum.TextXAlignment.Left
			Button["9"].TextSize            = 13
			Button["9"].TextColor3          = Color3.fromRGB(228,228,228)
			Button["9"].BackgroundTransparency = 1
			Button["9"].FontFace            = Font.new([[rbxasset://fonts/families/RobotoMono.json]])
			Button["9"].Size                = UDim2.new(1,-40,1,0)
			Button["9"].Position            = UDim2.new(0,10,0,0)
			Button["9"].Text                = options["Name"]

			Button["a"] = Instance.new("ImageLabel", Button["9"])
			Button["a"].Image               = "rbxassetid://12974400739"
			Button["a"].Size                = UDim2.new(0,16,0,16)
			Button["a"].BackgroundTransparency = 1
			Button["a"].Position            = UDim2.new(1,-16,0.5,-8)

			Button["8"].MouseEnter:Connect(function()
				Button.Hover = true
				Library:_tween(Button["a"], {ImageColor3=Color3.fromRGB(50,255,67)})
				Library:_tween(Button["9"], {TextColor3=Color3.fromRGB(50,255,67)})
			end)
			Button["8"].MouseLeave:Connect(function()
				Button.Hover = false
				if not Button.MouseDown then
					Library:_tween(Button["a"], {ImageColor3=Color3.fromRGB(255,255,255)})
					Library:_tween(Button["9"], {TextColor3=Color3.fromRGB(228,228,228)})
				end
			end)
			Button["9"].MouseButton1Down:Connect(function()
				Button.MouseDown = true
				Library:_tween(Button["8"], {BackgroundColor3=Color3.fromRGB(39,39,39)})
				local s,r = pcall(options["Callback"])
				if not s then warn("Button cb error: "..tostring(r)) end
			end)
			Button["9"].MouseButton1Up:Connect(function()
				Button.MouseDown = false
				Library:_tween(Button["8"], {BackgroundColor3=Color3.fromRGB(26,26,26)})
			end)

			function Button:SetText(t) Button["9"].Text=t end
			function Button:SetCallback(fn) options["Callback"]=fn end
			return Button
		end

		-- --------------------------------------------------------
		-- KEYBIND  — click button then press any key / mouse button
		-- --------------------------------------------------------
		function Tab:Keybind(options)
			options = Library:_validate({
				Name        = "Keybind",
				Default     = "Q",
				DefaultType = "Keyboard",
				Callback    = function(key, keyType) end
			}, options or {})

			local Keybind = {Listening=false, Key=options.Default, KeyType=options.DefaultType}

			Keybind["f1"] = Instance.new("Frame", Tab["5"])
			Keybind["f1"].BorderSizePixel  = 0
			Keybind["f1"].BackgroundColor3 = Color3.fromRGB(26,26,26)
			Keybind["f1"].Size             = UDim2.new(1,0,0,32)
			Keybind["f1"].Name             = "keybind"
			Instance.new("UICorner", Keybind["f1"]).CornerRadius = UDim.new(0,2)
			local ks = Instance.new("UIStroke", Keybind["f1"])
			ks.Transparency=0.8; ks.ApplyStrokeMode=Enum.ApplyStrokeMode.Border
			ks.LineJoinMode=Enum.LineJoinMode.Bevel; ks.Thickness=0.6
			ks.Color=Color3.fromRGB(100,100,100)

			-- Name label
			Keybind["lbl"] = Instance.new("TextLabel", Keybind["f1"])
			Keybind["lbl"].BorderSizePixel     = 0
			Keybind["lbl"].TextXAlignment      = Enum.TextXAlignment.Left
			Keybind["lbl"].TextSize            = 13
			Keybind["lbl"].TextColor3          = Color3.fromRGB(228,228,228)
			Keybind["lbl"].BackgroundTransparency = 1
			Keybind["lbl"].FontFace            = Font.new([[rbxasset://fonts/families/RobotoMono.json]])
			Keybind["lbl"].Size                = UDim2.new(1,-120,1,0)
			Keybind["lbl"].Position            = UDim2.new(0,10,0,0)
			Keybind["lbl"].Text                = options["Name"]

			-- Key display button
			Keybind["btn"] = Instance.new("TextButton", Keybind["f1"])
			Keybind["btn"].BorderSizePixel     = 0
			Keybind["btn"].TextSize            = 12
			Keybind["btn"].TextColor3          = Color3.fromRGB(50,255,67)
			Keybind["btn"].BackgroundColor3    = Color3.fromRGB(36,36,36)
			Keybind["btn"].FontFace            = Font.new([[rbxasset://fonts/families/RobotoMono.json]])
			Keybind["btn"].Size                = UDim2.new(0,100,0,22)
			Keybind["btn"].Position            = UDim2.new(1,-108,0.5,-11)
			Keybind["btn"].Text                = options.Default
			Keybind["btn"].AutoButtonColor     = false
			Instance.new("UICorner", Keybind["btn"]).CornerRadius = UDim.new(0,3)

			local function setKey(k, kt)
				Keybind.Key     = k
				Keybind.KeyType = kt
				Keybind["btn"].Text       = k
				Keybind["btn"].TextColor3 = Color3.fromRGB(50,255,67)
				Keybind.Listening         = false
				options.Callback(k, kt)
			end

			Keybind["btn"].MouseButton1Click:Connect(function()
				if Keybind.Listening then return end
				Keybind.Listening         = true
				Keybind["btn"].Text       = "..."
				Keybind["btn"].TextColor3 = Color3.fromRGB(255,220,0)
			end)

			s_uis.InputBegan:Connect(function(input, gpe)
				if not Keybind.Listening then return end
				if input.UserInputType == Enum.UserInputType.Keyboard then
					setKey(input.KeyCode.Name, "Keyboard")
				elseif input.UserInputType == Enum.UserInputType.MouseButton1 then
					setKey("MouseButton1", "Mouse")
				elseif input.UserInputType == Enum.UserInputType.MouseButton2 then
					setKey("MouseButton2", "Mouse")
				elseif input.UserInputType == Enum.UserInputType.MouseButton3 then
					setKey("MouseButton3", "Mouse")
				end
			end)

			function Keybind:GetKey()  return Keybind.Key     end
			function Keybind:GetType() return Keybind.KeyType end
			return Keybind
		end

		-- --------------------------------------------------------
		-- TEXTBOX
		-- --------------------------------------------------------
		function Tab:Textbox(options)
			options = Library:_validate({Placeholder="Enter text...", Callback=function() end}, options or {})
			local Textbox = {}

			Textbox["12"] = Instance.new("Frame", Tab["5"])
			Textbox["12"].BorderSizePixel  = 0
			Textbox["12"].BackgroundColor3 = Color3.fromRGB(26,26,26)
			Textbox["12"].Size             = UDim2.new(1,0,0,32)
			Textbox["12"].Name             = "textbox"
			Instance.new("UICorner", Textbox["12"]).CornerRadius = UDim.new(0,2)
			local txs = Instance.new("UIStroke", Textbox["12"])
			txs.Transparency=0.8; txs.ApplyStrokeMode=Enum.ApplyStrokeMode.Border
			txs.LineJoinMode=Enum.LineJoinMode.Bevel; txs.Thickness=0.6
			txs.Color=Color3.fromRGB(100,100,100)

			Textbox["15"] = Instance.new("TextBox", Textbox["12"])
			Textbox["15"].TextColor3        = Color3.fromRGB(228,228,228)
			Textbox["15"].PlaceholderColor3 = Color3.fromRGB(100,100,100)
			Textbox["15"].BorderSizePixel   = 0
			Textbox["15"].TextXAlignment    = Enum.TextXAlignment.Left
			Textbox["15"].TextSize          = 13
			Textbox["15"].BackgroundTransparency = 1
			Textbox["15"].FontFace          = Font.new([[rbxasset://fonts/families/RobotoMono.json]])
			Textbox["15"].PlaceholderText   = options["Placeholder"]
			Textbox["15"].Size              = UDim2.new(1,-20,1,0)
			Textbox["15"].Position          = UDim2.new(0,10,0,0)
			Textbox["15"].Text              = ""
			Textbox["15"].ClearTextOnFocus  = false

			Textbox["15"].FocusLost:Connect(function(ep)
				if ep then options["Callback"](Textbox["15"].Text) end
			end)

			function Textbox:SetValue(t) Textbox["15"].Text = tostring(t) end
			function Textbox:GetValue() return Textbox["15"].Text end
			return Textbox
		end

		return Tab
	end -- CreateTab

	return GUI
end -- New

-- ============================================================
-- CHEAT BACKEND
-- ============================================================
local Players          = game:GetService("Players")
local RunService       = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenServiceB    = game:GetService("TweenService")
local Lighting         = game:GetService("Lighting")
local CollectionService= game:GetService("CollectionService")
local Camera           = workspace.CurrentCamera
local LocalPlayer      = Players.LocalPlayer
local Unloaded         = false
local Connections      = {}
local ESPObjects       = {}

local Settings = {
	ESP_ENABLED=true, ESP_BOXES=true, ESP_NAMES=true,
	ESP_HEALTH=true, ESP_TRACERS=false, ESP_DISTANCE=true,
	ESP_TEAM_CHECK=false,
	ESP_BOX_COLOR=Color3.fromRGB(255,50,50),
	ESP_NAME_COLOR=Color3.fromRGB(255,255,255),
	ESP_TRACER_COLOR=Color3.fromRGB(255,50,50),
	ESP_BOX_THICKNESS=1, ESP_MAX_DISTANCE=1000,
	ESP_FILLED=false, ESP_FILL_TRANSPARENCY=0.2, ESP_CORNER_BOX=false,
	AIMBOT_ENABLED=false, AIMBOT_METHOD="CameraLock",
	AIMBOT_FOV=150, AIMBOT_SMOOTHNESS=5,
	AIMBOT_TARGET_PART="Head", AIMBOT_TEAM_CHECK=true,
	AIMBOT_SHOW_FOV=true, AIMBOT_FOV_COLOR=Color3.fromRGB(255,255,255),
	AIMBOT_KEY="Q", AIMBOT_KEY_TYPE="Keyboard",
	HITBOX_ENABLED=false, HITBOX_SIZE=6,
	HITBOX_VISIBLE=true, HITBOX_TRANSPARENCY=0.7,
	HITBOX_COLOR=Color3.fromRGB(255,0,0),
	FULLBRIGHT=false, FOG_REMOVED=false, NO_SHADOWS=false,
	SPEED_ENABLED=false, SPEED_VALUE=16,
	JUMP_ENABLED=false, JUMP_VALUE=50,
	NOCLIP_ENABLED=false, INFINITE_JUMP=false,
	SILENT_AIM_ENABLED=false, SILENT_AIM_FOV=300,
}

local function IsSameTeam(a,b)
	if not a.Team or not b.Team then return false end
	return a.Team==b.Team
end

-- Drawing helpers
local function NewLine(col,thick)
	local l=Drawing.new("Line"); l.Visible=false
	l.Color=col or Color3.fromRGB(255,50,50)
	l.Thickness=thick or 1; l.Transparency=1; return l
end
local function NewText(col,sz)
	local t=Drawing.new("Text"); t.Visible=false
	t.Color=col or Color3.fromRGB(255,255,255)
	t.Size=sz or 13; t.Font=2; t.Center=true
	t.Outline=true; t.OutlineColor=Color3.fromRGB(0,0,0)
	t.Transparency=1; return t
end
local function NewSquare(col,filled,trans)
	local s=Drawing.new("Square"); s.Visible=false
	s.Color=col or Color3.fromRGB(255,50,50)
	s.Filled=filled or false; s.Thickness=1
	s.Transparency=trans or 1; return s
end

local FOVCircle=Drawing.new("Circle")
FOVCircle.Visible=false; FOVCircle.Radius=150
FOVCircle.Color=Color3.fromRGB(255,255,255); FOVCircle.Thickness=1
FOVCircle.Filled=false; FOVCircle.NumSides=64; FOVCircle.Transparency=1

local SilentFOVCircle=Drawing.new("Circle")
SilentFOVCircle.Visible=false; SilentFOVCircle.Radius=300
SilentFOVCircle.Color=Color3.fromRGB(0,200,255); SilentFOVCircle.Thickness=1
SilentFOVCircle.Filled=false; SilentFOVCircle.NumSides=64; SilentFOVCircle.Transparency=1

local function MakeESP(player)
	if ESPObjects[player] then return end
	local C=Settings.ESP_BOX_COLOR; local T=Settings.ESP_BOX_THICKNESS
	local B=Color3.fromRGB(0,0,0)
	local esp={
		BoxTop=NewLine(C,T),BoxBottom=NewLine(C,T),BoxLeft=NewLine(C,T),BoxRight=NewLine(C,T),
		OTop=NewLine(B,T+2),OBottom=NewLine(B,T+2),OLeft=NewLine(B,T+2),ORight=NewLine(B,T+2),
		CTL1=NewLine(C,T),CTL2=NewLine(C,T),CTR1=NewLine(C,T),CTR2=NewLine(C,T),
		CBL1=NewLine(C,T),CBL2=NewLine(C,T),CBR1=NewLine(C,T),CBR2=NewLine(C,T),
		Fill=NewSquare(C,true,0.2),Name=NewText(Settings.ESP_NAME_COLOR,13),
		Dist=NewText(Color3.fromRGB(180,180,180),11),HBBg=NewLine(B,4),
		HB=NewLine(Color3.fromRGB(0,255,0),3),Tracer=NewLine(Settings.ESP_TRACER_COLOR,1),
	}
	esp.OTop.Transparency=0.5; esp.OBottom.Transparency=0.5
	esp.OLeft.Transparency=0.5; esp.ORight.Transparency=0.5; esp.HBBg.Transparency=0.5
	esp.Name.Text=player.Name; esp.Dist.Text=""
	ESPObjects[player]=esp
end
local function HideESP(esp) for _,o in pairs(esp) do o.Visible=false end end
local function RemoveESP(player)
	local esp=ESPObjects[player]; if not esp then return end
	for _,o in pairs(esp) do pcall(function() o:Remove() end) end
	ESPObjects[player]=nil
end
local function GetBBox(char)
	local mnX,mnY=math.huge,math.huge; local mxX,mxY=-math.huge,-math.huge; local hit=false
	for _,p in pairs(char:GetDescendants()) do
		if p:IsA("BasePart") then
			local sp,vis=Camera:WorldToViewportPoint(p.Position)
			if vis and sp.Z>0 then
				hit=true
				if sp.X<mnX then mnX=sp.X end; if sp.Y<mnY then mnY=sp.Y end
				if sp.X>mxX then mxX=sp.X end; if sp.Y>mxY then mxY=sp.Y end
			end
		end
	end
	if not hit then return nil end
	local pad=3
	return {x=mnX-pad,y=mnY-pad,w=(mxX-mnX)+pad*2,h=(mxY-mnY)+pad*2,cx=(mnX+mxX)/2}
end
local function UpdateESP(player)
	local esp=ESPObjects[player]; if not esp then return end
	if not Settings.ESP_ENABLED then HideESP(esp) return end
	if Settings.ESP_TEAM_CHECK and IsSameTeam(LocalPlayer,player) then HideESP(esp) return end
	local char=player.Character; if not char then HideESP(esp) return end
	local hrp=char:FindFirstChild("HumanoidRootPart")
	local hum=char:FindFirstChild("Humanoid")
	if not hrp or not hum or hum.Health<=0 then HideESP(esp) return end
	local myHRP=LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
	local dist=myHRP and math.round((myHRP.Position-hrp.Position).Magnitude) or 0
	if dist>Settings.ESP_MAX_DISTANCE then HideESP(esp) return end
	local b=GetBBox(char); if not b then HideESP(esp) return end
	local x,y,w,h,cx=b.x,b.y,b.w,b.h,b.cx
	local tl=Vector2.new(x,y); local tr=Vector2.new(x+w,y)
	local bl=Vector2.new(x,y+h); local br=Vector2.new(x+w,y+h)
	local cl=w*0.25; local C=Settings.ESP_BOX_COLOR; local TK=Settings.ESP_BOX_THICKNESS
	if Settings.ESP_BOXES and not Settings.ESP_CORNER_BOX then
		esp.OTop.From=tl;esp.OTop.To=tr;esp.OTop.Visible=true
		esp.OBottom.From=bl;esp.OBottom.To=br;esp.OBottom.Visible=true
		esp.OLeft.From=tl;esp.OLeft.To=bl;esp.OLeft.Visible=true
		esp.ORight.From=tr;esp.ORight.To=br;esp.ORight.Visible=true
		esp.BoxTop.From=tl;esp.BoxTop.To=tr;esp.BoxTop.Color=C;esp.BoxTop.Thickness=TK;esp.BoxTop.Visible=true
		esp.BoxBottom.From=bl;esp.BoxBottom.To=br;esp.BoxBottom.Color=C;esp.BoxBottom.Thickness=TK;esp.BoxBottom.Visible=true
		esp.BoxLeft.From=tl;esp.BoxLeft.To=bl;esp.BoxLeft.Color=C;esp.BoxLeft.Thickness=TK;esp.BoxLeft.Visible=true
		esp.BoxRight.From=tr;esp.BoxRight.To=br;esp.BoxRight.Color=C;esp.BoxRight.Thickness=TK;esp.BoxRight.Visible=true
	else
		esp.BoxTop.Visible=false;esp.BoxBottom.Visible=false
		esp.BoxLeft.Visible=false;esp.BoxRight.Visible=false
		esp.OTop.Visible=false;esp.OBottom.Visible=false
		esp.OLeft.Visible=false;esp.ORight.Visible=false
	end
	if Settings.ESP_BOXES and Settings.ESP_CORNER_BOX then
		esp.CTL1.From=tl;esp.CTL1.To=Vector2.new(tl.X+cl,tl.Y);esp.CTL1.Color=C;esp.CTL1.Thickness=TK;esp.CTL1.Visible=true
		esp.CTL2.From=tl;esp.CTL2.To=Vector2.new(tl.X,tl.Y+cl);esp.CTL2.Color=C;esp.CTL2.Thickness=TK;esp.CTL2.Visible=true
		esp.CTR1.From=tr;esp.CTR1.To=Vector2.new(tr.X-cl,tr.Y);esp.CTR1.Color=C;esp.CTR1.Thickness=TK;esp.CTR1.Visible=true
		esp.CTR2.From=tr;esp.CTR2.To=Vector2.new(tr.X,tr.Y+cl);esp.CTR2.Color=C;esp.CTR2.Thickness=TK;esp.CTR2.Visible=true
		esp.CBL1.From=bl;esp.CBL1.To=Vector2.new(bl.X+cl,bl.Y);esp.CBL1.Color=C;esp.CBL1.Thickness=TK;esp.CBL1.Visible=true
		esp.CBL2.From=bl;esp.CBL2.To=Vector2.new(bl.X,bl.Y-cl);esp.CBL2.Color=C;esp.CBL2.Thickness=TK;esp.CBL2.Visible=true
		esp.CBR1.From=br;esp.CBR1.To=Vector2.new(br.X-cl,br.Y);esp.CBR1.Color=C;esp.CBR1.Thickness=TK;esp.CBR1.Visible=true
		esp.CBR2.From=br;esp.CBR2.To=Vector2.new(br.X,br.Y-cl);esp.CBR2.Color=C;esp.CBR2.Thickness=TK;esp.CBR2.Visible=true
	else
		esp.CTL1.Visible=false;esp.CTL2.Visible=false
		esp.CTR1.Visible=false;esp.CTR2.Visible=false
		esp.CBL1.Visible=false;esp.CBL2.Visible=false
		esp.CBR1.Visible=false;esp.CBR2.Visible=false
	end
	if Settings.ESP_FILLED then
		esp.Fill.Position=tl;esp.Fill.Size=Vector2.new(w,h)
		esp.Fill.Color=C;esp.Fill.Transparency=1-Settings.ESP_FILL_TRANSPARENCY;esp.Fill.Visible=true
	else esp.Fill.Visible=false end
	if Settings.ESP_NAMES then
		esp.Name.Text=player.Name;esp.Name.Position=Vector2.new(cx,y-15)
		esp.Name.Color=Settings.ESP_NAME_COLOR;esp.Name.Visible=true
	else esp.Name.Visible=false end
	if Settings.ESP_DISTANCE then
		esp.Dist.Text=dist.."m";esp.Dist.Position=Vector2.new(cx,y+h+2);esp.Dist.Visible=true
	else esp.Dist.Visible=false end
	if Settings.ESP_HEALTH then
		local pct=math.clamp(hum.Health/math.max(hum.MaxHealth,1),0,1)
		local bx=x-6
		esp.HBBg.From=Vector2.new(bx,y);esp.HBBg.To=Vector2.new(bx,y+h);esp.HBBg.Visible=true
		esp.HB.From=Vector2.new(bx,y+h);esp.HB.To=Vector2.new(bx,y+h-(h*pct))
		esp.HB.Color=Color3.fromRGB(math.floor(255*(1-pct)),math.floor(255*pct),0);esp.HB.Visible=true
	else esp.HBBg.Visible=false;esp.HB.Visible=false end
	if Settings.ESP_TRACERS then
		local vp=Camera.ViewportSize
		esp.Tracer.From=Vector2.new(vp.X/2,vp.Y);esp.Tracer.To=Vector2.new(cx,y+h)
		esp.Tracer.Color=Settings.ESP_TRACER_COLOR;esp.Tracer.Visible=true
	else esp.Tracer.Visible=false end
end

-- Aimbot
local function IsAimbotKeyHeld()
	if Settings.AIMBOT_KEY_TYPE=="Keyboard" then
		local ok,kc=pcall(function() return Enum.KeyCode[Settings.AIMBOT_KEY] end)
		if ok and kc then return UserInputService:IsKeyDown(kc) end
	elseif Settings.AIMBOT_KEY_TYPE=="Mouse" then
		if Settings.AIMBOT_KEY=="MouseButton1" then return UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton1)
		elseif Settings.AIMBOT_KEY=="MouseButton2" then return UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)
		elseif Settings.AIMBOT_KEY=="MouseButton3" then return UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton3) end
	end
	return false
end
local function GetClosestPlayer()
	local closest,closestDist=nil,Settings.AIMBOT_FOV
	local vp=Camera.ViewportSize; local sc=Vector2.new(vp.X/2,vp.Y/2)
	for _,player in pairs(Players:GetPlayers()) do
		if player==LocalPlayer then continue end
		if Settings.AIMBOT_TEAM_CHECK and IsSameTeam(LocalPlayer,player) then continue end
		local char=player.Character; if not char then continue end
		local part=char:FindFirstChild(Settings.AIMBOT_TARGET_PART)
		local hum=char:FindFirstChild("Humanoid")
		if not part or not hum or hum.Health<=0 then continue end
		local sp,on=Camera:WorldToViewportPoint(part.Position)
		if not on or sp.Z<=0 then continue end
		local d=(Vector2.new(sp.X,sp.Y)-sc).Magnitude
		if d<closestDist then closestDist=d;closest=player end
	end
	return closest
end
local function DoAimbot()
	local target=GetClosestPlayer(); if not target then return end
	local char=target.Character; if not char then return end
	local part=char:FindFirstChild(Settings.AIMBOT_TARGET_PART); if not part then return end
	local pos=part.Position; local smooth=math.max(Settings.AIMBOT_SMOOTHNESS,1)
	local camPos=Camera.CFrame.Position
	if Settings.AIMBOT_METHOD=="CameraLock" then
		Camera.CFrame=Camera.CFrame:Lerp(CFrame.lookAt(camPos,pos),1/smooth)
	elseif Settings.AIMBOT_METHOD=="MouseMove" then
		local sp,on=Camera:WorldToViewportPoint(pos)
		if on then
			local vp=Camera.ViewportSize
			local delta=(Vector2.new(sp.X,sp.Y)-Vector2.new(vp.X/2,vp.Y/2))/smooth
			mousemoverel(delta.X,delta.Y)
		end
	elseif Settings.AIMBOT_METHOD=="CFrame" then
		Camera.CFrame=CFrame.lookAt(camPos,pos)
	end
end

-- Hitbox
local function ExpandHitbox(player)
	if not Settings.HITBOX_ENABLED or not player.Character then return end
	local hrp=player.Character:FindFirstChild("HumanoidRootPart"); if not hrp then return end
	local s=Settings.HITBOX_SIZE
	hrp.Size=Vector3.new(s,s,s); hrp.Color=Settings.HITBOX_COLOR
	hrp.Transparency=Settings.HITBOX_VISIBLE and Settings.HITBOX_TRANSPARENCY or 1
	hrp.CanCollide=false; pcall(function() hrp.LocalTransparencyModifier=0 end)
end
local function ResetHitbox(player)
	if not player.Character then return end
	local hrp=player.Character:FindFirstChild("HumanoidRootPart"); if not hrp then return end
	hrp.Size=Vector3.new(2,2,1); hrp.Transparency=1; hrp.CanCollide=false
end

-- Silent Aim
local clonereference = cloneref      or function(i) return i end
local clonefunc      = clonefunction or function(f) return f end
local newcc          = newcclosure   or clonefunc
local isMobile = UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled and not UserInputService.MouseEnabled
local silentVel, silentTool, silentThread = nil,nil,nil

local saRayParams=RaycastParams.new()
saRayParams.CollisionGroup="Projectiles"
saRayParams.FilterType=Enum.RaycastFilterType.Exclude
saRayParams.IgnoreWater=true

local function saIsVisible(part)
	local char=LocalPlayer.Character
	if not (char and part) then return false,nil end
	local cp=workspace:FindFirstChild("CosmeticProjectiles")
	local tagged=CollectionService:GetTagged("ShootThrough")
	local filter={}
	for _,v in ipairs(tagged) do table.insert(filter,v) end
	table.insert(filter,char)
	if cp then table.insert(filter,cp) end
	saRayParams.FilterDescendantsInstances=filter
	local origin=Camera.CFrame.Position
	local dir=part.Position-origin
	local result=workspace:Raycast(origin,dir,saRayParams)
	if not result then return true,nil end
	if result.Instance:IsDescendantOf(part.Parent) then return true,result.Instance end
	return false,result.Instance
end
local function saGetTarget()
	if not Settings.SILENT_AIM_ENABLED then return nil end
	local cPart,cDistance=nil,Settings.SILENT_AIM_FOV
	local mousePos=isMobile
		and Vector2.new(Camera.ViewportSize.X/2,Camera.ViewportSize.Y/2)
		or UserInputService:GetMouseLocation()
	for _,player in next,Players:GetPlayers() do
		if player==LocalPlayer then continue end
		if player.Team==LocalPlayer.Team then continue end
		local char=player.Character; if not char then continue end
		if char:FindFirstChildOfClass("ForceField") then continue end
		local hum=char:FindFirstChild("Humanoid")
		if hum and hum.Health<=0 then continue end
		local tPart=char:FindFirstChild("Head") or char.PrimaryPart or char:FindFirstChild("HumanoidRootPart")
		if not tPart then continue end
		local pos,onScreen=Camera:WorldToViewportPoint(tPart.Position)
		if not onScreen then continue end
		local v,nTPart=saIsVisible(tPart)
		if not v then
			v,nTPart=saIsVisible(char.PrimaryPart or char:FindFirstChild("HumanoidRootPart"))
			if not v then continue end
		end
		if nTPart then tPart=nTPart end
		local distance=(Vector2.new(pos.X,pos.Y)-mousePos).Magnitude
		if distance<cDistance then cPart=tPart;cDistance=distance end
	end
	return cPart
end
local function TryInitSilentAim()
	if not (hookfunction and require) then return end
	local rs=clonereference(game:GetService("ReplicatedStorage"))
	local s,wm=pcall(require,rs:FindFirstChild("WeaponModule"))
	if not s or not wm then return end
	local cp=workspace:FindFirstChild("CosmeticProjectiles"); if not cp then return end
	local shootFn=rawget(wm,"Shoot"); if not shootFn then return end
	local anon=debug.getupvalue(shootFn,3)
	if not anon or typeof(anon)~="function" then
		for _,v in next,debug.getupvalues(shootFn) do
			if type(v)=="function" then anon=v; break end
		end
	end
	if not anon then return end
	for k,v in next,getfenv(anon) do
		if type(v)=="function" then
			local n=debug.info(v,"n")
			if n=="Crosshair" or n=="bulletMagnetism" then
				local old; old=clonefunc(hookfunction(rawget(getfenv(anon),k),newcc(function(...)
					local c=saGetTarget()
					if c and silentVel and silentTool and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Head") then
						local pos=c.Position; local tVel=c.AssemblyLinearVelocity
						local r=pos-LocalPlayer.Character.Head.Position
						local vel2=tVel-LocalPlayer.Character.Head.AssemblyLinearVelocity
						local a=vel2:Dot(vel2)-silentVel*silentVel
						local b2=2*r:Dot(vel2); local c0=r:Dot(r)
						local disc=b2*b2-4*a*c0
						if disc<0 then return pos end
						local sqrtDisc=math.sqrt(disc)
						local t1=(-b2-sqrtDisc)/(2*a); local t2=(-b2+sqrtDisc)/(2*a)
						local t
						if t1>0 and t2>0 then t=math.min(t1,t2)
						elseif t1>0 then t=t1
						elseif t2>0 then t=t2
						else return pos end
						local prediction=pos+tVel*t
						return prediction+(prediction-LocalPlayer.Character.Head.Position).Unit*(silentTool:GetAttribute("SpreadDefault") or 0)*0.1
					end
					return old(...)
				end)))
			end
		end
	end
	local equipFn=rawget(wm,"Equip"); if not equipFn then return end
	local oldEquip; oldEquip=clonefunc(hookfunction(equipFn,newcc(function(data,flag)
		if silentThread then coroutine.close(silentThread); silentThread=nil end
		silentVel=data.Tool:GetAttribute("Velocity"); silentTool=data.Tool
		if flag=="Equip" then
			data.Tool:SetAttribute("Recoil",0)
			silentThread=task.spawn(function()
				while task.wait() do if data.RecoilPattern then table.clear(data.RecoilPattern) end end
			end)
		end
		return oldEquip(data,flag)
	end)))
	LocalPlayer.CharacterAdded:Connect(function()
		if silentThread then coroutine.close(silentThread); silentThread=nil end
	end)
end
pcall(TryInitSilentAim)

-- Player setup
local function SetupPlayer(player)
	if player==LocalPlayer then return end
	MakeESP(player)
	local c=player.CharacterAdded:Connect(function()
		task.wait(0.5); RemoveESP(player); MakeESP(player)
	end)
	table.insert(Connections,c)
end
for _,p in pairs(Players:GetPlayers()) do SetupPlayer(p) end
table.insert(Connections,Players.PlayerAdded:Connect(SetupPlayer))
table.insert(Connections,Players.PlayerRemoving:Connect(RemoveESP))

local function Unload()
	Unloaded=true
	for p in pairs(ESPObjects) do RemoveESP(p) end
	pcall(function() FOVCircle:Remove() end)
	pcall(function() SilentFOVCircle:Remove() end)
	for _,p in pairs(Players:GetPlayers()) do if p~=LocalPlayer then ResetHitbox(p) end end
	if LocalPlayer.Character then
		local hum=LocalPlayer.Character:FindFirstChild("Humanoid")
		if hum then hum.WalkSpeed=16;hum.JumpPower=50 end
	end
	Lighting.FogEnd=100000;Lighting.Brightness=2
	Lighting.Ambient=Color3.fromRGB(128,128,128);Lighting.GlobalShadows=true
	for _,c in pairs(Connections) do pcall(function() c:Disconnect() end) end
	table.clear(Connections)
	if silentThread then pcall(function() coroutine.close(silentThread) end) end
end

-- ============================================================
-- BUILD GUI
-- ============================================================
local win = Library:New({Name="gamesense.lua"})

-- ====== ESP ======
local espTab = win:CreateTab({Name="ESP"})
espTab:Toggle({Name="ESP Enabled",   State=Settings.ESP_ENABLED,    Callback=function(v) Settings.ESP_ENABLED=v end})
espTab:Toggle({Name="Boxes",         State=Settings.ESP_BOXES,      Callback=function(v) Settings.ESP_BOXES=v end})
espTab:Toggle({Name="Corner Boxes",  State=Settings.ESP_CORNER_BOX, Callback=function(v) Settings.ESP_CORNER_BOX=v end})
espTab:Toggle({Name="Filled Box",    State=Settings.ESP_FILLED,     Callback=function(v) Settings.ESP_FILLED=v end})
espTab:Toggle({Name="Names",         State=Settings.ESP_NAMES,      Callback=function(v) Settings.ESP_NAMES=v end})
espTab:Toggle({Name="Health Bar",    State=Settings.ESP_HEALTH,     Callback=function(v) Settings.ESP_HEALTH=v end})
espTab:Toggle({Name="Tracers",       State=Settings.ESP_TRACERS,    Callback=function(v) Settings.ESP_TRACERS=v end})
espTab:Toggle({Name="Distance",      State=Settings.ESP_DISTANCE,   Callback=function(v) Settings.ESP_DISTANCE=v end})
espTab:Toggle({Name="Team Check",    State=Settings.ESP_TEAM_CHECK, Callback=function(v) Settings.ESP_TEAM_CHECK=v end})
espTab:Slider({Name="Box Thickness", Min=1, Max=5,    Default=1,    Step=1,  Callback=function(v) Settings.ESP_BOX_THICKNESS=v end})
espTab:Slider({Name="Fill Opacity",  Min=0, Max=10,   Default=2,    Step=1,  Callback=function(v) Settings.ESP_FILL_TRANSPARENCY=v/10 end})
espTab:Slider({Name="Max Distance",  Min=100,Max=2000,Default=1000, Step=50, Callback=function(v) Settings.ESP_MAX_DISTANCE=v end})

-- ====== AIMBOT ======
local aimTab = win:CreateTab({Name="Aimbot"})
aimTab:Toggle({Name="Enabled",    State=Settings.AIMBOT_ENABLED,    Callback=function(v) Settings.AIMBOT_ENABLED=v; FOVCircle.Visible=v and Settings.AIMBOT_SHOW_FOV end})
aimTab:Toggle({Name="Show FOV",   State=Settings.AIMBOT_SHOW_FOV,   Callback=function(v) Settings.AIMBOT_SHOW_FOV=v; FOVCircle.Visible=v and Settings.AIMBOT_ENABLED end})
aimTab:Toggle({Name="Team Check", State=Settings.AIMBOT_TEAM_CHECK, Callback=function(v) Settings.AIMBOT_TEAM_CHECK=v end})
aimTab:Slider({Name="FOV Radius", Min=10, Max=600, Default=150, Step=5,  Callback=function(v) Settings.AIMBOT_FOV=v; FOVCircle.Radius=v end})
aimTab:Slider({Name="Smoothness", Min=1,  Max=30,  Default=5,   Step=1,  Callback=function(v) Settings.AIMBOT_SMOOTHNESS=v end})
aimTab:Label({Message="Aim key — click the button then press any key or mouse button"})
local aimKeybind = aimTab:Keybind({
	Name="Aim Key", Default="Q", DefaultType="Keyboard",
	Callback=function(key,keyType)
		Settings.AIMBOT_KEY=key
		Settings.AIMBOT_KEY_TYPE=keyType
	end
})

-- ====== HITBOX ======
local hitTab = win:CreateTab({Name="Hitbox"})
hitTab:Toggle({Name="Enabled", State=Settings.HITBOX_ENABLED, Callback=function(v)
	Settings.HITBOX_ENABLED=v
	if not v then for _,p in pairs(Players:GetPlayers()) do if p~=LocalPlayer then ResetHitbox(p) end end end
end})
hitTab:Toggle({Name="Visible",       State=Settings.HITBOX_VISIBLE, Callback=function(v) Settings.HITBOX_VISIBLE=v end})
hitTab:Slider({Name="Size",          Min=2,  Max=30, Default=6, Step=1, Callback=function(v) Settings.HITBOX_SIZE=v end})
hitTab:Slider({Name="Transparency",  Min=0,  Max=10, Default=3, Step=1, Callback=function(v) Settings.HITBOX_TRANSPARENCY=1-(v/10) end})

-- ====== WORLD ======
local worldTab = win:CreateTab({Name="World"})
worldTab:Toggle({Name="Fullbright",  State=false, Callback=function(v)
	Settings.FULLBRIGHT=v
	if v then Lighting.Brightness=10;Lighting.Ambient=Color3.fromRGB(255,255,255);Lighting.OutdoorAmbient=Color3.fromRGB(255,255,255)
	else Lighting.Brightness=1;Lighting.Ambient=Color3.fromRGB(128,128,128);Lighting.OutdoorAmbient=Color3.fromRGB(128,128,128) end
end})
worldTab:Toggle({Name="Remove Fog",  State=false, Callback=function(v)
	Settings.FOG_REMOVED=v; Lighting.FogEnd=v and 9999999 or 10000; Lighting.FogStart=v and 9999998 or 0
end})
worldTab:Toggle({Name="No Shadows",  State=false, Callback=function(v)
	Settings.NO_SHADOWS=v; Lighting.GlobalShadows=not v
end})
worldTab:Slider({Name="Brightness",  Min=0, Max=10, Default=1,  Step=1, Callback=function(v) if not Settings.FULLBRIGHT then Lighting.Brightness=v end end})
worldTab:Slider({Name="Time of Day", Min=0, Max=24, Default=14, Step=1, Callback=function(v) Lighting.ClockTime=v end})
worldTab:Slider({Name="Field of View",Min=50,Max=120,Default=70,Step=1, Callback=function(v) Camera.FieldOfView=v end})

-- ====== PLAYER ======
local plyrTab = win:CreateTab({Name="Player"})
plyrTab:Toggle({Name="Speed Hack",   State=false, Callback=function(v)
	Settings.SPEED_ENABLED=v
	if not v and LocalPlayer.Character then local hum=LocalPlayer.Character:FindFirstChild("Humanoid"); if hum then hum.WalkSpeed=16 end end
end})
plyrTab:Slider({Name="Walk Speed",   Min=1,  Max=300, Default=16, Step=1, Callback=function(v)
	Settings.SPEED_VALUE=v
	if Settings.SPEED_ENABLED and LocalPlayer.Character then local hum=LocalPlayer.Character:FindFirstChild("Humanoid"); if hum then hum.WalkSpeed=v end end
end})
plyrTab:Toggle({Name="Jump Hack",    State=false, Callback=function(v)
	Settings.JUMP_ENABLED=v
	if not v and LocalPlayer.Character then local hum=LocalPlayer.Character:FindFirstChild("Humanoid"); if hum then hum.JumpPower=50 end end
end})
plyrTab:Slider({Name="Jump Power",   Min=1,  Max=500, Default=50, Step=1, Callback=function(v)
	Settings.JUMP_VALUE=v
	if Settings.JUMP_ENABLED and LocalPlayer.Character then local hum=LocalPlayer.Character:FindFirstChild("Humanoid"); if hum then hum.JumpPower=v end end
end})
plyrTab:Toggle({Name="Infinite Jump",State=false, Callback=function(v) Settings.INFINITE_JUMP=v end})
plyrTab:Toggle({Name="Noclip",       State=false, Callback=function(v) Settings.NOCLIP_ENABLED=v end})

-- ====== SILENT AIM ======
local silentTab = win:CreateTab({Name="Silent"})
silentTab:Toggle({Name="Silent Aim", State=Settings.SILENT_AIM_ENABLED, Callback=function(v)
	Settings.SILENT_AIM_ENABLED=v; SilentFOVCircle.Visible=v
end})
silentTab:Toggle({Name="Show FOV",   State=true, Callback=function(v)
	SilentFOVCircle.Visible=v and Settings.SILENT_AIM_ENABLED
end})
silentTab:Slider({Name="Silent FOV", Min=10, Max=800, Default=300, Step=10, Callback=function(v)
	Settings.SILENT_AIM_FOV=v; SilentFOVCircle.Radius=v
end})
silentTab:Label({Message="Requires WeaponModule in ReplicatedStorage."})
silentTab:Label({Message="Works best with CosmeticProjectiles in Workspace."})

-- ====== MISC ======
local miscTab = win:CreateTab({Name="Misc"})
miscTab:Button({Name="Reload ESP", Callback=function()
	for p in pairs(ESPObjects) do RemoveESP(p) end
	task.wait(0.1)
	for _,p in pairs(Players:GetPlayers()) do if p~=LocalPlayer then MakeESP(p) end end
	Library:Notify({Description="ESP reloaded.", Duration=3})
end})
miscTab:Button({Name="Unload Script", Callback=function() Unload() end})
miscTab:Label({Message="K  —  Toggle GUI"})
miscTab:Label({Message="DELETE  —  Unload script"})

-- ============================================================
-- RUNTIME LOOPS
-- ============================================================
table.insert(Connections, UserInputService.InputBegan:Connect(function(i,gp)
	if gp then return end
	if i.KeyCode==Enum.KeyCode.Delete then Unload() end
	if Settings.INFINITE_JUMP and i.KeyCode==Enum.KeyCode.Space then
		if LocalPlayer.Character then
			local hum=LocalPlayer.Character:FindFirstChild("Humanoid")
			if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
		end
	end
end))

table.insert(Connections, RunService.Stepped:Connect(function()
	if Unloaded or not Settings.NOCLIP_ENABLED or not LocalPlayer.Character then return end
	for _,p in pairs(LocalPlayer.Character:GetDescendants()) do
		if p:IsA("BasePart") then p.CanCollide=false end
	end
end))

table.insert(Connections, RunService.RenderStepped:Connect(function()
	if Unloaded then return end
	local vp=Camera.ViewportSize
	local sc=Vector2.new(vp.X/2,vp.Y/2)

	FOVCircle.Position=sc
	FOVCircle.Visible=Settings.AIMBOT_ENABLED and Settings.AIMBOT_SHOW_FOV
	FOVCircle.Radius=Settings.AIMBOT_FOV
	FOVCircle.Color=Settings.AIMBOT_FOV_COLOR

	SilentFOVCircle.Position=sc
	SilentFOVCircle.Radius=Settings.SILENT_AIM_FOV

	if Settings.AIMBOT_ENABLED and IsAimbotKeyHeld() then DoAimbot() end

	if LocalPlayer.Character then
		local hum=LocalPlayer.Character:FindFirstChild("Humanoid")
		if hum then
			if Settings.SPEED_ENABLED then hum.WalkSpeed=Settings.SPEED_VALUE end
			if Settings.JUMP_ENABLED  then hum.JumpPower=Settings.JUMP_VALUE  end
		end
	end

	if Settings.NO_SHADOWS then Lighting.GlobalShadows=false end

	for _,player in pairs(Players:GetPlayers()) do
		if player==LocalPlayer then continue end
		if not ESPObjects[player] then MakeESP(player) end
		UpdateESP(player)
		if Settings.HITBOX_ENABLED then ExpandHitbox(player) end
	end
end))
