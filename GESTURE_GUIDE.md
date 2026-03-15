# 👐 Hand Gesture Position Guide

## Visual Reference for All Gestures

### 1️⃣ SINGLE RED/BLUE (Index Finger Only)

**RED (Left Hand)**
```
Left Hand:
  Thumb:    ↘️ Relaxed, pointing down
  Index:    ⬆️  EXTENDED UP (this is key!)
  Middle:   ↘️  Folded down
  Ring:     ↘️  Folded down  
  Pinky:    ↘️  Folded down
  
  Result: Red energy ball appears
```

**BLUE (Right Hand)**
```
Right Hand:
  Thumb:    ↘️ Relaxed, pointing down
  Index:    ⬆️  EXTENDED UP (this is key!)
  Middle:   ↘️  Folded down
  Ring:     ↘️  Folded down
  Pinky:    ↘️  Folded down
  
  Result: Blue energy ball appears
```

---

### 2️⃣ DUAL ENERGY (Both Index Fingers)

```
Both Hands:
  Left Index:   ⬆️  EXTENDED
  Right Index:  ⬆️  EXTENDED
  All other:    ↘️  Folded
  
  Result: Red + Blue together
  Move them close together → FUSION!
```

---

### 3️⃣ VOID DOMAIN EXPANSION (Crossed Fingers)

```
Either Hand:
  Index:    ⬆️  EXTENDED UP
  Middle:   ⬆️  EXTENDED UP
  Ring:     ↘️  Folded down
  Pinky:    ↘️  Folded down
  
  Step 1: Both extended upward
  Step 2: Cross them together ✖️
  Step 3: Keep tips close (< 4.5 cm)
  
  Result: Void domain (black hole + warp effect)
```

---

### 4️⃣ 3-FINGER CHARGE & THROW (New Position)

```
Either Hand:
  Index:    ⬆️  EXTENDED UP      ← Key!
  Middle:   ↘️  FOLDED DOWN      ← Key difference!
  Ring:     ⬆️  EXTENDED UP      ← Key!
  Pinky:    ⬆️  EXTENDED UP      ← Key!
  Thumb:    ↘️  Relaxed
  
  Step 1: Extend Index + Ring + Pinky (3 fingers total)
  Step 2: Keep Middle folded (curled in)
  Step 3: Hold this position for ~1 second
  Step 4: Release → Ball launches!
```

**Visual Comparison:**
```
Index Only:     😊 (just showing index)
3-Finger:       🤘 (rock hand sign - index, ring, pinky UP; middle DOWN)
```

---

### 5️⃣ DOMAIN EXPANSION (Both Hands Closed) - NEW!

```
Both Hands - CLOSED FISTS:
  ✊ + ✊
  
  Step 1: Make tight fists with BOTH hands
  Step 2: Keep them visible to camera
  Step 3: Hold position
  
  Result: 
    - Screen fades to BLACK over 1 second
    - Stays black for 2 seconds
    - Sound plays 🔊 (if set up)
    - Everything fades back to normal
```

---

## 📍 Finger Numbering (MediaPipe)

The app uses MediaPipe's finger numbering system:

```
Hand Landmarks:
  0  = Wrist
  1-4   = Thumb (1=base, 4=tip)
  5-8   = Index (5=base, 8=tip)
  9-12  = Middle (9=base, 12=tip)
  13-16 = Ring (13=base, 16=tip)
  17-20 = Pinky (17=base, 20=tip)
  
Detection checks:
  Tip vs PIP (Proximal Inter-Phalangeal):
  - Tip: 8, 12, 16, 20
  - PIP: 6, 10, 14, 18
  
  If Tip.y < PIP.y → Finger is EXTENDED ⬆️
  If Tip.y > PIP.y → Finger is FOLDED ↘️
```

---

## 🎯 Gesture Comparison Table

| Gesture | Index | Middle | Ring | Pinky | Action |
|---------|-------|--------|------|-------|--------|
| Red Single | ⬆️ | ↘️ | ↘️ | ↘️ | Hold near body |
| Blue Single | ⬆️ | ↘️ | ↘️ | ↘️ | Hold away from body |
| Void (Crossed) | ⬆️ | ⬆️ | ↘️ | ↘️ | Cross & hold close |
| 3-Finger Throw | ⬆️ | ↘️ | ⬆️ | ⬆️ | Hold 1 sec, release |
| **Domain Exp** | ✊ | ✊ | ✊ | ✊ | Both hands closed |

**Legend:**
- ⬆️ = Extended / Open
- ↘️ = Folded / Closed
- ✊ = Make a fist

---

## ⚙️ Tips for Accurate Detection

### ✅ DO's
- Keep hands in good lighting
- Extend/fold fingers FULLY (not halfway)
- Hold gestures for at least 1 full second
- Keep hands 30cm+ from your body
- Face the camera directly
- Keep hands in the camera frame

### ❌ DON'Ts
- Don't do halfway extensions
- Don't move too quickly between gestures
- Don't add extra finger positions
- Don't have hands in shadows
- Don't tilt hands too much

---

## 🔍 Debugging: Check Hand Skeleton

If gestures aren't detected, enable the debug overlay:

In `config.js`, ensure:
```javascript
DEBUG: {
    showLandmarks: true,  // This shows hand skeleton on screen
}
```

You'll see colored hand outlines:
- 🔴 RED = Left hand
- 🔵 BLUE = Right hand
- 🟡 Dots = Finger joints

**Check in skeleton:**
1. Are the dots in the right positions?
2. Are fingers extending/folding correctly?
3. Is the hand being detected at all?

---

## 📹 Recording Tips

For best results when streaming/recording:

1. **Lighting**: Bright room, face front
2. **Camera angle**: Camera at eye level, pointing at hands
3. **Hand distance**: 30-60cm from camera
4. **Background**: Non-reflective, non-white (better contrast)
5. **Skin tone**: Camera works best with visible skin contrast

---

## ⚡ Quick Reference Card

Keep this handy while using:

```
┌─ RED (Left) ─┐    ┌─ BLUE (Right) ─┐
│   Index ⬆️   │    │   Index ⬆️      │
│   Medium fist    │    Medium fist    │
│   Point down ↘️  │    Point down ↘️  │
└──────────────┘    └────────────────┘

VOID: Index + Middle ⬆️⬆️ (Cross them) ✖️
THROW: Index ⬆️ + Ring ⬆️ + Pinky ⬆️ (Middle ↘️)
DOMAIN: Both hands ✊✊ (closed fists)
```

---

That's it! Practice these hand positions and you'll master all the cursed techniques! 🌟
