# N-Queens Puzzle Game

A fun, interactive puzzle game that challenges you to solve the classic N-Queens problem! Place queens on a chessboard such that no two queens attack each other.

## About the N-Queens Problem

The N-Queens problem is a classic puzzle in computer science and mathematics. The challenge is to place N queens on an N×N chessboard such that no two queens can attack each other. Queens can attack horizontally, vertically, and diagonally.

For example:
- **4-Queens**: Place 4 queens on a 4×4 board
- **8-Queens**: Place 8 queens on an 8×8 board (the most famous version)
- **12-Queens**: Place 12 queens on a 12×12 board

## Features

✨ **Interactive Gameplay**
- Click on any cell to place a queen
- Click on a queen to remove it
- Real-time conflict detection with visual feedback
- Timer to track how long it takes you to solve the puzzle

🎯 **Smart Hints**
- Intelligent hint system guides you toward the solution
- Visual indicators show where to place or remove queens
- Different hints based on the current game state

📱 **Fully Responsive Design**
- **Mobile**: Optimized for phones (small screen sizes)
- **Tablet**: Perfect fit for tablets and medium screens
- **Desktop**: Full experience on larger screens
- Scales automatically based on board size

🎮 **Customizable Difficulty**
- Choose board size from 4×4 to 12×12
- Larger boards provide greater challenges

## How to Play

1. **Open the Game**: Open `nQueen.html` in any modern web browser
2. **Select Board Size**: Enter a number between 4 and 12 (default is 8)
3. **Click "Start Game"**: Begin the puzzle
4. **Place Queens**: Click on cells to place queens
5. **Avoid Conflicts**: Red cells indicate conflicts (queens attacking each other)
6. **Use Hints**: Click the "💡 Hint" button when you're stuck
   - **Green Blink**: Place a queen here
   - **Orange Blink**: Remove this queen
7. **Win**: Place all N queens without conflicts to win!

## Game Interface

### Controls Section
- **Board Size Input**: Select your preferred difficulty (4-12)
- **Start Game Button**: Begin a new game

### Game Information
- **Queens Counter**: Shows how many queens you've placed
- **Timer**: Tracks elapsed time
- **Hint Button**: Get assistance with placement

### Visual Feedback
- **Light/Dark Squares**: Standard chessboard pattern
- **Red Squares**: Conflicting queens (attacking positions)
- **Green Blink**: Suggested queen placement
- **Orange Blink**: Queen that needs to be removed
- **Green Background**: Winning state (all queens correctly placed)

## Tips for Solving

- Start by placing the first queen in a middle row or column
- Look for patterns - the solution often has symmetry
- Use the hint feature to learn the algorithm's approach
- Think about diagonal constraints - they're the trickiest!
- Practice with smaller boards (4-8) before attempting larger ones

## Technical Details

### Browser Compatibility
- Modern browsers (Chrome, Firefox, Safari, Edge)
- Requires JavaScript enabled
- No external dependencies or downloads needed

### Responsive Breakpoints
- **Mobile** (≤480px): Compact display with smaller cells
- **Tablet** (481px-768px): Medium cell sizes
- **Desktop** (≥769px): Full-sized cells for easier gameplay

### Mobile Optimization
- Touch-friendly interface
- Optimized font sizes for readability
- Flexible layout that adapts to screen orientation
- Scrollable board for larger puzzles on small screens

## Game Rules

1. **Queen Placement**: Place exactly N queens on an N×N board
2. **No Horizontal Attacks**: No two queens in the same row
3. **No Vertical Attacks**: No two queens in the same column
4. **No Diagonal Attacks**: No two queens on the same diagonal
5. **Victory Condition**: All N queens placed with zero conflicts

## Algorithm Notes

The hint system uses backtracking to find valid placements:
- Identifies conflicting queens
- Suggests valid positions
- Guides you step-by-step to a solution
- Works efficiently even for larger boards

## Performance

- **Fast**: Runs smoothly on all devices
- **Efficient**: Real-time validation without lag
- **Scalable**: Supports boards up to 12×12 comfortably

## Version History

**v2.0** - Mobile-Friendly Update
- Fully responsive design
- Better mobile experience
- All-English interface
- Improved hint system
- Touch-optimized controls

**v1.0** - Initial Release
- Basic N-Queens game
- Hint system
- Timer functionality

## How to Improve Your Skills

1. **Start Small**: Master 4-Queens before moving to larger boards
2. **Pattern Recognition**: Look for recurring solutions
3. **Use Hints Wisely**: Understand why hints suggest specific moves
4. **Track Times**: Challenge yourself to solve faster
5. **Progressive Difficulty**: Gradually increase board size

## Common Questions

**Q: How many solutions exist?**
A: There are 92 solutions for 8-Queens, 14,200 for 10-Queens, and many more for larger boards!

**Q: Can I solve every board size?**
A: Yes! Every board size from 4×4 and above has at least one valid solution.

**Q: Is there a time limit?**
A: No, take as long as you need! The timer is just for tracking.

**Q: What's the hardest board size?**
A: Generally, 8×8 is considered the classic challenge. Larger boards have more solutions, making them slightly easier to solve.

## Enjoy the Puzzle!

Challenge yourself and have fun solving the N-Queens problem. Whether you're learning computer science or just enjoying a brain teaser, this game offers an engaging and educational experience!

**Happy Solving! 🎉**
