# Statistics Page - Visual Guide

## Page Layout

```
┌─────────────────────────────────────────────────────────────────┐
│  📊 Statistics Dashboard                        [🔄 Refresh]     │
├─────────────────────────────────────────────────────────────────┤
│  [📊 Overview] [📅 Reservations] [👥 Users] [💰 Financial] [📈 Trends] │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌─────────┤
│  │ 📅           │ │ ✅           │ │ 👥           │ │ 👤      │
│  │ Total        │ │ Active       │ │ Total        │ │ Active  │
│  │ Reservations │ │ Reservations │ │ Users        │ │ Users   │
│  │              │ │              │ │              │ │         │
│  │    1,234     │ │     456      │ │     78       │ │   65    │
│  └──────────────┘ └──────────────┘ └──────────────┘ └─────────┘
│                                                                  │
│  📋 Recent Reservations                                          │
│  ┌──────────────────────────────────────────────────────────────┐
│  │ File # │ Client    │ Date       │ Amount │ Progress │ Status│
│  ├────────┼───────────┼────────────┼────────┼──────────┼──────┤
│  │ F-0123 │ John Doe  │ Oct 20     │ $5,000 │ Pending  │ ✓    │
│  │ F-0124 │ Jane Smith│ Oct 21     │ $7,500 │ Progress │ ✓    │
│  │ F-0125 │ Bob Jones │ Oct 22     │ $3,200 │ Complete │ ✓    │
│  └────────┴───────────┴────────────┴────────┴──────────┴──────┘
└─────────────────────────────────────────────────────────────────┘
```

## Tab Views

### 1. Overview Tab
- **4 Summary Cards** with gradient backgrounds
- **Recent Reservations Table** showing latest 10 entries
- Quick metrics at a glance

### 2. Reservations Tab

```
┌─────────────────────────────────────────┐
│ 📊 By Status                            │
├─────────────────────────────────────────┤
│ Pending      ███████████████░░░░░  75   │
│ In Progress  █████████░░░░░░░░░░░  45   │
│ Completed    ███████████████████░  95   │
│ Cancelled    ████░░░░░░░░░░░░░░░  20   │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ ✓ Status                                │
├─────────────────────────────────────────┤
│ Confirmed    ████████████████████  180  │
│ UnConfirmed  ████████░░░░░░░░░░░  55   │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ 🏷️ By Type                              │
├─────────────────────────────────────────┤
│ Individual   ██████████████░░░░░  120  │
│ Corporate    ██████████░░░░░░░░░  80   │
│ Government   ████░░░░░░░░░░░░░░  25   │
└─────────────────────────────────────────┘
```

### 3. Users Tab

```
┌─────────────────────────────────────────┐
│ 🏆 Top Performers                       │
├───┬─────────────┬──────────┬───────────┤
│ # │ User        │ Branch   │ Count     │
├───┼─────────────┼──────────┼───────────┤
│ 1 │ Ahmed Ali   │ Main     │  [125]    │
│ 2 │ Sara Ahmed  │ Branch 1 │  [98]     │
│ 3 │ Omar Hassan │ Main     │  [87]     │
│ 4 │ Fatima Saad │ Branch 2 │  [76]     │
│ 5 │ Mohamed Ali │ Main     │  [65]     │
└───┴─────────────┴──────────┴───────────┘
```

### 4. Financial Tab

```
┌─────────────────────────────────────────┐
│ 💰 Total Amount By Currency             │
├─────────────────────────────────────────┤
│  ┌─────────┐  ┌─────────┐  ┌─────────┐ │
│  │   EGP   │  │   USD   │  │   EUR   │ │
│  │         │  │         │  │         │ │
│  │ 1.2M    │  │ 125K    │  │ 45K     │ │
│  └─────────┘  └─────────┘  └─────────┘ │
└─────────────────────────────────────────┘
```

### 5. Trends Tab

```
┌─────────────────────────────────────────────────────────┐
│ 📈 Monthly Trends                                        │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  200│                                                    │
│     │              ┌─┐                                   │
│  150│        ┌─┐   │95│        ┌─┐                      │
│     │  ┌─┐   │87│   └─┘  ┌─┐   │92│  ┌─┐               │
│  100│  │78│   └─┘        │83│   └─┘  │88│              │
│     │  └─┘              └─┘        └─┘              │
│   50│                                                    │
│     └────────────────────────────────────────────────   │
│      May  Jun  Jul  Aug  Sep  Oct                      │
└─────────────────────────────────────────────────────────┘
```

## Color Coding

### Status Badges
- **Pending**: Yellow background with brown text
- **In Progress**: Blue background with dark blue text
- **Completed**: Green background with dark green text
- **Cancelled**: Red background with dark red text
- **Confirmed**: Green background with dark green text
- **UnConfirmed**: Yellow background with brown text

### Chart Bars
- **Progress Status**: Purple gradient (Primary color)
- **Confirm Status**: Green gradient (Success color)
- **Type**: Orange gradient (Warning color)
- **Currency**: Purple gradient (Info color)
- **Branch**: Blue gradient
- **Department**: Green gradient
- **Destination**: Pink gradient

### Summary Cards
- **Card 1 (Total Reservations)**: Purple gradient
- **Card 2 (Active Reservations)**: Green gradient
- **Card 3 (Total Users)**: Purple gradient
- **Card 4 (Active Users)**: Orange gradient

## Interactive Elements

### Hover Effects
- Cards lift up with shadow increase
- Buttons scale and show shadow
- Table rows highlight on hover
- Chart bars show pointer cursor

### Animations
- Fade in effect on tab switch
- Chart bars animate width on load
- Loading spinner rotates
- Smooth transitions everywhere

### Responsive Behavior

**Desktop (> 768px)**
```
┌────────────────────────────────────┐
│  [Card1] [Card2] [Card3] [Card4]  │
│                                    │
│  [Chart1]  [Chart2]                │
│  [Chart3]  [Chart4]                │
└────────────────────────────────────┘
```

**Mobile (< 768px)**
```
┌───────────────┐
│    [Card1]    │
│    [Card2]    │
│    [Card3]    │
│    [Card4]    │
│               │
│    [Chart1]   │
│    [Chart2]   │
│    [Chart3]   │
│    [Chart4]   │
└───────────────┘
```

## Dark Mode Support

All elements adapt to dark mode:
- Background: `#2a2a2a` → `#1a1a1a`
- Text: White/light gray
- Cards: Dark backgrounds with proper contrast
- Charts: Maintain vibrant gradients
- Tables: Dark theme with light text

## RTL (Arabic) Support

When Arabic language is selected:
- All text aligns right
- Charts reverse direction
- Navigation flips
- Proper Arabic number formatting
- Arabic date formatting

## Key Features

✅ **Real-time Data**: Fetches latest statistics from backend
✅ **Responsive Design**: Works on all screen sizes
✅ **Beautiful UI**: Modern gradient colors and smooth animations
✅ **Comprehensive Analytics**: 5 different views with detailed data
✅ **Bilingual**: Full English and Arabic support
✅ **Dark Mode**: Complete dark theme support
✅ **Error Handling**: Graceful error messages with retry option
✅ **Loading States**: Professional loading spinner
✅ **No External Libraries**: Pure React and CSS

## Access Path

```
Login → Dashboard → Sidebar → Reservations (dropdown) → Statistics
```

Or directly navigate by clicking the Statistics menu item in the Reservations submenu.

