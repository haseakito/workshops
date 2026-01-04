# **Tetris**

A hands-on JavaScript workshop where you build the classic Tetris game from scratch, learning fundamental game development concepts and canvas programming.

## **Overview**

Tetris is one of the most iconic puzzle games ever created. In this workshop, you'll build a fully functional Tetris game featuring falling tetrominoes, collision detection, line clearing, scoring, and progressive difficulty levels.

This workshop teaches essential web game development concepts through progressive lessons, starting from basic canvas setup and grid rendering to implementing complex game mechanics like piece rotation, collision detection, and score management.

## **Difficulty**

**Beginner to Intermediate** - Suitable for developers with basic JavaScript knowledge

### **Prerequisites**
- Basic understanding of **JavaScript** (variables, functions, loops, conditionals, arrays)
- Familiarity with **HTML** and **CSS**
- Understanding of **2D arrays** is helpful but not required

## **Workshop Structure**

### **Lesson 1: Canvas Setup, Grid Rendering, and Tetromino Drawing**
**Concepts:** Canvas basics, 2D context, drawing shapes, 2D arrays, nested loops

Learn to:
- Set up HTML5 Canvas and configure the game board
- Define tetromino shapes using 2D arrays (I, O, T, S, Z, J, L pieces)
- Draw grid lines for visual guidance
- Render individual blocks with colors and borders
- Draw complete tetrominoes on the canvas

**Difficulty:** Easy

### **Lesson 2: Game Board Management and Player Controls**
**Concepts:** Game state, 2D array manipulation, keyboard events, collision detection

Learn to:
- Create and manage the game board using 2D arrays
- Implement keyboard controls for piece movement (arrow keys)
- Rotate pieces using matrix transformation
- Detect collisions with walls, floor, and other pieces
- Lock pieces onto the board when they can't fall further
- Spawn random pieces continuously

**Difficulty:** Medium

### **Lesson 3: Scoring, Line Clearing, and Game Polish**
**Concepts:** Game logic, score calculation, level progression, DOM manipulation

Learn to:
- Implement line clearing mechanics when rows are filled
- Calculate scores based on lines cleared (with combo bonuses)
- Add level progression that increases difficulty
- Display next piece preview
- Implement hard drop (instant fall) with spacebar
- Detect game over conditions
- Add restart functionality
- Update UI elements dynamically (score, lines, level)

**Difficulty:** Medium-Hard

## **Getting Started**

### **File Structure**
```
tetris/
├── lessons/
│   ├── 1/index.html    # Lesson 1 with TODOs
│   ├── 2/index.html    # Lesson 2 with TODOs
│   └── 3/index.html    # Lesson 3 with TODOs
└── solutions/
    ├── 1/index.html    # Lesson 1 complete solution
    ├── 2/index.html    # Lesson 2 complete solution
    └── 3/index.html    # Lesson 3 complete solution
```

### **How to Use**

1. **Start with Lesson 1**
   ```bash
   open tetris/lessons/1/index.html
   ```

2. **Complete the TODOs**
   - Each lesson file contains TODO comments marking what you need to implement
   - Read the Japanese comments for guidance on what each section does
   - Test your work by opening the HTML file in a browser

3. **Check Your Solution**
   - Compare your implementation with the solution files
   - Test your game thoroughly to ensure all features work correctly

4. **Progress to Next Lesson**
   - Each lesson builds on the previous one
   - Complete them in order for the best learning experience

## **Key Concepts Covered**

### **Game Development**
- Animation loops with `requestAnimationFrame`
- Game state management with 2D arrays
- Score tracking and UI updates
- Level progression and difficulty scaling
- Game over detection and restart logic

### **Canvas & Graphics**
- HTML5 Canvas API
- 2D rendering context
- Drawing rectangles and shapes
- Grid-based rendering
- Color management

### **Game Mechanics**
- Tetromino piece definitions (7 classic shapes)
- Piece rotation using matrix transformation
- Collision detection (walls, floor, other pieces)
- Keyboard input handling
- Automatic piece falling with timers
- Line clearing algorithm
- Hard drop functionality

### **JavaScript Techniques**
- Object literals for game entities
- 2D array creation and manipulation
- Array methods (`fill`, `every`, `splice`, `unshift`)
- Event listeners for keyboard input
- DOM manipulation for UI updates
- Conditional logic for game rules
- Mathematical transformations for rotation

## **Learning Outcomes**

By completing this workshop, you will:
- Master HTML5 Canvas rendering fundamentals
- Understand game loop architecture
- Implement complex collision detection
- Apply matrix transformations for rotations
- Create engaging user interfaces
- Build a complete, playable game from scratch

## **Tips for Success**

1. **Read the comments** - Each section is well-documented in Japanese
2. **Test frequently** - Open the file in your browser after each TODO
3. **Use the browser console** - Check for errors with DevTools (F12)
4. **Debug with console.log** - Print variables to understand game state
5. **Compare solutions** - Learn different approaches from the solution files
6. **Play test** - Make sure the game feels right and works correctly

## **Next Steps**

After completing the workshop:
- Add a hold piece feature (save a piece for later)
- Implement ghost piece (show where piece will land)
- Add different scoring systems (T-spin bonuses, combos)
- Create a high score system with localStorage
- Add sound effects and background music
- Implement different game modes (marathon, sprint, ultra)
- Add visual effects for line clears
- Make it responsive to different screen sizes
- Add touch controls for mobile devices
- Create a multiplayer version

## **Credits**

Inspired by the timeless classic Tetris, created by Alexey Pajitnov in 1984. This workshop celebrates the elegance of simple yet challenging game design.
