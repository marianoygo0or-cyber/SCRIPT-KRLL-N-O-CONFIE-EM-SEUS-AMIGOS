-- K R L L X - V18.13 - NÃO CONFIE EM SEUS AMIGOS (OTIMIZADO)
local P, R, U, T = game:GetService("Players"), game:GetService("RunService"), game:GetService("UserInputService"), game:GetService("TweenService")
local Lighting = game:GetService("Lighting")
local MarketplaceService = game:GetService("MarketplaceService")
local lp = P.LocalPlayer
local pg = lp:WaitForChild("PlayerGui")
local Camera = workspace.CurrentCamera

local Conexoes = {}
local rodando = true

local function Conectar(evento, funcao)
    local conn = evento:Connect(funcao)
    table.insert(Conexoes, conn)
    return conn
end

local function LimparConexoes()
    rodando = false
    for _, conn in ipairs(Conexoes) do
        pcall(function() if conn and typeof(conn) == "RBXScriptConnection" then conn:Disconnect() end end)
    end
    Conexoes = {}
end

pcall(function() if pg:FindFirstChild("KRLLX_UI") then pg.KRLLX_UI:Destroy() end end)

local sg = Instance.new("ScreenGui")
sg.Name = "KRLLX_UI"; sg.IgnoreGuiInset = true; sg.ResetOnSpawn = false; sg.DisplayOrder = 100; sg.Parent = pg

local function C(c, p, f) local o = Instance.new(c); for k, v in pairs(p) do o[k] = v end; o.Parent = f; return o end

local TC = Color3.fromRGB(100, 200, 255)
local W = Color3.new(1, 1, 1)
local DB = Color3.fromRGB(20, 20, 20)
local AMARELO = Color3.fromRGB(255, 220, 50)
local VERMELHO = Color3.fromRGB(255, 80, 80)
local VERDE = Color3.fromRGB(80, 255, 120)

local op = false
local savedMbPos = UDim2.new(0.5, -175, 0, 50)
local exName = (pcall(function() return identifyexecutor() end) and identifyexecutor()) or "Mobile"
local mapName = game.Name
local gameId = game.PlaceId
if gameId == 0 then gameId = game.GameId end
local pcallSuccess, gameInfo = pcall(function() return MarketplaceService:GetProductInfo(gameId) end)
if pcallSuccess and gameInfo and gameInfo.Name and gameInfo.Name ~= "" then mapName = gameInfo.Name end
local AI = "rbxthumb://type=Avatar&id="..lp.UserId.."&w=420&h=420"
local POKE_ID = "rbxassetid://81020759420821"

local Lang = "pt"
local L_UI = {
    pt = {
        creditos = "CREDITOS", principal = "PRINCIPAL", esp = "ESP", teleporte = "TELEPORTE",
        vel = "Velocidade", pulo = "Pulo", fullbright = "Fullbright", antileg = "Anti Lag", noclip = "Noclip",
        espPlayers = "ESP Players", espStalker = "ESP Stalker", espObjetos = "ESP Objetos",
        rayx = "Ray-X", rayxDesc = "Transparencia das paredes",
        mapa = "MAPA", tempo = "TEMPO DE CRIACAO", desc = "Esse Script foi desenvolvido em 7 ou 8 meses de muito trabalho e dedicacao.", online = "Jogadores online",
        criador = "criador: YGOR", ajudante = "ajudante: Vinicius",
        fechar_titulo = "FECHAR O K R L L X?", sim = "SIM", nao = "NAO", loading = "Carregando..."
    },
    en = {
        creditos = "CREDITS", principal = "MAIN", esp = "ESP", teleporte = "TELEPORT",
        vel = "Speed", pulo = "Jump", fullbright = "Fullbright", antileg = "Anti Lag", noclip = "Noclip",
        espPlayers = "ESP Players", espStalker = "ESP Stalker", espObjetos = "ESP Objects",
        rayx = "X-Ray", rayxDesc = "Wall transparency",
        mapa = "MAP", tempo = "CREATION TIME", desc = "This Script was developed over 7 or 8 months of hard work and dedication.", online = "Players online",
        criador = "creator: YGOR", ajudante = "helper: Vinicius",
        fechar_titulo = "CLOSE K R L L X?", sim = "YES", nao = "NO", loading = "Loading..."
    }
}
local function getT(key) return L_UI[Lang][key] or key end

local frames=0; local lastTime=os.clock()

-- SPLASH
local ig=C("Frame",{Size=UDim2.fromScale(1,1),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=1,ZIndex=10000},sg)
local function makeFullGlow(rot, thickness)
    local f = C("Frame", {Size=UDim2.fromScale(1,1), Position=UDim2.fromScale(0,0), BackgroundColor3=TC, BackgroundTransparency=1, ZIndex=10001, BorderSizePixel=0}, ig)
    local g = Instance.new("UIGradient"); g.Rotation = rot; g.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 0), NumberSequenceKeypoint.new(thickness * 0.4, 0.8), NumberSequenceKeypoint.new(thickness, 1), NumberSequenceKeypoint.new(1, 1)}); g.Parent = f
    return f
end
local gTop = makeFullGlow(90, 0.04); local gBot = makeFullGlow(270, 0.04)
local lc=C("Frame",{Size=UDim2.fromOffset(300,120),Position=UDim2.new(0.5, 0, 1.5, 0),AnchorPoint=Vector2.new(0.5,0.5),BackgroundTransparency=1,ZIndex=10002},ig)
C("TextLabel",{Size=UDim2.new(1,0,0,75),BackgroundTransparency=1,Text="KRLL X",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=70,TextXAlignment=Enum.TextXAlignment.Center,ZIndex=10003},lc)
C("TextLabel",{Size=UDim2.new(1,0,0,50),Position=UDim2.new(0,0,0,70),BackgroundTransparency=1,Text="V18.13",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=45,TextXAlignment=Enum.TextXAlignment.Center,ZIndex=10003},lc)

-- FPS
local fpsBox=C("Frame",{Size=UDim2.fromOffset(115,50),Position=UDim2.new(1,-130,0,10),BackgroundColor3=DB,BackgroundTransparency=0.3,ZIndex=10000},sg)
C("UICorner",{CornerRadius=UDim.new(0,10)},fpsBox); C("UIStroke",{Color=TC, Thickness=1, Transparency=0.5}, fpsBox)
local fpsLabel = C("TextLabel",{Size=UDim2.new(1,-10,1,0),Position=UDim2.fromOffset(10,0),BackgroundTransparency=1,Text="FPS: --\nPLAYERS: --",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=10001},fpsBox)
local fpsDrag, fpsStart, fpsOrig = false, nil, nil
Conectar(fpsBox.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then fpsDrag = true; fpsStart = i.Position; fpsOrig = fpsBox.Position end end)
Conectar(U.InputChanged, function(i) if fpsDrag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local delta = i.Position - fpsStart; local cam = workspace.CurrentCamera; if not cam then return end; local vps = cam.ViewportSize; local scaleX, scaleY = fpsOrig.X.Scale, fpsOrig.Y.Scale; local absX = (vps.X * scaleX) + fpsOrig.X.Offset + delta.X; local absY = (vps.Y * scaleY) + fpsOrig.Y.Offset + delta.Y; local sizeX, sizeY = fpsBox.AbsoluteSize.X, fpsBox.AbsoluteSize.Y; if vps.X > sizeX then absX = math.clamp(absX, 0, vps.X - sizeX) else absX = 0 end; if vps.Y > sizeY then absY = math.clamp(absY, 0, vps.Y - sizeY) else absY = 0 end; fpsBox.Position = UDim2.new(scaleX, absX - (vps.X * scaleX), scaleY, absY - (vps.Y * scaleY)) end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then fpsDrag = false end end)
Conectar(R.RenderStepped, function()
    if not rodando then return end
    frames=frames+1
    if os.clock()-lastTime>=1 then fpsLabel.Text = "FPS: "..frames.."\nPLAYERS: "..#P:GetPlayers(); frames=0; lastTime=os.clock() end
end)

-- MENU BAR
local mb=C("Frame",{Size=UDim2.fromOffset(350,20),Position=savedMbPos,BackgroundColor3=DB,BackgroundTransparency=0.4,Visible=false,ZIndex=999,ClipsDescendants=true},sg)
C("UICorner",{CornerRadius=UDim.new(0,10)},mb)
local shine = C("Frame", {Size=UDim2.new(0, 50, 1, 0), Position=UDim2.new(-1, 0, 0, 0), BackgroundColor3=Color3.fromRGB(200, 230, 255), BackgroundTransparency=0.5, ZIndex=998}, mb)
local shGrad = Instance.new("UIGradient"); shGrad.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0, 1),NumberSequenceKeypoint.new(0.5, 0),NumberSequenceKeypoint.new(1, 1)}); shGrad.Parent = shine
task.spawn(function() while rodando and mb.Parent do shine.Position = UDim2.new(-1, 0, 0, 0); local tw = T:Create(shine, TweenInfo.new(1.5, Enum.EasingStyle.Linear), {Position = UDim2.new(1.5, 0, 0, 0)}); tw:Play(); tw.Completed:Wait(); task.wait(2.5) end end)
C("TextLabel",{Size=UDim2.fromOffset(50,20),Position=UDim2.fromOffset(15,0),BackgroundTransparency=1,Text="V18.13",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=11,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=1000},mb)
C("TextLabel",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,Text="K R L L X",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=14,ZIndex=1000},mb)
local mp=C("TextButton",{Size=UDim2.fromOffset(40,20),Position=UDim2.new(1,-45,0,0),BackgroundTransparency=1,Text="≡",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=18,TextXAlignment=Enum.TextXAlignment.Center,TextYAlignment=Enum.TextYAlignment.Center,ZIndex=1001},mb)
local dM,sM,oM=false,nil,nil
Conectar(mb.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then local mouse = i.Position; local mpPos = mp.AbsolutePosition; local mpSize = mp.AbsoluteSize; if mouse.X >= mpPos.X and mouse.X <= mpPos.X + mpSize.X and mouse.Y >= mpPos.Y and mouse.Y <= mpPos.Y + mpSize.Y then return end; dM=true;sM=i.Position;oM=mb.Position end end)
Conectar(U.InputChanged, function(i) if dM and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local delta=i.Position-sM; local cam=workspace.CurrentCamera; if not cam then return end; local vps=cam.ViewportSize; local scaleX,scaleY=oM.X.Scale,oM.Y.Scale; local absX=(vps.X*scaleX)+oM.X.Offset+delta.X; local absY=(vps.Y*scaleY)+oM.Y.Offset+delta.Y; local sizeX,sizeY=mb.AbsoluteSize.X,mb.AbsoluteSize.Y; if vps.X>sizeX then absX=math.clamp(absX,0,vps.X-sizeX) else absX=0 end; if vps.Y>sizeY then absY=math.clamp(absY,36,vps.Y-sizeY) else absY=36 end; mb.Position=UDim2.new(scaleX,absX-(vps.X*scaleX),scaleY,absY-(vps.Y*scaleY)); savedMbPos=mb.Position end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dM=false end end)
-- K R L L X - V18.13 (PARTE 2/3)
-- PAINEL
local mf=C("Frame",{Size=UDim2.fromOffset(500,300),Position=UDim2.new(.5,-250,.5,-150),BackgroundColor3=DB,BackgroundTransparency=0.35,Visible=false,ZIndex=10},sg)
C("UICorner",{CornerRadius=UDim.new(0,20)},mf)
local tb=C("Frame",{Size=UDim2.new(1,0,0,50),BackgroundTransparency=1,ZIndex=11},mf)
pcall(function() C("ImageLabel",{Size=UDim2.fromOffset(35,35),Position=UDim2.fromOffset(8,7),BackgroundTransparency=1,Image=POKE_ID,ScaleType=Enum.ScaleType.Fit,ZIndex=12},tb) end)
C("TextLabel",{Size=UDim2.fromOffset(150,20),Position=UDim2.fromOffset(50,15),BackgroundTransparency=1,Text="K R L L X",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=18,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},tb)
C("TextLabel",{Size=UDim2.fromOffset(150,15),Position=UDim2.fromOffset(8,33),BackgroundTransparency=1,Text="MAPA: "..mapName,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,TextXAlignment=Enum.TextXAlignment.Left,TextTruncate=Enum.TextTruncate.AtEnd,ZIndex=12},tb)
local mBtn=C("TextButton",{Size=UDim2.fromOffset(35,35),Position=UDim2.new(1,-75,0,7.5),BackgroundTransparency=1,Text="-",TextColor3=W,Font=Enum.Font.GothamBold,TextSize=24,ZIndex=12},tb)
local cBtn=C("TextButton",{Size=UDim2.fromOffset(35,35),Position=UDim2.new(1,-40,0,7.5),BackgroundTransparency=1,Text="X",TextColor3=TC,Font=Enum.Font.GothamBold,TextSize=22,ZIndex=12},tb)
local sb=C("Frame",{Size=UDim2.new(0,130,1,-75),Position=UDim2.fromOffset(15,60),BackgroundColor3=DB,BackgroundTransparency=0.5,ZIndex=11},mf)
C("UICorner",{CornerRadius=UDim.new(0,16)},sb)
local ca=C("Frame",{Size=UDim2.new(1,-165,1,-75),Position=UDim2.fromOffset(150,60),BackgroundColor3=Color3.fromRGB(15,15,15),BackgroundTransparency=0.6,ZIndex=11},mf)
C("UICorner",{CornerRadius=UDim.new(0,16)},ca)

-- ABAS
local tabs = {}
local tabNames = {"creditos", "principal", "esp", "teleporte"}
local tabIcons = {creditos = "rbxassetid://108257502910949", principal = "rbxassetid://73672364355291", esp = "rbxassetid://109715023501388", teleporte = "rbxassetid://112583377525392"}
for i, key in ipairs(tabNames) do
    local isActive = (i == 1)
    local btn = C("TextButton",{Size=UDim2.new(1,-20,0,30),Position=UDim2.fromOffset(10, 10 + (i-1)*34),BackgroundColor3=isActive and TC or Color3.fromRGB(50,50,50),Text="       "..getT(key),TextColor3=isActive and DB or W,Font=Enum.Font.GothamBlack,TextSize=12,ZIndex=13,TextXAlignment=Enum.TextXAlignment.Left},sb)
    C("UICorner",{CornerRadius=UDim.new(0,8)},btn)
    if tabIcons[key] then pcall(function() C("ImageLabel",{Size=UDim2.fromOffset(16,16),Position=UDim2.fromOffset(6,7),BackgroundTransparency=1,Image=tabIcons[key],ScaleType=Enum.ScaleType.Fit,ZIndex=14},btn) end) end
    tabs[i] = btn
end
local pages = {}
for i = 1, 4 do pages[i] = C("Frame", {Size = UDim2.new(1,0,1,0), BackgroundTransparency = 1, Visible = (i==1), ZIndex = 12}, ca) end
local function ChangeTab(index)
    for i, btn in ipairs(tabs) do
        local active = (i == index)
        T:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = active and TC or Color3.fromRGB(50,50,50), TextColor3 = active and DB or W}):Play()
        pages[i].Visible = active
    end
end
for i, btn in ipairs(tabs) do Conectar(btn.MouseButton1Click, function() ChangeTab(i) end) end

-- HELPERS UI
local aS=nil
Conectar(U.InputChanged, function(i) if aS and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local sx=math.clamp((i.Position.X-aS.b.AbsolutePosition.X)/aS.b.AbsoluteSize.X,0,1);aS.f.Size=UDim2.new(sx,0,1,0);local v=math.floor(aS.m+(aS.x-aS.m)*sx);aS.l.Text=aS.t..": "..v;aS.c(v) end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then aS=nil end end)

local function Ctg(p,tKey,dKey,y,cb,defOn)
    local f=C("Frame",{Size=UDim2.new(1,-10,0,45),Position=UDim2.fromOffset(5,y),BackgroundTransparency=1,ZIndex=12},p)
    C("TextLabel",{Size=UDim2.new(1,-50,0,18),Position=UDim2.fromOffset(0,2),BackgroundTransparency=1,Text=getT(tKey),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},f)
    C("TextLabel",{Size=UDim2.new(1,-50,0,14),Position=UDim2.fromOffset(0,20),BackgroundTransparency=1,Text=getT(dKey),TextColor3=Color3.fromRGB(150,150,150),Font=Enum.Font.GothamMedium,TextSize=9,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},f)
    local s=C("TextButton",{Size=UDim2.fromOffset(40,20),Position=UDim2.new(1,-45,.5,-10),BackgroundColor3=Color3.fromRGB(60,60,60),Text="",ZIndex=13},f); C("UICorner",{CornerRadius=UDim.new(1,0)},s)
    local c=C("Frame",{Size=UDim2.fromOffset(16,16),Position=UDim2.new(0,2,.5,-8),BackgroundColor3=W,ZIndex=14},s); C("UICorner",{CornerRadius=UDim.new(1,0)},c)
    local o=defOn or false; if o then s.BackgroundColor3=TC;c.Position=UDim2.new(1,-18,.5,-8) end
    cb(o)
    Conectar(s.MouseButton1Click, function()
        o=not o
        T:Create(s,TweenInfo.new(.2),{BackgroundColor3=o and TC or Color3.fromRGB(60,60,60)}):Play()
        T:Create(c,TweenInfo.new(.2),{Position=o and UDim2.new(1,-18,.5,-8) or UDim2.new(0,2,.5,-8)}):Play()
        cb(o)
    end)
end

local function Csl(p,tKey,y,mn,mx,df,cb)
    local f=C("Frame",{Size=UDim2.new(1,-10,0,50),Position=UDim2.fromOffset(5,y),BackgroundTransparency=1,ZIndex=12},p)
    local l=C("TextLabel",{Size=UDim2.new(1,0,0,15),BackgroundTransparency=1,Text=getT(tKey)..": "..df,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},f)
    local b=C("Frame",{Size=UDim2.new(1,0,0,12),Position=UDim2.fromOffset(0,25),BackgroundColor3=Color3.fromRGB(60,60,60),ZIndex=13},f); C("UICorner",{CornerRadius=UDim.new(1,0)},b)
    local fl=C("Frame",{Size=UDim2.new((df-mn)/(mx-mn),0,1,0),BackgroundColor3=TC,ZIndex=14},b); C("UICorner",{CornerRadius=UDim.new(1,0)},fl)
    Conectar(b.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then aS={b=b,f=fl,l=l,m=mn,x=mx,t=getT(tKey),c=cb,key=tKey}; local sx=math.clamp((i.Position.X-b.AbsolutePosition.X)/b.AbsoluteSize.X,0,1);fl.Size=UDim2.new(sx,0,1,0);local v=math.floor(mn+(mx-mn)*sx);l.Text=getT(tKey)..": "..v;cb(v) end end)
end

-- ═══ ABA 1: CRÉDITOS ═══
local p0 = C("ScrollingFrame",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,ZIndex=12,ScrollBarThickness=4,ScrollBarImageColor3=TC,CanvasSize=UDim2.new(0, 0, 0, 430)},pages[1])
local avBox=C("Frame",{Size=UDim2.fromOffset(80,80),Position=UDim2.fromOffset(15,15),BackgroundColor3=W,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},avBox); C("ImageLabel",{Size=UDim2.new(1,-4,1,-4),Position=UDim2.fromOffset(2,2),BackgroundTransparency=1,Image=AI,ZIndex=14},avBox)
local crdBox=C("Frame",{Size=UDim2.new(1,-115,0,80),Position=UDim2.fromOffset(105,15),BackgroundColor3=Color3.fromRGB(50,50,50),BackgroundTransparency=0.2,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},crdBox)
C("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.fromOffset(0,8),BackgroundTransparency=1,Text=getT("creditos"),TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=14,ZIndex=14},crdBox)
C("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.fromOffset(0,32),BackgroundTransparency=1,Text=getT("criador"),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,ZIndex=14},crdBox)
C("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.fromOffset(0,52),BackgroundTransparency=1,Text=getT("ajudante"),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,ZIndex=14},crdBox)
local mapContainer = C("Frame",{Size=UDim2.new(1,-30,0,195),Position=UDim2.fromOffset(15,105),BackgroundColor3=Color3.fromRGB(50,50,50),BackgroundTransparency=0.2,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},mapContainer)
local mapPhotoBox = C("Frame",{Size=UDim2.new(1,-20,0,130),Position=UDim2.fromOffset(10,10),BackgroundTransparency=1,ClipsDescendants=true,ZIndex=14},mapContainer); C("UICorner",{CornerRadius=UDim.new(0,8)},mapPhotoBox)
local loadingTxt = C("TextLabel",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Text=getT("loading"),TextColor3=Color3.fromRGB(150,150,150),Font=Enum.Font.GothamBold,TextSize=12,ZIndex=14},mapPhotoBox)
local mapImg = C("ImageLabel",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,ScaleType=Enum.ScaleType.Crop,ZIndex=15},mapPhotoBox)
task.spawn(function()
    if pcallSuccess and gameInfo and gameInfo.IconImageAssetId and gameInfo.IconImageAssetId ~= 0 then mapImg.Image = "rbxthumb://type=Asset&id="..gameInfo.IconImageAssetId.."&w=420&h=420" else mapImg.Image = "rbxthumb://type=GameIcon&id="..gameId.."&w=150&h=150" end
    task.wait(1); if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end
end)
task.delay(4, function() if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end end)
C("TextLabel",{Size=UDim2.new(1,-20,0,25),Position=UDim2.fromOffset(10,145),BackgroundTransparency=1,Text=mapName,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=14,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=14},mapContainer)
C("TextLabel",{Size=UDim2.new(1,-20,0,20),Position=UDim2.fromOffset(10,165),BackgroundTransparency=1,Text=#P:GetPlayers().." "..getT("online"),TextColor3=TC,Font=Enum.Font.GothamMedium,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=14},mapContainer)
local infoB=C("Frame",{Size=UDim2.fromOffset(80,100),Position=UDim2.fromOffset(15,310),BackgroundColor3=Color3.fromRGB(50,50,50),BackgroundTransparency=0.2,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},infoB)
C("TextLabel",{Size=UDim2.new(1,-8,0,20),Position=UDim2.fromOffset(4,8),BackgroundTransparency=1,Text=lp.Name,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,TextWrapped=true,ZIndex=14},infoB)
C("TextLabel",{Size=UDim2.new(1,-8,0,20),Position=UDim2.fromOffset(4,40),BackgroundTransparency=1,Text=mapName,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,TextWrapped=true,ZIndex=14},infoB)
C("TextLabel",{Size=UDim2.new(1,-8,0,20),Position=UDim2.fromOffset(4,70),BackgroundTransparency=1,Text=exName,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,TextWrapped=true,ZIndex=14},infoB)
local tmpBox=C("Frame",{Size=UDim2.new(1,-115,0,100),Position=UDim2.fromOffset(105,310),BackgroundColor3=Color3.fromRGB(50,50,50),BackgroundTransparency=0.2,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},tmpBox)
C("TextLabel",{Size=UDim2.new(1,0,0,20),Position=UDim2.fromOffset(0,15),BackgroundTransparency=1,Text=getT("tempo"),TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=12,ZIndex=14},tmpBox)
C("TextLabel",{Size=UDim2.new(1,-10,0,40),Position=UDim2.fromOffset(5,40),BackgroundTransparency=1,Text=getT("desc"),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,TextWrapped=true,ZIndex=14},tmpBox)

-- ═══ ABA 2: PRINCIPAL ═══
local p1 = pages[2]
local sc1=C("ScrollingFrame",{Size=UDim2.new(1,-10,1,-10),Position=UDim2.fromOffset(5,5),BackgroundTransparency=1,ScrollBarThickness=4,ScrollBarImageColor3=TC,CanvasSize=UDim2.fromOffset(0,300)},p1)
local velocidadeAtual = 13.2
local puloAtual = 50
Csl(sc1, "vel", 10, 16, 150, 13.2, function(v) velocidadeAtual = v end)
Csl(sc1, "pulo", 65, 50, 150, 50, function(v) puloAtual = v end)
Conectar(R.Heartbeat, function()
    if not rodando then return end
    local char = lp.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then hum.UseJumpPower = true; hum.JumpPower = puloAtual; hum.WalkSpeed = velocidadeAtual end
    end
end)
Conectar(R.RenderStepped, function(dt)
    if not rodando then return end
    if velocidadeAtual <= 14 then return end
    local char = lp.Character
    if char then
        local root = char:FindFirstChild("HumanoidRootPart")
        local hum = char:FindFirstChildOfClass("Humanoid")
        if root and hum and hum.WalkSpeed < velocidadeAtual - 1 then
            local moveDir = hum.MoveDirection
            if moveDir.Magnitude > 0 then
                root.CFrame = CFrame.new(root.Position + moveDir * velocidadeAtual * dt) * root.CFrame.Rotation
            end
        end
    end
end)
local fbOriginal = {Brightness = Lighting.Brightness, ClockTime = Lighting.ClockTime, Ambient = Lighting.Ambient, OutdoorAmbient = Lighting.OutdoorAmbient, GlobalShadows = Lighting.GlobalShadows, FogEnd = Lighting.FogEnd}
Ctg(sc1, "fullbright", "Ilumina tudo", 120, function(v)
    if v then Lighting.Brightness = 2; Lighting.ClockTime = 14; Lighting.Ambient = Color3.new(1,1,1); Lighting.OutdoorAmbient = Color3.new(1,1,1); Lighting.GlobalShadows = false; Lighting.FogEnd = 100000
    else Lighting.Brightness = fbOriginal.Brightness; Lighting.ClockTime = fbOriginal.ClockTime; Lighting.Ambient = fbOriginal.Ambient; Lighting.OutdoorAmbient = fbOriginal.OutdoorAmbient; Lighting.GlobalShadows = fbOriginal.GlobalShadows; Lighting.FogEnd = fbOriginal.FogEnd end
end, false)
local particulasDesativadas = {}
Ctg(sc1, "antileg", "Remove efeitos para performance", 170, function(v)
    if v then
        local function desativar(parent)
            for _, child in ipairs(parent:GetChildren()) do
                if child:IsA("ParticleEmitter") or child:IsA("Sparkles") or child:IsA("Beam") or child:IsA("Trail") or child:IsA("Fire") or child:IsA("Smoke") then
                    if not particulasDesativadas[child] then particulasDesativadas[child] = child.Enabled; child.Enabled = false end
                end
                pcall(function() desativar(child) end)
            end
        end
        desativar(workspace)
    else
        for part, estado in pairs(particulasDesativadas) do if part and part.Parent then part.Enabled = estado end end
        particulasDesativadas = {}
    end
end, false)
local noclipAtivo = false
local colisaoSalva = {}
Ctg(sc1, "noclip", "Atravessa paredes (salva colisão)", 220, function(v)
    noclipAtivo = v
    if v then
        local char = lp.Character
        if char then for _, part in ipairs(char:GetChildren()) do if part:IsA("BasePart") then colisaoSalva[part] = part.CanCollide; part.CanCollide = false end end end
    else
        for part, estado in pairs(colisaoSalva) do if part and part.Parent then part.CanCollide = estado end end
        colisaoSalva = {}
    end
end, false)
Conectar(R.RenderStepped, function()
    if noclipAtivo and lp.Character then for _, part in ipairs(lp.Character:GetChildren()) do if part:IsA("BasePart") then part.CanCollide = false end end end
end)
-- K R L L X - V18.13 (PARTE 3/3)
-- ═══════════════════════════════════════════
-- ABA 3: ESP OTIMIZADO (DescendantAdded + Throttle)
-- ═══════════════════════════════════════════
local p2 = pages[3]
local sc2=C("ScrollingFrame",{Size=UDim2.new(1,-10,1,-10),Position=UDim2.fromOffset(5,5),BackgroundTransparency=1,ScrollBarThickness=4,ScrollBarImageColor3=TC,CanvasSize=UDim2.fromOffset(0,300)},p2)

-- Cache O(1) de nomes de itens
local itensSet = {}
for _, n in ipairs({"Keyboard","Phone_Keys","MusicBox_Key","Typewriter_Keys","Teeth_Key","Laptop_Keys","Calculator_Keys","CashBox_Keyhole"}) do
    itensSet[n] = true
end

-- Tabela com chave única (sem busca linear)
local todosEsp = {} -- [objeto] = data

local function criarHighlightComNome(model, root, cor, nome, fillTransp)
    if not model or not root or todosEsp[model] then return end
    local ok, data = pcall(function()
        local hl = Instance.new("Highlight")
        hl.FillColor = cor; hl.FillTransparency = fillTransp; hl.OutlineColor = cor; hl.OutlineTransparency = 0
        hl.Parent = model
        local bb = Instance.new("BillboardGui")
        bb.Size = UDim2.fromOffset(160, 26); bb.StudsOffset = Vector3.new(0, 3, 0); bb.AlwaysOnTop = true
        bb.Parent = root
        local lbl = Instance.new("TextLabel")
        lbl.Size = UDim2.fromScale(1,1); lbl.BackgroundTransparency = 1; lbl.Text = nome; lbl.TextColor3 = cor
        lbl.Font = Enum.Font.GothamBlack; lbl.TextSize = 14; lbl.TextStrokeColor3 = Color3.new(0,0,0); lbl.TextStrokeTransparency = 0
        lbl.Parent = bb
        return {hl = hl, bb = bb, lbl = lbl, root = root, nome = nome, model = model}
    end)
    if ok and data then todosEsp[model] = data end
end

local function destruirEsp(model)
    local data = todosEsp[model]
    if not data then return end
    pcall(function() if data.hl then data.hl:Destroy() end end)
    pcall(function() if data.bb then data.bb:Destroy() end end)
    todosEsp[model] = nil
end

-- ═══ ESP PLAYERS ═══
local espPlayersAtivo = false
local function aplicarESPPlayer(player)
    if not espPlayersAtivo then return end
    local char = player.Character
    if not char then return end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return end
    criarHighlightComNome(char, root, TC, player.Name, 0.7)
end
Ctg(sc2, "espPlayers", "Destaca outros jogadores", 10, function(v)
    espPlayersAtivo = v
    if not v then
        for _, pl in ipairs(P:GetPlayers()) do if pl ~= lp then destruirEsp(pl.Character) end end
    else
        for _, pl in ipairs(P:GetPlayers()) do if pl ~= lp then aplicarESPPlayer(pl) end end
    end
end, false)
Conectar(P.PlayerAdded, function(pl)
    pl.CharacterAdded:Connect(function()
        if espPlayersAtivo and pl ~= lp then task.wait(0.5) aplicarESPPlayer(pl) end
    end)
end)
Conectar(P.PlayerRemoving, function(pl) if pl.Character then destruirEsp(pl.Character) end end)
for _, pl in ipairs(P:GetPlayers()) do
    if pl ~= lp then
        pl.CharacterAdded:Connect(function()
            if espPlayersAtivo then task.wait(0.5) aplicarESPPlayer(pl) end
        end)
    end
end

-- ═══ ESP STALKER (cache de lista, scan a cada 1s) ═══
local espStalkerAtivo = false
local stalkerCache = {}
local function acharStalkers()
    local lista = {}
    local function scan(parent, depth)
        if depth > 4 then return end
        for _, child in ipairs(parent:GetChildren()) do
            if child:IsA("Model") then
                local hum = child:FindFirstChildOfClass("Humanoid")
                local root = child:FindFirstChild("HumanoidRootPart")
                if hum and root and not P:GetPlayerFromCharacter(child) and root.Position.Y > -50 then
                    table.insert(lista, child)
                end
            end
            scan(child, depth + 1)
        end
    end
    scan(workspace, 0)
    return lista
end
local function atualizarStalker()
    if not espStalkerAtivo then return end
    local atuais = {}
    for _, m in ipairs(acharStalkers()) do
        atuais[m] = true
        if not todosEsp[m] then
            local root = m:FindFirstChild("HumanoidRootPart")
            if root then criarHighlightComNome(m, root, VERMELHO, "⚠ STALKER", 0.5) end
        end
    end
    for m, _ in pairs(stalkerCache) do
        if not atuais[m] then destruirEsp(m) end
    end
    stalkerCache = atuais
end
Ctg(sc2, "espStalker", "Destaca o Stalker (Monster)", 55, function(v)
    espStalkerAtivo = v
    if not v then
        for m, _ in pairs(stalkerCache) do destruirEsp(m) end
        stalkerCache = {}
    else
        atualizarStalker()
    end
end, false)
task.spawn(function() while rodando do if espStalkerAtivo then atualizarStalker() end task.wait(1) end end)

-- ═══ ESP OBJETOS (OTIMIZADO: DescendantAdded + scan inicial) ═══
local espObjetosAtivo = false
local pickupsCache = {}
local keysCache = {}

local function processarPickup(model)
    if not model or not model:IsA("Model") then return end
    if todosEsp[model] then return end
    local primary = model.PrimaryPart
    if primary then
        criarHighlightComNome(model, primary, AMARELO, model.Name, 0.4)
        pickupsCache[model] = true
    end
end

local function processarKey(part)
    if not part or not (part:IsA("BasePart") or part:IsA("MeshPart")) then return end
    if todosEsp[part] then return end
    if itensSet[part.Name] then
        criarHighlightComNome(part, part, AMARELO, part.Name, 0.4)
        keysCache[part] = true
    end
end

local function scanItensInicial()
    -- 1. Pasta Pickups (51 itens)
    local pickups = workspace:FindFirstChild("Pickups")
    if pickups then
        for _, item in ipairs(pickups:GetChildren()) do
            if item:IsA("Model") then processarPickup(item) end
        end
    end
    -- 2. Keys soltas (18 itens) - scan único inicial
    local function scan(parent, depth)
        if depth > 6 then return end
        for _, child in ipairs(parent:GetChildren()) do
            if child:IsA("BasePart") or child:IsA("MeshPart") then
                if itensSet[child.Name] then processarKey(child) end
            end
            pcall(function() scan(child, depth + 1) end)
        end
    end
    pcall(function() scan(workspace, 0) end)
end

-- Limpa itens removidos (checagem leve a cada 3s)
local function limparRemovidos()
    for model, _ in pairs(pickupsCache) do
        if not model or not model.Parent then
            destruirEsp(model)
            pickupsCache[model] = nil
        end
    end
    for part, _ in pairs(keysCache) do
        if not part or not part.Parent then
            destruirEsp(part)
            keysCache[part] = nil
        end
    end
end

-- Escuta novos itens sem re-escanear tudo (OTIMIZAÇÃO PRINCIPAL)
Conectar(workspace.DescendantAdded, function(obj)
    if not espObjetosAtivo then return end
    if obj:IsA("Model") then
        -- Verifica se é filho direto de Pickups
        local parent = obj.Parent
        if parent and parent.Name == "Pickups" then
            task.wait(0.2) -- espera PrimaryPart carregar
            processarPickup(obj)
        end
    elseif obj:IsA("BasePart") or obj:IsA("MeshPart") then
        if itensSet[obj.Name] then
            processarKey(obj)
        end
    end
end)

Ctg(sc2, "espObjetos", "Destaca itens (amarelo)", 100, function(v)
    espObjetosAtivo = v
    if not v then
        for model, _ in pairs(pickupsCache) do destruirEsp(model) end
        for part, _ in pairs(keysCache) do destruirEsp(part) end
        pickupsCache = {}
        keysCache = {}
    else
        scanItensInicial()
    end
end, false)

-- Limpeza periódica leve (a cada 3s)
task.spawn(function()
    while rodando do
        if espObjetosAtivo then limparRemovidos() end
        task.wait(3)
    end
end)

-- ═══ THROTTLE DE DISTÂNCIA (0.2s em vez de 60fps) ═══
task.spawn(function()
    while rodando do
        if Camera then
            local cp = Camera.CFrame.Position
            for _, d in pairs(todosEsp) do
                pcall(function()
                    if d.root and d.root.Parent and d.lbl and d.lbl.Parent then
                        local dist = math.floor((d.root.Position - cp).Magnitude)
                        d.lbl.Text = d.nome .. " [" .. dist .. "m]"
                    end
                end)
            end
        end
        task.wait(0.2)
    end
end)

-- ═══ RAY-X (slider com debounce) ═══
local paredesOriginais = {}
local paredesAfetadas = {}
local ultimoTransp = -1
local function coletarParedes()
    if #paredesAfetadas > 0 then return end
    local function processar(parent)
        for _, child in ipairs(parent:GetChildren()) do
            if child:IsA("BasePart") then
                local nome = child.Name:lower()
                if nome:find("wall") or nome:find("door") or nome:find("frame") or nome:find("lintel") or nome:find("ceiling") or nome:find("pillar") or nome:find("column") or nome:find("skirting") then
                    if not paredesOriginais[child] then paredesOriginais[child] = {Transparency = child.Transparency, Material = child.Material} end
                    table.insert(paredesAfetadas, child)
                end
            end
            pcall(function() processar(child) end)
        end
    end
    processar(workspace)
end
Csl(sc2, "rayx", 150, 0, 100, 0, function(v)
    local transp = v / 100
    if transp == ultimoTransp then return end
    ultimoTransp = transp
    if transp <= 0.01 then
        for _, part in ipairs(paredesAfetadas) do
            pcall(function()
                local dados = paredesOriginais[part]
                if dados and part and part.Parent then part.Transparency = dados.Transparency; part.Material = dados.Material end
            end)
        end
        paredesAfetadas = {}
    else
        coletarParedes()
        for _, part in ipairs(paredesAfetadas) do
            pcall(function()
                if part and part.Parent then part.Transparency = transp; part.Material = Enum.Material.Glass end
            end)
        end
    end
end)

-- ═══ ABA 4: TELEPORTE ═══
local p3 = pages[4]
local sc3=C("ScrollingFrame",{Size=UDim2.new(1,-10,1,-10),Position=UDim2.fromOffset(5,5),BackgroundTransparency=1,ScrollBarThickness=4,ScrollBarImageColor3=TC,CanvasSize=UDim2.fromOffset(0,200)},p3)
local function teleportarParaElevador()
    local char = lp.Character
    if char then
        local root = char:FindFirstChild("HumanoidRootPart")
        if root then root.CFrame = CFrame.new(222.99313354492188, 2.9980249404907227, 365.6459655761719) end
    end
end
local tpBtn = C("TextButton", {Size = UDim2.new(1, -10, 0, 45), Position = UDim2.fromOffset(5, 10), BackgroundColor3 = TC, Text = "🛗 TELEPORTAR PARA ELEVADOR", TextColor3 = DB, Font = Enum.Font.GothamBlack, TextSize = 14, ZIndex = 13}, sc3)
C("UICorner", {CornerRadius = UDim.new(0, 10)}, tpBtn); C("UIStroke", {Color = TC, Thickness = 2}, tpBtn)
tpBtn.MouseButton1Click:Connect(teleportarParaElevador)
local painelTp = C("Frame", {Size = UDim2.fromOffset(160, 120), Position = UDim2.new(0, 10, 0, 100), BackgroundColor3 = Color3.fromRGB(25, 25, 30), BackgroundTransparency = 0.1, Visible = false, ZIndex = 900}, sg)
C("UICorner", {CornerRadius = UDim.new(0, 12)}, painelTp); C("UIStroke", {Color = TC, Thickness = 2, Transparency = 0.3}, painelTp)
local headerTp = C("Frame", {Size = UDim2.new(1, 0, 0, 30), BackgroundColor3 = Color3.fromRGB(40, 40, 50), ZIndex = 901}, painelTp)
C("UICorner", {CornerRadius = UDim.new(0, 12)}, headerTp)
C("TextLabel", {Size = UDim2.new(1, -30, 1, 0), Position = UDim2.fromOffset(10, 0), BackgroundTransparency = 1, Text = "⚡ TP RÁPIDO", TextColor3 = TC, Font = Enum.Font.GothamBlack, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 902}, headerTp)
local closeTpBtn = C("TextButton", {Size = UDim2.fromOffset(20, 20), Position = UDim2.new(1, -25, 0, 5), BackgroundTransparency = 1, Text = "✕", TextColor3 = VERMELHO, Font = Enum.Font.GothamBlack, TextSize = 14, ZIndex = 902}, headerTp)
local tpRapidoBtn = C("TextButton", {Size = UDim2.new(1, -20, 0, 50), Position = UDim2.fromOffset(10, 40), BackgroundColor3 = VERDE, Text = "🛗 ELEVADOR", TextColor3 = DB, Font = Enum.Font.GothamBlack, TextSize = 14, ZIndex = 902}, painelTp)
C("UICorner", {CornerRadius = UDim.new(0, 8)}, tpRapidoBtn); C("UIStroke", {Color = Color3.fromRGB(60, 200, 100), Thickness = 1}, tpRapidoBtn)
tpRapidoBtn.MouseButton1Click:Connect(teleportarParaElevador)
local togglePainelBtn = C("TextButton", {Size = UDim2.new(1, -10, 0, 45), Position = UDim2.fromOffset(5, 60), BackgroundColor3 = Color3.fromRGB(50, 50, 60), Text = "📌 PAINEL TP RÁPIDO", TextColor3 = W, Font = Enum.Font.GothamBlack, TextSize = 13, ZIndex = 13}, sc3)
C("UICorner", {CornerRadius = UDim.new(0, 10)}, togglePainelBtn); C("UIStroke", {Color = TC, Thickness = 1}, togglePainelBtn)
local painelVisivel = false
togglePainelBtn.MouseButton1Click:Connect(function()
    painelVisivel = not painelVisivel
    if painelTp and painelTp.Parent then painelTp.Visible = painelVisivel end
    if togglePainelBtn and togglePainelBtn.Parent then togglePainelBtn.Text = painelVisivel and "📌 OCULTAR PAINEL" or "📌 PAINEL TP RÁPIDO" end
end)
closeTpBtn.MouseButton1Click:Connect(function()
    if painelTp and painelTp.Parent then painelTp.Visible = false end
    if togglePainelBtn and togglePainelBtn.Parent then togglePainelBtn.Text = "📌 PAINEL TP RÁPIDO" end
    painelVisivel = false
end)
local tpDrag, tpStart, tpOrig = false, nil, nil
Conectar(headerTp.InputBegan, function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then tpDrag = true; tpStart = i.Position; tpOrig = painelTp.Position end end)
Conectar(U.InputChanged, function(i) if tpDrag and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then local delta = i.Position - tpStart; local cam = workspace.CurrentCamera; if cam then local vps = cam.ViewportSize; painelTp.Position = UDim2.fromOffset(math.clamp(tpOrig.X.Offset + delta.X, 0, vps.X - painelTp.AbsoluteSize.X), math.clamp(tpOrig.Y.Offset + delta.Y, 0, vps.Y - painelTp.AbsoluteSize.Y)) end end end)
Conectar(U.InputEnded, function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then tpDrag = false end end)

-- ═══ LÓGICA GERAL ═══
local function TUI()
    op = not op
    if op then
        T:Create(mb, TweenInfo.new(0.35, Enum.EasingStyle.Quart, Enum.EasingDirection.InOut), {BackgroundTransparency = 1, Position = UDim2.new(savedMbPos.X.Scale, savedMbPos.X.Offset, savedMbPos.Y.Scale - 0.08, savedMbPos.Y.Offset)}):Play()
        task.delay(0.35, function() if mb and mb.Parent then mb.Visible = false; mb.BackgroundTransparency = 0.4 end end)
        mf.Visible = true; mf.Position = UDim2.new(0.5, -250, 1.2, 0); mf.BackgroundTransparency = 0.35
        T:Create(mf, TweenInfo.new(0.5, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0.5, -250, 0.5, -150)}):Play()
    else
        local cT = T:Create(mf, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position = UDim2.new(0.5, -250, 1.2, 0)})
        cT:Play()
        cT.Completed:Connect(function()
            if mf and mf.Parent then mf.Visible = false end
            mb.Visible = true; mb.BackgroundTransparency = 1; mb.Position = UDim2.new(savedMbPos.X.Scale, savedMbPos.X.Offset, savedMbPos.Y.Scale - 0.08, savedMbPos.Y.Offset)
            T:Create(mb, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = savedMbPos, BackgroundTransparency = 0.4}):Play()
        end)
    end
end
Conectar(mp.MouseButton1Click, function() TUI() end)
Conectar(mBtn.MouseButton1Click, function() TUI() end)
local dr,ds2,dp=false,nil,nil
Conectar(tb.InputBegan, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then local pos=i.Position; if pos.X>mBtn.AbsolutePosition.X then return end; dr=true; ds2=i.Position; dp=Vector2.new(mf.AbsolutePosition.X, mf.AbsolutePosition.Y) end end)
Conectar(U.InputChanged, function(i) if dr and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local cam=workspace.CurrentCamera; if not cam then return end; local vps=cam.ViewportSize; mf.Position = UDim2.fromOffset(math.clamp(dp.X + (i.Position.X - ds2.X), 0, math.max(0, vps.X - mf.AbsoluteSize.X)), math.clamp(dp.Y + (i.Position.Y - ds2.Y), 0, math.max(0, vps.Y - mf.AbsoluteSize.Y))) end end)
Conectar(U.InputEnded, function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dr=false end end)

-- CONFIRMAÇÃO DE FECHAMENTO
local cG2=C("Frame",{Size=UDim2.fromOffset(300,180),Position=UDim2.new(.5,-150,.5,-90),BackgroundColor3=DB,BackgroundTransparency=0.1,Visible=false,ZIndex=10000},sg); C("UICorner",{CornerRadius=UDim.new(0,16)},cG2); C("UIStroke",{Color=TC,Thickness=1.5},cG2)
C("TextLabel",{Size=UDim2.new(1,-20,0,60),Position=UDim2.fromOffset(10,10),BackgroundTransparency=1,Text=getT("fechar_titulo"),TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=15,TextWrapped=true,ZIndex=10001,TextXAlignment=Enum.TextXAlignment.Center},cG2)
local yB=C("TextButton",{Size=UDim2.fromOffset(110,35),Position=UDim2.new(0,20,1,-50),BackgroundTransparency=1,Text=getT("sim"),TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=16,ZIndex=10001},cG2)
local nB=C("TextButton",{Size=UDim2.fromOffset(110,35),Position=UDim2.new(1,-130,1,-50),BackgroundTransparency=1,Text=getT("nao"),TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=16,ZIndex=10001},cG2)
Conectar(cBtn.MouseButton1Click, function() cG2.Visible=true; cG2.Position = UDim2.new(0.5, -150, 1.2, 0); T:Create(cG2, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, -150, 0.5, -90)}):Play() end)
Conectar(nB.MouseButton1Click, function() local cT = T:Create(cG2, TweenInfo.new(0.2), {Position=UDim2.new(0.5, -150, 1.2, 0)}); cT:Play(); cT.Completed:Connect(function() cG2.Visible=false end) end)
Conectar(yB.MouseButton1Click, function()
    for model, _ in pairs(todosEsp) do destruirEsp(model) end
    todosEsp = {}
    LimparConexoes(); sg:Destroy()
end)

-- SPLASH
task.delay(25, function() pcall(function() if ig and ig.Parent then ig:Destroy() end end) end)
task.spawn(function()
    local splashActive = true
    pcall(function()
        T:Create(ig, TweenInfo.new(1.5), {BackgroundTransparency=0.3}):Play(); task.wait(1.5)
        T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
        T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
        task.wait(2.0)
        task.spawn(function()
            while rodando and ig and ig.Parent and splashActive do
                T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.6}):Play()
                T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.6}):Play()
                task.wait(1.5)
                if not splashActive then break end
                T:Create(gTop, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
                T:Create(gBot, TweenInfo.new(1.5, Enum.EasingStyle.Sine), {BackgroundTransparency=0.2}):Play()
                task.wait(1.5)
            end
        end)
        local tw1 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, 0, 0.5, 0)}); tw1:Play(); tw1.Completed:Wait(); task.wait(0.8)
        local tw2 = T:Create(lc, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.25, 0, 0.5, 0)}); tw2:Play(); tw2.Completed:Wait(); task.wait(0.5)
        pcall(function()
            local pokeImg = C("ImageLabel", {Size = UDim2.fromOffset(280, 280), Position = UDim2.new(0.82, -140, 1.5, 0), AnchorPoint = Vector2.new(0.5, 0.5), BackgroundTransparency = 1, Image = POKE_ID, ScaleType = Enum.ScaleType.Fit, ZIndex = 10003}, ig)
            T:Create(pokeImg, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position = UDim2.new(0.82, -140, 0.5, 0)}):Play()
            task.wait(3.0)
            T:Create(pokeImg, TweenInfo.new(1.0, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position = UDim2.new(0.82, -140, 1.5, 0)}):Play()
            task.wait(1); pokeImg:Destroy()
        end)
        local tw3 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Position=UDim2.new(0.5, 0, 0.5, 0)}); tw3:Play(); tw3.Completed:Wait(); task.wait(1.0)
        splashActive = false; task.wait(0.1)
        T:Create(gTop, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        T:Create(gBot, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        T:Create(ig, TweenInfo.new(1.5), {BackgroundTransparency=1}):Play()
        local tw4 = T:Create(lc, TweenInfo.new(1.2, Enum.EasingStyle.Quart, Enum.EasingDirection.In), {Position=UDim2.new(0.5, 0, -0.5, 0)}); tw4:Play(); task.wait(1.2); ig:Destroy()
    end)
    pcall(function() if ig and ig.Parent then ig:Destroy() end end)
    if mf and mf.Parent and not mf.Visible then TUI() end
end)
