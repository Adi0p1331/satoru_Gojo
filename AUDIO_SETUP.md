# Domain Expansion Audio Setup

## Adding the Domain Expansion Sound

The domain expansion effect requires an audio file. Here's how to set it up:

### Option 1: Add Your Own Audio File (Recommended)

1. **Get an audio file** (MP3 or WAV format)
   - Any "domain expansion" or "power surge" sound from Jujutsu Kaisen
   - Or create your own sound effect
   - File size: Keep it under 1MB for fast loading

2. **Place the file in the project**
   - Save it as `domain-expansion.mp3` or `domain-expansion.wav` in the root folder (same location as `index.html`)

3. **Update the audio element in `index.html`**
   ```html
   <audio id="domain-expansion-sound" preload="auto">
       <source src="domain-expansion.mp3" type="audio/mpeg">
       <!-- or use domain-expansion.wav -->
   </audio>
   ```

### Option 2: Use an Online Audio File

You can link to an external audio file:

```html
<audio id="domain-expansion-sound" preload="auto">
    <source src="https://example.com/domain-expansion.mp3" type="audio/mpeg">
</audio>
```

### Option 3: Generate a Sound Programmatically

If you want to generate sound using Web Audio API, you can replace the audio element approach with JavaScript. Let me know if you'd like this option.

---

## Testing

1. Close both hands (make closed fists with both hands)
2. You should hear the domain expansion sound
3. The screen will flash black and return to normal

## Volume Control

To adjust the sound volume, edit `config.js`:
```javascript
DOMAIN_EXPANSION: {
    soundVolume: 0.7,  // Change 0.7 to any value between 0 and 1
}
```

- `0.0` = Silent
- `0.5` = 50% volume
- `1.0` = 100% volume (maximum)

---

## Recommended Sounds

Here are some sound files you might want to use:
- Domain Expansion activation sounds from anime
- Power-up sound effects
- Supernatural whoosh/impact sounds

Search for "jujutsu kaisen domain expansion sound effect" on YouTube or sound effect websites.
