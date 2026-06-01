# ⚡ Aura Clash: Shonen Showdown

[![Node.js](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen)](https://nodejs.org/)
[![Socket.io](https://img.shields.io/badge/socket.io-4.7.2-blue)](https://socket.io/)
[![License](https://img.shields.io/badge/license-MIT-yellow)](LICENSE)

> A real-time multiplayer arena fighter built with Node.js, Socket.IO, and HTML5 Canvas. Features 8 unique characters, 4 abilities each, offline AI bot mode, and shonen-style combat with screen shake, particle effects, and freeze frames.

![Gameplay Preview](docs/preview.png)

## 🎮 Features

- **Multiplayer Modes**: 1v1 Duel, 2v2 Teams, Free-For-All (up to 8 players)
- **8 Playable Characters**: Each with unique stats, abilities (Q/W/E/R), and playstyles
- **Shonen Movement**: Flash Step dashes, momentum-based physics, knockback
- **Offline Mode**: Battle AI bots with 3 difficulty levels (Easy / Medium / Hard)
- **Visual Effects**: Particle auras, screen shake, freeze frames, dash trails
- **Server-Authoritative**: All hit detection, damage, and collision computed server-side

## 🚀 Quick Start

### Prerequisites
- [Node.js](https://nodejs.org/) >= 18.0.0
- npm or pnpm

### Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/aura-clash.git
cd aura-clash

# Install dependencies
npm install

# Start development (server + client)
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Production Build

```bash
# Build client
npm run build

# Start production server
npm start
```

## 🕹️ Controls

| Key | Action |
|-----|--------|
| `WASD` / `Arrows` | Move |
| `Shift` / `Space` | Flash Step (Dash) |
| `Q` | Ability 1 |
| `W` | Ability 2 |
| `E` | Ability 3 |
| `R` | Ultimate |
| `Mouse` | Aim direction |

## 🏗️ Architecture

```
┌─────────────┐      WebSocket       ┌─────────────┐
│   Client    │ ◄──────────────────► │   Server    │
│  (Canvas)   │   60Hz State Sync    │  (Node.js)  │
└─────────────┘                      └─────────────┘
       │                                    │
       ▼                                    ▼
  Input Sampling                    Physics Engine
  Particle System                   Collision Detection
  Lerp Interpolation                Ability Execution
  Screen Effects                    AI Bot Controller
```

## 📁 Project Structure

```
├── client/              # Vite + Tailwind frontend
│   ├── src/
│   │   ├── game/        # Renderer, Input, Particles
│   │   └── ui/          # Lobby, HUD
│   └── index.html
├── server/              # Express + Socket.IO backend
│   └── src/game/        # Room, Engine, Collision, Bots
├── docs/                # Screenshots, design docs
└── .github/workflows/   # CI/CD
```

## 🧪 Testing

```bash
npm test
```

## 🌐 Deployment

### Railway / Render / Heroku
1. Connect your GitHub repo
2. Set build command: `npm install && npm run build`
3. Set start command: `npm start`
4. Add environment variables from `.env.example`

### Self-Hosted
```bash
docker build -t aura-clash .
docker run -p 3000:3000 aura-clash
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing`)
5. Open a Pull Request

## 📜 License

[MIT](LICENSE) © YOUR_NAME

---

Built with ⚡ for competitive arena combat.
