```lua name=JumpScareInfinite_Raw.lua
local IMAGE_ID="rbxassetid://6182991657"
local SOUND_ID="rbxassetid://6754147732"
local VOLUME=1
local VISIBLE_TIME=2.6
local FADE_IN_TIME=0.18
local FADE_OUT_TIME=0.25
local SHAKE_DURATION=0.35
local SHAKE_MAGNITUDE=0.6
local COOLDOWN=0.1
local LOOP_DELAY=0.5
local AUTO_START=true

local Players=game:GetService("Players")
local TweenService=game:GetService("TweenService")
local RunService=game:GetService("RunService")
local ContentProvider=game:GetService("ContentProvider")

local localPlayer=Players.LocalPlayer
local function chooseGuiParent()
	if localPlayer and localPlayer:FindFirstChild("PlayerGui") then return localPlayer.PlayerGui end
	if type(gethui)=="function" then local ok,res=pcall(gethui) if ok and res then return res end end
	return game:GetService("CoreGui")
end

local guiParent=chooseGuiParent()

local screenGui=Instance.new("ScreenGui")
screenGui.Name="JumpScareInfiniteGui"
screenGui.ResetOnSpawn=false
screenGui.DisplayOrder=9999
screenGui.IgnoreGuiInset=true
screenGui.ZIndexBehavior=Enum.ZIndexBehavior.Global
screenGui.Parent=guiParent

pcall(function() if type(syn)=="table" and type(syn.protect_gui)=="function" then syn.protect_gui(screenGui) end end)

local overlay=Instance.new("Frame")
overlay.BackgroundColor3=Color3.new(0,0,0)
overlay.BackgroundTransparency=0
overlay.Size=UDim2.new(1,0,1,0)
overlay.Position=UDim2.new(0,0,0,0)
overlay.BorderSizePixel=0
overlay.Parent=screenGui

local image=Instance.new("ImageLabel")
image.AnchorPoint=Vector2.new(0.5,0.5)
image.Position=UDim2.new(0.5,0.5,0.5,0)
image.Size=UDim2.new(1,0,1,0)
image.BackgroundTransparency=1
image.Image=IMAGE_ID
image.ImageTransparency=1
image.ScaleType=Enum.ScaleType.Fit
image.Parent=overlay

local baseSound=Instance.new("Sound")
baseSound.Looped=false
baseSound.Volume=VOLUME
baseSound.SoundId=SOUND_ID
baseSound.Parent=screenGui

pcall(function() ContentProvider:PreloadAsync({image.Image, baseSound}) end)

local isShowing=false
local lastTime=0
local currentSound=nil
local shakeConn=nil
local cameraOrigin=nil

local function cameraShake(duration,magnitude)
	local cam=workspace.CurrentCamera
	if not cam then return end
	cameraOrigin=cam.CFrame
	local startTime=tick()
	if shakeConn then pcall(function() shakeConn:Disconnect() end) shakeConn=nil end
	shakeConn=RunService.RenderStepped:Connect(function()
		local now=tick()
		local elapsed=now-startTime
		if elapsed>=duration then
			pcall(function() cam.CFrame=cameraOrigin end)
			pcall(function() shakeConn:Disconnect() end)
			shakeConn=nil
			cameraOrigin=nil
			return
		end
		local frac=elapsed/duration
		local damper=1-frac
		local x=(math.random()*2-1)*magnitude*damper
		local y=(math.random()*2-1)*magnitude*damper
		local z=(math.random()*2-1)*magnitude*damper
		pcall(function() cam.CFrame=cameraOrigin*CFrame.new(x,y,z) end)
	end)
end

local function stopAndCleanupSound(s)
	if not s then return end
	local startVol=s.Volume or 1
	local fadeTime=0.18
	spawn(function()
		local steps=8
		for i=1,steps do
			if not s then break end
			local t=i/steps
			local newVol=startVol*(1-t)
			pcall(function() s.Volume=newVol end)
			wait(fadeTime/steps)
		end
		pcall(function() s:Stop() end)
		pcall(function() s:Destroy() end)
	end)
end

local function doOneJumpScare()
	local now=tick()
	if isShowing then return end
	if now-lastTime<COOLDOWN then return end
	lastTime=now
	isShowing=true
	if currentSound then pcall(stopAndCleanupSound,currentSound) currentSound=nil end
	local s=baseSound:Clone()
	s.Parent=screenGui
	s.Volume=VOLUME
	currentSound=s
	pcall(function() s:Play() end)
	image.ImageTransparency=1
	overlay.BackgroundTransparency=0
	local tIn=TweenService:Create(image,TweenInfo.new(FADE_IN_TIME,Enum.EasingStyle.Quad,Enum.EasingDirection.Out),{ImageTransparency=0})
	tIn:Play()
	cameraShake(SHAKE_DURATION,SHAKE_MAGNITUDE)
	local totalGuiTime=FADE_IN_TIME+VISIBLE_TIME+FADE_OUT_TIME
	local soundLen=0
	pcall(function() soundLen=s.TimeLength or 0 end)
	local waitTime=math.max(totalGuiTime,soundLen)
	wait(waitTime+0.05)
	local tOut=TweenService:Create(image,TweenInfo.new(FADE_OUT_TIME,Enum.EasingStyle.Quad,Enum.EasingDirection.In),{ImageTransparency=1})
	tOut:Play()
	pcall(stopAndCleanupSound,s)
	currentSound=nil
	wait(FADE_OUT_TIME+0.05)
	isShowing=false
end

local function runInfiniteLoop()
	while true do
		pcall(doOneJumpScare)
		wait(LOOP_DELAY)
	end
end

if AUTO_START then spawn(runInfiniteLoop) end
pcall(function() if type(getgenv)=="function" then getgenv().StartInfiniteJumpScare=function() spawn(runInfiniteLoop) end end end)
_G.StartInfiniteJumpScare=function() spawn(runInfiniteLoop) end
```
