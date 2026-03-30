# STACK BLITZ - Game Design Document

## 1. GAME OVERVIEW

**Name:** Stack Blitz  
**Type:** Hyper-Casual Mobile Game  
**Platform:** React Native (iOS/Android)  
**Core Loop:** Drop colored balls onto a platform, match colors for combos, survive as long as possible  
**Session Length:** 1-3 minutes  
**Controls:** Single tap (one-handed play)  

---

## 2. GAME MECHANICS

### 2.1 Core Gameplay
- A colored ball drops from the top of the screen
- Player taps to release/drop the ball
- Ball lands on a moving platform below
- If ball color MATCHES the platform color = Score + Platform grows
- If ball color MISMATCHES = Game Over (unless shield active)

### 2.2 Scoring System
- Base points: 10 per successful drop
- Combo multiplier: 2x, 3x, 4x... for consecutive matches
- Color streak bonus: +50 points for 5+ consecutive matches
- High score saved locally

### 2.3 Difficulty Progression
- **Level 1-10:** Slow platform movement, wide platform
- **Level 11-20:** Medium speed, normal platform
- **Level 21-30:** Fast movement, narrow platform
- **Level 31+:** Random speed changes, obstacles appear

### 2.4 Power-ups (Optional)
- 🛡️ **Shield:** Absorbs one mismatch
- ⏱️ **Time Freeze:** Slows platform for 3 seconds
- 🔄 **Color Swap:** Changes ball color mid-air

---

## 3. WHY IT'S ADDICTIVE

### 3.1 Dopamine Triggers
1. **Immediate Feedback:** Ball lands = instant score popup
2. **Variable Reward:** Combo multipliers feel amazing
3. **Loss Aversion:** "So close!" moments after game over
4. **Social Proof:** Local leaderboard

### 3.2 One More Try Loop
```
Game Over → "You scored X" → "Best: Y" → [PLAY AGAIN] → Instant restart
```
- No loading screens between attempts
- "Just one more" psychology

---

## 4. VISUAL DESIGN

### 4.1 Art Style
- **Style:** Flat geometric, vibrant colors
- **Background:** Dark gradient (#1a1a2e → #16213e)
- **Balls:** Glossy spheres with color fill + white highlight
- **Platform:** Rounded rectangle with subtle shadow

### 4.2 Color Palette
| Name | Hex | Usage |
|------|-----|-------|
| Red | #FF6B6B | Ball/Platform |
| Blue | #4ECDC4 | Ball/Platform |
| Yellow | #FFE66D | Ball/Platform |
| Purple | #A855F7 | Ball/Platform |
| Background | #1A1A2E | Dark navy |

### 4.3 UI Elements
- Score: Top-center, large bold font
- Combo indicator: Animated popup on matches
- Game Over panel: Centered modal with score + play again button

---

## 5. AUDIO (Optional)
- Drop sound: Soft "pop"
- Match sound: Satisfying "ding"
- Combo sound: Escalating chimes
- Game Over: Subtle sad tone

---

## 6. TECHNICAL SPECS

### 6.1 Framework
- React Native CLI
- TypeScript
- Three.js for 3D rendering (balls/platform)

### 6.2 State Management
- React Context for game state
- AsyncStorage for high scores

### 6.3 Performance Targets
- 60 FPS gameplay
- < 50MB APK size
- Instant game start (< 2 seconds)

---

## 7. ASSET REQUIREMENTS

### 7.1 3D Assets (GLB) - 6 Total
| # | Asset | Type | Animated | Purpose |
|---|-------|------|----------|---------|
| 1 | ball_red | Sphere | No | Red colored ball |
| 2 | ball_blue | Sphere | No | Blue colored ball |
| 3 | ball_yellow | Sphere | No | Yellow colored ball |
| 4 | ball_purple | Sphere | No | Purple colored ball |
| 5 | platform | Box | Yes | Moving platform |
| 6 | background_cube | Environment | No | Decorative 3D elements |

### 7.2 UI Assets (PNG/SVG)
- Play button icon
- Game over panel background
- Combo popup
- Power-up icons

---

## 8. GAME FLOW

```
[Splash] → [Main Menu] → [Gameplay] → [Game Over] → [Main Menu]
                ↑                              ↓
                └──────── [PLAY AGAIN] ←───────┘
```

### 8.1 Main Menu
- Game title
- "PLAY" button
- High score display
- Sound toggle

### 8.2 Gameplay Screen
- 3D scene with balls and platform
- Score display (top)
- Combo indicator (dynamic)
- Pause button (corner)

### 8.3 Game Over Screen
- Final score
- Best score
- "PLAY AGAIN" button
- "MENU" button

---

## 9. METRICS & KPIs

- **Day 1 Retention:** 40%+
- **Session Length:** 1.5 min average
- **LTV:** N/A (free game)
- **Session Count:** 5+ per day (target)

---

## 10. FUTURE FEATURES (Post-MVP)

- Color blind mode
- Daily challenges
- Weekly leaderboard events
- New ball types (rainbow, ghost)
- Haptic feedback on mobile

---

*Document Version: 1.0*  
*Created: 2026-03-30*  
*Author: AI Game Design System*
