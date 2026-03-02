<p align="center">
  <img src="https://static.wixstatic.com/media/68ad1b_96c952149d584505bdfc30a3cbf36795~mv2.jpg" alt="CoupleFlow" width="80" height="80" style="border-radius: 16px;">
</p>

<h1 align="center">💕 CoupleFlow — 30-Day Couple's Workout Plan</h1>

<p align="center">
  <strong>Get fit together. Stay together. A fun, animated 30-day home workout app built for couples.</strong>
</p>

<p align="center">
  <a href="https://prajitdatta.github.io/">🏋️ Start Working Out</a> · 
  <a href="#features">✨ Features</a> · 
  <a href="#how-it-works">📖 How It Works</a> · 
  <a href="#tech-stack">🛠 Tech</a> · 
  <a href="https://github.com/prajitdatta">👤 Author</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-FF6B6B?style=flat-square" alt="Version">
  <img src="https://img.shields.io/badge/license-MIT-4ECDC4?style=flat-square" alt="License">
  <img src="https://img.shields.io/badge/days-30-FFE66D?style=flat-square" alt="30 Days">
  <img src="https://img.shields.io/badge/no_install-required-34D399?style=flat-square" alt="No Install">
  <img src="https://img.shields.io/badge/made%20with-💕-F472B6?style=flat-square" alt="Made with love">
</p>

---

## 💡 What is CoupleFlow?

**CoupleFlow** is a mobile-first, browser-based 30-day couple's home workout app. No downloads, no subscriptions, no equipment — just open the link on your phones and start working out together.

The plan starts easy and ramps up gradually over 4 weeks. Each workout includes animated stick-figure demos showing both partners, built-in countdown timers, rest breaks with fun tips, and motivational celebrations when you finish.

Built for couples who want to stay active, have fun, and build healthy habits — together.

---

## <a name="features"></a>✨ Features

| Feature | Description |
|---------|-------------|
| 📅 **30-Day Progressive Plan** | 4 weeks that ramp from easy to challenging — no fitness experience needed |
| 💑 **Couple-Specific Exercises** | Sync squats, high-five jumping jacks, plank stare contests, and more |
| 🎬 **Animated Exercise Demos** | Dual stick-figure animations showing both partners in real-time |
| ⏱️ **Built-in Timers** | Auto-countdown for timed exercises with pause/resume |
| 😌 **Smart Rest Periods** | Timed rest breaks with hydration reminders and fun partner tips |
| 📊 **Progress Tracking** | Calendar view, streak counter, total workout time, completion stats |
| 🎉 **Win Celebrations** | Confetti and motivational quotes when you complete a workout |
| 📱 **Mobile-First Design** | Designed for phones — open the link and start sweating |
| 🌈 **Fun & Playful UI** | Warm colors, bouncy animations, emojis, and good vibes |
| 🚀 **Zero Dependencies** | Single HTML file — no build tools, no frameworks, no installs |
| 💾 **Auto-Save Progress** | Your progress persists between sessions |
| ⌨️ **Works Offline** | Once loaded, works without internet |

---

## <a name="how-it-works"></a>📖 How It Works

### The 30-Day Plan Structure

| Week | Theme | Difficulty | Days |
|------|-------|-----------|------|
| **Week 1** 🌱 | Foundation | Easy | Days 1–7 |
| **Week 2** 💪 | Building | Medium | Days 8–14 |
| **Week 3** 🔥 | Pushing | Medium-Hard | Days 15–21 |
| **Week 4** 🏆 | Peak + Finale | Hard | Days 22–30 |

Each week includes a mix of full body, lower body, core, upper body, cardio, and recovery days — plus a special partner challenge day.

### Workout Flow

1. **Open the app** on both phones
2. **Tap a day** from the calendar
3. **Follow along** — animated demos show both partners what to do
4. **Timer auto-counts** for timed exercises; tap "Done" for rep-based ones
5. **Rest between exercises** — fun partner tips appear during breaks
6. **Celebrate** when you finish the workout together! 🎉

### Exercise Types

The app includes a variety of exercise types that alternate between partner moves and solo moves:

**🏠 No Equipment Needed** — Every exercise uses only bodyweight. Exercises include squats, push-ups, planks, lunges, jumping jacks, burpees, mountain climbers, crunches, wall sits, high knees, and stretches.

**💑 Couple Moves** — Special partner exercises like sync squats (hold hands while squatting), high-five jumping jacks, plank stare contests, mirror moves, back-to-back wall sits, and celebration dances.

---

## 🎯 Who Is This For?

- Couples who want to build a workout habit together
- People who find solo workouts boring
- Beginners looking for a structured, gradual plan
- Anyone who wants a fun, free, no-excuses fitness app
- Long-distance couples who want to do the same workout simultaneously

---

## 🚀 Getting Started

### Play Online (Recommended)

👉 **[https://prajitdatta.github.io/](https://prajitdatta.github.io/)**

Just open the link on your phone browser. Bookmark it for easy access!

### Run Locally

```bash
git clone https://github.com/prajitdatta/coupleflow.git
cd coupleflow
open index.html
# or
python -m http.server 8000
```

### Add to Home Screen (iOS/Android)

For the best experience, add CoupleFlow to your home screen:

**iOS**: Open in Safari → Tap Share → "Add to Home Screen"
**Android**: Open in Chrome → Tap ⋮ menu → "Add to Home Screen"

---

## 📁 Project Structure

```
coupleflow/
├── index.html          # Complete app (single-file PWA)
├── README.md           # This file
└── LICENSE             # MIT License
```

The entire app lives in one `index.html` file. This is intentional for maximum portability — share the file, host it anywhere, or just open it locally.

---

## <a name="tech-stack"></a>🛠 Tech Stack

- **HTML5** — Semantic, accessible markup
- **CSS3** — Custom properties, flexbox, grid, keyframe animations
- **Vanilla JavaScript** — ES6+ with zero framework overhead
- **SVG** — Procedural stick-figure animation engine
- **Google Fonts** — Baloo 2 + Quicksand typeface pairing
- **localStorage** — Client-side progress persistence

---

## 🎨 Design Philosophy

CoupleFlow follows a **fun and playful** design language:

- Warm coral, teal, and sunshine yellow color palette
- Rounded, bubbly typography with Baloo 2
- Animated blob backgrounds and bouncy micro-interactions
- Emoji-rich interface that feels friendly, not clinical
- Mobile-first layout optimized for one-handed phone use

---

## 🏋️ Exercise Animation Engine

CoupleFlow includes a custom SVG stick-figure animation engine that renders real-time exercise demonstrations. Features include dual-figure rendering for couple moves, smooth sinusoidal motion cycles, 12 distinct animation types for different exercises, and 60fps requestAnimationFrame rendering.

---

## 🤝 Contributing

Contributions are welcome! Ideas for improvement:

- Add sound effects / audio cues
- Add more exercise variations
- Implement a PWA service worker for full offline support
- Add partner vs partner score tracking
- Create themed workout plans (yoga, dance, HIIT)

To contribute:

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/cool-feature`)
3. Commit your changes
4. Push and open a Pull Request

---

## 📄 License

MIT License. See [LICENSE](LICENSE) for details.

---

## 👤 Author

**Prajit Datta**

- 🌐 Website: [prajitdatta.github.io](https://prajitdatta.github.io/)
- 🐙 GitHub: [@prajitdatta](https://github.com/prajitdatta)

---

<p align="center">
  Built with 💕 and 💪 by <a href="https://github.com/prajitdatta">Prajit Datta</a>
</p>

<p align="center">
  <em>The couple that sweats together, stays together.</em> 💕
</p>
