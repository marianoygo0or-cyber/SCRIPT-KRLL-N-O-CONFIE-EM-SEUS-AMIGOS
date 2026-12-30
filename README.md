-- K R L L X - V18.40 - BLOCO 1/15
local P,R,U,T=game:GetService("Players"),game:GetService("RunService"),game:GetService("UserInputService"),game:GetService("TweenService")
local Lighting=game:GetService("Lighting")
local MarketplaceService=game:GetService("MarketplaceService")
local lp=P.LocalPlayer
local pg=lp:WaitForChild("PlayerGui")
local Camera=workspace.CurrentCamera

local Conexoes={}
local rodando=true

local function Conectar(evento,funcao)
    local conn=evento:Connect(funcao)
    table.insert(Conexoes,conn)
    return conn
end

local function LimparConexoes()
    rodando=false
    for _,conn in ipairs(Conexoes) do
        pcall(function() if conn and typeof(conn)=="RBXScriptConnection" then conn:Disconnect() end end)
    end
    Conexoes={}
end

pcall(function()
    if pg:FindFirstChild("KRLLX_UI") then pg.KRLLX_UI:Destroy() end
    local h=gethui and gethui()
    if h and h:FindFirstChild("KRLLX_UI") then h.KRLLX_UI:Destroy() end
end)

local sg=Instance.new("ScreenGui")
sg.Name="KRLLX_UI"
sg.IgnoreGuiInset=true
sg.ResetOnSpawn=false
sg.DisplayOrder=100
pcall(function() sg.ScreenInsets=Enum.ScreenInsets.None; sg.ClipToDeviceSafeArea=false end)
sg.Parent=pg

local function C(c,p,f) local o=Instance.new(c); for k,v in pairs(p) do o[k]=v end; o.Parent=f; return o end

local TC=Color3.fromRGB(140,75,255)
local TC_LIGHT=Color3.fromRGB(210,185,255)
local TC_GLOW=Color3.fromRGB(175,95,255)
local W=Color3.new(1,1,1)
local DB=Color3.fromRGB(8,5,14)
local PANEL_GRAY=Color3.fromRGB(12,8,22)
local TAB_OFF=Color3.fromRGB(20,15,32)
local BOX_BG=Color3.fromRGB(24,18,38)
local AMARELO=Color3.fromRGB(255,220,50)
local VERMELHO=Color3.fromRGB(255,80,80)
local VERDE=Color3.fromRGB(80,255,120)
local DOURADO=Color3.fromRGB(255,180,40)
local BTN_BG=Color3.fromRGB(35,28,50)
local CINZA=Color3.fromRGB(180,180,180)

local op=false
local savedMbPos=UDim2.new(0.5,-175,0,50)
local mfTween=nil
local radialMenu=nil
local radialItems={}
local radialStartT=0
local radialAnimando=false
-- K R L L X - V18.40 - BLOCO 2/15
local CONFIG_FILE="krllx_config.txt"
local mostrarNomesAbas=false

pcall(function()
    if isfile and isfile(CONFIG_FILE) then
        local content=readfile(CONFIG_FILE)
        if content=="true" then mostrarNomesAbas=true
        elseif content=="false" then mostrarNomesAbas=false end
    end
end)

local function SalvarConfigNomes(val)
    pcall(function() if writefile then writefile(CONFIG_FILE,tostring(val)) end end)
end

local exName="Mobile"
pcall(function() local e=identifyexecutor(); if type(e)=="string" and e~="" then exName=e end end)

local mapName=game.Name
local gameId=game.PlaceId
if gameId==0 then gameId=game.GameId end

local pcallSuccess,gameInfo=pcall(function() return MarketplaceService:GetProductInfo(gameId) end)
if pcallSuccess and gameInfo and gameInfo.Name and gameInfo.Name~="" then mapName=gameInfo.Name end

local AI="rbxthumb://type=Avatar&id="..lp.UserId.."&w=420&h=420"
local POKE_ID="rbxassetid://130448597748330"
local BANNER_ID="rbxassetid://111845728244483"
local TOP_PANEL_ID="rbxassetid://114859229892990"
local BOT_PANEL_ID="rbxassetid://100138237680155"

local frames=0
local lastTime=os.clock()
-- K R L L X - V18.40 - BLOCO 3/15
local Lang="pt"
local L_UI={
    pt={
        creditos="CREDITOS",principal="PRINCIPAL",esp="ESP",autofarm="AUTO FARM",teleporte="TELEPORTE",config="CONFIG",
        vel="Velocidade",pulo="Pulo",fullbright="Fullbright",antileg="Anti Lag",noclip="Noclip",
        antiJump="ANTI JUMPSCARE",antiJumpDesc="Bloqueia sustos (GUI + rosto 3D + som)",
        espPlayers="ESP Players",espStalker="ESP Stalker",espObjetos="ESP Objetos",
        rayx="Ray-X",rayxDesc="Transparencia das paredes",
        autoFarmItens="Auto Farm Itens",autoFarmItensDesc="Pega itens, larga no elevador, para na meta",
        slotsMax="Slots Maximo",slotsDesc="8 slots (itens grandes = 2 slots)",
        tempo="INFORMACOES",
        desc="Esse Script é um hub pra vários mapas e outros que estão em desenvolvimento, meu Script e da minha equipe estamos fazendo várias updait por semana ou quando o mapa dá uma updait, bem vindo a KRLL X🫂",
        online="Jogadores online",criador="CRIADOR: KRLL X",ajudante1="AJUDANTE: DEVR 777",ajudante2="AJUDANTE: KRHG SCRIPTS",
        fechar_titulo="FECHAR O K R L L X?",sim="SIM",nao="NAO",loading="Carregando...",
        mostrarNomes="COLOCAR NOMES NAS ABAS",mostrarNomesDesc="Mostra os nomes ao lado dos icones"
    },
    -- K R L L X - V18.40 - BLOCO 4/15
    en={
        creditos="CREDITS",principal="MAIN",esp="ESP",autofarm="AUTO FARM",teleporte="TELEPORT",config="CONFIG",
        vel="Speed",pulo="Jump",fullbright="Fullbright",antileg="Anti Lag",noclip="Noclip",
        antiJump="ANTI JUMPSCARE",antiJumpDesc="Blocks scares (GUI + 3D face + sound)",
        espPlayers="ESP Players",espStalker="ESP Stalker",espObjetos="ESP Objects",
        rayx="X-Ray",rayxDesc="Wall transparency",
        autoFarmItens="Auto Farm Items",autoFarmItensDesc="Grabs items, drops, stops at goal",
        slotsMax="Max Slots",slotsDesc="8 slots (big items = 2 slots)",
        tempo="INFORMATION",
        desc="This Script is a hub for multiple maps and others in development, my Script and my team are making several updates per week or when the map updates, welcome to KRLL X🫂",
        online="Players online",criador="CREATOR: KRLL X",ajudante1="HELPER: DEVR 777",ajudante2="HELPER: KRHG SCRIPTS",
        fechar_titulo="CLOSE K R L L X?",sim="YES",nao="NO",loading="Loading...",
        mostrarNomes="SHOW TAB NAMES",mostrarNomesDesc="Shows text names next to icons"
    }
}

local function getT(key) return L_UI[Lang][key] or key end

local tabIcons={
    creditos="rbxassetid://108257502910949",
    principal="rbxassetid://73672364355291",
    esp="rbxassetid://109715023501388",
    autofarm="rbxassetid://112583377525392",
    teleporte="rbxassetid://112583377525392",
    config="rbxassetid://109756843849644"
}
local tabNames={"creditos","principal","esp","autofarm","teleporte","config"}
-- K R L L X - V18.40 - BLOCO 5/15
local ig=C("Frame",{Size=UDim2.fromScale(1,1),BackgroundColor3=Color3.fromRGB(28,10,55),BackgroundTransparency=1,ZIndex=10000},sg)

local function makeEdgeGlow(rot,height,isBottom)
    local f=C("Frame",{Size=UDim2.new(1,0,0,height),Position=isBottom and UDim2.new(0,0,1,0) or UDim2.new(0,0,0,0),AnchorPoint=isBottom and Vector2.new(0,1) or Vector2.new(0,0),BackgroundColor3=W,BackgroundTransparency=1,BorderSizePixel=0,ZIndex=10001},ig)
    local g=Instance.new("UIGradient")
    g.Rotation=rot
    g.Color=ColorSequence.new({ColorSequenceKeypoint.new(0,TC_LIGHT),ColorSequenceKeypoint.new(0.45,TC),ColorSequenceKeypoint.new(1,TC_GLOW)})
    g.Transparency=NumberSequence.new({NumberSequenceKeypoint.new(0,0),NumberSequenceKeypoint.new(0.35,0.45),NumberSequenceKeypoint.new(1,1)})
    g.Parent=f
    local core=C("Frame",{Size=UDim2.new(1,0,0,4),Position=isBottom and UDim2.new(0,0,1,-4) or UDim2.new(0,0,0,0),BackgroundColor3=TC_LIGHT,BackgroundTransparency=0.25,BorderSizePixel=0,ZIndex=10002},f)
    return f,core
end

local auraTop,coreTop=makeEdgeGlow(90,100,false)
local auraBot,coreBot=makeEdgeGlow(270,100,true)

local panelSize=UDim2.fromOffset(350,190)
local topTargetPos=UDim2.new(0.24,0,0.28,0)
local botTargetPos=UDim2.new(0.76,0,0.72,0)

local topPanelImg=C("ImageLabel",{Size=panelSize,Position=UDim2.new(0.24,0,2.5,0),AnchorPoint=Vector2.new(0.5,0.5),BackgroundTransparency=1,Image=TOP_PANEL_ID,ScaleType=Enum.ScaleType.Fit,ZIndex=10001},ig)
local botPanelImg=C("ImageLabel",{Size=panelSize,Position=UDim2.new(0.76,0,2.8,0),AnchorPoint=Vector2.new(0.5,0.5),BackgroundTransparency=1,Image=BOT_PANEL_ID,ScaleType=Enum.ScaleType.Fit,ZIndex=10001},ig)
-- K R L L X - V18.40 - BLOCO 6/15
local lc=C("Frame",{Size=UDim2.fromOffset(450,170),Position=UDim2.new(0.5,0,2.2,0),AnchorPoint=Vector2.new(0.5,0.5),BackgroundTransparency=1,ZIndex=10002},ig)
local tvTitle=C("TextLabel",{Size=UDim2.new(1,0,0,105),BackgroundTransparency=1,Text="KRLL X",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=95,TextXAlignment=Enum.TextXAlignment.Center,ZIndex=10003},lc)
local tvStroke=C("UIStroke",{Color=TC_LIGHT,Thickness=2,Transparency=1},tvTitle)

local splashShine=Instance.new("UIGradient")
splashShine.Color=ColorSequence.new({ColorSequenceKeypoint.new(0,TC),ColorSequenceKeypoint.new(0.42,TC),ColorSequenceKeypoint.new(0.50,W),ColorSequenceKeypoint.new(0.58,TC),ColorSequenceKeypoint.new(1,TC)})
splashShine.Offset=Vector2.new(-1,0); splashShine.Parent=tvTitle

C("TextLabel",{Size=UDim2.new(1,0,0,60),Position=UDim2.new(0,0,0,95),BackgroundTransparency=1,Text="V18.40",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=55,TextXAlignment=Enum.TextXAlignment.Center,ZIndex=10003},lc)

local FLOAT_SIZE=46
local FLOAT_HALF=23

local pokeFloatBtn=C("ImageButton",{Size=UDim2.fromOffset(FLOAT_SIZE,FLOAT_SIZE),Position=UDim2.new(0,12,0.5,-FLOAT_HALF),BackgroundTransparency=1,Image=POKE_ID,ScaleType=Enum.ScaleType.Fit,ImageColor3=W,ZIndex=500,AutoButtonColor=false,Visible=false},sg)

local function FecharMenuRadial()
    if not radialMenu or not radialMenu.Parent then return end
    local rm=radialMenu; radialAnimando=true; radialMenu=nil; radialItems={}
    for _,ch in ipairs(rm:GetChildren()) do
        if ch:IsA("TextButton") then T:Create(ch,TweenInfo.new(0.24,Enum.EasingStyle.Quart,Enum.EasingDirection.In),{Position=UDim2.fromOffset(0,0),Size=UDim2.fromOffset(8,8),BackgroundTransparency=1}):Play() end
    end
    task.delay(0.26,function() radialAnimando=false; if rm and rm.Parent then rm:Destroy() end end)
end
-- K R L L X - V18.40 - BLOCO 7/15 (CORRIGIDO - SEM CONFLITO COM ARMAS)
local scMain=C("ScrollingFrame",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,ZIndex=12,ScrollBarThickness=5,ScrollBarImageColor3=TC,CanvasSize=UDim2.new(0,0,0,380),AutomaticCanvasSize=Enum.AutomaticSize.Y},pages[2])
local velocidadeAtual=13.2; local puloAtual=50
Csl(scMain,"vel",10,13,150,13,function(v) velocidadeAtual=v end)
Csl(scMain,"pulo",65,50,150,50,function(v) puloAtual=v end)

local autoFarmAtivo=false; local slotsMaximo=8; local noclipAtivo=false

-- Heartbeat: velocidade e pulo (NÃO mexe em CFrame)
Conectar(R.Heartbeat,function()
    if not rodando then return end
    local char=lp.Character
    if char then
        local hum=char:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.UseJumpPower=true
            hum.JumpPower=puloAtual
            hum.WalkSpeed=autoFarmAtivo and math.max(velocidadeAtual,25) or velocidadeAtual
        end
    end
end)

-- NOCLIP: usa Stepped (não RenderStepped) e ignora joints
local noclipConn=nil
Conectar(R.Stepped,function()
    if noclipAtivo and lp.Character then
        for _,part in ipairs(lp.Character:GetChildren()) do
            if part:IsA("BasePart") and not part:IsA("Motor6D") then
                pcall(function() part.CanCollide=false end)
            end
        end
    end
end)

local fbOriginal={Brightness=Lighting.Brightness,ClockTime=Lighting.ClockTime,Ambient=Lighting.Ambient,OutdoorAmbient=Lighting.OutdoorAmbient,GlobalShadows=Lighting.GlobalShadows,FogEnd=Lighting.FogEnd}
Ctg(scMain,"fullbright","Ilumina tudo",10,function(v)
    if v then Lighting.Brightness=2; Lighting.ClockTime=14; Lighting.Ambient=Color3.new(1,1,1); Lighting.OutdoorAmbient=Color3.new(1,1,1); Lighting.GlobalShadows=false; Lighting.FogEnd=100000
    else Lighting.Brightness=fbOriginal.Brightness; Lighting.ClockTime=fbOriginal.ClockTime; Lighting.Ambient=fbOriginal.Ambient; Lighting.OutdoorAmbient=fbOriginal.OutdoorAmbient; Lighting.GlobalShadows=fbOriginal.GlobalShadows; Lighting.FogEnd=fbOriginal.FogEnd end
end,false)

local particulasDesativadas={}
Ctg(scMain,"antileg","Remove efeitos para performance",55,function(v)
    if v then
        local function desativar(parent)
            for _,child in ipairs(parent:GetChildren()) do
                if child:IsA("ParticleEmitter") or child:IsA("Sparkles") or child:IsA("Beam") or child:IsA("Trail") or child:IsA("Fire") or child:IsA("Smoke") then
                    if not particulasDesativadas[child] then particulasDesativadas[child]=child.Enabled; child.Enabled=false end
                end
                pcall(function() desativar(child) end)
            end
        end
        desativar(workspace)
    else for part,estado in pairs(particulasDesativadas) do if part and part.Parent then part.Enabled=estado end end; particulasDesativadas={} end
end,false)

Ctg(scMain,"noclip","Atravessa paredes (salva colisão)",100,function(v)
    noclipAtivo=v
    if not v then
        local char=lp.Character
        if char then
            for _,part in ipairs(char:GetChildren()) do
                if part:IsA("BasePart") then
                    pcall(function() part.CanCollide=true end)
                end
            end
        end
    end
end,false)
-- K R L L X - V18.40 - BLOCO 8/15
task.spawn(function()
    while rodando do
        if radialMenu and radialMenu.Parent then
            radialMenu.Position=UDim2.new(pokeFloatBtn.Position.X.Scale,pokeFloatBtn.Position.X.Offset+FLOAT_HALF,pokeFloatBtn.Position.Y.Scale,pokeFloatBtn.Position.Y.Offset+FLOAT_HALF)
            if not radialAnimando then
                local elapsed=os.clock()-radialStartT
                for _,item in ipairs(radialItems) do
                    if item.aberto and item.obj and item.obj.Parent then
                        local offY=math.sin(elapsed*2.8+item.phase)*3.5
                        item.obj.Position=UDim2.fromOffset(item.baseX,item.baseY+offY)
                    end
                end
            end
        end
        task.wait(0.016)
    end
end)

local pokeBtnDrag,pokeBtnStart,pokeBtnOrig,pokeBtnMoved=false,nil,nil,false
local pokeHoldToken=0; local pokeHoldDisparado=false

Conectar(pokeFloatBtn.InputBegan,function(i)
    if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
        pokeBtnDrag=true; pokeBtnMoved=false; pokeHoldDisparado=false
        pokeBtnStart=i.Position; pokeBtnOrig=pokeFloatBtn.Position
        T:Create(pokeFloatBtn,TweenInfo.new(0.1,Enum.EasingStyle.Sine),{Size=UDim2.fromOffset(FLOAT_SIZE-6,FLOAT_SIZE-6),ImageColor3=TC_LIGHT}):Play()
        pokeHoldToken=pokeHoldToken+1; local myToken=pokeHoldToken
        task.delay(0.35,function()
            if pokeBtnDrag and not pokeBtnMoved and not pokeHoldDisparado and myToken==pokeHoldToken and not op then
                pokeHoldDisparado=true; AbrirMenuRadial()
            end
        end)
    end
end)

Conectar(U.InputChanged,function(i)
    if pokeBtnDrag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
        local delta=i.Position-pokeBtnStart
        if delta.Magnitude>6 then pokeBtnMoved=true end
        if pokeBtnMoved then
            local cam=workspace.CurrentCamera; if not cam then return end
            local vps=cam.ViewportSize; local scaleX,scaleY=pokeBtnOrig.X.Scale,pokeBtnOrig.Y.Scale
            local absX=(vps.X*scaleX)+pokeBtnOrig.X.Offset+delta.X; local absY=(vps.Y*scaleY)+pokeBtnOrig.Y.Offset+delta.Y
            absX=math.clamp(absX,0,math.max(0,vps.X-FLOAT_SIZE)); absY=math.clamp(absY,0,math.max(0,vps.Y-FLOAT_SIZE))
            pokeFloatBtn.Position=UDim2.new(scaleX,absX-(vps.X*scaleX),scaleY,absY-(vps.Y*scaleY))
        end
    end
end)

Conectar(U.InputEnded,function(i)
    if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
        if pokeBtnDrag then
            pokeBtnDrag=false
            T:Create(pokeFloatBtn,TweenInfo.new(0.22,Enum.EasingStyle.Back,Enum.EasingDirection.Out),{Size=UDim2.fromOffset(FLOAT_SIZE,FLOAT_SIZE),ImageColor3=W}):Play()
            if not pokeBtnMoved and not pokeHoldDisparado then
                FecharMenuRadial()
                if _G_KrllxTogglePainel then _G_KrllxTogglePainel() end
            end
        end
    end
end)
-- K R L L X - V18.40 - BLOCO 9/15
local fpsBox=C("Frame",{Size=UDim2.fromOffset(115,50),Position=UDim2.new(1,-130,0,10),BackgroundColor3=DB,BackgroundTransparency=0.22,ZIndex=10000},sg)
C("UICorner",{CornerRadius=UDim.new(0,10)},fpsBox); C("UIStroke",{Color=TC,Thickness=1,Transparency=0.65},fpsBox)
local fpsLabel=C("TextLabel",{Size=UDim2.new(1,-10,1,0),Position=UDim2.fromOffset(10,0),BackgroundTransparency=1,Text="FPS: --\nPLAYERS: --",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=10001},fpsBox)
local fpsDrag,fpsStart,fpsOrig=false,nil,nil

Conectar(fpsBox.InputBegan,function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then fpsDrag=true; fpsStart=i.Position; fpsOrig=fpsBox.Position end end)
Conectar(U.InputChanged,function(i)
    if fpsDrag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
        local delta=i.Position-fpsStart; local cam=workspace.CurrentCamera; if not cam then return end
        local vps=cam.ViewportSize; local scaleX,scaleY=fpsOrig.X.Scale,fpsOrig.Y.Scale
        local absX=(vps.X*scaleX)+fpsOrig.X.Offset+delta.X; local absY=(vps.Y*scaleY)+fpsOrig.Y.Offset+delta.Y
        local sizeX,sizeY=fpsBox.AbsoluteSize.X,fpsBox.AbsoluteSize.Y
        if vps.X>sizeX then absX=math.clamp(absX,0,vps.X-sizeX) else absX=0 end
        if vps.Y>sizeY then absY=math.clamp(absY,0,vps.Y-sizeY) else absY=0 end
        fpsBox.Position=UDim2.new(scaleX,absX-(vps.X*scaleX),scaleY,absY-(vps.Y*scaleY))
    end
end)
Conectar(U.InputEnded,function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then fpsDrag=false end end)

Conectar(R.RenderStepped,function()
    if not rodando then return end; frames=frames+1
    if os.clock()-lastTime>=1 then fpsLabel.Text="FPS: "..frames.."\nPLAYERS: "..#P:GetPlayers(); frames=0; lastTime=os.clock() end
end)

local mb=C("Frame",{Size=UDim2.fromOffset(350,16),Position=savedMbPos,BackgroundColor3=DB,BackgroundTransparency=0.35,Visible=false,ZIndex=999,ClipsDescendants=true},sg)
C("UICorner",{CornerRadius=UDim.new(0,8)},mb)

local shine=C("Frame",{Size=UDim2.new(0,80,1,0),Position=UDim2.new(-1,0,0,0),BackgroundColor3=TC_LIGHT,BackgroundTransparency=0.35,ZIndex=998},mb)
local shGrad=Instance.new("UIGradient")
shGrad.Transparency=NumberSequence.new({NumberSequenceKeypoint.new(0,1),NumberSequenceKeypoint.new(0.5,0),NumberSequenceKeypoint.new(1,1)})
shGrad.Parent=shine
task.spawn(function() while rodando and mb.Parent do shine.Position=UDim2.new(-0.5,0,0,0); local tw=T:Create(shine,TweenInfo.new(1.8,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut),{Position=UDim2.new(1.2,0,0,0)}); tw:Play(); tw.Completed:Wait(); task.wait(0.6) end end)

C("TextLabel",{Size=UDim2.fromOffset(50,16),Position=UDim2.fromOffset(15,0),BackgroundTransparency=1,Text="V18.40",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=10,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=1000},mb)

local mbl=C("TextLabel",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,Text="K R L L X",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=12,ZIndex=1000},mb)
local mblGrad=Instance.new("UIGradient")
mblGrad.Color=ColorSequence.new({ColorSequenceKeypoint.new(0,TC),ColorSequenceKeypoint.new(0.40,TC),ColorSequenceKeypoint.new(0.50,W),ColorSequenceKeypoint.new(0.60,TC),ColorSequenceKeypoint.new(1,TC)})
mblGrad.Offset=Vector2.new(-1,0); mblGrad.Parent=mbl
task.spawn(function() while rodando and mbl.Parent do mblGrad.Offset=Vector2.new(-1,0); local tw=T:Create(mblGrad,TweenInfo.new(1.5,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut),{Offset=Vector2.new(1,0)}); tw:Play(); tw.Completed:Wait(); task.wait(0.3) end end)

local mp=C("TextButton",{Size=UDim2.fromOffset(40,16),Position=UDim2.new(1,-45,0,0),BackgroundTransparency=1,Text="≡",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=16,TextXAlignment=Enum.TextXAlignment.Center,TextYAlignment=Enum.TextYAlignment.Center,ZIndex=1001},mb)
-- K R L L X - V18.40 - BLOCO 10/15
local mf=C("Frame",{Size=UDim2.fromOffset(520,320),Position=UDim2.new(.5,-260,.5,-160),BackgroundColor3=PANEL_GRAY,BackgroundTransparency=0.08,Visible=false,ClipsDescendants=false,ZIndex=10},sg)
C("UICorner",{CornerRadius=UDim.new(0,20)},mf)
local mfScale=Instance.new("UIScale"); mfScale.Scale=1; mfScale.Parent=mf
local estadoTela=1; local escalaAtual=1
local tb=C("Frame",{Size=UDim2.new(1,0,0,60),BackgroundTransparency=1,ZIndex=11},mf)

local topHandleHit=C("TextButton",{Size=UDim2.fromOffset(180,22),Position=UDim2.new(0.5,0,0,0),AnchorPoint=Vector2.new(0.5,0),BackgroundTransparency=1,Text="",AutoButtonColor=false,ZIndex=21},tb)
local topHandle=C("Frame",{Size=UDim2.fromOffset(140,5),Position=UDim2.new(0.5,0,0,9),AnchorPoint=Vector2.new(0.5,0.5),BackgroundColor3=W,BackgroundTransparency=0.2,BorderSizePixel=0,ZIndex=22},topHandleHit)
C("UICorner",{CornerRadius=UDim.new(1,0)},topHandle)

local topHandlePressionado=false
local function AtivarHandleVisual()
    if topHandlePressionado or not topHandle or not topHandle.Parent then return end
    topHandlePressionado=true
    T:Create(topHandle,TweenInfo.new(0.18,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Size=UDim2.fromOffset(162,8),BackgroundTransparency=0,BackgroundColor3=TC_LIGHT}):Play()
end
local function SoltarHandleVisual()
    if not topHandlePressionado then return end
    topHandlePressionado=false
    if topHandle and topHandle.Parent then T:Create(topHandle,TweenInfo.new(0.25,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Size=UDim2.fromOffset(140,5),BackgroundTransparency=0.2,BackgroundColor3=W}):Play() end
end

local dr,ds2,dp=false,nil,nil
local swayX,swayY=0,0; local dragVelX=0

Conectar(topHandleHit.InputBegan,function(i)
    if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
        AtivarHandleVisual(); dr=true; ds2=i.Position; dp=Vector2.new(mf.Position.X.Offset,mf.Position.Y.Offset)
        if mfTween then pcall(function() mfTween:Cancel() end); mfTween=nil end
    end
end)
Conectar(U.InputChanged,function(i)
    if dr and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
        local cam=workspace.CurrentCamera; if not cam then return end
        local vps=cam.ViewportSize; local deltaX=i.Position.X-ds2.X; local deltaY=i.Position.Y-ds2.Y
        dragVelX=dragVelX*0.7+deltaX*0.3
        local newX=dp.X+deltaX; local newY=dp.Y+deltaY
        local w=520*mfScale.Scale; local h=320*mfScale.Scale
        newX=math.clamp(newX,0,math.max(0,vps.X-w)); newY=math.clamp(newY,0,math.max(0,vps.Y-h))
        mf.Position=UDim2.fromOffset(newX,newY)
    end
end)
Conectar(U.InputEnded,function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then if dr then dr=false end; SoltarHandleVisual() end end)

local pokeDropVal=Instance.new("NumberValue"); pokeDropVal.Value=0
local brandDropVal=Instance.new("NumberValue"); brandDropVal.Value=0
local POKE_BTN_SIZE=28

local panelPokeGlow=C("ImageLabel",{Size=UDim2.fromOffset(POKE_BTN_SIZE,POKE_BTN_SIZE),Position=UDim2.fromOffset(16,16),BackgroundTransparency=1,Image=POKE_ID,ImageColor3=TC_GLOW,ImageTransparency=1,ScaleType=Enum.ScaleType.Fit,ZIndex=11},tb)
local panelPoke=C("ImageButton",{Size=UDim2.fromOffset(POKE_BTN_SIZE,POKE_BTN_SIZE),Position=UDim2.fromOffset(16,16),BackgroundTransparency=1,Image=POKE_ID,ImageColor3=W,ScaleType=Enum.ScaleType.Fit,AutoButtonColor=false,ZIndex=12},tb)

task.spawn(function()
    local baseX,baseY=16,16; local amplitude=2.0; local speed=2.0; local startT=os.clock()
    Conectar(R.RenderStepped,function()
        if not rodando or not panelPoke or not panelPoke.Parent then return end
        local offsetY=math.sin((os.clock()-startT)*speed)*amplitude
        local pos=UDim2.fromOffset(baseX+swayX*0.2,baseY+offsetY+pokeDropVal.Value)
        panelPoke.Position=pos
        if panelPokeGlow and panelPokeGlow.Parent then panelPokeGlow.Position=pos end
    end)
end)
-- K R L L X - V18.40 - BLOCO 11/15
local brandOrigPos=UDim2.fromOffset(50,14)
local brandBox=C("Frame",{Size=UDim2.fromOffset(150,30),Position=brandOrigPos,BackgroundTransparency=1,ZIndex=12},tb)
local brandKrll=C("TextLabel",{Size=UDim2.fromOffset(120,30),Position=UDim2.fromOffset(-75,0),BackgroundTransparency=1,Text="KRLL ",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=24,TextXAlignment=Enum.TextXAlignment.Left,TextTransparency=1,ZIndex=11},brandBox)
local brandShineKrll=Instance.new("UIGradient")
brandShineKrll.Color=ColorSequence.new({ColorSequenceKeypoint.new(0,TC),ColorSequenceKeypoint.new(0.38,TC),ColorSequenceKeypoint.new(0.50,W),ColorSequenceKeypoint.new(0.62,TC),ColorSequenceKeypoint.new(1,TC)})
brandShineKrll.Offset=Vector2.new(-1,0); brandShineKrll.Parent=brandKrll

local brandX=C("TextLabel",{Size=UDim2.fromOffset(30,30),Position=UDim2.fromOffset(0,0),BackgroundTransparency=1,Text="X",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=24,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},brandBox)
local brandShineX=Instance.new("UIGradient")
brandShineX.Color=ColorSequence.new({ColorSequenceKeypoint.new(0,W),ColorSequenceKeypoint.new(0.40,TC_LIGHT),ColorSequenceKeypoint.new(0.50,W),ColorSequenceKeypoint.new(0.60,TC_LIGHT),ColorSequenceKeypoint.new(1,W)})
brandShineX.Offset=Vector2.new(-1,0); brandShineX.Parent=brandX

local brandLoopAtivo=false
task.spawn(function()
    while rodando and brandBox.Parent do
        if brandLoopAtivo then
            brandShineKrll.Offset=Vector2.new(-1,0); brandShineX.Offset=Vector2.new(-1,0)
            local tw1=T:Create(brandShineKrll,TweenInfo.new(1.4,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut),{Offset=Vector2.new(1,0)})
            local tw2=T:Create(brandShineX,TweenInfo.new(1.4,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut),{Offset=Vector2.new(1,0)})
            tw1:Play(); tw2:Play(); task.wait(1.5)
        else task.wait(0.15) end
    end
end)
task.spawn(function()
    while rodando and brandBox.Parent do
        brandBox.Position=UDim2.fromOffset(brandOrigPos.X.Offset+swayX*0.35,brandOrigPos.Y.Offset+brandDropVal.Value)
        task.wait(0.016)
    end
end)

local primeiraAberturaPainel=true
local mBtn=C("TextButton",{Size=UDim2.fromOffset(40,40),Position=UDim2.new(1,-125,0,10),BackgroundTransparency=1,Text="-",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=30,ZIndex=12},tb)
local maxBtn=C("TextButton",{Size=UDim2.fromOffset(36,36),Position=UDim2.new(1,-85,0,12),BackgroundTransparency=1,Text="",AutoButtonColor=false,ZIndex=12},tb)
local maxSquare=C("Frame",{Size=UDim2.fromOffset(17,17),Position=UDim2.new(0.5,0,0.5,0),AnchorPoint=Vector2.new(0.5,0.5),BackgroundTransparency=1,BorderSizePixel=0,ZIndex=13},maxBtn)
C("UICorner",{CornerRadius=UDim.new(0,3)},maxSquare); C("UIStroke",{Color=W,Thickness=2.5},maxSquare)
local cBtn=C("TextButton",{Size=UDim2.fromOffset(40,40),Position=UDim2.new(1,-40,0,10),BackgroundTransparency=1,Text="X",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=26,ZIndex=12},tb)

local sbWInicial=mostrarNomesAbas and 140 or 70
local sb=C("Frame",{Size=UDim2.new(0,sbWInicial,1,-80),Position=UDim2.fromOffset(15,68),BackgroundColor3=DB,BackgroundTransparency=0.2,ClipsDescendants=true,ZIndex=11},mf)
C("UICorner",{CornerRadius=UDim.new(0,16)},sb)
local tabsLayer=C("Frame",{Size=UDim2.fromScale(1,1),Position=UDim2.fromOffset(0,0),BackgroundTransparency=1,ZIndex=12},sb)

task.spawn(function()
    while rodando do
        local dt=task.wait(); local targetSway=0
        if dr then targetSway=math.clamp(-dragVelX*0.03,-5,5) end
        swayX=swayX+(targetSway-swayX)*math.clamp(dt*10,0,1)
        if tb and tb.Parent then tb.Position=UDim2.fromOffset(swayX*0.5,0) end
        if tabsLayer and tabsLayer.Parent then tabsLayer.Position=UDim2.fromOffset(swayX,0) end
    end
end)
-- K R L L X - V18.40 - BLOCO 12/15
local divXInicial=mostrarNomesAbas and 161 or 91
local caXInicial=mostrarNomesAbas and 168 or 98
local caOffsetLargura=-(caXInicial+15)

local divHolder=C("Frame",{Size=UDim2.new(0,6,1,-80),Position=UDim2.fromOffset(divXInicial,68),BackgroundTransparency=1,ZIndex=12},mf)
C("Frame",{Size=UDim2.new(0,4,1,0),Position=UDim2.new(0,1,0,0),BackgroundColor3=Color3.new(0,0,0),BorderSizePixel=0,ZIndex=12},divHolder)
local divBtn=C("TextButton",{Size=UDim2.new(0,14,1,0),Position=UDim2.new(0,-4,0,0),BackgroundTransparency=1,Text="",AutoButtonColor=false,ZIndex=16},divHolder)
local divWhite=C("Frame",{Size=UDim2.new(0,4,1,-12),Position=UDim2.new(0,1,0,6),BackgroundColor3=W,BackgroundTransparency=0.1,BorderSizePixel=0,ZIndex=13},divHolder)
C("UICorner",{CornerRadius=UDim.new(1,0)},divWhite)

local divWiggleBusy=false
Conectar(divBtn.MouseButton1Click,function()
    if divWiggleBusy or not divWhite or not divWhite.Parent then return end
    divWiggleBusy=true; local origPos=divWhite.Position
    T:Create(divWhite,TweenInfo.new(0.12,Enum.EasingStyle.Sine),{BackgroundTransparency=0,BackgroundColor3=TC_LIGHT,Position=UDim2.new(0,2.5,0,6)}):Play()
    task.delay(0.14,function() if divWhite and divWhite.Parent then T:Create(divWhite,TweenInfo.new(0.14,Enum.EasingStyle.Sine),{Position=UDim2.new(0,0.2,0,6)}):Play() end end)
    task.delay(0.28,function() if divWhite and divWhite.Parent then T:Create(divWhite,TweenInfo.new(0.22,Enum.EasingStyle.Sine),{Position=origPos}):Play() end end)
    task.delay(1.6,function() if divWhite and divWhite.Parent then T:Create(divWhite,TweenInfo.new(0.5,Enum.EasingStyle.Sine),{BackgroundTransparency=0.1,BackgroundColor3=W}):Play() end; divWiggleBusy=false end)
end)

local ca=C("Frame",{Size=UDim2.new(1,caOffsetLargura,1,-80),Position=UDim2.fromOffset(caXInicial,68),BackgroundColor3=Color3.fromRGB(6,4,12),BackgroundTransparency=0.25,ClipsDescendants=true,ZIndex=11},mf)
C("UICorner",{CornerRadius=UDim.new(0,16)},ca)

local tabs={}; local tabIconObjs={}; local tabTextObjs={}; local tabOrigPos={}; local abaAtual=1
local tabIndicator=C("Frame",{Size=UDim2.new(0,3,0,24),Position=UDim2.new(1,-5,0,14),BackgroundColor3=W,BorderSizePixel=0,ZIndex=15},tabsLayer)
C("UICorner",{CornerRadius=UDim.new(1,0)},tabIndicator)

for i,key in ipairs(tabNames) do
    local isActive=(i==1); local targetY=10+(i-1)*38; tabOrigPos[i]=UDim2.fromOffset(10,targetY)
    local btn=C("TextButton",{Size=UDim2.new(1,-20,0,32),Position=tabOrigPos[i],BackgroundColor3=isActive and TC or TAB_OFF,Text="",ZIndex=13},tabsLayer)
    C("UICorner",{CornerRadius=UDim.new(0,8)},btn)
    if tabIcons[key] then
        local sz=isActive and 28 or 20
        local posIcon=mostrarNomesAbas and UDim2.fromOffset(18,16) or UDim2.new(0.5,0,0.5,0)
        tabIconObjs[i]=C("ImageLabel",{Size=UDim2.fromOffset(sz,sz),Position=posIcon,AnchorPoint=Vector2.new(0.5,0.5),BackgroundTransparency=1,Image=tabIcons[key],ImageColor3=W,ScaleType=Enum.ScaleType.Fit,ZIndex=14},btn)
    end
    local txt=C("TextLabel",{Size=UDim2.new(1,-40,1,0),Position=UDim2.fromOffset(36,0),BackgroundTransparency=1,Text=getT(key),TextColor3=isActive and DB or W,Font=Enum.Font.GothamBlack,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,TextTransparency=mostrarNomesAbas and 0 or 1,Visible=mostrarNomesAbas,ZIndex=14},btn)
    tabTextObjs[i]=txt; tabs[i]=btn
end

local nomeAnimGen=0
local function AplicarNomesAbas(ativar)
    mostrarNomesAbas=ativar; SalvarConfigNomes(ativar); nomeAnimGen=nomeAnimGen+1; local gen=nomeAnimGen
    if ativar then
        local targetSbW=140; local targetDivX=161; local targetCaX=168; local targetCaOff=-(targetCaX+15)
        T:Create(sb,TweenInfo.new(0.45,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Size=UDim2.new(0,targetSbW,1,-80)}):Play()
        T:Create(divHolder,TweenInfo.new(0.45,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Position=UDim2.fromOffset(targetDivX,68)}):Play()
        T:Create(ca,TweenInfo.new(0.45,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Position=UDim2.fromOffset(targetCaX,68),Size=UDim2.new(1,targetCaOff,1,-80)}):Play()
        for i=1,#tabNames do local icon=tabIconObjs[i]; if icon then T:Create(icon,TweenInfo.new(0.45,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Position=UDim2.fromOffset(18,16)}):Play() end end
        task.delay(0.46,function()
            if gen~=nomeAnimGen then return end
            for i=1,#tabNames do local txt=tabTextObjs[i]; if txt and txt.Parent then txt.Visible=true; txt.Position=UDim2.fromOffset(36,-12); txt.TextTransparency=1; T:Create(txt,TweenInfo.new(0.42,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Position=UDim2.fromOffset(36,0),TextTransparency=0}):Play() end end
        end)
    else
        for i=1,#tabNames do local txt=tabTextObjs[i]; if txt and txt.Parent then T:Create(txt,TweenInfo.new(0.28,Enum.EasingStyle.Sine,Enum.EasingDirection.In),{Position=UDim2.fromOffset(36,-12),TextTransparency=1}):Play() end end
        task.delay(0.30,function()
            if gen~=nomeAnimGen then return end
            for i=1,#tabNames do local txt=tabTextObjs[i]; if txt and txt.Parent then txt.Visible=false; txt.Position=UDim2.fromOffset(36,0) end end
            local targetSbW=70; local targetDivX=91; local targetCaX=98; local targetCaOff=-(targetCaX+15)
            T:Create(sb,TweenInfo.new(0.45,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Size=UDim2.new(0,targetSbW,1,-80)}):Play()
            T:Create(divHolder,TweenInfo.new(0.45,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Position=UDim2.fromOffset(targetDivX,68)}):Play()
            T:Create(ca,TweenInfo.new(0.45,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Position=UDim2.fromOffset(targetCaX,68),Size=UDim2.new(1,targetCaOff,1,-80)}):Play()
            for i=1,#tabNames do local icon=tabIconObjs[i]; if icon then T:Create(icon,TweenInfo.new(0.45,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Position=UDim2.new(0.5,0,0.5,0)}):Play() end end
        end)
    end
end

local pages={}
for i=1,6 do pages[i]=C("Frame",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Visible=(i==1),ZIndex=12},ca) end

local function ChangeTab(index)
    abaAtual=index; local targetY=14+(index-1)*38
    T:Create(tabIndicator,TweenInfo.new(0.38,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Position=UDim2.new(1,-5,0,targetY)}):Play()
    for i,btn in ipairs(tabs) do
        local active=(i==index)
        T:Create(btn,TweenInfo.new(0.3,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{BackgroundColor3=active and TC or TAB_OFF}):Play()
        local txt=tabTextObjs[i]; if txt and txt.Parent then T:Create(txt,TweenInfo.new(0.3,Enum.EasingStyle.Sine),{TextColor3=active and DB or W}):Play() end
        if tabIconObjs[i] then local sz=active and 28 or 20; T:Create(tabIconObjs[i],TweenInfo.new(0.4,Enum.EasingStyle.Back,Enum.EasingDirection.Out),{Size=UDim2.fromOffset(sz,sz)}):Play() end
        pages[i].Visible=active
    end
end
for i,btn in ipairs(tabs) do Conectar(btn.MouseButton1Click,function() ChangeTab(i) end) end
-- K R L L X - V18.40 - BLOCO 13/15
local aS=nil
Conectar(U.InputChanged,function(i) if aS and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local sx=math.clamp((i.Position.X-aS.b.AbsolutePosition.X)/aS.b.AbsoluteSize.X,0,1); aS.f.Size=UDim2.new(sx,0,1,0); local v=math.floor(aS.m+(aS.x-aS.m)*sx); aS.l.Text=aS.t..": "..v; aS.c(v) end end)
Conectar(U.InputEnded,function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then aS=nil end end)

local function Ctg(p,tKey,dKey,y,cb,defOn)
    local f=C("Frame",{Size=UDim2.new(1,-10,0,48),Position=UDim2.fromOffset(5,y),BackgroundTransparency=1,ZIndex=12},p)
    C("TextLabel",{Size=UDim2.new(1,-65,0,18),Position=UDim2.fromOffset(0,2),BackgroundTransparency=1,Text=getT(tKey),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=11,TextXAlignment=Enum.TextXAlignment.Left,TextTruncate=Enum.TextTruncate.AtEnd,ZIndex=12},f)
    C("TextLabel",{Size=UDim2.new(1,-65,0,24),Position=UDim2.fromOffset(0,20),BackgroundTransparency=1,Text=getT(dKey),TextColor3=Color3.fromRGB(150,150,150),Font=Enum.Font.GothamMedium,TextSize=9,TextWrapped=true,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},f)
    local s=C("TextButton",{Size=UDim2.fromOffset(40,20),Position=UDim2.new(1,-45,0.5,-10),BackgroundColor3=Color3.fromRGB(35,28,50),Text="",ZIndex=13},f); C("UICorner",{CornerRadius=UDim.new(1,0)},s)
    local c=C("Frame",{Size=UDim2.fromOffset(16,16),Position=UDim2.new(0,2,0.5,-8),BackgroundColor3=W,ZIndex=14},s); C("UICorner",{CornerRadius=UDim.new(1,0)},c)
    local o=defOn or false; if o then s.BackgroundColor3=TC; c.Position=UDim2.new(1,-18,0.5,-8) end
    cb(o)
    Conectar(s.MouseButton1Click,function()
        o=not o
        T:Create(s,TweenInfo.new(.25,Enum.EasingStyle.Sine),{BackgroundColor3=o and TC or Color3.fromRGB(35,28,50)}):Play()
        T:Create(c,TweenInfo.new(.25,Enum.EasingStyle.Sine),{Position=o and UDim2.new(1,-18,0.5,-8) or UDim2.new(0,2,0.5,-8)}):Play()
        cb(o)
    end)
end

local function Csl(p,tKey,y,mn,mx,df,cb)
    local f=C("Frame",{Size=UDim2.new(1,-10,0,50),Position=UDim2.fromOffset(5,y),BackgroundTransparency=1,ZIndex=12},p)
    local l=C("TextLabel",{Size=UDim2.new(1,0,0,15),BackgroundTransparency=1,Text=getT(tKey)..": "..df,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=11,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},f)
    local b=C("Frame",{Size=UDim2.new(1,0,0,12),Position=UDim2.fromOffset(0,25),BackgroundColor3=Color3.fromRGB(35,28,50),ZIndex=13},f); C("UICorner",{CornerRadius=UDim.new(1,0)},b)
    local fl=C("Frame",{Size=UDim2.new((df-mn)/(mx-mn),0,1,0),BackgroundColor3=TC,ZIndex=14},b); C("UICorner",{CornerRadius=UDim.new(1,0)},fl)
    Conectar(b.InputBegan,function(i)
        if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
            aS={b=b,f=fl,l=l,m=mn,x=mx,t=getT(tKey),c=cb,key=tKey}
            local sx=math.clamp((i.Position.X-b.AbsolutePosition.X)/b.AbsoluteSize.X,0,1)
            fl.Size=UDim2.new(sx,0,1,0); local v=math.floor(mn+(mx-mn)*sx); l.Text=getT(tKey)..": "..v; cb(v)
        end
    end)
end

local p0=C("ScrollingFrame",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,ZIndex=12,ScrollBarThickness=5,ScrollBarImageColor3=TC,ScrollBarImageTransparency=0.15,CanvasSize=UDim2.new(0,0,0,520),AutomaticCanvasSize=Enum.AutomaticSize.Y,ScrollingDirection=Enum.ScrollingDirection.Y},pages[1])
local bannerBox=C("Frame",{Size=UDim2.new(1,-20,0,68),Position=UDim2.fromOffset(10,10),BackgroundColor3=Color3.fromRGB(10,6,20),ClipsDescendants=true,ZIndex=13},p0)
C("UICorner",{CornerRadius=UDim.new(0,10)},bannerBox); C("UIStroke",{Color=TC,Thickness=1,Transparency=0.45},bannerBox)
C("ImageLabel",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,Image=BANNER_ID,ScaleType=Enum.ScaleType.Crop,ZIndex=14},bannerBox)
local bannerShade=C("Frame",{Size=UDim2.fromScale(1,1),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=0.82,BorderSizePixel=0,ZIndex=15},bannerBox)
C("UICorner",{CornerRadius=UDim.new(0,10)},bannerShade)
local avBox=C("Frame",{Size=UDim2.fromOffset(78,78),Position=UDim2.fromOffset(10,88),BackgroundColor3=W,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},avBox)
C("ImageLabel",{Size=UDim2.new(1,-4,1,-4),Position=UDim2.fromOffset(2,2),BackgroundTransparency=1,Image=AI,ZIndex=14},avBox)
local crdBox=C("Frame",{Size=UDim2.new(1,-104,0,78),Position=UDim2.fromOffset(96,88),BackgroundColor3=BOX_BG,BackgroundTransparency=0.1,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},crdBox)
C("TextLabel",{Size=UDim2.new(1,0,0,16),Position=UDim2.fromOffset(0,6),BackgroundTransparency=1,Text=getT("creditos"),TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=12,ZIndex=14},crdBox)
C("TextLabel",{Size=UDim2.new(1,0,0,14),Position=UDim2.fromOffset(0,24),BackgroundTransparency=1,Text=getT("criador"),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,ZIndex=14},crdBox)
C("TextLabel",{Size=UDim2.new(1,0,0,14),Position=UDim2.fromOffset(0,40),BackgroundTransparency=1,Text=getT("ajudante1"),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,ZIndex=14},crdBox)
C("TextLabel",{Size=UDim2.new(1,0,0,14),Position=UDim2.fromOffset(0,56),BackgroundTransparency=1,Text=getT("ajudante2"),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=10,ZIndex=14},crdBox)
C("Frame",{Size=UDim2.new(1,-20,0,1.5),Position=UDim2.new(0.5,0,1,-3),AnchorPoint=Vector2.new(0.5,0),BackgroundColor3=W,BorderSizePixel=0,ZIndex=15},crdBox)
-- K R L L X - V18.40 - BLOCO 14/15
local mapContainer=C("Frame",{Size=UDim2.new(1,-20,0,170),Position=UDim2.fromOffset(10,176),BackgroundColor3=BOX_BG,BackgroundTransparency=0.1,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},mapContainer)
local mapPhotoBox=C("Frame",{Size=UDim2.new(1,-16,0,112),Position=UDim2.fromOffset(8,8),BackgroundTransparency=1,ClipsDescendants=true,ZIndex=14},mapContainer); C("UICorner",{CornerRadius=UDim.new(0,8)},mapPhotoBox)
local loadingTxt=C("TextLabel",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Text=getT("loading"),TextColor3=Color3.fromRGB(150,150,150),Font=Enum.Font.GothamBold,TextSize=11,ZIndex=14},mapPhotoBox)
local mapImg=C("ImageLabel",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,ScaleType=Enum.ScaleType.Crop,ZIndex=15},mapPhotoBox)
task.spawn(function()
    if pcallSuccess and gameInfo and gameInfo.IconImageAssetId and gameInfo.IconImageAssetId~=0 then mapImg.Image="rbxthumb://type=Asset&id="..gameInfo.IconImageAssetId.."&w=420&h=420" else mapImg.Image="rbxthumb://type=GameIcon&id="..gameId.."&w=420&h=420" end
    task.wait(1); if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end
end)
task.delay(4,function() if loadingTxt and loadingTxt.Parent then loadingTxt:Destroy() end end)
C("TextLabel",{Size=UDim2.new(1,-16,0,18),Position=UDim2.fromOffset(8,124),BackgroundTransparency=1,Text=mapName,TextColor3=W,Font=Enum.Font.GothamBold,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,TextTruncate=Enum.TextTruncate.AtEnd,ZIndex=14},mapContainer)
C("TextLabel",{Size=UDim2.new(1,-16,0,14),Position=UDim2.fromOffset(8,146),BackgroundTransparency=1,Text=#P:GetPlayers().." "..getT("online"),TextColor3=TC,Font=Enum.Font.GothamMedium,TextSize=10,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=14},mapContainer)
local tmpBox=C("Frame",{Size=UDim2.new(1,-20,0,115),Position=UDim2.fromOffset(10,356),BackgroundColor3=BOX_BG,BackgroundTransparency=0.1,ZIndex=13},p0); C("UICorner",{CornerRadius=UDim.new(0,10)},tmpBox)
C("TextLabel",{Size=UDim2.new(1,0,0,18),Position=UDim2.fromOffset(0,8),BackgroundTransparency=1,Text=getT("tempo"),TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=11,ZIndex=14},tmpBox)
C("TextLabel",{Size=UDim2.new(1,-16,0,82),Position=UDim2.fromOffset(8,28),BackgroundTransparency=1,Text=getT("desc"),TextColor3=W,Font=Enum.Font.GothamBold,TextSize=9,TextWrapped=true,TextXAlignment=Enum.TextXAlignment.Left,TextYAlignment=Enum.TextYAlignment.Top,ZIndex=14},tmpBox)
C("Frame",{Size=UDim2.new(1,-20,0,30),Position=UDim2.fromOffset(10,481),BackgroundTransparency=1,ZIndex=12},p0)

local scMain=C("ScrollingFrame",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,ZIndex=12,ScrollBarThickness=5,ScrollBarImageColor3=TC,CanvasSize=UDim2.new(0,0,0,380),AutomaticCanvasSize=Enum.AutomaticSize.Y},pages[2])
local velocidadeAtual=13.2; local puloAtual=50
Csl(scMain,"vel",10,13,150,13,function(v) velocidadeAtual=v end)
Csl(scMain,"pulo",65,50,150,50,function(v) puloAtual=v end)

local autoFarmAtivo=false; local slotsMaximo=8; local noclipAtivo=false

Conectar(R.Heartbeat,function()
    if not rodando then return end
    local char=lp.Character
    if char then local hum=char:FindFirstChildOfClass("Humanoid"); if hum then hum.UseJumpPower=true; hum.JumpPower=puloAtual; hum.WalkSpeed=autoFarmAtivo and math.max(velocidadeAtual,25) or velocidadeAtual end end
end)

Conectar(R.RenderStepped,function(dt)
    if not rodando or velocidadeAtual<=14 then return end
    local char=lp.Character
    if char then
        local root=char:FindFirstChild("HumanoidRootPart"); local hum=char:FindFirstChildOfClass("Humanoid")
        if root and hum and hum.WalkSpeed<velocidadeAtual-1 then
            local moveDir=hum.MoveDirection; if moveDir.Magnitude>0 then root.CFrame=CFrame.new(root.Position+moveDir*velocidadeAtual*dt)*root.CFrame.Rotation end
        end
    end
    if noclipAtivo and lp.Character then for _,part in ipairs(lp.Character:GetChildren()) do if part:IsA("BasePart") then part.CanCollide=false end end end
end)

local fbOriginal={Brightness=Lighting.Brightness,ClockTime=Lighting.ClockTime,Ambient=Lighting.Ambient,OutdoorAmbient=Lighting.OutdoorAmbient,GlobalShadows=Lighting.GlobalShadows,FogEnd=Lighting.FogEnd}
Ctg(scMain,"fullbright","Ilumina tudo",10,function(v)
    if v then Lighting.Brightness=2; Lighting.ClockTime=14; Lighting.Ambient=Color3.new(1,1,1); Lighting.OutdoorAmbient=Color3.new(1,1,1); Lighting.GlobalShadows=false; Lighting.FogEnd=100000
    else Lighting.Brightness=fbOriginal.Brightness; Lighting.ClockTime=fbOriginal.ClockTime; Lighting.Ambient=fbOriginal.Ambient; Lighting.OutdoorAmbient=fbOriginal.OutdoorAmbient; Lighting.GlobalShadows=fbOriginal.GlobalShadows; Lighting.FogEnd=fbOriginal.FogEnd end
end,false)

local particulasDesativadas={}
Ctg(scMain,"antileg","Remove efeitos para performance",55,function(v)
    if v then
        local function desativar(parent)
            for _,child in ipairs(parent:GetChildren()) do
                if child:IsA("ParticleEmitter") or child:IsA("Sparkles") or child:IsA("Beam") or child:IsA("Trail") or child:IsA("Fire") or child:IsA("Smoke") then
                    if not particulasDesativadas[child] then particulasDesativadas[child]=child.Enabled; child.Enabled=false end
                end
                pcall(function() desativar(child) end)
            end
        end
        desativar(workspace)
    else for part,estado in pairs(particulasDesativadas) do if part and part.Parent then part.Enabled=estado end end; particulasDesativadas={} end
end,false)

Ctg(scMain,"noclip","Atravessa paredes (salva colisão)",100,function(v)
    noclipAtivo=v
    if not v then local char=lp.Character; if char then for _,part in ipairs(char:GetChildren()) do if part:IsA("BasePart") then part.CanCollide=true end end end end
end,false)
-- K R L L X - V18.40 - BLOCO 15/15 (FINAL COMPLETO)
local antiJumpscareAtivo=false; local jumpscareBloqueados=0; local jumpInfoLabel=nil
local nomesSuspeitos={"JUMPSCARE","SCARE","SUSTO","MONSTERFACE","FEAR","HORROR","STALKERFACE","JUMPFACE","SCREAM","FACEMESH","MONSTERHEAD"}
local nomesSomSuspeito={"JUMPSCARE","SCREAM","SUSTO","HORROR","SCARE","MONSTER","STALKER","FACEMESH"}
local function nomeSuspeito(nome) nome=(nome or ""):upper(); for _,s in ipairs(nomesSuspeitos) do if nome:find(s) then return true end end; return false end
local function somSuspeito(nome) nome=(nome or ""):upper(); for _,s in ipairs(nomesSomSuspeito) do if nome:find(s) then return true end end; return false end
local function contarBloqueio() jumpscareBloqueados=jumpscareBloqueados+1; if jumpInfoLabel and jumpInfoLabel.Parent then jumpInfoLabel.Text="🛡️ Bloqueados: "..jumpscareBloqueados end end
local function deveBloquearGUI(gui)
    if not gui or not gui.Parent then return false end
    if gui.Name=="KRLLX_UI" or gui.Name=="DIAG_LOCKERS" or gui.Name=="DIAG_ITENS" or gui.Name=="TopbarPlus" then return false end
    if nomeSuspeito(gui.Name) then return true end
    if gui:IsA("LayerCollector") then
        for _,d in ipairs(gui:GetDescendants()) do
            if d:IsA("ImageLabel") or d:IsA("Image") then
                local ok1,sx=pcall(function() return d.AbsoluteSize.X end); local ok2,sy=pcall(function() return d.AbsoluteSize.Y end)
                if ok1 and ok2 and sx and sy then
                    local cam=workspace.CurrentCamera; local vw=cam and cam.ViewportSize.X or 1000; local vh=cam and cam.ViewportSize.Y or 1000
                    if sx>vw*0.5 and sy>vh*0.5 then return true end
                end
            end
        end
    end
    return false
end
local function bloquearGUI(gui)
    pcall(function() gui.Enabled=false end)
    pcall(function() for _,d in ipairs(gui:GetDescendants()) do if d:IsA("Sound") then d:Stop(); d:Destroy() end end end)
    pcall(function() gui:Destroy() end); contarBloqueio()
end
local function deveBloquearPart3D(part)
    local cam=workspace.CurrentCamera; if not cam then return false end
    local camPos=cam.CFrame.Position; local partPos=part.Position; local dist=(partPos-camPos).Magnitude
    if dist>12 then return false end
    local size=part.Size; if math.max(size.X,size.Y)<6 then return false end
    local char=lp.Character; if char and part:IsDescendantOf(char) then return false end
    local temTexture=false
    pcall(function() for _,d in ipairs(part:GetChildren()) do if d:IsA("Texture") or d:IsA("Decal") then temTexture=true end end end)
    if nomeSuspeito(part.Name) then return true end
    if temTexture and dist<10 then return true end
    if part:IsA("MeshPart") and dist<8 and math.max(size.X,size.Y)>8 then return true end
    return false
end
local function bloquearPart3D(part)
    pcall(function() part.CFrame=CFrame.new(0,-1000,0); part.Transparency=1; part.CanCollide=false end)
    pcall(function() for _,d in ipairs(part:GetDescendants()) do if d:IsA("Sound") then d:Stop() end end end)
    contarBloqueio()
end
local function bloquearSom(sound) pcall(function() sound:Stop(); sound.Volume=0; sound:Destroy() end); contarBloqueio() end
local jumpConns={}
Ctg(scMain,"antiJump","antiJumpDesc",145,function(v)
    antiJumpscareAtivo=v
    for _,c in ipairs(jumpConns) do pcall(function() c:Disconnect() end) end
    jumpConns={}
    if v then
        table.insert(jumpConns,pg.ChildAdded:Connect(function(gui) if not antiJumpscareAtivo then return end; task.wait(0.05); if gui:IsA("LayerCollector") and deveBloquearGUI(gui) then bloquearGUI(gui) end end))
        pcall(function()
            table.insert(jumpConns,game:GetService("CoreGui").ChildAdded:Connect(function(gui)
                if not antiJumpscareAtivo then return end; task.wait(0.05)
                if gui:IsA("LayerCollector") and gui.Name~="KRLLX_UI" and nomeSuspeito(gui.Name) then pcall(function() gui.Enabled=false end); pcall(function() gui:Destroy() end); contarBloqueio() end
            end))
        end)
        table.insert(jumpConns,workspace.DescendantAdded:Connect(function(obj)
            if not antiJumpscareAtivo then return end
            if obj:IsA("BasePart") then task.wait(0.05); if obj.Parent and deveBloquearPart3D(obj) then bloquearPart3D(obj) end
            elseif obj:IsA("Sound") and somSuspeito(obj.Name) then task.wait(0.05); if obj.Parent then bloquearSom(obj) end end
        end))
        for _,gui in ipairs(pg:GetChildren()) do if gui:IsA("LayerCollector") and deveBloquearGUI(gui) then bloquearGUI(gui) end end
    end
end,false)
jumpInfoLabel=C("TextLabel",{Size=UDim2.new(1,-10,0,20),Position=UDim2.fromOffset(5,195),BackgroundTransparency=1,Text="🛡️ Bloqueados: 0",TextColor3=VERDE,Font=Enum.Font.GothamBold,TextSize=11,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=12},scMain)

local scESP=C("ScrollingFrame",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,ZIndex=12,ScrollBarThickness=5,ScrollBarImageColor3=TC,CanvasSize=UDim2.new(0,0,0,300),AutomaticCanvasSize=Enum.AutomaticSize.Y},pages[3])
local itensSet={}
for _,n in ipairs({"Keyboard","Phone_Keys","MusicBox_Key","Typewriter_Keys","Teeth_Key","Laptop_Keys","Calculator_Keys","CashBox_Keyhole"}) do itensSet[n]=true end
local todosEsp={}
local function criarHighlightComNome(model,root,cor,nome,fillTransp)
    if not model or not root or todosEsp[model] then return end
    local ok,data=pcall(function()
        local hl=Instance.new("Highlight"); hl.FillColor=cor; hl.FillTransparency=fillTransp; hl.OutlineColor=cor; hl.OutlineTransparency=0; hl.Parent=model
        local bb=Instance.new("BillboardGui"); bb.Size=UDim2.fromOffset(160,26); bb.StudsOffset=Vector3.new(0,3,0); bb.AlwaysOnTop=true; bb.Parent=root
        local lbl=Instance.new("TextLabel"); lbl.Size=UDim2.fromScale(1,1); lbl.BackgroundTransparency=1; lbl.Text=nome; lbl.TextColor3=cor; lbl.Font=Enum.Font.GothamBlack; lbl.TextSize=14; lbl.TextStrokeColor3=Color3.new(0,0,0); lbl.TextStrokeTransparency=0; lbl.Parent=bb
        return {hl=hl,bb=bb,lbl=lbl,root=root,nome=nome,model=model}
    end)
    if ok and data then todosEsp[model]=data end
end
local function destruirEsp(model)
    local data=todosEsp[model]; if not data then return end
    pcall(function() if data.hl then data.hl:Destroy() end end); pcall(function() if data.bb then data.bb:Destroy() end end); todosEsp[model]=nil
end
local espPlayersAtivo=false
local function aplicarESPPlayer(player)
    if not espPlayersAtivo then return end
    local char=player.Character; if not char then return end
    local root=char:FindFirstChild("HumanoidRootPart"); if not root then return end
    criarHighlightComNome(char,root,TC,player.Name,0.7)
end
Ctg(scESP,"espPlayers","Destaca outros jogadores",10,function(v)
    espPlayersAtivo=v
    if not v then for _,pl in ipairs(P:GetPlayers()) do if pl~=lp then destruirEsp(pl.Character) end end
    else for _,pl in ipairs(P:GetPlayers()) do if pl~=lp then aplicarESPPlayer(pl) end end end
end,false)
Conectar(P.PlayerAdded,function(pl) pl.CharacterAdded:Connect(function() if espPlayersAtivo and pl~=lp then task.wait(0.5); aplicarESPPlayer(pl) end end) end)
Conectar(P.PlayerRemoving,function(pl) if pl.Character then destruirEsp(pl.Character) end end)
for _,pl in ipairs(P:GetPlayers()) do if pl~=lp then pl.CharacterAdded:Connect(function() if espPlayersAtivo then task.wait(0.5); aplicarESPPlayer(pl) end end) end end
local espStalkerAtivo=false; local stalkerCache={}
local function acharStalkers()
    local lista={}
    local function scan(parent,depth)
        if depth>4 then return end
        for _,child in ipairs(parent:GetChildren()) do
            if child:IsA("Model") then
                local hum=child:FindFirstChildOfClass("Humanoid"); local root=child:FindFirstChild("HumanoidRootPart")
                if hum and root and not P:GetPlayerFromCharacter(child) and root.Position.Y>-50 then table.insert(lista,child) end
            end
            scan(child,depth+1)
        end
    end
    scan(workspace,0); return lista
end
local function atualizarStalker()
    if not espStalkerAtivo then return end
    local atuais={}
    for _,m in ipairs(acharStalkers()) do
        atuais[m]=true
        if not todosEsp[m] then local root=m:FindFirstChild("HumanoidRootPart"); if root then criarHighlightComNome(m,root,VERMELHO,"⚠ STALKER",0.5) end end
    end
    for m,_ in pairs(stalkerCache) do if not atuais[m] then destruirEsp(m) end end
    stalkerCache=atuais
end
Ctg(scESP,"espStalker","Destaca o Stalker (Monster)",55,function(v)
    espStalkerAtivo=v
    if not v then for m,_ in pairs(stalkerCache) do destruirEsp(m) end; stalkerCache={} else atualizarStalker() end
end,false)
task.spawn(function() while rodando do if espStalkerAtivo then atualizarStalker() end; task.wait(2) end end)
local espObjetosAtivo=false; local pickupsCache={}; local keysCache={}
local function processarPickup(model)
    if not model or not model:IsA("Model") or todosEsp[model] then return end
    local primary=model.PrimaryPart; if primary then criarHighlightComNome(model,primary,AMARELO,model.Name,0.4); pickupsCache[model]=true end
end
local function processarKey(part)
    if not part or not (part:IsA("BasePart") or part:IsA("MeshPart")) or todosEsp[part] then return end
    if itensSet[part.Name] then criarHighlightComNome(part,part,AMARELO,part.Name,0.4); keysCache[part]=true end
end
local function scanItensInicial()
    local pickups=workspace:FindFirstChild("Pickups")
    if pickups then for _,item in ipairs(pickups:GetChildren()) do if item:IsA("Model") then processarPickup(item) end end end
    local function scan(parent,depth)
        if depth>6 then return end
        for _,child in ipairs(parent:GetChildren()) do
            if child:IsA("BasePart") or child:IsA("MeshPart") then if itensSet[child.Name] then processarKey(child) end end
            pcall(function() scan(child,depth+1) end)
        end
    end
    pcall(function() scan(workspace,0) end)
end
local function limparRemovidos()
    for model,_ in pairs(pickupsCache) do if not model or not model.Parent then destruirEsp(model); pickupsCache[model]=nil end end
    for part,_ in pairs(keysCache) do if not part or not part.Parent then destruirEsp(part); keysCache[part]=nil end end
end
Conectar(workspace.DescendantAdded,function(obj)
    if not espObjetosAtivo then return end
    if obj:IsA("Model") then local parent=obj.Parent; if parent and parent.Name=="Pickups" then task.wait(0.2); processarPickup(obj) end
    elseif obj:IsA("BasePart") or obj:IsA("MeshPart") then if itensSet[obj.Name] then processarKey(obj) end end
end)
Ctg(scESP,"espObjetos","Destaca itens (amarelo)",100,function(v)
    espObjetosAtivo=v
    if not v then for model,_ in pairs(pickupsCache) do destruirEsp(model) end; for part,_ in pairs(keysCache) do destruirEsp(part) end; pickupsCache={}; keysCache={}
    else scanItensInicial() end
end,false)
task.spawn(function() while rodando do if espObjetosAtivo then limparRemovidos() end; task.wait(3) end end)
task.spawn(function()
    while rodando do
        if Camera then
            local cp=Camera.CFrame.Position
            for _,d in pairs(todosEsp) do pcall(function() if d.root and d.root.Parent and d.lbl and d.lbl.Parent then d.lbl.Text=d.nome.." ["..math.floor((d.root.Position-cp).Magnitude).."m]" end end) end
        end
        task.wait(0.5)
    end
end)
local paredesOriginais={}; local paredesAfetadas={}; local ultimoTransp=-1
local function coletarParedes()
    if #paredesAfetadas>0 then return end
    local function processar(parent)
        for _,child in ipairs(parent:GetChildren()) do
            if child:IsA("BasePart") then
                local nome=child.Name:lower()
                if nome:find("wall") or nome:find("door") or nome:find("frame") or nome:find("lintel") or nome:find("ceiling") or nome:find("pillar") or nome:find("column") or nome:find("skirting") then
                    if not paredesOriginais[child] then paredesOriginais[child]={Transparency=child.Transparency,Material=child.Material} end
                    table.insert(paredesAfetadas,child)
                end
            end
            pcall(function() processar(child) end)
        end
    end
    processar(workspace)
end
Csl(scESP,"rayx",145,0,100,0,function(v)
    local transp=v/100; if transp==ultimoTransp then return end; ultimoTransp=transp
    if transp<=0.01 then
        for _,part in ipairs(paredesAfetadas) do pcall(function() local dados=paredesOriginais[part]; if dados and part and part.Parent then part.Transparency=dados.Transparency; part.Material=dados.Material end end) end
        paredesAfetadas={}
    else
        coletarParedes()
        for _,part in ipairs(paredesAfetadas) do pcall(function() if part and part.Parent then part.Transparency=transp; part.Material=Enum.Material.Glass end end) end
    end
end)

local scAF=C("ScrollingFrame",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,ZIndex=12,ScrollBarThickness=5,ScrollBarImageColor3=TC,CanvasSize=UDim2.new(0,0,0,520),AutomaticCanvasSize=Enum.AutomaticSize.Y},pages[4])
local ELEVADOR_POS=Vector3.new(222.99,2.99,365.64)
local safeZones={{nome="Elevador",pos=ELEVADOR_POS,raio=18},{nome="Loja",pos=Vector3.new(370,2.5,270),raio=20}}
local function itemEmSafeZone(pos) for _,z in ipairs(safeZones) do if (pos-z.pos).Magnitude<=z.raio then return true end end; return false end
local valoresItens={GoldBar=800,CashBox=500,Safe=150,Trophy=400,Statue=350,Briefcase=300,Maleta=300,Suitcase=300,Laptop=120,Notebook=104,Typewriter=100,Radio=60,Teeth=50,Extinguisher=45,AirHorn=40,Clock=35,Polaroid=35,Lamp=32,Phone=30,SnowGlobe=30,Medkit=25,Fan=25,Cactus=26,Calculator=24,Stapler=20,Flare=20,Mug=18,Duck=6,Toolbox=22,Watch=80}
local slotsPorItem={GoldBar=2,CashBox=2,Briefcase=2,Maleta=2,Suitcase=2,Safe=2,Statue=2,Trophy=2,Typewriter=2,Laptop=2,Notebook=2,Radio=2,Extinguisher=2,AirHorn=2,Cactus=2,Fan=2,Lamp=2,SnowGlobe=2}
local ciclosFeitos=0; local lucroTotal=0
local statusFrame=C("Frame",{Size=UDim2.new(1,-10,0,130),Position=UDim2.fromOffset(5,5),BackgroundColor3=BOX_BG,BackgroundTransparency=0.1,ZIndex=12},scAF)
C("UICorner",{CornerRadius=UDim.new(0,10)},statusFrame)
C("TextLabel",{Size=UDim2.new(1,-10,0,16),Position=UDim2.fromOffset(5,4),BackgroundTransparency=1,Text="📊 STATUS",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=10,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=13},statusFrame)
local statusLabel=C("TextLabel",{Size=UDim2.new(1,-10,0,20),Position=UDim2.fromOffset(5,20),BackgroundTransparency=1,Text="⏸️ Parado",TextColor3=W,Font=Enum.Font.GothamBold,TextSize=11,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=13},statusFrame)
local debugLabel=C("TextLabel",{Size=UDim2.new(1,-10,0,20),Position=UDim2.fromOffset(5,40),BackgroundTransparency=1,Text="🔍 Aguardando...",TextColor3=CINZA,Font=Enum.Font.Code,TextSize=9,TextXAlignment=Enum.TextXAlignment.Left,TextTruncate=Enum.TextTruncate.AtEnd,ZIndex=13},statusFrame)
local radarLabel=C("TextLabel",{Size=UDim2.new(1,-10,0,16),Position=UDim2.fromOffset(5,58),BackgroundTransparency=1,Text="📡 Radar: Seguro",TextColor3=VERDE,Font=Enum.Font.GothamBold,TextSize=10,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=13},statusFrame)
local metaLabel=C("TextLabel",{Size=UDim2.new(1,-10,0,16),Position=UDim2.fromOffset(5,76),BackgroundTransparency=1,Text="🎯 Meta: $0 / $0",TextColor3=DOURADO,Font=Enum.Font.GothamBold,TextSize=10,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=13},statusFrame)
local ciclosLabel=C("TextLabel",{Size=UDim2.new(0.5,-5,0,16),Position=UDim2.fromOffset(5,96),BackgroundTransparency=1,Text="Ciclos: 0",TextColor3=AMARELO,Font=Enum.Font.GothamBold,TextSize=10,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=13},statusFrame)
local lucroLabel=C("TextLabel",{Size=UDim2.new(0.5,-5,0,16),Position=UDim2.fromOffset(175,96),BackgroundTransparency=1,Text="Lucro: $0",TextColor3=VERDE,Font=Enum.Font.GothamBold,TextSize=10,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=13},statusFrame)
local function atualizarStatus(t) if statusLabel then statusLabel.Text="📊 "..t end end
local function atualizarDebug(t) if debugLabel then debugLabel.Text="🔍 "..t end end
local function atualizarRadar(t,c) if radarLabel then radarLabel.Text="📡 Radar: "..t; radarLabel.TextColor3=c or VERDE end end
local function atualizarMeta(d,m) if metaLabel then metaLabel.Text="🎯 Meta: $"..d.." / $"..m end end
local itensFalhos={}
local function itemEstaBloqueado(item) local d=itensFalhos[item]; if not d then return false end; if os.clock()>d.expira then itensFalhos[item]=nil; return false end; return true end
local function marcarItemFalho(item) local d=itensFalhos[item]; if not d then itensFalhos[item]={tentativas=1,expira=os.clock()+5} else d.tentativas=d.tentativas+1; d.expira=os.clock()+(d.tentativas>=2 and 10 or 5) end end
local function limparCooldowns() local now=os.clock(); for item,d in pairs(itensFalhos) do if now>d.expira then itensFalhos[item]=nil end end end
local dinheiroAtual=0; local metaAtual=0; local pisoAtual=0; local metaBatida=false
local function lerMetaFase()
    local playerGui=lp:FindFirstChild("PlayerGui"); if not playerGui then return end
    for _,gui in ipairs(playerGui:GetDescendants()) do
        if gui:IsA("TextLabel") and gui.Text then
            local texto=gui.Text
            local dinheiro,meta=texto:match("%$(%d+)%s*/%s*%$(%d+)")
            if dinheiro and meta then dinheiroAtual=tonumber(dinheiro) or 0; metaAtual=tonumber(meta) or 0 end
            local piso=texto:match("Piso%s+(%d+)"); if piso then pisoAtual=tonumber(piso) or 0 end
        end
    end
    atualizarMeta(dinheiroAtual,metaAtual)
    if metaAtual>0 and dinheiroAtual>=metaAtual then
        if not metaBatida then metaBatida=true; atualizarStatus("🎯 META BATIDA!"); atualizarDebug("🔍 $"..dinheiroAtual.." >= $"..metaAtual) end
    else metaBatida=false end
end
local function verificarBotoesMobile()
    local playerGui=lp:FindFirstChild("PlayerGui"); if not playerGui then return end
    for _,gui in ipairs(playerGui:GetDescendants()) do
        if gui:IsA("ScreenGui") then pcall(function() gui.Enabled=true end) end
        if gui:IsA("TextButton") or gui:IsA("ImageButton") then
            local texto=""; pcall(function() texto=gui.Text end)
            if texto:upper():find("CORRER") or texto:upper():find("USAR") or texto:upper():find("LOJA") then pcall(function() gui.Visible=true end); pcall(function() gui.Parent.Visible=true end) end
        end
    end
end
local stalkerPerto=false
local function verificarStalkerPerto()
    local char=lp.Character; if not char then return false end
    local root=char:FindFirstChild("HumanoidRootPart"); if not root then return false end
    local minhaPos=root.Position; local distanciaMinima=999
    local function scan(parent,depth)
        if depth>4 then return end
        for _,child in ipairs(parent:GetChildren()) do
            if child:IsA("Model") then
                local hum=child:FindFirstChildOfClass("Humanoid"); local hrp=child:FindFirstChild("HumanoidRootPart")
                if hum and hrp and not P:GetPlayerFromCharacter(child) and hrp.Position.Y>-50 then
                    local dist=(hrp.Position-minhaPos).Magnitude; if dist<distanciaMinima then distanciaMinima=dist end
                end
            end
            scan(child,depth+1)
        end
    end
    scan(workspace,0)
    local perto=distanciaMinima<40
    if perto then atualizarRadar("⚠️ STALKER A "..math.floor(distanciaMinima).."m!",VERMELHO) else atualizarRadar("✅ Seguro",VERDE) end
    stalkerPerto=perto; return perto
end
local ALTURA_SEGURA=5
local function teleportarSimples(pos) local char=lp.Character; if not char then return end; local root=char:FindFirstChild("HumanoidRootPart"); if root then root.CFrame=CFrame.new(pos.X,pos.Y+ALTURA_SEGURA,pos.Z) end end
local function teleportarElevador() local char=lp.Character; if not char then return end; local root=char:FindFirst
