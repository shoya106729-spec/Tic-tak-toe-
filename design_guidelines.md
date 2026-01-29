# 2048 Puzzle Game - Design Guidelines

## Brand Identity

**Purpose**: A modern, infinitely playable take on the classic 2048 puzzle game that's visually delightful and deeply satisfying.

**Aesthetic Direction**: **Playful/toy-like meets soft/pastel** - Think gentle gradients, bouncy animations, rounded corners everywhere, and delightful micro-interactions. The game should feel tactile and rewarding, like physical game pieces snapping into place.

**Memorable Element**: Gradient tiles that glow and pulse when merging, accompanied by satisfying particle bursts. Each number tier has its own color personality.

---

## Navigation Architecture

**Single-Page App** with modal overlays for settings and game over states.

**Screens**:
1. **Game Board** (main screen) - The 4x4 grid where gameplay happens
2. **Settings Modal** - Theme selection, sound toggles
3. **Game Over Modal** - Score display, replay option
4. **Leaderboard Modal** - Local high scores

---

## Screen Specifications

### 1. Game Board (Main Screen)

**Layout**:
- Header (fixed, non-scrollable):
  - Left: "2048" logo/title
  - Center: Current Score (large, animated on change)
  - Right: Best Score (smaller, subtle)
- Sub-header (sticky):
  - Left: Undo button (icon only, disabled state when no moves)
  - Right: Settings icon button
- Main content area (centered, non-scrollable):
  - 4x4 game grid (square, responsive)
  - Tiles animate in/out/merge with spring physics
  - Empty cells visible with subtle background
- Footer:
  - Instructional text: "Swipe or use arrow keys to play"
  - Leaderboard button (text link)

**Components**:
- Tile cells with number text (2, 4, 8, 16... up to infinity)
- Score counters with +points animation flyup
- Particle emitters for merge events
- Toast notifications for achievements (first 1024, 2048, etc.)

### 2. Settings Modal

**Layout**:
- Modal centered on screen with backdrop blur
- Header: "Settings" with close X button
- Scrollable content:
  - Theme selector (grid of theme preview cards)
  - Sound Effects toggle (switch)
  - Music toggle (switch)
  - Reset Progress button (destructive, confirmation required)

### 3. Game Over Modal

**Layout**:
- Modal centered with backdrop blur
- Title: "Game Over!"
- Final Score (large, prominent)
- Best Score comparison ("New Record!" or "Best: X")
- Action buttons:
  - "Play Again" (primary)
  - "View Leaderboard" (secondary)

### 4. Leaderboard Modal

**Layout**:
- Modal centered with backdrop blur
- Header: "Top Scores" with close button
- List of top 10 local scores (rank, score, date)
- Empty state: "No games played yet"

---

## Color Palette

**Primary Gradient**: Warm coral to pink (`#FF6B6B` → `#EE5A6F`)  
**Background**: Soft cream (`#FAF8F3`)  
**Surface**: White with subtle shadow (`#FFFFFF`)  
**Grid Background**: Light beige (`#BBADA0`)  
**Empty Cell**: Translucent beige (`#CDC1B4`)  
**Text Dark**: Rich charcoal (`#776E65`)  
**Text Light**: Warm white (`#F9F6F2`)

**Tile Color Scale** (gradient for each):
- 2: Pale cream (`#EEE4DA` → `#EDE0C8`)
- 4: Soft peach (`#EDE0C8` → `#F2B179`)
- 8: Warm orange (`#F2B179` → `#F59563`)
- 16: Vibrant orange (`#F59563` → `#F67C5F`)
- 32: Coral red (`#F67C5F` → `#F65E3B`)
- 64: Bold red (`#F65E3B` → `#EDCF72`)
- 128: Golden yellow (`#EDCF72` → `#EDCC61`)
- 256: Bright yellow (`#EDCC61` → `#EDC850`)
- 512: Sunshine yellow (`#EDC850` → `#EDC53F`)
- 1024: Rich gold (`#EDC53F` → `#EDC22E`)
- 2048+: Violet purple (`#9C27B0` → `#7B1FA2`)
- 4096+: Deep indigo (`#5E35B1` → `#512DA8`)

**Accent Colors**:
- Success/Merge: Bright green (`#4CAF50`)
- Warning: Amber (`#FF9800`)
- Error: Deep red (`#D32F2F`)

---

## Typography

**Font**: **Poppins** (Google Font) for playful yet legible personality  
**Fallback**: System sans-serif

**Type Scale**:
- Title (Logo): 700 weight, 32px
- Score Large: 700 weight, 48px
- Score Small: 600 weight, 24px
- Tile Numbers: 700 weight, responsive (32-48px based on digit count)
- Body: 400 weight, 16px
- Labels: 500 weight, 14px

---

## Visual Design

**Tile Design**:
- Border radius: 8px (rounded corners)
- Gradient background (see color scale)
- Text centered, bold, with subtle drop shadow for depth
- Scale animation on appearance (spring from 0.8x to 1x)
- Glow effect on merge (box-shadow with color pulse)

**Grid**:
- Border radius: 12px
- 8px gap between cells
- Subtle inner shadow for depth

**Buttons**:
- Border radius: 24px (pill-shaped)
- Primary: Gradient background matching primary colors
- Secondary: Outline style with transparent background
- Hover: Slight scale (1.05x) and shadow increase
- Active: Scale down (0.95x)

**Animations**:
- Tile slide: 150ms ease-out
- Tile merge: Scale pulse (1x → 1.2x → 1x) over 200ms
- Score increment: Number count-up with spring
- Particle burst: 8-12 particles radiating from merge point, fade out over 600ms

**Sound Design**:
- Move: Subtle "whoosh" (80ms)
- Merge: Satisfying "pop" with pitch increasing per tier (120ms)
- Achievement: Celebratory chime (500ms)
- Game Over: Descending tone (300ms)

---

## Assets to Generate

1. **icon.png** - App favicon/bookmark icon  
   Description: Rounded square with "2048" text in gradient, playful style  
   WHERE USED: Browser tab, bookmark, PWA icon

2. **tile-particle.png** - Small circular particle  
   Description: Soft-edged circle with radial gradient (white center to transparent)  
   WHERE USED: Merge particle effects

3. **empty-board.png** - Illustration for new game state  
   Description: Friendly cartoon hand swiping across a grid, soft colors  
   WHERE USED: First-time user onboarding overlay

4. **trophy-icon.png** - Achievement illustration  
   Description: Stylized trophy with sparkles, matches primary gradient  
   WHERE USED: Game over modal, new record celebration

5. **sound-on.svg** - Sound enabled icon  
   Description: Speaker with sound waves, playful style  
   WHERE USED: Settings modal toggle

6. **sound-off.svg** - Sound disabled icon  
   Description: Speaker with X, playful style  
   WHERE USED: Settings modal toggle

---

## Responsive Design

**Desktop** (>768px):
- Grid: 500px × 500px, centered
- Larger spacing around elements
- Hover states enabled

**Mobile** (<768px):
- Grid: 90vw × 90vw, max 400px
- Touch-optimized button sizes (min 44px)
- Swipe gesture support (threshold: 30px movement)
- Bottom sheet modals instead of centered

**Accessibility**:
- High contrast text on tiles
- Keyboard navigation support (arrow keys)
- Screen reader announcements for score changes
- Focus indicators on interactive elements