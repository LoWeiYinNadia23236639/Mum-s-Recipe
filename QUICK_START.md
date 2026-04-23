# 🥢 Chopstick Memories - Quick Start Guide

## 🚀 Getting Started (5 minutes)

### 1. Open the Game
```bash
cd chopstick-memories

# Option A: Direct open (may have CORS issues)
open index.html

# Option B: Local server (recommended)
python -m http.server 8000
# Then visit: http://localhost:8000
```

### 2. Project Structure Overview
```
chopstick-memories/
├── index.html          ← Open this file
├── css/style.css       ← Visual styles
├── js/                 ← Game code
│   ├── sketch.js       ← Main game loop
│   ├── config.js       ← Settings & constants
│   ├── scenes/         ← 5 game scenes
│   └── ...             ← Other systems
└── README.md           ← Full documentation
```

### 3. Current Status

✅ **Complete:**
- Full game code structure
- All 5 scenes implemented
- State management system
- Audio management
- UI components
- Transitions
- Responsive design

⏳ **Needs Assets:**
- Hand-drawn illustrations (see Art Guide below)
- Audio recordings (voice, ambience, SFX)

---

## 🎨 Asset Creation Guide

### Visual Assets Needed

#### Backgrounds (5 scenes)
1. **Fridge scene** - Kitchen wall, fridge with magnets
2. **Market scene** - Wet market street with stalls
3. **Kitchen scene** - Home kitchen with tiles
4. **Dining scene** - Dining room with evening light
5. **Scrapbook scene** - Paper texture background

**Style:** Child's crayon drawing, wobbly lines, bright colors

#### Characters
- **Mum's hand** - Holding child's hand (bottom of screen)
- **Mum's face** - Smiling, warm, seen at dining table
- **Vendors** - Simple representations at each stall

#### Food Items (SVG/PNG with transparent BG)
| Item | Description |
|------|-------------|
| 🐟 Golden Pompano | Whole fish, golden color |
| 🧈 Tofu Block | White, rectangular |
| 🥬 Spring Onion | Green and white |
| 🥩 Pork | Pinkish meat cuts |
| 梅菜 Preserved Greens | Dark green packet |

### Audio Assets Needed

#### Voice Lines (Cantonese, warm tone)
- `mum_voice_1.mp3`: "記得食飯呀..." (1-2 sec)
- `mum_humming.mp3`: Gentle humming loop (5-10 sec)
- `vendor_seafood.mp3`: "新鮮金鯧魚！"
- `vendor_tofu.mp3`: "豆腐新鮮做㗎..."
- And 6+ more...

#### Sound Effects
- `door_squeak.mp3` - Fridge door opening
- `transition_chime.mp3` - Magical memory transition
- `sizzle.mp3` - Frying sound
- `steam_hiss.mp3` - Steamer releasing steam
- `placement_chime.mp3` - Satisfying dish placement
- And 5+ more...

#### Ambience Loops
- `fridge_hum.mp3` - Gentle refrigerator (loop)
- `market_chatter.mp3` - Distant market sounds (loop)
- `kitchen_sounds.mp3` - Cooking ambience (loop)
- `eating_ambience.mp3` - Gentle eating sounds (loop)

---

## 🔧 Customization

### Change Colors
Edit `js/config.js`:
```javascript
COLORS: {
  bg: '#FFF8E7',      // Background color
  line: '#2C3333',    // Line art color
  yellow: '#FFD93D',  // Accent color
  // ... more colors
}
```

### Change Text
Edit `js/config.js` - TEXT section:
```javascript
TEXT: {
  FRIDGE_NOTE: 'Your custom note here...',
  // ... more text
}
```

### Adjust Timing
Edit `js/config.js`:
```javascript
TRANSITION_DURATION: 1500,  // Scene transition time (ms)
HEART_PARTICLE_COUNT: 20,   // Number of floating hearts
```

---

## 📱 Testing Checklist

- [ ] Open in Chrome (desktop)
- [ ] Open in Safari (desktop)
- [ ] Open in Firefox (desktop)
- [ ] Test on mobile (iOS Safari)
- [ ] Test on mobile (Android Chrome)
- [ ] Check touch interactions
- [ ] Check all 5 scenes load
- [ ] Verify restart button works
- [ ] Test memory saving (Scene 4)

---

## 🐛 Common Issues

### "Audio won't play"
- Browsers block autoplay. Click anywhere first.
- Check browser console for CORS errors.
- Use local server instead of file:// protocol.

### "Fonts not loading"
- Check internet connection (Google Fonts loaded from CDN).
- Fallback fonts are defined in CSS.

### "Layout broken on mobile"
- Make sure viewport meta tag is present in HTML.
- Test at different screen sizes.

---

## 🎯 Next Steps

### To Complete the Game:

1. **Create Visual Assets** (Est. 2-3 days)
   - Draw backgrounds in Procreate/Photoshop
   - Create food item illustrations
   - Design UI elements

2. **Record Audio** (Est. 1 day)
   - Record voice lines with family member
   - Source ambient sounds
   - Create/edit SFX

3. **Add Assets to Game** (Est. 1 day)
   - Place files in `assets/` folders
   - Register in `js/asset-loader.js`
   - Test all audio plays correctly

4. **Polish** (Est. 1 day)
   - Fine-tune animations
   - Balance audio levels
   - Add more particle effects

---

## 💡 Tips

### For Artists:
- Use thick black outlines (3-4px)
- Colors should slightly overflow lines
- Add white highlights for "shine"
- Include imperfections (smudges, uneven fills)
- Save as PNG with transparency

### For Audio:
- Record in quiet environment
- Use phone voice memos if needed
- Export as MP3 (128kbps is fine)
- Keep voice lines short (1-3 seconds)

### For Testing:
- Use browser DevTools device emulator
- Test on actual mobile devices
- Check performance with many particles

---

## 📚 Resources

- **Full Documentation**: See `README.md`
- **Development Plan**: See `../DEVELOPMENT_PLAN.md`
- **p5.js Reference**: https://p5js.org/reference/
- **p5.js Sound**: https://p5js.org/reference/#/libraries/p5.sound

---

## 🆘 Need Help?

1. Check browser console for error messages
2. Verify file paths are correct
3. Ensure p5.js CDN is accessible
4. Try clearing browser cache

---

**Ready to create something beautiful! 🥢❤️**
