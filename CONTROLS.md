# Hand Gesture Controls - Complete Guide

## New Gesture Features

### 1. **Right Hand = BLUE Technique**
- Extend your right index finger (pointer finger)
- The blue cursed energy ball appears in the top-right corner
- Move your finger to control the blue ball position

### 2. **Left Hand = RED Technique**
- Extend your left index finger (pointer finger)
- The red cursed energy ball appears in the top-left corner
- Move your finger to control the red ball position

### 3. **Both Hands Extended = Dual Energy**
- Extend index fingers from both hands
- Both red and blue balls appear together
- Controls the dual cursed energy display

### 4. **Cross Your Fingers = Domain Expansion: Infinite Void** ⚡
- Cross your index and middle finger on either hand
- Screen shows warp speed effect with white/purple particles
- Creates the Infinity void domain effect
- The screen will dim (opacity 0.8)
- Hold the gesture to maintain the effect
- Release to exit

### 5. **Close Both Hands = Domain Expansion** 🎆 (NEW)
- Make closed fists with BOTH hands at the same time
- Screen goes BLACK (fade in effect)
- Domain expansion sound plays 🎵
- Black screen holds for a moment
- Screen fades back to normal (fade out effect)
- All energy effects hide during this animation

### 6. **3-Finger Charge & Throw** 💥 (Flick/Snap)
- Extend index finger + ring finger + pinky (keep middle finger curled)
- Hold these 3 fingers extended for ~1 second (charging)
- The ball will grow and glow more intensely during charge
- Release the gesture = BALL THROWS toward you!
- Works with both hands independently
- Red ball throws from left hand
- Blue ball throws from right hand
- Ball will grow and fly toward the camera

### 7. **Fusion Animation** 🌌 (Fuse Red + Blue)
- Bring your left index finger (red) and right index finger (blue) VERY CLOSE together
- When they're close enough, the two balls will:
  1. Orbit around each other in a binary star pattern
  2. Spiral inward faster and faster
  3. Collide and explode with intense bloom effect
  4. Transform into the PURPLE (Hollow Technique) combined energy
- After fusion, you can still control the purple ball with your fingers
- Move your fingers to control the merged purple energy

---

## Control Summary

| Gesture | Hand(s) | Effect | Result |
|---------|---------|--------|--------|
| Index Extended | Left | Red Energy | Single red ball |
| Index Extended | Right | Blue Energy | Single blue ball |
| Both Index Extended | Both | Dual Energy | Red + Blue balls together |
| Index + Middle Crossed | Either | Void Expansion | Black hole + warp effect |
| Both Hands Closed | Both | Domain Expansion | Black screen + sound |
| 3 Fingers Extended | Either | Charge & Throw | Ball launches toward camera |
| Index Close Together | Both | Fusion | Red + Blue merge into Purple |

---

## Tips

1. **Detection Works Best When:**
   - Good lighting in your room
   - Your hands are clearly visible to the camera
   - You're facing the camera directly
   - Hand is at least 30cm (1 foot) from your body

2. **If Gestures Don't Register:**
   - Check the hand skeleton overlay (enable in settings)
   - Make sure your fingers are clearly extended or curled
   - Move your hand closer to the camera
   - Ensure good lighting

3. **Combining Techniques:**
   - Domain Expansion (closed fists) CANCELS all other active techniques
   - Void (crossed fingers) has priority over regular techniques
   - You can chain 3-finger throw with fusion if you're careful

---

## Configuration

To customize behavior, edit `config.js`:

```javascript
// Gesture detection sensitivity
DETECTION: {
    crossedFingerThreshold: 0.045,  // How close fingers need to be to cross
    chargeFrames: 20,               // Frames needed to charge (1 frame ≈ 16.67ms)
    minDetectionConfidence: 0.7,    // Hand detection confidence (0-1)
}

// Domain Expansion settings
DOMAIN_EXPANSION: {
    blackScreenDuration: 60,    // Duration of black screen in frames
    fadeInDuration: 30,         // Fade in time
    fadeOutDuration: 30,        // Fade out time
    soundVolume: 0.7,           // Sound volume (0-1)
}
```

---

## Audio Setup

See `AUDIO_SETUP.md` for instructions on adding the domain expansion sound effect.

---

Enjoy your Gojo Satoru experience! 🌌✨
