<div align="center">

# 🤞 Jujutsu Kaisen: Gojo Satoru — Cursed Technique Visualizer

**SAT0RU SYSTEM** — Bringing the Limitless into reality.  
Interactive WebAR experience powered by **Three.js** and **MediaPipe**.

## 🔴🔵🟣 LIVE DEMO: [gojosat0ru.netlify.app](https://gojosat0ru.netlify.app)

![Demo](video/demo.gif)   

</div>

## ✨ Features & Techniques

Using advanced particle systems and post-processing (Bloom, Shake), the system visualizes:

| Technique | Trigger | Visuals |
| :--- | :--- | :--- |
| **🔴 RED (赫)**<br>Cursed Technique Reversal | Extend **Left Index Finger** | White-hot core, red lightning sparks, screen shake. violent repulsive force. |
| **🔵 BLUE (蒼)**<br>Cursed Technique Lapse | Extend **Right Index Finger** | Electric Blue + Cyan vortex, implosion effect. Chaotic attractive force. |
| **🟣 PURPLE (茈)**<br>Hollow Technique | **Fuse:** Bring Left & Right Index together<br>**Fire:** 3-Finger Charge + Snap | Massive Purple sphere, high intensity bloom, debris particles. The ultimate destruction. |
| **🌌 UNLIMITED VOID (無量空処)**<br>Domain Expansion | **Cross Fingers** (Index + Middle) | **Warp Speed Intro** (hyperspace streaks) → **Black Hole** (massive accretion disk) → **Cosmic Dimming**. |

## 🛠️ Installation & Usage

1.  **Clone the repository**
    ```bash
    git clone https://github.com/justHman/GOJO_SATORU.git
    cd GOJO_SATORU
    ```

2.  **Install dependencies** (optional)
    ```bash
    npm install
    ```

3.  **Run the project**
    *   Simply open `index.html` in a modern browser (Chrome/Edge recommended).
    *   OR run a local server:
        ```bash
        npx http-server .
        ```

## ⚙️ Configuration

You can customize effects in `config.js`:
*   **Particle Counts**: Adjust `BALL_COUNT` for performance.
*   **Colors & Sizes**: Tweak `RED`, `BLUE`, `PURPLE` settings.
*   **Warp Speed**: Change `warpSpeed`, `warpDuration` in `VOID` section.

---

<div align="center">

## 🌟 Support & Connect

If you enjoyed this project, please consider:
**⭐ Giving it a Star on GitHub!**  
Sharing your cursed techniques with `#SAT0RU`

> *"Nah, I'd win."* — Gojo Satoru

</div>

---

## 📖 Instructions

### How to Use
1. **Allow camera access** when prompted by the browser.
2. Your **webcam feed** appears in the background — the app reads your hand gestures in real time via **MediaPipe**.
3. Hold your hand(s) up clearly in front of the camera (30–60 cm away, good lighting).
4. Perform the gestures below to trigger each cursed technique.

### ✅ Tips for Best Detection
| Do ✅ | Don't ❌ |
|-------|---------|
| Keep hands well-lit | Cast shadows on your hands |
| Extend/fold fingers **fully** | Do halfway extensions |
| Hold gestures for ~1 second | Switch gestures too quickly |
| Keep hands in frame | Go out of camera view |
| Face camera directly | Tilt hands sideways heavily |

### ⚙️ Debug Mode
If gestures aren't detected, enable the skeleton overlay in `config.js`:
```javascript
DEBUG: {
    showLandmarks: true,  // Shows hand skeleton on screen
}
```
- 🔴 Red outline = Left hand &nbsp; 🔵 Blue outline = Right hand &nbsp; 🟡 Dots = Finger joints

---

## 🤞 Hand Gesture Reference

### ⚡ Quick Reference
```
┌─── RED 🔴 (Left Hand) ────┐    ┌─── BLUE 🔵 (Right Hand) ───┐
│  Index ⬆️   Others ↘️     │    │  Index ⬆️   Others ↘️      │
└───────────────────────────┘    └────────────────────────────┘

VOID 🌌    : Index ⬆️ + Middle ⬆️ → Cross them ✖️ (keep tips < 4.5 cm)
THROW 💥   : Index ⬆️ + Ring ⬆️ + Pinky ⬆️  (Middle ↘️) — hold 1 sec, release
DOMAIN 🎆  : Both hands closed fists ✊✊
FUSION 🟣  : Bring Left Index + Right Index very close together
```

### 📋 Full Gesture Table

| Gesture | Hand(s) | Fingers | Effect |
|---------|---------|---------|--------|
| **🔴 RED** — Reversal | Left | Index ⬆️, others ↘️ | Red energy ball, lightning sparks, screen shake |
| **🔵 BLUE** — Lapse | Right | Index ⬆️, others ↘️ | Blue vortex, implosion effect |
| **Dual Energy** | Both | Both index fingers ⬆️ | Red + Blue appear together |
| **🟣 PURPLE** — Hollow | Both (fuse) | Bring both index tips very close | Spiral → collide → Purple explosion |
| **💥 3-Finger Charge & Throw** | Either | Index ⬆️ + Ring ⬆️ + Pinky ⬆️ (Middle ↘️) | Hold ~1 sec to charge, release to launch |
| **🌌 VOID** — Unlimited Void | Either | Index ⬆️ + Middle ⬆️, cross ✖️ | Warp speed → Black hole → Cosmic dim |
| **🎆 DOMAIN EXPANSION** | Both | Both fists closed ✊✊ | Screen fades black, sound plays, fades back |

### 🖐️ Finger Positions in Detail

**☝️ Index Only — RED or BLUE**
```
Index:  ⬆️ Extended up   (this is the key!)
Middle: ↘️ Folded down
Ring:   ↘️ Folded down
Pinky:  ↘️ Folded down
```

**✌️ VOID — Crossed Fingers**
```
Index:  ⬆️ Extended
Middle: ⬆️ Extended
        → Cross both tips together ✖️ (keep < 4.5 cm apart)
Ring:   ↘️ Folded
Pinky:  ↘️ Folded
```

**🤘 3-Finger Charge & Throw**
```
Index:  ⬆️ Extended   ← must extend
Middle: ↘️ FOLDED     ← key difference! (rock sign 🤘)
Ring:   ⬆️ Extended
Pinky:  ⬆️ Extended
→ Hold 1 second to charge → release → ball launches toward camera!
```

**✊✊ Domain Expansion**
```
Both Hands: Tight closed fists — keep both visible to camera
→ Screen fades black → "Domain Expansion" sound plays → fades back to normal
```

