# 🌌 GOJO - Quick Start Guide

## What Was Added

I've implemented all the hand gesture features you requested:

### 1. **Left Hand = RED, Right Hand = BLUE**
- Extend your left index finger → RED energy ball
- Extend your right index finger → BLUE energy ball
- (This was already working, confirmed and organized)

### 2. **Cross Fingers = Domain Expansion** 
- Cross your index and middle fingers on either hand
- Activates "Infinite Void" domain expansion effect
- Screen darkens with warp speed particle effects

### 3. **Flick Fingers (3-Finger Gesture) = Throw Ball**
- Extended: Index + Ring + Pinky fingers (keep middle curled)
- Hold for ~1 second to charge
- Release → Ball launches toward you!
- Works independently for each hand

### 4. **Close Both Hands = Domain Expansion with Sound** ✨ **[NEW]**
- Make closed fists with BOTH hands simultaneously
- Screen goes: Fade to BLACK → Sound plays → Fade back to normal
- All energy balls hide during the effect
- Takes about 2-3 seconds total

---

## 📋 Setup Requirements

### 1. Test the Hand Detection First
```bash
npm install
npm start
```
Then open `http://localhost:8000` in your browser or run:
```bash
npx http-server .
```

### 2. Grant Camera Permission
- Your browser will ask for camera access
- Click "Allow" to use your webcam

### 3. Add the Domain Expansion Sound (Optional but Recommended)
1. Download or find a "domain expansion" sound effect (MP3 or WAV)
2. Save it as `domain-expansion.mp3` in the root folder
3. The sound will play when you close both hands

See **AUDIO_SETUP.md** for detailed instructions.

---

## 🎮 How to Test Each Feature

### Test RED/BLUE
```
1. Open the app
2. Extend your LEFT index finger → Red ball appears
3. Extend your RIGHT index finger → Blue ball appears
```

### Test Domain Expansion (Crossed Fingers - Void)
```
1. Extend both index and middle fingers
2. Cross them together (bring tips close)
3. Screen should darken and show warp effect
```

### Test 3-Finger Throw
```
1. Extend: Index + Ring + Pinky (middle stays curled)
2. Hold for 1 second (watch the ball grow)
3. Release → Ball launches!
```

### Test Domain Expansion with Sound (NEW)
```
1. Make closed fists with BOTH hands
2. Hold them closed
3. Screen fades to black
4. Sound plays* (if audio file is set up)
5. Screen fades back
*Audio requires audio file setup (see AUDIO_SETUP.md)
```

---

## 🔧 Configuration

Edit `config.js` to customize:

```javascript
// Sound Volume
DOMAIN_EXPANSION: {
    soundVolume: 0.7,  // Change to 0-1 (0=silent, 1=max)
}

// Black Screen Duration
DOMAIN_EXPANSION: {
    blackScreenDuration: 60,  // frames (30fps ≈ 2 seconds)
    fadeInDuration: 30,
    fadeOutDuration: 30,
}

// Gesture Sensitivity
DETECTION: {
    crossedFingerThreshold: 0.045,  // How close to detect as "crossed"
    chargeFrames: 20,               // How long to charge before throw
}
```

---

## 📚 Files Updated

- ✅ **config.js** - Added DOMAIN_EXPANSION settings
- ✅ **index.html** - Added gesture detection & animations
- 📄 **AUDIO_SETUP.md** - Audio setup instructions
- 📄 **CONTROLS.md** - Full controls reference

---

## 🎯 Debugging Tips

If gestures don't work:

1. **Check hand skeleton** (enabled by default)
   - Edit `config.js`: `DEBUG.showLandmarks: true`
   - You should see colored hand outlines

2. **Better lighting** - Ensure good lighting on your hands

3. **Hand position** - Keep hands 30cm+ from your body, visible in camera

4. **Gesture timing** - Hold gestures for a full second before releasing

5. **Camera permissions** - Make sure you allowed camera access

---

## 🎬 Next Steps

1. ✅ Run `npm start` or `npx http-server .`
2. ✅ Test each gesture with the camera
3. ✅ Download a domain expansion sound and add it (see AUDIO_SETUP.md)
4. ✅ Adjust sensitivity in config.js if needed
5. ✅ Show off your cursed techniques! 🌟

---

## 📞 Issues?

If something isn't working:
- Check browser console for errors (F12 → Console)
- Verify camera is working (enabled in browser settings)
- Make sure you're extending/closing fingers fully
- Try adjusting detection settings in config.js

Enjoy the experience! 🔥
