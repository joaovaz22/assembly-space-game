# Assembly Space Game (PEPE Simulator)

This project is a **space shooter game implemented entirely in Assembly**, developed in the first year of my Computer Science degree at IST (Instituto Superior Técnico).  

It was designed for the **PEPE simulator** (*Plataforma de Ensino de Processadores Elementares*), a custom educational CPU + I/O simulator used at IST for teaching low-level programming and computer architecture.

---

## 🎮 Features
- Spaceship movement (left/right)  
- Missile firing with collision detection  
- Enemies and asteroids with varying trajectories  
- Energy bar displayed on memory-mapped display  
- Game over and restart mechanics  
- Sound effects for missile, collisions, asteroid mining, and game over  

---

## 🛠️ Technical Highlights
- Written in Assembly for a simulated CPU.  
- Uses **memory-mapped I/O** for:
  - Video memory  
  - Keyboard input  
  - Sound system  
  - Display registers  
- Implements **interrupt handling** for events like:
  - UFO movement  
  - Missile animation  
  - Energy depletion  
- Demonstrates **low-level game logic**: sprite drawing, collision detection, score/energy updates.  

---

## 🚀 How it was run
This game was executed in the **PEPE simulator**, which provided:
- A simulated CPU
- I/O devices (keyboard, screen, sound)
- Tools for assembling and running Assembly code

⚠️ **Note**: The project cannot run directly on a normal PC — it requires the PEPE environment.  

---

## 📚 Context
This was a **first-year project** in the Assembly & Computer Architecture course at IST.  
It built strong foundations in:
- Low-level programming
- Interrupt-driven programming
- Hardware/software co-design

---
