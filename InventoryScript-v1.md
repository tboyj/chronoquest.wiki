# InventoryScript Documentation

# 🧩 Feature Summaries (v1 - 9/13/2025)
- Data model refactor
- Switched from List<InventorySlot> to List<Item> for inventory storage
- Prefill inventory with empty Item placeholders in Awake()
- Robust add logic
- AddItem(Item) now checks for an existing stackable item, merges quantities up to maxStackSize, and falls back to AssignSlot()
- Automatically calls RefreshAllGUISlots() after any addition
- Dedicated slot assignment
- Extracted free-slot search into AssignSlot(Item) for clarity and reuse
- Enhanced removal
- RemoveItem(int index) decrements stackable items or clears the slot and re-adds an empty Item
- Triggers RefreshAllGUISlots() to update the UI
- Selection tracking
- Added SetSelectedIndex(int) and GetSelectedIndex() for hotbar or UI focus management
- Pickup system overhaul
- Tracks objectInTrigger and currentStorable in triggers
- Handles item pickup on key press in Update() rather than immediately on OnTriggerEnter
- UI synchronization
- Introduced RefreshAllGUISlots() to loop through all ItemGUI components and call RefreshFromInventory()

# 🔍 Code Behavior
## Singleton Initialization
- instance set in Awake()
- Inventory list filled to inventorySize with new Item() to ensure fixed slot count
- Starter item added via AddItem(new Item(itemTemporary2, 1))
## AddItem(Item addingItem)
- Search for an existing stackable item (inventory.Find(...))
- If found and capacity remains, increase existingItem.quantity
- If stack full or non-stackable, call AssignSlot(addingItem)
- Finally, invoke RefreshAllGUISlots() to notify UI
## AssignSlot(Item addingItem)
- Iterate from index 0 until an empty slot (item == null) is found
- Place addingItem into the first free slot
- Log final index for debugging
## RemoveItem(int index)
- Fetch the target Item via GetItemFromIndex(index)
- If quantity > 1, decrement; otherwise remove and append an empty Item
- Call RefreshAllGUISlots() for UI update
## Pickup Handling
- OnTriggerEnter(Collider) sets currentStorable and objectInTrigger
- OnTriggerExit(Collider) clears trigger flags
- In Update(), on KeyCode.E when objectInTrigger, calls AddItem(currentStorable.ReturnItemForInventory())
## RefreshAllGUISlots()
- Uses FindObjectsOfType<ItemGUI>() to retrieve every slot UI
- Calls RefreshFromInventory() on each to sync visuals to data

# 🧠 Design Notes
- Centralized data logic in InventoryScript ensures a single source of truth
- Prefilled empty slots avoid out-of-range errors and preserve UI slot count
- Explicit UI refresh calls decouple data changes from visual updates, improving performance over per-frame polling
- Extracting slot assignment and UI refresh into separate methods enhances readability and facilitates future optimizations
- Trigger-based pickup with input handling in Update() separates detection from action, allowing easier extension (e.g., pickup animations or cooldowns)