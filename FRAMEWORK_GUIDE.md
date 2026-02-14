# Game Framework Guide

## Overview
The `game_framework.html` file is a clean, minimal version of the game engine with example content removed and detailed documentation added.

## Key Changes from Original

### Size Reduction
- Original: 384KB, 2139 lines
- Framework: 28KB, 969 lines
- **~93% smaller!**

### Content Removed
1. **Base64 Image**: Removed the large encoded title image (saves ~300KB)
2. **All specific game content**: Removed "Worst Party Ever" locations, NPCs, quests, and story
3. **Complex handlers**: Removed game-specific action handlers

### What's Included

#### Example Content (Ready to Replace)
- **3 Locations**: Start room → Middle room → End room
- **2 NPCs**: Friendly Guide and Helpful Person
- **1 Quest**: Simple fetch quest to demonstrate quest mechanics
- **3 Items**: Beer, quest item, special item

#### Complete Game Engine
All core mechanics are preserved:
- Location/room system with exits
- NPC interaction system
- Inventory management
- Quest tracking
- Time progression
- "Drunk meter" (can be repurposed as any resource meter)
- Keyboard controls (WASD + numbers)
- Turn-based gameplay
- Win/lose conditions

## How to Use the Framework

### 1. Change the Title
Line 12: `<h2>Your Game Title</h2>`

### 2. Define Your Locations (Lines 65-116)
```javascript
const LOCATIONS = {
  your_location_id: {
    name: 'Display Name',
    desc: 'Description text players see',
    exits: { north: 'another_location' },
    npcs: ['npc_id'],  // Optional
    actions: [...]     // Optional
  }
}
```

### 3. Define Your NPCs (Lines 129-151)
```javascript
const NPCS = {
  your_npc_id: {
    name: 'NPC Display Name',
    actions: [
      { text: 'Talk to NPC', handler: 'handlerFunctionName' }
    ]
  }
}
```

### 4. Define Your Items (Lines 163-177)
```javascript
const ITEMS = {
  item_id: {
    name: 'Item Display Name',
    type: 'drink' | 'quest' | 'tool' | etc,
    drunkBoost: 8  // Optional, for consumables
  }
}
```

### 5. Configure Game Settings (Lines 183-185)
- `MAX_DRUNK`: Resource meter maximum
- `MINUTES_PER_TURN`: Time progression rate
- `END_TIME_MINUTES`: Game duration

### 6. Set Initial State (Lines 187-218)
- Starting location
- Starting inventory
- Initial resource levels
- Quest definitions

### 7. Implement Action Handlers (Lines 647-697)
Three handler functions to implement:
- `handleNPCAction(handler)` - For talking to NPCs
- `handleLocationAction(handler)` - For location-specific actions
- `handleItemAction(handler)` - For using items

### 8. Optional: Add Title Image (Line 704)
Replace empty string with base64 data URL

## Tips for Creating Content

### Dynamic Descriptions
Use functions instead of strings for descriptions that change:
```javascript
desc: function() {
  if (state.flags.somethingHappened) {
    return "The room has changed!";
  }
  return "Normal room description.";
}
```

### Dynamic NPCs
Use functions to show/hide NPCs based on game state:
```javascript
npcs: function() {
  if (!state.quests.myquest.completed) {
    return ['questgiver'];
  }
  return [];
}
```

### Quest Tracking
Add quest objects to `state.quests` and check their status in handlers and `getQuestStatusText()`.

### Time Events
Implement timed events in `checkTimeEvents()` function (line 554).

## Game Engine Features (Don't Modify Unless Needed)

The framework includes a complete, working game engine:
- **Lines 220-542**: Core rendering and game loop
- **Lines 544-633**: Turn advancement, game over, helper functions
- **Lines 635-697**: Action handler templates
- **Lines 716-967**: Complete CSS styling

## Example Workflow

1. Replace example locations with your world
2. Replace example NPCs with your characters
3. Add your items to the ITEMS object
4. Write handler functions for your interactions
5. Update quest tracking in `getQuestStatusText()`
6. Test in browser - it's a self-contained HTML file!

## The "Drunk Meter"

This can be repurposed as any resource:
- Health
- Energy
- Sanity
- Magic power
- Oxygen
- etc.

Just rename variables and adjust messaging in:
- CSS classes (search for "drunk")
- State variables
- Game over messages

## All Text is Replaceable

Every piece of text the player sees can be changed:
- Location names and descriptions
- NPC names and dialogue
- Item names
- Action text
- Quest messages
- Game over messages
- HUD labels
- Button text

Happy game creating!
