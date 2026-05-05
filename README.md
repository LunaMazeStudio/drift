# DRIFT — Sequential Logic Puzzle

> *Tap. Think. Clear. A premium puzzle experience with 200 handcrafted levels.*

**DRIFT** is a minimalist logic puzzle game where you launch pieces across the board — clear them all without collision. Think ahead. Find the right sequence. Achieve the perfect clear.

[![Platform](https://img.shields.io/badge/Platform-Android-green?style=flat-square&logo=android)](https://play.google.com)
[![Engine](https://img.shields.io/badge/Engine-Godot%204.6-blue?style=flat-square&logo=godotengine)](https://godotengine.org)
[![Privacy](https://img.shields.io/badge/Privacy-Zero%20Data-orange?style=flat-square&logo=shield)]()
[![Ads](https://img.shields.io/badge/Ads-None-brightgreen?style=flat-square)]()

---

## 🎮 Gameplay

Tap a piece to launch it along its directional path. If it hits another piece — crash. Clear all pieces to complete the level. Fewer moves = more stars.

Simple to learn. Deep to master.

---

## ✨ Features

### 🎯 200 Handcrafted Levels
5 difficulty tiers from Beginner to Master, each introducing new patterns and challenges. Every level is solvable — no random generation. Every puzzle is meticulously designed.

| Tier | Levels | Difficulty |
|---|---|---|
| Beginner | 1–15 | Learn the mechanics |
| Easy | 16–40 | Build intuition |
| Medium | 41–80 | Multi-step thinking |
| Hard | 81–140 | Complex sequences |
| Master | 141–200 | Expert-level puzzles |

### 🏆 Three Game Modes

- **Campaign** — 200 levels of increasing difficulty with 3-star rating system
- **Sprint** — Clear as many levels as possible in 60 seconds
- **Precision** — One life, no mistakes. How deep can you go?

### 🧠 Psychology Engine

A custom behavioral engine implementing 6 psychological theories to create an adaptive, engaging experience:

| Theory | Effect |
|---|---|
| Yerkes-Dodson | Optimal challenge calibration |
| Zeigarnik Effect | Near-completion motivation |
| Prospect Theory | Loss aversion framing |
| Endowment Effect | Investment tracking |
| Variable Ratio Reinforcement | Unpredictable reward timing |
| Fogg B=MAP | Motivation × Ability × Prompt |

### ✨ Premium Visual Design

- Dark, minimalist UI with spring physics animations
- Custom GLSL shaders (mesh gradients, glassmorphism, glow effects)
- Haptic feedback on every interaction
- Smooth chromatic aberration and energy effects
- Zen quotes tailored to player state

### 🏅 Achievements
10 unique milestones tracking mastery across all game modes.

### 💡 Smart Hints
Stuck? Use a hint to highlight the safe piece. Limited supply — use them wisely.

---

## 🏗️ Architecture

### Tech Stack

| Component | Technology |
|---|---|
| **Engine** | Godot Engine 4.6 (Mobile renderer) |
| **Language** | GDScript |
| **Shaders** | Custom GLSL fragment shaders |
| **Physics** | Custom spring physics system |
| **Storage** | Local ConfigFile (zero network) |

### Core Systems

| Script | Purpose |
|---|---|
| `Game.gd` | Main game controller — UI, overlays, game loop |
| `Board.gd` | Puzzle board — piece placement, collision detection |
| `Piece.gd` | Individual piece — drawing, animation, state machine |
| `LevelGenerator.gd` | Procedural level generation (200 levels × 5 tiers) |
| `PsychEngine.gd` | Multi-theory behavioral engine |
| `SaveManager.gd` | Persistent local save system |
| `Choreographer.gd` | Spring-based animation choreography |
| `SpringPhysics.gd` | Natural UI motion physics |
| `FontLoader.gd` | Runtime font loading with weight variants |

### Shader Pipeline

| Shader | Effect |
|---|---|
| `bg_mesh_gradient.gdshader` | Dynamic background gradients |
| `glass_panel.gdshader` | Glassmorphism UI panels |
| `chromatic_aberration.gdshader` | Screen distortion effects |
| `glow_pulse.gdshader` | Pulsing glow animations |
| `piece_energy.gdshader` | Piece energy visualization |

### Scene Structure

```
Game.tscn (Single scene)
├── CanvasLayer (splash, z=20)
├── CanvasLayer (menu, z=15)
├── CanvasLayer (overlay, z=10)
├── CanvasLayer (HUD, z=5)
└── CanvasLayer (board, z=1)
```

All UI is built programmatically — no scene files for menus.

---

## 🔒 Privacy

DRIFT collects **zero data**. Everything is stored locally on your device.

- ❌ No internet connection required
- ❌ No analytics or tracking
- ❌ No ads
- ❌ No accounts
- ❌ No data leaves your device

See [PRIVACY_POLICY.md](./PRIVACY_POLICY.md) for the complete policy.

---

## 📄 License

All rights reserved © 2026 Luna Maze.

---

**Luna Maze** · [lunamaze.dev@gmail.com](mailto:lunamaze.dev@gmail.com)
