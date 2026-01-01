local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "Delta | AFK System V2",
   LoadingTitle = "Carregando Sistema Profissional...",
   LoadingSubtitle = "by Gemini",
   ConfigurationSaving = {
      Enabled = true,
      FolderName = "DeltaAFK",
      FileName = "Config"
   }
})

local Tab = Window:CreateTab("Principal", 4483362458) -- Ícone de Home

-- Variáveis de controle
local AFKV2_Enabled = false
local AntiAFK_Enabled = false

-- Sistema Anti-AFK (Evita o erro 260/Disconect)
local VirtualUser = game:GetService("VirtualUser")
game:GetService("Players").LocalPlayer.Idled:Connect(function()
    if AntiAFK_Enabled then
        VirtualUser:CaptureController()
        VirtualUser:ClickButton2(Vector2.new())
    end
end)

--- SEÇÃO AFK V2 ---
Tab:CreateSection("Sistemas Anti-Idle")

Tab:CreateToggle({
   Name = "Ativar AFK V2 (Pulo Ultra Rápido)",
   CurrentValue = false,
   Flag = "AFKV2", 
   Callback = function(Value)
      AFKV2_Enabled = Value
      
      task.spawn(function()
         while AFKV2_Enabled do
            local character = game.Players.LocalPlayer.Character
            if character and character:FindFirstChild("Humanoid") then
                character.Humanoid.Jump = true
            end
            task.wait(0.01) -- Velocidade ultra rápida de pulo
         end
      end)
   end,
})

Tab:CreateToggle({
   Name = "Anti-AFK Profissional (Evita Kick)",
   CurrentValue = false,
   Flag = "AntiAFK", 
   Callback = function(Value)
      AntiAFK_Enabled = Value
      if Value then
          Rayfield:Notify({
             Title = "Sistema Ativo",
             Content = "Você não será mais desconectado por inatividade.",
             Duration = 5,
             Image = 4483362458,
          })
      end
   end,
})

Tab:CreateSection("Configurações")

Tab:CreateButton({
   Name = "Destruir Interface",
   Callback = function()
      Rayfield:Destroy()
   end,
})
