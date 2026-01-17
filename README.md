# Snake Game - Assembly Language

A classic Snake game implemented in x86 assembly language for DOS environment.

## 📝 Project Overview

This is a COAL (Computer Organization and Assembly Language) course project that demonstrates low-level programming concepts including:
- Direct video memory manipulation
- BIOS interrupt handling
- Keyboard input processing
- Collision detection algorithms
- Random number generation using system time

## 👥 Authors

- **Muneeb Arif** - 22F-3881
- **Abdullah Farooq** - 21F-3421

## 🎮 Game Features

- **Snake Movement**: Control the snake using arrow keys (↑ ↓ ← →)
- **Food Collection**: Eat randomly appearing food (♥) to grow longer
- **Score Tracking**: Real-time score display as you collect food
- **Obstacles**: Random hurdles ($) appear that end the game on collision
- **Collision Detection**: 
  - Border collision
  - Self collision (snake hitting itself)
  - Hurdle collision
  - Food collision
- **Game Over Screen**: Displays final score when game ends

## 🎯 How to Play

1. **Start**: Press any key at the welcome screen
2. **Controls**:
   - **Right Arrow** → Move right
   - **Left Arrow** → Move left
   - **Down Arrow** → Move down
   - **Up Arrow** → Move up
   - **ESC** → Exit game
3. **Objective**: Collect as much food as possible without hitting borders, obstacles, or yourself
4. Each food collected increases your score and snake length

## 🛠️ Technical Details

- **Language**: x86 Assembly (NASM/MASM syntax)
- **Environment**: DOS/DOSBox
- **Video Mode**: Text mode with direct video memory access (0xb800)
- **Interrupts Used**:
  - INT 1AH - System time for random number generation
  - INT 16H - Keyboard input
  - INT 21H - DOS services

## 📸 Screenshots

![Snake Game Screenshot](Project%20Screenshots.png)

## 🚀 How to Run

### Prerequisites
- DOSBox or any x86 DOS emulator
- NASM or MASM assembler

### Steps
1. Assemble the code:
   ```bash
   nasm final.asm -o final.com
   ```
2. Run in DOSBox:
   ```bash
   final.com
   ```

## 📚 Key Components

### Main Functions
- `printsnake` - Renders the snake on screen
- `moveUp/Down/Left/Right` - Handle snake movement in all directions
- `food_collsion` - Detects and handles food collection
- `border_collision` - Checks for boundary collisions
- `hurdle_collision` - Checks for obstacle collisions
- `printApple` - Places food at random positions
- `print_hurdle` - Generates random obstacles
- `inc_size` - Increases snake length when food is eaten

### Data Structures
- Snake represented as array of asterisks (*)
- Position tracking using video memory offsets
- Dynamic snake length management

## 🎓 Learning Outcomes

This project demonstrates:
- Low-level memory management
- Hardware interaction through BIOS
- Real-time input handling
- Game loop implementation in assembly
- Efficient collision detection algorithms

## 📄 License

Educational project for COAL coursework.

---

**Course**: Computer Organization and Assembly Language  
**Semester**: 3rd  
**Year**: 2024-2025
