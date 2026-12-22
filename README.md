-- K R L L X - V18.40 - BLOCO 1/14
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
-- K R L L X - V18.40 - BLOCO 2/14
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

local frames=0; local lastTime=os.clock()

local tabIcons={
    creditos="rbxassetid://108257502910949",
    principal="rbxassetid://73672364355291",
    esp="rbxassetid://109715023501388",
    autofarm="rbxassetid://112583377525392",
    teleporte="rbxassetid://112583377525392",
    config="rbxassetid://109756843849644"
}
local tabNames={"creditos","principal","esp","autofarm","teleporte","config"}
-- K R L L X - V18.40 - BLOCO 3/14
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

local lc=C("Frame",{Size=UDim2.fromOffset(450,170),Position=UDim2.new(0.5,0,2.2,0),AnchorPoint=Vector2.new(0.5,0.5),BackgroundTransparency=1,ZIndex=10002},ig)
local tvTitle=C("TextLabel",{Size=UDim2.new(1,0,0,105),BackgroundTransparency=1,Text="KRLL X",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=95,TextXAlignment=Enum.TextXAlignment.Center,ZIndex=10003},lc)
local tvStroke=C("UIStroke",{Color=TC_LIGHT,Thickness=2,Transparency=1},tvTitle)
local splashShine=Instance.new("UIGradient")
splashShine.Color=ColorSequence.new({ColorSequenceKeypoint.new(0,TC),ColorSequenceKeypoint.new(0.42,TC),ColorSequenceKeypoint.new(0.50,W),ColorSequenceKeypoint.new(0.58,TC),ColorSequenceKeypoint.new(1,TC)})
splashShine.Offset=Vector2.new(-1,0); splashShine.Parent=tvTitle
C("TextLabel",{Size=UDim2.new(1,0,0,60),Position=UDim2.new(0,0,0,95),BackgroundTransparency=1,Text="V18.40",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=55,TextXAlignment=Enum.TextXAlignment.Center,ZIndex=10003},lc)
-- K R L L X - V18.40 - BLOCO 4/14
local FLOAT_SIZE=46; local FLOAT_HALF=23
local pokeFloatBtn=C("ImageButton",{Size=UDim2.fromOffset(FLOAT_SIZE,FLOAT_SIZE),Position=UDim2.new(0,12,0.5,-FLOAT_HALF),BackgroundTransparency=1,Image=POKE_ID,ScaleType=Enum.ScaleType.Fit,ImageColor3=W,ZIndex=500,AutoButtonColor=false,Visible=false},sg)

local function FecharMenuRadial()
    if not radialMenu or not radialMenu.Parent then return end
    local rm=radialMenu; radialAnimando=true; radialMenu=nil; radialItems={}
    for _,ch in ipairs(rm:GetChildren()) do
        if ch:IsA("TextButton") then T:Create(ch,TweenInfo.new(0.24,Enum.EasingStyle.Quart,Enum.EasingDirection.In),{Position=UDim2.fromOffset(0,0),Size=UDim2.fromOffset(8,8),BackgroundTransparency=1}):Play() end
    end
    task.delay(0.26,function() radialAnimando=false; if rm and rm.Parent then rm:Destroy() end end)
end

local function CriarQuadradoRadial(container,iconId,targetOffsetX,targetOffsetY,tabIndex,phase)
    local btn=C("TextButton",{Size=UDim2.fromOffset(8,8),Position=UDim2.fromOffset(0,0),AnchorPoint=Vector2.new(0.5,0.5),BackgroundColor3=Color3.fromRGB(85,75,105),BackgroundTransparency=1,Text="",AutoButtonColor=false,ZIndex=601},container)
    C("UICorner",{CornerRadius=UDim.new(0,12)},btn)
    local strokeBlack=C("UIStroke",{Color=Color3.fromRGB(15,10,25),Thickness=2,Transparency=1},btn)
    for _,off in ipairs({{4,6},{4,6},{-14,6},{-6,6},{4,-8},{4,-16},{-14,-8},{-6,-16}}) do
        local isX=off[1]==4 or off[1]==-14
        local sz=UDim2.fromOffset(isX and 10 or 2, isX and 2 or 10)
        local pos=off[1]<0 and UDim2.new(1,off[1],0,off[2]) or (off[2]<0 and UDim2.new(0,off[1],1,off[2]) or UDim2.fromOffset(off[1],off[2]))
        C("Frame",{Size=sz,Position=pos,BackgroundColor3=TC,BackgroundTransparency=0.15,BorderSizePixel=0,ZIndex=602},btn)
    end
    C("ImageLabel",{Size=UDim2.fromOffset(30,30),Position=UDim2.new(0.5,0,0.5,0),AnchorPoint=Vector2.new(0.5,0.5),BackgroundTransparency=1,Image=iconId,ImageColor3=Color3.fromRGB(20,15,30),ImageTransparency=0.15,ScaleType=Enum.ScaleType.Fit,ZIndex=603},btn)
    local itemData={obj=btn,baseX=targetOffsetX,baseY=targetOffsetY,phase=phase or 0,aberto=false}
    table.insert(radialItems,itemData)
    task.delay(0.02,function()
        if not btn or not btn.Parent then return end
        local twOpen=T:Create(btn,TweenInfo.new(0.38,Enum.EasingStyle.Back,Enum.EasingDirection.Out),{Position=UDim2.fromOffset(targetOffsetX,targetOffsetY),Size=UDim2.fromOffset(56,56),BackgroundTransparency=0.3})
        twOpen:Play(); T:Create(strokeBlack,TweenInfo.new(0.3),{Transparency=0.2}):Play()
        twOpen.Completed:Connect(function() itemData.aberto=true end)
    end)
    Conectar(btn.MouseButton1Click,function() FecharMenuRadial(); if _G_KrllxAbrirNaAba then _G_KrllxAbrirNaAba(tabIndex) end end)
    return btn
end

local function AbrirMenuRadial()
    if radialMenu and radialMenu.Parent then FecharMenuRadial(); return end
    radialItems={}; radialAnimando=true; radialStartT=os.clock()
    radialMenu=C("Frame",{Size=UDim2.fromOffset(0,0),Position=UDim2.new(pokeFloatBtn.Position.X.Scale,pokeFloatBtn.Position.X.Offset+FLOAT_HALF,pokeFloatBtn.Position.Y.Scale,pokeFloatBtn.Position.Y.Offset+FLOAT_HALF),BackgroundTransparency=1,ZIndex=600},sg)
    CriarQuadradoRadial(radialMenu,tabIcons.esp,0,-84,3,0)
    CriarQuadradoRadial(radialMenu,tabIcons.teleporte,-84,0,5,1.2)
    CriarQuadradoRadial(radialMenu,tabIcons.principal,84,0,2,2.4)
    CriarQuadradoRadial(radialMenu,tabIcons.autofarm,0,84,4,3.6)
    task.delay(0.4,function() radialAnimando=false end)
end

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
-- K R L L X - V18.40 - BLOCO 5/14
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

-- FPS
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

-- MENU BAR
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
local dM,sM,oM=false,nil,nil
Conectar(mb.InputBegan,function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then local mouse=i.Position; local mpPos=mp.AbsolutePosition; local mpSize=mp.AbsoluteSize; if mouse.X>=mpPos.X and mouse.X<=mpPos.X+mpSize.X and mouse.Y>=mpPos.Y and mouse.Y<=mpPos.Y+mpSize.Y then return end; dM=true; sM=i.Position; oM=mb.Position end end)
Conectar(U.InputChanged,function(i) if dM and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then local delta=i.Position-sM; local cam=workspace.CurrentCamera; if not cam then return end; local vps=cam.ViewportSize; local scaleX,scaleY=oM.X.Scale,oM.Y.Scale; local absX=(vps.X*scaleX)+oM.X.Offset+delta.X; local absY=(vps.Y*scaleY)+oM.Y.Offset+delta.Y; local sizeX,sizeY=mb.AbsoluteSize.X,mb.AbsoluteSize.Y; if vps.X>sizeX then absX=math.clamp(absX,0,vps.X-sizeX) else absX=0 end; if vps.Y>sizeY then absY=math.clamp(absY,0,vps.Y-sizeY) else absY=0 end; mb.Position=UDim2.new(scaleX,absX-(vps.X*scaleX),scaleY,absY-(vps.Y*scaleY)); savedMbPos=mb.Position end end)
Conectar(U.InputEnded,function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dM=false end end)
-- K R L L X - V18.40 - BLOCO 6/14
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

-- LOGO NO CABEÇALHO
local panelPoke=nil; local panelPokeGlow=nil
local pokeDropVal=Instance.new("NumberValue"); pokeDropVal.Value=0
local POKE_BTN_SIZE=28
pcall(function()
    panelPokeGlow=C("ImageLabel",{Size=UDim2.fromOffset(POKE_BTN_SIZE,POKE_BTN_SIZE),Position=UDim2.fromOffset(16,16),BackgroundTransparency=1,Image=POKE_ID,ImageColor3=TC_GLOW,ImageTransparency=1,ScaleType=Enum.ScaleType.Fit,ZIndex=11},tb)
    panelPoke=C("ImageButton",{Size=UDim2.fromOffset(POKE_BTN_SIZE,POKE_BTN_SIZE),Position=UDim2.fromOffset(16,16),BackgroundTransparency=1,Image=POKE_ID,ImageColor3=W,ScaleType=Enum.ScaleType.Fit,AutoButtonColor=false,ZIndex=12},tb)
end)
if panelPoke then
    local pokePressing=false
    Conectar(panelPoke.InputBegan,function(i)
        if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
            pokePressing=true
            T:Create(panelPoke,TweenInfo.new(0.12,Enum.EasingStyle.Sine),{Size=UDim2.fromOffset(POKE_BTN_SIZE-6,POKE_BTN_SIZE-6),ImageColor3=TC_LIGHT}):Play()
            if panelPokeGlow and panelPokeGlow.Parent then
                panelPokeGlow.Size=UDim2.fromOffset(POKE_BTN_SIZE,POKE_BTN_SIZE); panelPokeGlow.ImageTransparency=0.15
                T:Create(panelPokeGlow,TweenInfo.new(0.45,Enum.EasingStyle.Quart,Enum.EasingDirection.Out),{Size=UDim2.fromOffset(POKE_BTN_SIZE+14,POKE_BTN_SIZE+14),ImageTransparency=1}):Play()
            end
        end
    end)
    Conectar(panelPoke.InputEnded,function(i)
        if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then
            if pokePressing then
                pokePressing=false
                T:Create(panelPoke,TweenInfo.new(0.25,Enum.EasingStyle.Back,Enum.EasingDirection.Out),{Size=UDim2.fromOffset(POKE_BTN_SIZE,POKE_BTN_SIZE),ImageColor3=W}):Play()
                if panelPokeGlow and panelPokeGlow.Parent then
                    panelPokeGlow.Size=UDim2.fromOffset(POKE_BTN_SIZE,POKE_BTN_SIZE); panelPokeGlow.ImageTransparency=0.1
                    T:Create(panelPokeGlow,TweenInfo.new(0.55,Enum.EasingStyle.Quart,Enum.EasingDirection.Out),{Size=UDim2.fromOffset(POKE_BTN_SIZE+20,POKE_BTN_SIZE+20),ImageTransparency=1}):Play()
                end
            end
        end
    end)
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
end
-- K R L L X - V18.40 - BLOCO 7/14
local brandOrigPos=UDim2.fromOffset(50,14)
local brandDropVal=Instance.new("NumberValue"); brandDropVal.Value=0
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
        pcall(function()
            local sz=isActive and 28 or 20
            local posIcon=mostrarNomesAbas and UDim2.fromOffset(18,16) or UDim2.new(0.5,0,0.5,0)
            tabIconObjs[i]=C("ImageLabel",{Size=UDim2.fromOffset(sz,sz),Position=posIcon,AnchorPoint=Vector2.new(0.5,0.5),BackgroundTransparency=1,Image=tabIcons[key],ImageColor3=W,ScaleType=Enum.ScaleType.Fit,ZIndex=14},btn)
        end)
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
-- K R L L X - V18.40 - BLOCO 8/14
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

-- ABA 1: CRÉDITOS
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
-- K R L L X - V18.40 - BLOCO 9/14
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

-- ANTI JUMPSCARE V2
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
-- K R L L X - V18.40 - BLOCO 10/14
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
    local lista={}; local function scan(parent,depth)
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
-- K R L L X - V18.40 - BLOCO 11/14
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
local function teleportarElevador() local char=lp.Character; if not char then return end; local root=char:FindFirstChild("HumanoidRootPart"); if root then root.CFrame=CFrame.new(ELEVADOR_POS.X,ELEVADOR_POS.Y+ALTURA_SEGURA,ELEVADOR_POS.Z) end end

local function verificarVoidAgressivo()
    local char=lp.Character; if not char then return false end
    local root=char:FindFirstChild("HumanoidRootPart"); if not root then return false end
    if root.Position.Y<-15 then atualizarDebug("🕳️ VOID! Resgatando..."); teleportarElevador(); task.wait(1.5); return true end
    local rayOrigin=root.Position; local rayDirection=Vector3.new(0,-10,0)
    local raycastParams=RaycastParams.new(); raycastParams.FilterDescendantsInstances={char}; raycastParams.FilterType=Enum.RaycastFilterType.Exclude
    local raycastResult=workspace:Raycast(rayOrigin,rayDirection,raycastParams)
    if not raycastResult then atualizarDebug("⚠️ Sem chão! Teleportando..."); teleportarElevador(); task.wait(1); return true end
    return false
end

local function acharItemMaisCaro()
    local pickups=workspace:FindFirstChild("Pickups"); if not pickups then return nil,-1 end
    local melhor=nil; local melhorValor=-1
    for _,item in ipairs(pickups:GetChildren()) do
        if item:IsA("Model") and item.PrimaryPart and not itemEstaBloqueado(item) then
            local pos=item.PrimaryPart.Position
            if not itemEmSafeZone(pos) then local valor=valoresItens[item.Name] or 0; if valor>melhorValor then melhorValor=valor; melhor=item end end
        end
    end
    return melhor,melhorValor
end

local function contarSlotsOcupados()
    local backpack=lp:FindFirstChild("Backpack"); if not backpack then return 0 end
    local total=0; for _,item in ipairs(backpack:GetChildren()) do if item:IsA("Tool") then total=total+(slotsPorItem[item.Name] or 1) end end
    local char=lp.Character; if char then local toolMao=char:FindFirstChildOfClass("Tool"); if toolMao then total=total+(slotsPorItem[toolMao.Name] or 1) end end
    return total
end

local function garantirColisaoAtiva() local char=lp.Character; if not char then return end; for _,part in ipairs(char:GetChildren()) do if part:IsA("BasePart") then part.CanCollide=true end end end

local function pegarItem(item)
    if not item or not item.PrimaryPart then return false end
    garantirColisaoAtiva()
    local prompt=nil; for _,d in ipairs(item:GetDescendants()) do if d:IsA("ProximityPrompt") then prompt=d; break end end
    if not prompt then atualizarDebug("❌ Sem prompt em "..item.Name); return false end
    local char=lp.Character; local root=char and char:FindFirstChild("HumanoidRootPart"); if not root then return false end
    local posItem=item.PrimaryPart.Position; local slotsAntes=contarSlotsOcupados()
    local distanciaSeguranca=stalkerPerto and 5 or 3
    local direcao=(root.Position-posItem); if direcao.Magnitude<0.1 then direcao=Vector3.new(distanciaSeguranca,0,0) else direcao=direcao.Unit end
    local posFinal=posItem+direcao*distanciaSeguranca; posFinal=Vector3.new(posFinal.X,posFinal.Y+ALTURA_SEGURA,posFinal.Z)
    root.CFrame=CFrame.new(posFinal); task.wait(0.6)
    if verificarVoidAgressivo() then return false end
    atualizarDebug("🔧 Tentando pegar "..item.Name.."...")
    local fp=fireproximityprompt or (getgenv and getgenv().fireproximityprompt)
    if fp then pcall(function() fp(prompt) end); task.wait(0.8); if contarSlotsOcupados()>slotsAntes then atualizarDebug("✅ Pegou "..item.Name.." (fireproximityprompt)"); return true end end
    pcall(function() prompt:InputHoldBegin() end); task.wait(prompt.HoldDuration+0.5); pcall(function() prompt:InputHoldEnd() end); task.wait(0.6)
    local pegou=contarSlotsOcupados()>slotsAntes
    atualizarDebug(pegou and ("✅ Pegou "..item.Name) or ("❌ Falhou em "..item.Name)); return pegou
end
-- K R L L X - V18.40 - BLOCO 12/14
local function acharBotaoLargarUI()
    local playerGui=lp:FindFirstChild("PlayerGui"); if not playerGui then return nil end
    for _,gui in ipairs(playerGui:GetDescendants()) do
        if (gui:IsA("TextButton") or gui:IsA("ImageButton")) and gui.Visible then
            local texto=""; pcall(function() texto=gui.Text end); texto=(texto or ""):upper()
            if texto=="LARGAR" or texto=="DROP" or texto=="SOLTAR" then return gui end
        end
    end
    return nil
end

local function largarItemAtual()
    local char=lp.Character; if not char then return false end
    local toolMao=char:FindFirstChildOfClass("Tool"); if not toolMao then return false end
    atualizarDebug("🔧 Largando: "..toolMao.Name)
    local btnLargar=acharBotaoLargarUI()
    if btnLargar then
        pcall(function() btnLargar.MouseButton1Click:Fire() end); pcall(function() btnLargar:Activate() end); pcall(function() btnLargar:Fire() end)
        task.wait(1); if not char:FindFirstChildOfClass("Tool") then atualizarDebug("✅ Largou com botão UI!"); verificarBotoesMobile(); return true end
    end
    pcall(function() toolMao:Activate() end); task.wait(1)
    if not char:FindFirstChildOfClass("Tool") then atualizarDebug("✅ Largou com Activate()!"); verificarBotoesMobile(); return true end
    pcall(function() if keypress then keypress(0x51); task.wait(0.1); keyrelease(0x51) end end); task.wait(1)
    if not char:FindFirstChildOfClass("Tool") then atualizarDebug("✅ Largou com tecla Q!"); verificarBotoesMobile(); return true end
    local backpack=lp:FindFirstChild("Backpack")
    if backpack then pcall(function() toolMao.Parent=backpack end); task.wait(0.5); if not char:FindFirstChildOfClass("Tool") then atualizarDebug("✅ Guardou no Backpack!"); verificarBotoesMobile(); return true end end
    atualizarDebug("❌ Falhou em largar "..toolMao.Name); verificarBotoesMobile(); return false
end

local function largarTudo()
    local char=lp.Character; if not char then atualizarDebug("❌ Sem personagem!"); return false end
    garantirColisaoAtiva(); teleportarElevador(); task.wait(2)
    if verificarVoidAgressivo() then return false end
    local backpack=lp:FindFirstChild("Backpack"); if not backpack then atualizarDebug("❌ Sem backpack!"); return false end
    local itensLargados=0; atualizarDebug("📦 Largando no elevador...")
    for i=1,15 do
        if not autoFarmAtivo then break end
        local toolBackpack=nil; for _,item in ipairs(backpack:GetChildren()) do if item:IsA("Tool") then toolBackpack=item; break end end
        if toolBackpack then pcall(function() toolBackpack.Parent=char end); task.wait(0.6) end
        local toolMao=char:FindFirstChildOfClass("Tool")
        if not toolMao then atualizarDebug("✅ Esvaziou!"); verificarBotoesMobile(); return true end
        if largarItemAtual() then itensLargados=itensLargados+1; atualizarDebug("📊 Largados: "..itensLargados)
        else if itensLargados==0 and i>=3 then atualizarDebug("⚠️ Falhou 3x, saindo..."); break end end
        task.wait(0.6)
    end
    verificarBotoesMobile()
    local aindaTem=false; for _,item in ipairs(backpack:GetChildren()) do if item:IsA("Tool") then aindaTem=true; break end end
    if char:FindFirstChildOfClass("Tool") then aindaTem=true end
    return not aindaTem
end

Ctg(scAF,"autoFarmItens","autoFarmItensDesc",10,function(v)
    autoFarmAtivo=v; metaBatida=false
    if v then atualizarStatus("▶️ Iniciando farm..."); atualizarDebug("🔍 Começando..."); garantirColisaoAtiva()
    else atualizarStatus("⏸️ Parado"); atualizarDebug("🔍 Parado") end
end,false)
Csl(scAF,"slotsMax",55,5,8,8,function(v) slotsMaximo=v end)

local resetBtn=C("TextButton",{Size=UDim2.new(1,-10,0,40),Position=UDim2.fromOffset(5,105),BackgroundColor3=BTN_BG,BackgroundTransparency=0.35,Text="🔄 RESETAR ESTATÍSTICAS",TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=12,ZIndex=13},scAF)
C("UICorner",{CornerRadius=UDim.new(0,10)},resetBtn); C("UIStroke",{Color=TC,Thickness=1,Transparency=0.5},resetBtn)
resetBtn.MouseButton1Click:Connect(function() ciclosFeitos=0; lucroTotal=0; itensFalhos={}; metaBatida=false; if ciclosLabel then ciclosLabel.Text="Ciclos: 0" end; if lucroLabel then lucroLabel.Text="Lucro: $0" end; atualizarDebug("🔄 Resetado") end)

task.spawn(function()
    local ultimoProgresso=os.clock(); local slotsAnteriores=-1; local modoLargando=false
    local contagemSemItem=0; local falhasLargar=0; local esperandoElevador=false; local pisoAntesMeta=0
    while rodando do
        lerMetaFase()
        if autoFarmAtivo and math.floor(os.clock())%5==0 then verificarBotoesMobile() end
        if autoFarmAtivo then
            garantirColisaoAtiva(); verificarStalkerPerto()
            local char=lp.Character; local root=char and char:FindFirstChild("HumanoidRootPart")
            if root then
                verificarVoidAgressivo()
                if metaBatida and not esperandoElevador then
                    esperandoElevador=true; pisoAntesMeta=pisoAtual; autoFarmAtivo=false
                    atualizarStatus("🎯 Meta batida! Voltando ao elevador..."); teleportarElevador(); task.wait(3)
                end
                if esperandoElevador then
                    lerMetaFase()
                    if pisoAtual>pisoAntesMeta or pisoAtual==0 then
                        esperandoElevador=false; metaBatida=false; autoFarmAtivo=true; itensFalhos={}
                        atualizarStatus("🛗 Elevador abriu! Continuando..."); atualizarDebug("🔍 Piso "..pisoAntesMeta.." → "..pisoAtual); task.wait(2)
                    else atualizarStatus("⏳ Aguardando elevador (Piso "..pisoAtual..")..."); task.wait(2) end
                    task.wait(0.5)
                else
                    limparCooldowns()
                    local slotsOcupados=contarSlotsOcupados()
                    if slotsOcupados~=slotsAnteriores then ultimoProgresso=os.clock(); slotsAnteriores=slotsOcupados end
                    if os.clock()-ultimoProgresso>30 then
                        itensFalhos={}; modoLargando=false; falhasLargar=0; ultimoProgresso=os.clock()
                        atualizarStatus("⚠️ Resetando (30s)"); atualizarDebug("🔍 Watchdog"); task.wait(2)
                    end
                    if slotsOcupados>=slotsMaximo or modoLargando then
                        modoLargando=true; atualizarStatus("Cheio! Largando...")
                        if largarTudo() then
                            modoLargando=false; falhasLargar=0; ciclosFeitos=ciclosFeitos+1; lucroTotal=lucroTotal+100
                            if ciclosLabel then ciclosLabel.Text="Ciclos: "..ciclosFeitos end
                            if lucroLabel then lucroLabel.Text="Lucro: ~$"..lucroTotal end
                            atualizarStatus("✅ Largou! Ciclo "..ciclosFeitos); ultimoProgresso=os.clock()
                        else
                            falhasLargar=falhasLargar+1; atualizarStatus("❌ Falhou em largar ("..falhasLargar..")")
                            if falhasLargar>=3 then modoLargando=false; falhasLargar=0; itensFalhos={} end
                            task.wait(2)
                        end
                        task.wait(1)
                    else
                        local item,valor=acharItemMaisCaro()
                        if item then
                            contagemSemItem=0; atualizarStatus("Pegando "..item.Name.." ($"..valor..")")
                            if pegarItem(item) then ultimoProgresso=os.clock() else marcarItemFalho(item); atualizarStatus("⚠️ Falhou em "..item.Name) end
                            task.wait(0.4)
                        else
                            contagemSemItem=contagemSemItem+1; atualizarStatus("Sem itens ("..contagemSemItem..")")
                            if contagemSemItem>5 then itensFalhos={}; contagemSemItem=0 end
                            task.wait(3)
                        end
                    end
                end
            else atualizarStatus("Aguardando spawn..."); task.wait(2) end
        else
            if not esperandoElevador then modoLargando=false; contagemSemItem=0; falhasLargar=0 end
            task.wait(1)
        end
        task.wait(0.3)
    end
end)
-- K R L L X - V18.40 - BLOCO 13/14
local scTP=C("ScrollingFrame",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,ZIndex=12,ScrollBarThickness=5,ScrollBarImageColor3=TC,CanvasSize=UDim2.new(0,0,0,300),AutomaticCanvasSize=Enum.AutomaticSize.Y},pages[5])

local function teleportarParaElevador() local char=lp.Character; if char then local root=char:FindFirstChild("HumanoidRootPart"); if root then root.CFrame=CFrame.new(222.99313354492188,2.9980249404907227,365.6459655761719) end end end
local function teleportarItemCaro() local item=acharItemMaisCaro(); if item and item.PrimaryPart then teleportarSimples(item.PrimaryPart.Position) end end

local function criarBotaoElegante(pai,texto,corTexto,y,callback)
    local btn=C("TextButton",{Size=UDim2.new(1,-10,0,48),Position=UDim2.fromOffset(5,y),BackgroundColor3=BTN_BG,BackgroundTransparency=0.35,Text=texto,TextColor3=corTexto or W,Font=Enum.Font.GothamBlack,TextSize=13,ZIndex=13},pai)
    C("UICorner",{CornerRadius=UDim.new(0,10)},btn); C("UIStroke",{Color=TC,Thickness=1,Transparency=0.5},btn)
    btn.MouseEnter:Connect(function() pcall(function() T:Create(btn,TweenInfo.new(0.15),{BackgroundTransparency=0.2}):Play() end) end)
    btn.MouseLeave:Connect(function() pcall(function() T:Create(btn,TweenInfo.new(0.15),{BackgroundTransparency=0.35}):Play() end) end)
    btn.MouseButton1Click:Connect(callback); return btn
end

criarBotaoElegante(scTP,"🛗 TELEPORTAR PARA ELEVADOR",TC,10,teleportarParaElevador)
criarBotaoElegante(scTP,"💰 TP ITEM MAIS CARO (fora safe zones)",DOURADO,65,teleportarItemCaro)

local painelItemCaro=C("Frame",{Size=UDim2.fromOffset(220,70),Position=UDim2.new(0,10,0,170),BackgroundColor3=Color3.fromRGB(25,25,30),BackgroundTransparency=0.2,Visible=false,ZIndex=900,Active=false},sg)
C("UICorner",{CornerRadius=UDim.new(0,14)},painelItemCaro); C("UIStroke",{Color=TC,Thickness=1,Transparency=0.6},painelItemCaro)
local dragHandleItem=C("Frame",{Size=UDim2.new(1,0,0,14),Position=UDim2.new(0,0,0,0),BackgroundTransparency=1,ZIndex=905,Active=true},painelItemCaro)
local itemCaroLabel=C("TextLabel",{Size=UDim2.new(1,-16,0,26),Position=UDim2.fromOffset(8,6),BackgroundTransparency=1,Text="🏆 Procurando...",TextColor3=DOURADO,Font=Enum.Font.GothamBlack,TextSize=13,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=901},painelItemCaro)
local itemCaroInfo=C("TextLabel",{Size=UDim2.new(1,-16,0,22),Position=UDim2.new(0,8,0,32),BackgroundTransparency=1,Text="Valor: $0 | Dist: --m",TextColor3=W,Font=Enum.Font.GothamBold,TextSize=11,TextXAlignment=Enum.TextXAlignment.Left,ZIndex=901},painelItemCaro)
local itemCaroBtn=C("TextButton",{Size=UDim2.new(1,-16,0,18),Position=UDim2.fromOffset(8,50),BackgroundColor3=BTN_BG,BackgroundTransparency=0.3,Text="⚡ IR AGORA",TextColor3=DOURADO,Font=Enum.Font.GothamBlack,TextSize=10,ZIndex=902,Active=true},painelItemCaro)
C("UICorner",{CornerRadius=UDim.new(0,6)},itemCaroBtn); C("UIStroke",{Color=DOURADO,Thickness=1,Transparency=0.5},itemCaroBtn)
itemCaroBtn.MouseButton1Click:Connect(teleportarItemCaro)

local function criarPainelDragavel(painel,dragHandle)
    local drag,dragStart,dragOrig=false,nil,nil
    Conectar(dragHandle.InputBegan,function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then drag=true; dragStart=i.Position; dragOrig=painel.Position; i.Changed:Connect(function() if i.UserInputState==Enum.UserInputState.End then drag=false end end) end end)
    Conectar(U.InputChanged,function(i)
        if drag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
            local delta=i.Position-dragStart; local cam=workspace.CurrentCamera
            if cam then local vps=cam.ViewportSize; painel.Position=UDim2.fromOffset(math.clamp(dragOrig.X.Offset+delta.X,0,vps.X-painel.AbsoluteSize.X),math.clamp(dragOrig.Y.Offset+delta.Y,0,vps.Y-painel.AbsoluteSize.Y)) end
        end
    end)
    Conectar(U.InputEnded,function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then drag=false end end)
end
criarPainelDragavel(painelItemCaro,dragHandleItem)

task.spawn(function()
    while rodando do
        if painelItemCaro.Visible then
            local item,valor=acharItemMaisCaro()
            if item and item.PrimaryPart then
                itemCaroLabel.Text="🏆 "..item.Name; local dist="???"
                local char=lp.Character; if char then local root=char:FindFirstChild("HumanoidRootPart"); if root then dist=tostring(math.floor((root.Position-item.PrimaryPart.Position).Magnitude)).."m" end end
                itemCaroInfo.Text="Valor: $"..valor.." | Dist: "..dist
            else itemCaroLabel.Text="🏆 Nenhum item"; itemCaroInfo.Text="Valor: $0 | Dist: ---" end
        end
        task.wait(1)
    end
end)

local painelItemVisivel=false
local toggleItemBtn=criarBotaoElegante(scTP,"📌 MOSTRAR ITEM MAIS CARO",W,120,function()
    painelItemVisivel=not painelItemVisivel
    if painelItemCaro and painelItemCaro.Parent then painelItemCaro.Visible=painelItemVisivel end
    if toggleItemBtn and toggleItemBtn.Parent then toggleItemBtn.Text=painelItemVisivel and "📌 OCULTAR ITEM MAIS CARO" or "📌 MOSTRAR ITEM MAIS CARO" end
end)

local painelTp=C("Frame",{Size=UDim2.fromOffset(180,60),Position=UDim2.new(0,10,0,100),BackgroundColor3=Color3.fromRGB(25,25,30),BackgroundTransparency=0.2,Visible=false,ZIndex=900,Active=false},sg)
C("UICorner",{CornerRadius=UDim.new(0,14)},painelTp); C("UIStroke",{Color=TC,Thickness=1,Transparency=0.6},painelTp)
local dragHandleTp=C("Frame",{Size=UDim2.new(1,0,0,14),Position=UDim2.new(0,0,0,0),BackgroundTransparency=1,ZIndex=905,Active=true},painelTp)
local tpRapidoBtn=C("TextButton",{Size=UDim2.new(1,-16,1,-16),Position=UDim2.fromOffset(8,8),BackgroundColor3=BTN_BG,BackgroundTransparency=0.3,Text="🛗 TP ELEVADOR",TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=14,ZIndex=901,Active=true},painelTp)
C("UICorner",{CornerRadius=UDim.new(0,10)},tpRapidoBtn); C("UIStroke",{Color=TC,Thickness=1,Transparency=0.5},tpRapidoBtn)
tpRapidoBtn.MouseButton1Click:Connect(teleportarParaElevador)
tpRapidoBtn.MouseEnter:Connect(function() pcall(function() T:Create(tpRapidoBtn,TweenInfo.new(0.15),{BackgroundTransparency=0.15}):Play() end) end)
tpRapidoBtn.MouseLeave:Connect(function() pcall(function() T:Create(tpRapidoBtn,TweenInfo.new(0.15),{BackgroundTransparency=0.3}):Play() end) end)
criarPainelDragavel(painelTp,dragHandleTp)

local painelVisivel=false
local togglePainelBtn=criarBotaoElegante(scTP,"📌 MOSTRAR TP RÁPIDO",W,175,function()
    painelVisivel=not painelVisivel
    if painelTp and painelTp.Parent then painelTp.Visible=painelVisivel end
    if togglePainelBtn and togglePainelBtn.Parent then togglePainelBtn.Text=painelVisivel and "📌 OCULTAR TP RÁPIDO" or "📌 MOSTRAR TP RÁPIDO" end
end)

-- ABA 6: CONFIG
local scCfg=C("ScrollingFrame",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,ZIndex=12,ScrollBarThickness=5,ScrollBarImageColor3=TC,CanvasSize=UDim2.new(0,0,0,300),AutomaticCanvasSize=Enum.AutomaticSize.Y},pages[6])
local primeiraChamadaCfg=true
Ctg(scCfg,"mostrarNomes","mostrarNomesDesc",10,function(on)
    if primeiraChamadaCfg then primeiraChamadaCfg=false; return end
    AplicarNomesAbas(on)
end,mostrarNomesAbas)
-- K R L L X - V18.40 - BLOCO 14/14
local function RedimensionarPainel(novoEstado,animar)
    estadoTela=novoEstado; local novaEscala=(estadoTela==2) and 1.22 or 1; local escalaAntiga=mfScale.Scale
    local cam=workspace.CurrentCamera; local vps=cam and cam.ViewportSize or Vector2.new(1280,720)
    local curX=mf.Position.X.Offset; local curY=mf.Position.Y.Offset
    local centerX=curX+(520*escalaAntiga)/2; local centerY=curY+(320*escalaAntiga)/2
    local novaW=520*novaEscala; local novaH=320*novaEscala
    local newX=math.clamp(centerX-novaW/2,0,math.max(0,vps.X-novaW)); local newY=math.clamp(centerY-novaH/2,0,math.max(0,vps.Y-novaH))
    if animar then
        T:Create(mfScale,TweenInfo.new(0.32,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Scale=novaEscala}):Play()
        if mfTween then pcall(function() mfTween:Cancel() end) end
        mfTween=T:Create(mf,TweenInfo.new(0.32,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Position=UDim2.fromOffset(newX,newY)}); mfTween:Play()
    else mfScale.Scale=novaEscala; mf.Position=UDim2.fromOffset(newX,newY) end
    escalaAtual=novaEscala
end

Conectar(maxBtn.MouseButton1Click,function() if not op then return end; local novo=(estadoTela==1) and 2 or 1; RedimensionarPainel(novo,true) end)

local function AnimarQuedaAbertura()
    local dropOffset=120; pokeDropVal.Value=-dropOffset; brandDropVal.Value=-dropOffset
    for i,btn in ipairs(tabs) do local orig=tabOrigPos[i]; btn.Position=UDim2.fromOffset(orig.X.Offset,orig.Y.Offset-dropOffset) end
    local origInd=UDim2.new(1,-5,0,14+(abaAtual-1)*38); tabIndicator.Position=UDim2.new(1,-5,0,origInd.Y.Offset-dropOffset)
    task.delay(0.15,function()
        if not op then return end
        T:Create(pokeDropVal,TweenInfo.new(0.72,Enum.EasingStyle.Bounce,Enum.EasingDirection.Out),{Value=0}):Play()
        T:Create(brandDropVal,TweenInfo.new(0.72,Enum.EasingStyle.Bounce,Enum.EasingDirection.Out),{Value=0}):Play()
        for i,btn in ipairs(tabs) do T:Create(btn,TweenInfo.new(0.72+i*0.04,Enum.EasingStyle.Bounce,Enum.EasingDirection.Out),{Position=tabOrigPos[i]}):Play() end
        T:Create(tabIndicator,TweenInfo.new(0.72,Enum.EasingStyle.Bounce,Enum.EasingDirection.Out),{Position=origInd}):Play()
    end)
end

local function AnimarQuedaFechamento()
    local dropOffset=100
    T:Create(pokeDropVal,TweenInfo.new(0.35,Enum.EasingStyle.Quart,Enum.EasingDirection.In),{Value=dropOffset}):Play()
    T:Create(brandDropVal,TweenInfo.new(0.35,Enum.EasingStyle.Quart,Enum.EasingDirection.In),{Value=dropOffset}):Play()
    for i,btn in ipairs(tabs) do local orig=tabOrigPos[i]; T:Create(btn,TweenInfo.new(0.34,Enum.EasingStyle.Quart,Enum.EasingDirection.In),{Position=UDim2.fromOffset(orig.X.Offset,orig.Y.Offset+dropOffset)}):Play() end
    local origInd=UDim2.new(1,-5,0,14+(abaAtual-1)*38); T:Create(tabIndicator,TweenInfo.new(0.34,Enum.EasingStyle.Quart,Enum.EasingDirection.In),{Position=UDim2.new(1,-5,0,origInd.Y.Offset+dropOffset)}):Play()
end

local function AbrirPainel(tabIndex)
    if op then return end; op=true
    if tabIndex and pages[tabIndex] then ChangeTab(tabIndex) end
    T:Create(mb,TweenInfo.new(0.3,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{BackgroundTransparency=1}):Play()
    task.delay(0.3,function() if mb and mb.Parent and op then mb.Visible=false; mb.BackgroundTransparency=0.35 end end)
    mf.ClipsDescendants=false; mf.Visible=true
    local escalaAbrir=(estadoTela==2) and 1.22 or 1; mfScale.Scale=escalaAbrir; escalaAtual=escalaAbrir
    local cam=workspace.CurrentCamera; local vps=cam and cam.ViewportSize or Vector2.new(1280,720)
    local w=520*escalaAbrir; local h=320*escalaAbrir
    local finalX=math.clamp((vps.X-w)/2,0,math.max(0,vps.X-w)); local finalY=math.clamp((vps.Y-h)/2,0,math.max(0,vps.Y-h))
    mf.Position=UDim2.fromOffset(finalX,vps.Y+h); mf.BackgroundTransparency=1
    mfTween=T:Create(mf,TweenInfo.new(0.55,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Position=UDim2.fromOffset(finalX,finalY),BackgroundTransparency=0.08}); mfTween:Play()
    task.delay(0.8,function() if op and mf and mf.Parent then mf.ClipsDescendants=true end end)
    AnimarQuedaAbertura()
    if primeiraAberturaPainel then
        primeiraAberturaPainel=false
        task.delay(1.05,function()
            if not op or not brandKrll or not brandKrll.Parent then return end
            T:Create(brandX,TweenInfo.new(1.2,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Position=UDim2.fromOffset(74,0)}):Play()
            T:Create(brandKrll,TweenInfo.new(1.2,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Position=UDim2.fromOffset(0,0),TextTransparency=0}):Play()
            task.delay(1.25,function() brandLoopAtivo=true end)
        end)
    end
end

local function FecharPainel()
    if not op then return end; op=false; mf.ClipsDescendants=false; AnimarQuedaFechamento()
    local cam=workspace.CurrentCamera; local vps=cam and cam.ViewportSize or Vector2.new(1280,720)
    local curX=mf.Position.X.Offset; local h=320*mfScale.Scale; local targetY=vps.Y+h
    if mfTween then pcall(function() mfTween:Cancel() end) end
    mfTween=T:Create(mf,TweenInfo.new(0.5,Enum.EasingStyle.Sine,Enum.EasingDirection.In),{Position=UDim2.fromOffset(curX,targetY),BackgroundTransparency=1}); mfTween:Play()
    mfTween.Completed:Connect(function()
        if mf and mf.Parent then mf.Visible=false; mf.ClipsDescendants=true end
        pokeDropVal.Value=0; brandDropVal.Value=0
        for i,btn in ipairs(tabs) do if tabOrigPos[i] then btn.Position=tabOrigPos[i] end end
        tabIndicator.Position=UDim2.new(1,-5,0,14+(abaAtual-1)*38); swayX=0
        if tb then tb.Position=UDim2.fromOffset(0,0) end; if tabsLayer then tabsLayer.Position=UDim2.fromOffset(0,0) end
        if mb and mb.Parent then mb.Position=savedMbPos; mb.Visible=true; mb.BackgroundTransparency=1; T:Create(mb,TweenInfo.new(0.5,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{BackgroundTransparency=0.35}):Play() end
    end)
end

_G_KrllxTogglePainel=function() if op then FecharPainel() else AbrirPainel() end end
_G_KrllxAbrirNaAba=function(tabIndex) AbrirPainel(tabIndex) end

Conectar(mp.MouseButton1Click,function() AbrirPainel() end)
Conectar(mBtn.MouseButton1Click,function() FecharPainel() end)

local cG2=C("Frame",{Size=UDim2.fromOffset(300,180),Position=UDim2.new(.5,-150,.5,-90),BackgroundColor3=DB,BackgroundTransparency=0.05,Visible=false,ZIndex=10000},sg); C("UICorner",{CornerRadius=UDim.new(0,16)},cG2); C("UIStroke",{Color=TC,Thickness=1.5},cG2)
C("TextLabel",{Size=UDim2.new(1,-20,0,60),Position=UDim2.fromOffset(10,10),BackgroundTransparency=1,Text=getT("fechar_titulo"),TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=15,TextWrapped=true,ZIndex=10001,TextXAlignment=Enum.TextXAlignment.Center},cG2)
local yB=C("TextButton",{Size=UDim2.fromOffset(110,35),Position=UDim2.new(0,20,1,-50),BackgroundTransparency=1,Text=getT("sim"),TextColor3=TC,Font=Enum.Font.GothamBlack,TextSize=16,ZIndex=10001},cG2)
local nB=C("TextButton",{Size=UDim2.fromOffset(110,35),Position=UDim2.new(1,-130,1,-50),BackgroundTransparency=1,Text=getT("nao"),TextColor3=W,Font=Enum.Font.GothamBlack,TextSize=16,ZIndex=10001},cG2)
Conectar(cBtn.MouseButton1Click,function() cG2.Visible=true; cG2.Position=UDim2.new(0.5,-150,1.2,0); T:Create(cG2,TweenInfo.new(0.45,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Position=UDim2.new(0.5,-150,0.5,-90)}):Play() end)
Conectar(nB.MouseButton1Click,function() local cT=T:Create(cG2,TweenInfo.new(0.25,Enum.EasingStyle.Sine,Enum.EasingDirection.In),{Position=UDim2.new(0.5,-150,1.2,0)}); cT:Play(); cT.Completed:Connect(function() if cG2 and cG2.Parent then cG2.Visible=false end end) end)
Conectar(yB.MouseButton1Click,function() autoFarmAtivo=false; antiJumpscareAtivo=false; for model,_ in pairs(todosEsp) do destruirEsp(model) end; todosEsp={}; LimparConexoes(); if sg and sg.Parent then sg:Destroy() end end)

-- SPLASH FINAL
task.delay(28,function() pcall(function() if ig and ig.Parent then ig:Destroy() end end) end)
task.spawn(function()
    local splashActive=true; local topFloating=false; local botFloating=false; local titleFloating=false
    local topFloatStart=0; local botFloatStart=0; local titleFloatStart=0
    Conectar(R.RenderStepped,function()
        if not rodando or not splashActive or not ig or not ig.Parent then return end
        local elapsed=os.clock()
        if topFloating then local dt=elapsed-topFloatStart; local offY=math.sin(dt*1.8)*8; local rot=math.sin(dt*1.4)*1.5; topPanelImg.Position=UDim2.new(topTargetPos.X.Scale,topTargetPos.X.Offset,topTargetPos.Y.Scale,topTargetPos.Y.Offset+offY); topPanelImg.Rotation=rot end
        if botFloating then local dt=elapsed-botFloatStart; local offY=math.sin(dt*1.8+1.2)*8; local rot=math.sin(dt*1.4+0.8)*1.5; botPanelImg.Position=UDim2.new(botTargetPos.X.Scale,botTargetPos.X.Offset,botTargetPos.Y.Scale,botTargetPos.Y.Offset+offY); botPanelImg.Rotation=rot end
        if titleFloating then local dt=elapsed-titleFloatStart; local offY=math.sin(dt*1.8)*7; local rot=math.sin(dt*1.4)*1.2; lc.Position=UDim2.new(0.5,0,0.5,offY); lc.Rotation=rot end
    end)
    pcall(function()
        T:Create(ig,TweenInfo.new(1.4,Enum.EasingStyle.Sine),{BackgroundTransparency=0.30}):Play(); task.wait(1.4)
        T:Create(auraTop,TweenInfo.new(1.4,Enum.EasingStyle.Sine),{BackgroundTransparency=0.1}):Play()
        T:Create(auraBot,TweenInfo.new(1.4,Enum.EasingStyle.Sine),{BackgroundTransparency=0.1}):Play(); task.wait(1.0)
        task.spawn(function()
            while rodando and ig and ig.Parent and splashActive do
                T:Create(auraTop,TweenInfo.new(1.7,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut),{BackgroundTransparency=0.35}):Play()
                T:Create(auraBot,TweenInfo.new(1.7,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut),{BackgroundTransparency=0.35}):Play(); task.wait(1.7)
                if not splashActive then break end
                T:Create(auraTop,TweenInfo.new(1.7,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut),{BackgroundTransparency=0.1}):Play()
                T:Create(auraBot,TweenInfo.new(1.7,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut),{BackgroundTransparency=0.1}):Play(); task.wait(1.7)
            end
        end)
        local twTopUp=T:Create(topPanelImg,TweenInfo.new(1.1,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Position=topTargetPos}); twTopUp:Play(); twTopUp.Completed:Wait(); topFloating=true; topFloatStart=os.clock(); task.wait(0.15)
        local twBotUp=T:Create(botPanelImg,TweenInfo.new(1.1,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Position=botTargetPos}); twBotUp:Play(); twBotUp.Completed:Wait(); botFloating=true; botFloatStart=os.clock(); task.wait(0.3)
        local twTitleIn=T:Create(lc,TweenInfo.new(1.1,Enum.EasingStyle.Sine,Enum.EasingDirection.Out),{Position=UDim2.new(0.5,0,0.5,0)}); twTitleIn:Play(); twTitleIn.Completed:Wait(); titleFloating=true; titleFloatStart=os.clock(); task.wait(0.2)
        local twShine=T:Create(splashShine,TweenInfo.new(1.0,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut),{Offset=Vector2.new(1,0)}); twShine:Play()
        T:Create(tvStroke,TweenInfo.new(0.4,Enum.EasingStyle.Sine),{Transparency=0,Thickness=5}):Play()
        T:Create(tvTitle,TweenInfo.new(0.4,Enum.EasingStyle.Back,Enum.EasingDirection.Out),{TextSize=105}):Play()
        task.delay(0.45,function() if tvStroke and tvStroke.Parent then T:Create(tvStroke,TweenInfo.new(0.8,Enum.EasingStyle.Sine),{Transparency=1,Thickness=2}):Play() end; if tvTitle and tvTitle.Parent then T:Create(tvTitle,TweenInfo.new(0.6,Enum.EasingStyle.Sine),{TextSize=95}):Play() end end)
        task.wait(2.8)
        topFloating=false; botFloating=false; titleFloating=false
        local twTopDown=T:Create(topPanelImg,TweenInfo.new(1.0,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut),{Position=UDim2.new(0.24,0,2.5,0),Rotation=0}); twTopDown:Play(); task.wait(0.22)
        local twBotDown=T:Create(botPanelImg,TweenInfo.new(1.0,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut),{Position=UDim2.new(0.76,0,2.8,0),Rotation=0}); twBotDown:Play()
        local twTitleOut=T:Create(lc,TweenInfo.new(1.0,Enum.EasingStyle.Sine,Enum.EasingDirection.InOut),{Position=UDim2.new(0.5,0,-0.6,0),Rotation=0}); twTitleOut:Play(); task.wait(1.0)
        splashActive=false
        T:Create(auraTop,TweenInfo.new(1.2,Enum.EasingStyle.Sine),{BackgroundTransparency=1}):Play()
        T:Create(auraBot,TweenInfo.new(1.2,Enum.EasingStyle.Sine),{BackgroundTransparency=1}):Play()
        T:Create(coreTop,TweenInfo.new(1.2,Enum.EasingStyle.Sine),{BackgroundTransparency=1}):Play()
        T:Create(coreBot,TweenInfo.new(1.2,Enum.EasingStyle.Sine),{BackgroundTransparency=1}):Play()
        T:Create(ig,TweenInfo.new(1.2,Enum.EasingStyle.Sine),{BackgroundTransparency=1}):Play(); task.wait(1.2)
        if ig and ig.Parent then ig:Destroy() end
    end)
    pcall(function() if ig and ig.Parent then ig:Destroy() end end)
    if pokeFloatBtn and pokeFloatBtn.Parent then pokeFloatBtn.Visible=true end
    if mf and mf.Parent and not mf.Visible then AbrirPainel() end
end)
