# **Pong Wars**

A hands-on JavaScript workshop where you build an interactive game featuring bouncing balls that compete to paint the screen with their colors.

## **Overview**

Pong Wars is a visual simulation where two balls bounce around a grid, painting squares with their respective team colors (day and night). Watch as the territory constantly shifts between light and dark sides in an endless battle for dominance.

This workshop teaches fundamental web game development concepts through progressive lessons, starting from basic canvas rendering to implementing physics, collision detection, and game mechanics.

## **Difficulty**

**Beginner to Intermediate** - Suitable for developers with basic JavaScript knowledge

### **Prerequisites**
- Basic understanding of **JavaScript** (variables, functions, loops, conditionals)
- Familiarity with **HTML** and **CSS**

## **Workshop Structure**

### **Lesson 1: Canvas Setup and Grid Rendering**
**Concepts:** Canvas basics, 2D context, drawing rectangles, nested loops

Learn to:
- Set up HTML5 Canvas and get the 2D rendering context
- Create a grid data structure using 2D arrays
- Render colored squares to create a day/night split screen
- Display dynamic scores based on grid state

**Difficulty:** Easy

### **Lesson 2: Ball Animation and Boundary Collision**
**Concepts:** Animation loops, object properties, boundary detection, velocity

Learn to:
- Create ball objects with position and velocity properties
- Draw circles using canvas arc method
- Implement continuous animation with setInterval
- Detect and handle wall collisions with velocity reversal

**Difficulty:** Medium

### Lesson 3: **Grid Collision and Game Mechanics**
**Concepts:** Collision detection algorithms, angle-based physics, randomness, constraints

Learn to:
- Implement 8-directional collision detection around the ball
- Change grid colors on collision to simulate territory painting
- Add randomness to ball movement for organic behavior
- Apply speed constraints (min/max) for stable gameplay

**Difficulty:** Medium-Hard

## **Getting Started**

### **File Structure**
```
pong-wars/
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
   open pong-wars/lessons/1/index.html
   ```

2. **Complete the TODOs**
   - Each lesson file contains TODO comments marking what you need to implement
   - Read the Japanese comments for guidance on what each section does
   - Test your work by opening the HTML file in a browser

3. **Check Your Solution**
   - Compare your implementation with the solution files
   - Each lesson includes confirmation points (確認ポイント) to verify correct behavior

4. **Progress to Next Lesson**
   - Each lesson builds on the previous one
   - Complete them in order for the best learning experience

## **Key Concepts Covered**

### **Game Development**
- Animation loops
- Game state management with data structures
- Score tracking and UI updates

### **Physics & Collision**
- Velocity-based movement (`dx`, `dy`)
- Boundary collision detection
- Grid-based collision using trigonometry
- Randomness for natural behavior
- Speed clamping for stability

### **JavaScript Techniques**
- Object literals for entity data
- Array iteration with `for...of` and `forEach`
- 2D array manipulation
- Math functions (`Math.cos`, `Math.sin`, `Math.floor`, etc.)

## **Learning Outcomes**

By completing this workshop, you will:
- Understand HTML5 Canvas rendering fundamentals
- Create interactive visual simulations
- Apply basic game physics concepts

## **Tips for Success**

1. **Read the comments** - Each section is well-documented in Japanese
2. **Test frequently** - Open the file in your browser after each TODO
3. **Use the browser console** - Check for errors with DevTools (F12)
4. **Experiment** - Try changing colors, speeds, or grid sizes
5. **Compare solutions** - Learn different approaches from the solution files

## **Next Steps**

After completing the workshop:
- Add more balls to increase complexity
- Implement different collision behaviors
- Add sound effects or music
- Create different grid patterns
- Add pause/reset functionality
- Make it responsive to different screen sizes

## **Credits**

Inspired by the mesmerizing "Pong Wars" visualization that showcases the beauty of simple physics simulations.
