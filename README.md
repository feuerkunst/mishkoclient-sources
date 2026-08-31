# 🟫 MishkoClient — Minecraft Client

> *Not just a cheat. A new way to see the world of blocks.*

Hey there! This is **MishkoClient** — a Minecraft client I built with one core idea: playing should be not only effective but also pleasing to the eye. This isn't a dull list of toggles; it's an attempt to make the UI feel like a natural part of your gameplay.

---

## 🎨 Visual Design: The Look & Feel

I put a lot of thought into the interface because even the most powerful features get annoying when they look like raw, ugly code.

### 1. **HUD — Minimalism with Purpose**
- All elements (arrays, coordinates, target indicators, counters) are clean and sharp.
- You can tweak the **background opacity** — so the info stays readable without blocking your view.
- The color palette is carefully chosen to be easy on the eyes, even during those long dark Minecraft nights.

### 2. **Animated ClickGUI Menu**
- Opens with a smooth, subtle fade-in (like it's breathing, not just popping up).
- Modules are color-coded for instant recognition:
  - 🟢 **Combat** — protective green
  - 🔵 **Movement** — calm ocean blue
  - 🟠 **Visual** — warm sunset orange
  - ⚪ **World** — neutral grey
- Sliders and checkboxes feature **smooth transitions** — no harsh snapping or jitter.

### 3. **Status Indicators**
- Active modules glow with a **soft neon outline** on the HUD.
- Toggling modules on/off triggers a tiny, subtle flash (it doesn't blind you, but you *feel* the click).

### 4. **Typography & Readability**
- I use a clean Sans-Serif font — it stays crisp even on smaller resolutions or big monitors.
- Font size automatically adapts to your in-game GUI scale.

### 5. **Environmental Effects (Optional)**
- You can enable a subtle **glow/aura** around your player — stylish, and surprisingly helpful for spotting your position in the dark.
- Full RGB customization for ESP outlines — from pastel dreamy tones to aggressive neon cyberpunk vibes.

> 🎯 The main philosophy: **Visuals shouldn't mess with your PvP**. I've tested this in real fights — the UI gives you the edge without cluttering your screen.

---

## ⚙️ Core Features (At a Glance)

| Category       | What it does                                  |
|----------------|-----------------------------------------------|
| **Combat**     | KillAura, HitBox, Velocity, AutoCrit          |
| **Movement**   | Sprint, Fly, Speed, NoFall                    |
| **Visual**     | ESP, Nametags, Chams, FullBright              |
| **World**      | X-Ray, Scaffold, Nuker                        |
| **Misc**       | AutoFish, FastPlace, NoSlow                   |

Every single module is **fully configurable** to match your personal playstyle.

---

## 🖥️ UI Sneak Peek

![UI Preview](screenshot.png)  
*(Drop your actual screenshot here!)*

This is what the ClickGUI looks like when open:
- Neat, card-style module layout
- Toggle switches that actually feel good to click
- Clear, color-based category separation

---

## 🚀 How to Install

1. Grab the latest release from the [Releases]() section.
2. Drop the `.jar` file into your `mods` folder (if using Forge) or follow the launcher-specific instructions.
3. Fire up Minecraft.
4. Hit `**Right Shift**` (default keybind) to open the ClickGUI.

---

## 🛠️ Tweak It Your Way

All your settings live in `.minecraft/config/chromasense/`:
- `config.json` — Core toggles and values
- `colors.json` — Manual color scheme editing (for those who want deep, surgical customization)

---

## 💬 FAQ (From the Dev)

**Q: Will the UI lag on my potato PC?**  
A: I've optimized the rendering hard. If you still feel stutters, just dial down the animations in the client settings.

**Q: Can I make the HUD fully transparent?**  
A: Yep! The opacity slider goes from 0% to 100% — blend it however you like.

**Q: Why these specific colors?**  
A: Because I was tired of boring, monotonous gray cheats. Minecraft is vibrant, and your UI should match that energy.

---

## 📌 Roadmap

- **Custom Fonts** — Load your own `.ttf` files
- **Theme Store** — Light / Dark / Cyberpunk presets
- **Weather Widget** — Just a tiny, chill forecast in the corner (because why not?)

---

## 🙌 Shoutouts

Thanks for giving this a shot. I genuinely tried to build more than just a cheating tool — I wanted to create a pleasant, easy-on-the-eyes companion for your cubic adventures.

Found a visual glitch or have a spicy UI idea? Hit me up in [Issues]()!

---

**Play in style.**  
— Your friendly developer
