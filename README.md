# Bedtime Buddy Web App

A simple bedtime routine tracker for children with timers, points, and streak tracking.

## Features Implemented ✅

### Home Screen
- Visual task checklist with emojis
- Points and streak display
- Tap any task to start

### Task Screen
- Large emoji display
- Countdown timer
- Progress bar
- "Mark Complete" and "Skip" buttons
- Timer warning (red) when < 30 seconds left

### Celebration Screen
- Confetti animation
- Points earned display
- Streak counter
- "Start Tomorrow" button to reset

### Parent Settings (⚙️ button)
- Reset points
- Reset streak
- (Future: Add/edit/reorder tasks)

## Default Tasks

1. 🪥 Brush Teeth (2 min)
2. 🛁 Shower (5 min)
3. 👕 Put on Pajamas (1 min)
4. 📖 Read Story (5 min)

## How to Use

### For Testing
1. Open `index.html` in any web browser
2. Double-click the file or run: `open index.html`

### How It Works
- Click a task card to start the timer
- Watch the countdown and progress bar
- Click "Mark Complete" when done
- Complete all tasks to see celebration screen
- Earn 1 point per task, +1 streak per day

### Data Persistence
- All data saved to browser localStorage
- Tasks auto-reset at midnight
- Points and streak persist

### Mobile Testing
- Open the file on your phone's browser
- Works on iOS Safari and Android Chrome
- Add to home screen for app-like experience

## Technical Details

**Built with:**
- HTML5
- CSS3 (animations, gradients, responsive design)
- Vanilla JavaScript
- localStorage for data persistence

**File structure:**
```
bedtime-buddy/
├── index.html (single file app)
└── README.md (this file)
```

## Future Enhancements

- [ ] Actual sound effects (chime, celebration)
- [ ] Add/edit/delete tasks in settings
- [ ] Drag-and-drop task reordering
- [ ] Custom task durations
- [ ] Reward badges/stickers
- [ ] Bedtime stories integration
- [ ] Parent password protection
- [ ] Multiple child profiles

## Browser Compatibility

Works on all modern browsers:
- ✅ Chrome/Edge (desktop & mobile)
- ✅ Safari (desktop & mobile)
- ✅ Firefox
- ✅ Mobile browsers (iOS, Android)

## Notes

- Timer counts down but doesn't force completion
- Tasks can be skipped without penalty
- Streak increases only when ALL tasks are completed
- Data resets automatically at midnight
- No server required - runs entirely in browser
