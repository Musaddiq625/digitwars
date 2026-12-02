# DigitWars IO

A strategic number-absorption arcade game inspired by [Agar.io](https://agar.io) — built with **Flutter web** and custom GLSL fragment shaders. You are a digit: absorb smaller numbers to grow, dodge the larger ones hunting you.

## 🎮 [Play DigitWars in your browser](https://musaddiq625.github.io/digitwars) — no install, runs on web and mobile browser

## 👾 Gameplay

https://github.com/user-attachments/assets/b62abf5c-f1f3-48ff-85da-0182d2cd9c83

## 👀 Features

- 4 challenging modes: Easy (30 enemies), Medium (50), Hard (70), Extreme
- Dynamic color transitions and gradient effects
- Theme selector in game settings — 5 visually distinct themes:
    🌌 Cosmic Nebula · 🌊 Deep Ocean · 🌅 Sunset Paradise · 🎇 Northern Lights · 🏜️ Desert Dusk
- Dynamic power progression system
- Lives system with invincibility frames (1.5s)
- Real-time mini-map for tactical awareness
- Local highscore history — progress persists across sessions
- Hypnotic animated background driven by custom shaders

## ⚙️ Technical highlights

- **Custom GLSL fragment shaders** (`shaders/cloudy.frag`) render the game's animated atmosphere — loaded and managed through a dedicated shader utility layer, no game engine involved
- **Cross-platform save abstraction** (`lib/src/cookies_db`) — one interface, two implementations: real browser cookies on web, `shared_preferences` on mobile
- **Polymorphic game-item pipeline** — player, enemies and pickups share one update/render model
- Hand-rolled game loop and collision logic in pure Dart — no Flame, no engine

## 🕹️ How to play

1. Click and drag to move your core
2. Absorb numbers smaller than your current level
3. Avoid larger numbers that can damage you
4. You have 3 lives — brief invincibility after each hit
5. Survive until time runs out

## 💻 Runs on

- 🌐 Web
- 📱 Mobile app
- 📲 Mobile browser
- 🖥️ macOS desktop

## 🚀 Run locally

```bash
flutter pub get
flutter run -d chrome
```

---

Made with ❤️ by [Musaddiq625](https://github.com/musaddiq625)
