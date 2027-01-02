--[[ ===========================================================================
	NPCPath — Auto Path + AutoDungeonStart (LocalScript en StarterPlayerScripts)
	===========================================================================

	QUE ES:
	Script de CLIENTE (LocalScript) que mueve automaticamente al jugador usando
	un BodyVelocity en el HumanoidRootPart. NO usa PathfindingService: se mueve
	 en linea recta hacia el objetivo, ignorando obstaculos cuando la colision
	 esta desactivada (CanCollide = false en las partes del personaje).

	ARQUITECTURA GENERAL (orden de prioridad del movimiento en cada frame):
	  1. Auto Pick Up   -> objetos que aparecen en workspace.DungeonPickups
	  2. Ir al centro   -> al completar el evento de prompts, va UNA vez al
	                        centro del Bounds del siguiente area (flowState)
	  3. Nest           -> si hay un Nest vivo en el NestSpot del mapa, va a el
	                        SI O SI (prioridad absoluta sobre NPCs y prompts)
	  4. Prompts        -> ProximityPrompts habilitados (Auto Press)
	  5. NPCs           -> NPC vivo mas cercano de workspace.NPC (rematando
	                        primero a los que estan con <= 20% de vida)
	  6. Nada           -> congela al jugador en el sitio (freezeInPlace)

	SECCIONES DEL SCRIPT (en orden):
	 - Config .............. constantes ajustables (velocidad, distancias, umbrales)
	 - Colision ............ Heartbeat que fuerza CanCollide = false en el personaje
	 - Auto Attack ......... integra el boton AutoAttack de TopbarPlus (Icon) y
	                          verifica su estado real mediante el label
	                          AutoAttackState de CenterNotification en PlayerGui
	 - Auto Skill .......... mantiene equipada la tool de skill del Backpack y
	                          castea el skill al NPC mas cercano cada 1 segundo
	                          (via el RemoteEvent Cast del sistema de skills)
	 - Estado .............. gestion del BodyVelocity (crear/destruir/congelar)
	 - NPC Helpers ......... utilidades para encontrar y validar NPCs
	 - Dodge ............... esquiva el latigazo de cola (RexWhip2Animation):
	                          atacante a < 30 studs -> retarget a NPC FUERA del
	                          radio; si no hay NPC seguro, hover 20 studs
	                          encima del atacante 3s
	 - Auto Recoger ........ escaneo y activacion de ProximityPrompts
	 - Detector de Areas .. localiza al jugador dentro de DungeonMap.<Mapa>.Areas
	 - Progresion .......... al resolver todos los prompts, va al centro del
	                          siguiente area UNA sola vez
	 - Main Loop ........... Heartbeat que decide el objetivo y aplica la velocidad
	 - AutoDungeonStart .... SOLO juego MAIN: camina en linea recta a la
	                          coordenada fija PAD_STOP hasta que salga la
	                          GUI de la dungeon y pulsa START
	                          (fusionado del antiguo script AutoDungeonStart)
	 - GUI ................. panel con toggles (tecla K para mostrar/ocultar)
	 - Keybinds / Draggable movimientos de la ventana
 - Anti-Lag ............ anti-AFK (evita el kick de idle) +
                          optimizacion grafica del cliente (sombras,
                          niebla, efectos, particulas, decals...)
 - Deteccion companeros  PRIMER chequeo antes de activar el autofarm:
                          si hay OTRO jugador en la dungeon, modo discreto:
                          camina (MoveTo, como AutoPad) en vez de flotar,
                          con colision normal y sin auto apuntado

	NOTA PARA ANALISIS: todo comentario con "NOTA:" explica una decision de
	diseno no obvia (por que se hace asi y no de otra forma).
	=========================================================================== ]]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local LocalPlayer = Players.LocalPlayer

-- ==================== Sprint: pulsar Shift UNA sola vez ====================
-- PRIMERA accion del script, ejecutada al INSTANTE (sin esperas).
-- El boton de correr del juego se activa con la tecla Shift (toggle).
-- Se pulsa UNA unica vez al arrancar el script:
--  - en el juego MAIN: UNA vez
--  - en la dungeon: UNA vez (la primera)
-- El script se reinicia en cada place (el teleport a la dungeon lanza
-- una copia nueva), asi que una sola pulsacion por ejecucion cubre
-- ambos casos sin repetirse nunca dentro del mismo juego.
local ok, vim = pcall(function()
	return game:GetService("VirtualInputManager")
end)
if ok and vim then
	vim:SendKeyEvent(true, Enum.KeyCode.LeftShift, false, game, 0)
	vim:SendKeyEvent(false, Enum.KeyCode.LeftShift, false, game, 0)
	print("[NPCPath] Shift pulsado al INSTANTE (sprint activado)")
else
	warn("[NPCPath] VirtualInputManager no disponible: Shift (sprint) no pulsado")
end

-- Modulo Icon (TopbarPlus) para controlar el boton AutoAttack de la topbar
local iconOk, IconLib = pcall(function()
	return require(game:GetService("ReplicatedStorage"):WaitForChild("Icon"))
end)
if not iconOk then
	IconLib = nil
end

-- ==================== Deteccion de juego (Main vs Dungeon) ====================
-- Si existe workspace.DungeonEntrance estamos en el juego MAIN: alli manda
-- AutoDungeonStart y TODO lo de NPCPath arranca DESACTIVADO.
-- Si no existe (o aparece DungeonMap, marcador de la dungeon), estamos en
-- el juego secundario: NPCPath funciona con normalidad.
local inMainGame = false
do
	local deadline = os.clock() + 10
	while os.clock() < deadline do
		if workspace:FindFirstChild("DungeonEntrance") then
			inMainGame = true
			break
		end
		if workspace:FindFirstChild("DungeonMap") then
			break -- marcador de la dungeon: no esperar mas
		end
		task.wait(0.25)
	end
end
print("[NPCPath] Juego detectado: "
	.. (inMainGame and "MAIN (AutoDungeonStart activo, resto desactivado)" or "DUNGEON (NPCPath activo)"))

-- ==================== Whitelist: parejas e independientes ====================
-- Jugadores de confianza. Reglas en todo el sistema:
--  - DUNGEON: NO activan el modo discreto (solo la compania NO
--    whitelist es considerada hostil)
--  - MAIN (AutoPad): NO son hostiles (no se les retrocede, no
--    bloquean el pad, no generan niveles de amenaza). Los miembros
--    de otras parejas NO se evitan ni se esperan entre si
--  - CARRY: solo NUESTRA PAREJA se espera y su solicitud se
--    auto-acepta; los demas miembros whitelist (otras parejas,
--    independientes) se ignoran por completo en el flujo del MAIN
local COUPLES = {
	{ 3769041109, 5480564914 },
	{ 3507490522, 3677074481 },
	{ 5513010056, 5480458677 },
	{ 11970258853, 3490843760 },
	{ 12072293036, 12072225007 },
}

-- Jugadores independientes: no tienen pareja, entran solos
local INDEPENDENT = {
	[2373941702] = true,
	[2702397187] = true,
}

-- Set plano con TODOS los miembros (parejas + independientes)
local WHITELIST = {}
for _, couple in ipairs(COUPLES) do
	WHITELIST[couple[1]] = true
	WHITELIST[couple[2]] = true
end
for userId in pairs(INDEPENDENT) do
	WHITELIST[userId] = true
end

local function isWhitelistedPlayer(player)
	return player ~= nil and WHITELIST[player.UserId] == true
end

-- La PAREJA del jugador local presente en el servidor, o nil si:
--  - somos independientes / no estamos en el whitelist
--  - nuestra pareja no esta conectada a este servidor
local function getMyPartner()
	for _, couple in ipairs(COUPLES) do
		local partnerId
		if couple[1] == LocalPlayer.UserId then
			partnerId = couple[2]
		elseif couple[2] == LocalPlayer.UserId then
			partnerId = couple[1]
		end
		if partnerId then
			for _, other in Players:GetPlayers() do
				if other.UserId == partnerId then
					return other
				end
			end
			return nil
		end
	end
	return nil
end

-- Hay compania NO whitelist (hostil): solo ellos activan el modo discreto
local function hasNonWhitelistCompany()
	for _, other in Players:GetPlayers() do
		if other ~= LocalPlayer and not WHITELIST[other.UserId] then
			return true
		end
	end
	return false
end

-- Jugador NO whitelist que viaja como PASAJERO de un amigo whitelist
-- (esta sentado y algun amigo whitelist tiene el hijo "Seat" en su
-- personaje). Estos pasajeros NO son hostiles: acompanan al grupo y no
-- deben activar la retirada del AutoPad ni marcar el pad como ocupado.
local function isPassengerOfWhitelist(player)
	if player == nil or isWhitelistedPlayer(player) then return false end
	local char = player.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if not hum or not hum.Sit then return false end
	for _, other in Players:GetPlayers() do
		if other ~= player and isWhitelistedPlayer(other) then
			local frChar = other.Character
			if frChar and frChar:FindFirstChild("Seat") then
				return true
			end
		end
	end
	return false
end

-- Carry activo con el amigo (en cualquier direccion). Misma semantica
-- que el juego: el CARRIER tiene un hijo "Seat" en su personaje y el
-- CARRIED queda con Humanoid.Sit = true.
--  - yo cargo al amigo: mi char tiene "Seat" y el amigo esta sentado
--  - el amigo me carga: su char tiene "Seat" y yo estoy sentado
local function isCarryLinked(friend)
	local myChar = LocalPlayer.Character
	local frChar = friend and friend.Character
	if not (myChar and frChar) then return false end
	local myHum = myChar:FindFirstChildOfClass("Humanoid")
	local frHum = frChar:FindFirstChildOfClass("Humanoid")
	if not (myHum and frHum) then return false end
	if myChar:FindFirstChild("Seat") and frHum.Sit then return true end
	if frChar:FindFirstChild("Seat") and myHum.Sit then return true end
	return false
end

-- Estoy siendo cargado por MI PAREJA (ella nos lleva a la dungeon
-- con su propio AutoPad). Los demas miembros whitelist NO cuentan
-- aqui: si otro amigo nos carga, no se libera ninguna pausa
local function isCarriedByPartner()
	local myChar = LocalPlayer.Character
	if not myChar then return false end
	local myHum = myChar:FindFirstChildOfClass("Humanoid")
	if not myHum or not myHum.Sit then return false end
	local partner = getMyPartner()
	if partner then
		local frChar = partner.Character
		if frChar and frChar:FindFirstChild("Seat") then
			return true
		end
	end
	return false
end

-- ==================== AutoDungeonStart (SOLO juego MAIN) ====================
-- Fusion del antiguo script AutoDungeonStart dentro de NPCPath.
-- Si estamos en el juego MAIN (inMainGame = true), esta seccion lleva al
-- jugador en UN SOLO trazo recto a la coordenada fija PAD_STOP hasta que
-- la GUI de la dungeon confirme que estamos dentro, y pulsa START. No
-- usa el PadTrigger para nada (solo la coordenada y la GUI). Vigilancia
-- CONTINUA, incluso durante el cooldown de
-- lanzamiento (~3s tras START). Si hay gente en el pad y tras UN MINUTO
-- seguimos bloqueados, hace server-hop (rejoin a otro servidor con menos
-- jugadores).
-- En la DUNGEON esta seccion no corre (alli manda el auto path normal).
-- Toggle de la GUI (Auto Pad): controla el sistema AutoDungeonStart.
-- Solo tiene efecto en el juego MAIN; en la dungeon la seccion no corre.
local autoPadEnabled = true

local function runAutoDungeonStart()
	local HttpService = game:GetService("HttpService")
	local TeleportService = game:GetService("TeleportService")
	local ReplicatedStorage = game:GetService("ReplicatedStorage")

	local entrance = workspace:FindFirstChild("DungeonEntrance")
	if not entrance then
		warn("[AutoDungeonStart] Sin DungeonEntrance, seccion inactiva")
		return
	end
	-- PadTrigger: SOLO para la logica de intrusos y escape (igual que
	-- en NPCPathOld). El acercamiento/entrada al pad sigue usando la
	-- coordenada fija PAD_STOP.
	local pad = entrance:FindFirstChild("PadTrigger") or entrance:WaitForChild("PadTrigger", 10)
	if not pad then
		warn("[AutoDungeonStart] No se encontró DungeonEntrance.PadTrigger")
		return
	end
	print("[AutoDungeonStart] PadTrigger encontrado @ " .. tostring(pad.Position))

	local remote = ReplicatedStorage:WaitForChild("DungeonPartyRemote", 15)
	if not remote then
		warn("[AutoDungeonStart] No se encontró DungeonPartyRemote")
		return
	end

	print("[AutoDungeonStart] Seccion iniciada, DungeonEntrance encontrada")

	-- ==================== Estado del party (LIDER) ====================
	-- El juego broadcastea los datos del party (leader, members,
	-- launching) por DungeonPartyRemote.OnClientEvent, y el boton START
	-- del juego SOLO aparece/funciona para el LIDER del party (en
	-- DungeonPartyClient: leader == LocalPlayer.UserId); el servidor
	-- valida lo mismo al recibir "start".
	-- BUG QUE ESTO ARREGLA: cuando el carrier lleva al pasajero al pad,
	-- AMBOS hacen "join" (el cliente del juego lo dispara solo, por
	-- proximidad al PadStone, sin importar el carry). Si el join del
	-- pasajero se registro primero, el LIDER del party es el PASAJERO:
	-- el "start" del carrier es rechazado por el servidor y el grupo
	-- se queda en el pad para siempre (ademas guardLaunch assumia exito
	-- al agotar su ventana, asi que nadie reintentaba jamas).
	-- SOLUCION: guardar el estado del party y pulsar START solo desde
	-- el lado que es LIDER (incluido el pasajero carry, que antes estaba
	-- bloqueado en la Fase 0 esperando al carrier); si no somos lider,
	-- esperar a que el lider lance.
	local partyData = nil
	-- ==================== Watchdog de intrusos durante el launching ====================
	-- La lista de miembros del party (NOMBRES) se re-broadcastea por este
	-- remote en cada update (una vez por segundo durante el countdown de
	-- 3s tras pulsar START). Durante el launching (countdown 3->0 / "Entering
	-- the dungeon...") NO hay tiempo para alejarse del pad: si un nombre
	-- NO whitelist aparece en la lista es un INTRUSO colado en el party ->
	-- abort inmediato con un rejoin al MISMO servidor (NO server-hop): al
	-- salir y reentrar se pierde la membresia del party y no se entra a la
	-- dungeon con el. Fuera del launching este watchdog no actua: se
	-- encarga la medida de alejamiento del pad, que tiene tiempo de sobra.
	-- Jerarquia respetada: los PASAJEROS de amigos whitelist (carry) NO son
	-- intrusos, igual que en el resto del script.
	local launchAborted = false
	local launchLogged = false
	local PlayersService = game:GetService("Players")

	-- Resuelve una entrada de la lista members a jugador(es) del servidor.
	-- NOTA (bug del rejoin falso): antes solo se resolvia por UserName
	-- (Players:FindFirstChild). Si el servidor broadcastea la lista en otro
	-- formato (DisplayName, habitual para mostrar nombres en la GUI del
	-- party, o UserId), TODAS las entradas quedaban "sin resolver" y se
	-- trataban como intrusos por defecto -> abort con rejoin inmediato en
	-- cada countdown aunque no hubiera ningun intruso real (el propio
	-- nombre del jugador tambien fallaba si su DisplayName != UserName).
	-- Ahora se resuelve por UserId, UserName y DisplayName, con prioridad
	-- al UserName (unico e infalsificable) sobre el DisplayName (colisionable).
	local function resolveMember(entry)
		if type(entry) == "number" then
			-- entrada numerica: UserId directo
			local p = PlayersService:GetPlayerByUserId(entry)
			if p then return { p } end
			return {}
		end
		local name = tostring(entry)
		-- mi propia entrada (por Name o DisplayName): nunca intruso
		if name == LocalPlayer.Name or name == LocalPlayer.DisplayName then
			return { LocalPlayer }
		end
		local byName = PlayersService:FindFirstChild(name)
		if byName and byName:IsA("Player") then
			-- UserName exacto: resolucion unica y fiable
			return { byName }
		end
		-- DisplayName: puede colisionar entre varios jugadores; recoger
		-- TODOS los que coincidan y decidir en memberIsIntruder
		local matches = {}
		for _, other in PlayersService:GetPlayers() do
			if other.DisplayName == name then
				table.insert(matches, other)
			end
		end
		return matches
	end

	local function memberIsIntruder(entry)
		local matches = resolveMember(entry)
		if #matches == 0 then
			-- Entrada NO resuelta a ningun jugador del servidor: no
			-- verificable -> tratarla como intruso (no arriesgar la dungeon
			-- con el)
			return true
		end
		-- Varios matches (colision de DisplayName): solo es segura si TODOS
		-- los matches son amigos; una colision whitelist+intruso es ambigua
		-- y por seguridad se trata como intrusa
		for _, member in ipairs(matches) do
			if not (member == LocalPlayer
				or isWhitelistedPlayer(member)
				or isPassengerOfWhitelist(member)) then
				return true
			end
		end
		return false
	end
	local function abortLaunchIntruder(intruderName)
		if launchAborted then return end
		if game.JobId == "" then
			-- En Studio no hay JobId: no se puede rejoin al mismo servidor
			warn("[AutoDungeonStart] Intruso en el party durante launching ("
				.. tostring(intruderName) .. ") pero sin JobId (Studio): abort omitido")
			return
		end
		launchAborted = true
		print("[AutoDungeonStart] INTRUSO en el party durante launching: "
			.. tostring(intruderName) .. " -> rejoin inmediato al MISMO servidor")
		TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, LocalPlayer)
	end
	remote.OnClientEvent:Connect(function(data)
		if type(data) == "table" then
			if data.t == "party" then
				partyData = data
				-- DEBUG de diagnostico: log UNA vez por launching la lista
				-- members TAL CUAL la manda el servidor (formato: UserName vs
				-- DisplayName vs UserId), para poder confirmar la causa si
				-- vuelve a haber un abort falso
				if data.launching == true and type(data.members) == "table" then
					if not launchLogged then
						launchLogged = true
						local parts = {}
						for _, m in ipairs(data.members) do
							table.insert(parts, tostring(m))
						end
						print("[AutoDungeonStart] DEBUG members durante launching: "
							.. table.concat(parts, ", "))
					end
				else
					launchLogged = false
				end
				-- Chequeo en CADA update del party (el servidor broadcastea cada
				-- segundo durante el countdown, y esa es la unica via por la que
				-- la lista members puede cambiar): si estamos launching y hay un
				-- nombre no whitelist en members, abort AHORA. Se chequean TODOS
				-- los miembros, no solo los nuevos: si un intruso se colo justo
				-- al pulsar START, el primer update de launching ya lo detecta.
				if data.launching == true and type(data.members) == "table" then
					for _, memberName in ipairs(data.members) do
						if memberIsIntruder(memberName) then
							abortLaunchIntruder(memberName)
							return
						end
					end
				end
			elseif data.t == "error" then
				-- el servidor rechaza join/start con un mensaje: log para diagnostico
				print("[AutoDungeonStart] Error del servidor: " .. tostring(data.text))
			end
		end
	end)
	-- ==================== Chequeo proactivo durante launching (race vs teleport) ====================
	-- PROBLEMA: el watchdog de arriba solo reacciona cuando el servidor
	-- envia un update del party (1 vez por segundo durante el countdown).
	-- Si al llegar el contador a 0 el servidor teleporta directamente SIN
	-- ultimo broadcast (o lo manda mientras ya teleporta), el chequeo por
	-- evento llega tarde: el teleport del servidor nos gana la carrera.
	-- SOLUCION: mientras launching este activo, este bucle re-verifica la
	-- lista members cada 0.05s (20 veces por segundo) usando los datos ya
	-- cacheados en partyData, SIN esperar nuevos broadcasts. En el instante
	-- en que el contador llega a 0 el teleport del servidor es inminente
	-- (mandara SI o SI a todos los de la lista): si hay un nombre/figura NO
	-- whitelist, el rejoin se dispara en milisegundos y abandona el servidor
	-- ANTES de que el teleport del servidor nos capture. El rejoin al MISMO
	-- servidor hace que perdamos la membresia del party: la dungeon arranca
	-- sin nosotros y sin el intruso viendonos.
	task.spawn(function()
		while not launchAborted do
			if partyData
				and partyData.launching == true
				and type(partyData.members) == "table" then
				for _, memberName in ipairs(partyData.members) do
					if memberIsIntruder(memberName) then
						abortLaunchIntruder(memberName)
						return
					end
				end
			end
			task.wait(0.05)
		end
	end)
	local function amLeader()
		return partyData ~= nil and partyData.leader == LocalPlayer.UserId
	end
	local function partyLaunching()
		return partyData ~= nil and partyData.launching == true
	end

	-- ==================== Geometria ====================
	-- OBJETIVO DEL JUGADOR: coordenada fija medida en el mundo (el eje Y
	-- no importa, MoveTo lo resuelve solo). Ya esta dentro del pad a la
	-- distancia perfecta: TODO acercamiento/entrada al pad usa esta
	-- coordenada, nunca la geometria del pad.
	local PAD_STOP = Vector3.new(-142.8, 641.24, 453.169)
	-- GEOMETRIA REAL DEL PAD (logica de intrusos y escape): igual que en
	-- NPCPathOld, la deteccion de intrusos, la ocupacion y el retreat
	-- usan la posicion y el tamano reales del PadTrigger.
	local padCenter = pad.Position
	local halfX = pad.Size.X / 2
	local halfZ = pad.Size.Z / 2
	local floorY = padCenter.Y - pad.Size.Y / 2

	-- Configuración (distancias medidas desde el BORDE del pad real,
	-- usadas SOLO por la logica de intrusos)
	local SCAN_RADIUS = 50
	local PRECAUTION_DIST = 20
	local DANGER_DIST = 10
	local LAUNCH_WINDOW = 6 -- segundos de vigilancia tras pulsar START
	local LAUNCH_GRACE = 5 -- segundos de gracia tras perder la GUI: el
	-- START puede haber sido aceptado aunque el jugador, por inercia al
	-- seguir caminando, se salio unos studs del rango del pad y la GUI
	-- se quito. Durante la gracia se espera la confirmacion launching
	-- del servidor; sin ella tras la gracia = fallo -> volver al pad.
	local BLOCKED_TIMEOUT = 60 -- segundos bloqueado antes de server-hop
	local STEP_STUDS = 1 -- acercamiento gradual al centro hasta que salga la GUI

	local NONE, PRECAUTION, DANGER, CRITICAL = 0, 1, 2, 3
	local LEVEL_NAMES = { [NONE] = "NINGUNA", [PRECAUTION] = "PRECAUCION", [DANGER] = "PELIGRO", [CRITICAL] = "CRITICO" }

	local track = {}
	local launched = false
	local blockedSince = nil
	local hopped = false
	-- WHITELIST: pausa el AutoPad mientras se espera a un amigo
	-- whitelist (cargando el juego o estableciendo el carry). La activa
	-- el watcher de amigos whitelist de mas abajo.
	local whitelistHold = false

	local function getChar()
		local char = LocalPlayer.Character
		if not char or not char.Parent then return nil end
		local hrp = char:FindFirstChild("HumanoidRootPart")
		local hum = char:FindFirstChildOfClass("Humanoid")
		if not (hrp and hum) then return nil end
		return char, hrp, hum
	end

	-- Frenado en seco: al llegar al pad con run activo (26 studs/s), la
	-- inercia lleva al personaje varios studs mas alla del punto de
	-- parada y lo saca del pad (GUI fuera -> retry -> volver a entrar).
	-- Esto detiene el movimiento EN EL INSTANTE de llegada: MoveTo a la
	-- posicion actual cancela el caminado y la velocidad horizontal a
	-- cero elimina el deslizamiento por inercia.
	local function haltChar()
		local char, hrp, hum = getChar()
		if not char then return end
		hum:MoveTo(hrp.Position)
		hrp.AssemblyLinearVelocity = Vector3.new(0, hrp.AssemblyLinearVelocity.Y, 0)
	end

	-- Distancia al BORDE del pad (SOLO para la logica de intrusos: niveles
	-- de amenaza y ocupacion). El acercamiento del jugador nunca usa esta
	-- funcion, usa PAD_STOP directamente.
	local function distToPad(pos)
		local dx = math.abs(pos.X - padCenter.X) - halfX
		local dz = math.abs(pos.Z - padCenter.Z) - halfZ
		return Vector3.new(math.max(dx, 0), 0, math.max(dz, 0)).Magnitude
	end

	local function insidePad(pos)
		return math.abs(pos.X - padCenter.X) <= halfX + 1
			and math.abs(pos.Z - padCenter.Z) <= halfZ + 1
			and pos.Y >= floorY - 3
			and pos.Y <= padCenter.Y + pad.Size.Y / 2 + 6
	end

	local function scan()
		local maxLevel = NONE
		local occupied = false
		for _, other in Players:GetPlayers() do
			-- WHITELIST: los amigos whitelist y sus PASAJEROS (jugadores
			-- NO whitelist que viajan cargados por un amigo) NO son
			-- hostiles: no generan niveles de amenaza, no marcan el pad
			-- como ocupado y jamas se les retrocede
			if other ~= LocalPlayer and not isWhitelistedPlayer(other)
				and not isPassengerOfWhitelist(other) then
				local char = other.Character
				local hrp = char and char:FindFirstChild("HumanoidRootPart")
				local t = track[other.UserId]
				local d = hrp and distToPad(hrp.Position) or math.huge
				if hrp and d <= SCAN_RADIUS then
					if not t then
						t = { prevDist = d, level = NONE }
						track[other.UserId] = t
					end
					local approaching = d < t.prevDist - 0.05
					t.prevDist = d
					local newLevel
					if insidePad(hrp.Position) then
						occupied = true
						newLevel = NONE
					elseif d <= DANGER_DIST then
						if approaching then
							newLevel = (t.level >= DANGER) and CRITICAL or DANGER
						else
							newLevel = DANGER
						end
					elseif approaching and d <= PRECAUTION_DIST then
						newLevel = PRECAUTION
					else
						newLevel = NONE
					end
					if newLevel ~= t.level then
						print(("[AutoDungeonStart] %s -> %s (%.1f studs del pad)"):format(other.Name, LEVEL_NAMES[newLevel], d))
						t.level = newLevel
					end
					if t.level > maxLevel then maxLevel = t.level end
				elseif t then
					track[other.UserId] = nil
				end
			end
		end
		return maxLevel, occupied
	end

	local function getGui()
		local pg = LocalPlayer:FindFirstChild("PlayerGui")
		return pg and pg:FindFirstChild("DungeonPartyGui")
	end

	local function guiVisible()
		local gui = getGui()
		return gui ~= nil and gui.Enabled
	end

	-- Server-hop: rejoin a otro servidor público con menos jugadores
	local function serverHop()
		if hopped then return end
		hopped = true
		print("[AutoDungeonStart] Bloqueado demasiado tiempo, cambiando de servidor...")
		local placeId = game.PlaceId
		local currentJob = game.JobId
		local cursor = ""
		local servers = {}
		for page = 1, 5 do
			local url = "https://games.roblox.com/v1/games/" .. placeId
				.. "/servers/Public?sortOrder=Asc&limit=100"
			if cursor ~= "" then
				url = url .. "&cursor=" .. HttpService:UrlEncode(cursor)
			end
			local success, response = pcall(function()
				return game:HttpGet(url)
			end)
			if not success then
				warn("Error consultando servidores:", response)
				break
			end
			local data = HttpService:JSONDecode(response)
			for _, server in ipairs(data.data) do
				if server.id ~= currentJob and server.playing < server.maxPlayers then
					table.insert(servers, server)
				end
			end
			cursor = data.nextPageCursor or ""
			if cursor == "" then break end
		end
		if #servers == 0 then
			warn("No se encontraron servidores disponibles")
			hopped = false
			return
		end
		table.sort(servers, function(a, b)
			return a.playing < b.playing
		end)
		print("Entrando al servidor con", servers[1].playing, "jugadores")
		TeleportService:TeleportToPlaceInstance(placeId, servers[1].id, LocalPlayer)
	end

	-- Registra el tiempo de bloqueo; si supera BLOCKED_TIMEOUT hace server-hop
	local function updateBlocked(level, occupied)
		if occupied or level >= DANGER then
			if not blockedSince then
				blockedSince = os.clock()
			end
			if os.clock() - blockedSince >= BLOCKED_TIMEOUT then
				serverHop()
			end
		else
			blockedSince = nil
		end
	end

	local function retreatUntilClear()
		while true do
			local char, hrp, hum = getChar()
			if not char then return end
			local level, occupied = scan()
			updateBlocked(level, occupied)
			if hopped then return end
			if level < DANGER and not (occupied and insidePad(hrp.Position)) then
				return
			end
			local rel = Vector3.new(hrp.Position.X - padCenter.X, 0, hrp.Position.Z - padCenter.Z)
			local u
			if rel.Magnitude > 0.1 then u = rel.Unit else u = Vector3.new(1, 0, 0) end
			local away = padCenter + u * 35
			hum:MoveTo(Vector3.new(away.X, floorY, away.Z))
			task.wait(0.2)
		end
	end

	local function walkToMonitored(target, timeout)
		local char, hrp, hum = getChar()
		if not char then return "dead" end
		timeout = timeout or 12
		hum:MoveTo(target)
		local t0 = os.clock()
		-- Deteccion de atasco: si la posicion no avanza, el MoveTo esta
		-- bloqueado por geometria (el AutoPad no usa PathfindingService).
		-- Sin progreso -> saltar; si sigue bloqueado -> avanzar el CFrame
		-- del HRP directamente hacia el objetivo (el personaje es del
		-- cliente, asi que el movimiento replica al servidor solo).
		local lastPos = hrp.Position
		local lastProgressAt = os.clock()
		while os.clock() - t0 < timeout do
			char, hrp, hum = getChar()
			if not char then return "dead" end
			-- WHITELIST: un amigo se unio a mitad del camino, pausar
			if whitelistHold then return "hold" end
			local level, occupied = scan()
			updateBlocked(level, occupied)
			if hopped then return "hopped" end
			if level >= CRITICAL or (occupied and insidePad(hrp.Position)) then
				retreatUntilClear()
				return "abort"
			end
			if occupied or level >= DANGER then
				return "hold"
			end
			local flat = Vector3.new(hrp.Position.X - target.X, 0, hrp.Position.Z - target.Z)
			if flat.Magnitude <= 1 then
				return "ok"
			end
			-- Atasco: sin progreso en 2s -> saltar; sin progreso en 4s ->
			-- empujon de CFrame de 8 studs hacia el objetivo (se repite
			-- cada 4s de atasco hasta llegar o agotar el timeout). Asi el
			-- AutoPad NUNCA queda parado mirando al pad sin avanzar.
			if (lastPos - hrp.Position).Magnitude < 0.25 then
				if os.clock() - lastProgressAt >= 2 then
					hum.Jump = true
				end
				if os.clock() - lastProgressAt >= 4 then
					local step = math.min(flat.Magnitude, 8)
					hrp.CFrame = CFrame.new(hrp.Position + flat.Unit * step)
				end
			else
				lastPos = hrp.Position
				lastProgressAt = os.clock()
			end
			hum:MoveTo(target)
			-- NOTA: intervalo corto (0.05s) a proposito: con run de 26 studs/s,
			-- un intervalo de 0.2s dejaba pasar 5.2 studs entre chequeos y el
			-- personaje se pasaba del objetivo (y del pad). Con 0.05s el
			-- sobrepaso maximo es ~1.3 studs.
			task.wait(0.05)
		end
		return "timeout"
	end

	local function guardLaunch()
		local t0 = os.clock()
		while true do
			local char, hrp, hum = getChar()
			if not char then return false end
			-- UNICA senal de exito: el servidor acepto el START (party en
			-- "launching"). NOTA: la dungeon es OTRO juego al que se nos
			-- teletransporta, asi que tras el lanzamiento real este script
			-- deja de importar aqui: no hay nada que verificar despues.
			if partyLaunching() then
				launched = true
				print("[AutoDungeonStart] Lanzamiento confirmado (party launching)")
				return true
			end
			-- CASO GUI DESAPARECIDA: NO decidir de inmediato. Puede ser un
			-- FALLO real (el join/START no funcionaron) O un exito en curso:
			-- el jugador pudo pulsar START correctamente y, por inercia al
			-- seguir caminando, salir unos studs del rango del pad, con lo
			-- que la GUI se quita AUNQUE el servidor ya acepto el START.
			-- SOLUCION: periodo de gracia (LAUNCH_GRACE): mientras dure, se
			-- sigue esperando la confirmacion launching (que el servidor
			-- broadcastea aunque ya no estemos en el rango del pad). Si
			-- aparece -> exito. Si la gracia se agota sin confirmacion ->
			-- fallo real, volver a caminar al pad desde la Fase 0 (el viejo
			-- falso positivo congelaba el AutoPad eternamente tras UN solo
			-- intento; eso es lo que se corrige aqui).
			if not guiVisible() or distToPad(hrp.Position) > 25 then
				print("[AutoDungeonStart] GUI desaparecida: esperando gracia de "
					.. LAUNCH_GRACE .. "s para confirmar launching...")
				local graceT0 = os.clock()
				while os.clock() - graceT0 < LAUNCH_GRACE do
					if partyLaunching() then
						launched = true
						print("[AutoDungeonStart] Lanzamiento confirmado durante la gracia (party launching)")
						return true
					end
					task.wait(0.2)
				end
				print("[AutoDungeonStart] GUI desaparecida sin launching tras la gracia: fallo, volviendo al pad")
				return false
			end
			if os.clock() - t0 > LAUNCH_WINDOW then
				-- NOTA: antes, al agotar la ventana se assumia exito
				-- (launched = true / return true), lo que congelaba el sistema
				-- cuando el start era rechazado (la GUI seguia visible, nadie
				-- reintentaba y el grupo nunca entraba a la dungeon).
				-- Ahora: sin señal de lanzamiento = fallo -> "retry".
				print("[AutoDungeonStart] Sin lanzamiento tras START, reintentando")
				return false
			end
			local level, occupied = scan()
			updateBlocked(level, occupied)
			if hopped then return false end
			if level >= DANGER or occupied then
				print("[AutoDungeonStart] Amenaza durante el lanzamiento, saliendo del pad")
				retreatUntilClear()
				return false
			end
			task.wait(0.1)
		end
	end

	-- Pulsa START (solo si somos el LIDER del party: el servidor rechaza
	-- el start de cualquier otro miembro) y vigila el lanzamiento. Si
	-- no somos lider, espera a que el lider lance (el amigo whitelist
	-- tambien tiene este script y pulsara START desde su lado si el es
	-- el lider, aunque nos este cargando al pad).
	local function doStart()
		-- WHITELIST: no lanzarse solo si un amigo acaba de unirse
		while whitelistHold do
			if not autoPadEnabled then return "disabled" end
			task.wait(0.5)
		end
		if not guiVisible() then
			-- el watcher nos saco del pad mientras esperabamos al amigo
			return "retry"
		end
		if partyLaunching() then
			-- ya aceptaron un START previo: solo vigilar el lanzamiento
			return guardLaunch() and "ok" or "retry"
		end
		if not amLeader() then
			-- no somos lider: NO enviar start (el servidor lo rechazaria
			-- con "only the leader can start" y el grupo no entraria).
			-- Esperar al lider; si no lanza a tiempo, reintentar.
			local t0 = os.clock()
			while os.clock() - t0 < 20 do
				if not autoPadEnabled then return "disabled" end
				if whitelistHold then return "hold" end
				local char, hrp, hum = getChar()
				if not char then return "dead" end
				-- Exito SOLO si el lider lanzo de verdad (party launching).
				-- CASO GUI DESAPARECIDA: misma logica de gracia que guardLaunch:
				-- la GUI puede quitarse porque el lider (o nosotros, por inercia
				-- al caminar) salio del rango del pad AUNQUE el START ya fue
				-- aceptado. Durante LAUNCH_GRACE se espera la confirmacion
				-- launching; sin ella tras la gracia = fallo -> volver al pad.
				if partyLaunching() then
					launched = true
					print("[AutoDungeonStart] Lanzado a la mazmorra (START del lider)")
					return "ok"
				end
				if not guiVisible() or distToPad(hrp.Position) > 25 then
					print("[AutoDungeonStart] GUI desaparecida (esperando lider): gracia de "
						.. LAUNCH_GRACE .. "s para confirmar launching...")
					local graceT0 = os.clock()
					while os.clock() - graceT0 < LAUNCH_GRACE do
						if not autoPadEnabled then return "disabled" end
						if whitelistHold then return "hold" end
						if partyLaunching() then
							launched = true
							print("[AutoDungeonStart] Lanzado a la mazmorra (START del lider, confirmado en gracia)")
							return "ok"
						end
						task.wait(0.2)
					end
					print("[AutoDungeonStart] GUI desaparecida sin START del lider tras la gracia: fallo, volviendo al pad")
					return "retry"
				end
				task.wait(0.5)
			end
			print("[AutoDungeonStart] El lider no pulso START a tiempo, reintentando")
			return "retry"
		end
		remote:FireServer("start")
		print("[AutoDungeonStart] START enviado (somos el lider), vigilando lanzamiento...")
		if guardLaunch() then
			return "ok"
		end
		return "retry"
	end

	-- ==================== Watcher de la PAREJA ====================
	-- En el juego MAIN chequea CADA SEGUNDO NUESTRA PAREJA y coordina
	-- la entrada conjunta a la dungeon:
	--  1. Sin pareja en el servidor (o jugador independiente): no se
	--     espera a NADIE. Los demas miembros whitelist (otras parejas,
	--     independientes) se ignoran por completo
	--  2. Pareja sin personaje todavia (cargando el juego) -> pausar
	--     el AutoPad hasta 20 segundos extra mientras le carga
	--  3. Pareja con personaje listo -> enviarle request de carry
	--     (reintento cada 3s); como la pareja tambien tiene el script,
	--     la auto-acepta
	--  4. TIMEOUT de carry: si tras 20 segundos listos el carry no se
	--     establece, renuncio a la pareja y sigo solo
	--  5. Carry activo con la pareja (en cualquier direccion) ->
	--     liberar la pausa: el AutoPad nos lanza JUNTOS a la dungeon
	local wlFriendSeen = nil
	local wlSeenAt = 0
	local wlRequestAt = 0
	local wlLoadedAt = 0
	local wlGivenUp = false

	local function stepOffPad()
		local char, hrp, hum = getChar()
		if not char then return end
		local rel = Vector3.new(hrp.Position.X - padCenter.X, 0, hrp.Position.Z - padCenter.Z)
		local u
		if rel.Magnitude > 0.1 then u = rel.Unit else u = Vector3.new(1, 0, 0) end
		local away = padCenter + u * 35
		hum:MoveTo(Vector3.new(away.X, floorY, away.Z))
	end

	task.spawn(function()
		while true do
			task.wait(1)
			if autoPadEnabled then
				local partner = getMyPartner()
				-- carry activo con la pareja (en cualquier direccion):
				-- liberar la pausa, vamos juntos
				local linked = isCarriedByPartner()
					or (partner ~= nil and isCarryLinked(partner))
				if not partner or wlGivenUp then
					-- sin pareja en el servidor, jugador independiente o
					-- pareja renunciada por timeout: no esperar a NADIE.
					-- Los demas miembros whitelist se ignoran (no se les
					-- espera, no se les pide carry)
					wlFriendSeen = nil
					whitelistHold = false
				elseif linked then
					-- carry activo: liberar la pausa (vamos juntos)
					whitelistHold = false
				else
					if wlFriendSeen ~= partner then
						wlFriendSeen = partner
						wlSeenAt = os.clock()
						wlRequestAt = 0
						wlLoadedAt = 0
						print("[AutoDungeonStart] Pareja detectada: " .. partner.Name)
					end
					local frChar = partner.Character
					local frHrp = frChar and frChar:FindFirstChild("HumanoidRootPart")
					local frHum = frChar and frChar:FindFirstChildOfClass("Humanoid")
					local loaded = frHrp ~= nil and frHum ~= nil and frHum.Health > 0
					if loaded then
						if wlLoadedAt == 0 then
							wlLoadedAt = os.clock()
						end
						-- TIMEOUT: si tras 20s listos el carry no se
						-- establece, renunciar a la pareja y seguir solo
						if os.clock() - wlLoadedAt >= 20 then
							print("[AutoDungeonStart] Timeout de carry con " .. partner.Name .. ", renunciando")
							wlGivenUp = true
							wlFriendSeen = nil
							whitelistHold = false
						else
							-- pareja lista: pedirle carry (reintento cada 3s)
							whitelistHold = true
							if os.clock() - wlRequestAt >= 3 then
								local events = ReplicatedStorage:FindFirstChild("Events")
								local ev = events and events:FindFirstChild("CarryEvent")
								if ev then
									ev:FireServer(partner, "request_carry")
									wlRequestAt = os.clock()
									print("[AutoDungeonStart] Carry enviado a " .. partner.Name)
								end
							end
						end
					else
						-- pareja cargando el juego: esperar hasta 20s extra
						whitelistHold = (os.clock() - wlSeenAt) < 20
					end
					-- si estoy dentro del pad, salir para no lanzarme solo
					if whitelistHold then
						local char, hrp, hum = getChar()
						if char and (guiVisible() or insidePad(hrp.Position)) then
							print("[AutoDungeonStart] Saliendo del pad para esperar a la pareja")
							stepOffPad()
						end
					end
				end
			else
				whitelistHold = false
			end
		end
	end)

	local function attempt()
		-- Fase 0: esperar a que el pad esté libre y sin peligro
		while true do
			if not autoPadEnabled then return "disabled" end
			-- WHITELIST: pausa mientras esperamos a un amigo whitelist o
			-- mientras un amigo whitelist nos lleva cargados (el nos lleva
			-- a la dungeon con su propio AutoPad)
			-- EXCEPCION LIDER: si ya estamos dentro del party como LIDER con
			-- la GUI visible (tipico cuando el carrier nos lleva al pad y
			-- nuestro "join" se registro primero que el suyo), SOMOS
			-- nosotros quien debe pulsar START: no esperar al carrier,
			-- ir directo a doStart.
			while (whitelistHold or isCarriedByPartner())
				and not (guiVisible() and amLeader() and not partyLaunching()) do
				if not autoPadEnabled then return "disabled" end
				task.wait(0.5)
			end
			if guiVisible() and amLeader() and not partyLaunching() then
				print("[AutoDungeonStart] Atajo: en el pad como lider del party, pulsando START")
				return doStart()
			end
			-- Atajo PASAJERO: ya dentro del pad con la GUI visible y un
			-- party registrado del que NO somos lider: ir directo a
			-- doStart, que espera a que el lider pulse START. Antes cada
			-- reintento re-caminaba las fases 1-2 (salir del pad y volver
			-- a entrar), perdiendo tiempo y arriesgando perder el join.
			if guiVisible() and partyData ~= nil and not amLeader() and not partyLaunching() then
				print("[AutoDungeonStart] Atajo: en el pad como pasajero, esperando al lider")
				return doStart()
			end
			local char, hrp, hum = getChar()
			if not char then return "dead" end
			local level, occupied = scan()
			updateBlocked(level, occupied)
			if hopped then return "hopped" end
			if level >= CRITICAL or (occupied and insidePad(hrp.Position)) then
				retreatUntilClear()
			elseif occupied or level >= DANGER then
				task.wait(0.3)
			else
				break
			end
		end

		local char, hrp, hum = getChar()
		if not char then return "dead" end

		-- Fase 1: UN SOLO trazo recto a la coordenada exacta PAD_STOP.
		-- Sin pasos graduales ni frenados: el jugador camina directo
		-- a la coordenada y se detiene al llegar.
		print("[AutoDungeonStart] Fase 1: caminando en linea recta a la coordenada")
		local st = walkToMonitored(Vector3.new(PAD_STOP.X, floorY, PAD_STOP.Z), 20)
		if st ~= "ok" then
			return st
		end

		char, hrp, hum = getChar()
		if not char then return "dead" end

		-- Fase 2: esperar en la coordenada a que salga la GUI
		local t0 = os.clock()
		while os.clock() - t0 < 15 do
			if not autoPadEnabled then return "disabled" end
			if whitelistHold then return "hold" end
			if guiVisible() then break end
			char, hrp, hum = getChar()
			if not char then return "dead" end
			local level, occupied = scan()
			updateBlocked(level, occupied)
			if hopped then return "hopped" end
			if level >= CRITICAL or (occupied and insidePad(hrp.Position)) then
				retreatUntilClear()
				return "abort"
			end
			if occupied or level >= DANGER then
				return "hold"
			end
			task.wait(0.2)
		end

		if not guiVisible() then
			print("[AutoDungeonStart] La GUI no apareció, reintentando")
			return "retry"
		end

		-- GUI visible = estamos en la coordenada con el join registrado

		-- Fase 3: START y vigilar el cooldown de lanzamiento
		-- NOTA LIDER: el servidor solo acepta "start" del LIDER del
		-- party; doStart comprueba el liderazgo y, si no lo somos, espera
		-- a que el lider lance en vez de enviar un start rechazado
		return doStart()
	end

	local function onCharacterAdded(character)
		print("[AutoDungeonStart] Personaje detectado, esperando 1s...")
		task.wait(1)
		while not launched do
			if hopped then break end
			if LocalPlayer.Character ~= character or not character.Parent then break end
			-- Si el toggle Auto Pad se apago, pausar hasta que se reactive
			if not autoPadEnabled then
				task.wait(0.5)
				continue
			end
			print("[AutoDungeonStart] Iniciando attempt()")
			local status = attempt()
			print("[AutoDungeonStart] attempt() termino con estado: " .. tostring(status))
			-- SOLO el exito ("ok") y el server-hop ("hopped") terminan el
			-- ciclo. TODO lo demas REINTENTA: antes, un "dead" momentaneo
			-- (personaje sin HRP/Humanoid un instante, sin haber muerto de
			-- verdad) abortaba el bucle para siempre y el AutoPad quedaba
			-- congelado sin volver a ir al pad nunca (bug: "va al pad una
			-- vez y si falla no hace nada"). Si el personaje murio de
			-- verdad, el break de arriba (Character ~= character) corta
			-- el ciclo y el respawn relanza uno nuevo.
			if status == "ok" or status == "hopped" then break end
			task.wait(0.5)
		end
	end

	LocalPlayer.CharacterAdded:Connect(onCharacterAdded)
	if LocalPlayer.Character then
		onCharacterAdded(LocalPlayer.Character)
	end
end

if inMainGame then
	-- Corre en su propio hilo para no bloquear el resto del script
	-- (WaitForChild del remote/pad puede tardar varios segundos)
	task.spawn(runAutoDungeonStart)
end

-- ==================== Anti-Lag (anti-AFK + optimizacion grafica) ====================
-- OBJETIVO: reducir el consumo del cliente en sesiones largas de auto path:
--  1. Anti-AFK: cuando Roblox marca al jugador como idle (20 min sin
--     input), se captura el controlador y se simula un click para
--     evitar el kick automatico.
--  2. Optimizacion grafica: apaga sombras globales y niebla, baja el
--     brillo a 0, fuerza la calidad de render al minimo, desactiva los
--     efectos de post-proceso del Lighting, y simplifica el decorado
--     visual de las instancias (materiales Plastic sin reflectance,
--     decals/textures invisibles, particulas y trails con lifetime 0,
--     explosiones minimizadas, Fire/SpotLight/Smoke apagados).
-- NOTA: NO se toca ninguna propiedad de agua del Terrain (WaterWaveSize,
-- WaterWaveSpeed, WaterReflectance, WaterTransparency) porque este
-- juego NO tiene agua.
-- NOTA: como el resto de este script, los cambios en instancias son
-- SOLO locales (el servidor y otros jugadores no se ven afectados).
-- NOTA: se aplica una pasada inicial sobre todo lo existente y se
-- conecta game.DescendantAdded para capturar instancias que repliquen
-- tarde al cliente (mismo patron que el resto de secciones).
local VirtualUser = game:GetService("VirtualUser")

-- Anti-AFK: reaccion al evento Idled del LocalPlayer
LocalPlayer.Idled:Connect(function()
	VirtualUser:CaptureController()
	VirtualUser:ClickButton2(Vector2.new())
end)

-- Optimizacion del Lighting y de la calidad de render
local Lighting = game:GetService("Lighting")
Lighting.GlobalShadows = false
Lighting.FogEnd = 9e9
Lighting.Brightness = 0
settings().Rendering.QualityLevel = Enum.QualityLevel.Level01

-- Aplica la optimizacion grafica a una instancia (idempotente).
-- Los PostEffect (Bloom, Blur, SunRays...) viven como hijos del Lighting,
-- que tambien es descendiente de game, asi que quedan cubiertos aqui.
local function optimizeForLag(v)
	if v:IsA("BasePart") then
		v.Material = Enum.Material.Plastic
		v.Reflectance = 0
	elseif v:IsA("Decal") or v:IsA("Texture") then
		v.Transparency = 1
	elseif v:IsA("ParticleEmitter") or v:IsA("Trail") then
		v.Lifetime = NumberRange.new(0)
	elseif v:IsA("Explosion") then
		v.BlastPressure = 1
		v.BlastRadius = 1
	elseif v:IsA("Fire") or v:IsA("SpotLight") or v:IsA("Smoke") then
		v.Enabled = false
	elseif v:IsA("PostEffect") then
		v.Enabled = false
	end
end

-- Pasada inicial sobre todo lo que ya existe en el cliente
task.spawn(function()
	for _, v in ipairs(game:GetDescendants()) do
		pcall(optimizeForLag, v)
	end
	print("[NPCPath] Anti-Lag: pasada inicial de optimizacion grafica completada")
end)

-- Capturar instancias que repliquen tarde al cliente
game.DescendantAdded:Connect(function(v)
	pcall(optimizeForLag, v)
end)

-- ==================== Config ====================
-- Constantes ajustables. La velocidad se puede cambiar en la GUI (TextBox + OK).
-- NOTA: todas las distancias estan en studs.
local CONFIG = {
	SPEED = 200,                 -- velocidad de desplazamiento (studs/seg). Se aplica
	-- como magnitud del Vector3 del BodyVelocity
	ARRIVE_DISTANCE = 5,         -- distancia al objetivo a la que se considera
	-- "llegado" y se detiene (velocity = 0)
	SCAN_INTERVAL = 0.2,         -- cada cuantos segundos se revalida el objetivo NPC
	LOW_HEALTH_THRESHOLD = 0.2, -- fraccion de vida (0-1) bajo la cual un NPC se
	-- prioriza para rematarlo antes que otros
	PROMPT_SCAN_INTERVAL = 4,    -- cada cuantos segundos se re-escanean los prompts
	-- del workspace (escaneo completo de descendientes)
	PROMPT_ARRIVE_DISTANCE = 6,  -- distancia maxima a la que se intenta activar un
	-- prompt (se compara tambien con su
	-- MaxActivationDistance y se usa el menor)
	-- Nest (escaneo periodico, mismo patron que los prompts)
	NEST_SCAN_INTERVAL = 4,     -- cada cuantos segundos se escanea el NestSpot
	-- buscando un Model con HumanoidRootPart
	NEST_VERTICAL_OFFSET = 10,  -- studs en Y por encima del Nest a los que
	-- se coloca el jugador
	-- Dodge (latigazo de cola RexWhip2Animation de los NPCs)
	DODGE_ANIMATION_ID = "rbxassetid://135217978919993", -- animacion que dispara el dodge
	DODGE_ANIMATION_NAME = "RexWhip2Animation",         -- verificacion secundaria por nombre
	DANGER_RADIUS = 30,          -- studs: radio de peligro alrededor del NPC atacante.
	-- El atacante solo se esquiva si esta a MENOS de
	-- esta distancia del jugador, y el NPC seguro al
	-- que retargetear debe estar a MAS de esta
	-- distancia del atacante
	DODGE_HEIGHT = 20,           -- studs por encima del atacante cuando no hay
	-- ningun NPC seguro (solo queda el atacante)
	DODGE_DURATION = 1,          -- segundos de suspension sobre el atacante y
	-- duracion de la ventana de peligro del retarget
	DODGE_COOLDOWN = 1,          -- segundos minimos entre dodges
	DODGE_POLL_INTERVAL = 0.2,  -- sondeo de respaldo de animaciones en curso
	-- Auto Carry (solicitar carry al amigo seleccionado en la UI)
	CARRY_HEIGHT = 30,          -- studs por encima del amigo donde se coloca
	-- el jugador antes de pedir el carry
	CARRY_WAIT_TIMEOUT = 10,   -- segundos esperando aceptacion antes de
	-- reintentar la solicitud de carry
	CARRY_RETRY_DELAY = 3,      -- segundos minimos entre envios de request
	-- Reset Character (segun el nivel del jugador o de su pareja)
	-- El nivel se lee UNA sola vez al inicio de la dungeon desde la
	-- leaderboard nativa (leaderstats.Level). Si la pareja esta en el
	-- servidor, manda el nivel MAS ALTO de los dos.
	RESET_TIERS = {
		-- nivel < 20k: reset al limpiar la wave 6 de City
		{ maxLevel = 20000, theme = "City", wave = 6 },
		-- nivel < 40k: reset al limpiar la wave 6 de Neon
		{ maxLevel = 40000, theme = "Neon", wave = 6 },
		-- nivel >= 40k: reset al limpiar la wave 5 de Rainbow (Neon)
		-- NOTA: el tema se empareja por SUBCADENA dentro del tema que envia
		-- el servidor (string.find(msg.theme, tier.theme)). El minimapa y el
		-- atributo DungeonLighting se llaman "Rainbow" (sin "Neon"), asi que
		-- usar "Rainbow Neon" como tier NUNCA emparejaba y el reset no se
		-- disparaba para niveles >= 40k. Con "Rainbow" empareja tanto si el
		-- servidor envia "Rainbow" como si envia "Rainbow Neon".
		{ maxLevel = math.huge, theme = "Rainbow", wave = 5 },
	},
	RESET_DELAY = 4,          -- segundos tras limpiar la wave antes de hacer
	-- reset del personaje (BreakJoints)
	RESET_COOLDOWN = 1,     -- segundos de cooldown tras el reset
	-- para evitar el anti-cheat
	-- Limpieza de builds (Area1Build/2/3 de cada minimapa)
	BUILD_DELETE_INTERVAL = 0.25, -- segundos entre tandas de eliminacion
	-- de build (dentro de cada tanda se borran varias cosas limitadas
	-- por presupuesto de tiempo, para evitar picos de lag al destruir)
	BUILD_SWEEP_BUDGET = 0.004, -- segundos (4 ms) de trabajo maximo por tanda
	BUILD_IDLE_INTERVAL = 2, -- segundos entre re-chequeos una vez limpio el
	-- barrido inicial (sigue capturando instancias que replican tarde)
}

-- Toggles de estado del sistema (se controlan desde la GUI):
-- enabled            -> master switch de todo el movimiento automatico
-- autoAttackEnabled -> fuerza que el Auto Attack de la topbar este activo
-- autoCollectEnabled -> Auto Press: ir a los ProximityPrompts y activarlos
-- autopickupEnabled -> Auto Pick Up: prioriza objetos de DungeonPickups
-- NOTA: TODO activado por defecto excepto Auto Carry (el usuario debe
-- seleccionar un amigo en la lista antes de activarlo)
-- NOTA: en el juego MAIN todo arranca DESACTIVADO (inMainGame = true);
-- en la dungeon arranca activado como siempre.
local enabled = not inMainGame
local autoAttackEnabled = not inMainGame

-- ==================== Deteccion de companeros de dungeon ====================
-- PRIMER chequeo antes de activar el autofarm: si hay OTRO jugador NO
-- whitelist en la dungeon, el sistema entra en MODO DISCRETO (los
-- amigos de la whitelist NO cuentan como compania hostil):
--  - NO flota: se mueve caminando con Humanoid:MoveTo (como AutoPad) y
--    con colision normal, en vez de BodyVelocity + no-colision
--  - NO auto apuntado: el auto skill no castea a los NPCs
--  - El dodge NO hace hover (solo retarget a un NPC seguro, caminando)
-- Si estamos solos, se restaura el comportamiento normal (flotar + skill).
-- NOTA: la deteccion es por lista de jugadores del servidor: en la
-- dungeon, todos los jugadores del servidor estan en la misma dungeon.
-- NOTA: se re-chequea cada 2s (watcher en la seccion de Movimiento
-- discreto) para conmutar en caliente si alguien entra o sale.
local discreetMode = false
if not inMainGame then
	-- WHITELIST: los amigos whitelist NO activan el modo discreto;
	-- solo lo activa la compania NO whitelist (jugadores hostiles)
	discreetMode = hasNonWhitelistCompany()
	if discreetMode then
		print("[NPCPath] Companeros NO whitelist en la dungeon: MODO DISCRETO (caminando, sin auto skill)")
	else
		print("[NPCPath] Dungeon sin companeros hostiles: modo normal (flotando + auto skill)")
	end
end

-- ==================== Colision ====================
-- Quita la colision TOTAL del jugador con el workspace:
-- fuerza CanCollide = false en todas las partes del personaje
-- en cada frame. Se aplica constantemente porque el Humanoid
-- reactiva la colision de las partes por si solo.
-- NOTA: sin este loop, el Humanoid restauraria CanCollide automaticamente.
-- NOTA: con la colision off el jugador atravesaria el suelo, por eso el
-- sistema NUNCA destruye el BodyVelocity mientras el auto path este activo
-- (ver freezeInPlace): mantiene Velocity = 0 para suspenderlo en el aire.
-- collisionEnabled = true  -> colision desactivada (atraviesa todo)
-- collisionEnabled = false -> colision normal del juego
-- (el nombre es contra-intuitivo: true significa "aplicar no-colision")
-- FIJO POR MAPA (ya no hay toggle en la GUI): en el MAIN el jugador tiene
-- colision normal; en la DUNGEON no tiene colision (atraviesa todo).
local collisionEnabled = not inMainGame

local function applyNoCollision(char)
	-- Recorre TODAS las partes del personaje y apaga CanCollide.
	-- Es idempotente: se puede llamar cada frame sin problema.
	if not char then
		return
	end

	for _, part in ipairs(char:GetDescendants()) do
		if part:IsA("BasePart") and part.CanCollide then
			part.CanCollide = false
		end
	end
end

RunService.Heartbeat:Connect(function()
	-- MODO DISCRETO: con companeros en la dungeon se restaura la colision
	-- normal (el jugador camina de verdad, no atraviesa paredes ni flota)
	if collisionEnabled and not discreetMode then
		local char = LocalPlayer.Character
		if char then
			applyNoCollision(char)
		end
	end
end)

-- ==================== Auto Attack (TopbarPlus) ====================
-- OBJETIVO: mantener activo el sistema "Auto Attack" del juego, cuyo boton
-- vive en la topbar (libreria Icon de ReplicatedStorage, aka TopbarPlus).
--
-- PROBLEMA QUE RESUELVE: el estado del icono (icon.isSelected) NO es fuente
-- de verdad (puede desincronizarse: el juego puede desactivar el auto attack
-- internamente, el jugador puede morir, o el icono puede quedar marcado sin
-- que el ataque este corriendo). Por eso se usa el label AutoAttackState de
-- CenterNotification como indicador REAL:
--   Visible == true  -> auto attack activo de verdad
--   Visible == false -> desactivado (a mano, por fallo o por muerte)
--
-- FLUJO: cada 5 segundos, si el label no esta visible y el jugador vive y no
-- esta en arena, se re-intenta la activacion con deselect + select (esto
-- fuerza a que el evento "selected" del juego se re-dispare).
local function getAutoAttackStateLabel()
	-- Busca PlayerGui.CenterNotification.AutoAttackState.
	-- Usa FindFirstChild (nunca WaitForChild) para no bloquear el hilo.
	local playerGui = LocalPlayer:FindFirstChild("PlayerGui")
	if not playerGui then return nil end
	local center = playerGui:FindFirstChild("CenterNotification")
	if not center then return nil end
	return center:FindFirstChild("AutoAttackState")
end

local function isPlayerAlive()
	local char = LocalPlayer.Character
	if not char then return false end
	local hum = char:FindFirstChildOfClass("Humanoid")
	return hum ~= nil and hum.Health > 0
end

local function tryActivateAutoAttack()
	if not IconLib then return end
	local icon = IconLib.getIcon("AutoAttack")
	if not icon then return end

	-- Si el icono dice seleccionado pero el label real no esta
	-- visible, hay una desincronizacion: forzar deselect + select
	-- para que el evento "selected" del juego se re-dispare
	if icon.isSelected then
		icon:deselect()
		task.wait(0.1)
	end
	icon:select()
end

-- MODO DISCRETO: apagar el AutoAttack de la topbar si esta activo
local function tryDeactivateAutoAttack()
	if not IconLib then return end
	local icon = IconLib.getIcon("AutoAttack")
	if icon and icon.isSelected then
		icon:deselect()
	end
end

task.spawn(function()
	while true do
		if autoAttackEnabled then
			pcall(function()
				-- Check SIEMPRE cada 5 segundos: el auto attack esta
				-- activo solo si AutoAttackState.Visible es true.
				-- Si es false (desactivado a mano, fallo, o muerte),
				-- reactivarlo mientras el jugador viva y no este en arena.
				local label = getAutoAttackStateLabel()
				-- MODO DISCRETO: con compania NO whitelist en la dungeon el
				-- AutoAttack se APAGA y no se re-activa (atacar con compania
				-- delataria el autofarm); se re-activa solo cuando el intruso
				-- se vaya (discreetMode = false).
				if discreetMode then
					if label and label.Visible then
						tryDeactivateAutoAttack()
					end
				elseif label and not label.Visible then
					local char = LocalPlayer.Character
					if isPlayerAlive()
						and not char:FindFirstChild("InArena") then
						tryActivateAutoAttack()
					end
				end
			end)
		end
		task.wait(5)
	end
end)

-- ==================== Estado (BodyVelocity) ====================
-- El movimiento NO usa Humanoid:MoveTo ni Pathfinding. Usa un BodyVelocity
-- pegado al HumanoidRootPart que empuja al jugador en linea recta hacia el
-- objetivo. Solo hay UN BodyVelocity a la vez (moveVelocity).
--
-- moveVelocity -> referencia al BodyVelocity actual (o nil si no existe)
-- currentTarget -> modelo NPC hacia el que se dirige (o nil)
local moveVelocity = nil
local currentTarget = nil

-- Destruye el BodyVelocity actual. Solo se llama cuando el auto path se
-- desactiva por completo o el jugador muere (en esos casos la colision se
-- restaura y caer es aceptable).
local function destroyVelocity()
	if moveVelocity then
		moveVelocity:Destroy()
		moveVelocity = nil
	end
end

local freezeActive = false

local function ensureVelocity(hrp)
	-- Si se vuelve a mover, el freeze termino: resetear el estado
	freezeActive = false
	if not moveVelocity or not moveVelocity.Parent then
		destroyVelocity()

		local bv = Instance.new("BodyVelocity")
		bv.MaxForce = Vector3.new(1e5, 1e5, 1e5)
		bv.P = 1250
		bv.Velocity = Vector3.zero
		bv.Parent = hrp
		moveVelocity = bv
	end

	return moveVelocity
end

-- Congela al jugador 15 studs por encima de su ultima posicion en el
-- eje Y. Se usa cuando ya no hay nada a donde ir: en vez de destruir el
-- BodyVelocity (lo que dejaria caer al jugador con la colision off),
-- se mantiene con Velocity = 0 para que quede suspendido en el aire.
local function freezeInPlace(hrp)
	-- MODO DISCRETO: no se flota suspendido en el aire; simplemente
	-- quedarse parado en el suelo donde este
	if discreetMode then
		destroyVelocity()
		local hum = hrp.Parent and hrp.Parent:FindFirstChildOfClass("Humanoid")
		if hum then
			hum:MoveTo(hrp.Position)
		end
		return
	end
	local wasFrozen = freezeActive
	local bv = ensureVelocity(hrp)
	if not wasFrozen then
		-- Primera vez que entra en freeze: subir 15 studs sobre la
		-- posicion actual (ultima posicion del jugador)
		hrp.CFrame = hrp.CFrame + Vector3.new(0, 15, 0)
	end
	freezeActive = true
	bv.Velocity = Vector3.zero
end

-- ==================== Movimiento discreto (helpers + watcher) ====================
-- moveToGoal/stopInPlace: abstraccion del movimiento que usa el main loop.
--  - MODO NORMAL: BodyVelocity flotando en linea recta (como siempre)
--  - MODO DISCRETO: el main loop se detiene por completo (ver el bloque
--    MODO DISCRETO del Heartbeat); el movimiento lo gestiona el loop
--    dedicado que simula W/S con VirtualInputManager
local function stopInPlace(hrp, humanoid)
	if discreetMode then
		destroyVelocity()
		humanoid:MoveTo(hrp.Position)
	else
		ensureVelocity(hrp).Velocity = Vector3.zero
	end
end

local function moveToGoal(hrp, humanoid, goalPos)
	if discreetMode then
		destroyVelocity()
		humanoid:MoveTo(goalPos)
		return
	end
	local bv = ensureVelocity(hrp)
	local direction = goalPos - hrp.Position
	if direction.Magnitude > 0 then
		bv.Velocity = direction.Unit * CONFIG.SPEED
	else
		bv.Velocity = Vector3.zero
	end
end

-- Teletransporte directo a una posicion (prompts y centros de Bounds):
-- coloca el personaje en el destino y corta cualquier velocidad residual
-- para que el BodyVelocity no lo arrastre tras el TP.
local function teleportTo(hrp, humanoid, pos)
	stopInPlace(hrp, humanoid)
	hrp.CFrame = CFrame.new(pos)
end

-- ==================== Movimiento discreto: simulacion W/S ====================
-- Mientras el modo discreto este activo (intruso NO whitelist en la
-- dungeon), el jugador NO va a por NPCs ni hace nada del autofarm:
-- simplemente cae al suelo y se mueve como un humano real, alternando
-- W (1 segundo) y S (1 segundo) en bucle hasta que el intruso se vaya.
-- Las teclas se simulan con VirtualInputManager (mismo sistema que el
-- sprint con Shift), asi que el movimiento es 100% igual al de un
-- jugador real presionando esas teclas.
task.spawn(function()
	local vimOk, v = pcall(function()
		return game:GetService("VirtualInputManager")
	end)
	if not vimOk or not v then
		warn("[NPCPath] VirtualInputManager no disponible: W/S discreto no simulado")
		return
	end

	local function holdKey(keyCode, duration)
		v:SendKeyEvent(true, keyCode, false, game, 0)
		local t0 = os.clock()
		-- Esperar el segundo completo, pero salir antes si el modo discreto
		-- se desactiva (el intruso se va) o el personaje muere
		while os.clock() - t0 < duration do
			if not discreetMode then break end
			local char = LocalPlayer.Character
			local hum = char and char:FindFirstChildOfClass("Humanoid")
			if not hum or hum.Health <= 0 then break end
			task.wait(0.1)
		end
		v:SendKeyEvent(false, keyCode, false, game, 0)
	end

	while true do
		if discreetMode and enabled then
			local char = LocalPlayer.Character
			local hum = char and char:FindFirstChildOfClass("Humanoid")
			if hum and hum.Health > 0 then
				holdKey(Enum.KeyCode.W, 1)
				if not discreetMode then continue end
				holdKey(Enum.KeyCode.S, 1)
			else
				task.wait(0.5)
			end
		else
			task.wait(0.5)
		end
	end
end)

-- Watcher de companeros: re-chequea cada 2s si sigue habiendo alguien mas
-- en la dungeon y conmuta el modo discreto EN CALIENTE (sin reiniciar nada).
task.spawn(function()
	while true do
		task.wait(2)
		if not inMainGame then
			-- WHITELIST: solo la compania NO whitelist activa el modo discreto
			local hasCompany = hasNonWhitelistCompany()
			if hasCompany ~= discreetMode then
				discreetMode = hasCompany
				if discreetMode then
					-- Al entrar el modo discreto se destruye el BodyVelocity
					-- para dejar de flotar de inmediato (el jugador cae al
					-- suelo y empieza a caminar)
					destroyVelocity()
					print("[NPCPath] Un companero entro en la dungeon: MODO DISCRETO (caminando, sin auto skill)")
				else
					print("[NPCPath] Ya estamos solos en la dungeon: modo normal (flotando + auto skill)")
				end
			end
		end
	end
end)

-- ==================== Vigilancia de intrusos con vida baja ====================
-- Comprueba cada segundo la vida de los jugadores NO whitelist (intrusos)
-- en la dungeon. Si alguno cae por debajo del 10% de vida, se hace RESET
-- del personaje local (muerte/respawn inmediato).
-- NOTA: el reset solo se dispara si el jugador local esta VIVO (no tiene
-- sentido resetear un personaje muerto/respawneando). Ese chequeo de
-- vida propia YA actua como limite natural: tras un reset no hay
-- personaje vivo hasta respawnear, asi que no hace falta cooldown.
local INTRUDER_HEALTH_THRESHOLD = 0.10

local function resetLocalCharacter()
	local char = LocalPlayer.Character
	if not char or not char.Parent then
		return false
	end
	local hum = char:FindFirstChildOfClass("Humanoid")
	if hum and hum.Health > 0 then
		hum.Health = 0
	end
	-- Respaldo: si el Health = 0 no bastara (p.ej. humanoid resistente),
	-- romper las joints del personaje fuerza la muerte SI o SI
	if char.Parent then
		char:BreakJoints()
	end
	return true
end

task.spawn(function()
	while true do
		task.wait(1)
		if not inMainGame then
			-- Solo resetear si el jugador local esta vivo ahora mismo
			local char = LocalPlayer.Character
			local myHum = char and char:FindFirstChildOfClass("Humanoid")
			if char and char.Parent and myHum and myHum.Health > 0 then
				for _, other in Players:GetPlayers() do
					if other ~= LocalPlayer and not isWhitelistedPlayer(other) then
						local oChar = other.Character
						local oHum = oChar and oChar:FindFirstChildOfClass("Humanoid")
						if oHum and oHum.Health > 0 and oHum.MaxHealth > 0
							and oHum.Health / oHum.MaxHealth <= INTRUDER_HEALTH_THRESHOLD then
							print("[NPCPath] Intruso " .. other.Name
								.. " por debajo del 10% de vida: RESET del jugador local")
							resetLocalCharacter()
							break
						end
					end
				end
			end
		end
	end
end)

-- ==================== NPC Helpers ====================
-- Utilidades para trabajar con los NPCs de workspace.NPC.
-- Cada NPC es un Model con Humanoid; se asume su parte raiz se llama
-- HumanoidRootPart (o fallando eso, PrimaryPart, o cualquier BasePart).

-- Carpeta que contiene a todos los NPCs del dungeon
local function getNPCFolder()
	return workspace:FindFirstChild("NPC")
end

-- Parte raiz de un NPC (para medir distancias). Busca en orden:
-- 1. HumanoidRootPart  2. PrimaryPart  3. cualquier BasePart descendiente
local function getNPCRoot(npc)
	return npc:FindFirstChild("HumanoidRootPart")
		or npc.PrimaryPart
		or npc:FindFirstChildWhichIsA("BasePart", true)
end

local function isNPCAlive(npc)
	if not npc or not npc.Parent then
		return false
	end
	local hum = npc:FindFirstChildOfClass("Humanoid")
	if not hum or hum.Health <= 0 then
		return false
	end
	return getNPCRoot(npc) ~= nil
end

-- Offset vertical (studs en Y) segun el sufijo del nombre del NPC:
--   *Imperial Rex -> 8 studs por encima
--   *Rex          -> 10 studs por encima
--   *Raptor       -> 6 studs por encima
--   *Carno / *Spino -> 7 studs por encima
--   resto         -> 0 (ir al centro normal del NPC)
-- La comparacion es insensible a mayusculas (p.ej. "Adventuraptor"
-- termina en "raptor" y cuenta como Raptor). Imperial Rex se comprueba
-- ANTES que Rex porque ambos terminan en "rex".
local function getNPCVerticalOffset(npc)
	if not npc then
		return 0
	end
	local name = string.lower(npc.Name)
	if string.match(name, "imperial rex$") then
		return 5
	elseif string.match(name, "rex$") then
		return 6
	elseif string.match(name, "raptor$") then
		return 3
	elseif string.match(name, "carno$")
		or string.match(name, "spino$") then
		return 3
	end
	return 0
end

-- True si el NPC esta por debajo del % de vida configurado
local function isNPCLowHealth(npc)
	local hum = npc and npc:FindFirstChildOfClass("Humanoid")
	if not hum or hum.MaxHealth <= 0 then
		return false
	end
	return hum.Health / hum.MaxHealth <= CONFIG.LOW_HEALTH_THRESHOLD
end

-- Devuelve el NPC al que ir:
-- 1. Prioridad: NPC vivo con vida baja (<= 20%) mas cercano (rematar)
-- 2. Si no hay: NPC vivo mas cercano normal
local function findTargetNPC(hrpPos)
	local folder = getNPCFolder()
	if not folder then
		return nil
	end

	local bestLow = nil
	local bestLowDist = math.huge
	local best = nil
	local bestDist = math.huge

	for _, npc in ipairs(folder:GetChildren()) do
		if npc:IsA("Model") and isNPCAlive(npc) then
			local root = getNPCRoot(npc)
			local dist = (root.Position - hrpPos).Magnitude

			if isNPCLowHealth(npc) then
				if dist < bestLowDist then
					bestLowDist = dist
					bestLow = npc
				end
			elseif dist < bestDist then
				bestDist = dist
				best = npc
			end
		end
	end

	-- Priorizar rematar al de vida baja mas cercano
	if bestLow then
		return bestLow
	end

	return best
end

-- ==================== Auto Skill ====================
-- OBJETIVO: mantener equipada la tool de skill del Backpack y disparar el
-- skill equipado al NPC mas cercano de workspace.NPC cada
-- AUTO_SKILL_INTERVAL segundos, enviando el cast directamente por el
-- RemoteEvent Cast del sistema de skills (el mismo canal que usa el
-- SkillClient cuando el jugador hace click):
--   Cast:FireServer("cast", nombreSkill, posicionMundo, castId)
-- NOTA: el castId propio arranca en 500000 para no chocar con los que
-- genera SkillPredict (que empieza en 1).
-- NOTA: el servidor valida cooldowns igual que siempre, asi que el ritmo
-- real de disparo es min(AUTO_SKILL_INTERVAL, cooldown del skill).
local AUTO_SKILL_INTERVAL = 1 -- segundos entre casts

local autoSkillEnabled = not inMainGame
local autoSkillCastId = 500000

-- RemoteEvent Cast de ReplicatedStorage.SkillsInRS.SkillSystem.Remotes.
-- Buscado perezosamente en cada uso (nunca WaitForChild bloqueante).
local function getSkillCastRemote()
	local rs = game:GetService("ReplicatedStorage")
	local skills = rs:FindFirstChild("SkillsInRS")
	local system = skills and skills:FindFirstChild("SkillSystem")
	local remotes = system and system:FindFirstChild("Remotes")
	return remotes and remotes:FindFirstChild("Cast")
end

-- Tool equipada en el personaje (o nil)
local function getEquippedSkillTool(char)
	for _, child in ipairs(char:GetChildren()) do
		if child:IsA("Tool") then
			return child
		end
	end
	return nil
end

-- Autoequipa la tool de skill del Backpack si no hay nada equipado.
-- Prioriza las tools con el atributo SkillTool = true (las del sistema
-- de skills); si no hay, equipa la primera tool normal.
local function autoEquipSkillTool(char, humanoid)
	local equipped = getEquippedSkillTool(char)
	if equipped then
		return equipped
	end

	local backpack = LocalPlayer:FindFirstChild("Backpack")
	if not backpack then
		return nil
	end

	local skillTool = nil
	local anyTool = nil
	for _, child in ipairs(backpack:GetChildren()) do
		if child:IsA("Tool") then
			anyTool = anyTool or child
			if child:GetAttribute("SkillTool") == true then
				skillTool = child
				break
			end
		end
	end

	local tool = skillTool or anyTool
	if tool then
		humanoid:EquipTool(tool)
	end
	return tool
end

-- Bucle de cast: SIEMPRE activo (no hay toggle, el auto skill corre
-- incondicionalmente mientras el jugador viva).
-- Sobrevive a la muerte/respawn (re-equipa la tool tras reaparecer porque
-- las tools vuelven al Backpack al morir).
task.spawn(function()
	while true do
		-- MODO DISCRETO: sin auto apuntado cuando hay companeros
		if autoSkillEnabled and not discreetMode then
			pcall(function()
				local char = LocalPlayer.Character
				if char and char.Parent then
					local humanoid = char:FindFirstChildOfClass("Humanoid")
					if humanoid and humanoid.Health > 0 then
						local tool = autoEquipSkillTool(char, humanoid)
						local skillName = tool and tool:GetAttribute("SkillName")
						local hrp = char:FindFirstChild("HumanoidRootPart")
						if skillName and hrp then
							-- Objetivo: mismo criterio que el auto path
							-- (prioriza rematar NPCs con vida baja)
							local target = findTargetNPC(hrp.Position)
							local targetRoot = target and getNPCRoot(target)
							if targetRoot then
								local remote = getSkillCastRemote()
								if remote then
									autoSkillCastId = autoSkillCastId % 1000000 + 1
									remote:FireServer("cast", skillName, targetRoot.Position, autoSkillCastId, nil)
								end
							end
						end
					end
				end
			end)
		end
		task.wait(AUTO_SKILL_INTERVAL)
	end
end)

-- ==================== Dodge (latigazo de cola, RexWhip2Animation) ====================
-- OBJETIVO: esquivar el ataque de latigazo de cola de los NPCs desde el
-- propio NPCPath (sin script externo), manteniendo el auto path activo.
--
-- COMO FUNCIONA:
-- 1. Se vigila el Animator de cada NPC de workspace.NPC (existentes y
--    futuros). Cuando un NPC reproduce RexWhip2Animation y esta a menos
--    de DANGER_RADIUS studs del jugador:
--    - Si hay otro NPC vivo FUERA de ese radio alrededor del atacante,
--      el jugador retargetea al NPC seguro mas cercano y sigue moviendose
--      normalmente (el auto path no se detiene, solo cambia de objetivo).
--    - Si NO hay ningun NPC fuera del radio (p.ej. solo hay un NPC), el
--      jugador se coloca DODGE_HEIGHT studs por encima del atacante y
--      queda suspendido DODGE_DURATION segundos con un BodyVelocity de
--      MaxForce 1e9 (domina sobre el de NPCPath, que es 1e5).
-- 2. Durante la ventana de peligro (DODGE_DURATION), el main loop fuerza
--    que el objetivo NPC este siempre fuera del radio del atacante: si el
--    NPC seguro muere a medias, se busca otro; si no queda ninguno, hover.
--
-- ESTADO (dodgeState):
--  attacker     -> NPC que ejecuto el latigazo (nil = sin peligro activo)
--  dangerUntil  -> timestamp del fin de la ventana de peligro
--  hovering     -> true mientras el jugador esta suspendido en el aire
--  lastDodgeEnd -> timestamp del fin del ultimo hover (cooldown)

local dodgeState = {
	attacker = nil,
	dangerUntil = 0,
	hovering = false,
	lastDodgeEnd = 0,
}

-- Ids de animacion que disparan el dodge (con y sin prefijo rbxassetid)
local DODGE_IDS = {
	[string.lower(CONFIG.DODGE_ANIMATION_ID)] = true,
	[string.lower(string.gsub(CONFIG.DODGE_ANIMATION_ID, "rbxassetid://", ""))] = true,
}

-- True si el track que empieza a reproducirse es el latigazo de cola
-- (coincidencia por id primaria, por nombre de respaldo)
local function isDodgeAnimation(track)
	local anim = track and track.Animation
	if not anim then
		return false
	end
	local animId = string.lower(tostring(anim.AnimationId))
	if DODGE_IDS[animId] then
		return true
	end
	return anim.Name == CONFIG.DODGE_ANIMATION_NAME
end

-- NPC seguro: vivo y cuya raiz esta a MAS de DANGER_RADIUS studs del
-- atacante (fuera de la zona de peligro del latigazo)
local function findSafeNPC(hrpPos, attackerRoot)
	local folder = getNPCFolder()
	if not folder then
		return nil
	end

	local best = nil
	local bestDist = math.huge

	for _, npc in ipairs(folder:GetChildren()) do
		if npc:IsA("Model") and isNPCAlive(npc) then
			local root = getNPCRoot(npc)
			if root
				and (root.Position - attackerRoot.Position).Magnitude > CONFIG.DANGER_RADIUS then
				local dist = (root.Position - hrpPos).Magnitude
				if dist < bestDist then
					bestDist = dist
					best = npc
				end
			end
		end
	end

	return best
end

-- Suspende al jugador DODGE_HEIGHT studs por encima del atacante durante
-- DODGE_DURATION segundos. El BodyVelocity del hover usa MaxForce 1e9 para
-- dominar sobre el BodyVelocity del NPCPath mientras dura.
local function startHoverDodge(attackerRoot)
	-- MODO DISCRETO: no se flota encima del atacante (flotar delataria
	-- el autofarm); solo se permite el retarget a un NPC seguro
	if discreetMode then
		return false
	end
	if dodgeState.hovering then
		return false
	end
	if os.clock() - dodgeState.lastDodgeEnd < CONFIG.DODGE_COOLDOWN then
		return false
	end

	local char = LocalPlayer.Character
	local hrp = char and char:FindFirstChild("HumanoidRootPart")
	if not hrp then
		return false
	end

	dodgeState.hovering = true
	dodgeState.dangerUntil = os.clock() + CONFIG.DODGE_DURATION

	-- Colocar al jugador por encima del NPC atacante (por CFrame para
	-- atravesar cualquier geometria sin importar el estado de colision)
	hrp.CFrame = CFrame.new(attackerRoot.Position + Vector3.new(0, CONFIG.DODGE_HEIGHT, 0))

	local hover = Instance.new("BodyVelocity")
	hover.Name = "DodgeHoverVelocity"
	hover.MaxForce = Vector3.new(1e9, 1e9, 1e9)
	hover.P = 1250
	hover.Velocity = Vector3.zero
	hover.Parent = hrp

	task.spawn(function()
		task.wait(CONFIG.DODGE_DURATION)
		hover:Destroy()
		dodgeState.hovering = false
		dodgeState.lastDodgeEnd = os.clock()
		dodgeState.attacker = nil
	end)

	return true
end

-- Reaccion al latigazo de cola de un NPC. Solo actua si:
-- - el auto path esta activado (enabled)
-- - no esta ya esquivando y paso el cooldown
-- - el atacante esta a menos de DANGER_RADIUS studs del jugador
local function onWhipAnimation(npcModel)
	if not enabled or dodgeState.hovering then
		return
	end
	if os.clock() - dodgeState.lastDodgeEnd < CONFIG.DODGE_COOLDOWN then
		return
	end

	local char = LocalPlayer.Character
	local hrp = char and char:FindFirstChild("HumanoidRootPart")
	if not hrp then
		return
	end

	local attackerRoot = getNPCRoot(npcModel)
	if not attackerRoot then
		return
	end

	-- Solo esquivar si el atacante esta cerca del jugador
	if (attackerRoot.Position - hrp.Position).Magnitude > CONFIG.DANGER_RADIUS then
		return
	end

	dodgeState.attacker = npcModel
	dodgeState.dangerUntil = os.clock() + CONFIG.DODGE_DURATION

	-- Prioridad 1: ir a por un NPC que este FUERA del radio de peligro
	local safe = findSafeNPC(hrp.Position, attackerRoot)
	if safe then
		currentTarget = safe
		return
	end

	-- Prioridad 2: no hay NPC seguro (p.ej. solo hay un NPC) -> hover
	-- encima del atacante
	startHoverDodge(attackerRoot)
end

-- ==================== Vigilancia de animaciones (dodge) ====================
-- Conecta la deteccion al Animator de un NPC. Animator.AnimationPlayed se
-- dispara en el cliente cuando el servidor reproduce una animacion en el
-- NPC (las animaciones de Humanoids replican a los clientes).
local function watchNPCAnimator(npcModel)
	if not npcModel or not npcModel.Parent then
		return
	end
	local humanoid = npcModel:FindFirstChildOfClass("Humanoid")
	if not humanoid then
		return
	end
	local animator = humanoid:FindFirstChildOfClass("Animator")
	if not animator then
		-- El Animator puede aparecer despues; reintentar una vez
		task.delay(1, function()
			if npcModel.Parent then
				local hum = npcModel:FindFirstChildOfClass("Humanoid")
				local anim = hum and hum:FindFirstChildOfClass("Animator")
				if anim then
					watchNPCAnimator(npcModel)
				end
			end
		end)
		return
	end

	animator.AnimationPlayed:Connect(function(track)
		if isDodgeAnimation(track) then
			onWhipAnimation(npcModel)
		end
	end)
end

-- Vigilar NPCs existentes y futuros de workspace.NPC
local function setupDodgeWatchers()
	local folder = getNPCFolder()
	if folder then
		for _, npc in ipairs(folder:GetChildren()) do
			watchNPCAnimator(npc)
		end
		folder.ChildAdded:Connect(watchNPCAnimator)
	else
		-- La carpeta puede crearse mas tarde durante el juego
		workspace.ChildAdded:Connect(function(child)
			if child.Name == "NPC" then
				for _, npc in ipairs(child:GetChildren()) do
					watchNPCAnimator(npc)
				end
				child.ChildAdded:Connect(watchNPCAnimator)
			end
		end)
	end
end

setupDodgeWatchers()

-- Respaldo por si AnimationPlayed no replicara: sondeo ligero cada
-- DODGE_POLL_INTERVAL de los tracks en reproduccion de cada NPC.
task.spawn(function()
	while true do
		task.wait(CONFIG.DODGE_POLL_INTERVAL)
		if enabled and not dodgeState.hovering then
			local folder = getNPCFolder()
			if folder then
				for _, npc in ipairs(folder:GetChildren()) do
					local humanoid = npc:FindFirstChildOfClass("Humanoid")
					local animator = humanoid
						and humanoid:FindFirstChildOfClass("Animator")
					if animator then
						for _, track in ipairs(animator:GetPlayingAnimationTracks()) do
							if isDodgeAnimation(track) then
								onWhipAnimation(npc)
								break
							end
						end
					end
				end
			end
		end
	end
end)

-- ==================== Auto Recoger (ProximityPrompts) ====================
-- OBJETIVO: encontrar TODOS los ProximityPrompts habilitados en el workspace,
-- ir al mas cercano y activarlo (InputHoldBegin/End) hasta resolverlo.
--
-- VARIABLES:
--  autoCollectEnabled -> toggle de la GUI (Auto Press)
--  promptTarget       -> prompt al que se dirige / esta activando ahora
--  holdingPrompt      -> true mientras hay un thread esperando que el prompt
--                        se resuelva (evita lanzar activaciones duplicadas)
--  lastPromptScan     -> timestamp del ultimo escaneo completo
--  activePrompts      -> lista de prompts disponibles (refresco cada 1 seg)
--  collectedPrompts  -> set de prompts ya resueltos en esta ronda (prompt -> true)
local autoCollectEnabled = not inMainGame
local autopickupEnabled = not inMainGame
local promptTarget = nil
local holdingPrompt = false
local lastPromptScan = 0
local activePrompts = {}
local collectedPrompts = {}

-- Posicion mundial de un ProximityPrompt segun su parent o adornee.
-- NOTA: un prompt no tiene Position propia; hay que deducirla de donde
-- esta adherido. Devuelve nil si no se puede deducir (y ese prompt se ignora).
local function getPromptPosition(prompt)
	local parent = prompt.Parent
	if parent then
		if parent:IsA("BasePart") then
			return parent.Position
		elseif parent:IsA("Attachment") then
			return parent.WorldPosition
		elseif parent:IsA("Model") and parent.PrimaryPart then
			return parent.PrimaryPart.Position
		end
	end

	local adornee = prompt.Adornee
	if adornee then
		if adornee:IsA("BasePart") then
			return adornee.Position
		elseif adornee:IsA("Attachment") then
			return adornee.WorldPosition
		end
	end

	return nil
end

local function isPromptValid(prompt)
	if not prompt or not prompt.Parent or not prompt.Enabled then
		return false
	end
	if collectedPrompts[prompt] then
		return false
	end
	return getPromptPosition(prompt) ~= nil
end

-- Escanear todo el workspace buscando ProximityPrompts activos
local function scanPrompts()
	local available = {}
	local totalEnabled = 0

	for _, desc in ipairs(workspace:GetDescendants()) do
		if desc:IsA("ProximityPrompt") and desc.Enabled then
			totalEnabled = totalEnabled + 1

			if not collectedPrompts[desc] and getPromptPosition(desc) then
				table.insert(available, desc)
			end
		end
	end

	-- Si ya se recogieron todos los prompts activos, reiniciar el historial
	-- para poder recogerlos de nuevo si se reactivan mas tarde
	if #available == 0 and totalEnabled > 0 then
		collectedPrompts = {}
		for _, desc in ipairs(workspace:GetDescendants()) do
			if desc:IsA("ProximityPrompt") and desc.Enabled and getPromptPosition(desc) then
				table.insert(available, desc)
			end
		end
	end

	activePrompts = available
end

local function findNearestPrompt(hrpPos)
	local best = nil
	local bestDist = math.huge

	for _, prompt in ipairs(activePrompts) do
		if isPromptValid(prompt) then
			local pos = getPromptPosition(prompt)
			local dist = (pos - hrpPos).Magnitude
			if dist < bestDist then
				bestDist = dist
				best = prompt
			end
		end
	end

	return best
end

-- ==================== Detector de Areas (DungeonMap) ====================
-- Estructura del mapa esperada:
--   workspace.DungeonMap.<NombreMinimapa>.Areas.Area1/2/3.Bounds
--   (Bounds = Part invisible que delimita el area; su centro es el punto
--    al que se navega al completar el evento de prompts)
-- Cada minimapa (City, Rainbow, Volcano, etc.) es una carpeta con:
--   Areas/AreaN/  -> Bounds, EnemySpawns, PickupSpots, PlayerSpot...
--   Goals/        -> Switches (con los prompts), NestSpot
--
-- AREA_NAMES: flujo fijo Area1 -> Area2 -> Area3. Despues de Area3 el
-- propio juego cambia de minimapa (no es responsabilidad de este script).
local AREA_NAMES = {"Area1", "Area2", "Area3"}

local function getDungeonMap()
	return workspace:FindFirstChild("DungeonMap")
end

-- Devuelve map, areaName y areaFolder segun la posicion del jugador.
-- Un jugador esta "en un area" si su X/Z cae dentro del rectangulo del Bounds
-- (la altura Y NO se comprueba, solo el plano horizontal).
-- NOTA: entre dos areas consecutivas hay un hueco de ~40 studs (donde estan
-- los portones divisores) que NO pertenece a ningun Bounds: en ese hueco
-- esta funcion devuelve nil. Por eso la progresion guarda la ULTIMA area
-- conocida (flowState.lastMap/lastAreaName) en vez de depender de la
-- posicion instantanea del jugador al momento de la transicion.
local function getCurrentArea(hrpPos)
	local dm = getDungeonMap()
	if not dm then return nil end
	for _, map in ipairs(dm:GetChildren()) do
		if map:IsA("Folder") and map:FindFirstChild("Areas") then
			for _, areaName in ipairs(AREA_NAMES) do
				local area = map.Areas:FindFirstChild(areaName)
				local bounds = area and area:FindFirstChild("Bounds")
				if bounds then
					local half = bounds.Size / 2
					local p = bounds.Position
					if hrpPos.X >= p.X - half.X and hrpPos.X <= p.X + half.X
						and hrpPos.Z >= p.Z - half.Z and hrpPos.Z <= p.Z + half.Z then
						return map, areaName, area
					end
				end
			end
		end
	end
	return nil
end

-- Siguiente area en el flujo: Area1 -> Area2 -> Area3.
-- Devuelve nextName, nextAreaFolder o nil,nil si ya esta en la ultima
-- (despues de Area3 el juego cambia de minimapa solo).
local function getNextArea(map, areaName)
	if not map then return nil end
	local idx = table.find(AREA_NAMES, areaName)
	if not idx or idx >= #AREA_NAMES then return nil end
	local nextName = AREA_NAMES[idx + 1]
	local area = map.Areas:FindFirstChild(nextName)
	if area then return nextName, area end
	return nil
end

-- Punto de entrada de un area: PlayerSpot si existe, si no el centro del
-- Bounds. (NOTA: en la progresion se usa directamente el centro del Bounds,
-- esta funcion queda como utilidad general).
local function getAreaMovePoint(area)
	local spot = area:FindFirstChild("PlayerSpot")
	if spot then return spot.Position end
	local bounds = area:FindFirstChild("Bounds")
	if bounds then return bounds.Position end
	return nil
end

-- ==================== Nest (escaneo periodico como prompts) ===================
-- FUNCIONA IGUAL QUE EL SISTEMA DE PROMPTS:
--  1. Cada NEST_SCAN_INTERVAL (4) segundos se busca en la carpeta NestSpot
--     (workspace.DungeonMap.<Mapa>.Goals.NestSpot) si hay un Model.
--  2. Si hay uno, se comprueba si ese Model tiene un HumanoidRootPart
--     (indicador de que es un objetivo atacable). NOTA: la deteccion es por
--     HumanoidRootPart, NO por Humanoid.
--  3. Si lo tiene, pasa a ser nestState.activeNest y recibe prioridad
--     ABSOLUTA por encima de los NPCs (el main loop va hacia el SI O SI).
--  4. Una vez activo, se monitoriza la vida de su Humanoid cada frame hasta
--     que llegue a 0 (o el modelo desaparezca): solo entonces se libera.
--
-- ESTADO (nestState):
--  activeNest -> Model del Nest activo (nil = sin Nest)
--  lastScan   -> timestamp del ultimo escaneo (throttle de 4s)
local nestState = {
	activeNest = nil,
	lastScan = 0,
}

-- True si el Nest sigue siendo un objetivo valido:
--  - el Model sigue en el workspace
--  - sigue teniendo HumanoidRootPart
--  - su Humanoid (si existe) sigue con vida > 0
local function isNestStillValid(nest)
	if not nest or not nest.Parent then
		return false
	end
	if not nest:FindFirstChild("HumanoidRootPart", true) then
		return false
	end
	local hum = nest:FindFirstChildOfClass("Humanoid", true)
	if hum and hum.Health <= 0 then
		return false
	end
	return true
end

-- Busca un Model con HumanoidRootPart hijo directo (o descendiente) de un
-- NestSpot. Devuelve el primer Model valido encontrado o nil.
local function findNestInSpot(nestSpot)
	if not nestSpot then return nil end
	for _, child in ipairs(nestSpot:GetChildren()) do
		if child:IsA("Model") and child:FindFirstChild("HumanoidRootPart", true) then
			return child
		end
	end
	return nil
end

-- Escaneo completo de Nests: primero el NestSpot del minimapa donde esta
-- el jugador, luego el de todos los demas minimapas (fallback).
local function scanForNest(hrpPos)
	local dm = getDungeonMap()
	if not dm then return nil end

	-- Priorizar el NestSpot del minimapa donde esta el jugador
	local map = getCurrentArea(hrpPos)
	if map then
		local goals = map:FindFirstChild("Goals")
		local nestSpot = goals and goals:FindFirstChild("NestSpot")
		local nest = findNestInSpot(nestSpot)
		if nest then return nest end
	end

	-- Fallback: revisar todos los minimapas
	for _, otherMap in ipairs(dm:GetChildren()) do
		if otherMap:IsA("Folder") then
			local goals = otherMap:FindFirstChild("Goals")
			local nestSpot = goals and goals:FindFirstChild("NestSpot")
			local nest = findNestInSpot(nestSpot)
			if nest then return nest end
		end
	end
	return nil
end

-- Actualiza el Nest activo (se llama desde el main loop):
--  - Si hay Nest activo: verificar cada frame que siga vivo (su Humanoid
--    no haya llegado a 0). Si murio, liberarlo y permitir re-escaneo.
--  - Si no hay Nest activo: re-escanear cada NEST_SCAN_INTERVAL segundos.
local function updateNest(hrpPos, now)
	if nestState.activeNest then
		if isNestStillValid(nestState.activeNest) then
			return nestState.activeNest
		end
		-- El Nest murio (vida a 0) o desaparecio: liberar
		print("[NPCPath] Nest eliminado (vida a 0 o desaparecio)")
		nestState.activeNest = nil
	end

	if now - nestState.lastScan >= CONFIG.NEST_SCAN_INTERVAL then
		nestState.lastScan = now
		local nest = scanForNest(hrpPos)
		if nest then
			nestState.activeNest = nest
			print("[NPCPath] Nest detectado: " .. nest.Name)
		end
	end
	return nestState.activeNest
end

-- ==================== Reset Character segun nivel (leaderstats.Level) ====================
-- SISTEMA VIEJO (NPCPathOld) PORTEADO: el sistema nuevo basado en el
-- evento "break" nunca disparaba el reset pasada la ronda 6, asi que
-- volvemos al disparador que SI funciona: la RECOMPENSA.
-- SELECCION DE RONDA POR NIVEL (leido UNA sola vez al inicio, solo en
-- dungeon, desde la leaderboard nativa leaderstats.Level):
--  - nivel < 20k   -> reset al limpiar la wave 6 de City
--  - nivel < 40k   -> reset al limpiar la wave 6 de Neon
--  - nivel >= 40k  -> reset al limpiar la wave 5 de Rainbow (Neon)
-- Si la PAREJA esta en el servidor, manda el nivel MAS ALTO de los dos:
-- ambos miembros calculan lo mismo y se resetean en la misma ronda.
-- FUNCIONA ESCUCHANDO AL DUNGEONREMOTE (el mismo RemoteEvent que alimenta
-- la WaveBar de la GUI del dungeon):
--  1. El servidor envia {t = "wave", theme = ..., wave = N, ...} cada vez
--     que EMPIEZA una ronda.
--  2. Cuando llega la ronda del tier elegido (coincidencia del tema por
--     subcadena, como el sistema viejo) el sistema se ARMA.
--  3. Al limpiar la ronda (ya no quedan mobs) el servidor envia la
--     recompensa {t = "reward", ...}; al recibirla con el sistema armado
--     se espera RESET_DELAY (0.5) segundos y se ejecuta el RESET
--     CHARACTER (BreakJoints), seguido de un cooldown de
--     RESET_COOLDOWN (1) segundos para evitar el anti-cheat.
--  4. Cada "wave" posterior re-evalua el armado (si la ronda armada no
--     llega a dar recompensa, una wave nueva lo desarma: corrige el bug
--     del sistema viejo del "armed" pegado).
-- NOTA: solo corre en la dungeon (en el main no hay waves).
-- Toggle de la GUI: controla el reset automatico (activado por defecto;
-- se puede desactivar desde el panel "Auto Reset")
local autoResetEnabled = true

local resetState = {
	tier = nil,    -- tier activo {theme, wave} elegido por nivel al inicio
	armed = false, -- true mientras la ronda del tier esta en curso
	busy = false,  -- true mientras se ejecuta el reset + cooldown
}

-- Nivel de un jugador desde la leaderboard nativa (leaderstats.Level)
local function getPlayerLevel(player)
	local ls = player and player:FindFirstChild("leaderstats")
	local level = ls and ls:FindFirstChild("Level")
	if level then
		return level.Value
	end
	return nil
end

-- Elige el tier de reset UNA sola vez al inicio (solo dungeon):
--  - lee el nivel propio y el de la pareja (si esta en el servidor)
--  - manda el nivel MAS ALTO de los dos
--  - el tier es el primero cuyo maxLevel es MAYOR que ese nivel
local function pickResetTier()
	local myLevel = nil
	local partnerLevel = nil
	local deadline = os.clock() + 10
	while os.clock() < deadline do
		if myLevel == nil then
			myLevel = getPlayerLevel(LocalPlayer)
		end
		-- La pareja puede entrar unos segundos despues: re-chequearla
		-- durante la ventana de lectura (que sigue siendo solo al inicio)
		local partner = getMyPartner()
		if partner and partnerLevel == nil then
			partnerLevel = getPlayerLevel(partner)
		end
		-- Seguir esperando solo si falta algun nivel por leer
		if myLevel ~= nil and (partner == nil or partnerLevel ~= nil) then
			break
		end
		task.wait(0.25)
	end

	local effectiveLevel = math.max(myLevel or 0, partnerLevel or 0)
	for _, tier in ipairs(CONFIG.RESET_TIERS) do
		if effectiveLevel < tier.maxLevel then
			print(("[NPCPath] Reset por nivel: nivel efectivo %d (yo %s%s) -> ronda %d de %s")
				:format(effectiveLevel,
					tostring(myLevel),
					partnerLevel and (" / pareja " .. tostring(partnerLevel)) or "",
					tier.wave, tier.theme))
			return tier
		end
	end
	-- Nunca deberia llegar aqui (el ultimo tier tiene maxLevel infinito),
	-- pero por seguridad se usa el ultimo tier
	return CONFIG.RESET_TIERS[#CONFIG.RESET_TIERS]
end

-- La ronda actual es la ronda de reset del tier activo (tema por
-- SUBCADENA como el sistema viejo; insensible a mayusculas)
local function isResetWave(theme, wave)
	local tier = resetState.tier
	if not tier then
		return false
	end
	return wave == tier.wave
		and string.find(string.lower(tostring(theme or "")),
			string.lower(tier.theme), 1, true) ~= nil
end

-- Ejecuta el reset del personaje (mismo metodo que el boton de reset)
local function doResetCharacter()
	resetState.busy = true
	resetState.armed = false
	task.wait(CONFIG.RESET_DELAY)

	local char = LocalPlayer.Character
	if char and char.Parent then
		char:BreakJoints()
	else
		warn("[NPCPath] Reset omitido: sin personaje")
	end

	-- Cooldown de 1s para evitar el anti-cheat (igual que el boton de reset)
	task.wait(CONFIG.RESET_COOLDOWN)
	resetState.busy = false
end

task.spawn(function()
	if inMainGame then return end -- las waves solo existen en la dungeon

	-- El remote puede replicar tarde al cliente: buscarlo con un poll
	-- ligero en vez de WaitForChild bloqueante
	local ReplicatedStorage = game:GetService("ReplicatedStorage")
	local remote
	while not remote do
		remote = ReplicatedStorage:FindFirstChild("DungeonRemote")
		if not remote then
			task.wait(0.5)
		end
	end
	-- El tier se elige UNA sola vez al inicio del script (nivel propio o
	-- el mas alto de la pareja)
	resetState.tier = pickResetTier()

	print("[NPCPath] Reset por ronda conectado (sistema viejo, disparo por reward): ronda "
		.. resetState.tier.wave .. " de " .. resetState.tier.theme)

	remote.OnClientEvent:Connect(function(msg)
		if inMainGame or type(msg) ~= "table" or not autoResetEnabled then
			return
		end

		if msg.t == "wave" then
			-- DEBUG: registrar el tema/wave EXACTO que envia el servidor
			-- (verificar que el tier empareja con el nombre real del tema)
			print("[NPCPath][Reset] Wave recibida: tema='" .. tostring(msg.theme)
				.. "' wave=" .. tostring(msg.wave)
				.. " (tier activo: '" .. tostring(resetState.tier and resetState.tier.theme)
				.. "' wave " .. tostring(resetState.tier and resetState.tier.wave) .. ")")

			-- ¿Empieza la ronda del tier activo (segun nivel)?
			local armedNow = isResetWave(msg.theme, msg.wave)
			if armedNow then
				if not resetState.armed and not resetState.busy then
					resetState.armed = true
					print("[NPCPath] Ronda " .. msg.wave .. " de " .. tostring(msg.theme)
						.. " detectada: reset al recibir la recompensa")
				end
			else
				-- Una wave distinta desarma el sistema (corrige el bug del
				-- sistema viejo: armed quedaba pegado si la reward no llegaba)
				resetState.armed = false
			end
		elseif msg.t == "reward" and resetState.armed and not resetState.busy then
			-- Ronda limpiada y recompensa recibida: reset del personaje
			print("[NPCPath] Recompensa recibida tras limpiar la ronda "
				.. resetState.tier.wave .. " de " .. resetState.tier.theme
				.. ", reset del personaje en " .. CONFIG.RESET_DELAY .. "s")
			task.spawn(doResetCharacter)
		end
	end)
end)

-- ==================== Progresion de Areas ====================
-- COMO FUNCIONA EL EVENTO DEL DUNGEON (supuesto del script):
--  1. El jugador limpia la ronda de enemigos del area.
--  2. El juego habilita ProximityPrompts (los Switches del puzzle) en el area.
--  3. El jugador los activa todos; al resolverlos el juego los pone en
--     Enabled = false.
--  4. Este script detecta ese "todos deshabilitados" y navega UNA sola vez
--     al CENTRO del Bounds del siguiente area (alli aparece el Nest, que
--     luego tendra prioridad absoluta por su propio detector).
--
-- ESTADO (flowState):
--  sawPrompts     -> true cuando se vieron prompts habilitados (ronda limpia)
--  centerTarget   -> Vector3 del centro a donde navegar (nil = no activo).
--                    Al llegar se pone en nil (va UNA sola vez, no en loop)
--  lastCheck      -> timestamp del ultimo chequeo (throttle de 1s)
--  lastMap / lastAreaName -> ULTIMIMA area en la que estuvo el jugador dentro
--                    de un Bounds. NOTA: se usa en la transicion porque entre
--                    areas hay un hueco de ~40 studs (portones) donde
--                    getCurrentArea devuelve nil; usar la posicion instantanea
--                    provocaba que el trigger se perdiera para siempre.
local flowState = {
	sawPrompts = false,
	centerTarget = nil,
	lastCheck = 0,
	-- Ultimo area conocida del jugador (se actualiza cada vez que
	-- esta dentro de un Bounds). Se usa en la transicion porque el
	-- jugador puede estar en el hueco entre areas (portones) justo
	-- cuando el ultimo prompt se resuelve, y ahi getCurrentArea
	-- devolveria nil y el trigger se perdia para siempre.
	lastMap = nil,
	lastAreaName = nil,
}

-- Cuenta TODOS los ProximityPrompts habilitados en el workspace completo.
-- NOTA: escanea todos los descendientes del workspace cada vez (throttled
-- a 1s por lastCheck). El evento se considera resuelto cuando esto da 0.
local function countEnabledPrompts()
	local count = 0
	for _, desc in ipairs(workspace:GetDescendants()) do
		if desc:IsA("ProximityPrompt") and desc.Enabled then
			count = count + 1
		end
	end
	return count
end

local function updateAreaFlow(hrpPos, now)
	if flowState.centerTarget then
		return
	end
	if now - flowState.lastCheck < 1 then
		return
	end
	flowState.lastCheck = now

	-- Registrar el area actual siempre que el jugador este dentro de
	-- un Bounds (no solo en el momento de la transicion)
	local map, areaName = getCurrentArea(hrpPos)
	if map and areaName then
		if flowState.lastAreaName ~= areaName or flowState.lastMap ~= map then
			print("[NPCPath] Area actual: " .. map.Name .. "." .. areaName)
		end
		flowState.lastMap = map
		flowState.lastAreaName = areaName
	end

	local count = countEnabledPrompts()
	if count > 0 then
		-- Hay prompts activos: la ronda se limpio y el puzzle esta disponible
		if not flowState.sawPrompts then
			print("[NPCPath] Prompts detectados (" .. count .. " habilitados)")
		end
		flowState.sawPrompts = true
	elseif flowState.sawPrompts then
		-- Todos los prompts quedaron resueltos (Enabled = false):
		-- ir al CENTRO del Bounds de la siguiente area, una sola vez.
		-- Se usa el ULTIMO area conocida, no la posicion actual.
		local knownMap = flowState.lastMap
		local knownName = flowState.lastAreaName

		if not knownMap or not knownName or not knownMap.Parent then
			-- Sin area conocida: NO consumir el trigger, esperar a conocerla
			print("[NPCPath] Prompts resueltos pero sin area conocida, esperando...")
			return
		end

		flowState.sawPrompts = false

		local nextName, nextArea = getNextArea(knownMap, knownName)
		if not nextArea then
			-- Era la ultima area del minimapa: no hay siguiente
			print("[NPCPath] Evento completado en " .. knownMap.Name .. "." .. knownName .. " (ultima area, no hay siguiente)")
			return
		end

		local bounds = nextArea:FindFirstChild("Bounds")
		if bounds then
			flowState.centerTarget = bounds.Position
			print("[NPCPath] Evento completado: yendo al centro de " .. knownMap.Name .. "." .. nextName .. " @ " .. tostring(bounds.Position))
		else
			print("[NPCPath] ALERTA: " .. knownMap.Name .. "." .. nextName .. " no tiene Bounds")
		end
	end
end

-- ==================== Auto Carry ====================
-- OBJETIVO: pedirle carry a un amigo seleccionado de la lista de la GUI.
--
-- FLUJO (gestionado en el main loop, prioridad justo debajo del dodge):
--  1. moving  -> volar a CARRY_HEIGHT (30) studs por encima del amigo
--  2. Al llegar -> enviar UNA request: CarryEvent:FireServer(amigo,
--     "request_carry") y pasar a fase "waiting"
--  3. waiting -> mantenerse sobre el amigo esperando la aceptacion;
--     si pasan CARRY_WAIT_TIMEOUT (10s) sin aceptar, volver a "moving"
--     y reintentar (respetando CARRY_RETRY_DELAY entre envios)
--  4. Si el amigo acepta (carry exitoso) -> el sistema de carry SE APARTA:
--     el flujo del auto path continua EXACTAMENTE igual que si el sistema
--     de carry no existiera (pickups, prompts, Nest, NPCs, freeze...)
--     mientras cargas al amigo. El sistema solo interviene de nuevo si el
--     amigo pierde el modo carry (lo suelta / muere), para re-asegurarlo
--
-- ESTADO (carryState):
--  phase         -> "idle" | "moving" | "waiting" (idle se comporta como
--                   moving: el ciclo arranca en cuanto hay amigo valido)
--  requestSentAt -> timestamp del envio de la request en espera
--  lastRequestAt -> timestamp del ultimo envio (cooldown de reintento)

local ReplicatedStorage = game:GetService("ReplicatedStorage")

local autoCarryEnabled = false
local carryFriend = nil -- Player seleccionado en la lista de la GUI

local carryState = {
	phase = "idle",
	requestSentAt = 0,
	lastRequestAt = 0,
}

-- CarryEvent vive en ReplicatedStorage.Events; puede replicar tarde
-- asi que se busca perezosamente en cada uso (nunca WaitForChild bloqueante)
local function getCarryEvent()
	local events = ReplicatedStorage:FindFirstChild("Events")
	if not events then return nil end
	return events:FindFirstChild("CarryEvent")
end

-- ==================== Auto-aceptar carry de la PAREJA ====================
-- Si NUESTRA PAREJA nos envia una solicitud de carry, se acepta
-- automaticamente: FireServer(sender, "request_accepted"), lo mismo
-- que hace el boton Accept del popup del juego. Los demas miembros
-- whitelist (otras parejas, independientes) se IGNORAN: cada pareja
-- entra a la dungeon por su cuenta.
task.spawn(function()
	-- CarryEvent puede replicar tarde: buscarlo sin bloquear
	while true do
		local ev = getCarryEvent()
		if ev then
			ev.OnClientEvent:Connect(function(data)
				if type(data) == "table" and data.action == "request_carry" then
					local sender = data.sender
					if typeof(sender) == "Instance" and sender:IsA("Player")
						and sender == getMyPartner() then
						print("[NPCPath] Auto-aceptando carry de " .. sender.Name .. " (pareja)")
						ev:FireServer(sender, "request_accepted")
					end
				end
			end)
			break
		end
		task.wait(1)
	end
end)

-- Parte raiz del personaje del amigo
local function getFriendRoot(player)
	local char = player and player.Character
	if not char then return nil end
	return char:FindFirstChild("HumanoidRootPart")
		or char:FindFirstChildWhichIsA("BasePart")
end

local function isFriendAlive(player)
	local char = player and player.Character
	if not char then return false end
	local hum = char:FindFirstChildOfClass("Humanoid")
	return hum ~= nil and hum.Health > 0
end

-- Carry activo. NOTA: la deteccion usa la MISMA semantica que el propio
-- juego (ver CarryRestriction.CheckIfCanCarry):
--  a) el CARRIER tiene un hijo llamado "Seat" (instancia de cualquier
--     clase, no necesariamente de clase Seat) en su personaje
--  b) el CARRIED tiene Humanoid.Sit = true
-- Por eso: estoy cargando al amigo si mi personaje tiene el hijo "Seat"
-- Y el humanoide del amigo esta sentado. No se usa IsA("Seat")/Occupant
-- porque el juego no crea instancias de clase Seat.
local function isFriendBeingCarried(player)
	local char = player and player.Character
	if not char then return false end

	local hum = char:FindFirstChildOfClass("Humanoid")
	if not hum then return false end

	-- Estoy cargando a alguien: mi personaje tiene el hijo "Seat" que el
	-- juego crea al iniciar el carry, y el amigo quedo sentado (Sit = true)
	local myChar = LocalPlayer.Character
	if myChar and myChar:FindFirstChild("Seat") and hum.Sit then
		return true
	end

	-- Respaldo: el amigo esta sentado con SeatPart asignado (carry de otro
	-- jugador o seat normal del mapa) — en ese caso no podemos cargarlo
	if hum.Sit and hum.SeatPart then
		return true
	end

	return false
end

-- Envia la solicitud de carry al servidor (una sola vez por intento)
local function sendCarryRequest(player)
	local ev = getCarryEvent()
	if not ev then
		return false
	end
	ev:FireServer(player, "request_carry")
	carryState.lastRequestAt = os.clock()
	return true
end

-- ==================== Limpieza de builds (Area1Build/2/3 + Skyline + ToyRoom) ====================
-- OBJETIVO: eliminar en el CLIENTE:
--  - las carpetas Area1Build/Area2Build/Area3Build de cada minimapa de
--    DungeonMap (City, Neon, Rainbow, Ice, Volcano, Electro, Mecha...)
--  - la carpeta Skyline de cada minimapa (torres del fondo del mapa)
--  - los 9 Models de decorado dentro de DungeonMap.ToyRoom (Window,
--    ToyBox, Rug, FloorBooks, Door, Desk, Bookshelf, Blocks, Bed)
-- Son decorado pesado que el auto path no necesita ver.
--
-- ANTI-LAG: las carpetas de build se borran en tandas limitadas por un
-- presupuesto de tiempo (BUILD_SWEEP_BUDGET) porque contienen cientos de
-- descendientes; los 9 Models de ToyRoom se borran DE GOLPE (son unidades
-- pequeñas, no cientos de cosas dentro). El escaneo se repite cada tanda,
-- asi tambien captura instancias que replican tarde al cliente
-- (minimapas/ToyRoom que aparecen durante la partida) sin necesitar
-- conexiones DescendantAdded.
-- NOTA: al ser un LocalScript la eliminacion es SOLO local (el servidor
-- y otros jugadores siguen viendo los builds); su proposito es aliviar
-- el renderizado/memoria del propio cliente.
local BUILD_FOLDER_NAMES = {"Area1Build", "Area2Build", "Area3Build"}
-- NOTA: la carpeta Skyline NO se borra completa: dentro de ella vive el
-- OuterGround (el suelo exterior del minimapa) que debe conservarse. En su
-- lugar, el paso 1b elimina uno por uno los hijos de Skyline exceptuando
-- los que se llamen OuterGround.
local SKYLINE_KEEP_NAMES = {"OuterGround"}

-- Siguiente objetivo de limpieza. Orden de barrido:
--  1. Carpetas de build (Area1Build/2/3) de cualquier minimapa
--  1b. Hijos de Skyline de cualquier minimapa EXCEPTO OuterGround
--      (la carpeta Skyline NO se elimina completa para conservar el suelo)
--  2. Models "Building" dentro de City.Divider_Gate1/Divider_Gate2
--  2b. Hojas del Gate2 (LeafL/LeafR) y Parts "GapWall" dentro de
--      City.Divider_Gate2
--  3. Parts "DividerBlock" dentro de los Divider_Gate1/2 de los DEMAS
--     minimapas (Neon, Rainbow, Ice, Volcano, Electro, Mecha...)
-- (Los Models de ToyRoom NO se gestionan aqui: se borran todos de golpe
-- en el bucle principal, ver mas abajo.)
-- Devuelve nil cuando ya no queda nada por eliminar.
local function findNextCleanupTarget()
	local dm = workspace:FindFirstChild("DungeonMap")
	if not dm then return nil end

	-- 1. Carpetas de build de cualquier minimapa
	for _, map in ipairs(dm:GetChildren()) do
		if map:IsA("Folder") then
			for _, name in ipairs(BUILD_FOLDER_NAMES) do
				local f = map:FindFirstChild(name)
				if f then return f end
			end
		end
	end

	-- 1b. Contenido de Skyline EXCEPTO OuterGround (uno por uno)
	-- Las carpetas Skyline tienen cientos de partes de decorado (Tower,
	-- TowerGlass, TowerTop, WindowRow, PylonBeam, KitOct...) pero tambien
	-- el OuterGround, que es el suelo exterior y debe permanecer.
	for _, map in ipairs(dm:GetChildren()) do
		if map:IsA("Folder") then
			local skyline = map:FindFirstChild("Skyline")
			if skyline then
				for _, child in ipairs(skyline:GetChildren()) do
					if not table.find(SKYLINE_KEEP_NAMES, child.Name) then
						return child
					end
				end
			end
		end
	end

	-- 2. Buildings de los Divider_Gate de City (uno por uno)
	local city = dm:FindFirstChild("City")
	if city then
		for _, gateName in ipairs({"Divider_Gate1", "Divider_Gate2"}) do
			local gate = city:FindFirstChild(gateName)
			if gate then
				for _, child in ipairs(gate:GetChildren()) do
					if child:IsA("Model") and child.Name == "Building" then
						return child
					end
				end
			end
		end

		-- 2b. Hojas del Gate2 (LeafL/LeafR) y GapWalls del Divider_Gate2 de
		-- City: las hojas corredizas del porton y los muros grises que
		-- cierran el hueco entre areas. Decorado/obstaculo que el auto path
		-- no necesita ver.
		local divider2 = city:FindFirstChild("Divider_Gate2")
		if divider2 then
			local gate2 = divider2:FindFirstChild("Gate2")
			if gate2 then
				for _, leafName in ipairs({"LeafL", "LeafR"}) do
					local leaf = gate2:FindFirstChild(leafName)
					if leaf then
						return leaf
					end
				end
			end
			for _, child in ipairs(divider2:GetChildren()) do
				if child:IsA("BasePart") and child.Name == "GapWall" then
					return child
				end
			end
		end
	end

	-- 3. DividerBlocks de los Divider_Gate de los minimapas NO-City
	-- NOTA: el gate de City no lleva DividerBlocks, sus equivalentes
	-- visuales son los Buildings (paso 2), por eso aqui se excluye.
	for _, map in ipairs(dm:GetChildren()) do
		if map:IsA("Folder") and map.Name ~= "City" then
			for _, gateName in ipairs({"Divider_Gate1", "Divider_Gate2"}) do
				local gate = map:FindFirstChild(gateName)
				if gate then
					for _, child in ipairs(gate:GetChildren()) do
						if child:IsA("BasePart") and child.Name == "DividerBlock" then
							return child
						end
					end
				end
			end
		end
	end

	return nil
end

-- Borrado de golpe de los Models de ToyRoom: se eliminan TODOS sus Models
-- hijos en un mismo tick (son 9 unidades pequenas, no carpetas con cientos
-- de descendientes, no hace falta repartirlos en el tiempo).
-- NOTA: se llama desde el bucle principal cuando ya no queda nada del barrido
-- por intervalos; como el bucle sigue corriendo, tambien captura un ToyRoom
-- que replique tarde al cliente.
local function purgeToyRoom()
	local dm = workspace:FindFirstChild("DungeonMap")
	if not dm then return end
	local toyRoom = dm:FindFirstChild("ToyRoom")
	if not toyRoom then return end

	local removed = 0
	for _, child in ipairs(toyRoom:GetChildren()) do
		if child:IsA("Model") then
			child.Parent = nil
			removed = removed + 1
		end
	end
	if removed > 0 then
		print("[NPCPath] Eliminando ToyRoom de golpe: " .. removed .. " models")
	end
end

task.spawn(function()
	if inMainGame then return end -- solo hay decorado de dungeon que limpiar
	while true do
		-- Tanda activa: eliminar todo lo que se pueda dentro del presupuesto
		-- de tiempo (BUILD_SWEEP_BUDGET) para no eternizar el barrido, sin
		-- riesgo de picos de lag: cada Parent = nil es una operacion acotada
		-- y el presupuesto limita cuanto trabajo cae en un mismo tick.
		local didWork = false
		local deadline = os.clock() + CONFIG.BUILD_SWEEP_BUDGET
		while os.clock() < deadline do
			local target = findNextCleanupTarget()
			if target then
				print("[NPCPath] Eliminando decorado local: " .. target:GetFullName())
				target.Parent = nil
				didWork = true
			else
				-- Nada pendiente del barrido: purgar ToyRoom de golpe
				purgeToyRoom()
				break
			end
		end
		-- Tanda con trabajo: ritmo rapido. Tanda vacia (barrido inicial
		-- completado): pasar a re-chequeo lento (BUILD_IDLE_INTERVAL) que
		-- sigue capturando minimapas/ToyRoom que repliquen tarde.
		task.wait(didWork and CONFIG.BUILD_DELETE_INTERVAL or CONFIG.BUILD_IDLE_INTERVAL)
	end
end)

-- ==================== Limpieza de decorado del juego MAIN ====================
-- OBJETIVO: eliminar en el CLIENTE el decorado pesado del mapa principal:
--  - dentro de workspace.MAP: barn, dummies, eagle islands, easter_park,
--    low poly rocks, normal trees, stairs, water y western
--  - hijos directos del Workspace: DinoPackPodiums, SkyDragonPodium y
--    ChickenEvent
-- Igual que la limpieza de la dungeon: borrado en tandas limitadas por
-- presupuesto de tiempo porque son carpetas con muchos descendientes,
-- y el escaneo se repite cada tanda para capturar instancias que repliquen
-- tarde al cliente. Al ser un LocalScript la eliminacion es SOLO local
-- (el servidor y otros jugadores siguen viendo todo); su proposito es
-- aliviar el renderizado/memoria del propio cliente.
local MAIN_MAP_FOLDER_NAMES = {
	"barn",
	"dummies",
	"eagle islands",
	"easter_park",
	"low poly rocks",
	"normal trees",
	"stairs",
	"water",
	"western",
}
local MAIN_WORKSPACE_NAMES = {
	"DinoPackPodiums",
	"SkyDragonPodium",
	"ChickenEvent",
}

-- Siguiente objetivo de limpieza del MAIN. Devuelve nil cuando no queda nada.
local function findNextMainCleanupTarget()
	-- 1. Carpetas dentro de workspace.MAP (barn, dummies, eagle islands...)
	local map = workspace:FindFirstChild("MAP")
	if map then
		for _, name in ipairs(MAIN_MAP_FOLDER_NAMES) do
			for _, child in ipairs(map:GetChildren()) do
				if string.lower(child.Name) == name then
					return child
				end
			end
		end
	end

	-- 2. Hijos directos del Workspace (DinoPackPodiums, SkyDragonPodium,
	-- ChickenEvent)
	for _, name in ipairs(MAIN_WORKSPACE_NAMES) do
		local inst = workspace:FindFirstChild(name)
		if inst then
			return inst
		end
	end

	return nil
end

task.spawn(function()
	if not inMainGame then return end -- solo hay decorado de MAIN que limpiar
	while true do
		-- Tanda activa con presupuesto de tiempo (igual que la limpieza de
		-- dungeon): varias eliminaciones por tanda hasta BUILD_SWEEP_BUDGET.
		local didWork = false
		local deadline = os.clock() + CONFIG.BUILD_SWEEP_BUDGET
		while os.clock() < deadline do
			local target = findNextMainCleanupTarget()
			if target then
				print("[NPCPath] Eliminando decorado del MAIN: " .. target:GetFullName())
				target.Parent = nil
				didWork = true
			else
				break
			end
		end
		-- Tanda vacia: barrido completado, re-chequeo lento por si el MAP
		-- u otro decorado replica tarde al cliente.
		task.wait(didWork and CONFIG.BUILD_DELETE_INTERVAL or CONFIG.BUILD_IDLE_INTERVAL)
	end
end)

-- ==================== No-colision en obstaculos de City ====================
-- OBJETIVO: quitar la colision (CanCollide = false) en el CLIENTE de:
--  - Door y Cabinet de los 3 switches (City.Goals.Switches.Switch1/2/3)
--  - ReaderBox del Reader del Gate2 (City.Divider_Gate2.Gate2.Reader)
-- Son los obstaculos fisicos que bloquean el paso del auto path hacia los
-- GoalPrompt (el prompt del switch vive en el Cabinet y el del gate en el
-- ReaderBox). NOTA: al ser un LocalScript el cambio es SOLO local (el
-- servidor y otros jugadores no se ven afectados), igual que el resto de
-- manipulaciones de este script.
-- NOTA: se reintenta periodicamente hasta conseguirlo porque el DungeonMap
-- (o alguna de sus partes) puede replicar tarde al cliente; cuando todo
-- queda aplicado, el bucle termina.
local function disableCityObstaclesCollision()
	local dm = workspace:FindFirstChild("DungeonMap")
	if not dm then return false end
	local city = dm:FindFirstChild("City")
	if not city then return false end

	local done = true

	-- Door y Cabinet de los 3 switches de City
	local goals = city:FindFirstChild("Goals")
	local switches = goals and goals:FindFirstChild("Switches")
	if switches then
		for _, switch in ipairs(switches:GetChildren()) do
			for _, partName in ipairs({"Door", "Cabinet"}) do
				local part = switch:FindFirstChild(partName)
				if part and part:IsA("BasePart") then
					part.CanCollide = false
				else
					done = false
				end
			end
		end
	else
		done = false
	end

	-- ReaderBox del Reader del Gate2 de City
	local divider = city:FindFirstChild("Divider_Gate2")
	local gate2 = divider and divider:FindFirstChild("Gate2")
	local reader = gate2 and gate2:FindFirstChild("Reader")
	local readerBox = reader and reader:FindFirstChild("ReaderBox")
	if readerBox and readerBox:IsA("BasePart") then
		readerBox.CanCollide = false
	else
		done = false
	end

	return done
end

task.spawn(function()
	if inMainGame then return end -- solo existe DungeonMap en la dungeon
	while true do
		if disableCityObstaclesCollision() then
			print("[NPCPath] Colision desactivada: Door/Cabinet de los 3 switches y ReaderBox del Gate2 de City")
			break
		end
		task.wait(2)
	end
end)

-- ==================== No-colision en obstaculos de Neon ====================
-- OBJETIVO: quitar la colision (CanCollide = false) en el CLIENTE de:
--  - TODOS los descendientes de los Models Node1/Node2/Node3 de
--    Neon.Goals.Switches (los nodos del puzzle que bloquean el paso)
--  - TODOS los descendientes de Neon.Divider_Gate2 (Gate2, DividerBlocks,
--    Buttress, GateStreet, etc.)
-- Igual que la seccion de City: el cambio es SOLO local (el servidor y
-- otros jugadores no se ven afectados) y se reintenta periodicamente
-- hasta conseguirlo porque el Neon (o alguna de sus partes) puede
-- replicar tarde al cliente; cuando todo queda aplicado, el bucle termina.
local function setDescendantsCanCollideFalse(inst)
	for _, desc in ipairs(inst:GetDescendants()) do
		if desc:IsA("BasePart") then
			desc.CanCollide = false
		end
	end
end

local function disableNeonObstaclesCollision()
	local dm = workspace:FindFirstChild("DungeonMap")
	if not dm then return false end
	local neon = dm:FindFirstChild("Neon")
	if not neon then return false end

	local done = true

	-- Node1/Node2/Node3 de Neon.Goals.Switches
	local goals = neon:FindFirstChild("Goals")
	local switches = goals and goals:FindFirstChild("Switches")
	if switches then
		for _, nodeName in ipairs({"Node1", "Node2", "Node3"}) do
			local node = switches:FindFirstChild(nodeName)
			if node then
				setDescendantsCanCollideFalse(node)
			else
				done = false
			end
		end
	else
		done = false
	end

	-- Todo el Divider_Gate2 de Neon (Gate2, DividerBlocks, Buttress...)
	local gate2 = neon:FindFirstChild("Divider_Gate2")
	if gate2 then
		setDescendantsCanCollideFalse(gate2)
	else
		done = false
	end

	return done
end

task.spawn(function()
	if inMainGame then return end -- solo existe DungeonMap en la dungeon
	while true do
		if disableNeonObstaclesCollision() then
			print("[NPCPath] Colision desactivada: Node1/2/3 de Switches y todo el Divider_Gate2 de Neon")
			break
		end
		task.wait(2)
	end
end)

-- ==================== No-colision GLOBAL del workspace ====================
-- OBJETIVO: quitar la colision (CanCollide = false) en el CLIENTE de TODO
-- lo que hay en el workspace, EXCEPTO los suelos donde el jugador debe
-- poder pisar:
--  - el Floor del ToyRoom (DungeonMap.ToyRoom.Floor)
--  - los OuterGround de los Skyline de cada minimapa (el suelo exterior)
-- EXCLUSIONES del escaneo:
--  - carpeta "NPC" del workspace: los NPCs aparecen y desaparecen
--    constantemente; escanearla cada ronda solo generaria trabajo
--    inutil (y lag) sin aportar nada.
--  - personajes de los jugadores: la colision del propio personaje la
--    gestiona el Humanoid y tocarla puede romper su comportamiento.
-- Igual que el resto de secciones: el cambio es SOLO local y el escaneo se
-- repite en tandas para capturar instancias que replicen tarde.
local GLOBAL_COLLIDE_IDLE = 2 -- segundos entre re-chequeos

local function isPlayerCharacter(inst)
	local character = inst
	while character and character ~= workspace do
		if Players:GetPlayerFromCharacter(character) then
			return true
		end
		character = character.Parent
	end
	return false
end

-- Un BasePart conserva la colision si es un suelo pisable: Floor del
-- ToyRoom o un OuterGround de cualquier Skyline.
local function keepsCollision(part)
	if part.Name == "OuterGround" then
		return true
	end
	-- Floor del ToyRoom (cualquier ancestro llamado ToyRoom)
	if part.Name == "Floor" then
		local anc = part.Parent
		while anc and anc ~= workspace do
			if anc.Name == "ToyRoom" then
				return true
			end
			anc = anc.Parent
		end
	end
	return false
end

local function applyGlobalNoCollide()
	local changed = 0
	for _, inst in ipairs(workspace:GetChildren()) do
		-- Excluir la carpeta NPC (NPCs apareciendo/desapareciendo a diario:
		-- escanearla solo cuesta rendimiento) y los personajes de jugadores
		if inst.Name == "NPC" or isPlayerCharacter(inst) then
			continue
		end
		for _, desc in ipairs(inst:GetDescendants()) do
			if desc:IsA("BasePart") and desc.CanCollide and not keepsCollision(desc) then
				desc.CanCollide = false
				changed = changed + 1
			end
		end
	end
	return changed
end

task.spawn(function()
	-- NOTA: NO se usa inMainGame aqui: esa deteccion ocurre UNA vez al
	-- arrancar el script (espera hasta 10s por DungeonEntrance) y si el
	-- mapa MAIN replica tarde, quedaria en false y la no-colision se
	-- aplicaria en el juego principal. En su lugar se comprueba en CADA
	-- pasada que exista workspace.DungeonMap, que SOLO existe en el juego
	-- secundario: si no esta, no se toca nada.
	while true do
		if workspace:FindFirstChild("DungeonMap") then
			local changed = applyGlobalNoCollide()
			if changed > 0 then
				print("[NPCPath] No-colision global: " .. changed .. " partes actualizadas")
			end
		end
		task.wait(GLOBAL_COLLIDE_IDLE)
	end
end)

-- ==================== Main Loop ====================
-- Corre en cada Heartbeat mientras enabled == true. El orden de los bloques
-- dentro ES el orden de prioridad (ver encabezado del script):
--   1. Validar personaje vivo (si no, destruir velocity y salir)
--   2. Auto Pick Up (DungeonPickups)      -> return al activarse
--   3. Progresion de areas (centro)       -> return al activarse
--   4. Nest activo                        -> return al activarse
--   5. Prompt mas cercano (Auto Press)    -> return al activarse
--   6. NPC mas cercano / freezeInPlace
-- NOTA: cada bloque que "toma el control" hace return para que los bloques de
-- menor prioridad no sobreescriban la velocidad en ese frame.

local lastScan = 0
-- Ultimo NPC al que se viajo (para decidir TP vs vuelo en el bloque NPC)
local lastTravelTarget = nil

-- ==================== Medida de seguridad: vida baja ====================
-- Siempre presente (no es un switch): cuando el jugador O el amigo del
-- carry estan por debajo del 30% de vida, el jugador sube 30 studs en el
-- eje Y inmediatamente y queda suspendido ahi hasta que ambos recuperen
-- vida por encima del 30%.
local SAFETY_HEALTH_THRESHOLD = 0.30
local SAFETY_OFFSET_Y = 60
local SAFETY_ORBIT_RADIUS = 75  -- studs de radio de la orbita
local SAFETY_ORBIT_SPEED = 50   -- studs/s de velocidad tangencial
local safetyState = {
	active = false,
	centerX = 0,     -- centro de la orbita en XZ (donde estaba el jugador
	centerZ = 0,    -- al activarse la proteccion)
	targetY = 0,    -- Y fija durante toda la orbita
	angle = 0,      -- angulo actual de la orbita
}

RunService.Heartbeat:Connect(function(dt)
	if not enabled then
		destroyVelocity()
		currentTarget = nil
		promptTarget = nil
		return
	end

	local char = LocalPlayer.Character
	local hrp = char and char:FindFirstChild("HumanoidRootPart")
	local humanoid = char and char:FindFirstChildOfClass("Humanoid")

	if not hrp or not humanoid or humanoid.Health <= 0 then
		destroyVelocity()
		currentTarget = nil
		return
	end

	-- ==================== Seguridad: vida baja (< 30%) ====================
	-- Corre ANTES del switch "enabled": la medida esta siempre presente.
	-- Si el jugador o el amigo del carry bajan del 30% de vida, subir
	-- 30 studs inmediatamente (una sola vez) y quedarse suspendido hasta
	-- que ambos vuelvan a estar por encima del 30%.
	-- MODO DISCRETO: con compania NO whitelist en la dungeon la orbita de
	-- seguridad NO corre (volar en circulos delataria el autofarm). No se
	-- hace nada especial: el jugador sigue con el flujo normal (caminando);
	-- cuando el intruso se va (discreetMode = false) la proteccion se
	-- re-activa sola, igual que el resto del sistema.
	local lowHealth = humanoid.MaxHealth > 0
		and humanoid.Health / humanoid.MaxHealth < SAFETY_HEALTH_THRESHOLD
	if not lowHealth and carryFriend and carryFriend.Parent ~= nil then
		local friendChar = carryFriend.Character
		local friendHum = friendChar and friendChar:FindFirstChildOfClass("Humanoid")
		if friendHum and friendHum.Health > 0 and friendHum.MaxHealth > 0
			and friendHum.Health / friendHum.MaxHealth < SAFETY_HEALTH_THRESHOLD then
			lowHealth = true
		end
	end

	if lowHealth and not discreetMode then
		if not safetyState.active then
			safetyState.active = true
			-- Centro de la orbita: la posicion XZ donde estaba el jugador al
			-- activarse la proteccion. La Y objetivo es 60 studs mas arriba.
			safetyState.centerX = hrp.Position.X
			safetyState.centerZ = hrp.Position.Z
			safetyState.targetY = hrp.Position.Y + SAFETY_OFFSET_Y
			-- Empezar la orbita desde el angulo que apunta hacia donde esta el
			-- jugador respecto al centro (si esta en el centro, angulo 0)
			local offsetX = hrp.Position.X - safetyState.centerX
			local offsetZ = hrp.Position.Z - safetyState.centerZ
			if offsetX * offsetX + offsetZ * offsetZ > 0 then
				safetyState.angle = math.atan2(offsetZ, offsetX)
			else
				safetyState.angle = 0
			end
			print("[NPCPath] Seguridad: vida baja, subiendo +"
				.. tostring(SAFETY_OFFSET_Y) .. " studs Y")
			-- Subir 30 studs inmediatamente (por CFrame para atravesar
			-- cualquier geometria sin importar el estado de colision)
			hrp.CFrame = hrp.CFrame + Vector3.new(0, SAFETY_OFFSET_Y, 0)
		end
		-- Orbitar: avanzar el angulo y colocar al jugador en el circulo de
		-- radio 75 alrededor del centro, siempre a la misma Y (por PivotTo,
		-- para atravesar cualquier geometria sin importar la colision)
		safetyState.angle = safetyState.angle
			+ (SAFETY_ORBIT_SPEED / SAFETY_ORBIT_RADIUS) * dt
		-- Colocar al jugador en el punto de la orbita usando la parte raiz
		local orbitCFrame = CFrame.new(
			safetyState.centerX + math.cos(safetyState.angle) * SAFETY_ORBIT_RADIUS,
			safetyState.targetY,
			safetyState.centerZ + math.sin(safetyState.angle) * SAFETY_ORBIT_RADIUS
		)
		hrp.CFrame = orbitCFrame
		return
	end
	-- Transicion discreta a mitad de orbita: si el modo discreto se activo
	-- mientras orbitabamos (el jugador quedo 60 studs en el aire), bajarlo
	-- de vuelta a su altura original con un solo CFrame para que caiga al
	-- suelo y continue con el flujo normal caminando.
	if discreetMode and safetyState.active then
		hrp.CFrame = hrp.CFrame - Vector3.new(0, SAFETY_OFFSET_Y, 0)
	end
	safetyState.active = false

	-- ==================== MODO DISCRETO: detener el autofarm ====================
	-- Con compania NO whitelist en la dungeon el autofarm se detiene por
	-- completo: no se va a por NPCs, prompts, pickups ni Nest. El jugador
	-- cae al suelo y el loop discreto dedicado simula W (1s) / S (1s)
	-- alternando hasta que el intruso se vaya (discreetMode = false).
	if discreetMode then
		destroyVelocity()
		currentTarget = nil
		promptTarget = nil
		return
	end

	local now = os.clock()

	-- ==================== Dodge: hover activo ====================
	-- Mientras el jugador esta suspendido encima del atacante, el dodge
	-- domina: su BodyVelocity (MaxForce 1e9) gana al de NPCPath (1e5) y
	-- este loop no toca la velocidad para no pelear con el hover.
	if dodgeState.hovering then
		return
	end

	-- ==================== Auto Carry ====================
	-- Prioridad sobre pickups, prompts y NPCs SOLO mientras el amigo NO
	-- esta siendo cargado (fases moving/waiting). Una vez el carry es
	-- exitoso, este bloque cede el control: el flujo continua EXACTAMENTE
	-- como si el sistema de carry no existiera (el auto path normal
	-- sigue corriendo mientras cargas al amigo). Lo mismo si el amigo
	-- muere: no se congela nada, solo se reintenta cuando respawnee.
	-- MODO DISCRETO: con compania NO whitelist en la dungeon el Auto Carry
	-- se INHABILITA por completo (no se vuela hacia el amigo ni se envian
	-- requests de carry): se actua como si el amigo seleccionado no
	-- existiera hasta que el intruso se vaya. Al salir el intruso
	-- (discreetMode = false) el ciclo de carry se re-activa solo, igual
	-- que el resto del sistema.
	if autoCarryEnabled and carryFriend and not discreetMode then
		if carryFriend.Parent == nil then
			-- El amigo se fue del juego: soltar seleccion y resetear
			carryFriend = nil
			carryState.phase = "idle"
		elseif isFriendAlive(carryFriend) and not isFriendBeingCarried(carryFriend) then
			-- Amigo vivo y NO cargado: ciclo de carry activo. Si esta muerto
			-- o ya lo cargamos, este bloque NO toma el control y el frame
			-- cae a los bloques de menor prioridad (flujo normal).
			local friendRoot = getFriendRoot(carryFriend)
			if friendRoot then
				local goal = friendRoot.Position + Vector3.new(0, CONFIG.CARRY_HEIGHT, 0)
				local dist = (goal - hrp.Position).Magnitude
				local bv = ensureVelocity(hrp)

				if carryState.phase == "waiting" then
					-- Esperando aceptacion: seguimos sobre el amigo por si
					-- acepta tarde (no nos alejamos en plena espera)
					if dist <= CONFIG.ARRIVE_DISTANCE then
						bv.Velocity = Vector3.zero
					else
						local dir = goal - hrp.Position
						if dir.Magnitude > 0 then
							bv.Velocity = dir.Unit * CONFIG.SPEED
						end
					end

					-- Timeout: no acepto en CARRY_WAIT_TIMEOUT -> reintentar
					if now - carryState.requestSentAt >= CONFIG.CARRY_WAIT_TIMEOUT then
						carryState.phase = "moving"
					end
					return
				end

				-- Fase moving (o idle): acercarse a 30 studs encima del amigo
				if dist <= CONFIG.ARRIVE_DISTANCE then
					bv.Velocity = Vector3.zero

					-- Llego encima del amigo: enviar la request (una sola,
					-- respetando el cooldown de reintento)
					if now - carryState.lastRequestAt >= CONFIG.CARRY_RETRY_DELAY then
						if sendCarryRequest(carryFriend) then
							carryState.requestSentAt = now
							carryState.phase = "waiting"
						end
					end
				else
					local dir = goal - hrp.Position
					if dir.Magnitude > 0 then
						bv.Velocity = dir.Unit * CONFIG.SPEED
					end
				end
				return
			end
		end
	end

	-- ==================== Auto Recoger ====================
	if autoCollectEnabled then
		if now - lastPromptScan >= CONFIG.PROMPT_SCAN_INTERVAL then
			lastPromptScan = now
			scanPrompts()
		end

		if promptTarget and not isPromptValid(promptTarget) then
			promptTarget = nil
		end

		if not promptTarget then
			promptTarget = findNearestPrompt(hrp.Position)
		end
	else
		promptTarget = nil
	end

	-- ==================== Auto Pickup (DungeonPickups) ====================
	-- Prioridad maxima: cualquier cosa que aparezca en DungeonPickups
	-- (drops del dungeon: gemas, huevos, etc.). Mientras haya algo ahi, se
	-- ignoran NPCs, prompts y Nest. Se revisa cada frame porque los drops
	-- pueden aparecer en cualquier momento.
	-- NOTA: al elegir el mejor drop se limpia promptTarget, currentTarget
	-- y lastTravelTarget. Limpiar lastTravelTarget fuerza que, al terminar
	-- el pickup y volver al bloque NPC, el viaje hacia el NPC sea un TP
	-- (currentTarget ~= lastTravelTarget) en vez de vuelo con BodyVelocity.
	if autopickupEnabled then
		local pickupFolder = workspace:FindFirstChild("DungeonPickups")
		if pickupFolder and #pickupFolder:GetChildren() > 0 then
			local best = nil
			local bestPos = nil
			local bestDist = math.huge

			for _, obj in ipairs(pickupFolder:GetChildren()) do
				local pos = nil
				if obj:IsA("BasePart") then
					pos = obj.Position
				elseif obj:IsA("Model") then
					local root = getNPCRoot(obj)
					pos = root and root.Position
				end
				if pos then
					local d = (pos - hrp.Position).Magnitude
					if d < bestDist then
						bestDist = d
						best = obj
						bestPos = pos
					end
				end
			end

			if best then
				promptTarget = nil
				currentTarget = nil
				lastTravelTarget = nil

				if bestDist <= CONFIG.ARRIVE_DISTANCE then
					-- Junto al pickup: esperar a que desaparezca del workspace
					-- (recogido) antes de seguir con el flujo normal
					stopInPlace(hrp, humanoid)
				else
					-- Teletransporte directo al pickup (antes: volaba hasta el)
					teleportTo(hrp, humanoid, bestPos)
				end
				return
			end
		end
	end

	-- ==================== Ir al centro de la siguiente area ====================
	-- Se activa SOLO una vez por area completada (flowState.centerTarget se
	-- limpia al llegar). Mientras navega al centro, limpia promptTarget y
	-- currentTarget para que nada de menor prioridad interrumpa.
	-- NOTA: se usa ARRIVE_DISTANCE como tolerancia de llegada.
	updateAreaFlow(hrp.Position, now)
	if flowState.centerTarget then
		local direction = flowState.centerTarget - hrp.Position

		if direction.Magnitude <= CONFIG.ARRIVE_DISTANCE then
			-- Llego al centro del Bounds: se acabo este estado (solo una vez)
			flowState.centerTarget = nil
			stopInPlace(hrp, humanoid)
		else
			promptTarget = nil
			currentTarget = nil
			-- Teletransporte directo al centro del Bounds (antes: caminaba/flotaba)
			teleportTo(hrp, humanoid, flowState.centerTarget)
			flowState.centerTarget = nil
			stopInPlace(hrp, humanoid)
		end
		return
	end

	-- ==================== Nest (prioridad absoluta) ====================
	-- Si hay un Nest activo (Model con HumanoidRootPart detectado en el
	-- escaneo de 4s), ir SI O SI hacia el, ignorando prompts y todo otro
	-- NPC hasta que su Humanoid llegue a 0 de vida.
	-- NOTA: el Nest aparece en el centro del area al completar el evento de
	-- prompts; por eso la progresion lleva al jugador justo ahi.
	local activeNest = updateNest(hrp.Position, now)
	if activeNest then
		local nestRoot = getNPCRoot(activeNest)
		if nestRoot then
			promptTarget = nil
			currentTarget = activeNest

			local nestGoal = nestRoot.Position + Vector3.new(0, CONFIG.NEST_VERTICAL_OFFSET, 0)
			local nestDist = (nestGoal - hrp.Position).Magnitude
			if nestDist <= CONFIG.ARRIVE_DISTANCE then
				stopInPlace(hrp, humanoid)
			else
				moveToGoal(hrp, humanoid, nestGoal)
			end
			return
		end
	end

	-- Los prompts activos tienen prioridad sobre los NPCs (solo si
	-- Auto Press esta activado y hay un prompt objetivo valido).
	-- Se considera "al alcance" si la distancia es <= min(MaxActivationDistance
	-- del propio prompt, PROMPT_ARRIVE_DISTANCE de la config).
	-- Al estar al alcance: se queda quieto y un thread aparte hace
	-- InputHoldBegin -> espera HoldDuration + 0.2s -> InputHoldEnd.
	-- NOTA (holdingPrompt): evita lanzar dos activaciones del mismo prompt;
	--   el prompt se libera (promptTarget = nil) solo cuando Triggered se
	--   disparo o el prompt quedo deshabilitado; si no se resuelve, el hold
	--   se reintenta tras 0.2s mientras el prompt siga activo.
	-- NOTA (collectedPrompts): el prompt resuelto se marca para no volver a
	--   buscarlo en esta ronda; scanPrompts reinicia la tabla si todos los
	--   prompts disponibles ya fueron recogidos.
	if autoCollectEnabled and promptTarget then
		currentTarget = nil

		local pos = getPromptPosition(promptTarget)
		local dist = (pos - hrp.Position).Magnitude

		if dist <= math.min(promptTarget.MaxActivationDistance, CONFIG.PROMPT_ARRIVE_DISTANCE) then
			-- Esta al alcance: quedarse quieto y activar el prompt
			stopInPlace(hrp, humanoid)

			if not holdingPrompt then
				holdingPrompt = true

				local prompt = promptTarget
				local resolved = false

				-- Detectar cuando el prompt se resuelve de verdad
				local triggeredConn = prompt.Triggered:Connect(function()
					resolved = true
				end)

				task.spawn(function()
					-- Hold con la duracion que define el juego (HoldDuration + 0.2s
					-- de margen). Si el prompt no se resuelve, se reintenta tras 0.2s
					-- mientras siga activo (antes: esperaba hasta 3s sin reintentar).
					while not resolved and prompt.Parent and prompt.Enabled do
						pcall(function()
							prompt:InputHoldBegin()
							task.wait(prompt.HoldDuration + 0.2)
							prompt:InputHoldEnd()
						end)
						task.wait(0.2)
					end

					triggeredConn:Disconnect()

					-- Marcar como resuelto solo si se activo o desaparecio
					if resolved or not prompt.Enabled or not prompt.Parent then
						collectedPrompts[prompt] = true
					end

					-- Liberar el objetivo solo cuando ya esta resuelto
					if promptTarget == prompt then
						promptTarget = nil
					end
					holdingPrompt = false
				end)
			end

			return
		end

		-- Teletransporte directo al prompt (antes: caminaba/flotaba hasta el);
		-- en la siguiente pasada del loop se detecta al alcance y arranca el hold.
		teleportTo(hrp, humanoid, pos)
		return
	end

	-- ==================== Dodge: ventana de peligro del latigazo ====================
	-- Mientras dura la ventana (DODGE_DURATION desde que se detecto el
	-- latigazo), el objetivo NPC debe estar FUERA del radio de
	-- DANGER_RADIUS studs alrededor del atacante. Si el objetivo seguro
	-- muere o queda dentro del radio, se busca otro NPC seguro; si no
	-- queda ninguno (p.ej. solo hay un NPC), el jugador se suspende encima
	-- del atacante con startHoverDodge.
	if dodgeState.attacker and now >= dodgeState.dangerUntil then
		dodgeState.attacker = nil -- la ventana de peligro expiro
	end

	if dodgeState.attacker then
		local attackerRoot = getNPCRoot(dodgeState.attacker)
		if attackerRoot and isNPCAlive(dodgeState.attacker) then
			-- El objetivo actual debe seguir vivo Y estar fuera del radio
			local curRoot = currentTarget and getNPCRoot(currentTarget)
			local curSafe = curRoot ~= nil
				and isNPCAlive(currentTarget)
				and (curRoot.Position - attackerRoot.Position).Magnitude > CONFIG.DANGER_RADIUS

			if not curSafe then
				local safe = findSafeNPC(hrp.Position, attackerRoot)
				if safe then
					currentTarget = safe
				else
					-- Ningun NPC fuera de peligro: hover encima del atacante
					startHoverDodge(attackerRoot)
					if dodgeState.hovering then
						return
					end
				end
			end
		else
			dodgeState.attacker = nil -- el atacante murio
		end
	end

	-- Revalidar objetivo NPC: si el target murio, buscar el siguiente mas cercano.
	-- NOTA (anti-salto): si el objetivo actual sigue vivo y no hay nadie con
	-- vida baja, NO se cambia de objetivo (evita ir saltando entre NPCs
	-- equidistantes cada SCAN_INTERVAL).
	if not currentTarget or not isNPCAlive(currentTarget) then
		currentTarget = nil
	end

	-- NOTA (dodge): mientras hay una ventana de peligro activa este bloque
	-- no revalida el objetivo (lo gestiona el bloque del dodge de arriba,
	-- que nunca elegira un NPC dentro del radio del atacante; sin esto, la
	-- prioridad de rematar vida baja podria mandar al jugador de vuelta al
	-- atacante en pleno latigazo).
	if not dodgeState.attacker
		and (not currentTarget or now - lastScan >= CONFIG.SCAN_INTERVAL) then
		lastScan = now

		-- Elegir objetivo: prioriza rematar NPCs con vida baja.
		-- Si el objetivo actual sigue vivo y no hay nadie con vida baja,
		-- se mantiene para no abandonarlo a medias.
		local nearest = findTargetNPC(hrp.Position)
		if nearest ~= currentTarget then
			if nearest and isNPCLowHealth(nearest) then
				-- Hay un NPC con vida baja: cambiar para rematarlo...
				-- PERO si el objetivo actual tambien esta con vida baja y vivo,
				-- se mantiene (stickiness): a 400 studs/s el "mas cercano con
				-- vida baja" cambia constantemente entre scans y el jugador
				-- oscillaba entre dos NPCs sin matar ninguno.
				if currentTarget
					and isNPCAlive(currentTarget)
					and isNPCLowHealth(currentTarget) then
					-- Mantener el objetivo actual (mismo tier de vida baja)
				else
					currentTarget = nearest
				end
			elseif not currentTarget or not isNPCAlive(currentTarget) then
				-- No hay objetivo actual valido: tomar el nuevo
				currentTarget = nearest
			end
			-- Si el objetivo actual sigue vivo y no hay nadie con vida baja,
			-- no cambiar (evita saltar entre NPCs)
		end
	end

	if not currentTarget then
		-- Sin objetivo: congelar en el sitio (NUNCA caer, porque con la
		-- colision off el jugador atravesaria el suelo)
		freezeInPlace(hrp)
		return
	end

	local targetRoot = getNPCRoot(currentTarget)
	if not targetRoot then
		currentTarget = nil
		freezeInPlace(hrp)
		return
	end

	-- Punto de destino: centro del NPC + offset vertical segun su
	-- nombre (Rex +15, Raptor/Carno/Spino +10, resto 0)
	local goalPos = targetRoot.Position
		+ Vector3.new(0, getNPCVerticalOffset(currentTarget), 0)

	local dist = (goalPos - hrp.Position).Magnitude

	if dist <= CONFIG.ARRIVE_DISTANCE then
		-- Ya esta al lado del NPC: quedarse quieto mientras siga vivo
		stopInPlace(hrp, humanoid)
		lastTravelTarget = currentTarget
		return
	end

	-- Cambio de NPC (o primer objetivo): TP inmediato hasta el. Mismo
	-- NPC que se alejo moviendose: vuelo normal (BodyVelocity) para
	-- seguirlo sin teleports constantes.
	if currentTarget ~= lastTravelTarget then
		lastTravelTarget = currentTarget
		teleportTo(hrp, humanoid, goalPos)
	else
		moveToGoal(hrp, humanoid, goalPos)
	end
end)

-- ==================== GUI ====================
-- Panel de control del script, creado por codigo en PlayerGui
-- (ScreenGui "NPCPathGui", no se destruye al respawn: ResetOnSpawn = false).
-- Controles (de arriba a abajo):
--   Status ...... texto del objetivo actual (se refresca cada 0.5s)
--   Enable ...... master switch del movimiento automatico
--   Auto Pad .... activa/desactiva el sistema AutoDungeon (solo MAIN)
--   Auto Press .. ir a los ProximityPrompts y activarlos
--   Auto Pick Up  priorizar objetos de DungeonPickups
--   Velocidad ... TextBox + OK para cambiar CONFIG.SPEED en vivo
--   Auto Attack . forzar el Auto Attack de la topbar
--   Auto Reset .. reset del personaje al limpiar la wave 6 del mapa Neon
--   Auto Carry .. lista de amigos para pedir carry
-- NOTA: la colision ya no tiene toggle: es fija por mapa
-- (MAIN = colision normal, DUNGEON = sin colision).
-- Tecla K muestra/oculta el panel. La ventana es arrastrable desde su barra.

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "NPCPathGui"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

local panel = Instance.new("Frame")
panel.Name = "Panel"
panel.Size = UDim2.new(0, 220, 0, 402)
panel.Position = UDim2.new(0.02, 0, 0.15, 0)
panel.BackgroundColor3 = Color3.fromRGB(28, 28, 34)
panel.BorderSizePixel = 0
panel.ClipsDescendants = true
panel.Parent = screenGui

local panelCorner = Instance.new("UICorner")
panelCorner.CornerRadius = UDim.new(0, 10)
panelCorner.Parent = panel

local panelStroke = Instance.new("UIStroke")
panelStroke.Color = Color3.fromRGB(55, 55, 65)
panelStroke.Thickness = 1
panelStroke.Parent = panel

-- Title bar
local titleBar = Instance.new("Frame")
titleBar.Name = "TitleBar"
titleBar.Size = UDim2.new(1, 0, 0, 32)
titleBar.BackgroundColor3 = Color3.fromRGB(38, 38, 48)
titleBar.BorderSizePixel = 0
titleBar.Parent = panel

local titleCorner = Instance.new("UICorner")
titleCorner.CornerRadius = UDim.new(0, 10)
titleCorner.Parent = titleBar

local titleFix = Instance.new("Frame")
titleFix.Size = UDim2.new(1, 0, 0, 10)
titleFix.Position = UDim2.new(0, 0, 1, -10)
titleFix.BackgroundColor3 = Color3.fromRGB(38, 38, 48)
titleFix.BorderSizePixel = 0
titleFix.Parent = titleBar

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -60, 1, 0)
titleLabel.Position = UDim2.new(0, 10, 0, 0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "NPC AutoPath"
titleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextSize = 14
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Parent = titleBar

local hideButton = Instance.new("TextButton")
hideButton.Size = UDim2.new(0, 25, 0, 25)
hideButton.Position = UDim2.new(1, -30, 0, 4)
hideButton.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
hideButton.Text = "-"
hideButton.TextColor3 = Color3.fromRGB(255, 255, 255)
hideButton.Font = Enum.Font.GothamBold
hideButton.TextSize = 16
hideButton.Parent = titleBar

local hideCorner = Instance.new("UICorner")
hideCorner.CornerRadius = UDim.new(0, 5)
hideCorner.Parent = hideButton

-- Content
local content = Instance.new("Frame")
content.Name = "Content"
content.Size = UDim2.new(1, 0, 1, -32)
content.Position = UDim2.new(0, 0, 0, 32)
content.BackgroundTransparency = 1
content.Parent = panel

-- Status label
local status = Instance.new("TextLabel")
status.Name = "Status"
status.Size = UDim2.new(1, -20, 0, 20)
status.Position = UDim2.new(0, 10, 0, 8)
status.BackgroundTransparency = 1
status.Text = "Estado: DESACTIVADO"
status.TextColor3 = Color3.fromRGB(200, 80, 80)
status.Font = Enum.Font.GothamBold
status.TextSize = 12
status.TextXAlignment = Enum.TextXAlignment.Left
status.Parent = content

-- Enable toggle
local toggleRow = Instance.new("Frame")
toggleRow.Name = "ToggleRow"
toggleRow.Size = UDim2.new(1, -20, 0, 28)
toggleRow.Position = UDim2.new(0, 10, 0, 34)
toggleRow.BackgroundTransparency = 1
toggleRow.Parent = content

local toggleLabel = Instance.new("TextLabel")
toggleLabel.Size = UDim2.new(0.7, 0, 1, 0)
toggleLabel.BackgroundTransparency = 1
toggleLabel.Text = "Enable"
toggleLabel.TextColor3 = Color3.fromRGB(220, 220, 225)
toggleLabel.Font = Enum.Font.Gotham
toggleLabel.TextSize = 13
toggleLabel.TextXAlignment = Enum.TextXAlignment.Left
toggleLabel.Parent = toggleRow

local toggleBtn = Instance.new("TextButton")
toggleBtn.Name = "Toggle"
toggleBtn.Size = UDim2.new(0.24, 0, 0.7, 0)
toggleBtn.Position = UDim2.new(0.74, 0, 0.15, 0)
toggleBtn.BackgroundColor3 = Color3.fromRGB(55, 55, 62)
toggleBtn.Text = ""
toggleBtn.AutoButtonColor = false
toggleBtn.Parent = toggleRow

local toggleCorner = Instance.new("UICorner")
toggleCorner.CornerRadius = UDim.new(1, 0)
toggleCorner.Parent = toggleBtn

local knob = Instance.new("Frame")
knob.Size = UDim2.new(0.4, 0, 0.8, 0)
knob.Position = UDim2.new(0.05, 0, 0.1, 0)
knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
knob.BorderSizePixel = 0
knob.Parent = toggleBtn

local knobCorner = Instance.new("UICorner")
knobCorner.CornerRadius = UDim.new(1, 0)
knobCorner.Parent = knob

local function setToggleVisual(on)
	toggleBtn.BackgroundColor3 = on
		and Color3.fromRGB(75, 195, 115)
		or Color3.fromRGB(55, 55, 62)
	knob.Position = on
		and UDim2.new(0.55, 0, 0.1, 0)
		or UDim2.new(0.05, 0, 0.1, 0)
end

-- Reflejar el estado inicial (activado por defecto) en la GUI
setToggleVisual(enabled)

local function updateStatus()
	if not enabled then
		status.Text = "Estado: DESACTIVADO"
		status.TextColor3 = Color3.fromRGB(200, 80, 80)
	elseif dodgeState.hovering then
		status.Text = "Esquivando: suspendido en el aire"
		status.TextColor3 = Color3.fromRGB(80, 200, 200)
	elseif dodgeState.attacker and currentTarget then
		status.Text = "Esquivando hacia: " .. currentTarget.Name
		status.TextColor3 = Color3.fromRGB(80, 200, 200)
	elseif autoCarryEnabled and carryFriend
		and isFriendAlive(carryFriend) and not isFriendBeingCarried(carryFriend) then
		-- Solo mostrar estado de carry cuando el ciclo esta activo
		-- (moving/waiting). Mientras cargamos al amigo (o esta muerto),
		-- el status muestra la actividad normal del auto path (mismo
		-- flujo que si el carry no existiera).
		if carryState.phase == "waiting" then
			status.Text = "Carry: esperando a " .. carryFriend.Name
			status.TextColor3 = Color3.fromRGB(80, 200, 200)
		else
			status.Text = "Carry: yendo hacia " .. carryFriend.Name
			status.TextColor3 = Color3.fromRGB(80, 200, 200)
		end
	elseif autoCollectEnabled and promptTarget then
		local name = promptTarget.ObjectText
		if name == "" then
			name = (promptTarget.Parent and promptTarget.Parent.Name) or "Prompt"
		end
		status.Text = "Recogiendo: " .. name
		status.TextColor3 = Color3.fromRGB(80, 200, 120)
	elseif currentTarget then
		status.Text = "Objetivo: " .. currentTarget.Name
		status.TextColor3 = Color3.fromRGB(80, 200, 120)
	else
		status.Text = "Sin NPCs vivos"
		status.TextColor3 = Color3.fromRGB(200, 160, 80)
	end
end

toggleBtn.MouseButton1Click:Connect(function()
	enabled = not enabled
	setToggleVisual(enabled)

	if not enabled then
		destroyVelocity()
		currentTarget = nil
	end

	updateStatus()
end)

-- Auto Pad toggle (sistema AutoDungeon: caminar al pad y entrar)
local padRow = Instance.new("Frame")
padRow.Name = "PadRow"
padRow.Size = UDim2.new(1, -20, 0, 28)
padRow.Position = UDim2.new(0, 10, 0, 68)
padRow.BackgroundTransparency = 1
padRow.Parent = content

local padLabel = Instance.new("TextLabel")
padLabel.Size = UDim2.new(0.7, 0, 1, 0)
padLabel.BackgroundTransparency = 1
padLabel.Text = "Auto Pad"
padLabel.TextColor3 = Color3.fromRGB(220, 220, 225)
padLabel.Font = Enum.Font.Gotham
padLabel.TextSize = 13
padLabel.TextXAlignment = Enum.TextXAlignment.Left
padLabel.Parent = padRow

local padBtn = Instance.new("TextButton")
padBtn.Name = "Toggle"
padBtn.Size = UDim2.new(0.24, 0, 0.7, 0)
padBtn.Position = UDim2.new(0.74, 0, 0.15, 0)
padBtn.BackgroundColor3 = Color3.fromRGB(55, 55, 62)
padBtn.Text = ""
padBtn.AutoButtonColor = false
padBtn.Parent = padRow

local padCorner = Instance.new("UICorner")
padCorner.CornerRadius = UDim.new(1, 0)
padCorner.Parent = padBtn

local padKnob = Instance.new("Frame")
padKnob.Size = UDim2.new(0.4, 0, 0.8, 0)
padKnob.Position = UDim2.new(0.05, 0, 0.1, 0)
padKnob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
padKnob.BorderSizePixel = 0
padKnob.Parent = padBtn

local padKnobCorner = Instance.new("UICorner")
padKnobCorner.CornerRadius = UDim.new(1, 0)
padKnobCorner.Parent = padKnob

local function setAutoPadVisual(on)
	padBtn.BackgroundColor3 = on
		and Color3.fromRGB(75, 195, 115)
		or Color3.fromRGB(55, 55, 62)
	padKnob.Position = on
		and UDim2.new(0.55, 0, 0.1, 0)
		or UDim2.new(0.05, 0, 0.1, 0)
end

setAutoPadVisual(autoPadEnabled)

padBtn.MouseButton1Click:Connect(function()
	autoPadEnabled = not autoPadEnabled
	setAutoPadVisual(autoPadEnabled)
end)

-- Auto collect toggle
local collectRow = Instance.new("Frame")
collectRow.Name = "CollectRow"
collectRow.Size = UDim2.new(1, -20, 0, 28)
collectRow.Position = UDim2.new(0, 10, 0, 102)
collectRow.BackgroundTransparency = 1
collectRow.Parent = content

local collectLabel = Instance.new("TextLabel")
collectLabel.Size = UDim2.new(0.7, 0, 1, 0)
collectLabel.BackgroundTransparency = 1
collectLabel.Text = "Auto Press"
collectLabel.TextColor3 = Color3.fromRGB(220, 220, 225)
collectLabel.Font = Enum.Font.Gotham
collectLabel.TextSize = 13
collectLabel.TextXAlignment = Enum.TextXAlignment.Left
collectLabel.Parent = collectRow

local collectBtn = Instance.new("TextButton")
collectBtn.Name = "Toggle"
collectBtn.Size = UDim2.new(0.24, 0, 0.7, 0)
collectBtn.Position = UDim2.new(0.74, 0, 0.15, 0)
collectBtn.BackgroundColor3 = Color3.fromRGB(55, 55, 62)
collectBtn.Text = ""
collectBtn.AutoButtonColor = false
collectBtn.Parent = collectRow

local collectCorner = Instance.new("UICorner")
collectCorner.CornerRadius = UDim.new(1, 0)
collectCorner.Parent = collectBtn

local collectKnob = Instance.new("Frame")
collectKnob.Size = UDim2.new(0.4, 0, 0.8, 0)
collectKnob.Position = UDim2.new(0.05, 0, 0.1, 0)
collectKnob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
collectKnob.BorderSizePixel = 0
collectKnob.Parent = collectBtn

local collectKnobCorner = Instance.new("UICorner")
collectKnobCorner.CornerRadius = UDim.new(1, 0)
collectKnobCorner.Parent = collectKnob

local function setCollectVisual(on)
	collectBtn.BackgroundColor3 = on
		and Color3.fromRGB(75, 195, 115)
		or Color3.fromRGB(55, 55, 62)
	collectKnob.Position = on
		and UDim2.new(0.55, 0, 0.1, 0)
		or UDim2.new(0.05, 0, 0.1, 0)
end

setCollectVisual(autoCollectEnabled)

collectBtn.MouseButton1Click:Connect(function()
	autoCollectEnabled = not autoCollectEnabled
	setCollectVisual(autoCollectEnabled)

	if not autoCollectEnabled then
		promptTarget = nil
	end
end)

-- Auto pickup toggle (DungeonPickups)
local pickRow = Instance.new("Frame")
pickRow.Name = "PickRow"
pickRow.Size = UDim2.new(1, -20, 0, 28)
pickRow.Position = UDim2.new(0, 10, 0, 136)
pickRow.BackgroundTransparency = 1
pickRow.Parent = content

local pickLabel = Instance.new("TextLabel")
pickLabel.Size = UDim2.new(0.7, 0, 1, 0)
pickLabel.BackgroundTransparency = 1
pickLabel.Text = "Auto Pick Up"
pickLabel.TextColor3 = Color3.fromRGB(220, 220, 225)
pickLabel.Font = Enum.Font.Gotham
pickLabel.TextSize = 13
pickLabel.TextXAlignment = Enum.TextXAlignment.Left
pickLabel.Parent = pickRow

local pickBtn = Instance.new("TextButton")
pickBtn.Name = "Toggle"
pickBtn.Size = UDim2.new(0.24, 0, 0.7, 0)
pickBtn.Position = UDim2.new(0.74, 0, 0.15, 0)
pickBtn.BackgroundColor3 = Color3.fromRGB(55, 55, 62)
pickBtn.Text = ""
pickBtn.AutoButtonColor = false
pickBtn.Parent = pickRow

local pickCorner = Instance.new("UICorner")
pickCorner.CornerRadius = UDim.new(1, 0)
pickCorner.Parent = pickBtn

local pickKnob = Instance.new("Frame")
pickKnob.Size = UDim2.new(0.4, 0, 0.8, 0)
pickKnob.Position = UDim2.new(0.05, 0, 0.1, 0)
pickKnob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
pickKnob.BorderSizePixel = 0
pickKnob.Parent = pickBtn

local pickKnobCorner = Instance.new("UICorner")
pickKnobCorner.CornerRadius = UDim.new(1, 0)
pickKnobCorner.Parent = pickKnob

local function setPickVisual(on)
	pickBtn.BackgroundColor3 = on
		and Color3.fromRGB(75, 195, 115)
		or Color3.fromRGB(55, 55, 62)
	pickKnob.Position = on
		and UDim2.new(0.55, 0, 0.1, 0)
		or UDim2.new(0.05, 0, 0.1, 0)
end

setPickVisual(autopickupEnabled)

pickBtn.MouseButton1Click:Connect(function()
	autopickupEnabled = not autopickupEnabled
	setPickVisual(autopickupEnabled)
end)

-- Speed row
local speedRow = Instance.new("Frame")
speedRow.Name = "SpeedRow"
speedRow.Size = UDim2.new(1, -20, 0, 28)
speedRow.Position = UDim2.new(0, 10, 0, 170)
speedRow.BackgroundTransparency = 1
speedRow.Parent = content

local speedLabel = Instance.new("TextLabel")
speedLabel.Size = UDim2.new(0.5, 0, 1, 0)
speedLabel.BackgroundTransparency = 1
speedLabel.Text = "Velocidad:"
speedLabel.TextColor3 = Color3.fromRGB(220, 220, 225)
speedLabel.Font = Enum.Font.Gotham
speedLabel.TextSize = 13
speedLabel.TextXAlignment = Enum.TextXAlignment.Left
speedLabel.Parent = speedRow

local speedBox = Instance.new("TextBox")
speedBox.Name = "SpeedBox"
speedBox.Size = UDim2.new(0.28, 0, 0.8, 0)
speedBox.Position = UDim2.new(0.52, 0, 0.1, 0)
speedBox.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
speedBox.Text = tostring(CONFIG.SPEED)
speedBox.PlaceholderText = "..."
speedBox.TextColor3 = Color3.fromRGB(255, 255, 255)
speedBox.PlaceholderColor3 = Color3.fromRGB(120, 120, 130)
speedBox.Font = Enum.Font.Gotham
speedBox.TextSize = 13
speedBox.ClearTextOnFocus = false
speedBox.Parent = speedRow

local speedCorner = Instance.new("UICorner")
speedCorner.CornerRadius = UDim.new(0, 6)
speedCorner.Parent = speedBox

local speedButton = Instance.new("TextButton")
speedButton.Name = "Apply"
speedButton.Size = UDim2.new(0.18, 0, 0.8, 0)
speedButton.Position = UDim2.new(0.82, 0, 0.1, 0)
speedButton.BackgroundColor3 = Color3.fromRGB(60, 140, 220)
speedButton.Text = "OK"
speedButton.TextColor3 = Color3.fromRGB(255, 255, 255)
speedButton.Font = Enum.Font.GothamBold
speedButton.TextSize = 12
speedButton.Parent = speedRow

local speedBtnCorner = Instance.new("UICorner")
speedBtnCorner.CornerRadius = UDim.new(0, 6)
speedBtnCorner.Parent = speedButton

local function applySpeed()
	local value = tonumber(speedBox.Text)
	if not value or value <= 0 then
		speedBox.Text = tostring(CONFIG.SPEED)
		return
	end
	CONFIG.SPEED = value
	speedBox.Text = tostring(value)
end

speedButton.MouseButton1Click:Connect(applySpeed)

speedBox.FocusLost:Connect(function(enterPressed)
	if enterPressed then
		applySpeed()
	end
end)

-- Auto Attack toggle (TopbarPlus)
local atkRow = Instance.new("Frame")
atkRow.Name = "AutoAttackRow"
atkRow.Size = UDim2.new(1, -20, 0, 28)
atkRow.Position = UDim2.new(0, 10, 0, 204)
atkRow.BackgroundTransparency = 1
atkRow.Parent = content

local atkLabel = Instance.new("TextLabel")
atkLabel.Size = UDim2.new(0.7, 0, 1, 0)
atkLabel.BackgroundTransparency = 1
atkLabel.Text = "Auto Attack"
atkLabel.TextColor3 = Color3.fromRGB(220, 220, 225)
atkLabel.Font = Enum.Font.Gotham
atkLabel.TextSize = 13
atkLabel.TextXAlignment = Enum.TextXAlignment.Left
atkLabel.Parent = atkRow

local atkBtn = Instance.new("TextButton")
atkBtn.Name = "Toggle"
atkBtn.Size = UDim2.new(0.24, 0, 0.7, 0)
atkBtn.Position = UDim2.new(0.74, 0, 0.15, 0)
atkBtn.BackgroundColor3 = Color3.fromRGB(55, 55, 62)
atkBtn.Text = ""
atkBtn.AutoButtonColor = false
atkBtn.Parent = atkRow

local atkCorner = Instance.new("UICorner")
atkCorner.CornerRadius = UDim.new(1, 0)
atkCorner.Parent = atkBtn

local atkKnob = Instance.new("Frame")
atkKnob.Size = UDim2.new(0.4, 0, 0.8, 0)
atkKnob.Position = UDim2.new(0.05, 0, 0.1, 0)
atkKnob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
atkKnob.BorderSizePixel = 0
atkKnob.Parent = atkBtn

local atkKnobCorner = Instance.new("UICorner")
atkKnobCorner.CornerRadius = UDim.new(1, 0)
atkKnobCorner.Parent = atkKnob

local function setAutoAttackVisual(on)
	atkBtn.BackgroundColor3 = on
		and Color3.fromRGB(75, 195, 115)
		or Color3.fromRGB(55, 55, 62)
	atkKnob.Position = on
		and UDim2.new(0.55, 0, 0.1, 0)
		or UDim2.new(0.05, 0, 0.1, 0)
end

setAutoAttackVisual(autoAttackEnabled)

atkBtn.MouseButton1Click:Connect(function()
	autoAttackEnabled = not autoAttackEnabled
	setAutoAttackVisual(autoAttackEnabled)

	-- Al desactivar, no forzar mas el icono (queda como este)
	if autoAttackEnabled then
		pcall(tryActivateAutoAttack)
	end
end)

-- Auto Reset toggle (reset al limpiar la wave 6 del mapa Neon)
local resetRow = Instance.new("Frame")
resetRow.Name = "ResetRow"
resetRow.Size = UDim2.new(1, -20, 0, 28)
resetRow.Position = UDim2.new(0, 10, 0, 238)
resetRow.BackgroundTransparency = 1
resetRow.Parent = content

local resetLabel = Instance.new("TextLabel")
resetLabel.Size = UDim2.new(0.7, 0, 1, 0)
resetLabel.BackgroundTransparency = 1
resetLabel.Text = "Auto Reset"
resetLabel.TextColor3 = Color3.fromRGB(220, 220, 225)
resetLabel.Font = Enum.Font.Gotham
resetLabel.TextSize = 13
resetLabel.TextXAlignment = Enum.TextXAlignment.Left
resetLabel.Parent = resetRow

local resetBtn = Instance.new("TextButton")
resetBtn.Name = "Toggle"
resetBtn.Size = UDim2.new(0.24, 0, 0.7, 0)
resetBtn.Position = UDim2.new(0.74, 0, 0.15, 0)
resetBtn.BackgroundColor3 = Color3.fromRGB(55, 55, 62)
resetBtn.Text = ""
resetBtn.AutoButtonColor = false
resetBtn.Parent = resetRow

local resetCorner = Instance.new("UICorner")
resetCorner.CornerRadius = UDim.new(1, 0)
resetCorner.Parent = resetBtn

local resetKnob = Instance.new("Frame")
resetKnob.Size = UDim2.new(0.4, 0, 0.8, 0)
resetKnob.Position = UDim2.new(0.05, 0, 0.1, 0)
resetKnob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
resetKnob.BorderSizePixel = 0
resetKnob.Parent = resetBtn

local resetKnobCorner = Instance.new("UICorner")
resetKnobCorner.CornerRadius = UDim.new(1, 0)
resetKnobCorner.Parent = resetKnob

local function setResetVisual(on)
	resetBtn.BackgroundColor3 = on
		and Color3.fromRGB(75, 195, 115)
		or Color3.fromRGB(55, 55, 62)
	resetKnob.Position = on
		and UDim2.new(0.55, 0, 0.1, 0)
		or UDim2.new(0.05, 0, 0.1, 0)
end

setResetVisual(autoResetEnabled)

resetBtn.MouseButton1Click:Connect(function()
	autoResetEnabled = not autoResetEnabled
	setResetVisual(autoResetEnabled)
end)

-- Auto Carry toggle + lista de amigos (ScrollingFrame)
local carryRow = Instance.new("Frame")
carryRow.Name = "CarryRow"
carryRow.Size = UDim2.new(1, -20, 0, 28)
carryRow.Position = UDim2.new(0, 10, 0, 272)
carryRow.BackgroundTransparency = 1
carryRow.Parent = content

local carryLabel = Instance.new("TextLabel")
carryLabel.Size = UDim2.new(0.7, 0, 1, 0)
carryLabel.BackgroundTransparency = 1
carryLabel.Text = "Auto Carry"
carryLabel.TextColor3 = Color3.fromRGB(220, 220, 225)
carryLabel.Font = Enum.Font.Gotham
carryLabel.TextSize = 13
carryLabel.TextXAlignment = Enum.TextXAlignment.Left
carryLabel.Parent = carryRow

local carryBtn = Instance.new("TextButton")
carryBtn.Name = "Toggle"
carryBtn.Size = UDim2.new(0.24, 0, 0.7, 0)
carryBtn.Position = UDim2.new(0.74, 0, 0.15, 0)
carryBtn.BackgroundColor3 = Color3.fromRGB(55, 55, 62)
carryBtn.Text = ""
carryBtn.AutoButtonColor = false
carryBtn.Parent = carryRow

local carryCorner = Instance.new("UICorner")
carryCorner.CornerRadius = UDim.new(1, 0)
carryCorner.Parent = carryBtn

local carryKnob = Instance.new("Frame")
carryKnob.Size = UDim2.new(0.4, 0, 0.8, 0)
carryKnob.Position = UDim2.new(0.05, 0, 0.1, 0)
carryKnob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
carryKnob.BorderSizePixel = 0
carryKnob.Parent = carryBtn

local carryKnobCorner = Instance.new("UICorner")
carryKnobCorner.CornerRadius = UDim.new(1, 0)
carryKnobCorner.Parent = carryKnob

local function setCarryVisual(on)
	carryBtn.BackgroundColor3 = on
		and Color3.fromRGB(75, 195, 115)
		or Color3.fromRGB(55, 55, 62)
	carryKnob.Position = on
		and UDim2.new(0.55, 0, 0.1, 0)
		or UDim2.new(0.05, 0, 0.1, 0)
end

setCarryVisual(autoCarryEnabled)

carryBtn.MouseButton1Click:Connect(function()
	autoCarryEnabled = not autoCarryEnabled
	setCarryVisual(autoCarryEnabled)

	if not autoCarryEnabled then
		carryState.phase = "idle"
	end
end)

-- Lista de jugadores: clic en un nombre = seleccionar/deseleccionar amigo
local carryList = Instance.new("ScrollingFrame")
carryList.Name = "CarryList"
carryList.Size = UDim2.new(1, -20, 0, 92)
carryList.Position = UDim2.new(0, 10, 0, 302)
carryList.BackgroundColor3 = Color3.fromRGB(34, 34, 40)
carryList.BorderSizePixel = 0
carryList.ScrollBarThickness = 4
carryList.CanvasSize = UDim2.new(0, 0, 0, 0)
carryList.AutomaticCanvasSize = Enum.AutomaticSize.Y
carryList.Parent = content

local listCorner = Instance.new("UICorner")
listCorner.CornerRadius = UDim.new(0, 6)
listCorner.Parent = carryList

local listLayout = Instance.new("UIListLayout")
listLayout.Padding = UDim.new(0, 2)
listLayout.SortOrder = Enum.SortOrder.LayoutOrder
listLayout.Parent = carryList

local function refreshCarryList()
	for _, child in ipairs(carryList:GetChildren()) do
		if child:IsA("TextButton") then
			child:Destroy()
		end
	end

	local order = 0
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			order = order + 1

			local btn = Instance.new("TextButton")
			btn.Name = "Friend_" .. plr.Name
			btn.Size = UDim2.new(1, -8, 0, 22)
			btn.BackgroundColor3 = (plr == carryFriend)
				and Color3.fromRGB(75, 195, 115)
				or Color3.fromRGB(45, 45, 52)
			btn.Text = "  " .. plr.Name
			btn.TextColor3 = Color3.fromRGB(230, 230, 235)
			btn.Font = Enum.Font.Gotham
			btn.TextSize = 12
			btn.TextXAlignment = Enum.TextXAlignment.Left
			btn.AutoButtonColor = false
			btn.LayoutOrder = order
			btn.Parent = carryList

			local corner = Instance.new("UICorner")
			corner.CornerRadius = UDim.new(0, 4)
			corner.Parent = btn

			btn.MouseButton1Click:Connect(function()
				if carryFriend == plr then
					carryFriend = nil -- clic de nuevo = deseleccionar
				else
					carryFriend = plr
					carryState.phase = "moving"
				end
				refreshCarryList()
			end)
		end
	end
end

-- Refresco de la lista cada 2s (jugadores que entran/salen)
task.spawn(function()
	while true do
		if screenGui.Parent then
			refreshCarryList()
		else
			break
		end
		task.wait(2)
	end
end)

-- Actualizar el status periodicamente para mostrar el objetivo actual
local statusConn
task.spawn(function()
	while true do
		if screenGui.Parent then
			if enabled then
				updateStatus()
			end
		else
			break
		end
		task.wait(0.5)
	end
end)

-- ==================== Keybinds ====================

-- X = KILL SWITCH: destruye TODO el script por completo. Apaga el
-- sistema, quita el BodyVelocity del personaje, elimina la GUI y
-- destruye la instancia del script; al destruirlo, el motor cancela
-- todos los threads (task.spawn/bucles) y desconecta todas las
-- conexiones que este script creo. No hay vuelta atras sin rejoin.
UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then
		return
	end

	if input.KeyCode == Enum.KeyCode.X then
		enabled = false
		destroyVelocity()
		if screenGui then
			screenGui:Destroy()
		end
		print("[NPCPath] Kill switch (X): script destruido por completo")
		script:Destroy()
	end
end)

UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then
		return
	end

	-- K = mostrar/ocultar GUI
	if input.KeyCode == Enum.KeyCode.K then
		panel.Visible = not panel.Visible
	end
end)

hideButton.MouseButton1Click:Connect(function()
	panel.Visible = false
end)

-- ==================== Draggable ====================

local dragging = false
local dragStart = nil
local startPos = nil

titleBar.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = input.Position
		startPos = panel.Position
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if dragging
		and (input.UserInputType == Enum.UserInputType.MouseMovement
			or input.UserInputType == Enum.UserInputType.Touch) then

		local delta = input.Position - dragStart

		panel.Position = UDim2.new(
			startPos.X.Scale,
			startPos.X.Offset + delta.X,
			startPos.Y.Scale,
			startPos.Y.Offset + delta.Y
		)
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
		dragging = false
	end
end)
