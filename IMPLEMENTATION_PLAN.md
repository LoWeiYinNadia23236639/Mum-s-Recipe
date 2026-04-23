# Implementation Plan for Recipe Game Refactoring

## Completed
1. ✅ Fixed quotes page text position (moved left by 1%)
2. ✅ Fixed recipe button mapping (Broccoli Beef was mapped to index 3 instead of 2)

## Remaining Tasks

### Task 1: Redesign Select Ingredients Page (Step 0)
**Current**: Simple text display
**New**: Interactive ingredient selection
- Show required ingredients for the recipe
- Display various ingredients on the page
- Player must select the correct ones
- Add visual feedback for correct/incorrect selections

### Task 2: Restructure Fish Recipe Flow
**New Flow**: Cut → Garnish → Cook → Complete

**Step 1 - Cut Fish**:
- Use 切菜頁面的背景.png
- Fish (還沒有蒸的魚.png) height 350
- Cleaver (菜刀.png) follows mouse
- Click fish to add white scaling dots (fish scaling effect)
- After enough clicks, show "cut" state

**Step 2 - Garnish Fish**:
- Use 頁面設計/烹飪頁面的設計.png
- Plate (盤子.png) height 400 with fish (還沒有蒸的魚.png) height 350 on top
- Soy sauce (生抽.png) on left, rotated 90°, height 200
- Click soy sauce to pour on fish
- Green onion (一根蔥.png) on right
- Click green onion to pick up chopped version (蔥花.png)
- Click on fish to place green onion (allow overlapping)

**Step 3 - Cook Fish**:
- Use 烹飪頁面設計/煮食爐頁面背景.png
- NO extra stove image
- Drag steamer (蒸籠.png) to center
- Auto-place plate with prepared fish on steamer
- Drag steamer lid (蒸籠蓋子.png) to cover
- Timer starts (5 seconds)
- Click lid to remove it
- Lid disappears, show cooked fish (蒸魚.png)

**Step 4 - Complete**:
- Use humn4037 final visual/結束蒸魚.png as full background
- Menu button, title (with shadow)
- Mum's note
- Navigation buttons

### Task 3: Restructure Pork Patty Recipe Flow
**New Flow**: Cut Pork → Cut Mui Choy → Mix → Cook → Complete

**Step 1 - Cut Pork**:
- Pork belly (還沒有切的豬五花肉.png) height 350
- Cut to minced pork (切好的豬肉末.png)

**Step 2 - Cut Mui Choy**:
- Whole mui choy (還沒有切的梅菜.png)
- Cut to chopped (切碎了的梅菜.png)

**Step 3 - Mix**:
- Use 烹飪頁面設計/攪拌碗頁面的背景.png
- Both ingredients enlarged 4.5x
- "Mix" button
- After mixing: show 混了梅菜的豬肉末.png height 400

**Step 4 - Cook**:
- Similar to fish cooking
- Use 準備拿去蒸的梅菜肉餅.png then 梅菜肉餅.png

**Step 5 - Complete**:
- Use 結束肉餅.png

### Task 4: Restructure Broccoli Beef Recipe Flow
**New Flow**: Cut Broccoli → Cut Beef → Season → Cook → Complete

**Step 1 - Cut Broccoli**:
- Broccoli (還沒有切的西蘭花.png) height 400
- Cut to 6 small pieces (切成一小塊的西蘭花.png) height 200 each

**Step 2 - Cut Beef**:
- Beef (還沒有切的牛肉.png)
- Cut to 6 slices (一塊切出來的牛肉瓶.png)

**Step 3 - Season**:
- Use 烹飪頁面設計/攪拌碗頁面的背景.png
- Left: beef slices on plate
- Right: oyster sauce (蠔油.png) rotated 90°, height 150
- Drag beef to center (height 380)
- Click oyster sauce to pour

**Step 4 - Cook**:
- Use 烹飪頁面設計/煮食爐頁面背景.png
- Drag wok (炒鍋.png) to center
- Add broccoli and beef
- Mouse becomes spatula (鍋鏟.png)
- Click to stir fry
- Beef turns brown when cooked
- Star effects when done

**Step 5 - Complete**:
- Use 結束西蘭花.png

### Task 5: Final Message Page
- Trigger: After all 4 recipes completed
- Background: 媽媽的留言.png
- Letter on the right side
- Content about Intimacy, Identity, and Community
- Express mother's wish for child to remember these dishes when homesick after immigration

## Technical Notes

### New Images to Load:
- 菜刀.png (cleaver)
- 還沒有切的豬五花肉.png / 切好的豬肉末.png
- 還沒有切的梅菜.png / 切碎了的梅菜.png
- 混了梅菜的豬肉末.png / 準備拿去蒸的梅菜肉餅.png / 梅菜肉餅.png
- 還沒有切的西蘭花.png / 切成一小塊的西蘭花.png
- 還沒有切的牛肉.png / 一塊切出來的牛肉瓶.png / 切好的牛肉片.png
- 蠔油.png
- 鍋鏟.png
- 結束蒸魚.png / 結束肉餅.png / 結束西蘭花.png
- 媽媽的留言.png

### Step Count Changes:
- Tofu: 6 steps (0-5)
- Fish: 5 steps (0-4) - Select, Cut, Garnish, Cook, Complete
- Pork: 6 steps (0-5) - Select, Cut Pork, Cut Mui Choy, Mix, Cook, Complete
- Beef: 6 steps (0-5) - Select, Cut Broccoli, Cut Beef, Season, Cook, Complete

### State Management:
Need to track per-recipe states:
- Fish: scalingProgress, garnishAdded, soySauceAdded, steamingTime, etc.
- Pork: porkCut, muiChoyCut, mixed, etc.
- Beef: broccoliCut, beefCut, seasoned, cookingProgress, etc.
