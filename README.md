# WWII Radio Game 📻

A single-page HTML game where a **WWII-era radio talks to you** with mission briefings, feedback, and atmospheric static effects!

## Features

- **Voice transmission**: The radio speaks to you using your browser's built-in text-to-speech
- **Static noise**: Authentic WWII radio crackle (audio + visual)
- **Simple gameplay**: Collect supply crates, avoid enemy planes
- **Retro styling**: Looks like an old wooden radio console
- **Zero dependencies**: Just HTML, CSS, and vanilla JavaScript

## How to Play

1. Open `wwii-radio-game.html` in any modern browser (Chrome, Firefox, Edge, Safari)
2. Click **START TRANSMISSION** 
3. Use **← → arrow keys** to move your tank
4. Collect green supply crates (+10 points)
5. Avoid red enemy planes (-5 points)

## How It Works

### The Radio Voice (Web Speech API)
```javascript
const utterance = new SpeechSynthesisUtterance("Hello soldier!");
utterance.rate = 1.1;    // Slightly faster for urgency
utterance.pitch = 0.95;  // Slightly deeper voice
speechSynthesis.speak(utterance);
```

### The Static Noise (Web Audio API)
The game generates random audio noise and plays it through the browser's audio context, creating that authentic crackle effect without needing any external sound files!

## Customization Ideas

Want to make this your own? Here are some ideas:

| What | How | Difficulty |
|------|-----|------------|
| Change messages | Edit the `speakRadio()` calls in JavaScript | Easy |
| Add more voices | Use different voice names from `synth.getVoices()` | Medium |
| Change colors | Modify CSS variables near the top of `<style>` | Easy |
| Different game mechanics | Adjust spawn rates, speeds, or collision detection | Harder |

## Technical Details

- **Canvas**: 600×400 pixels for the game screen
- **Frame rate**: ~60 FPS (using `requestAnimationFrame`)
- **Audio context**: Web Audio API for dynamic noise generation
- **No images needed**: Everything drawn with code!

## Browser Support

Works in: Chrome, Firefox, Edge, Safari (any modern version)

*Note: First click on the page is needed to unlock audio context.*

---

**Created with love for father-son coding adventures!** 🎮
