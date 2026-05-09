local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local mouse = player:GetMouse()

-- === ตั้งค่า ===
local AIMBOT_KEY = Enum.KeyCode.A -- ปุ่มเปิด/ปิด
local HEADSHOT_CHANCE = 70 -- โอกาสยิงโดนหัวกี่ % ที่เหลือโดนตัว
-- ===================

local aimbotEnabled = false
local headLockConnection = nil
local aimbotConnection = nil
local originalC0 = nil

-- ฟังก์ชันล็อคหัวตัวเอง
local function lockMyHead(character)
	local head = character:WaitForChild("Head")
	local neck = head:WaitForChild("Neck")
	originalC0 = neck.C0
	
	headLockConnection = RunService.Heartbeat:Connect(function()
		if neck and neck.Parent then
			neck.C0 = originalC0
		end
	end)
end

-- ฟังก์ชัน Aimbot ล็อคหัวคนอื่น
local function startAimbot()
	aimbotConnection = RunService.RenderStepped:Connect(function()
		if not aimbotEnabled then return end
		
		local target = mouse.Target
		if target and target.Parent then
			local targetPlayer = Players:GetPlayerFromCharacter(target.Parent)
			local targetHumanoid = target.Parent:FindFirstChild("Humanoid")
			
			-- เช็คว่าเป็นผู้เล่นอื่น ไม่ใช่ตัวเอง
			if targetHumanoid and targetPlayer and targetPlayer ~= player then
				local targetHead = target.Parent:FindFirstChild("Head")
				local targetTorso = target.Parent:FindFirstChild("UpperTorso") or target.Parent:FindFirstChild("Torso")
				
				-- สุ่มว่าจะยิงหัวหรือตัว
				if math.random(1, 100) <= HEADSHOT_CHANCE then
					-- ล็อคหัว 70%
					if targetHead then
						mouse.TargetFilter = targetHead
					end
				else
					-- ล็อคตัว 30%
					if targetTorso then
						mouse.TargetFilter = targetTorso
					end
				end
			end
		end
	end)
end

local function toggleAimbot()
	aimbotEnabled = not aimbotEnabled
	
	if aimbotEnabled then
		-- ล็อคหัวตัวเอง
		if player.Character then
			lockMyHead(player.Character)
		end
		
		-- เปิด Aimbot ยิงหัว
		startAimbot()
		print("AIMBOT ล็อคหัว: ON - ยิงหัว " .. HEADSHOT_CHANCE .. "%")
	else
		-- ปลดล็อคหัวตัวเอง
		if headLockConnection then
			headLockConnection:Disconnect()
			headLockConnection = nil
		end
		
		-- ปิด Aimbot
		if aimbotConnection then
			aimbotConnection:Disconnect()
			aimbotConnection = nil
		end
		mouse.TargetFilter = nil
		print("AIMBOT ล็อคหัว: OFF")
	end
end

UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then return end
	if input.KeyCode == AIMBOT_KEY then
		toggleAimbot()
	end
end)

-- ตายเกิดใหม่ยังล็อคต่อ
player.CharacterAdded:Connect(function(newChar)
	if aimbotEnabled then
		task.wait(0.5)
		lockMyHead(newChar)
	end
end)
