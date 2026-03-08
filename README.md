# Therapy-FiveM-Webhook
A zero-config, visual Discord Webhook builder and Lua code generator for FiveM servers.
<div align="center">
  <h1>🎮 Therapy FiveM Webhook Builder</h1>
  
  <p>
    <strong>A zero-config, visual Discord Webhook builder for FiveM Server Owners & Developers.</strong>
    <br />
    <i>Design your Discord logs visually and generate ready-to-use Lua code in seconds.</i>
  </p>

  <p>
    <a href="#-features">Features</a> •
    <a href="#-live-demo">Live Demo</a> •
    <a href="#-how-to-use">How to Use</a>
  </p>

  ![License](https://img.shields.io/badge/License-MIT-blue.svg)
  ![Platform](https://img.shields.io/badge/Platform-FiveM-F5A623.svg)
  ![Language](https://img.shields.io/badge/Language-HTML%20%2F%20JS-E34F26.svg)
</div>

<hr />

## 🚀 Overview
Tired of tweaking Discord webhook JSONs, guessing hex colors, and restarting your FiveM server just to see if your logs look good? 

**Therapy Webhook Builder** solves this. It provides a web-based, live-preview environment where you can design your Discord embeds visually. Once you are happy with the result, it automatically generates the `PerformHttpRequest` Lua code for your FiveM scripts.

## ✨ Features
* **👁️ Live Discord Preview:** See exactly how your log will look in Discord before sending it.
* **🎨 Visual Color Picker:** Choose your embed line color easily without messing with decimal conversions.
* **🚀 Direct Test Message:** Send a test payload directly to your Discord channel from the browser.
* **📝 Auto Lua Generator:** One click to get the exact Lua snippet you need for your FiveM server.
* **⚡ Zero Setup:** No database, no backend. 100% client-side HTML & JavaScript.

## 🔗 Live Demo
You don't need to download anything! You can use the tool directly from your browser here:

👉 **[Launch Therapy Webhook Builder](https://Terapizma.github.io/Therapy-FiveM-Webhook/)** 👈

## 🛠 How to Use (For Server Owners)

1. Open the **Live Demo** link above.
2. Paste your **Discord Webhook URL** into the input field.
3. Customize the Bot Name, Embed Title, Description, and Color.
4. Watch the right-side panel update in real-time.
5. Click **"Test Mesajı Gönder"** to verify it works in your Discord.
6. Click **"Lua Kodunu Al"** to copy the generated code and paste it into your FiveM resource (e.g., inside `server.lua`).

### Example Generated Lua Code:
```lua
local webhookURL = "YOUR_WEBHOOK_URL_HERE"

function SendTherapyLog()
    local embed = {
        {
            ["color"] = 5793266,
            ["title"] = "System Notification",
            ["description"] = "Player ID [45] used a weapon.",
            ["footer"] = {
                ["text"] = "Therapy System",
            },
        }
    }
    PerformHttpRequest(webhookURL, function(err, text, headers) end, 'POST', json.encode({username = "Therapy Logger", embeds = embed}), { ['Content-Type'] = 'application/json' })
end
