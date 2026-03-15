# ✅ Setup Checklist

Use this checklist to verify everything is set up correctly.

## 🔧 Installation & Setup

- [ ] Cloned/downloaded the GOJO project
- [ ] Ran `npm install` (if dependencies needed)
- [ ] Have Node.js installed (check: `node --version`)
- [ ] Have npm installed (check: `npm --version`)

## 🚀 Running the Project

- [ ] Started the server with `npm start` or `npx http-server .`
- [ ] Open browser at `http://localhost:8000` (or shown port)
- [ ] Page loads without errors
- [ ] Camera permission prompt appears
- [ ] Clicked "Allow" for camera access
- [ ] Camera feed appears (mirrored)
- [ ] "CURSED ENERGY DETECTED" text visible

## 🎮 Testing Gestures

### Basic Gestures (Already Existed)
- [ ] Extend LEFT index finger → Red ball appears ✅
- [ ] Extend RIGHT index finger → Blue ball appears ✅
- [ ] Move fingers around → Balls follow them
- [ ] Extend both index fingers close together → Fusion animation triggers

### New Domain Expansion Gesture
- [ ] Close LEFT hand into fist
- [ ] Close RIGHT hand into fist at the same time
- [ ] Both fists closed simultaneously → Text changes to "DOMAIN EXPANSION ACTIVATED"
- [ ] Screen starts fading to BLACK
- [ ] Screen goes completely black
- [ ] After 2 seconds, screen fades back to normal
- [ ] All balls hidden during effect
- [ ] Can repeat gesture multiple times

### 3-Finger Throw (Already Existed)
- [ ] Extend INDEX + RING + PINKY (keep MIDDLE folded)
- [ ] Hold for 1 second (watch ball grow)
- [ ] Release gesture → Ball launches toward camera
- [ ] Ball grows bigger as it flies
- [ ] Ball eventually disappears

### Void Domain (Already Existed)
- [ ] Extend INDEX + MIDDLE fingers
- [ ] Cross them together ✖️
- [ ] Screen darkens
- [ ] Warp effect visible (white/purple streaks)

## 🔊 Audio Setup (Optional)

- [ ] Have an audio file ready (MP3 or WAV format)
- [ ] Named `domain-expansion.mp3` or `domain-expansion.wav`
- [ ] Placed in root folder (same as `index.html`)
- [ ] Added audio source to `index.html`:
  ```html
  <source src="domain-expansion.mp3" type="audio/mpeg">
  ```

### Test Audio
- [ ] Close both hands (trigger domain expansion)
- [ ] Sound plays during black screen effect
- [ ] Volume level is comfortable (adjust in config.js if needed)

## 📚 Documentation

- [ ] Read `QUICK_START.md`
- [ ] Read `CONTROLS.md`
- [ ] Read `GESTURE_GUIDE.md` for hand positions
- [ ] Read `AUDIO_SETUP.md` for sound instructions
- [ ] Read `IMPLEMENTATION_SUMMARY.md` for technical details

## 🔍 Debugging

- [ ] Hand skeleton visible on screen (should see hand outlines)
- [ ] Fingers clearly extending/folding in skeleton
- [ ] No JavaScript errors in browser console (F12 → Console)
- [ ] All techniques load without warnings

## ⚙️ Configuration (Optional)

- [ ] Opened `config.js`
- [ ] Located `DOMAIN_EXPANSION` section
- [ ] Adjusted settings if desired:
  - [ ] `blackScreenDuration` - Length of black screen
  - [ ] `soundVolume` - Sound volume (0.0 to 1.0)
  - [ ] `fadeInDuration` - Fade in speed
  - [ ] `fadeOutDuration` - Fade out speed

## 🎯 Advanced Features (Optional)

- [ ] Try fusion: Bring left + right index fingers very close together
- [ ] Fusion animation plays (binary star orbit pattern)
- [ ] Collision happens (explosion effect)
- [ ] Purple (merged) technique appear
- [ ] Try throwing purple energy with 3-finger gesture
- [ ] Void domain cancels all other effects
- [ ] Domain expansion cancels everything and plays sound

## 📊 Final Verification

- [ ] All 5 main techniques trigger correctly:
  - [ ] RED (left index extended)
  - [ ] BLUE (right index extended)
  - [ ] VOID (crossed fingers)
  - [ ] 3-FINGER THROW (charged & released)
  - [ ] DOMAIN EXPANSION (both hands closed) ← NEW!

- [ ] Screen activities work:
  - [ ] Bloom effect increases/decreases
  - [ ] Screen shake on techniques
  - [ ] Black screen fade effect works
  - [ ] UI text updates correctly

- [ ] No crashes or lag with:
  - [ ] Single gestures
  - [ ] Rapid gesture changes
  - [ ] Holding gestures for long periods
  - [ ] Multiple gesture combinations

## 🏁 Ready to Use!

If all checkboxes are ticked, you're all set! 

### Quick Summary of New Feature:
- **Gesture**: Close both hands completely (tight fists)
- **Effect**: Screen fades black, sound plays, fades back
- **Duration**: About 2-3 seconds total
- **Sound**: Required audio file in root folder

---

## 🆘 Troubleshooting Checklist

If something isn't working:

- [ ] **Gesture not detected?**
  - Check hand skeleton (enable DEBUG in config.js)
  - Make sure you're folding fingers FULLY
  - Hold gesture for full 1 second
  - Ensure good lighting
  - Keep hands closer to camera (30-50cm)

- [ ] **No camera feed?**
  - Make sure you clicked "Allow" for camera permission
  - Check browser settings for camera access
  - Try a different browser
  - Make sure no other apps are using camera

- [ ] **No sound?**
  - Check audio file is in root folder
  - Verify filename matches in HTML (`<source src="...">`)
  - Check browser volume isn't muted
  - Try sound in a different browser tab first

- [ ] **Performance issues?**
  - Reduce particle count in config.js (`BALL_COUNT`)
  - Disable hand skeleton debug overlay
  - Close other browser tabs
  - Restart the app

- [ ] **UI text wrong?**
  - Clear browser cache (Ctrl+Shift+Delete)
  - Reload page (Ctrl+R or Cmd+R)
  - Check browser console for errors (F12)

---

**Need more help?**
- See detailed guides: QUICK_START.md, CONTROLS.md, GESTURE_GUIDE.md
- Check hand skeleton visualization (enable in config.js)
- Review browser console for error messages

Good luck! 🌟✨
