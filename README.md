# 🎮 Pac-Man 2.0: The Reimagined Maze

A modern twist on the classic Pac-Man game with innovative features and engaging gameplay!

## 🎯 Features

### Core Gameplay
- **Classic Mechanics**: Navigate through mazes, collect pellets, and avoid ghosts
- **Three Unique Levels**: Each level features a different maze layout with increasing difficulty
- **Progressive Difficulty**: Ghosts get smarter and faster as you advance

### 🚀 Unique & Innovative Features

The following features transform classic Pac-Man into a modern, strategic gaming experience:

#### 1. **🔫 Weapon System** ⭐
- **Combat**: Shoot bullets at ghosts to eliminate them instantly
- **Ammo**: Start each level with 20 bullets
- **Strategy**: Balance offense and ammo conservation
- **Scoring**: Earn 100 points per ghost eliminated

#### 2. **🛡️ Protective Shield with Timer** ⭐
- **60-Second Shield**: Major shield power-up grants full invincibility
- **Visual Timer**: On-screen countdown shows remaining protection time
- **Strategic Use**: Plan shield activation for maximum protection

#### 3. **👻 Personality-Based Ghost AI** ⭐⭐⭐
- **Blinky (Red)**: Gets progressively faster as you lose lives - aggressive chaser
- **Pinky (Pink)**: Deceptive tactics - fakes retreats to lure you into traps
- **Inky (Cyan)**: Unpredictable movement - completely random patterns
- **Clyde (Orange)**: Strategic patrols - blocks power-ups and chokepoints

#### 4. **Power-ups System**
- **Speed Boost** (Orange): Move 1.8x faster for tactical escapes
- **Energy Shield** (Blue): 60-second invincibility timer
- **Time Freeze** (Purple): Temporarily freeze all ghosts in place

#### 5. **Teleportation System**
- Jump between teleporters across the maze
- Strategic positioning to escape dangerous situations or collect distant pellets

#### 6. **Dynamic Maze**
- Three completely unique maze layouts (rotates after every 3 levels)
- Walls shift and change between levels
- Different path structures that require different strategies

#### 7. **🏰 Haunted Mansion Themed Maze** ⭐
- **Themed Aesthetic**: Spooky haunted mansion environment
- **Atmospheric Effects**: Eerie lighting, cobweb decorations
- **Dark Atmosphere**: Purple walls and brown wood creates immersive theme

## 🎮 Controls

- **WASD** or **Arrow Keys**: Move Pac-Man
- **ENTER** or **J**: Shoot bullets at ghosts
- **SPACE**: Pause/Resume game
- **Mouse**: Click Restart button when game over

## 🎲 Gameplay

### Objective
Collect all pellets in the maze to advance to the next level!

### Scoring
- **Regular Pellets**: 10 points each
- **Power-ups**: 50 points each
- **Ghost Eliminations**: 100 points each
- **Bonus Gems**: Extra points

### Lives & Progression
- Start with 3 lives
- Lose a life on ghost collision (unless shield is active)
- Advance to next level after clearing all pellets
- Game over when lives reach 0

## 🔧 Technical Details

- Built with vanilla JavaScript (no frameworks!)
- HTML5 Canvas for rendering
- Responsive design for various screen sizes
- ~60 FPS gameplay
- Clean, modular code architecture

## 🎨 Visual Features

#### 8. **🎨 Gender-Based Theming System** ⭐⭐
- **Boy Theme**: Cool blue color scheme with classic Pac-Man feel
- **Girl Theme**: Soft pastel pink/purple candy aesthetic
- **Custom Palettes**: Walls, pellets, ghosts, and Pac-Man all themed
- **Subtle Decorations**: Minimal accents for each theme
- **Dynamic Background**: Gradient backgrounds with themed elements

#### Additional Visual Features
- Animated Pac-Man mouth during movement
- Animated game elements
- Color-coded power-ups and special items
- Clean, readable maze design
- Visual feedback for power-up activation
- Smooth transitions and animations
- Ready countdown timer (3, 2, 1, READY!)

## 🚀 Getting Started

1. Simply open `index.html` in a modern web browser
2. No installation or dependencies required!
3. Start playing immediately

## 🎯 Challenge Yourself

- Master all three themed maze layouts
- Survive the Haunted Mansion (levels 3-5)
- Learn each ghost's unique personality
- Balance combat and ammo conservation
- Use the 60-second shield strategically
- Achieve the highest score possible!

## 🌟 Player Innovations

- **Combat Strategy**: Manage ammo and decide when to fight or flee
- **Shield Timer Management**: Plan shield activation for maximum protection
- **Ghost Personality Recognition**: Adapt strategy based on which ghost you're facing
- **Predictive Movement**: Queue your next direction for smoother navigation
- **Teleporter Strategy**: Learn optimal teleporter timing and placement
- **Power-up Management**: Decide when to use each power-up type

## 🌍 Environment Innovations

- **Haunted Mansion Theme**: Atmospheric visual effects and themed mazes
- **Dynamic Levels**: Maze layouts change every 3 levels
- **Personality AI System**: Each ghost follows unique behavior patterns
- **Adaptive Difficulty**: Game adjusts based on performance
- **Spawning System**: Power-ups and teleporters spawn in optimal locations
- **Collision Detection**: Precise hitboxes for fair gameplay
- **Visual Timer**: Real-time shield countdown display

---

## 🔧 Development Process

### AI-Powered Development Workflow

This Enhanced Pac-Man game was developed using an iterative AI-assisted approach with natural language prompts. Here's how the development process unfolded:

#### 1. **Initial Prompt Design**
- **Starting Point**: "Reimagine Pac-Man with innovative features and 3+ levels"
- **Iterative Refinement**: Continuous prompt-based feature additions and modifications
- **Prompt Engineering**: Used specific, actionable prompts to guide development

#### 2. **Code Generation & Architecture**
- **Technology Stack**: Pure JavaScript, HTML5 Canvas, CSS3
- **Framework**: Native web technologies (no external libraries)
- **File Structure**:
  - `index.html` - UI and game structure
  - `game.js` - Core game engine (1059 lines)
  - `style.css` - Theming and styling
  - `README.md` - Documentation

#### 3. **Iterative Development Process**

**Phase 1: Foundation** (Prompts 1-4)
- Created basic game structure with canvas setup
- Implemented core movement, collision detection
- Added pellet collection and scoring system

**Phase 2: Core Features** (Prompts 5-10)
- Added weapon system with ammo management
- Implemented shield with 60-second timer
- Created ghost AI personalities (Blinky, Pinky, Inky, Clyde)
- Added power-up system (speed, shield, freeze)
- Introduced teleportation mechanics

**Phase 3: Theming System** (Prompts 11-18)
- Designed gender-based theme selection (boy/girl)
- Implemented candy theme with soft pastels
- Added boys theme with blue color scheme
- Created subtle visual decorations and effects

**Phase 4: Polish & Refinement** (Prompts 19-29)
- Fixed ghost color inconsistencies
- Removed glittery effects for better aesthetics
- Added mouth animation to Pac-Man
- Resolved layout sizing issues
- Implemented proper ghost respawn timers (15 seconds)

**Phase 5: Level Design** (Prompts 28-29)
- Created 3 unique maze layouts
- Implemented level progression system
- Added game state management

#### 4. **Debugging & Modifications**

**Challenges Encountered**:
- **Ghost Color Issues**: Fixed by implementing hex color codes directly
- **Wall Collision**: Removed wrap-around logic, added proper boundary checking
- **Theme Overwriting**: Fixed with `waitingForGender` state management
- **Mouth Animation**: Debugged for all themes (was already working, browser cache issue)
- **File Encoding**: Resolved UTF-16 corruption display

**Tools Used**:
- `codebase_search` - Semantic search for understanding code structure
- `read_file` - File inspection and debugging
- `search_replace` - Precise code modifications
- `grep` - Pattern searching for bug detection
- Terminal commands for testing and validation

#### 5. **AI Prompt Evolution**

The development used **30+ prompts** that evolved from simple commands to complex feature requests:

```
Prompt 1: "Reimagine Pac-Man..."
Prompt 2: "Add gun and shield features..."
Prompt 3: "Fix ghost colors and add 15-second respawn..."
Prompt 4: "Change layout to horizontal..."
Prompt 5-10: Theme additions and bug fixes
Prompt 11-18: Gender-based theming
Prompt 19-29: Polish and refinement
Prompt 30: Documentation request
```

#### 6. **Final Implementation**

**Key Technical Decisions**:
- Module-based architecture in single file (game.js)
- Canvas-based rendering for 60 FPS gameplay
- State machine for game flow control
- Personality-based AI using switch-case patterns
- Event-driven input system
- Collision detection using distance calculations

**Code Quality**:
- No linter errors
- Consistent code style
- Modular functions for maintainability
- Comprehensive comments

#### 7. **Testing & Validation**
- Manual testing through browser execution
- Visual verification of animations
- Theme switching validation
- Level progression testing
- All features verified working

### Development Statistics
- **Lines of Code**: ~1059 lines (game.js)
- **Development Time**: Iterative AI-assisted session
- **Prompts Used**: 30+
- **Features Implemented**: 7 major innovations
- **Levels Created**: 3 unique mazes
- **Bugs Fixed**: 10+ issues resolved

This project demonstrates how AI-assisted development can rapidly prototype and refine a complete game through natural language iteration, with continuous refinement based on user feedback and testing.

---

**Enjoy the game and have fun!** 🎉

