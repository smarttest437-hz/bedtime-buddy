# Bedtime Buddy - Enhanced Version 🌙✨

The complete bedtime routine tracker with sound effects, editable tasks, badges, and multi-profile support!

## 🎉 New Features

### 1. 🔊 Sound Effects
- **Web Audio API** generates pleasant tones
- **Completion sound**: Cheerful 3-note chime (C-E-G)
- **Celebration sound**: Full scale musical celebration
- **Timer ticks**: Gentle reminders in final minute
- **Toggle on/off** in settings

### 2. 📝 Editable Tasks
- **Add new tasks** with custom names
- **Edit existing tasks** (name, emoji, duration)
- **Delete tasks** you don't need
- **Emoji picker** with 16 fun options
- **Custom durations** (1-60 minutes)

### 3. 🏆 Badge System
5 unlockable badges:
- **🏆 First Night** - Complete your first routine
- **⭐ Week Warrior** - 7-day streak
- **👑 Month Master** - 30-day streak
- **💎 Point Collector** - Earn 100 points
- **🔥 Perfect Week** - 7 consecutive perfect nights

Badges appear grayed out until earned, then wiggle to life!

### 4. 👨‍👩‍👧‍👦 Multiple Profiles
- **Create profiles** for each child
- **Independent progress** tracking
- **Separate tasks** per profile
- **Switch profiles** easily
- **Delete profiles** (except the last one)

### 5. 🎯 Enhanced UI/UX
- **Badge notification** popup when earned
- **Animated badges** (wiggle effect)
- **Better settings** layout
- **Profile switcher** on home screen
- **Sound toggle** button

## 📂 Files

- `index-enhanced.html` - Full-featured version (this one!)
- `index.html` - Original simple version
- `README-ENHANCED.md` - This file

## 🎮 How to Use

### Basic Flow
1. Select a profile (if you have multiple children)
2. Tap a task to start timer
3. Complete all tasks to earn points and badges
4. Check your badge collection!

### Parent Settings (⚙️)

**Profile Management:**
- Click "+ Add Profile" to create new child profile
- Edit profile names
- Delete profiles (need at least one)

**Task Editor:**
- Click emoji to change it (picker appears)
- Edit task name in text field
- Change duration (1-60 minutes)
- Delete tasks with 🗑️ button
- Add new tasks with "+ Add Task"

**Sound Control:**
- Toggle sound on/off
- Test plays a note

### Badges

Badges are earned automatically:
- **First Night** (🏆): Earn by completing any routine
- **Week Warrior** (⭐): Keep a 7-day streak
- **Month Master** (👑): Maintain 30-day streak
- **Point Collector** (💎): Accumulate 100 points
- **Perfect Week** (🔥): Seven consecutive perfect nights

When you earn a badge, a notification pops up with wiggling animation!

## 🎵 Sound Effects Details

All sounds generated using **Web Audio API**:

| Sound | Notes | Purpose |
|-------|-------|---------|
| Task Complete | C5-E5-G5 | Individual task done |
| Celebration | C-D-E-G-A-C | All tasks complete |
| Tick | 800Hz square wave | Final minute countdown |

**Browser compatibility:** All modern browsers support Web Audio API

## 💾 Data Storage

Everything saves to `localStorage`:

```javascript
{
  profiles: {
    'profile_id': {
      name: "Child Name",
      tasks: [...],
      points: 0,
      streak: 0,
      badges: [],
      lastCompleted: "date"
    }
  },
  currentProfile: 'profile_id',
  soundEnabled: true
}
```

- Survives browser refresh
- Auto-resets tasks at midnight
- Points and streaks persist
- Badges never lost

## 🎨 Customization Examples

### Adding Custom Emojis

Edit line 44 in the JavaScript:
```javascript
const emojis = ['🪥', '🛁', '👕', '📖', '🧸', '🎵', '🥛', '💤',
                '🌙', '⭐', '🎨', '🎮', '🧩', '🏃', '🥗', '🍎',
                // Add your emojis here:
                '🦷', '🛀', '🧺', '📚'];
```

### Adding Custom Badges

Edit line 49:
```javascript
const badgeDefinitions = [
  { id: 'first_night', emoji: '🏆', name: 'First Night', requirement: 1 },
  // Add your badge:
  { id: 'super_star', emoji: '🌟', name: 'Super Star', requirement: 50 }
];
```

Then add logic in `checkBadges()` function to award it.

## 🐛 Troubleshooting

**No sound playing:**
- Check sound toggle in settings (⚙️)
- Some browsers block audio until user interaction
- Click anywhere on page first

**Tasks not saving:**
- Check browser localStorage is enabled
- Clear cache if data seems corrupted
- Backup important data (no export yet)

**Badges not appearing:**
- Ensure you completed the requirement
- Check badge logic in console
- Try completing another routine

**Profile switching issues:**
- Make sure you saved changes
- Refresh page
- Check localStorage in dev tools

## 📱 Mobile Usage

### iOS (iPhone/iPad)
1. Open in Safari
2. Tap Share button
3. "Add to Home Screen"
4. App icon appears on home screen!

### Android
1. Open in Chrome
2. Menu → "Add to Home screen"
3. App appears with other apps

**Full-screen mode** gives native app feel!

## 🚀 Future Enhancement Ideas

- [ ] Export/import data (JSON)
- [ ] Custom badge creation
- [ ] Reward points shop (unlock themes, sounds)
- [ ] Bedtime stories integration
- [ ] Parent password protection
- [ ] Cloud sync between devices
- [ ] Statistics dashboard
- [ ] Photo/video rewards
- [ ] Custom sound effects (upload audio)
- [ ] Dark mode for nighttime
- [ ] Animated sticker rewards
- [ ] Progress calendar view
- [ ] Reminder notifications

## 🎓 Technical Details

**Built with:**
- HTML5
- CSS3 (animations, gradients, modals)
- Vanilla JavaScript (ES6+)
- Web Audio API for sounds
- localStorage for persistence

**No dependencies** - runs entirely in browser!

**File size:** ~25KB (single HTML file)

**Performance:**
- Smooth 60fps animations
- Instant load time
- Minimal battery usage
- No network requests

## 📊 Comparison: Basic vs Enhanced

| Feature | Basic | Enhanced |
|---------|-------|----------|
| Task tracking | ✅ | ✅ |
| Timer & progress bar | ✅ | ✅ |
| Points & streak | ✅ | ✅ |
| Sound effects | ❌ | ✅ |
| Editable tasks | ❌ | ✅ |
| Custom timers | ❌ | ✅ |
| Badges | ❌ | ✅ (5 badges) |
| Multiple profiles | ❌ | ✅ |
| Emoji picker | ❌ | ✅ (16 emojis) |
| Badge notifications | ❌ | ✅ |
| Sound toggle | ❌ | ✅ |
| File size | 15KB | 25KB |

## 💡 Tips for Parents

1. **Set up profiles** for each child before bedtime
2. **Customize tasks** to match your family's routine
3. **Adjust timers** based on your child's pace
4. **Use badges** as motivation for consistency
5. **Turn off sound** if too stimulating before bed
6. **Add to home screen** for easy access
7. **Reset streak** if taking a break (travel, illness)

## 🎁 Bonus Features

- **Wiggle animations** on earned badges
- **Gradient backgrounds** throughout
- **Bounce effect** on task screen emoji
- **Pulse warning** on final 30 seconds
- **Spinning confetti** on celebration
- **Smooth transitions** between screens
- **Touch-friendly** buttons and controls

---

## 🌟 Quick Start

1. **Open** `index-enhanced.html` in browser
2. **Complete** one routine to see it work
3. **Go to settings** (⚙️) to customize
4. **Add profiles** if you have multiple children
5. **Earn badges** by building a streak!

Enjoy your enhanced bedtime routine! 🌙✨
